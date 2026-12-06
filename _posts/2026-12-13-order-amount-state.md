---
layout: post
title: "재설계 2-3: 주문 금액과 할인 저장, 주문 상태 전이"
date: 2026-12-13 09:27:19 +0900
categories: [book-lecture-shop, 도메인 설계]
description: "계산만 하던 할인을 저장하고, @Builder 경고가 가리킨 버그를 고치고, 주문 상태 전이 규칙을 enum에 가둔 과정."
tags: [주문, 상태 전이, JPA]
render_with_liquid: false
---

> book-lecture-shop 재설계 시리즈 7/15. 개선 전 상태(태그 `v0-baseline`)에서 시작해 문제를 재현하고, 고치고, 숫자로 확인한 기록이다.

## 커밋 31: 주문 금액 저장과 할인 적용 (V5)

**문제**: `orders.total_price`가 항상 NULL이었다. `Order`에 `Integer totalPrice` 필드가 있었지만 아무도 값을 채우지 않았고, 같은 이름의 `getTotalPrice()`가 항목을 합산해 돌려주고 있었다. 할인도 매 주문마다 계산만 하고 버렸다. 즉 "얼마를 결제했는가"가 어디에도 저장되지 않았다.

**코드 변경 (전 → 후)**

```java
// Order (before)
private Integer totalPrice;             // 아무도 채우지 않아 DB에는 항상 NULL
public int getTotalPrice() { ... }      // 항목 합계를 계산해 반환

// OrderService (before)
int totalPrice = order.getTotalPrice();
int discountPrice = getDiscount(user, totalPrice);   // 계산하고 쓰지 않음
```

```java
// Order (after)
private int totalPrice;       // 할인 전 상품 금액 합계
private int discountAmount;   // 적용된 할인 금액

public void applyPricing(int discount) {
    this.totalPrice = calculateItemsTotal();
    this.discountAmount = Math.max(0, Math.min(discount, this.totalPrice));   // 0 ~ 합계로 제한
}
public int calculateItemsTotal() { /* 항목에서 합산 */ }
public int getFinalPrice() { return totalPrice - discountAmount; }

// OrderService (after)
order.applyPricing(getDiscount(user, order.calculateItemsTotal()));
```

```sql
-- V5__order_amounts.sql
ALTER TABLE orders ADD COLUMN discount_amount INT NOT NULL DEFAULT 0;

UPDATE orders o
SET o.total_price = COALESCE((SELECT SUM(oi.order_price * oi.count)
                              FROM order_item oi WHERE oi.order_id = o.id), 0)
WHERE o.total_price IS NULL;

ALTER TABLE orders MODIFY COLUMN total_price INT NOT NULL;
```

**왜 이렇게 했나**

- 저장하는 값과 항목에서 계산하는 값을 이름으로 구분했다(`totalPrice` 저장, `calculateItemsTotal()` 계산). 같은 이름이었던 게 혼란의 원인이었다.
- 할인은 0 이상, 상품 합계 이하로 제한해 결제 금액이 음수가 되지 않게 했다.
- V5는 기존 주문의 `total_price`를 주문 항목에서 다시 계산해 채운 뒤 NOT NULL을 건다. 당시에는 할인이 적용되지 않았으므로 `discount_amount`는 0이다.
- 안 쓰이던 정적 `Order.createOrder`와 주석 처리된 코드를 지웠다.

**동작 변화**: 기본 정책인 `RateDiscountPolicy`(10%)가 이제 실제로 적용된다. 주문 목록에 "결제금액" 컨럼을 추가했다.

**테스트**: `OrderPricingTest`(할인 적용, 합계 초과 할인 제한, 음수 할인), `OrderPricingIntegrationTest`(주문 시 금액 저장), `OrderAmountsMigrationTest`(V3부터 이어서 total\_price가 NULL이던 주문의 합계를 V5가 채우는지). 마이그레이션 테스트용 별도 DB 준비 코드는 `MigrationTestDatabase` 도우미로 뽑아 V4 테스트와 함께 쓴다.

**실무 포인트**: 주문 금액은 주문 시점의 값을 저장해 두어야 한다. 항목에서 매번 계산만 하면 나중에 상품 가격이나 할인 정책이 바뀔 때 과거 주문의 금액이 함께 바뀐다(결제·환불에서 치명적이다). 단, 항목에 `orderPrice`(주문 당시 가격)를 이미 저장하고 있어 합계는 항상 재계산 가능하다. 저장한 합계는 이를 빠르게 읽고 검증하기 위한 값이다.

