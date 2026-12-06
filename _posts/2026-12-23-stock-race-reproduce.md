---
layout: post
title: "재설계 3-1: 재고 동시성을 먼저 재현하고 락 방식을 갈아 끼우기"
date: 2026-12-23 10:02:16 +0900
categories: [book-lecture-shop, 동시성]
description: "재고 초과 판매를 테스트로 재현하고 비관적 락, 조건부 UPDATE, 낙관적 락을 같은 조건으로 비교한 과정."
tags: [동시성, 비관적 락, 낙관적 락]
render_with_liquid: false
---

> book-lecture-shop 재설계 시리즈 9/15. 개선 전 상태(태그 `v0-baseline`)에서 시작해 문제를 재현하고, 고치고, 숫자로 확인한 기록이다.

## 37. 단계 3 시작: 재고 동시성 문제를 먼저 재현한다

**문제.** 재고 차감이 "읽고 → 메모리에서 빼고 → 쓰는" 방식이다. 코드만 봐서는 문제가 있을 것 같다는 추측이고, 숫자가 없으면 고쳤다고 말할 수 없다. 고치기 전에 깨지는 것을 먼저 보여 주는 테스트가 필요하다.

**코드 변경.** 재고 10개 상품에 동시 주문 50건을 5라운드 보낸다. 모든 스레드가 준비된 뒤 한꺼번에 출발시키는 것이 핵심이다.

```java
for (int i = 0; i < ATTEMPTS; i++) {
    pool.execute(() -> {
        ready.countDown();
        try {
            start.await();                     // 모든 스레드가 준비된 뒤 한꺼번에 출발
            orderService.order(buyerId, itemId, 1);
            success.incrementAndGet();
        } catch (NotEnoughStockException e) {
            rejected.incrementAndGet();        // 재고 부족 거절 = 정상
        } catch (Throwable t) {
            otherErrors.merge(t.getClass().getSimpleName(), 1, Integer::sum);
        } finally {
            done.countDown();
        }
    });
}
```

오래 걸리고 수치를 보는 용도라 기본 `test`에서는 빼고 따로 실행한다.

```groovy
tasks.named('test') { useJUnitPlatform { excludeTags 'concurrency' } }
tasks.register('concurrencyTest', Test) {
    useJUnitPlatform { includeTags 'concurrency' }
    testLogging { showStandardStreams = true }
    outputs.upToDateWhen { false }   // 결과가 같아도 항상 다시 실행
}
```

**왜 이렇게 만들었나.** 성공 응답 수만 세면 안 된다. DB에 기록된 판매 수량(`SUM(order_item.count)`)과 최종 재고를 직접 조회해서 "초과 판매"와 "재고 숫자와 판매 기록의 불일치"를 따로 센다. 새 상품으로 라운드를 나누면 앞 라운드의 영향이 없다.

**실무에서.** 동시성 버그는 "가끔 난다"가 특징이라 한 번 돌리고 안 났다고 안심하면 안 된다. 라운드를 반복하고 불변식(판매량 ≤ 재고, 재고 = 초기 − 판매)으로 검사한다.

**검증(수정 전, 같은 코드를 두 번 실행).** 초과 판매 3/5와 2/5, 재고 불일치 4/5와 4/5. 한 라운드에서는 재고 10개가 12건 팔렸다. 재고 부족 거절은 0건이었다(요청들이 오래된 값을 읽었다는 뜻). 그리고 요청의 80% 이상이 `CannotAcquireLockException`(교착 상태)으로 실패했다.

## 38. 출력이 잘리고 깨졌을 때: UTF-8 고정과 결과 파일 저장

**문제.** 처음 실행한 로그가 테스트 이름 줄에서 끊겨 있었고 한글이 `?ш퀬`처럼 깨져 표를 볼 수 없었다. Windows 콘솔 인코딩 문제다.

**코드 변경.**

```groovy
defaultCharacterEncoding = 'UTF-8'
jvmArgs '-Dfile.encoding=UTF-8', '-Dstdout.encoding=UTF-8'
```

```java
Files.writeString(Path.of("build", "concurrency-report-" + strategy() + ".txt"), report, StandardCharsets.UTF_8);
```

**왜 이렇게 고쳤나.** 콘솔에서 복사하는 방식은 잘리거나 깨질 수 있다. 결과를 파일로도 남기면 그 파일만 보내면 된다. `build/`는 `.gitignore` 대상이라 저장소는 더러워지지 않는다.

**실무에서.** 측정 결과는 "출력"이 아니라 "산출물"로 남긴다. 나중에 ADR에 숫자를 옮길 때 원본이 있어야 한다.

## 39. 재고 차감 방식을 갈아 끼울 수 있게 분리하고 비관적 락 적용

**문제.** 방식 세 개를 비교하려면 같은 시나리오에서 구현만 바꿔야 한다. 재고 차감이 `OrderService` 안에 박혀 있으면 비교할 수 없다.

**코드 변경 (전).**

```java
OrderItem[] orderItems = merged.stream()
        .map(line -> {
            Item item = itemRepository.findById(line.itemId())
                    .orElseThrow(() -> new ResourceNotFoundException("상품", line.itemId()));
            return OrderItem.createOrderItem(item, item.getPrice(), line.count());
        })
        .toArray(OrderItem[]::new);
```

**코드 변경 (후).**

```java
OrderItem[] orderItems = merged.stream()
        .map(line -> stockStrategy.reserve(line.itemId(), line.count()))
        .toArray(OrderItem[]::new);
```

