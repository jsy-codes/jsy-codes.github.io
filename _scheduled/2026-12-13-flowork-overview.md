---
layout: post
title: "Flowork 1/10: 팀 기여를 기록하는 협업 플랫폼, 한눈에 보기"
date: 2026-12-13 22:53:47 +0900
categories: [flowork, 도메인 설계]
description: "채팅, Task, 활동 기록을 하나의 흐름으로 묶어 팀 기여 구조를 자동으로 쌓는 Flowork의 문제 정의와, 요청 한 건이 지나가는 길."
tags: [Spring Boot, WebSocket, Redis, 설계]
render_with_liquid: false
---

> Flowork 학습 노트 시리즈 1/10. 커밋 순서대로 코드가 어떻게 바뀌었는지, 왜 그렇게 고쳤는지 정리한 기록이다.

# Flowork가 푸는 문제

GitHub은 코드 기여를, Jira는 티켓 완료를, Slack은 메시지 로그를 남긴다. 그런데 "팀으로서 어떻게 협업했는가"를 한 곳에 기록하는 도구는 없다. 프로젝트 후반에 기여가 불명확하다는 갈등이 생기면 Slack 로그를 수동으로 뒤지는 것이 전부다.

Flowork는 대화 → Task 생성 → 실행 → 완료의 흐름을 한 서비스 안에서 하게 하고, 그 과정의 모든 활동을 ActivityLog로 자동 수집해 멤버별 breakdown(Task 완료 몇 개, 메시지 몇 건, 멘션 몇 회)으로 보여 준다. 단일 점수로 줄을 세우지 않고 항목별로 공개해서, 메시지 도배 같은 점수 최적화 행동이 바로 드러나게 했다.

| 기능 | 내용 |
| --- | --- |
| 실시간 채팅 | WebSocket(STOMP), 방 단위 메시지, 읽음 표시, 커서 기반 페이지네이션 |
| 멘션 | `@이름` 파싱, 개인 알림, 기여 이벤트로 기록 |
| Task | 채팅 중 생성, 담당자 지정, 상태 변경, 원본 메시지 연결 |
| 기여 대시보드 | 멤버별 활동 집계, 팀 건강도, CSV 내보내기 |
| 인증 | JWT(Access/Refresh), WebSocket 연결 시 토큰 검증 |

기술 스택은 Java 17, Spring Boot, MySQL, Redis, React(Vite), Docker다.

# 요청 한 건이 지나가는 길

메시지를 보내는 경우를 따라가면 서비스 전체의 모양이 보인다.

```text
브라우저
  │  STOMP /pub/chat.send  (JWT는 연결할 때 검증)
  ▼
StompChannelInterceptor ── 토큰 종류·방 멤버십 검사
  ▼
ChatMessageController → MessageService → DB 저장
  │                         ├─ /topic/room.{id} 로 브로드캐스트
  │                         └─ ActivityLogEvent 발행
  ▼  (커밋 이후, 전용 스레드풀)
ActivityLogService → ActivityLog 저장 → 방 캐시 무효화
  ▼
대시보드 조회: ContributionService → Redis 캐시 → (없으면) DB GROUP BY
```

한 줄로 줄이면 **저장은 동기, 기록은 커밋 뒤 비동기, 조회는 캐시 우선**이다. 이 시리즈는 이 구조가 만들어진 순서를 따라가면서, 처음에 틀렸던 부분과 고친 이유를 같이 적는다.

# 시리즈 구성

1. 이 글: 문제와 전체 그림
2. 환경 세팅과 JWT 인증
3. WebSocket 채팅
4. 멘션과 Task
5. ActivityLog와 기여도 집계, 캐시
6. 프론트엔드와 배포 준비
7. 숫자가 틀리던 집계를 고친 과정
8. 인증과 권한 점검: 토큰 종류, 401과 403, 방 멤버십
9. 빈 서버에서 뜨게 만들기, 초대 코드, 토큰 회전
10. 한 일과 하지 않은 일

# 이 시리즈를 읽는 법

각 글은 **무엇을 만들었나 → 코드(전/후) → 왜 그렇게 했나 → 실무에서 쓰는 법 → 검증 방법** 순서다. 아직 확인하지 못한 것(테스트 실행 결과, 실제 배포 등)은 숨기지 않고 "확인하지 못했다"고 적었다.

---

*이 글은 Flowork를 AI(Claude)와 함께 점검·수정하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드는 [저장소](https://github.com/jsy-codes/flowork)에 있고, 직접 실행해 확인하지 못한 부분은 본문에 "확인하지 못했다"고 적어 두었습니다.*
