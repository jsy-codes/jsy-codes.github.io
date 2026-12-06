---
layout: post
title: "재설계 5-1: N+1을 숫자로 확인하고 DTO 조회로 줄이기"
date: 2026-12-31 08:06:53 +0900
categories: [book-lecture-shop, 성능]
description: "주문 목록 쿼리 1,102문(N+1)을 확인하고, 컬렉션 fetch join의 함정을 지나 DTO 조회로 2문으로 줄인 과정."
tags: [N+1, QueryDSL, JPA]
render_with_liquid: false
---

> book-lecture-shop 재설계 시리즈 13/15. 개선 전 상태(태그 `v0-baseline`)에서 시작해 문제를 재현하고, 고치고, 숫자로 확인한 기록이다.

## 48. 주문 목록: N+1을 숫자로 확인한다

**문제.** `/orders`는 주문 목록을 읽는 쿼리 1번 뒤에 주문마다 쿼리가 더 나간다. 화면에서는 안 보이고, 데이터가 늘어야 드러난다. "느릴 것 같다"가 아니라 "SQL이 몇 번"이라고 말하려면 먼저 재야 한다.

**코드 변경 (측정 도구).** 요청 한 번이 DB로 보낸 SQL 문 수와 읽어 들인 엔티티 수를 Hibernate Statistics로 센다.

```java
// support/QueryStats.java (요약)
statistics.setStatisticsEnabled(true);

statistics.clear();
long begin = System.nanoTime();
int bytes = request.call();                               // 화면 요청 한 번 (MockMvc, 템플릿 렌더링 포함)
long millis = (System.nanoTime() - begin) / 1_000_000;
long statements = statistics.getPrepareStatementCount();  // DB로 나간 SQL 문 수
long entityLoads = statistics.getEntityLoadCount();       // 영속성 컨텍스트로 읽어 들인 엔티티 수
```

**결과 (개선 전).** 주문 한 건당 상품 3개, 상품 종류 100개.

| 주문 수 | SQL 문 | 시간 | 응답 크기 |
| --- | --- | --- | --- |
| 10건 | 22 | 62.9ms | 9,693자 |
| 100건 | 202 | 326.5ms | 77,620자 |
| 1000건 | 1,102 | 1,184.3ms | 758,668자 |

문 수가 `1 + 1 + N + 서로 다른 상품 수`와 정확히 맞는다. 주문 목록 1개, 회원 1개, **주문마다 주문상품 컬렉션을 지연 로딩하는 쿼리 N개**, 상품은 종류가 100개뿐이라 영속성 컨텍스트에 캐시되어 100번만 읽는다(1+1+1000+100 = 1,102).

**왜 이렇게 쟀나.** 시간은 기계와 캐시에 따라 흔들리지만 SQL 문 수는 데이터 모양에서 결정적으로 나온다. 로컬 DB에서는 쿼리가 빨라서 시간만 보면 문제가 작아 보인다. 그래서 문 수를 주 지표로 쓰고, 시간은 전후 비교용으로만 쓴다.

**실무에서.** 고치기 전에 숫자를 남기면 "고쳤다"가 주장이 아니라 비교가 된다. 운영에서는 같은 원리로 요청당 쿼리 수를 로그나 APM에서 본다. N+1은 코드 리뷰로 놓치기 쉬워서, 핵심 화면은 쿼리 수 상한을 테스트로 고정해 두는 방법도 있다.

**검증.** `./gradlew performanceTest --tests "*QueryPerformanceBaselineTest"`로 표가 그대로 재현된다.

## 49. 컬렉션 fetch join은 페이징과 함께 쓰면 메모리에서 자른다

**문제.** N+1을 없앤다고 `join fetch o.orderItems`로 주문상품까지 한 번에 읽으면 쿼리는 1번이 된다. 그런데 여기에 페이징(20건씩)을 걸면 좋아 보이는 숫자 뒤에 비용이 숨는다.

