---
layout: post
title: "Flowork 8/10: 인증과 권한 점검, 토큰 종류·401과 403·방 멤버십"
date: 2026-12-20 20:07:47 +0900
categories: [flowork, 보안]
description: "Refresh Token으로 API를 호출할 수 있던 문제, 401과 403 구분, 방 멤버십 검증, 멘션 중복 계산을 점검하고 고친 기록."
tags: [JWT, Spring Security, 접근 제어, 테스트]
render_with_liquid: false
---

> Flowork 학습 노트 시리즈 8/10. 커밋 순서대로 코드가 어떻게 바뀌었는지, 왜 그렇게 고쳤는지 정리한 기록이다.

기능을 다 만든 뒤 "미완성이거나 테스트가 부족한 부분"을 점검했다. 아래는 그때 찾은 문제와 고친 내용이다.

# 1. Access와 Refresh를 구분하지 않던 토큰

두 토큰은 서명 방식이 같아서, Refresh Token을 `Authorization` 헤더에 넣으면 일반 API가 통과했다. Refresh Token은 7일짜리라서, 탈취되면 Access Token의 30분 제한이 의미가 없어진다.

```java
// 토큰에 종류를 넣는다
.claim(CLAIM_TYPE, type)    // "access" | "refresh"

public boolean validateAccessToken(String token)  { ... TYPE_ACCESS.equals(getType(token)) }
public boolean validateRefreshToken(String token) { ... TYPE_REFRESH.equals(getType(token)) }
```

인증 필터와 STOMP CONNECT는 Access만, `/auth/refresh`는 Refresh만 받는다. Refresh Token으로 일반 API를 부르면 401이 나오는 것을 테스트로 고정했다.

# 2. 401과 403, 그리고 500이 되던 400

- 토큰이 없을 때 403이 나오던 것을 `HttpStatusEntryPoint(401)`로 바꿨다. 401은 "누구인지 모른다", 403은 "누구인지는 알지만 권한이 없다"이다. 프론트 인터셉터는 401에서 재발급을 시도하므로 이 구분이 중요하다.
- 로그인에서 이메일이 없을 때와 비밀번호가 틀릴 때가 다른 응답이었다. 계정 존재 여부를 알려 주지 않도록 둘 다 401로 통일했다.
- 잘못된 입력(`IllegalArgumentException`)이 500으로 나가던 것을 `@RestControllerAdvice`로 400 JSON 응답으로 바꿨다. 권한 없음(`AccessDeniedException`)은 403이다.

# 3. 방 멤버십 검증

로그인만 하면 다른 방의 메시지, Task, 기여도, 활동 로그를 조회하고 STOMP 토픽을 구독할 수 있었다. 이것이 가장 큰 구멍이었다.

```java
public void assertMember(Long roomId, Long userId) {
    if (!chatRoomMemberRepository.existsByChatRoomIdAndUserId(roomId, userId)) {
        throw new AccessDeniedException("채팅방 멤버만 접근할 수 있습니다.");
    }
}
```

방 단위 REST API(메시지, 멤버, Task, 기여도, 건강도, CSV, 활동)와 `chat.send`에 이 검사를 넣었다. STOMP는 SUBSCRIBE 시점에 검사한다. `/topic/room.{id}`는 방 멤버만, `/topic/user.{id}`는 본인만 구독할 수 있고, 그 밖의 목적지는 거부한다. Task 상태 변경도 방 멤버만 가능하다.

실시간 기능은 "연결 시 인증, 구독 시 권한, 전송 시 권한"을 따로 검사해야 한다는 3번 글의 이야기가 여기서 구현으로 이어진다.

# 4. 멘션 중복과 비멤버

같은 메시지에서 한 사람을 두 번 멘션하면 두 번 센 데다, 방 멤버가 아닌 사용자도 멘션됐다. 중복을 제거하고(`LinkedHashSet`), 방 멤버가 아니면 건너뛰게 했다. 멘션 수는 기여 지표이므로 부풀려지면 안 된다.

# 5. 테스트

`ApiIntegrationTest`(`@SpringBootTest` + MockMvc)에 가입 규칙, 로그인 401, 토큰 없이 401, Refresh Token으로 API 호출 시 401, 재발급 흐름, 방 단위 조회의 403/200, 두 번 참가 시 400, 비멤버의 Task 상태 변경, 커서 페이지네이션, 멘션 규칙, CSV를 넣었다. `JwtTokenProviderTest`와 `StompChannelInterceptorTest`도 추가했다.

Spring Boot 4로 올라오면서 `ObjectMapper`가 `tools.jackson.databind`로, `@AutoConfigureMockMvc`가 `org.springframework.boot.webmvc.test.autoconfigure`로 이동했고 `spring-boot-starter-webmvc-test` 의존성이 필요했다. 처음 테스트는 이 import 때문에 컴파일에 실패했고, 수정해서 푸시했다. 수정 후 전체 테스트의 통과 여부는 이 글을 쓰는 시점에 확인하지 못했다.

# 실무에서 쓰는 법

- 인증(누구인가)과 인가(무엇을 할 수 있는가)는 다른 검사이고, 인가는 "내 자원인가"를 매 요청 확인해야 한다. 로그인만 확인하면 남의 데이터를 id만 바꿔서 볼 수 있다(IDOR).
- 토큰에는 용도(type)를 넣어 서로 다른 용도로 쓰이지 않게 한다.
- 오류는 의도한 상태 코드로 변환하고, 서버 내부 사정(스택, 쿼리)을 응답에 흘리지 않는다.

# 이후 보강한 것

Task 상태 전이 규칙, 초대 코드 없이 방에 들어오는 경로(다음 글에서 해결)가 이후 글에서 보강했다.

# 테스트 결과

수정 후 `./gradlew test` 전체가 2026-12-13 기준 42개 테스트 통과(실패 0)로 확인됐다.

---

*이 글은 Flowork를 AI(Claude)와 함께 점검·수정하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드는 [저장소](https://github.com/jsy-codes/flowork)에 있습니다.*
