---
layout: post
title: "재설계 4-2: 응답을 잃은 결제, 주문 만료, 결제 동시성 측정"
date: 2026-12-18 08:46:58 +0900
categories: [book-lecture-shop, 결제]
description: "응답을 잃은 결제를 PG 조회로 확정하고, 실패한 보상을 재시도하고, 만료와 같은 키 동시 결제를 측정한 기록."
tags: [멱등성, 보상 트랜잭션, 동시성]
render_with_liquid: false
---

> book-lecture-shop 재설계 시리즈 12/15. 개선 전 상태(태그 `v0-baseline`)에서 시작해 문제를 재현하고, 고치고, 숫자로 확인한 기록이다.

## 45. 응답을 잃은 결제를 PG 조회로 확정하고, 실패한 보상을 다시 시도한다 (dcea1b2)

**문제.** `UNKNOWN`으로 남은 결제는 아무것도 하지 않으면 영원히 그대로다. 보상(PG 승인 취소)이 실패하면 승인된 돈이 끝내 풀리지 않는다. 결제된 주문을 사용자가 취소했을 때(환불)도 같은 형태다. 주문은 `CANCELED`인데 결제는 `APPROVED`로 남는다.

**코드 변경 1: 확정 로직이 잠금 순서를 지키게 다시 썼다.** 재확인 작업과 원래 결제 요청이 같은 결제를 동시에 확정할 수 있기 때문이다.

```java
private Settled settle(Long paymentId, PaymentResult result) {
    // 잠금 순서는 항상 주문 -> 결제
    Long orderId = paymentRepository.findOrderIdById(paymentId);                       // 엔티티를 읽지 않는 스칼라 조회
    Order order = orderRepository.findByIdForUpdate(orderId);
    Payment payment = paymentRepository.findByIdForUpdate(paymentId).orElseThrow();    // 잠금 읽기(현재 읽기)

    if (payment.getStatus() != PaymentStatus.REQUESTED && payment.getStatus() != PaymentStatus.UNKNOWN) {
        return new Settled(outcomeOf(payment), null);   // 이미 다른 경로에서 확정됐다
    }
    ...
}
```

**코드 변경 2: UNKNOWN 재확인.** 요청한 지 일정 시간이 지난 `UNKNOWN`만 대상으로 하고, PG 조회는 트랜잭션 밖에서 한다.

```java
PaymentResult result = gateway.find(key);                    // 트랜잭션 밖. 시간 초과면 다음 주기에 다시
Settled settled = tx.execute(status -> settle(paymentId, result));
if (settled.compensateTransactionId() != null) {
    compensate(paymentId, settled.compensateTransactionId(), tx);   // 그 사이 주문이 닫혔으면 승인을 취소
}
```

결과는 `APPROVED`면 결제 승인과 주문 `PAID`, 거절이거나 PG에 기록이 없으면(`NOT_FOUND`) `FAILED`다.

**코드 변경 3: 닫힌 주문에 남은 승인을 PG에서 취소.** 보상이 실패했거나 환불이 필요한 경우를 한 쿼리로 찾는다.

```java
@Query("select p.id from Payment p where p.status = ...PaymentStatus.APPROVED"
        + " and p.completedAt < :before and p.order.status in :orderStatuses order by p.id")
List<Long> findApprovedIdsOnOrdersIn(...);

private boolean compensate(Long paymentId, String transactionId, TransactionTemplate tx) {
    try {
        gateway.cancel(transactionId);   // 트랜잭션 밖. 이미 취소된 거래에 다시 불러도 안전하다
    } catch (RuntimeException e) {
        log.error("PG 승인 취소(보상) 실패, 나중에 다시 시도: ...");
        return false;                    // APPROVED로 남겨 두면 다음 주기에 다시 찾는다
    }
    tx.executeWithoutResult(status -> { /* 주문 잠금 -> 결제 잠금 -> APPROVED면 cancel */ });
    return true;
}
```

