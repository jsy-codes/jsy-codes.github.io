---
layout: post
title: "재설계 2-2: 접근 확인을 수강권으로 바꾸며 만난 버그들"
date: 2026-12-12 09:19:26 +0900
categories: [book-lecture-shop, 도메인 설계]
description: "접근 확인 교체, enum 저장 방식, 404 처리, 필터 버그처럼 도메인을 바꾸다 드러난 작은 버그들을 하나씩 잡은 과정."
tags: [JPA, 버그, 마이그레이션]
render_with_liquid: false
---

> book-lecture-shop 재설계 시리즈 6/15. 개선 전 상태(태그 `v0-baseline`)에서 시작해 문제를 재현하고, 고치고, 숫자로 확인한 기록이다.

## 커밋 26: 에피소드 조회 인자 순서 버그 수정 (27dacb9)

**왜 이 커밋이 생겼나**: `hasAccess`를 바꾸는 작업 중 재생 컨트롤러 코드를 읽다가 발견했다. 접근 확인을 바꾸려면 그 뒤에 오는 코드를 정확히 알아야 해서 읽었다. 작업 범위 밖의 버그여서 별도 커밋으로 분리했다.

**문제 코드**

```java
// CourseEpisodeRepository: 첫 번째 인자가 episodeId
Optional<CourseEpisode> findByIdAndCourseId(Long episodeId, Long courseId);

// CourseEpisodeService (before): 이름은 (courseId, episodeId)인데 그대로 넘김 → 인자 순서가 뒤바뀔
return episodeRepository.findByIdAndCourseId(courseId, episodeId)

// after
return episodeRepository.findByIdAndCourseId(episodeId, courseId)
```

**무슨 문제가 생기나**

- `/courses/{c}/play/{e}`가 "id가 c인 에피소드이면서 강의 id가 e인 것"을 찾는다. 강의 ID와 에피소드 ID가 우연히 같은 개발 데이터(강의 1, 에피소드 1)에서는 정상처럼 보이고, 데이터가 늘면 "Episode not found"로 망가진다.
- 더 위험한 점: 접근 확인은 강의 c로 하고, 실제로 열리는 에피소드는 다른 강의 것이 될 수 있다. 인가 우회 가능성이다.

**왜 이런 버그가 생기나**: 타입이 같은 인자 두 개(`Long`, `Long`)라 컴파일러가 순서 실수를 못 잡는다. 파라미터 이름을 다르게 쓴 두 계층(서비스 `(courseId, episodeId)`, 리포지토리 `(episodeId, courseId)`)이 맞닿아 실수가 나왔다.

**실무에서 쓰는 방어**

- 같은 타입의 ID 여러 개를 받는 메서드는 순서를 일관되게 하고(항상 상위 개념 → 하위 개념), 호출할 때 두 인자가 맞는지 눈으로 한 번 더 확인한다.
- 테스트 데이터를 만들 때 서로 다른 ID가 되게 한다. 여기서는 강의 A/B와 에피소드 A-1/B-1을 새로 만들어, 두 ID가 우연히 같아서 버그가 가려지는 일을 피했다.
- "정상 케이스가 되는가"와 "잘못된 조합이 거부되는가"를 둘 다 테스트한다.

**테스트**(`CoursePlayerIntegrationTest`)

- 구매한 강의 A의 에피소드는 URL의 ID에 맞게 재생된다(수정 전에는 이 테스트가 실패한다).
- 구매한 강의 URL에 다른 강의의 에피소드 ID를 넣으면 재생되지 않는다.
- 알려진 한계: 잘못된 조합이 지금은 `IllegalArgumentException`(화면에는 500)으로 끝난다. 단계 2의 예외 처리 정리에서 404로 바꾼다.

## 커밋 27: 접근 확인을 수강권 조회로 교체 (48e8796)

**before: 요청마다 주문에서 계산**

```java
// ItemCourseService
public boolean hasAccess(Long userId, Long courseId) {
    List<Long> itemIds = itemCourseRepository.findItemIdsByCourseId(courseId);          // 쿼리 1: 강의에 연결된 책 ID들
    return orderRepository.existsByUserIdAndCourseId(userId, itemIds);                  // 쿼리 2: orders JOIN order_item JOIN item
}
```

**after: 수강권 한 건 조회**

