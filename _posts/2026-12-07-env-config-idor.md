---
layout: post
title: "재설계 0-1: 환경 정리와 설정 분리, 그리고 주문 취소 IDOR"
date: 2026-12-07 10:18:51 +0900
categories: [book-lecture-shop, 보안]
description: "실행 권한, 커밋된 DB 파일, 하드코딩된 설정을 정리하고 주문 취소의 소유권 검사(IDOR)를 고친 기록."
tags: [Spring Security, IDOR, 환경설정]
render_with_liquid: false
---

> book-lecture-shop 재설계 시리즈 1/15. 개선 전 상태(태그 `v0-baseline`)에서 시작해 문제를 재현하고, 고치고, 숫자로 확인한 기록이다.

## 이 글을 읽는 법

이 글은 단계 0(정리와 보안 수정)의 커밋 12개를, 실제 코드가 어떻게 바뀌었는지 중심으로 정리한 것이다. 항목마다 순서는 같다: **문제 → 코드 변경(전/후) → 왜 그렇게 고쳤나 → 실무에서 쓰는 법 → 검증 방법**. 작업은 별도 브랜치에서 진행한 뒤 `main`에 병합했고, 개선 전 기준점은 태그 `v0-baseline`이다.

번호는 실제 히스토리 순서다.

| # | 변경 | 해시 | 종류 |
| --- | --- | --- | --- |
| 1 | gradlew 실행 권한 | 041e60e | 환경 |
| 2 | DB 파일 추적 해제, .gitignore | b89e6dc | 환경 |
| 3 | application.yml 환경변수화 | 76b3ff8 | 설정, 보안 |
| 4 | 도서 상세 삭제 폼 제거 | a78ab61 | 버그 |
| 5 | InitDB를 dev 프로파일로 한정 | bf02b57 | 설정, 보안 |
| 6 | 주문 취소 소유권 검사 (IDOR) | d548d36 | 보안 |
| 7 | 전체 회원 목록 노출 제거 | 6252f8b | 보안 |
| 8 | 중복 POST /orders 제거 | ea7dd7e | 정리 |
| 9 | CSRF 재활성화, /author 인가 | 976ae35 | 보안 |
| 10 | README 뼈대 | 4317c88 | 문서 |
| 11 | navbar 로그인/로그아웃 분기 | 3469aaf | 화면 |
| 12 | .gitattributes LF 규칙 | 1539b70 | 환경 |

## 1. gradlew 실행 권한 (041e60e)

**문제.** `gradlew`가 git에 `100644`(실행 권한 없음)로 저장돼 있어서, Mac/Linux/CI에서 `./gradlew`를 치면 `Permission denied`로 실패한다. Windows는 실행 권한 개념이 없어 로컬에서는 드러나지 않았다.

**코드 변경.** 파일 내용은 그대로이고 모드만 바뀐다.

```bash
git ls-files -s gradlew                  # 100644 ... gradlew
git update-index --chmod=+x gradlew      # 인덱스의 모드만 변경
git ls-files -s gradlew                  # 100755 ... gradlew
```

```diff
- 100644 gradlew
+ 100755 gradlew
```

**왜 이렇게 고쳤나.** `git update-index --chmod=+x`는 작업 폴더가 아니라 git 인덱스의 모드만 바꾼다. 그래서 실행 권한을 직접 줄 수 없는 Windows에서도 쓸 수 있다. 이 레포의 `.gitattributes`에는 `/gradlew text eol=lf`도 있어 줄바꿈도 LF로 고정된다. 셸 스크립트가 CRLF면 리눅스에서 `bad interpreter` 오류가 난다.

**실무에서.** Windows 개발자가 만든 레포에 CI를 처음 붙일 때 가장 흔한 첫 실패다. CI 설정에 `chmod +x ./gradlew` 단계를 넣는 건 임시방편이고, 레포의 모드를 고치는 게 근본 해결이다.

**검증.** `git show --stat HEAD`에 `mode change 100644 => 100755 gradlew`가 보이면 된다.

## 2. DB 파일 추적 해제와 .gitignore (b89e6dc)

**문제.** H2 DB 파일 두 개(`data.mv.db`, `data/book_lecture_db.mv.db`)가 레포에 커밋돼 있었다. 바이너리라 diff가 의미 없고, 앱을 실행할 때마다 바뀌어 충돌 후보가 되며, 시드 계정 같은 실제 데이터가 들어 있다.

