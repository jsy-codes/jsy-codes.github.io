---
layout: post
title: "재설계 0-2: 회원 목록 노출 제거, CSRF 재활성화, 그리고 점검 체크리스트"
date: 2026-12-09 09:14:56 +0900
categories: [book-lecture-shop, 보안]
description: "전체 회원 목록 노출, 중복 엔드포인트, CSRF와 역할 기반 인가를 고치고 새 레포를 받았을 때 쓰는 점검표를 만들었다."
tags: [CSRF, 인가, 체크리스트]
render_with_liquid: false
---

> book-lecture-shop 재설계 시리즈 2/15. 개선 전 상태(태그 `v0-baseline`)에서 시작해 문제를 재현하고, 고치고, 숫자로 확인한 기록이다.

## 7. 전체 회원 목록 노출 제거 (6252f8b)

**문제.** `GET /order`(주문 화면)가 `userService.findUsers()`로 가입한 전체 회원을 조회해 "주문회원" 드롭다운에 내려줬다. 로그인한 아무 사용자나 다른 회원의 이름을 전부 볼 수 있었다. 그런데 이 드롭다운은 아무 일도 하지 않았다. `POST /order`는 폼의 `userId`를 받지 않고 `@AuthenticationPrincipal`로 로그인 사용자를 쓰기 때문에, 선택한 값이 서버에서 버려졌다.

**코드 변경 (전).**

```java
@GetMapping("/order")
public String createForm(Model model) {
    List<User> users = userService.findUsers();
    List<Item> items = itemService.findItems();

    model.addAttribute("users", users);
    model.addAttribute("items", items);
    return "order/orderForm";
}
```

**코드 변경 (후).**

```java
@GetMapping("/order")
public String createForm(Model model) {
    List<Item> items = itemService.findItems();

    model.addAttribute("items", items);
    return "order/orderForm";
}
```

더 이상 쓰이지 않는 `private final UserService userService;` 필드와 `User`, `UserService` import도 지웠다. `@RequiredArgsConstructor`는 `final` 필드로 생성자를 만들기 때문에 생성자는 따로 고칠 게 없다. 템플릿에서는 "주문회원" 블록을 지웠다.

```diff
 // order/orderForm.html
-<div class="form-group">
-    <label for="user">주문회원</label>
-    <select name="userId" id="user" class="form-control">
-        <option value="">회원선택</option>
-        <option th:each="user : ${users}"
-                th:value="${user.id}"
-                th:text="${user.name}" />
-    </select>
-</div>
```

**왜 이렇게 고쳤나.**

- **최소 노출 원칙.** 화면이나 응답에는 그 기능에 필요한 데이터만 내려보낸다. 쓰이지 않는 데이터는 지금은 안전해 보여도 나중에 사고가 된다. 누군가 `user.name` 대신 `user.email`을 출력하는 순간 개인정보 유출이 된다.
- **서버가 믿을 값.** "누가 주문하는가"는 사용자가 고르는 입력이 아니라 서버가 로그인 정보로 결정해야 한다. 이 코드는 이미 그렇게 하고 있었고, 화면만 남아 있었다. 만약 `POST`가 폼의 `userId`를 믿었다면 남의 이름으로 주문이 가능했을 것이다.

**실무에서.** 모델에 엔티티를 통째로 올리지 말고 필요한 필드만 담은 DTO를 쓴다. REST API라면 응답 JSON에 어떤 필드가 나가는지 점검한다(비밀번호 해시, 이메일, 전화번호 등).

**검증.** `/order`에서 드롭다운이 사라지고 상품명과 수량만 남는다. 주문을 넣으면 `/orders`에 로그인한 계정의 주문으로 들어간다. 소스 보기(`Ctrl+U`)에 다른 회원 이름이 없다.

## 8. 중복 POST /orders 제거 (ea7dd7e)

**문제.** 주문을 만드는 엔드포인트가 두 개였고 코드가 완전히 같았다. 화면(`orderForm.html`)은 `/order`만 쓰고, `POST /orders`는 호출하는 곳이 없는 죽은 코드였다. 메서드 이름 `orderSearch`도 하는 일(주문 생성)과 맞지 않았다.

**코드 변경 (전).**

