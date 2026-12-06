---
layout: post
title: "재설계 2-4: 여러 상품 주문과 장바구니, 그리고 단계 2 정리"
date: 2026-12-14 09:24:15 +0900
categories: [book-lecture-shop, 도메인 설계]
description: "여러 상품을 한 번에 주문하고 장바구니를 만들며 URL을 정리하고 단계 2를 마무리한 기록."
tags: [주문, 장바구니, REST]
render_with_liquid: false
---

> book-lecture-shop 재설계 시리즈 8/15. 개선 전 상태(태그 `v0-baseline`)에서 시작해 문제를 재현하고, 고치고, 숫자로 확인한 기록이다.

## 커밋 34: 여러 상품을 한 번에 주문

**문제**: `order(userId, itemId, count)`가 상품 한 개만 받아 장바구니나 여러 권 주문을 표현할 수 없었다. 상품마다 주문을 따로 만들면 중간에 실패했을 때 앞 주문만 남는다.

**코드 변경 (전 → 후)**

```java
// before: 한 상품
@Transactional
public Long order(Long userId, Long itemId, int count) { ... }

// after: 여러 상품. 기존 메서드는 이것을 호출하는 한 줄이 된다
public record OrderLine(Long itemId, int count) {}

@Transactional
public Long order(Long userId, Long itemId, int count) {
    return order(userId, List.of(new OrderLine(itemId, count)));
}

@Transactional
public Long order(Long userId, List<OrderLine> lines) {
    List<OrderLine> merged = mergeLines(lines);   // 검증 + 같은 상품 합치기 + ID 순 정렬
    ...
    OrderItem[] orderItems = merged.stream()
            .map(line -> {
                Item item = itemRepository.findById(line.itemId())
                        .orElseThrow(() -> new ResourceNotFoundException("상품", line.itemId()));
                return OrderItem.createOrderItem(item, item.getPrice(), line.count());   // 재고 차감
            })
            .toArray(OrderItem[]::new);
    Order order = createOrder(user, delivery, orderItems);
    orderRepository.save(order);
    enrollmentService.grantForOrder(order);   // 두 상품이 같은 강의를 열어도 두 번째는 이미 있는 수강권을 본다
    return order.getId();
}
```

```java
private List<OrderLine> mergeLines(List<OrderLine> lines) {
    if (lines == null || lines.isEmpty()) throw new InvalidOrderRequestException("주문할 상품이 없습니다.");
    Map<Long, Integer> countByItem = new TreeMap<>();      // TreeMap: 상품 ID 순서로 정렬
    for (OrderLine line : lines) {
        if (line.itemId() == null) throw new InvalidOrderRequestException("상품을 선택해 주세요.");
        if (line.count() <= 0)     throw new InvalidOrderRequestException("주문 수량은 1개 이상이어야 합니다.");
        countByItem.merge(line.itemId(), line.count(), Integer::sum);
    }
    ...
}
```

컨트롤러는 `itemId`와 `count`를 같은 이름으로 여러 번 받는다(`itemId=1&count=2&itemId=5&count=1`). 한 번만 보내는 기존 폼은 그대로 동작하고, 두 목록의 개수가 다르면 400이다. 주문 폼 화면 자체는 한 줄짜리 그대로이고, 여러 상품은 장바구니 체크아웃에서 들어온다.

**왜 이렇게 했나**

- **원자성**: 상품 여러 개를 한 트랜잭션에서 처리해, 한 상품이라도 실패(재고 부족, 없는 상품)하면 앞서 차감한 재고까지 모두 되돌아가고 주문도 만들어지지 않는다. 테스트로 확인했다.
- **상품 ID 순서로 처리**: 지금은 락이 없지만 3단계에서 재고에 락을 걸 때 사용자마다 잠그는 순서가 다르면 교착 상태(서로가 서로의 락을 기다림)가 생긴다. 같은 순서로 잠그기 위해 미리 맞췄다.
- **입력 검증**: 빈 주문·0 이하 수량은 새 `InvalidOrderRequestException`으로 거부하고 400으로 응답한다.

**테스트**(`MultiItemOrderIntegrationTest`): 두 상품 주문이 항목 2개·합계·재고·두 강의 수강권으로 반영, 같은 상품 합치기, 재고 부족 시 전체 롤백, 없는 상품 섞임, 빈 주문과 0 이하 수량 거부, 컨트롤러의 여러 줄 받기와 개수 불일치 400.