```java
// EnrollmentRepository
@Query("select count(e) > 0 from Enrollment e" +
        " where e.user.id = :userId and e.course.id = :courseId" +
        " and e.status = com.jsy_codes.book_lecture_shop.domain.course.EnrollmentStatus.ACTIVE" +
        " and (e.expiresAt is null or e.expiresAt > :now)")
boolean existsActive(Long userId, Long courseId, LocalDateTime now);

// EnrollmentService
@Transactional(readOnly = true)
public boolean hasAccess(Long userId, Long courseId) {
    return enrollmentRepository.existsActive(userId, courseId, LocalDateTime.now());
}

// CourseViewController
if (!enrollmentService.hasAccess(user.getUserId(), courseId)) {
    throw new AccessDeniedException("No access to this course");
}
```

**달라진 점**

- 쿼리 2개(테이블 3개 조인)가 `(user_id, course_id)` 유니크 인덱스로 한 번에 끝난다. 플레이어 화면이 열릴 때마다 실행되는 경로라 중요하다. 실제 실행 계획과 속도 측정은 단계 5에서 한다(지금은 평가하지 않았다).
- 기간 만료가 쿼리에 반영된다(`expiresAt`). 예전 방식으로는 만료를 표현할 방법이 없었다.
- `existsActive`는 `count(e) > 0` 형태로 판단한다. 행 전체를 읽지 않고 존재 여부만 본다.
- `now`를 파라미터로 받는다. 쿼리 안에서 DB 시간(`NOW()`)을 쓰지 않아 애플리케이션과 시간 기준이 같고 테스트하기 쉽다.
- 호출하는 쪽(컨트롤러)만 알고 있는 지점이 `hasAccess` 한 곳이었다. 밖에서는 내부 계산 방식이 바뀔는지 몰라도 되고, 이는 가장 단순한 원칙(호출하는 쪽에 영향을 최소화)이 지켜진 결과다.

**정리한 것**

- `ItemCourseService.hasAccess`와 더 이상 쓰지 않는 `OrderRepository` 의존성을 삭제했다. 쓰지 않는 의존성은 나중에 바꾸기 어렵게 만드는 낙서다.
- `OrderRepository.existsByUserIdAndCourseId`는 수강권 회수 시 "다른 유효 구매가 남았는지" 확인하는 데 계속 쓴다. 삭제하지 않는다.

**테스트**

- `EnrollmentAccessIntegrationTest`: 구매자만 접근 가능, 취소 후 접근 불가, 만료가 미래면 접근 가능·과거면 불가(상태가 ACTIVE여도).
- `CoursePlayerIntegrationTest`: 구매하지 않은 강의는 재생 거부(알림), 주문 취소 후 재생 거부.

**실무 포인트**

- 대규모 리팩터링은 구조 추가(23) → 데이터 이관(24) → 쓰기 경로 연결(25) → 읽기 경로 교체(27) 순으로 한 단계씩 진행했다. 마지막 교체 커밋만 되돌리면 이전 상태로 복원된다.
- 읽기 경로를 바꾸기 전에 쓰기 경로가 이미 데이터를 채우고 있어야 한다. 순서가 어긋나면 적용 직후부터 사용자가 영향을 받는다.

**검증 방법**: `./gradlew test`에서 모두 통과하는지 확인한다(예상 새 테스트 7개). 확인 결과: 27개 모두 통과했다.

## 커밋 28: categoryType을 숫자가 아닌 문자열로 저장 (V4)

**문제**: `BookPost.categoryType`에 `@Enumerated`가 없어 enum이 순서 번호(0, 1)로 저장됐다. 나중에 enum 중간에 값을 넣거나 순서를 바꾸면 DB에 이미 있는 0, 1의 뜻이 조용히 바뀐다. 에러도 나지 않아서 찾기 어렵다.

**코드 변경 (전 → 후)**

```java
// before
private CategoryType categoryType;

// after
@Enumerated(EnumType.STRING)
private CategoryType categoryType;
```

엔티티만 바꾸면 기존 데이터(0, 1)를 읽을 때 오류가 나므로 마이그레이션이 필요하다. 이미 적용된 V1은 고치지 않고 V4를 새로 만든다.

```sql
-- V4__book_post_category_type_to_enum.sql
ALTER TABLE book_post DROP CHECK chk_book_post_category_type;   -- 옛 컬럼을 참조하는 제약을 먼저 지운다

ALTER TABLE book_post
    ADD COLUMN category_type_new ENUM('INFO_PROCESS', 'SQLD') NULL;

UPDATE book_post
SET category_type_new = CASE category_type
                            WHEN 0 THEN 'INFO_PROCESS'
                            WHEN 1 THEN 'SQLD'
                            ELSE NULL
    END;

ALTER TABLE book_post DROP COLUMN category_type;
ALTER TABLE book_post
    CHANGE COLUMN category_type_new category_type ENUM('INFO_PROCESS', 'SQLD') NULL;
```

