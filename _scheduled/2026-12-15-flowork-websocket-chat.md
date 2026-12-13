---
layout: post
title: "Flowork 3/10: WebSocket(STOMP) 실시간 채팅"
date: 2026-12-15 20:44:09 +0900
categories: [flowork, 실시간]
description: "STOMP로 방 단위 실시간 메시지를 구현하고, 연결 때 JWT를 검증하고, 커서 방식으로 채팅 내역을 불러온 과정."
tags: [WebSocket, STOMP, Redis, 페이지네이션]
render_with_liquid: false
---

> Flowork 학습 노트 시리즈 3/10. 커밋 순서대로 코드가 어떻게 바뀌었는지, 왜 그렇게 고쳤는지 정리한 기록이다.

# 만든 것

채팅방 생성·참가·목록 API(REST), WebSocket(STOMP) 설정, 연결 시 JWT를 검사하는 인터셉터, 메시지 저장과 조회, Redis에 읽음 위치와 접속 상태를 저장하는 코드다.

# 소켓 설정과 인증

클라이언트는 `/ws`로 연결하고, 서버가 뿌리는 곳은 `/topic`, 클라이언트가 보내는 곳은 `/pub`이다.

```java
registry.addEndpoint("/ws").withSockJS();
registry.enableSimpleBroker("/topic","/queue");        // 구독 경로
registry.setApplicationDestinationPrefixes("/pub");    // 발행 경로
registration.interceptors(stompChannelInterceptor);    // CONNECT 시 JWT 검사
```

```java
if (StompCommand.CONNECT.equals(accessor.getCommand())) {
    String token = extractToken(accessor);
    if (token == null || !jwtTokenProvider.validateToken(token)) {
        throw new IllegalArgumentException("유효하지 않은 토큰입니다.");
    }
    accessor.setUser(new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities()));
    redisTemplate.opsForValue().set("users:online:" + userId, "true", 30, TimeUnit.MINUTES);
}
```

WebSocket은 연결된 뒤의 메시지가 HTTP 필터를 지나지 않는다. 그래서 STOMP 채널 앞에서 따로 인증해야 한다. 접속 표시는 TTL로 자동 만료되게 Redis에 두었다.

# 메시지 수신·저장·방송

```java
@MessageMapping("/chat.send")
public void sendMessage(ChatMessageRequest request, Principal principal) {
    CustomUserDetails user = (CustomUserDetails) ((UsernamePasswordAuthenticationToken) principal).getPrincipal();
    ChatMessageResponse response = messageService.saveMessage(request.getRoomId(), user.getUserId(), request.getContent());
    messageService.updateLastRead(request.getRoomId(), user.getUserId(), response.getId());
    messagingTemplate.convertAndSend("/topic/room." + request.getRoomId(), response);
}
```

처음에는 `@AuthenticationPrincipal`을 썼는데, REST 컨트롤러와 달리 `@MessageMapping` 메서드에서는 사용자가 채워지지 않았다. 연결 때 인터셉터가 `accessor.setUser(...)`로 넣은 값이 `Principal`로 들어오므로, 그것을 받아 직접 형변환하는 방식으로 바꿨다.

# 채팅 내역: 커서 페이지네이션

```java
Slice<Message> findByChatRoomOrderByIdDesc(ChatRoom room, Pageable pageable);          // 첫 페이지
Slice<Message> findByChatRoomAndIdLessThanOrderByIdDesc(ChatRoom room, Long id, Pageable pageable); // 다음 페이지
```

`OFFSET` 방식은 새 메시지가 계속 들어오는 채팅에서 페이지 경계가 밀려 중복·누락이 생긴다. id로 자르면 이를 피하고 PK 인덱스를 탄다. `Slice`는 총 개수를 세는 COUNT 쿼리를 생략한다.

# 왜 이렇게 했나

- **WebSocket + STOMP**: HTTP는 서버가 먼저 보낼 수 없다. 연결을 유지하는 WebSocket에 메시지 형식(목적지, 구독)을 얹은 것이 STOMP이고, 방마다 토픽을 나눠 그 방 사람에게만 뿌릴 수 있다.
- **SockJS**: WebSocket이 막힌 환경에서 다른 방식으로 대신 연결하는 대체 수단이다.
- **읽음 위치를 Redis에**: 자주 바뀌고 유실돼도 치명적이지 않아 DB보다 빠른 저장소가 맞다.

# 실무에서 쓰는 법

- 실시간 기능은 "연결 시 인증, 구독 시 권한, 전송 시 권한"을 따로 검사해야 한다. 이 시점의 Flowork는 연결 시 인증만 있어서 로그인한 사용자가 아무 방이나 구독할 수 있었다. 이 구멍은 8번 글에서 막는다.
- 서버가 여러 대가 되면 메모리 기반 `SimpleBroker`는 서버끼리 메시지를 공유하지 못한다. 그때 Redis Pub/Sub이나 외부 브로커를 쓴다. 이 확장은 기획서의 확장 계획에 있다.

# 검증 방법

1. 두 브라우저 창에서 같은 방에 연결해 한쪽이 보낸 메시지가 다른 쪽에 뜨는지 본다.
2. Redis에서 `users:online:{userId}`, `read:{roomId}:{userId}` 값을 확인한다.
3. 현재는 `StompChannelInterceptorTest`가 구독 권한과 CONNECT 거부를 단위 테스트로 다룬다. 실제 WebSocket 연결 시나리오 테스트는 추후 보강할 계획이다.

---

*이 글은 Flowork를 AI(Claude)와 함께 점검·수정하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드는 [저장소](https://github.com/jsy-codes/flowork)에 있습니다.*