두 작업은 `PaymentReconciliationScheduler`가 30초마다 부른다(테스트에서는 꺼 두고 서비스 메서드를 직접 호출).

**왜 이렇게 썼나.**

- REPEATABLE READ에서는 첫 일반 SELECT가 스냅샷을 만든다. 결제를 일반 조회로 먼저 읽으면 락을 잡은 뒤에도 오래된 상태를 보게 된다. 그래서 주문 id만 스칼라로 읽고(엔티티를 영속성 컨텍스트에 남기지 않는다), 락은 `FOR UPDATE`로 읽어 최신 값을 본다.
- 모든 경로가 주문 -> 결제 순서로만 잠그므로 서로 순환 대기가 생기지 않는다(단계 3의 주문 -> 상품과 같은 원칙).
- 보상은 "PG 취소 -> DB 반영" 순서다. PG 취소는 몇 번 불러도 같은 결과가 되도록 만들어져 있어야 하고, DB 반영은 이미 취소됐는지 다시 보고 한 번만 한다.
- `NOT_FOUND`를 곧바로 실패로 확정하면 늦게 도착하는 요청을 놓칠 수 있다. 그래서 요청한 지 일정 시간(기본 1분)이 지난 것만 재확인한다. 실제 PG에서는 이 값이 PG의 요청 만료 시간보다 길어야 한다(가짜 PG로는 검증할 수 없는 부분이라 ADR에 한계로 적었다).

**실무에서.** 결제 시스템에서는 "주기적으로 PG와 우리 DB를 맞추는 대사(reconciliation) 작업"이 거의 필수다. 보상과 재확인은 한 번에 성공한다고 가정하지 않고, 실패한 상태를 DB에 남기고 다시 시도하는 쪽으로 설계한다.

**검증.** `PaymentReconciliationTest` 6개: UNKNOWN이 PG 조회로 APPROVED(주문 PAID, 이중 승인 없음), PG에 닿지 않은 UNKNOWN이 FAILED가 되고 새 키로 재결제 가능, 최근 결제는 건드리지 않고 두 번 돌려도 같은 결과, UNKNOWN인 사이 주문이 취소되면 승인을 취소하고 재고는 한 번만 복구, 결제된 주문 취소 시 환불 마무리, PG 취소 실패 후 재시도. `./gradlew test` 94개 통과.

## 46. 결제 기한이 지난 주문을 만료시키고 재고를 돌려준다 (8bfcba6)

**문제.** 주문 생성 때 재고를 먼저 잡았으므로, 결제하지 않고 떠난 주문이 재고를 계속 쥐고 있다. 기한이 지나면 주문을 `EXPIRED`로 닫고 재고를 돌려줘야 한다. 이 작업은 결제, 취소와 같은 주문을 동시에 건드릴 수 있다.

**코드 변경.** 주문마다 별도 트랜잭션으로 처리하고, 취소와 같은 순서(주문 행 -> 상품 행 ID 순)로 잠근다. 잠근 뒤 상태를 다시 판단하는 것이 핵심이다.

```java
private boolean expireOne(Long orderId) {
    Order order = orderRepository.findByIdForUpdate(orderId);
    // 조회와 잠금 사이에 결제/취소/다른 만료가 끝냈을 수 있다. 잠근 뒤 상태로 다시 판단한다.
    if (order == null || !order.isExpiredAt(LocalDateTime.now())) {
        return false;
    }
    order.getOrderItems().stream()
            .map(orderItem -> orderItem.getItem().getId())
            .distinct().sorted()
            .forEach(itemRepository::findByIdForUpdate);
    order.expire();      // 상태 전이(PENDING_PAYMENT -> EXPIRED) + 재고 복구
    return true;
}
```