**코드 (이렇게 하면 안 된다).**

```java
// 컬렉션 fetch join + 페이징
em.createQuery("select distinct o from Order o"
        + " join fetch o.user u"
        + " join fetch o.orderItems oi"
        + " join fetch oi.item i"
        + " where u.email = :email order by o.id desc", Order.class)
    .setParameter("email", email)
    .setMaxResults(20)          // 20건만 달라고 했다
    .getResultList();
```

**실제로 일어난 일.** SQL은 1문이지만, 주문 1000건에서 20건만 돌려주는데 **엔티티를 4,101개 읽었다**(주문 1,000 + 주문상품 3,000 + 상품 100 + 회원 1). 로그에 Hibernate 경고 `HHH90003004`(컬렉션 fetch와 페이징을 함께 써서 메모리에서 페이징한다)가 찍힌다.

| 단계 | 조건 | SQL 문 | 읽은 엔티티 | 반환 건수 |
| --- | --- | --- | --- | --- |
| 컬렉션 fetch join | 1000건, 전체 | 1 | 4,101 | 1,000 |
| 컬렉션 fetch join + 페이징 | 1000건, 페이지 20 | 1 | 4,101 | 20 |

**왜 그런가.** 주문 x 주문상품으로 행이 불어난 결과에서 SQL `LIMIT 20`은 "20개 주문"이 아니라 "20개 행"을 뜻한다. 행 단위로 자르면 주문이 중간에서 잘린다. 그래서 Hibernate는 전부 읽어 메모리에서 자른다. 주문이 늘수록 메모리와 시간이 그대로 늘어난다. 쿼리 수만 보면 함정이라서 읽은 엔티티 수(`getEntityLoadCount`)를 같이 재었다.

**실무에서.** 컬렉션 fetch join은 페이징이 없고 소량인 조회에만 쓴다. 페이징이 필요하면 다대일(ToOne)만 fetch join하고 컬렉션은 `default_batch_fetch_size`로 묶어 읽거나, 아예 화면용 DTO로 읽는다. 로그에 `HHH90003004`가 보이면 바로 고친다.

**검증.** `./gradlew performanceTest --tests "*OrderListStagesTest"`에서 "읽은 엔티티" 열이 페이징 유무와 상관없이 같은 값(4,101)인지 본다.

## 50. 주문 목록: 회원 fetch join + batch size, 그리고 DTO 조회 (QueryDSL)

**문제.** 페이징이 되면서도 쿼리 수가 주문 수에 비례하지 않아야 한다. 화면은 주문당 대표 상품 1개만 보여 주는데 주문상품 전체를 엔티티로 읽고 있었다. 이메일/상태 조건은 문자열 JPQL을 이어 붙여 만들었다.

**코드 변경 (전).**

```java
// OrderRepository.findAllByString (요약)
String jpql = "select o from Order o join o.user u";
if (orderSearch.getOrderStatus() != null) { jpql += " where o.status = :status"; }
if (StringUtils.hasText(orderSearch.getEmail())) { jpql += " and u.email = :email"; }  // where/and 조립을 손으로
return em.createQuery(jpql, Order.class).setMaxResults(1000).getResultList();          // 정렬 없음, 페이징 없음
```

**코드 변경 (후, 1): 지연 로딩을 묶어 읽는 안전망.**

```yaml
# application.yml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100   # 지연 로딩 때 id를 최대 100개씩 IN 쿼리 한 번으로
```

이 설정만으로 1,102문이 13문으로 줄었다(주문 1000건). 다만 1000건을 모두 읽는 한 문 수는 `1 + ceil(N/100) + ...`로 주문 수에 계속 비례한다.

**코드 변경 (후, 2): DTO 조회.** 회원은 조인, 대표 상품은 "주문상품 id가 가장 작은 것"을 서브쿼리로 고른다. 화면에 필요한 값만 담은 레코드로 한 번에 읽는다.

