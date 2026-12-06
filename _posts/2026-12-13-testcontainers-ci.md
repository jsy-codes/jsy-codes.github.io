---
layout: post
title: "재설계 1-2: Testcontainers와 GitHub Actions CI로 테스트 기반 만들기"
date: 2026-12-13 09:18:52 +0900
categories: [book-lecture-shop, 인프라]
description: "테스트가 스스로 MySQL을 띄우게 하고, 보안 수정을 테스트로 고정하고, CI를 붙이며 만난 문제들."
tags: [Testcontainers, GitHub Actions, 테스트]
render_with_liquid: false
---

> book-lecture-shop 재설계 시리즈 4/15. 개선 전 상태(태그 `v0-baseline`)에서 시작해 문제를 재현하고, 고치고, 숫자로 확인한 기록이다.

## 커밋 17 (단계 1-4): Testcontainers로 테스트가 스스로 MySQL을 띄우게 (dce366e)

**문제**: 테스트가 내 PC에 떠 있는 MySQL에 의존하면 "내 PC에서만 되는 테스트"가 되고, CI에서도 돌릴 수 없다. 테스트가 직접 MySQL 컨테이너를 띄우고 끝나면 정리하게 만든다.

**build.gradle**

```groovy
testImplementation 'org.springframework.boot:spring-boot-testcontainers'
testImplementation 'org.testcontainers:mysql'
```

**src/test/.../support/TestcontainersConfig.java**

```java
@TestConfiguration(proxyBeanMethods = false)
public class TestcontainersConfig {

    @Bean
    @ServiceConnection
    MySQLContainer<?> mysqlContainer() {
        return new MySQLContainer<>(DockerImageName.parse("mysql:8.0"));
    }
}
```

**src/test/.../support/IntegrationTestBase.java**

```java
@SpringBootTest
@AutoConfigureMockMvc
@Import(TestcontainersConfig.class)
public abstract class IntegrationTestBase {
}
```

**기존 테스트 변경**

```java
// before
@SpringBootTest
class BookLectureShopApplicationTests { ... }

// after
class BookLectureShopApplicationTests extends IntegrationTestBase { ... }
```

**왜 이렇게 썼나**

- `@ServiceConnection`: 컨테이너가 뜬 뒤의 접속 정보(임의 포트, 계정)를 스프링 부트가 DataSource와 Flyway에 자동으로 연결한다. 테스트용 `application-test.yml`에 URL을 적을 필요가 없다. 포트는 매번 무작위로 정해진다.
- 컨테이너를 빈으로 등록: 스프링 컨텍스트가 시작될 때 컨테이너가 뜨고 컨텍스트가 닫히면 정리된다. 같은 설정을 쓰는 테스트 클래스끼리 컨텍스트를 캐시해서 컨테이너 하나를 공유하므로 클래스가 늘어도 느려지지 않는다.
- 이미지 `mysql:8.0`: 로컬(docker-compose)과 같은 버전을 쓴다. 로컬과 테스트의 DB가 다르면 이 단계를 한 의미가 없다.
- 공통 부모 클래스: 컨텍스트 설정이 테스트마다 다르면 컨텍스트가 여러 번 만들어져 느려진다. 설정을 한 곳에 모아 캐시를 재사용한다.
- 이 테스트(`contextLoads`)가 통과하면 Flyway 마이그레이션이 빈 DB에 적용되고 Hibernate `validate`가 통과한다는 뜻이다. 즉 스키마 불일치를 자동으로 잡아 준다.

**실무 포인트**

- H2 같은 대체 DB로 테스트하면 통과하는데 운영 MySQL에서 실패하는 일이 생긴다(락, 타입, SQL 방언). 테스트는 운영과 같은 종류의 DB로 돌린다.
- 컨테이너 기반 테스트는 Docker가 있어야 한다. CI에서는 GitHub Actions 러너에 Docker가 기본으로 있다.

**검증 방법**: Docker Desktop을 켜 둔 상태에서 `./gradlew test`를 실행한다. 이때 로컬 MySQL(docker compose)은 꺼도 된다. 처음에는 이미지를 받느라 오래 걸릴 수 있다. 확인 결과: Docker 29 호환 문제(커밋 19)를 고친 뒤 컨텍스트가 뜨고 통과했다.

