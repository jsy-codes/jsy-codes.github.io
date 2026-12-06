---
layout: post
title: "재설계 5-2: 인덱스, keyset 페이징, 응답 크기"
date: 2027-01-02 10:12:49 +0900
categories: [book-lecture-shop, 성능]
description: "인덱스를 추가했는데 오히려 느려진 원인을 EXPLAIN으로 찾고, keyset 페이징과 응답 크기 문제를 다룬 기록."
tags: [인덱스, keyset 페이징, EXPLAIN]
render_with_liquid: false
---

> book-lecture-shop 재설계 시리즈 14/15. 개선 전 상태(태그 `v0-baseline`)에서 시작해 문제를 재현하고, 고치고, 숫자로 확인한 기록이다.

## 51. 인덱스를 추가했는데 오히려 느려졌다: EXPLAIN은 실제 SQL로 본다

**문제.** 도서 글 목록(`/books`)은 글이 30만 개가 되자 첫 페이지가 397ms였다. 삭제되지 않은 글을 최신순으로 읽는 쿼리라서 `post(deleted_at, created_at)` 인덱스를 추가했는데(V12), 오히려 느려졌다(첫 페이지 720ms → 936ms).

**처음 본 EXPLAIN (틀렸다).** 인덱스를 잘 탄다고 나왔다.

```sql
explain select bp.id from book_post bp join post p on p.id = bp.id
where p.deleted_at is null order by p.created_at desc, p.id desc limit 10 offset 150000
-- p  ref  idx_post_deleted_at_created_at  Backward index scan; Using index
```

**원인.** 위는 내가 손으로 쓴 SQL이다. Hibernate가 실제로 보낸 SQL은 달랐다. 측정 도구가 Hibernate가 보낸 SQL을 그대로 모으게 해서(`StatementInspector`) 확인했다.

```sql
select bp1_0.id, bp1_1.title, ... from book_post bp1_0
  join post bp1_1 on bp1_0.id = bp1_1.id join item b1_0 on ...
where bp1_1.deleted_at is null
order by bp1_1.created_at desc, bp1_0.id desc limit ?
-- bp1_1  ref  idx_post_deleted_at_created_at  Using index condition; Using temporary; Using filesort
```

정렬 기준이 `post.created_at`(부모 테이블)과 `book_post.id`(자식 테이블)에 걸쳐 있다. `BookPost`가 JOINED 상속이라 QueryDSL/JPQL의 `bookPost.id`는 자식 테이블의 id가 되기 때문이다. 두 테이블에 걸친 정렬은 인덱스 순서로 처리할 수 없어서 인덱스가 있어도 `Using temporary; Using filesort`가 남는다. 게다가 인덱스를 타면 제목과 내용을 읽으려고 행마다 조회까지 해서 인덱스 없을 때보다 느려졌다.

**코드 변경 (전 → 후).** 목록 쿼리를 정렬 컬럼이 모두 `post`에 있는 직접 SQL로 바꿨다.

```java
// 전: QueryDSL (ORDER BY가 post.created_at + book_post.id)
.orderBy(bookPost.createdAt.desc(), bookPost.id.desc())

// 후: 직접 SQL (ORDER BY가 모두 post)
private static final String SELECT = "select bp.id, p.title, p.content, bp.book_image_url, i.price, i.stock_quantity, p.created_at "
    + "from post p join book_post bp on bp.id = p.id join item i on i.item_id = bp.book_item_id "
    + "where p.deleted_at is null";
private static final String ORDER = " order by p.created_at desc, p.id desc";
```

| 방식 | 인덱스 없음 | 인덱스 있음 |
| --- | --- | --- |
| keyset, QueryDSL (깊은 페이지) | 221ms | 238ms |
| keyset, 직접 SQL (깊은 페이지) | 84ms | **1.2ms** |
| keyset, 직접 SQL (SQLD 필터, 깊은 페이지) | 80ms | **1.8ms** |

같은 keyset 조건과 같은 결과인데 쿼리 작성 방식만 달라서 약 180배 차이(221ms → 1.2ms)가 났다. 인덱스는 처음부터 필요했고, 쿼리가 그 인덱스를 쓸 수 있는 모양이어야 효과가 있었다.

**왜 이렇게 고쳤나.** 정렬 컬럼을 한 테이블로 모으면 `(deleted_at, created_at)` 인덱스를 뒤에서부터 읽으며 정렬 없이 11행만 읽고 멈춘다. QueryDSL로 `post.id`를 정렬에 쓰는 방법(부모 엔티티에서 시작)도 있지만 이번에는 시도하지 않았다. 직접 SQL로 정확히 통제하는 쪽을 택하고, 왜 그랬는지를 `BookPostQueryRepository` 주석과 ADR-0004에 남겼다.

**실무에서.** 쿼리 빌더는 편하지만 DB로 나가는 SQL은 우리가 쓴 게 아니다. 느리면 EXPLAIN을 손으로 쓴 쿼리가 아니라 로그나 인스펙터로 모은 실제 SQL로 본다. 상속 매핑(JOINED)에서는 id가 자식 테이블의 것이 되는 점, 정렬과 필터 컬럼이 서로 다른 테이블에 있으면 한 인덱스로 묶을 수 없다는 점을 기억해 둔다.