**코드 변경.** 순서가 중요하다. 먼저 추적을 끊고, 그다음 `.gitignore`로 다시 추적되지 않게 막는다.

```bash
git rm --cached data.mv.db data/book_lecture_db.mv.db   # 추적만 해제, 작업 폴더의 파일은 남는다
```

```diff
 # .gitignore (맨 아래에 추가)
+### Local DB / secrets ###
+*.mv.db
+*.trace.db
+/data/
+.env
+.env.*
+!.env.example
```

**왜 이렇게 고쳤나.** `.gitignore`는 아직 추적되지 않는 파일에만 효과가 있다. 이미 커밋된 파일은 `.gitignore`에 적어도 계속 추적되므로 `git rm --cached`가 먼저다. `/data/`의 앞 `/`는 루트의 `data` 폴더만 뜻하고, `!.env.example`은 예외 규칙이라 예시 파일만 커밋할 수 있게 열어둔다. 과거 커밋에는 DB 파일이 남아 있지만, 연습용 시드 데이터라 히스토리를 다시 쓰지 않았다. `v0-baseline` 기준점 보존이 우선이었다.

**실무에서.** 비밀(키, 토큰, 비밀번호)이 한 번이라도 커밋됐다면 `.gitignore`로는 부족하다. 그 키를 폐기하고 새로 발급해야 한다. 히스토리에서 지워도(filter-repo) 이미 clone한 사람의 복사본에는 남기 때문이다.

**검증.** `git status`에서 두 파일이 `deleted:`(staged)로 보이고, `Untracked files`에는 나타나지 않는다. 마지막이 `.gitignore`가 동작한다는 증거다.

## 3. application.yml 환경변수화 (76b3ff8)

**문제.** DB 비밀번호 `1234`가 설정 파일에 그대로 적혀 있었고, 모든 환경에 `ddl-auto: create`(실행할 때마다 테이블 삭제 후 재생성)와 `show_sql: true`가 고정돼 있었다.

**코드 변경 (전).**

```yaml
spring:
  datasource:
    url: jdbc:h2:file:~/book_lecture_db
    username: sa
    password: 1234
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create
    properties:
      hibernate:
        show_sql: true
        format_sql: true
        dialect : org.hibernate.dialect.H2Dialect

logging.level:
  org.hibernate.SQL: debug
```

**코드 변경 (후).**

```yaml
spring:
  datasource:
    url: ${DB_URL:jdbc:h2:file:~/book_lecture_db}
    username: ${DB_USERNAME:sa}
    password: ${DB_PASSWORD:}
    driver-class-name: ${DB_DRIVER:org.h2.Driver}
  jpa:
    hibernate:
      ddl-auto: ${JPA_DDL_AUTO:create}
    properties:
      hibernate:
        show_sql: ${JPA_SHOW_SQL:false}
        format_sql: true
        dialect: ${JPA_DIALECT:org.hibernate.dialect.H2Dialect}

logging.level:
  org.hibernate.SQL: ${HIBERNATE_SQL_LOG_LEVEL:info}
```

**왜 이렇게 고쳤나.** `${변수:기본값}`은 환경변수가 있으면 그 값을, 없으면 기본값을 쓰라는 뜻이다. 로컬은 아무 설정 없이 돌아가고, CI와 운영은 환경변수만 바꿔 같은 코드를 쓴다. 비밀번호 기본값을 빈 문자열로 두어 코드에 비밀이 남지 않는다. `ddl-auto`는 동작을 바꾸지 않려고 기본값을 `create`로 두었고, 단계 1에서 Flyway와 `validate`로 바꾸는 것이 예정된 다음 단계다.

**실무에서.** 운영 DB 비밀번호는 환경변수나 시크릿 매니저로만 주입한다. `ddl-auto: create`나 `update`를 운영에 두면 데이터 손실 위험이 있다. 환경변수 이름(`DB_URL` 등)은 `.env.example`로 문서화한다.

**검증.** 실행했을 때 SQL 로그가 안 찍히고, 실행 구성에 `JPA_SHOW_SQL=true`를 넣으면 다시 찍힌다(직접 확인함). 기존 H2 파일은 비밀번호 `1234`로 만들어져 있어 한 번 삭제해야 한다. 그렇지 않으면 `Wrong user name or password`가 난다.