## 커밋 18: 보안 수정을 테스트로 고정 (e752f09)

**문제**: 단계 0에서 고친 보안(IDOR, CSRF, 역할 인가)은 브라우저에서 눈으로 한 번 확인하고 끝났다. 이후 변경에서 조용히 깨져도 알 수 없다. 회귀를 막기 위해 테스트로 남긴다.

**WebSecurityIntegrationTest (URL 단위 규칙)**

```java
@Test
@DisplayName("로그인했어도 CSRF 토큰이 없는 POST 요청은 403으로 거부된다")
void postWithoutCsrfTokenIsForbidden() throws Exception {
    mockMvc.perform(post("/order")
                    .with(user(login("user2@bookify.com")))
                    .param("itemId", "1")
                    .param("count", "1"))
            .andExpect(status().isForbidden());
}
```

- 같은 요청에 `.with(csrf())`를 붙이면 403이 아니라는 테스트도 함께 둔다. 첫 테스트가 "CSRF 때문에" 막혔다는 것을 보장하기 위해서다. 원인이 다른 이유로 403이어도 통과하는 테스트는 의미가 없다.
- USER의 `/author/**` 접근은 403, AUTHOR는 200, 비로그인의 `/orders` 접근은 `/login`으로 리다이렉트.

**OrderCancelIntegrationTest (IDOR와 재고)**

```java
@Test
void cannotCancelOthersOrder() throws Exception {
    CustomUserDetails owner = login("user1@bookify.com");
    CustomUserDetails attacker = login("user2@bookify.com");
    Long orderId = orderService.order(owner.getUserId(), seedItemId(), 1);

    mockMvc.perform(post("/orders/{id}/cancel", orderId).with(user(attacker)).with(csrf()))
            .andExpect(status().isOk())
            .andExpect(view().name("error/alert.html"))
            .andExpect(model().attribute("errorMessage", "본인의 주문만 취소할 수 있습니다."));

    assertThat(statusOf(orderId)).isEqualTo(OrderStatus.ORDER);   // 상태 불변
}
```

- 응답 화면만 보지 않고 DB의 주문 상태와 재고가 그대로인지까지 확인한다. 화면에 에러가 떠도 데이터가 바뀌었다면 취약한 것이다.
- 본인 주문 취소는 상태가 `CANCEL`이 되고 재고가 원래대로 돌아오는지, CSRF 토큰이 없으면 본인 주문도 취소되지 않는지도 확인한다.

**왜 이렇게 썼나**

- `user(...)` 후처리기: 로그인 과정 없이 `CustomUserDetails`를 인증된 사용자로 주입한다. 컨트롤러가 `@AuthenticationPrincipal CustomUserDetails`를 받기 때문에 같은 타입을 넣어야 한다.
- 시드 계정(`user1`, `user2`)과 시드 도서를 사용한다. 그래서 `InitDB`를 멱등하게 만든 것(커밋 15)이 여기서도 쓰인다.
- 재고는 "절대값"이 아니라 "주문 전후의 차이"로 검증한다. 테스트끼리 DB를 공유하므로 실행 순서에 상관없이 통과해야 한다.
- 테스트에 `@Transactional`을 붙이지 않았다. 붙이면 테스트와 요청이 같은 트랜잭션에서 실행돼 실제 커밋/조회 동작이 가려진다. 대신 테스트가 만든 데이터가 남으므로 위처럼 상대값으로 비교한다.

**실무 포인트**

- 보안 수정에는 "이 요청이 거부되는가"와 "데이터가 실제로 안 바뀌었는가"를 둘 다 테스트한다.
- 테스트 이름과 `@DisplayName`을 "무엇이 보장되는가"로 쓰면 실패했을 때 어떤 규칙이 깨졌는지 바로 읽힌다.

**검증 방법**: `./gradlew test`가 모두 통과하는지 본다. 실패하면 실패한 테스트 이름과 첫 에러 줄을 기록해 원인을 고친다. 확인 결과: 9개 중 8개가 통과했고 1개는 테스트 설계 실수로 실패해 커밋 20에서 고쳐 모두 통과했다.

## 커밋 19: Docker Engine 29에서 Testcontainers 연결 실패 수정 (996a4e9)