```java
@PostMapping("/order")
public String order(@AuthenticationPrincipal CustomUserDetails userDetails,
                    @RequestParam("itemId") Long itemId,
                    @RequestParam("count") int count) {
    orderService.order(userDetails.getUserId(), itemId, count);
    return "redirect:/orders";
}

@PostMapping("/orders")                       // 위와 동일한 동작
public String orderSearch(@AuthenticationPrincipal CustomUserDetails userDetails,
                          @RequestParam("itemId") Long itemId,
                          @RequestParam("count") int count) {
    orderService.order(userDetails.getUserId(), itemId, count);
    return "redirect:/orders";
}
```

**코드 변경 (후).** 두 번째 메서드를 삭제했다. 남는 매핑은 `GET /order`(폼), `POST /order`(생성), `GET /orders`(목록), `POST /orders/{orderId}/cancel`(취소) 네 개다.

**왜 이렇게 고쳤나.**

- 호출하는 곳이 없는지 전체 검색으로 확인했다. `orderList.html`의 검색 폼은 method가 없어 GET이고, 취소는 `/orders/{id}/cancel`로 URL이 다르다.
- **공격 표면(attack surface).** 외부에서 호출 가능한 입구가 많을수록 지켜야 할 곳이 늘어난다. 단계 3에서 `/order`에만 재고 락을 넣고 `/orders`를 깜빡하면, 같은 주문이 락 없이 들어오는 우회 경로가 된다.
- URL이 `/order`(단수)와 `/orders`(복수)로 섞여 있는 것은 단계 2에서 한 번에 정리한다. 한 커밋에서 "무엇을 지우는가"와 "이름을 어떻게 바꾸는가"를 섞으면 리뷰하기 어렵다.

**실무에서.** 지우기 전에 템플릿, JS, 외부 클라이언트에서 호출하는지 검색으로 확인한다. 외부에 공개된 API라면 바로 지우지 말고 deprecated로 표시한 뒤 제거한다.

**검증.** 주문 생성이 정상 동작하고, 지운 `POST /orders`는 `405 Method Not Allowed`로 막히는지 확인한다(같은 경로에 GET은 있고 POST는 없기 때문).

## 9. CSRF 재활성화와 역할 기반 인가 (976ae35)

**문제 두 가지.** (1) `SecurityConfig`에 `csrf.disable()`이 있어 CSRF 방어가 통째로 꺼져 있었다. (2) 인가 규칙이 `anyRequest().authenticated()` 하나뿐이라, 로그인만 하면 작성자 전용 `/author/**` URL에 누구나 접근할 수 있었고 권한 검사는 서비스 레이어에만 의존했다.

**CSRF란.** 브라우저는 사이트에 요청을 보낼 때 그 사이트의 세션 쿠키를 어느 페이지에서 보내든 자동으로 같이 보낸다. 그래서 내가 쇼핑몰에 로그인해 둔 채 악성 사이트를 열면, 그 페이지의 숨겨진 폼이 `POST /orders/3/cancel`을 내 세션으로 제출할 수 있다. CSRF 토큰은 서버가 폼을 그릴 때 예측할 수 없는 랜덤 값을 숨은 필드로 넣고, POST가 올 때 일치하는지 검사하는 방식이다. 악성 사이트는 이 페이지의 내용을 읽을 수 없어 토큰을 모른다. IDOR(항목 6)와는 다른 문제다. IDOR는 로그인한 내가 남의 것을 건드리는 것이고, CSRF는 내 브라우저가 속아 내 권한으로 원치 않는 요청을 보내는 것이다.

**코드 변경 1: SecurityConfig.**

```diff
 http
         .userDetailsService(userDetailsService)
-        .csrf(AbstractHttpConfigurer::disable)
         .authorizeHttpRequests(requests -> requests
                 .requestMatchers("/login", "/register", "/", "/terms").permitAll()
+                .requestMatchers("/author/**").hasAnyRole("ADMIN", "AUTHOR")
                 .anyRequest().authenticated()
         )
```

**코드 변경 2: 템플릿의 정적 action을 th:action으로.** CSRF를 켜면 토큰이 없는 POST는 403이 된다. Thymeleaf는 `th:action`이 있는 폼에만 토큰(`_csrf` hidden input)을 자동으로 넣는다. 로그인, 주문, 공지, Q&A, 도서 작성 폼 5곳이 같은 방식으로 바뀔다.

