---
layout: post
title: "Flowork 9/10: 빈 서버에서 뜨게 만들기, 초대 코드, Refresh Token 회전"
date: 2026-12-21 20:02:31 +0900
categories: [flowork, 인프라]
description: "localhost 고정 제거, Flyway 도입, 입력 검증, 초대 코드로만 참가, Refresh Token 회전과 재사용 감지, 멘션 알림을 커밋 뒤로 옮긴 PR 3개의 기록."
tags: [Flyway, Docker, JWT, Redis, CORS]
render_with_liquid: false
---

> Flowork 학습 노트 시리즈 9/10. 커밋 순서대로 코드가 어떻게 바뀌었는지, 왜 그렇게 고쳤는지 정리한 기록이다.

앞 글들에서 남겨 둔 "코드로는 되는데 실제로는 안 되는 것"을 PR 3개로 닫았다. PR #1은 빈 서버에서 뜨게 만들기와 입력 검증, PR #2는 누가 들어올 수 있는가(초대 코드, 토큰 회전, 멘션 정합성), PR #3은 운영에서 바꿔야 하는 값과 잔재 정리다.

# 1. 프론트 주소를 같은 출처로, 스키마는 Flyway로

```js
// 전: 재발급·소켓 주소가 localhost로 고정
axios.post('http://localhost:8080/api/auth/refresh', ...)
new SockJS('http://localhost:8080/ws')

// 후: 기본은 같은 출처. 운영은 nginx, 로컬은 Vite 프록시가 백엔드로 넘긴다
export const API_BASE_URL = import.meta.env.VITE_API_URL || '/api';
const WS_URL = import.meta.env.VITE_WS_URL || '/ws';
```

```yaml
# application-prod.yml: 스키마는 Flyway가 만들고, JPA는 검증만 한다
flyway:
  enabled: true
  baseline-on-migrate: true   # Flyway 도입 전의 기존 DB는 V1을 건너뛰고 V2부터
  baseline-version: 1
```

로컬은 `ddl-auto: update`로 빠르게 개발하고 Flyway는 운영에서만 켠다. `V1__init.sql`(테이블 전체)과 `V2__widen_message_content.sql`이 있고, `FlywayMigrationTest`와 `FlywayLegacyAdoptionTest`가 이를 검증한다. 운영 compose의 빌드 경로는 `build: .`로 고쳤고, 운영 설정은 `JWT_SECRET`을 기본값 없이 받아서 값이 없으면 기동이 실패한다. MySQL 헬스체크가 통과해야 백엔드가 뜨도록 compose의 `depends_on` 조건도 넣었다.

# 2. 입력 검증과 CSV

```java
// 빈 메시지·너무 긴 메시지는 DB 오류(500) 대신 400
if (content == null || content.isBlank()) throw new IllegalArgumentException("메시지 내용이 비어 있습니다.");
// 페이지 크기 상한
PageRequest.of(0, Math.max(1, Math.min(size, MAX_PAGE_SIZE)));
// 회원가입: 멘션 규칙과 맞춘 username
@Pattern(regexp = "^\\w{2,20}$") @Size(min = 8, max = 64)

// CSV: "=+-@"로 시작하면 엑셀이 수식으로 실행하므로 앞에 ' 를 붙이고, 쉼표·따옴표는 감싼다
static String csvField(String value) { ... }
```

활동 요약(`getRoomActivitySummary`)도 그 방의 로그와 방 멤버만 세도록 바꿨다. 이전에는 `roomId`를 무시하고 합산했다.

# 3. 초대 코드로만 방에 참가

방 id만 알면 아무나 `POST /rooms/{id}/join`으로 들어올 수 있었다. 8번 글의 멤버십 검증은 "이미 멤버인가"만 막았지 "멤버가 되는 길"은 열려 있었다. 방마다 10자리 초대 코드를 두고 참가 API는 코드로만 열었다.