**증상**: `./gradlew test` 실행 시 컴텍스트가 뜨기 전에 실패했다.

```
Could not find a valid Docker environment.
NpipeSocketClientProviderStrategy: failed with exception BadRequestException (Status 400: {"ID":"","Containers":0, ...})
```

Docker Desktop은 정상(`docker ps`, `docker version` 성공)인데 Testcontainers만 연결하지 못했다.

**원인**: Docker Engine 29부터 최소 API 버전이 올라갔다. Testcontainers 1.x가 쓰는 docker-java는 낮은 기본 API 버전으로 요청해서 Docker가 거부한다. Testcontainers 1.x에서는 이를 고친 새 버전이 나오지 않는다고 알려져 있고, 2.x는 수정되어 있다. Spring Boot 3.5는 1.x를 쓴다.

**src/test/resources/docker-java.properties** (새 파일)

```properties
api.version=1.44
```

**왜 이렇게 해결했나**

- 프로젝트 안의 파일로 해결하면 CI나 다른 사람의 PC에서도 같은 설정이 적용된다. 개인 PC의 홈 폴더(`~/.docker-java.properties`)나 시스템 설정을 고치는 방법은 "내 PC에서만 되는" 상태를 만든다.
- Testcontainers 2.x로 올리는 방법도 있지만 Spring Boot 3.5의 의존성 관리와 어긋날 수 있어 설정 한 줄로 해결되는 방법을 먼저 했다.

**실무 포인트**

- "내 환경에서는 되는데 왜 여기서는 안 되는가"는 대부분 도구 버전 차이다. 에러 로그의 첫 줄이 아니라 아래의 실제 원인(`BadRequestException`)을 본다.
- 도구의 호환 문제는 이슈 트래커에 보통 이미 올라와 있다. 증상 문구를 그대로 검색해 본다.
- 수정 후 다시 실행해서 컴텍스트가 뜨고 8개 테스트가 통과했다(아래 커밋 20에서 남은 1개를 수정).

## 커밋 20: 존재하지 않는 상품으로 테스트하던 실수 수정 (c3d6319)

**증상**: 테스트 9개 중 1개가 실패했다.

```
jakarta.servlet.ServletException: Request processing failed: java.lang.RuntimeException: item not found
    at ...WebSecurityIntegrationTest.postWithCsrfTokenIsNotRejectedByCsrfFilter(WebSecurityIntegrationTest.java:52)
```

**원인**: 내가 쓴 테스트의 실수다. 존재하지 않는 상품(`itemId=999999`)으로 주문하면 서비스가 `RuntimeException`을 던진다. 실제 서버에서는 이것이 500 응답이 되지만, MockMvc는 처리되지 않은 예외를 응답으로 바꾸지 않고 테스트에 그대로 던진다. 앱의 버그가 아니다.

```java
// before: "403이 아니다"만 확인하려고 존재하지 않는 상품을 사용
int status = mockMvc.perform(post("/order")
        .with(user(login("user2@bookify.com"))).with(csrf())
        .param("itemId", "999999").param("count", "1"))
        .andReturn().getResponse().getStatus();
assertThat(status).isNotEqualTo(403);

// after: 시드 상품으로 실제 주문이 성공하는지 확인
Long itemId = itemRepository.findAll().get(0).getId();
mockMvc.perform(post("/order")
        .with(user(login("user2@bookify.com"))).with(csrf())
        .param("itemId", String.valueOf(itemId)).param("count", "1"))
        .andExpect(status().is3xxRedirection())
        .andExpect(redirectedUrl("/orders"));
```

**배운 점**

- "안 막혔다"(부정 조건)보다 "정상 처리된다"(긍정 조건)가 더 강한 테스트다. 예외로 터져도 "403이 아니다"는 통과하게 되는 함정이 있었다.
- MockMvc는 처리되지 않은 예외를 그대로 던진다. 예외에 대한 응답을 테스트하려면 `@ExceptionHandler`/`@ControllerAdvice`가 있어야 한다.
- 이 테스트 실패가 실제로 알려 준 사실: 현재 앱은 존재하지 않는 상품 주문을 `RuntimeException`으로 처리해 사용자에게 500 에러 페이지가 보인다. 단계 2의 예외 처리 정리 때 다룬다.