```diff
-<form role="form" action="/order" method="post">
+<form role="form" th:action="@{/order}" method="post">
```

**코드 변경 3: 주문 취소 버튼.** 자바스크립트가 폼을 즉석에서 만들어 제출하던 방식은 토큰이 없어서 서버 렌더링 폼으로 바꾸었다.

```diff
-<a th:if="${item.status.name() == 'ORDER'}" href="#"
-   th:href="'javascript:cancel('+${item.id}+')'"
-   class="btn btn-danger">CANCEL</a>
+<form th:if="${item.status.name() == 'ORDER'}"
+      th:action="@{/orders/{id}/cancel(id=${item.id})}" method="post">
+    <button type="submit" class="btn btn-danger">CANCEL</button>
+</form>

-<script>
-    function cancel(id) {
-        var form = document.createElement("form");
-        form.setAttribute("method", "post");
-        form.setAttribute("action", "/orders/" + id + "/cancel");
-        document.body.appendChild(form);
-        form.submit();
-    }
-</script>
```

**왜 이렇게 고쳤나.**

- 순서가 중요하다. 템플릿을 먼저 바꾸고(CSRF가 꺼진 상태에서는 영향 없음) 확인한 뒤 CSRF를 켜야, 화면이 한꺼번에 깨지지 않는다.
- 규칙은 위에서 아래로 검사해 처음 맞는 규칙이 적용된다. `anyRequest()`는 나머지 전부라서 반드시 마지막이어야 한다.
- `hasAnyRole("ADMIN", "AUTHOR")`는 `ROLE_` 접두사를 자동으로 붙여 검사한다. `CustomUserDetails`가 `"ROLE_" + role`로 권한을 만들고 있어 맞물린다.
- URL 규칙과 서비스 레이어 검사가 이중으로 있어도 괜찮다. 한쪽이 뚫려도 다른 쪽이 막는 심층 방어다.

**실무에서.**

- 세션 쿠키로 인증하는 서버 렌더링 앱은 CSRF를 켜두고, 헤더로 토큰(JWT)을 보내는 REST API는 보통 끈다. flowork(JWT)와 이 프로젝트(세션)가 다른 이유다.
- AJAX로 POST를 보낼 때는 토큰을 헤더(`X-CSRF-TOKEN`)에 실어 보내야 한다.

**검증 방법.**

- 로그인, 주문 생성, 주문 취소, 글쓰기(공지/Q&A/도서), 회원가입이 그대로 되는지 본다.
- 폼의 소스 보기에서 `_csrf` hidden input이 보이는지 본다.
- 토큰 없이 `fetch('/orders/1/cancel', {method: 'POST'})`를 보내면 403이 나온다.
- 일반 `USER` 계정으로 `/author/courses`를 직접 열면 거부되고, 관리자나 작성자 계정으로는 열린다.

## 10. README 뼈대 (4317c88)

**문제.** 레포에 README가 없었다. 레포를 열어보는 사람은 README를 보고 계속 볼지 결정하는데, 코드가 아무리 좋아도 "이게 뭐고, 지금 어디까지 됐고, 무엇을 직접 푼 것인지"가 보이지 않았다.

**코드 변경.** 소스 코드 변경은 없고 문서 하나만 추가했다. 구성은 아래 다섯 단락이다.

```markdown
# book-lecture-shop
한 문장 소개 + 현재 상태(재설계 진행 중, 기준점 태그 v0-baseline)

## 기술 스택
## 실행 방법        <- 복붙해서 되는 명령어, 환경변수 목록
## 로드맵            <- 단계별 상태 표
## 알려진 문제        <- 체크리스트, 단계와 연결

> 코드상 가능하다고 판단했지만 아직 재현하지 않았다
```

**왜 이렇게 썼나.**

- "알려진 문제"가 가장 중요하다. 고친 것은 체크하고 못 고친 것도 같이 적어, 문제를 스스로 찾고 고쳐고 아직 남은 것도 안다는 걸 보여준다. 단계가 진행될수록 체크가 늘고, 항목마다 ADR이나 수치로 연결된다.
- 확인하지 않은 건 "재현하지 않았다"고 적는다. 재고 초과 판매는 코드상 가능하다는 판단이지 아직 실제로 재현해본 것이 아니다. 단계 3에서 재현하면 앞뒤가 하나의 이야기가 된다.
- 시드 계정의 비밀번호는 README에 직접 쓰지 않고 `InitDB.java`를 가리키게 했다. README는 첫 화면에 노출되는 문서다.