대상 조회는 "결제 대기이면서 `expires_at`이 지난 주문"이라, `V11`로 `(status, expires_at)` 인덱스를 추가했다. 스케줄러는 `@Scheduled(fixedDelayString = "${app.order.expiration.interval:PT30S}")`로 서비스를 호출하고, 테스트에서는 속성으로 끈다.

**왜 이렇게 썼나.**

- 주문별 트랜잭션으로 나누면 한 건이 실패해도 나머지가 계속 처리되고, 락을 쥐는 시간이 짧다.
- 주문 id 목록을 먼저 읽은 뒤 각 주문을 잠그므로 그 사이에 결제가 끝난 주문이 있을 수 있다. 잠근 뒤 `isExpiredAt`을 다시 보면 `PAID`가 된 주문은 건드리지 않는다. 같은 이유로 만료 작업을 여러 개 동시에 돌려도 `EXPIRED -> EXPIRED` 전이가 막혀 재고가 두 번 복구되지 않는다.
- 승인 중(PG 호출 중)인 주문도 기한이 지나면 만료시킨다. 그 승인은 확정 구간에서 주문이 닫힌 것을 보고 보상 취소된다. 승인 중인 주문을 건너뛰면 사용자 경험은 낫지만 `UNKNOWN`이 오래 남는 주문이 재고를 계속 잡는다.

**테스트에서 배운 점.** 통합 테스트는 DB를 공유한다. 앞선 테스트가 남긴 "기한 지난 주문"이 내 테스트 도중에 처리되면 재고가 흔들린다. 그래서 `@BeforeEach`에서 먼저 만료 작업을 한 번 돌려 남은 것을 정리한 뒤 재고를 기록한다.

**실무에서.** 주기 작업은 "한 번 놓쳐도 다음에 처리"와 "두 번 실행돼도 한 번만 반영"이 둘 다 되어야 한다. 서버가 여러 대면 같은 작업이 동시에 돌기 때문에, 중복 실행 방지를 락이나 상태 전이 규칙으로 데이터에 두는 쪽이 안전하다. 실행 자체를 한 대로 제한하는 분산 락(ShedLock 등)은 이번에는 하지 않았다(ADR-0003 한계).

**검증.** `OrderExpirationTest` 6개: 기한 지난 주문만 만료되고 재고 복구, 결제된 주문은 만료 안 됨, 여러 번 실행해도 재고는 한 번만 복구, 만료 작업 4개 동시 실행에도 한 번만 복구, 만료된 주문은 취소 불가, 승인 중에 만료되면 보상 취소. `./gradlew test` 100개 통과.

## 47. 결제 동시성 측정: 같은 키 동시 결제와 승인 중 만료 (e62a00a, e87999c)

**문제.** 지금까지는 테스트가 순서대로 실행되는 경우만 확인했다. 동시에 들어오는 경우 두 가지는 수치로 보여 줘야 ADR이 설득력이 있다. (A) 같은 키로 여러 요청이 동시에 오면 PG 승인이 정말 한 번인가. (B) 승인하는 동안 주문이 만료되면 돈과 주문 상태가 어긋날 수 있는가.

**코드 변경.** `PaymentRaceTest`(`@Tag("concurrency")`, `./gradlew concurrencyTest --tests "*PaymentRaceTest"`). A는 8개 스레드가 같은 키로 동시에 결제하고(5라운드), B는 PG 지연 150ms 안에서 만료 시점을 0\~180ms로 달리해 10라운드를 돌린다. B는 결과가 세 갈래 중 하나여야 하고, 나머지는 불일치로 때지해 실패시킨다.

**측정 결과 A.** 매 라운드 PG 승인 1번, 결제 행 1개, 주문 `PAID`, 예상 밖 오류 0, 200\~265ms. 응답은 매번 `APPROVED` 1개와 `REQUESTED` 7개였다.

