---
layout: post
title: "Flowork 2/10: 환경 세팅과 JWT 인증"
date: 2026-12-14 21:31:34 +0900
categories: [flowork, 보안]
description: "세션 로그인으로 시작한 설정을 JWT 무상태 인증으로 바꾸고, 처음에 컴파일되지 않던 부분을 고친 기록."
tags: [JWT, Spring Security, Docker]
render_with_liquid: false
---

> Flowork 학습 노트 시리즈 2/10. 커밋 순서대로 코드가 어떻게 바뀌었는지, 왜 그렇게 고쳤는지 정리한 기록이다.

# 환경 세팅: 바닥 만들기

첫 단계는 기반을 세우는 단계다. Spring Boot 프로젝트, MySQL과 Redis를 띄우는 Docker Compose, 엔티티 5개(`User`, `ChatRoom`, `ChatRoomMember`, `Message`, `Mention`), 보안 패키지의 뼈대를 만들었다.

```yaml
services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: flowork
    ports: ["3306:3306"]
  redis:
    image: redis:7
    ports: ["6379:6379"]
```

- **Docker Compose**: 팀원이나 면접관이 MySQL을 직접 설치하지 않아도 `docker compose up` 한 줄로 같은 환경을 얻는다.
- **엔티티를 먼저**: 인증, 채팅, Task가 모두 이 테이블을 참조하므로 관계(누가 어느 방의 멤버인가)를 먼저 고정했다.
- 로컬에서는 `ddl-auto: update`로 빠르게 시작했다. 운영에서는 이 설정을 쓰지 않는다(9번 글에서 Flyway로 바꾼다).

처음 `SecurityConfig`는 이전 프로젝트에서 가져온 세션 로그인 설정이었다. 파일 안에 이전 프로젝트의 패키지 import가 남아 있을 정도였고, React가 호출하는 REST API와 WebSocket에는 맞지 않아서 곧바로 JWT로 교체했다.

# JWT 인증으로 교체

```java
// 전: 세션 + 폼 로그인
.formLogin(form -> form.loginPage("/login").defaultSuccessUrl("/", true))

// 후: 세션을 만들지 않고, JWT 필터를 로그인 필터 앞에 둔다
.csrf(AbstractHttpConfigurer::disable)
.sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
.authorizeHttpRequests(r -> r
        .requestMatchers("/api/auth/**").permitAll()
        .anyRequest().authenticated())
.addFilterBefore(new JwtAuthenticationFilter(jwtTokenProvider, userDetailsService),
        UsernamePasswordAuthenticationFilter.class);
```

로그인은 BCrypt로 비밀번호를 비교하고, 맞으면 Access Token(30분)과 Refresh Token(7일)을 준다.

- **무상태(JWT)**: 서버가 로그인 상태를 저장하지 않고 서명만 검사한다. REST와 WebSocket에 같은 방식을 쓸 수 있고, 서버가 여러 대여도 세션 공유 문제가 없다.
- **토큰 두 개**: Access는 짧게 써서 탈취돼도 피해 기간이 짧고, Refresh는 길게 써서 자주 로그인하지 않게 한다.
- **CSRF 비활성**: 쿠키가 아니라 `Authorization` 헤더로 인증하기 때문에 브라우저가 인증 정보를 자동으로 보내는 경로가 없다.

# 개선한 점

초기 `JwtTokenProvider`는 `@Value`의 import를 롬복(`lombok.Value`)에서 스프링(`org.springframework.beans.factory.annotation.Value`)으로 바로잡았고, 비어 있던 JWT 필터는 다음 커밋에서 구현했다.

```java
// 전
import lombok.Value;                     // 클래스 전용 어노테이션
// 후
import org.springframework.beans.factory.annotation.Value;   // 설정값 주입
private final SecretKey key;             // jjwt 0.12.x의 verifyWith는 SecretKey를 받는다
```

또 필터가 디버깅하려고 토큰 전체를 로그에 찍고 있었다. 로그를 볼 수 있는 사람이면 누구나 그 토큰으로 로그인할 수 있으므로 나중에 제거했다.

# 실무에서 쓰는 법

- Access Token은 수십 분, Refresh Token은 일 단위로 두고, Refresh Token은 서버(Redis 등)에 저장해 로그아웃이나 탈취 시 무효화한다. 이 부분은 9번 글에서 구현한다.
- 토큰과 비밀번호는 로그에 남기지 않는다. 서명 비밀키는 저장소에 두지 않고 환경변수로 주입한다.

# 검증 방법

1. `POST /api/auth/signup` → `POST /api/auth/login`으로 토큰 두 개를 받는다.
2. 토큰 없이 보호된 API를 호출하면 거부되고, `Authorization: Bearer <accessToken>`을 붙이면 통과한다.
3. 현재는 `JwtTokenProviderTest`와 `ApiIntegrationTest`가 이 동작을 다룬다.

---

*이 글은 Flowork를 AI(Claude)와 함께 점검·수정하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드는 [저장소](https://github.com/jsy-codes/flowork)에 있습니다.*