## 4. 도서 상세 삭제 폼 제거 (a78ab61)

**문제.** 관리자로 로그인해서 `/books/book-list/1`을 열면 Whitelabel 에러 페이지(500)가 뜬다. 일반 사용자는 멀쩡하다. 로그의 핵심은 이 두 줄이다.

```text
TemplateProcessingException: Exception evaluating SpringEL expression: "notice.id"
  (template: "post/books/book-detail" - line 27, col 31)
SpelEvaluationException: EL1007E: Property or field 'id' cannot be found on null
```

**원인 코드.** 공지사항 상세 화면에서 복사해 온 삭제 폼이 `book-detail.html`에 남아 있었다. 이 화면의 모델에는 `bookPost`만 있고 `notice`는 없어서 `notice.id`가 null이다. `th:if="${isAdmin}"`가 붙어 있어 관리자일 때만 이 식이 평가된다.

**코드 변경.** 완성되지 않은 폼 블록을 삭제했다.

```diff
-<form th:if="${isAdmin}"
-      th:action="@{/notices/{id}/delete(id=${notice.id})}"
-      method="post"
-      onsubmit="return confirm('정말 삭제하시겠습니까?');">
-    <button type="submit" class="btn btn-danger">삭제</button>
-</form>
```

**왜 이렇게 고쳤나.** 삭제 URL도 공지사항용(`/notices/.../delete`)이었고, `BookPostController`의 `@PostMapping("/{id}/delete")`는 `/books` 접두사가 없는 별개 경로라 어차피 연결돼 있지 않았다. 원래 완성되지 않은 기능이라, 도서 삭제는 단계 2의 도메인 재설계에서 제대로 만들기로 하고 일단 화면이 뜨게만 했다.

**실무에서.**

- 에러 메시지 읽는 법: `EL1007E ... on null`은 점(.) 앞의 객체가 null이라는 뜻이다. 로그의 `template: ... line N, col M`이 정확한 위치다.
- 템플릿은 컴파일할 때 모델 이름을 검사하지 않아서, 복붙 버그는 그 분기를 실제로 실행해야 드러난다. 권한별로 달라지는 화면(`th:if`)은 역할마다 한 번씩 열어보는 테스트가 필요하다.

**검증.** 관리자 계정으로 같은 URL이 열리고 책 상세가 보인다.

## 5. InitDB를 dev 프로파일로 한정 (bf02b57)

**문제.** 앱이 시작될 때 시드 계정(평문 비밀번호 포함)을 DB에 넣는 `InitDB`가 모든 환경에서 실행됐다. 운영 서버에 올려도 코드에 적힌 계정이 생긴다.

**코드 변경.**

```diff
 // InitDB.java
+import org.springframework.context.annotation.Profile;
 ...
+@Profile("dev")
 @Component
 @RequiredArgsConstructor
 public class InitDB {
 ...
+    @Profile("dev")
     @Component
     @Transactional
     @RequiredArgsConstructor
     static class InitService {
```

```diff
 # application.yml
 spring:
+  profiles:
+    default: dev
   datasource:
```

**왜 이렇게 고쳤나.**

- `@Profile("dev")`가 붙은 빈은 dev 프로파일이 활성일 때만 등록된다.
- 중첩 클래스 `InitService`는 자기만의 `@Component`가 있어 독립된 빈으로 스캔된다. 바깥 클래스의 `@Profile`은 안쪽으로 전파되지 않으므로 **둘 다** 붙여야 한다.
- `spring.profiles.default`는 프로파일을 아무것도 지정하지 않았을 때의 기본값이다. 이게 있어서 로컬에서 그냥 실행하는 방식은 그대로다. `active`를 지정하면 `default`는 무시된다.

**실무에서.** 운영은 `SPRING_PROFILES_ACTIVE=prod`처럼 명시한다. 시드 데이터, 디버그 엔드포인트, H2 콘솔 같은 개발 전용 기능은 전부 프로파일로 격리한다.

**검증.** 기본 실행은 시드 계정으로 로그인이 된다. 실행 구성에 `SPRING_PROFILES_ACTIVE=prod`를 넣고 실행하면 시드가 없어 로그인이 안 된다(직접 확인함). 확인 뒤에는 그 환경변수를 지운다.

