---
layout: post
title: "재설계 3-2: 30초 멈춤의 원인(커넥션 풀 고갈)과 동시 취소"
date: 2026-12-25 09:48:16 +0900
categories: [book-lecture-shop, 동시성]
description: "동시 주문이 풀 크기를 넘으면 30초 멈추는 원인을 찾고, 이중 취소와 동시 취소를 주문 행과 상품 행 잠금으로 풀었다."
tags: [커넥션 풀, 동시성, 락]
render_with_liquid: false
---

> book-lecture-shop 재설계 시리즈 10/15. 개선 전 상태(태그 `v0-baseline`)에서 시작해 문제를 재현하고, 고치고, 숫자로 확인한 기록이다.

## 41. 30초 멈춤의 원인: 커넥션 풀 고갈 (V9)

**문제.** 처음 측정에서 한 실행에 두 번(워밍업과 5라운드째) 라운드 하나가 30초 걸리며 요청 40건이 `CannotCreateTransactionException`으로 실패했다. 재고 방식과 상관없이 모든 방식에서 나왔다.

**진단.** 8초가 지나도 안 끝나면 풀 상태와 스레드 스택을 파일로 남기게 했다(`build/concurrency-diagnostics-*.txt`). 멈춘 순간의 값:

```text
HikariPool: active=10 idle=0 total=10 threadsAwaitingConnection=41
... OrderRepository.save(OrderRepository.java:55)   // 트랜잭션 안에서 커넥션을 또 요청
```

`Delivery`, `OrderItem`의 ID는 `@GeneratedValue`(AUTO)라 MySQL에서 `delivery_seq`, `order_item_seq` 테이블로 발급된다. Hibernate는 다음 ID 구간(50개)을 받을 때 **현재 트랜잭션과 별개의 커넥션을 하나 더 빌린다.** 주문 트랜잭션 10개 이상이 같은 시점에 구간 경계를 만나면 각자 커넥션을 쥔 채 둘째 커넥션을 기다려 풀이 고갈되고, 대기 한도(30초)가 지나야 풀린다. 운영에서도 동시 주문이 풀 크기 이상이면 생길 수 있다.

**코드 변경 (전).**

```java
@Id @GeneratedValue
@Column(name = "order_item_id")
private Long id;
```

**코드 변경 (후).**

```java
@Id @GeneratedValue(strategy = GenerationType.IDENTITY)
@Column(name = "order_item_id")
private Long id;
```

**V9 첫 시도는 실패했다.** `ALTER TABLE delivery MODIFY delivery_id BIGINT NOT NULL AUTO_INCREMENT;`만 했더니 DB가 필요한 테스트 45개가 연쇄로 실패했다. 터미널에는 안 나오고 `build/test-results/test/TEST-...xml`에 원인이 있었다.

```text
Cannot change column 'delivery_id': used in a foreign key constraint 'fk_orders_delivery' of table 'test.orders'
```

MySQL은 다른 테이블의 FK가 참조하는 컬럼은 바꾸지 못한다. 참조하는 FK 두 개(`orders.delivery_id`, `enrollment.order_item_id`)를 지우고, 컬럼을 바꾸고, 같은 정의로 다시 만든다.

```sql
ALTER TABLE orders     DROP FOREIGN KEY fk_orders_delivery;
ALTER TABLE enrollment DROP FOREIGN KEY fk_enrollment_order_item;

ALTER TABLE delivery   MODIFY delivery_id   BIGINT NOT NULL AUTO_INCREMENT;
ALTER TABLE order_item MODIFY order_item_id BIGINT NOT NULL AUTO_INCREMENT;

ALTER TABLE orders     ADD CONSTRAINT fk_orders_delivery       FOREIGN KEY (delivery_id)   REFERENCES delivery (delivery_id);
ALTER TABLE enrollment ADD CONSTRAINT fk_enrollment_order_item FOREIGN KEY (order_item_id) REFERENCES order_item (order_item_id);

DROP TABLE delivery_seq;
DROP TABLE order_item_seq;
```

**실무에서.** (1) 이 V9는 어디에도 적용된 적이 없어서 고쳐도 안전했다. 이미 적용된 마이그레이션이라면 새 번호로 만들어야 한다. (2) 엔티티 ID를 시퀀스 테이블로 발급하는 구성은 트래픽이 몰릴 때 커넥션을 두 배로 쓴다. (3) 성능 테스트는 로직 검증 말고도 이런 인프라 문제를 드러낸다. 진단을 남기지 않았다면 "가끔 느리다"로 끝났을 것이다.