**검증.** `./gradlew performanceTest --tests "*BookListStagesTest"`는 운영 SQL과 같은 모양의 쿼리를 EXPLAIN하고, 세 방식(엔티티, offset DTO, keyset)이 같은 글을 같은 순서로 돌려주는지 단정한다. 실행 계획에서 `Using temporary; Using filesort`가 없고 `Backward index scan`이 보이면 정렬이 인덱스로 처리되는 것이다. (원인을 찾을 때 쓴 "Hibernate가 보낸 SQL 수집" 코드는 진단이 끝나 레포에서 지웠고, ADR-0004에 결과만 남겼다.)

## 52. offset 페이징과 keyset 페이징

**문제.** `limit 10 offset 150000`은 앞의 15만 행을 읽고 버린 뒤 10행을 돌려준다. 페이지가 깊을수록 비용이 늘고, `Page`는 전체 개수를 세는 쿼리도 따로 보낸다. 그리고 정렬 기준이 `created_at` 하나뿐이면 같은 시각의 글이 페이지 사이에서 중복되거나 빠질 수 있다.

**코드 변경 (전).**

```java
// BookPostRepository: offset 방식 + 개수 쿼리, 정렬 기준에 id가 없다
@Query("SELECT bp FROM BookPost bp WHERE bp.deletedAt IS NULL ORDER BY bp.createdAt DESC")
Page<BookPost> findActiveBookPosts(Pageable pageable);
```

**코드 변경 (후).** 앞 페이지의 마지막 글의 (작성 시각, id)를 커서로 쓰고, 그보다 뒤의 글만 읽는다.

```java
// 커서: 정렬 기준 (created_at desc, id desc)의 마지막 글 위치
public record BookPostCursor(LocalDateTime createdAt, Long id) {
    public String encode() { return createdAt + "_" + id; }   // URL에 담는다: ?cursor=...
}

// BookPostQueryRepository.searchAfter (요약)
sql.append(" and p.created_at <= ? and (p.created_at < ? or (p.created_at = ? and p.id < ?))");
sql.append(" order by p.created_at desc, p.id desc limit ?");   // size + 1개를 읽어 다음 페이지가 있는지 본다
```

| 위치 | offset + DTO | keyset (직접 SQL, 인덱스 있음) |
| --- | --- | --- |
| 첫 페이지 | 991ms | 0.9ms |
| 깊은 페이지 (offset 150,000) | 1,030ms | 1.2ms |
| SQLD 깊은 페이지 (offset 75,000) | 1,030ms | 1.8ms |

(offset 쪽은 QueryDSL로 쓴 쿼리 + 개수 쿼리 기준이라 직접 SQL로 바꾼 keyset과 쓰기 방식이 다르다. 쓰기 방식 차이는 51번에서 따로 본다. 직접 SQL의 offset 버전은 재지 않았다.)

**왜 이렇게 고쳤나.**

- keyset은 "이 글보다 뒤"를 인덱스에서 바로 찾으므로 읽는 양이 깊이와 무관하고, 개수 쿼리가 없다.
- 정렬 기준에 `id`를 더한 이유는 같은 `created_at`의 글 순서를 결정적으로 만들려는 것이다. 이게 없으면 커서가 가리키는 위치가 모호해진다. 같은 시각의 글 25개를 10개씩 넘겨도 중복과 누락이 없는지 테스트(`BookPostKeysetIntegrationTest`)로 확인했다.
- 앞의 `created_at <=` 조건은 논리적으로 중복이지만, 옵티마이저가 범위를 시작 위치부터 읽도록 돕는다.
- 대가: "n 페이지로 점프"를 포기한다. 목록 화면은 "다음" 버튼만 둔다.

**실무에서.** 피드, 로그, 타임라인처럼 앞에서부터 넘기는 화면은 keyset이 맞다. 관리자 화면처럼 특정 페이지 번호로 이동해야 하면 offset을 유지하되 깊은 페이지는 제한한다. 커서는 URL로 노출되므로 내부 값(여기서는 시각과 id)이 드러나도 괜찮은지, 형식이 틀리면 첫 페이지로 취급하는지(`parseOrNull`) 정한다.

**검증.** `./gradlew test`의 `BookPostKeysetIntegrationTest`(같은 시각 글 25개, 커서 인코딩), `./gradlew performanceTest --tests "*BookListStagesTest"`의 offset과 keyset 비교.

## 53. 주문 폼: 쿼리가 아니라 응답 크기가 문제인 경우

**문제.** `GET /orders/new`는 `findAll()`로 모든 상품 엔티티를 읽어 드롭다운으로 내려보낸다. 쿼리는 1개라 N+1은 없다. 상품이 5,001개면 응답이 304,457자가 된다.

**코드 변경 (전).**

```java
@GetMapping("/orders/new")
public String createForm(Model model) {
    List<Item> items = itemService.findItems();   // 모든 상품 엔티티 (재고, 가격, @Version 포함)
    model.addAttribute("items", items);
    return "order/orderForm";
}
```