## 6. 주문 취소 소유권 검사, IDOR (d548d36)

**문제.** `POST /orders/{orderId}/cancel`은 로그인만 했다면 누구든 다른 사람의 주문을 취소할 수 있었다. 컨트롤러는 `orderId`만 받고, 그 주문이 누구 것인지는 확인하지 않는다. 이런 취약점을 IDOR(안전하지 않은 직접 객체 참조)라고 부른다. URL의 ID(`/orders/3/cancel`)만 바꾸면 남의 데이터에 접근되는 유형이다.

**코드 변경 (전).**

```java
// OrderService
@Transactional
public void cancelOrder(Long orderId) {
    Order order = orderRepository.findById(orderId);
    order.cancel();
}

// OrderController
@PostMapping("/orders/{orderId}/cancel")
public String cancelOrder(@PathVariable("orderId") Long orderId) {
    orderService.cancelOrder(orderId);
    return "redirect:/orders";
}
```

**코드 변경 (후).**

```java
// OrderService
@Transactional
public void cancelOrder(Long orderId, Long requesterId) {
    Order order = orderRepository.findById(orderId);
    if (order == null) {
        throw new IllegalArgumentException("order not found: " + orderId);
    }
    // 주문자 본인만 취소할 수 있다
    if (!order.getUser().getId().equals(requesterId)) {
        throw new AccessDeniedException("본인의 주문만 취소할 수 있습니다.");
    }
    order.cancel();
}

// OrderController
@PostMapping("/orders/{orderId}/cancel")
public String cancelOrder(@AuthenticationPrincipal CustomUserDetails userDetails,
                          @PathVariable("orderId") Long orderId) {
    orderService.cancelOrder(orderId, userDetails.getUserId());
    return "redirect:/orders";
}
```

**왜 이렇게 고쳤나.**

- **인증과 인가는 다르다.** 인증은 "너 누구야"(로그인), 인가는 "너 이거 해도 돼"다. `anyRequest().authenticated()`는 인증만 확인했고 인가가 빠져 있었다.
- 요청자 ID는 URL이나 폼이 아니라 로그인 정보(`@AuthenticationPrincipal`)에서 가져온다. 사용자가 조작할 수 없는 값만 믿는다. `orderId`는 사용자가 마음대로 바꿀 수 있는 입력이다.
- 검사를 컨트롤러가 아니라 서비스에 둔다. 나중에 다른 컨트롤러나 스케줄러가 `cancelOrder`를 호출해도 검사가 빠지지 않는다.
- `order.getUser()`는 LAZY 프록시지만, ID만 읽으면 프록시를 초기화하지 않아 쿼리가 추가로 나가지 않는다.
- 프로젝트에 이미 있던 `GlobalExceptionHandler`가 `AccessDeniedException`을 받아 `error/alert.html`을 보여준다. 그래서 403 화면이 아니라 alert이 뜨고 이전 페이지로 돌아갔다.

**실무에서.**

- 리소스 ID가 URL이나 폼에 들어오는 모든 엔드포인트에서 "이 리소스가 이 사용자 것인가"를 확인한다. 코드 리뷰에서 가장 먼저 보는 항목 중 하나다.
- 대안으로 조회 쿼리에 소유자 조건을 함께 걸 수 있다(`findByIdAndUserId`). 남의 주문이면 존재 자체를 숨기고 404를 줄 수 있어서 더 안전하다. 이 프로젝트는 기존 `findById`를 유지하는 쪽을 고르고 검사를 추가했다.
- 단계 1의 통합 테스트에 "다른 사용자가 취소하면 거부된다"를 넣어 회귀를 막는다.

**검증.** 고치기 전에 일부러 뚫어본다. 계정 A로 로그인해 콘솔에서 계정 B의 주문 ID로 취소를 호출하면 성공해버렸다. 고친 뒤에는 "본인의 주문만 취소할 수 있습니다"가 뜨고 취소가 반영되지 않았다. 본인 주문 취소는 정상 동작했다(직접 확인함).

---

*이 글은 book-lecture-shop 재설계를 AI(Claude)와 함께 진행하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드와 ADR 원본은 [저장소](https://github.com/jsy-codes/book-lecture-shop)에 있고, 수치는 로컬 Docker 환경의 측정값이라 절대값보다 전후 비교로 읽어 주세요.*