**검증 방법**: `./gradlew test`에서 모두 통과하는지 확인한다. 확인 결과: 통과했다(테스트 개수는 따로 기록하지 않았다). 다만 커파일 경고 3개가 뜨는 것을 발견했고, 다음 커밋에서 다뤘다.

## 커밋 32: @Builder 경고가 가리킨 실제 버그

**증상**: 빌드에서 경고 3개가 나왔다(테스트는 통과).

```text
Order.java:31: warning: @Builder will ignore the initializing expression entirely.
    private List<OrderItem> orderItems = new ArrayList<>();
User.java:42: ... private List<Order> orders = new ArrayList<>();
User.java:44: ... private int orderCount = 0;
```

**원인**: Lombok `@Builder`는 필드의 초기값(`= new ArrayList<>()`, `= 0`)을 무시한다. 그래서 `User.builder()...build()`로 만든 객체는 `orders`가 null이고 `orderCount`도 기본값이 아니었다. 회원가입(`AuthController`)과 `InitDB`가 이 빌더를 쓴다. DB에서 다시 읽어 온 객체는 Hibernate가 컴렉션을 채워주어 지금까지 드러나지 않았지만, 같은 객체로 바로 `order.setUser(user)`를 부르면 `user.getOrders().add(this)`에서 `NullPointerException`이 날 수 있는 구조였다.

**코드 변경 (전 → 후)**

```java
// before
@OneToMany(mappedBy = "user")
private List<Order> orders = new ArrayList<>();
private int orderCount = 0;

// after
@OneToMany(mappedBy = "user")
@Builder.Default
private List<Order> orders = new ArrayList<>();
@Builder.Default
private int orderCount = 0;
```

`Order.orderItems`도 같은 방식으로 고쳤다. `OrderPricingTest`에 "빌더로 만든 User/Order도 컴렉션과 기본값이 초기화되어 있다"는 테스트를 추가했다.

**실무 포인트**: 빌드 경고는 무시하지 말고 읽는다. 테스트가 통과해도 실제 동작이 틀린 경우가 있고, 이번처럼 경고가 그 단서일 때가 많다. 개발 단계에서 경고를 오류로 올리는 빌드 설정(`-Werror`)을 고려할 수도 있다.

**검증 방법**: `./gradlew test`가 통과하고 경고가 사라졌는지 확인한다. 확인 결과: 통과했다(경고 사라짐 여부는 따로 확인 여부를 기록하지 않았다).

## 커밋 33: 주문 상태 모델과 전이 규칙 (V6)

**문제**: 주문 상태가 `ORDER`/`CANCEL` 두 개뿐이고, 어떤 상태에서 어디로 갈 수 있는지 다루는 규칙이 없었다. 그 결과 이미 취소된 주문에 `POST /orders/{id}/cancel`을 다시 보내면 `cancel()`이 그대로 실행되어 재고가 한 번 더 복구됐다(목록 화면은 버튼을 숨기지만 직접 요청은 막지 못했다). 또 4단계에서 결제를 넣으려면 "결제 대기" 상태가 필요하다.

**코드 변경 (전 → 후)**

```java
// before
public enum OrderStatus { ORDER, CANCEL }

public void cancel() {
    if (delivery.getStatus() == DeliveryStatus.COMP) {
        throw new IllegalStateException("이미 배송완료된 상품은 취소가 불가능합니다.");
    }
    this.setStatus(OrderStatus.CANCEL);          // 이미 CANCEL이어도 그대로 통과
    for (OrderItem orderItem : orderItems) orderItem.cancel();   // 재고 또 복구
}
```

```java
// after: 전이 규칙을 열거형에 둔다
public enum OrderStatus {
    PENDING_PAYMENT, PAID, CANCELED;

    public Set<OrderStatus> allowedNext() {
        return switch (this) {
            case PENDING_PAYMENT -> EnumSet.of(PAID, CANCELED);
            case PAID -> EnumSet.of(CANCELED);
            case CANCELED -> EnumSet.noneOf(OrderStatus.class);
        };
    }
    public boolean canTransitionTo(OrderStatus next) { return allowedNext().contains(next); }
}

// Order
public void cancel() {
    if (delivery.getStatus() == DeliveryStatus.COMP) {
        throw new InvalidOrderStateException("이미 배송완료된 상품은 취소가 불가능합니다.");
    }
    transitionTo(OrderStatus.CANCELED);          // 이미 취소된 주문이면 여기서 막히고 재고 복구도 일어나지 않는다
    for (OrderItem orderItem : orderItems) orderItem.cancel();
}
public void markPaid() { transitionTo(OrderStatus.PAID); }

private void transitionTo(OrderStatus next) {
    if (status == null || !status.canTransitionTo(next)) {
        throw new InvalidOrderStateException("주문 상태를 " + status + "에서 " + next + "(으)로 바꿀 수 없습니다.");
    }
    this.status = next;
}
```