**검증.** `./gradlew test` 63개 통과, `concurrencyTest` 워밍업 포함 6라운드가 모두 1초 이내로 끝나 멈춤이 사라졌다(빌드 1분 5초).

## 단계 3 정리 (완료)

| 방식 | 정합성 위반 | 라운드별 소요(ms) | 평균 | 재시도 |
| --- | --- | --- | --- | --- |
| pessimistic (FOR UPDATE) | 0/5 | 170, 158, 161, 167, 180 | 167 | 0 |
| optimistic (@Version + 재시도) | 0/5 | 210, 215, 208, 212, 214 | 212 | 라운드당 90 |
| conditional (UPDATE ... WHERE stock >= ?) | 0/5 | 293, 272, 279, 241, 272 | 271 | 0 |
| naive (@Version만, 재시도 없음) | 0/5 | 95\~135 | - | 요청의 90% 이상 실패 |
| naive (@Version 도입 전, 두 번 실행) | 초과 판매 3/5, 2/5 | - | - | - |

- 결정: 비관적 락을 기본값으로 한다. 충돌이 잦은 한정 수량 상품이 이 서비스의 문제 상황이고, 도메인 검증 메서드를 그대로 쓰면서 이 시나리오에서 가장 빨랐다. 자세한 근거와 한계는 `docs/adr/0002-stock-concurrency.md`.
- 낙관적 락의 재시도가 매 라운드 90회(성공 10건 x 9)였다. 풀 10개 중 1개만 이기고 9개가 진다고 보면 맞는 숫자지만, 검증하지는 않은 해석이다.
- 한계: 로컬 1대, 라운드 5회, 한 번 실행한 값이다. 조건부 UPDATE가 가장 느린 이유는 확인하지 못했다.
- 아직 안 다룬 것: 주문 취소의 재고 복구와 이중 취소 경쟁, 수강권 INSERT 경쟁, 장바구니 동시 추가.
- 단계 3의 가장 큰 수확은 락 방식 비교보다 커넥션 풀 고갈 발견이다. 숫자를 재면서 설계 문제가 드러났다.

## 42. 이중 취소와 동시 취소: 주문 행과 상품 행을 잠근다

**문제.** 취소도 재고를 복구하므로 같은 상품 행을 건드린다. 실제로 깨지는지 단계 3과 같은 순서로 재현했다(`OrderCancelRaceTest`). 스레드 8개, 시나리오 두 개를 5라운드씩 돌렸다.

- A. 3권 산 주문 하나를 동시에 8번 취소 (더블클릭, 재전송). 기대: 성공 1, "이미 취소됨"(409) 7, 재고 10.
- B. 같은 상품을 1권씩 산 서로 다른 주문 8개를 동시에 취소. 기대: 성공 8, 재고 10.

**수정 전 결과.**

```text
A 같은 주문   성공 1  이미취소 0  최종재고 10  {ObjectOptimisticLockingFailureException=7}
B 다른 주문   성공 1  이미취소 0  최종재고 3   주문상태 {CANCELED=1, PAID=7}  {ObjectOptimisticLockingFailureException=7}
```

재고가 두 번 복구되지는 않았다(`Item`의 `@Version`이 막아 줬다). 하지만 A의 중복 요청 7개는 409가 아니라 서버 오류를 받았고, B는 **8건 중 7건의 취소가 실패해 주문이 `PAID`로 남았다.** 최종 재고 3은 "취소 안 된 7건이 재고를 쥐고 있는 상태"라는 뜻이다. 즉 재고 손상은 없었지만 동시에 취소하면 대부분 실패하는 문제였다.

**코드 변경 (전).** 두 개의 `cancelOrder`가 같은 일을 각자 했다.

```java
Order order = orderRepository.findById(orderId);       // 잠금 없이 읽기
if (order == null) throw new ResourceNotFoundException("주문", orderId);
...
order.cancel();                                        // 상태 검사 -> CANCELED -> 재고 복구
enrollmentService.revokeForCancelledOrder(order);
```

**코드 변경 (후).** 공통 처리로 합치고 두 단계로 잠근다.