**실무에서.** README의 실행 방법은 새 PC에서 그대로 따라 해서 검증한다. "문서대로 하면 되는가"가 가장 확실한 테스트다. 남이 쓸 레포라면 실행 방법이 없는 레포는 읽지 않는다.

## 11. navbar 로그인/로그아웃 분기 (3469aaf)

**문제.** 상단 메뉴가 로그인 여부와 상관없이 항상 "로그인" 버튼을 그렸다. 로그인해도 버튼이 안 사라지고, 로그아웃 버튼도 없었다. 로그인 자체는 된 상태였다(로그인 후 `/orders`가 열림). 버튼 코드가 로그인 상태를 확인하지 않았을 뿐이다.

**코드 변경 (전).**

```html
<div class="d-flex">
  <a class="btn btn-outline-primary" href="/login">로그인</a>
</div>
```

**코드 변경 (후).**

```html
<html xmlns:th="http://www.thymeleaf.org"
      xmlns:sec="http://www.thymeleaf.org/extras/spring-security">
...
<div class="d-flex align-items-center gap-2">
  <!-- 비로그인: 로그인 버튼 -->
  <a sec:authorize="!isAuthenticated()"
     class="btn btn-outline-primary" th:href="@{/login}">로그인</a>

  <!-- 로그인: 이름 + 로그아웃 (CSRF가 켜져 있어 POST 폼이어야 한다) -->
  <span sec:authorize="isAuthenticated()" class="navbar-text"
        sec:authentication="principal.user.name">회원</span>
  <form sec:authorize="isAuthenticated()" th:action="@{/logout}" method="post" class="d-inline">
    <button type="submit" class="btn btn-outline-secondary">로그아웃</button>
  </form>
</div>
```

**왜 이렇게 고쳤나.**

- `sec:authorize`는 서버가 화면을 만들 때 조건을 평가하고, 거짓이면 그 요소를 HTML에서 아예 빼버린다. 다만 이건 **화면에서 숨기는 것일 뿐 보안이 아니다.** 실제 접근 제어는 여전히 `SecurityConfig`가 한다.
- 로그아웃은 POST다. 이유는 CSRF다. GET으로 로그아웃이 되면 다른 사이트가 `<img src="/logout">` 하나로 사용자를 강제 로그아웃시킬 수 있다. `th:action` 폼이 토큰을 자동으로 넣어준다.
- `principal.user.name`은 로그인 객체 `CustomUserDetails`의 `getUser().getName()`을 따라가는 경로다. 이 기능은 `build.gradle`에 이미 있는 `thymeleaf-extras-springsecurity6` 의존성이 제공한다.
- 적용 범위는 navbar 프래그먼트를 쓰는 화면(홈, 공지, Q&A)뿐이다. 다른 화면은 이 프래그먼트를 쓰지 않는다(전체 검색으로 확인).

**실무에서.** 역할별 화면 분기는 `sec:authorize="hasRole('ADMIN')"`처럼 쓰되, 서버에서 같은 권한을 반드시 다시 검사한다(항목 6, 9). 버튼을 숨기는 것만으로 권한 문제가 해결된다고 보면 안 된다.

**검증.** 로그인 후 홈에서 이름과 로그아웃 버튼이 보인다(직접 확인함). 로그아웃을 누르면 `/login`으로 이동해 다시 비로그인 상태가 되는지는 추가로 확인해야 한다. 403이 나면 토큰 문제다.

## 12. .gitattributes 줄바꿈 규칙 (1539b70)

**문제.** 기존 `.gitattributes`는 세 종류의 파일만 규칙이 있었다. 나머지 파일의 줄바꿈은 개발자 PC의 `core.autocrlf` 설정에 맡겨져 있어, 설정이 다른 PC나 CI(리눅스)에서 다르게 동작할 수 있다. Windows에서는 작업 폴더 파일이 CRLF로 체크아웃되고 저장소에는 LF로 저장되는 조합이 흔하다.

**코드 변경 (전).**

```text
/gradlew text eol=lf
*.bat text eol=crlf
*.jar binary
```

**코드 변경 (후).**

