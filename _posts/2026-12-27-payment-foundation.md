---
layout: post
title: "재설계 4-1: 결제의 바탕과 PG 호출을 트랜잭션 밖에 두기"
date: 2026-12-27 10:41:36 +0900
categories: [book-lecture-shop, 결제]
description: "결제 스키마와 상태 전이, 가짜 PG, 그리고 결제를 세 구간으로 나눠 PG 호출을 트랜잭션 밖에 둔 설계."
tags: [결제, 트랜잭션, 설계]
render_with_liquid: false
---

> book-lecture-shop 재설계 시리즈 11/15. 개선 전 상태(태그 `v0-baseline`)에서 시작해 문제를 재현하고, 고치고, 숫자로 확인한 기록이다.

# 단계 4: 결제

## 43. 결제의 바탕: 스키마, 상태 전이, 가짜 PG (c58cf69)

**문제.** 지금까지는 주문을 만들면 곧바로 결제 완료(`PAID`)로 보고 수강권도 그 자리에서 줬다. 실제 결제는 외부 시스템(PG) 호출이라 느리고, 실패하고, **PG는 승인했는데 우리만 응답을 잃어버릴 수 있다.** 같은 요청이 두 번 들어오기도 한다. 이걸 다루려면 먼저 "결제 한 건"을 저장할 곳과 상태 규칙, 그리고 이 실패들을 코드로 재현할 PG가 필요하다.

**결정(ADR-0003).** 질문 네 개를 직접 골랐다.

- PG는 우선 가짜로 만들고, 실제 PG는 단계 7에서 같은 인터페이스에 붙인다.
- 재고는 주문 생성 때 차감하고, 결제 기한이 지나면 만료시켜 복구한다.
- 멱등성은 클라이언트가 보내는 키 + DB 유니크 제약으로 보장한다.
- 만료는 `@Scheduled`로 주기 조회한다.

**코드 변경.** `V10` 마이그레이션이 `orders.expires_at`, 주문 상태 `EXPIRED`, `payment` 테이블(멱등성 키에 유니크 제약 `uk_payment_idempotency_key`)을 추가한다. 결제 상태와 허용되는 전이는 열거형 안에 가둔다.

```java
public enum PaymentStatus {
    REQUESTED, APPROVED, FAILED, UNKNOWN, CANCELED;

    public Set<PaymentStatus> allowedNext() {
        return switch (this) {
            case REQUESTED -> EnumSet.of(APPROVED, FAILED, UNKNOWN);
            case UNKNOWN -> EnumSet.of(APPROVED, FAILED);
            case APPROVED -> EnumSet.of(CANCELED);
            case FAILED, CANCELED -> EnumSet.noneOf(PaymentStatus.class);
        };
    }
}
```

가짜 PG는 네 가지 동작을 주입할 수 있다. 같은 키가 다시 오면 처음 결과를 그대로 돌려주는 것이 실제 PG와 닮은 점이다.

```java
public enum Behavior {
    OK,                      // 정상 승인
    DECLINE,                 // 카드사 거절
    TIMEOUT_BEFORE_APPROVE,  // 요청이 PG에 닿기 전 시간 초과: PG에는 기록이 없다
    TIMEOUT_AFTER_APPROVE    // PG는 승인했지만 응답이 유실되어 시간 초과: 가장 위험한 경우
}

// 같은 키가 이미 있으면 처음 결과를 돌려준다. computeIfAbsent는 키별로 한 번만 계산한다.
Entry entry = byKey.computeIfAbsent(request.idempotencyKey(), key -> {
    ...
    approvals.incrementAndGet();
    return new Entry(PaymentResult.approved("fake-tx-" + transactionSeq.incrementAndGet()), false);
});
if (current == Behavior.TIMEOUT_AFTER_APPROVE) {
    throw new PaymentGatewayTimeoutException("PG 응답 시간 초과 (승인 후 응답 유실)");
}
```

**왜 이렇게 썼나.**

- 타임아웃은 실패가 아니다. 응답을 못 받았다고 `FAILED`로 두면, 이미 승인된 결제를 놓치고 사용자가 같은 주문을 다시 결제해 이중 결제가 된다. 그래서 "모른다"를 뜻하는 `UNKNOWN`을 따로 두고, 나중에 PG에 조회해서 확정한다.
- 상태 전이를 열거형이 검사하므로 `FAILED -> APPROVED` 같은 불가능한 전이는 코드가 막는다. 서비스 코드가 "지금 상태가 맞나"를 흩어서 검사하지 않아도 된다.
- 가짜 PG가 있어야 "승인 후 응답 유실"처럼 실제로는 재현하기 어려운 사고를 테스트에서 매번 똑같이 만들 수 있다.

**실무에서.** 멱등성 키는 "이 결제 시도"를 가리키는 값이라 PG(Stripe 등)도 같은 방식으로 받는다. 우리 DB의 유니크 제약은 키를 어기는 코드가 있어도 마지막에 막아 주는 안전망이다. 상태 머신은 도메인 객체 안에 두는 것이 정석이다.

**검증.** `PaymentStateTest`(상태 전이), `FakePaymentGatewayTest`(네 가지 동작, 같은 키 재요청), 주문 만료 도메인 테스트를 추가했고 `./gradlew test` 77개 통과.

## 44. 주문을 결제 대기로 시작하고, 결제를 세 구간으로 나눠 PG 호출을 트랜잭션 밖에 둔다 (6d6205f)