```java
public interface StockStrategy {
    OrderItem reserve(Long itemId, int count);
}

@Component
@ConditionalOnProperty(name = "app.stock.strategy", havingValue = "pessimistic", matchIfMissing = true)
@RequiredArgsConstructor
public class PessimisticLockStockStrategy implements StockStrategy {
    private final ItemRepository itemRepository;

    @Override
    public OrderItem reserve(Long itemId, int count) {
        Item item = itemRepository.findByIdForUpdate(itemId)
                .orElseThrow(() -> new ResourceNotFoundException("상품", itemId));
        return OrderItem.createOrderItem(item, item.getPrice(), count);
    }
}
```

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select i from Item i where i.id = :id")
Optional<Item> findByIdForUpdate(@Param("id") Long id);
```

**왜 이렇게 고쳤나.** `SELECT ... FOR UPDATE`로 상품 행을 먼저 잠그면 같은 상품의 주문이 한 줄로 서서 갱신 손실이 없다. 쓰기(X) 락을 가장 먼저 잡으므로, 주문상품 INSERT의 FK 검사가 잡는 공유(S) 락을 쥔 채 X 락을 기다리는 교착도 생기지 않는다. 여러 상품은 `mergeLines`가 상품 ID 순서로 정렬해 두었으므로 주문마다 잠금 순서가 같다. 방식은 `app.stock.strategy` 설정으로 고르고, 테스트는 방식별 하위 클래스가 `@TestPropertySource`로 선택한다.

**실무에서.** 비관적 락은 트랜잭션이 끝날 때까지 행을 잡는다. 트랜잭션 안에 느린 작업(외부 결제 호출)을 넣으면 같은 상품의 주문이 모두 기다리므로, 단계 4에서 결제 호출은 재고 차감 트랜잭션 밖에 둔다.

**검증.** 방식 비교 표는 아래 "단계 3 정리" 참고. 비관적 락은 성공 10, 거절 40, 최종 재고 0, 락 예외 0이었다.

## 40. 조건부 UPDATE와 낙관적 락 추가

**조건부 UPDATE.** 읽기와 쓰기를 한 문장으로 합쳐 그 사이에 끼어들 틈을 없앤다.

```java
@Modifying
@Query("update Item i set i.stockQuantity = i.stockQuantity - :count "
     + "where i.id = :id and i.stockQuantity >= :count")
int decreaseStockIfEnough(@Param("id") Long id, @Param("count") int count);
```

```java
int updated = itemRepository.decreaseStockIfEnough(itemId, count);
if (updated == 0) {   // 재고 부족 또는 없는 상품
    if (!itemRepository.existsById(itemId)) throw new ResourceNotFoundException("상품", itemId);
    throw new NotEnoughStockException("need more stock");
}
Item item = itemRepository.getReferenceById(itemId);
return OrderItem.createOrderItemStockReserved(item, item.getPrice(), count);   // 엔티티 재고는 건드리지 않는다
```

엔티티의 재고 필드를 메모리에서 바꾸면 플러시 때 오래된 값으로 덮어쓰므로, 이 방식은 재고를 이미 뺀 주문상품을 만드는 별도 생성 메서드를 쓴다.

**낙관적 락.** `Item`에 버전 컬럼을 추가하고(V8), 충돌하면 트랜잭션 밖에서 처음부터 재시도한다.

```sql
ALTER TABLE item ADD COLUMN version BIGINT NOT NULL DEFAULT 0;
```

```java
@Version
private Long version;
```

```java
Item item = itemRepository.findById(itemId).orElseThrow(...);
OrderItem orderItem = OrderItem.createOrderItem(item, item.getPrice(), count);
itemRepository.flush();   // 재고 UPDATE를 바로 내보내 쓰기 락을 FK의 S 락보다 먼저 잡는다
```

```java
for (int attempt = 1; ; attempt++) {          // 테스트의 재시도 루프
    try { orderService.order(buyerId, itemId, 1); return; }
    catch (ObjectOptimisticLockingFailureException | PessimisticLockingFailureException e) {
        if (attempt >= MAX_ATTEMPTS) throw e;
        retries.incrementAndGet();
        Thread.sleep(ThreadLocalRandom.current().nextInt(1, 6));
    }
}
```

**왜 이렇게 했나.** 재시도는 같은 트랜잭션 안에서는 소용없다. REPEATABLE READ 스냅샷 때문에 다시 읽어도 같은 값이 보이므로, 트랜잭션 밖에서 처음부터 다시 해야 한다. 이는 모든 진입점(컨트롤러, 장바구니 체크아웃)에 재시도를 붙여야 한다는 뜻이고, 낙관적 락의 구현 비용이다.

**실무에서.** `@Version`을 켜 두면 락을 거치지 않는 경로에서 조용한 갱신 손실이 시끄러운 예외로 바뀐다. naive 방식도 `@Version` 추가 뒤에는 초과 판매가 0이 됐지만 요청의 90% 이상이 실패했다. 해결이 아니라 증상이 바뀐 것이다.

---

*이 글은 book-lecture-shop 재설계를 AI(Claude)와 함께 진행하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드와 ADR 원본은 [저장소](https://github.com/jsy-codes/book-lecture-shop)에 있고, 수치는 로컬 Docker 환경의 측정값이라 절대값보다 전후 비교로 읽어 주세요.*