**왜 이렇게 했나**

- 컬럼 타입을 한 번에 바꾸지 않고 "새 컬럼 추가 → 값 변환 → 옛 컬럼 삭제 → 이름 변경" 순서로 간다. 중간에 값을 변환해야 하기 때문이고, MySQL의 DDL은 트랜잭션이 되지 않아서 각 단계가 끝나는 대로 확정되므로 단계를 작게 나눠야 실패 지점을 알 수 있다.
- `CASE`의 매핑 순서는 `CategoryType`의 선언 순서(INFO\_PROCESS=0, SQLD=1)와 같아야 한다. 이 매핑이 틀리면 모든 글의 카테고리가 뒤바뀐다.
- Hibernate 6은 `@Enumerated(STRING)`을 MySQL에서 `ENUM(...)`으로 만들고 값을 알파벳순으로 나열한다. 그래서 `ENUM('INFO_PROCESS','SQLD')`로 맞췄고, `ddl-auto: validate`가 이걸 검사한다.

**테스트 설계 (중요)**: 빈 DB에서 V1\~V4가 한 번에 실행되면 "기존 데이터 변환"은 검증되지 않는다. 그래서 같은 컨테이너 안에 `migration_test` DB를 따로 만들어 `target("3")`까지만 적용하고, 옛 형식 행(0, 1, NULL)을 넣은 뒤 V4를 적용해서 `INFO_PROCESS`, `SQLD`, NULL이 되는지 확인한다.

```java
Flyway.configure().dataSource(url, "root", password).target("3").load().migrate();
// 옛 형식 데이터 삽입: category_type = 0, 1, NULL
Flyway.configure().dataSource(url, "root", password).load().migrate();   // V4 적용
assertThat(categoryOf(st, 101)).isEqualTo("INFO_PROCESS");
```

**실무 포인트**: 컬럼을 바꾸는 배포는 "추가(expand) → 이관 → 삭제(contract)" 순서로 나누는 것이 안전하다. 배포 중에 옛 코드와 새 코드가 함께 떠 있어도 깨지지 않게 하려는 방식이다. 데이터 변환 마이그레이션은 반드시 옛 형식 데이터를 넣고 돌려보는 테스트가 있어야 한다.

**검증 방법**: `./gradlew test`에서 새 테스트 1개를 포함해 모두 통과하는지 확인한다. 확인 결과: 28개 모두 통과했다.

## 커밋 29: 없는 대상 요청을 500이 아니라 404로 처리

**문제**: 없는 상품을 주문하거나 다른 강의의 회차 ID를 넣으면 서비스가 `RuntimeException`/`IllegalArgumentException`을 던져 500이 됐다. "서버가 고장 났다"와 "없는 것을 달라고 했다"를 구분할 수 없고, 모니터링에도 정상 요청이 오류로 잡힌다. 커밋 20의 테스트 실패가 이 문제의 단서였다.

**코드 변경 (전 → 후)**

```java
// OrderService (before)
Item item = itemRepository.findById(itemId)
        .orElseThrow(() -> new RuntimeException("item not found"));

// OrderService (after)
Item item = itemRepository.findById(itemId)
        .orElseThrow(() -> new ResourceNotFoundException("상품", itemId));
```

```java
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String resource, Object id) {
        super(resource + "을(를) 찾을 수 없습니다. id=" + id);
    }
}
```

예외를 상태 코드로 바꾸는 일은 한 곳(`GlobalExceptionHandler`)에서만 한다.

```java
@ExceptionHandler(ResourceNotFoundException.class)
@ResponseStatus(HttpStatus.NOT_FOUND)
public String handleNotFound(ResourceNotFoundException e, Model model) {
    model.addAttribute("errorMessage", e.getMessage());
    return "error/404";
}

// 재고 부족은 서버 오류가 아니라 요청이 현재 상태와 충돌하는 것 -> 409
@ExceptionHandler(NotEnoughStockException.class)
@ResponseStatus(HttpStatus.CONFLICT)
public String handleNotEnoughStock(NotEnoughStockException e, Model model) { ... }
```

**함께 잡은 것**: `cancelOrder(Long)`은 주문이 없으면 `findById`가 null을 돌려줘 `NullPointerException`이 났다. 이제 404로 처리된다. 상품·강의·회차·주문·책 게시글의 "없음"을 모두 이 예외로 바꿈다(QnA·공지 게시글은 아직 그대로).

**왜 이렇게 했나**