**남은 한계**: 같은 사용자가 같은 강의를 열어주는 상품을 동시에 주문하면 수강권 INSERT에서 유니크 제약 위반이 날 수 있고, 재고 동시성도 아직 막지 않았다. 단계 3에서 재현하고 해결할 항목이다.

**검증 방법**: `./gradlew test`에서 모두 통과하는지 확인한다. 확인 결과: 51개 모두 통과했다.

## 커밋 35: 장바구니 (V7)

**목표**: 회원이 상품을 담아 두고, 나중에 한 번에 주문(체크아웃)할 수 있게 한다. 저장 위치는 DB 테이블로 정했다(로그아웃·재접속 후에도 유지되고 통합 테스트로 검증하기 쉽다. HTTP 세션은 서버 재시작·다중 인스턴스에서 사라진다).

```sql
-- V7__create_cart_item.sql
CREATE TABLE cart_item (
    id         BIGINT      NOT NULL AUTO_INCREMENT,
    user_id    BIGINT      NOT NULL,
    item_id    BIGINT      NOT NULL,
    quantity   INT         NOT NULL,
    created_at DATETIME(6) NOT NULL,
    PRIMARY KEY (id),
    CONSTRAINT uk_cart_item_user_item UNIQUE (user_id, item_id),
    CONSTRAINT fk_cart_item_user      FOREIGN KEY (user_id) REFERENCES users (user_id),
    CONSTRAINT fk_cart_item_item      FOREIGN KEY (item_id) REFERENCES item (item_id),
    CONSTRAINT chk_cart_item_quantity CHECK (quantity > 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

**설계 결정**

- `Cart` 헤더 테이블 없이 `cart_item` 하나만 둔다. 지금은 장바구니 단위로 붙일 정보가 없어서 엔티티 하나로 충분하다. 필요해지면(쿠폰 등) 그때 추가한다.
- (회원, 상품)에 유니크 제약을 걸어 같은 상품이 중복 행으로 들어가지 않게 했다. 다시 담으면 수량이 늘어난다. 수량 > 0은 엔티티와 DB 양쪽에서 막는다.
- 가격은 저장하지 않는다. 장바구니는 주문 전 임시 상태이므로 주문 시점의 상품 가격을 쓴다(커밋 31에서 주문 금액이 그 시점 값으로 저장된다).
- `userId`는 항상 세션의 로그인 사용자에서 가져오고 파라미터로 받지 않는다(커밋 6의 IDOR과 같은 패턴).

**핵심 코드**

```java
// 담기: 이미 담긴 상품이면 수량이 늘어난다
public void add(Long userId, Long itemId, int quantity) {
    Item item = itemRepository.findById(itemId)
            .orElseThrow(() -> new ResourceNotFoundException("상품", itemId));
    cartItemRepository.findByUserIdAndItemId(userId, itemId).ifPresentOrElse(
            existing -> existing.addQuantity(quantity),
            () -> cartItemRepository.save(
                    CartItem.create(userRepository.findById(userId), item, quantity, LocalDateTime.now())));
}

// 변경/삭제는 항상 "내 장바구니에서만" 찾는다. 다른 회원의 항목은 404다
private CartItem findOwned(Long userId, Long itemId) {
    return cartItemRepository.findByUserIdAndItemId(userId, itemId)
            .orElseThrow(() -> new ResourceNotFoundException("장바구니 항목", itemId));
}