**검증 방법**: `./gradlew test`에서 9개 모두 통과하는지 확인한다. 확인 결과: 올패스.

## 커밋 21 (단계 1-5): GitHub Actions CI (be50846)

**문제**: 테스트를 내 PC에서 수동으로 돌리면 깜빡하거나 환경 차이로 놓친다. 푸시할 때마다 서버에서 자동으로 테스트가 돌아야 "깨진 코드가 올라갔다"를 바로 알 수 있다.

**.github/workflows/ci.yml** (핵심만)

```yaml
name: CI

on:
  push:
    branches: [main, develop-v1]
  pull_request:

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
      - uses: gradle/actions/setup-gradle@v4
      - name: Test
        run: ./gradlew test --no-daemon
      - name: Upload test report
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: build/reports/tests/test
```

**왜 이렇게 썼나**

- `on.push` + `pull_request`: 지정한 브랜치에 푸시할 때와 모든 PR에서 실행된다. PR에서도 돌리면 합치기 전에 테스트 통과 여부를 볼 수 있다.
- `concurrency` + `cancel-in-progress`: 같은 브랜치에 연달아 푸시하면 이전 실행은 취소해 러너 시간을 아낀다.
- `permissions: contents: read`: 이 워크플로가 저장소에서 할 수 있는 일을 읽기로 제한한다(최소 권한). 워크플로가 탈취되거나 악의적인 액션이 섞여도 피해가 작다.
- `setup-gradle`: 의존성과 빌드 캐시를 자동으로 저장/복원해 두 번째 실행부터 빨라진다.
- Docker는 `ubuntu-latest` 러너에 기본 설치돼 있어 Testcontainers가 바로 동작한다. 그래서 커밋 17에서 테스트를 Testcontainers로 바꾼 것이 여기서 보상받는다(별도 DB 서비스 설정 불필요).
- `timeout-minutes`: 테스트가 멈추면 기본 6시간 동안 러너를 점유하지 않도록 15분으로 제한한다.
- 실패 시 `upload-artifact`: CI에서만 깨지는 테스트는 로그만으로 원인을 모를 때가 있어 HTML 리포트를 내려받을 수 있게 보관한다.

**실무 포인트**

- CI가 실패하면 우선 해결하는 것이 팀의 규칙이다. 빨간 컴파일을 방치하면 다음 커밋도 신뢰할 수 없다.
- 액션 버전은 `@v4`처럼 메이저로 고정하고, 보안이 더 중요한 조직에서는 커밋 해시로 고정한다.
- README에 CI 배지를 달았다(커밋 21ca743). 포트폴리오를 보는 사람이 프로젝트가 정상 동작하는지 바로 볼 수 있다.

**검증 방법**

```
1. 작업 브랜치에 푸시한 뒤 GitHub 저장소의 Actions 탭에서 CI 실행이 초록(성공)인지 확인
2. 실패하면 실행 로그의 빨간 단계와 에러 줄을 확인 (test-report 아티팩트도 내려받을 수 있음)
```

확인 결과: 푸시 후 GitHub Actions의 CI 실행이 통과했다.

## 단계 1 정리

- 커밋 13\~21: 로컬 MySQL(Docker Compose), 설정 분리(dev/prod), Flyway 스키마 관리, Testcontainers 통합 테스트, 보안 회귀 테스트, CI.
- 이제 "운영과 같은 DB에서, 재현 가능하게, 자동으로 검증"하는 환경이 있다. 단계 3(재고 동시성)과 단계 5(쿼리 성능)의 측정이 의미를 가지려면 이 환경이 전제였다.
- 남긴 문제(단계 2에서 다룸): `BookPost.categoryType` ORDINAL 저장, 없는 상품 주문 시 500, 주문 URL(`/order`와 `/orders`) 혼재, 할인 미적용.

---

*이 글은 book-lecture-shop 재설계를 AI(Claude)와 함께 진행하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드와 ADR 원본은 [저장소](https://github.com/jsy-codes/book-lecture-shop)에 있고, 수치는 로컬 Docker 환경의 측정값이라 절대값보다 전후 비교로 읽어 주세요.*