**코드 변경 (후).** 드롭다운에 필요한 id와 이름만, 이름순 200개까지 읽는다. 구매하기 버튼이 넘기는 `itemId`의 상품은 200개 밖이어도 맨 앞에 넣는다.

```java
// ItemRepository
@Query("select new com.jsy_codes.book_lecture_shop.repository.ItemOption(i.id, i.name) from Item i order by i.name, i.id")
List<ItemOption> findOptions(Pageable pageable);

// ItemService
public List<ItemOption> findOrderOptions(Long selectedItemId) {
    List<ItemOption> options = new ArrayList<>(itemRepository.findOptions(PageRequest.of(0, ORDER_OPTION_LIMIT)));
    if (selectedItemId != null && options.stream().noneMatch(o -> o.id().equals(selectedItemId))) {
        itemRepository.findById(selectedItemId)
            .ifPresent(item -> options.add(0, new ItemOption(item.getId(), item.getName())));
    }
    return options;
}
```

| 상품 수 |  | 시간 | 응답 크기 |
| --- | --- | --- | --- |
| 5,001개 | 개선 전 | 42.3ms | 304,457자 |
| 5,001개 | 개선 후 | 31.0ms | 13,533자 |
| 101개 | 개선 전 | 13.2ms | 7,353자 |
| 101개 | 개선 후 | 17.6ms | 7,219자 |

**왜 이렇게 고쳤나.**

- 이 개선의 효과는 응답 크기다. 상품이 많아도 200개 분량(약 1만 3천 자)으로 일정하다. 101개일 때 시간이 늘어난 것은 측정 오차 수준이라 근거로 쓰지 않는다.
- 엔티티 대신 `(id, 이름)`만 읽는 레코드(`ItemOption`)를 쓰면 영속성 컨텍스트에 상품을 올리지 않는다.
- 상한만 두면 상한 밖 상품을 주문할 수 없게 되므로, 상세 화면에서 `itemId`로 넘어온 상품은 항상 포함한다. 상한 밖 상품을 이름으로 찾는 검색은 만들지 않았다.

**실무에서.** 드롭다운이나 목록에 "전부"를 내려보내는 코드는 데이터가 쌓일수록 느려진다. 선택지가 많아질 수 있으면 검색(자동완성)이나 상세 화면 연결로 바꾼다. 상한은 화면 설계의 결정이라 코드에 이름 붙은 상수로 둔다.

**검증.** `OrderFormOptionsIntegrationTest`가 상품 205개를 만들어 선택지가 200개로 잘리는지, `?itemId=`로 넘어온 상품이 맨 앞에 `selected`로 들어오는지 확인한다.

## 단계 5 정리

쿼리 성능을 화면별로 "측정 → 원인 → 고침 → 재측정"으로 닫았다. 근거는 레포의 ADR-0004에 있다.

| 화면 | 문제 | 해결 | 근거 |
| --- | --- | --- | --- |
| 주문 목록 | N+1(1,102문), 페이징 없음 | DTO 조회 + 20건 페이징 | 2문, 1,184ms → 25.5ms |
| 도서 글 목록 | 전체 스캔, 인덱스를 못 쓰는 쿼리 | V12 인덱스 + keyset + 직접 SQL | 깊은 페이지 약 1ms |
| 주문 폼 | 상품 전부를 내려보냄 | id와 이름만 200개 + 선택 상품 유지 | 응답 304,457자 → 13,533자 |

**이 단계에서 배운 것.**

- 쿼리 수만 보지 말고 읽은 엔티티 수도 잰다. 컬렉션 fetch join + 페이징은 쿼리가 1개여도 메모리에서 자른다(49번).
- 인덱스를 추가해도 쿼리 빌더가 만든 SQL이 그것을 못 쓰면 오히려 느려질 수 있다. EXPLAIN은 실제로 DB에 보낸 SQL로 본다(51번).
- 시간 차이가 오차 수준인 개선은 시간이 아니라 구조(엔티티 수, 응답 크기, 문 수가 데이터 양과 무관한가)로 설명한다(50번, 53번).
- 깊은 페이지는 offset 대신 keyset으로 푼다. 대가는 "n 페이지로 점프"를 포기하는 것이다(52번).

**남은 과제.** 장바구니 화면의 상품 목록(`findAll()`), 운영 코드에서 쓰지 않고 측정 비교용으로만 남은 `findAllByString`과 `BookPostRepository`의 옛 JPQL, 드문 카테고리의 도서 글 목록(한 인덱스로 합칠 수 없음). 측정은 로컬 Docker MySQL, 단일 머신, 캐시가 따뜻한 상태라 운영 수치와는 다르다.

**다음 단계 6.** 수강권과 진도(YouTube IFrame, Redis write-behind).

---

*이 글은 book-lecture-shop 재설계를 AI(Claude)와 함께 진행하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드와 ADR 원본은 [저장소](https://github.com/jsy-codes/book-lecture-shop)에 있고, 수치는 로컬 Docker 환경의 측정값이라 절대값보다 전후 비교로 읽어 주세요.*