```text
# 텍스트 파일은 저장소와 작업 폴더 모두 LF로 통일 (아래의 더 구체적인 규칙이 우선한다)
* text=auto eol=lf

/gradlew text eol=lf
*.bat text eol=crlf
*.jar binary
```

**왜 이렇게 고쳤나.**

- `text=auto`는 git이 텍스트와 바이너리를 스스로 판별하게 하고, `eol=lf`는 작업 폴더의 줄바꿈도 LF로 고정한다.
- `.gitattributes`는 아래 줄이 우선한다(마지막으로 맞는 규칙 승). 그래서 일반 규칙을 맨 위에 두고 `*.bat`처럼 예외인 것은 아래에 남긴다.
- 도입 전에 현재 상태를 조사했다. 저장소(인덱스)에 CRLF 파일이 있는지 보는 명령이다. 결과는 LF 135개, 빈 파일 등(`none`) 22개, 바이너리(jar) 1개로 CRLF가 0개였다. 그래서 다른 파일의 내용 변경 없이 규칙만 추가됐다.

```bash
git ls-files --eol          # i/lf, i/crlf, i/none, i/-text 분포 확인
```

**실무에서.**

- Windows 개발자와 Linux CI를 함께 쓰는 팀의 기본 설정이다.
- 이미 CRLF가 섞인 레포에 도입할 때는 `git add --renormalize .`로 한 번에 정리하고 **별도 커밋**으로 남긴다. 그래야 로직 변경과 줄바꿈 변경이 섞이지 않는다.
- 주의: `git add --renormalize -n .`는 바뀔 파일만이 아니라 추적 중인 파일 전부를 나열한다. 변경 대상을 확인하는 용도로 쓰면 안 된다. 읽기 전용 조사는 `git ls-files --eol`이 낫다.

**검증.** `git status`에 이유 없이 수정된 파일이 뜨지 않는지 본다. 내용이 그대로인데 수정됨으로 뜨는 파일이 있으면 줄바꿈 변환 때문이다.

## 실무 체크리스트: 단계 0에서 가져갈 패턴

아래는 새 레포를 받거나 코드 리뷰를 할 때 그대로 쓸 수 있는 점검 항목이다. 항목 번호는 이 글의 섹션 번호다.

| 상황 | 확인할 것 | 이 레포의 사례 |
| --- | --- | --- |
| 새 레포를 받았다 | `gradlew` 모드가 `100755`인가, 커밋된 DB 파일과 비밀이 없는가 | 1, 2 |
| 설정 파일을 볼 때 | 하드코딩된 비밀, `ddl-auto`, `show_sql`, 개발/운영 구분 | 3, 5 |
| URL이나 폼에 ID가 들어오는 엔드포인트 | 이 리소스가 요청자 것인지 서비스에서 검사하는가 (IDOR) | 6 |
| 화면이나 응답에 데이터를 내려줄 때 | 필요한 필드만 나가는가, 엔티티를 통째로 올리지 않았는가 | 7 |
| 엔드포인트를 정리할 때 | 호출처를 검색해 확인했는가, 한쪽만 보호되는 우회 경로는 없는가 | 8 |
| 세션 쿠키 인증과 폼이 있다 | CSRF가 켜져 있는가, `th:action`을 쓰는가, 로그아웃이 POST인가 | 9, 11 |
| 권한별 화면 분기가 있다 | 역할마다 화면을 열어봤는가, 서버에서도 같은 권한을 다시 검사하는가 | 4, 11 |
| 템플릿을 복붙했다 | 모델 이름이 실제 화면의 모델과 맞는가 | 4 |
| Windows와 CI를 함께 쓴다 | `.gitattributes`로 줄바꿈을 고정했는가 | 1, 12 |
| 에러 로그를 읽을 때 | `... on null`은 점 앞 객체가 null, `template: ... line N`이 정확한 위치 | 4 |

단계 1부터는 이 표에 인프라(MySQL, Docker, Flyway, CI)와 테스트 항목이 추가된다.

---

*이 글은 book-lecture-shop 재설계를 AI(Claude)와 함께 진행하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드와 ADR 원본은 [저장소](https://github.com/jsy-codes/book-lecture-shop)에 있고, 수치는 로컬 Docker 환경의 측정값이라 절대값보다 전후 비교로 읽어 주세요.*