```sql
-- V6__order_status_model.sql
ALTER TABLE orders ADD COLUMN status_new ENUM('CANCELED', 'PAID', 'PENDING_PAYMENT') NULL;
UPDATE orders SET status_new = CASE status WHEN 'ORDER' THEN 'PAID' WHEN 'CANCEL' THEN 'CANCELED' END;
ALTER TABLE orders DROP COLUMN status;
ALTER TABLE orders CHANGE COLUMN status_new status ENUM('CANCELED', 'PAID', 'PENDING_PAYMENT') NOT NULL;
```

주문 생성은 `PENDING_PAYMENT`로 만든 뒤 바로 `markPaid()`를 부른다. 결제 단계가 생기기 전까지는 주문 즉시 결제 완료로 보고, 4단계에서 이 둘을 분리한다. 화면의 취소 버튼 조건(`'ORDER'` → `'PAID'`)과 `OrderRepository`의 유효 구매 조회도 새 상태명으로 바꿈다.

**왜 이렇게 했나**

- 전이 규칙을 엔티티/열거형에 두면 "취소된 주문을 또 취소" 같은 상태 오류가 서비스·컨트롤러 어느 경로로 들어와도 한 곳에서 막히다.
- 상태가 `CANCELED`인 주문이 다시 취소되면 409(`InvalidOrderStateException`)로 응답한다.
- 이름을 `CANCEL`→`CANCELED`로 바꾼 것은 다른 상태와 시제를 맞추기 위해서이다. V4처럼 "새 컬럼 → 변환 → 삭제 → 이름 변경"으로 간다. 매핑되지 않는 값(NULL 등)이 있으면 마지막 NOT NULL 단계에서 실패하도록 했다. 잘못된 상태로 조용히 넘어가는 것보다 낙다.

**테스트 실패에서 배운 점 (중요)**: V6를 넣자 `EnrollmentBackfillIntegrationTest`가 `No value present`로 실패했다. 이 테스트는 앱 DB에서 V3 SQL을 다시 실행했는데, V3는 `WHERE o.status = 'ORDER'`로 주문을 찾는다. V6 이후 앱 DB에는 `ORDER`가 없어 백필 대상이 0건이었다. 마이그레이션 SQL은 만들어진 시점의 스키마를 전제로 하므로, 이후 스키마에서 다시 실행하는 테스트는 취약하다. 이 테스트를 V4\~V6 테스트와 같은 방식으로 다시 썼다(별도 DB를 V2까지만 만들고, 옛 형식 데이터를 넣고, V3를 적용해 확인). 이미 적용된 V3 파일은 고치지 않았다.

**테스트**: `OrderStateTest`(전이 표, 결제 처리, 취소 시 재고 복구, 중복 취소 거부, 취소된 주문의 결제 거부, 배송 완료 주문의 취소 거부), `OrderCancelIntegrationTest`(이중 취소 요청이 409이고 재고 중복 복구 없음), `OrderStatusMigrationTest`(`ORDER`→`PAID`, `CANCEL`→`CANCELED`).

**실무 포인트**: 상태 머신은 "상태 목록"보다 "허용되는 전이 표"가 핵심이다. 결제·환불·배송이 붙을수록 표가 늘어나므로 상태 검사를 서비스의 if문에 흘리지 않고 한 곳에 두는 것이 유지보수에 유리하다. 동시 요청으로 같은 주문을 두 번 취소하는 경우는 이 검사만으로 부족하고 락이나 버전 열이 필요하다(단계 3의 주제).

**검증 방법**: `./gradlew test`에서 모두 통과하는지 확인한다. 확인 결과: 위 백필 테스트 수정 후 45개 모두 통과했다.

---

*이 글은 book-lecture-shop 재설계를 AI(Claude)와 함께 진행하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드와 ADR 원본은 [저장소](https://github.com/jsy-codes/book-lecture-shop)에 있고, 수치는 로컬 Docker 환경의 측정값이라 절대값보다 전후 비교로 읽어 주세요.*