```java
private void cancel(Long orderId, boolean enforceOwner, Long requesterId) {
    Order order = orderId == null ? null : orderRepository.findByIdForUpdate(orderId);   // 1) 주문 행 FOR UPDATE
    if (order == null) throw new ResourceNotFoundException("주문", orderId);
    if (enforceOwner && !order.getUser().getId().equals(requesterId)) {
        throw new AccessDeniedException("본인의 주문만 취소할 수 있습니다.");
    }
    order.getOrderItems().stream()                                                       // 2) 상품 행을 ID 순서로 FOR UPDATE
            .map(orderItem -> orderItem.getItem().getId())
            .distinct().sorted()
            .forEach(itemRepository::findByIdForUpdate);
    order.cancel();
    enrollmentService.revokeForCancelledOrder(order);
}
```

```java
public Order findByIdForUpdate(Long id) {
    return em.find(Order.class, id, LockModeType.PESSIMISTIC_WRITE);
}
```

**왜 이렇게 고쳤나.**

- 주문 행을 먼저 잠그면 같은 주문의 두 번째 요청이 기다렸다가 앞 요청이 커밋한 `CANCELED`를 읽고 `InvalidOrderStateException`(409)이 된다. `FOR UPDATE`는 스냅샷이 아니라 최신 커밋 값을 읽는다(current read)는 점이 핵심이다.
- 상품 행을 ID 순서로 잠그면 같은 상품의 취소끼리 한 줄로 서고, 주문 생성(상품 ID 순서로 잠금)과 잠금 순서가 같다. 주문 생성은 기존 주문 행을 잠그지 않으므로 순환이 없다고 판단했다(증명한 것은 아니다).
- 상품 행을 잠그기 전에 `Item`을 읽지 않도록 `getItem().getId()`만 쓴다(프록시의 ID는 초기화 없이 나온다). 잠금 없이 먼저 읽으면 오래된 재고를 영속성 컨텍스트가 기억해 덮어쓸 수 있다.
- 합치는 과정에서 `requesterId == null`이면 소유자 검사를 건너뛰도록 했다면 보안 회귀가 된다. 그래서 "검사할지" 는 `enforceOwner` 플래그로 따로 받는다(null이면 거부).

**실무에서.** (1) 상태를 바꾸는 명령은 "읽기 -> 검사 -> 쓰기"가 깨지지 않도록 행을 먼저 잠그는 것이 기본이다. 상태 전이 표는 한 스레드에서만 정확하다. (2) `@Version`은 손실을 막아 주지만 사용자 경험(500, 취소 실패)까지 지켜 주진 않는다. 이번에 재고는 정상인데 주문 7건이 취소되지 않았던 것이 예시다. (3) 취소 트랜잭션에 느린 작업(외부 환불 호출)이 들어가면 같은 상품의 주문/취소가 모두 기다린다. 단계 4에서 트랜잭션 밖으로 빼야 한다.

**검증(수정 후).**

```text
A 같은 주문   성공 1  이미취소 7  최종재고 10  오류 -          (5라운드 모두, 66~124ms)
B 다른 주문   성공 8  이미취소 0  최종재고 10  주문상태 {CANCELED=8}  오류 -   (5라운드 모두, 109~126ms)
재고가 어긋난 라운드: 0/10
```

수정 후 소요 시간이 늘어 보이지만(A 약 93ms, B 약 117ms. 수정 전 A 약 60ms, B 약 42ms), 수정 전에는 대부분의 요청이 일찍 실패했고 수정 후에는 8건이 실제로 처리되므로 같은 일을 비교한 값이 아니다. `./gradlew test` 전부 통과.

## 단계 3 후속 정리

- 다룬 것: 재고 차감(4가지 방식 비교), 커넥션 풀 고갈, 주문 취소(중복 취소, 동시 취소). 자세한 근거는 `docs/adr/0002-stock-concurrency.md`.
- 아직 안 다룬 것: 같은 회원/강의의 수강권 INSERT 경쟁, 장바구니의 같은 상품 동시 추가, `AccessDeniedException`이 200으로 응답하는 것, 남은 잠재적 문제(`createBookPost`의 author null 가능성 등).
- 다음: 단계 4(결제). 결제 호출은 재고 차감/취소 트랜잭션 밖에 둔다.

---

*이 글은 book-lecture-shop 재설계를 AI(Claude)와 함께 진행하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드와 ADR 원본은 [저장소](https://github.com/jsy-codes/book-lecture-shop)에 있고, 수치는 로컬 Docker 환경의 측정값이라 절대값보다 전후 비교로 읽어 주세요.*