- 예외 이름이 의미를 가지면 핸들러가 상태 코드를 고를 수 있다. `RuntimeException` 하나로 던지면 이유를 구분할 방법이 없다.
- 세 개를 나눌 때 기준: 없는 대상 → 404, 요청이 현재 상태와 충돌 → 409, 서버 오류 → 500.
- `AccessDeniedException`은 기존 테스트가 상태 200 + 알림 페이지를 전제로 하니 이번에는 바꾸지 않았다(남은 과제).

**테스트**: 기존 "다른 강의의 회차" 테스트는 예외 메시지 확인에서 상태 404와 `error/404` 뷰 확인으로 바꿨다. `NotFoundHandlingIntegrationTest`가 없는 상품 주문과 없는 주문 취소가 404인지 확인한다.

**실무 포인트**: 4xx는 클라이언트 요청의 문제, 5xx는 서버의 문제로 나눠야 알림과 장애 지표가 의미를 가진다. 예외→상태 매핑을 한 곳에 두면 새 예외를 추가할 때 여기만 보면 된다.

**검증 방법**: `./gradlew test`에서 모두 통과하는지 확인한다. 확인 결과: 30개 모두 통과했다.

## 커밋 30: 카테고리 필터가 동작하지 않던 문제 수정

**문제**: 카테고리 관련 불일치가 세 곳에 있었다. 이름이 다른 파라미터는 컴파일러도 스프링도 오류로 말해주지 않고 그냥 무시된다.

- `/books`가 `categoryType` 파라미터를 받기만 하고 쓰지 않아, 어떤 카테고리를 눌러도 전체 목록이 나왔다.
- 링크는 `?category=...`로 걸려 있어 컨트롤러의 `categoryType`과 이름이 달랐다(도서 목록, 강의 목록, 내비바).
- 도서 글쓰기 폼의 select가 `name="categoryId"`, 값 `1`/`2`였다. DTO 필드는 `category`(enum)라서 카테고리가 항상 null로 저장됐다.

**코드 변경 (전 → 후)**

```html
<!-- book-list.html, author-course-list.html, navbar.html -->
<a th:href="@{/books(category='SQLD')}">        <!-- before -->
<a th:href="@{/books(categoryType='SQLD')}">    <!-- after  -->

<!-- book-write-form.html -->
<select name="categoryId"> <option value="2">SQLD          <!-- before -->
<select name="category">   <option value="SQLD">SQLD      <!-- after  -->
```

```java
// BookPostController (before): categoryType을 받아놓고 사용하지 않음
notices = bookPostService.findActiveBookPosts(pageable);

// after
notices = bookPostService.findActiveBookPosts(categoryType, pageable);
```

```java
// BookPostRepository (추가)
@Query("""
    SELECT bp FROM BookPost bp
    WHERE bp.deletedAt IS NULL AND bp.categoryType = :categoryType
    ORDER BY bp.createdAt DESC
    """)
Page<BookPost> findActiveBookPostsByCategoryType(@Param("categoryType") CategoryType categoryType, Pageable pageable);
```

카테고리가 없을 때는 기존 전체 조회를 쓴다. null 파라미터를 JPQL 한 중로 처리하지 않고 쿼리를 두 개로 나눈 이유는, Hibernate 6에서 null enum 파라미터의 타입 추론이 불확실할 수 있어서이다.

**테스트 실패에서 배운 점**: 처음 쓴 테스트가 `SpelEvaluationException: Property or field 'price' cannot be found`로 실패했다. 목록 템플릿이 `post.book.price`를 읽는데 테스트가 책 없이 `BookPost`만 저장해 `book`이 null이었다. 앱의 버그가 아니라 테스트 데이터가 현실과 달랐던 것이라, 테스트 데이터를 실제 글처럼 책을 연결해 만들도록 고쳤다. 화면까지 렌더링하는 MockMvc 테스트에서는 템플릿이 읽는 값도 테스트 데이터에 있어야 한다.

**실무 포인트**: 파라미터 이름 불일치는 컴파일러가 못 잡으므로 "카테고리를 주면 해당 글만 보인다"를 MockMvc 테스트로 고정해두는 것이 가장 싸다(`BookPostCategoryIntegrationTest`).

**검증 방법**: `./gradlew test`에서 모두 통과하는지 확인한다. 확인 결과: 31개 모두 통과했다.

---

*이 글은 book-lecture-shop 재설계를 AI(Claude)와 함께 진행하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드와 ADR 원본은 [저장소](https://github.com/jsy-codes/book-lecture-shop)에 있고, 수치는 로컬 Docker 환경의 측정값이라 절대값보다 전후 비교로 읽어 주세요.*