// 체크아웃: 주문 생성과 장바구니 비우기가 한 트랜잭션
public Long checkout(Long userId) {
    List<CartItem> cart = cartItemRepository.findAllByUserId(userId);
    if (cart.isEmpty()) throw new InvalidOrderRequestException("장바구니가 비어 있습니다.");
    List<OrderLine> lines = cart.stream()
            .map(ci -> new OrderLine(ci.getItem().getId(), ci.getQuantity())).toList();
    Long orderId = orderService.order(userId, lines);   // 실패하면 예외 -> 롤백 -> 장바구니 그대로
    cartItemRepository.deleteAll(cart);
    return orderId;
}
```

목록 조회는 `join fetch ci.item`으로 상품을 함께 가져온다. 화면이 항목마다 상품 이름·가격을 읽으므로 없으면 항목 수만큼 쿼리가 추가로 나가는 N+1이 생긴다. `/cart` 아래에 보기·담기·수량 변경·삭제·주문하기 화면과 내비바 링크를 추가했다.

**테스트**: `CartItemTest`(수량 누적·변경·검증), `CartIntegrationTest`(담기와 합치기, 없는 상품·0 이하 수량 거부, 수량 변경과 삭제, 다른 회원의 항목 변경·삭제 404와 목록 격리, 체크아웃 성공, 재고 부족 시 주문 없이 장바구니 유지, 빈 장바구니 거부, 화면 흐름과 비로그인 리다이렉트). 공유 DB에 다른 테스트가 남긴 장바구니가 섞이지 않도록 각 테스트 시작 전에 `cart_item`을 비운다.

**실무 포인트**: "주문을 만들고 장바구니를 비운다"처럼 두 작업이 함께 성공하거나 함께 실패해야 하는 경우는 한 트랜잭션 안에 둔다. 다만 외부 결제(4단계)가 들어오면 같은 트랜잭션 안에 둘 수 없으므로 흐름을 다시 설계해야 한다. 동시에 같은 상품을 두 번 담는 요청은 유니크 제약에 걸릴 수 있는데, 이번에는 다루지 않았다.

**검증 방법**: `./gradlew test`에서 모두 통과하는지 확인한다. 확인 결과: 62개 모두 통과했다.

## 단계 2 정리 (완료)

- 커밋 22\~27: 상품 모델 결정(ADR-0001), 수강권(Enrollment) 저장, 기존 주문 이관, 주문·취소와 같은 트랜잭션에서 부여·회수, 접근 확인을 수강권 조회로 교체.
- 커밋 28\~35: `categoryType` 문자열 저장, 예외→상태코드(404/409/400), 카테고리 필터 버그, 주문 금액·할인 저장, `@Builder` 기본값 버그, 주문 상태 전이 규칙, 다중 상품 주문, 장바구니.
- 이 구간의 패턴: 마이그레이션(V4\~V7)은 "새 컬럼 → 변환 → 삭제 → 이름 변경" 순서로 간다. 데이터 변환이 있는 마이그레이션은 별도 DB에 옛 스키마와 옛 데이터를 만들고 다음 버전을 적용해 검증한다(`MigrationTestDatabase`).
- 테스트는 커밋 27의 27개에서 62개로 늘었다.

**남은 항목 (단계 2 마무리 전)**

- 주문 URL 정리: `/order`(생성)와 `/orders`(목록·취소)가 섞여 있다.
- `OrderRepository.findAllByString`: fetch join·페이징 없이 주문 목록을 조회한다(단계 5와 연결).
- `AccessDeniedException`이 상태 200 + 알림 페이지로 응답한다(403으로 바꾸려면 기존 테스트도 함께 바꿔야 한다).
- `BookPostService.createBookPost`가 `dto.getAuthor()`를 쓰는데 폼에는 author 입력이 없어, 글쓰기로 만든 책의 author가 null일 것으로 보인다(아직 확인하지 못했다).
- 할인 정책: 현재는 고정 10%만 있다. 정책 선택·쿠폰이 필요한지 결정해야 한다.
- 남은 동시성 문제(단계 3에서 재현하고 해결): 재고 차감 경쟁, 같은 회원의 같은 강의 수강권 동시 INSERT, 같은 주문의 동시 취소, 같은 상품을 동시에 장바구니에 담기.

## 36. URL 정리와 README (단계 2 마무리)

**문제.** 주문 URL이 `/order`(폼, 생성)와 `/orders`(목록)로 섞여 있었고, 단계 2에서 다중 상품 주문과 장바구니가 생기면서 이름이 서로 맞지 않았다.

**코드 변경.**

```diff
-@GetMapping("/order")   // 주문 화면
+@GetMapping("/orders/new")
-@PostMapping("/order")  // 주문 생성
+@PostMapping("/orders")
```

**왜 이렇게 고쳤나.** 컬렉션은 `/orders`, 새 리소스 입력 폼은 `/orders/new`로 두는 REST 관례를 따르면 장바구니(`/cart/**`)와도 이름이 일관된다. 템플릿 링크와 테스트의 URL도 함께 바꿨고, README의 "알려진 문제"에서 해결된 항목에 체크했다.

**실무에서.** URL을 바꿀 때는 템플릿, 테스트, 외부 링크를 한꺼번에 찾아야 한다. 이번에는 통합 테스트(MockMvc)가 깨진 링크를 잡아 줬다.

**검증.** `./gradlew test` 전부 통과(62개).

---

*이 글은 book-lecture-shop 재설계를 AI(Claude)와 함께 진행하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드와 ADR 원본은 [저장소](https://github.com/jsy-codes/book-lecture-shop)에 있고, 수치는 로컬 Docker 환경의 측정값이라 절대값보다 전후 비교로 읽어 주세요.*