```java
// OrderQueryRepository.search
QOrderItem first = new QOrderItem("firstOrderItem");

List<OrderListRow> rows = queryFactory
    .select(Projections.constructor(OrderListRow.class,
        order.id, user.name, item.name, orderItem.orderPrice, orderItem.count,
        order.totalPrice.subtract(order.discountAmount), order.status, order.orderDate))
    .from(order)
    .join(order.user, user)
    .join(orderItem).on(orderItem.order.eq(order).and(orderItem.id.eq(
        JPAExpressions.select(first.id.min()).from(first).where(first.order.eq(order)))))
    .join(orderItem.item, item)
    .where(emailEq(search.getEmail()), statusEq(search.getOrderStatus()))   // null이면 조건이 빠진다
    .orderBy(order.id.desc())
    .offset(pageable.getOffset()).limit(pageable.getPageSize())
    .fetch();

private BooleanExpression emailEq(String email) {
    return StringUtils.hasText(email) ? user.email.eq(email) : null;
}
```

**결과 (같은 데이터, 트랜잭션 안에서 화면이 읽는 값까지 읽음).**

| 단계 | 조건 | SQL 문 | 읽은 엔티티 | 시간 |
| --- | --- | --- | --- | --- |
| 현재 코드 (batch 켠 상태) | 1000건, 전체 | 13 | 4,101 | 46.9ms |
| 컬렉션 fetch join + 페이징 | 1000건, 페이지 20 | 1 | 4,101 | 22.8ms |
| 회원 fetch join + batch | 1000건, 페이지 20 | 3 | 141 | 10.6ms |
| DTO (개수 쿼리 포함) | 1000건, 페이지 20 | 2 | 0 | 11.6ms |

실제 화면(`GET /orders`, 템플릿 렌더링 포함)은 1,102문에서 2문, 1,184ms에서 25.5ms로 줄었고, 주문 수가 10건이든 1000건이든 문 수와 시간이 거의 같다.

**왜 이렇게 고쳤나.**

- 회원 fetch join + batch(3문)와 DTO(2문)는 둘 다 페이징이 DB에서 된다. 이 규모에서 시간 차이는 오차 수준이다(10.6ms와 11.6ms). DTO를 택한 이유는 시간이 아니라 구조다. 엔티티를 읽지 않고(0개), 주문상품 3개 중 대표 1개만 읽고, 쿼리가 화면 요구에 고정되어 지연 로딩 설정에 영향을 받지 않는다.
- 선택 조건은 `where(조건1, 조건2)`에 null을 넘기면 그 조건이 빠지는 성질을 써서, 문자열 조립 대신 타입이 있는 코드로 바꿨다. 오타가 컴파일 에러가 된다.
- 인덱스는 새로 필요 없었다. EXPLAIN에서 `fk_orders_user` 인덱스를 뒤에서부터 읽어 filesort 없이 20건에서 멈췄다.

**실무에서.** 조회 화면은 엔티티가 아니라 DTO로 읽는 쪽이 대체로 안전하다. 엔티티를 읽으면 나중에 연관을 건드리는 코드 한 줄이 N+1을 다시 만든다. 대신 DTO는 화면이 바뀌면 쿼리도 바꿔야 하므로 변경이 잦은 화면은 batch size 안전망과 같이 둔다.

**검증.** `./gradlew performanceTest --tests "*OrderListStagesTest"`. 이 테스트는 DTO 결과가 엔티티로 읽은 첫 페이지와 같은 주문과 대표 상품인지도 단정한다.

---

*이 글은 book-lecture-shop 재설계를 AI(Claude)와 함께 진행하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드와 ADR 원본은 [저장소](https://github.com/jsy-codes/book-lecture-shop)에 있고, 수치는 로컬 Docker 환경의 측정값이라 절대값보다 전후 비교로 읽어 주세요.*