**문제.** PG 호출이 몇 초 걸리는 동안 DB 트랜잭션이 열려 있으면 커넥션 하나와 주문 행 락을 그동안 쥐고 있다. ADR-0002에서 재고 락을 쥐고 느린 일을 하면 안 된다고 했던 것과 같은 문제다. 그렇다고 트랜잭션 없이 두면 "상태 검사 -> PG 호출 -> 상태 반영" 사이에 주문이 취소되거나 같은 요청이 또 들어올 수 있다.

**코드 변경 1: 주문 생성.** 수강권은 더 이상 주문 시점에 주지 않는다(`order()`에서 `grantForOrder` 호출을 지웠다). 주문은 결제 대기로 시작하고 만료 시각을 갖는다.

```java
// 후
// 결제 대기로 시작한다. 기한 안에 결제되지 않으면 만료되어 잡아 둔 재고가 돌아온다 (ADR-0003)
order.setStatus(OrderStatus.PENDING_PAYMENT);
order.setExpiresAt(LocalDateTime.now().plus(paymentTimeout));   // app.order.payment-timeout, 기본 15분
```

**코드 변경 2: 결제 서비스.** 클래스에 `@Transactional`을 붙이지 않고 `TransactionTemplate`으로 구간을 직접 나눠 열고 닫는다.

```java
public PaymentOutcome pay(Long userId, Long orderId, String idempotencyKey) {
    ...
    // 1) 준비: 주문 행 잠금 -> 검증 -> Payment(REQUESTED) 저장 -> 커밋
    Prepared prepared = tx.execute(status -> prepare(userId, orderId, idempotencyKey));
    if (prepared.alreadyExists()) {
        return prepared.outcome();
    }

    // 2) 승인: 트랜잭션 밖
    PaymentResult result;
    try {
        result = gateway.approve(new PaymentRequest(idempotencyKey, orderId, prepared.amount()));
    } catch (PaymentGatewayTimeoutException e) {
        result = null;   // 승인됐는지 모른다. 실패로 단정하지 않는다.
    }

    // 3) 확정: 주문 행을 다시 잠그고 결과 반영
    Settled settled = tx.execute(status -> settle(prepared.paymentId(), finalResult));
    ...
}
```

준비 구간의 핵심은 순서다. 주문 행을 먼저 잠그고 나서 멱등성 키를 조회한다.

```java
Order order = orderRepository.findByIdForUpdate(orderId);          // 행 잠금
if (!order.getUser().getId().equals(userId)) throw new AccessDeniedException(...);

Payment existing = paymentRepository.findByIdempotencyKey(idempotencyKey).orElse(null);
if (existing != null) { ... return Prepared.existing(outcomeOf(existing)); }   // 같은 키 -> 새 결제 없이 현재 상태

if (order.getStatus() != OrderStatus.PENDING_PAYMENT) throw new InvalidOrderStateException(...);
if (order.isExpiredAt(now)) throw new InvalidOrderStateException("결제 기한이 지난 주문입니다.");
if (paymentRepository.existsByOrder_IdAndStatusIn(orderId, List.of(REQUESTED, UNKNOWN, APPROVED))) { ... }

Payment payment = paymentRepository.saveAndFlush(Payment.request(order, idempotencyKey, order.getFinalPrice(), now));
```

확정 구간에서 승인이 왔는데 그 사이 주문이 취소/만료되었다면 주문을 `PAID`로 만들지 않고 승인 거래 번호를 돌려준다. 호출한 쪽이 트랜잭션 밖에서 PG 승인을 취소한다(보상).

**왜 이렇게 썼나.**

- 주문 행을 먼저 잠그면 같은 키의 동시 요청이 한 줄로 서고, 뒤 요청은 앞 요청이 커밋한 결제를 보고 새 결제 없이 돌아온다. 키만 유니크 제약으로 막으면 뒤 요청은 예외를 받아야 하므로, 유니크 제약은 `DataIntegrityViolationException`을 잡는 안전망으로만 남겨 두었다.
- PG 호출 구간에는 트랜잭션과 행 락이 없으므로 느려도 다른 요청을 막지 않는다. 대신 그 사이에 주문 상태가 바뀔 수 있어서 확정 구간이 상태를 다시 확인하고 보상 경로를 갖는다.
- 이 클래스에 `@Transactional`을 붙이면 PG 호출이 트랜잭션 안으로 들어온다. 실수로 붙이지 않도록 클래스 설명에 이유를 적어 두었다.
- 수강권은 결제가 확정되는 이 시점에 준다(ADR-0001에서 예고한 이전). 그래서 기존 테스트 중 "구매 완료"가 필요한 것은 `TestOrders.orderAndPay`로 주문 후 결제까지 하도록 고친다.

**실무에서.** "외부 시스템 호출을 트랜잭션 안에 두지 말라"는 규칙의 대가가 이 상태 재확인 코드다. 한 트랜잭션으로 다 담으면 코드는 단순하지만 장애 시 커넥션 풀 고갈로 이어진다. 단단한 서비스는 대부분 이 세 구간 패턴을 쓴다.

**검증.** `PaymentFlowIntegrationTest` 10개: 정상 결제, 같은 키 중복(결제 행 1개, PG 승인 1번), 다른 주문에 쓴 키 재사용 거부, 카드 거절 후 새 키로 재시도, 승인 후 응답 유실(`UNKNOWN`), PG에 닿기 전 타임아웃, 타인 주문, 만료된 주문, 취소된/이미 결제된 주문, 잘못된 키, 승인 중 주문 취소(보상). `./gradlew test` 88개 통과.

---

*이 글은 book-lecture-shop 재설계를 AI(Claude)와 함께 진행하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드와 ADR 원본은 [저장소](https://github.com/jsy-codes/book-lecture-shop)에 있고, 수치는 로컬 Docker 환경의 측정값이라 절대값보다 전후 비교로 읽어 주세요.*