```
[결제 동시성 A] 같은 키로 8개 스레드 동시 결제 x 5라운드 (PG 지연 150ms)
round  PG승인  결제행  주문  결제      ms   응답 상태 분포
1      1       1       PAID  APPROVED  265  {APPROVED=1, REQUESTED=7}
...
5      1       1       PAID  APPROVED  206  {APPROVED=1, REQUESTED=7}
PG 승인이 1번이 아니거나 결제 행이 1개가 아닌 라운드: 0/5
```

**왜 `REQUESTED`가 7개인가.** 주문 행 락 때문에 나머지 7개는 첫 요청이 결제 기록을 커밋할 때까지 기다렸다가 기존 결제를 보고 PG를 부르지 않고 돌아온다. 그 시점의 상태가 아직 `REQUESTED`라서 "같은 결과"가 아니라 "현재 상태"가 반환된다. 초안 ADR에는 "같은 결과"라고 썼는데 측정으로 틀린 부분을 발견해 고쳐 썼다.

**측정 결과 B.**

| 만료 시점 | 결과 | 주문 / 결제 | PG 승인 / 취소 | 재고 |
| --- | --- | --- | --- | --- |
| 0ms | 만료, 결제 거부 | EXPIRED / 없음 | 0 / 0 | 10 (복구) |
| 20\~160ms (8라운드) | 만료 + 보상 취소 | EXPIRED / CANCELED | 1 / 1 | 10 (복구) |
| 180ms | 결제 성공 | PAID / APPROVED | 1 / 0 | 9 (차감 유지) |

돈과 주문 상태가 어긋난 라운드는 0/10이었다. 경합이 어느 쪽으로 풀려도 세 갈래 중 하나로 수렴했다. 만료가 결제 시작 전이면 결제를 거부하고, PG 호출 중이면 승인 후 보상 취소하고, 승인이 확정된 뒤면 결제가 이긴다.

**실무에서.** 동시성 문제는 "안 깨졌다"만 써서는 맥이 없다. 어떤 불변식(PG 승인 1번, 돈과 주문 상태 일치)을 지키는지 정하고, 경합 시점을 바꿔 가며 반복해 보여 주는 쪽이 설득력이 있다. 다만 가짜 PG라 실제 네트워크 지연 분포는 반영하지 못한다(ADR 한계).

**검증.** 위 표가 `concurrencyTest` 실제 출력이다. ADR-0003에 수치를 반영하고 README의 단계 4를 완료로 바꿔다.

## 단계 4 정리

- 다룬 것: 주문 상태 흐름(결제 대기 -> 결제됨 / 만료 / 취소), PG 호출을 트랜잭션 밖에 두는 3구간 결제, 멱등성 키, 응답 유실(`UNKNOWN`) 확정, 보상/환불 재시도, 주문 만료. 자세한 근거는 `docs/adr/0003-payment-flow.md`.
- 배운 것: 상태 변경 명령은 행을 먼저 잠그고 잠금 뒤 상태로 다시 판단한다, 잠금 순서를 정해 두면 데드락을 피한다(주문 -> 상품 / 결제), 타임아웃은 실패가 아니라 "모름"이고, 주기 작업은 중복 실행에도 안전해야 한다.
- 아직 안 다룬 것: 실제 PG 어댑터(단계 7), 주기 작업의 분산 락(서버 여러 대), 환불 상태를 사용자에게 보여 주는 화면(환불은 최대 약 1분 30초 뒤 처리), 수강권 INSERT 경쟁 등 단계 3 후속에서 남긴 항목.
- 다음: 단계 5(쿼리 성능). 목록 조회의 쿼리 수와 응답 시간을 먼저 측정해 기준선을 잡는다.

---

*이 글은 book-lecture-shop 재설계를 AI(Claude)와 함께 진행하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드와 ADR 원본은 [저장소](https://github.com/jsy-codes/book-lecture-shop)에 있고, 수치는 로컬 Docker 환경의 측정값이라 절대값보다 전후 비교로 읽어 주세요.*
