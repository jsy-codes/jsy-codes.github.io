---
layout: post
title: "Flowork 7/10: 화면은 정상인데 숫자가 틀리던 집계 고치기"
date: 2026-12-19 21:33:49 +0900
categories: [flowork, 성능]
description: "방 단위 집계, GROUP BY 한 번, 현재 상태 기준 완료 수, 커밋 이후 이벤트 처리, 캐시 장애 대응을 하나씩 고치고 테스트로 고정한 과정."
tags: [JPA, N+1, TransactionalEventListener, Redis, 테스트]
render_with_liquid: false
---

> Flowork 학습 노트 시리즈 7/10. 커밋 순서대로 코드가 어떻게 바뀌었는지, 왜 그렇게 고쳤는지 정리한 기록이다.

5번 글의 집계는 화면에는 정상으로 보이지만 숫자가 틀릴 수 있는 구조였다. 이 글은 그것을 고친 단계이고, 프로젝트에서 가장 배운 것이 많은 부분이다.

# 1. 활동을 방 단위로 세기

팀 기여도의 "팀"은 방이다. 유저 전체 활동을 세면 여러 팀에 속한 사람의 숫자가 부풀려진다. 이벤트와 로그에 `roomId`를 추가하고, 집계를 유저 단위에서 방 단위로 바꿨다. 멤버마다 쿼리를 보내던 것은 한 번의 `GROUP BY`로 합쳤다.

```java
// 전: 멤버마다 실행, 모든 방의 활동이 합산됨
activityLogRepository.countByUserIdAndType(userId, ActivityType.MESSAGE_CREATED);

// 후: 방 하나에 대해 한 번에
@Query("SELECT a.userId, a.type, COUNT(a) FROM ActivityLog a " +
       "WHERE a.roomId = :roomId GROUP BY a.userId, a.type")
List<Object[]> countGroupByUserAndType(@Param("roomId") Long roomId);
```

멤버가 N명이면 쿼리가 N에 비례해 늘어나는(N+1) 구조를, 멤버 수와 상관없이 일정한 쿼리 수로 바꾼 것이다. 건강도 지표도 같은 방식으로 방 단위 쿼리 2개로 줄였다.

# 2. 완료 Task 수는 로그가 아니라 현재 상태로

```java
// 전: TASK_COMPLETED 로그 개수 → 완료했다 되돌려도 안 줄어든다
c.getOrDefault(ActivityType.TASK_COMPLETED, 0L)

// 후: 현재 COMPLETED인 Task를 담당자별로 다시 세기
done.size()
```

로그는 "일어난 일의 기록"이고, "지금 완료된 개수"는 현재 상태에서 나온다. 둘을 같은 것으로 보면 되돌리기 같은 동작에서 숫자가 틀린다. 이력용 로그는 그대로 남긴다. Task가 방을 직접 가지면서(`chatRoom` 필수) 메시지 없이 만든 Task도 집계에 들어간다.

# 3. 이벤트는 커밋 뒤에, 전용 스레드풀에서

```java
// 전
@Async
@EventListener

// 후
@Async("activityExecutor")
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT, fallbackExecution = true)

// AsyncConfig: core 2 / max 4 / queue 100, 가득 차면 호출 스레드가 직접 실행
executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
```

메시지나 Task 저장이 롤백됐는데 "생겼다"는 기록이 남으면 안 된다. 로그를 저장한 뒤에 방 캐시를 지운다. `CallerRunsPolicy`는 큐가 찼을 때 로그를 버리지 않는 대신 그 요청이 느려진다는 트레이드오프가 있다.

# 4. 캐시 장애 대응

Redis가 죽어도 요청이 실패하지 않게, 캐시 조회 실패 시 경고만 남기고 DB로 대체하는 에러 핸들러를 뒀다. 캐시는 빠르게 하려는 추가 장치인데 그것이 죽었다고 서비스 전체가 죽으면 본말이 전도된다. Redis 장애 시 DB 대체 동작의 테스트는 추후 보강할 항목이다.

# 5. 테스트로 고정

`ContributionIntegrationTest`가 위 수정을 하나씩 고정한다.

| 테스트 | 고정하는 것 |
| --- | --- |
| `completedCountFollowsCurrentState` | 완료 후 되돌리면 완료 수가 줄고, 이력 로그는 남는다 |
| `contributionsAreScopedPerRoom` | 같은 유저가 두 방에 있어도 집계가 방별로 분리된다 |
| `rolledBackTransactionLeavesNoActivityLog` | 롤백되면 로그가 남지 않는다 |
| `cannotAssignNonMember` | 방 멤버가 아닌 사람을 담당자로 못 정한다 |
| `healthIsScopedPerRoom` | 팀 건강도도 방 단위로 집계된다 |

이 테스트 클래스에는 `@Transactional`을 붙이지 않았다. 붙이면 테스트가 끝날 때 롤백돼서 `AFTER_COMMIT` 리스너가 아예 실행되지 않기 때문이다. 그래서 비동기 저장을 기다리는 `waitUntil` 도우미를 썼다.

# 작은 실수들

- `@EntityGraph(attributePaths = "users")`가 엔티티 필드 이름(`user`)과 달라서 고쳤다.
- `TaskRepository`가 Spring Data의 `@Param`이 아니라 `io.lettuce...Param`을 import하고 있었다. IDE 자동 import가 같은 이름의 다른 클래스를 고른 흔한 실수다.
- 한 커밋의 메시지는 "스레드와 캐시 개선"인데 실제로는 화면 수정과 빈 클래스만 들어 있었고 본체는 다음 커밋에 있었다. 커밋 메시지가 내용과 다르면 나중에 히스토리를 추적하기 어렵다.
- 토큰 전체를 찍던 로그를 제거했다.

# 실무에서 쓰는 법

- 집계·통계 기능은 "어느 범위에서 세는가"(방, 팀, 기간)를 먼저 정의하고 그 정의를 테스트로 고정한다. 화면 스크린샷만으로는 숫자의 정확성을 보증할 수 없다.
- 비동기 처리는 스레드풀 크기와 거부 정책을 명시하고, 대기열 길이 같은 지표를 같이 본다.
- 이 테스트들은 H2에서 돌기 때문에 MySQL 고유 동작은 잡지 못한다.

---

*이 글은 Flowork를 AI(Claude)와 함께 점검·수정하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드는 [저장소](https://github.com/jsy-codes/flowork)에 있습니다.*