```java
// 헷갈리는 문자(0/O, 1/I/L)를 뺀 대문자·숫자, SecureRandom
private static final String INVITE_CODE_CHARS = "ABCDEFGHJKMNPQRSTUVWXYZ23456789";

public ChatRoomResponse joinByInviteCode(String inviteCode, Long userId) {
    ChatRoom room = chatRoomRepository.findByInviteCode(inviteCode.trim().toUpperCase())
            .orElseThrow(() -> new IllegalArgumentException("유효하지 않은 초대 코드입니다."));
    addMember(room, userService.findById(userId));
    ...
}
```

코드가 유출되면 방장(HOST)만 재발급할 수 있고, 이전 코드는 즉시 무효가 된다. 방 id는 순차 숫자라 추측이 쉽지만 코드는 추측하기 어렵고 방장이 무효화할 수 있다. 아직 코드에 만료 시간은 없다.

# 4. Refresh Token 회전과 재사용 감지

재발급할 때마다 새 Refresh Token을 주고, 쓴 것은 Redis에서 지운다. 이미 쓴 토큰이 다시 오면 탈취 후 재사용으로 보고 그 유저의 모든 Refresh Token을 폐기한다.

```java
public Optional<AuthResponse> rotate(String refreshToken) {
    ...
    if (!refreshTokenStore.consume(tokenId, userId)) {      // 저장소에 없다 = 이미 썼다
        refreshTokenStore.revokeAll(userId);                // 그 유저의 모든 Refresh Token 폐기
        return Optional.empty();                            // 컨트롤러가 401
    }
    return Optional.of(issue(userId, email));
}

// Redis: GETDEL로 동시에 두 번 요청해도 한쪽만 성공
String owner = redisTemplate.opsForValue().getAndDelete("refresh:" + tokenId);
```

Refresh Token이 한 번 털리면 7일 동안 유효하지만, 한 번만 쓰이게 하면 도둑과 본인 중 한쪽이 먼저 쓰고 다른 쪽이 쓰는 순간 재사용으로 드러난다. 로그아웃은 Refresh Token을 폐기한다. Access Token은 stateless라서 만료(30분)까지는 유효하다. 네트워크 재시도로 같은 토큰이 두 번 오는 정상 사용자도 로그아웃될 수 있어서, 실무에서는 짧은 유예 시간을 두는 방식도 검토한다. 테스트에서는 Redis 대신 `InMemoryRefreshTokenStore`를 쓴다.

# 5. 멘션은 메시지와 같은 트랜잭션에, 알림은 커밋 뒤에

```java
// 전: 알림을 트랜잭션 안에서 바로 전송
messagingTemplate.convertAndSend("/topic/user." + mentioned.getId(), ...);

// 후: 이벤트만 발행하고, 리스너가 커밋 후에 전송
eventPublisher.publishEvent(new MentionNotificationEvent(mentioned.getId(), text));
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onMention(MentionNotificationEvent event) { ... }
```

멘션 저장도 메시지 저장과 같은 트랜잭션으로 묶어서, 메시지만 저장되고 멘션이 빠지는 일이 없다. 롤백된 메시지에 대한 알림이 나가거나, 알림을 받고 조회했는데 메시지가 아직 없는 경우를 막는다. 멘션된 유저는 한 번에 조회한다(`findByUsernameIn`).

# 6. PR #3: CORS 통합, 잔재 정리, Task 완료 시각

- REST와 WebSocket이 같은 허용 출처 목록(`app.cors.allowed-origins`)을 쓴다. 같은 출처(nginx 프록시)는 목록과 상관없이 허용되고, 다른 도메인에서 부를 때만 추가한다.
- 요청마다 찍던 INFO 로그와 임시 STOMP 테스트 페이지를 지웠다.
- Task를 같은 상태로 다시 바꾸면(완료 → 완료) 무시해서 `completedAt`과 소요 시간이 바뀌지 않게 했다.

# 테스트 결과

이 PR들에서 추가한 테스트(`MentionNotificationTest`, `CsvFieldTest`, Flyway 테스트, 초대 코드·토큰 회전 케이스)를 포함해 `./gradlew test`를 로컬에서 돌렸고, 2026-12-13 기준 전체 42개 테스트(9개 클래스)가 실패 0으로 통과했다.

---

*이 글은 Flowork를 AI(Claude)와 함께 점검·수정하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드는 [저장소](https://github.com/jsy-codes/flowork)에 있습니다.*
