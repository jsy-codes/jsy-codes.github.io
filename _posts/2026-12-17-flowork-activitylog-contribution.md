---
layout: post
title: "Flowork 5/10: ActivityLog와 기여도 집계, Redis 캐시"
date: 2026-12-17 22:08:38 +0900
categories: [flowork, 성능]
description: "활동 기록을 이벤트로 분리하고, 멤버별 기여 집계를 Redis에 캐시하고, CSV로 내보낸 과정. 그리고 이 첫 버전이 숫자를 틀리게 낼 수 있었던 이유."
tags: [Spring Event, Redis, 캐시, 집계]
render_with_liquid: false
---

> Flowork 학습 노트 시리즈 5/10. 커밋 순서대로 코드가 어떻게 바뀌었는지, 왜 그렇게 고쳤는지 정리한 기록이다.

# 만든 것

Flowork의 핵심인 팀 기여도 대시보드의 백엔드다. 대화·멘션·Task에서 일어난 활동을 로그로 쌓고, 방 단위로 멤버별 활동 수를 집계하고, 결과를 Redis에 캐시하고, CSV로 내보낸다.

# 활동 기록을 이벤트로

서비스가 로그 저장소를 직접 부르면 서로 의존하고, 로그 저장이 느려지면 채팅 응답도 느려진다. 서비스는 이벤트만 발행하고, 저장은 리스너가 별도 스레드에서 한다.

```java
// 전: 서비스가 로그 저장소를 직접 호출
activityLogService.log(userId, ActivityType.MESSAGE_CREATED, message.getId());

// 후 (MessageService): 이벤트만 발행
eventPublisher.publishEvent(new ActivityLogEvent(senderId, ActivityType.MESSAGE_CREATED, message.getId()));

// 후 (ActivityLogService): 이벤트를 받아 별도 스레드에서 저장
@Async
@EventListener
public void handleActivityLogEvent(ActivityLogEvent event) { ... activityLogRepository.save(logEntry); ... }
```

# 집계와 캐시

```java
@Cacheable(value = "contrib:summary", key = "#roomId")
public List<ContributionResponse> getContributions(Long roomId) {
    ...
    return members.stream().map(user -> buildContribution(user, room)).toList();
}
// CacheConfig: RedisCacheConfiguration.defaultCacheConfig().entryTtl(Duration.ofMinutes(10))
```

대시보드는 자주 열리는데 집계 쿼리는 멤버·로그가 늘수록 무겁다. 같은 방의 집계를 10분 동안 재사용한다. TTL은 무효화가 빠지더라도 너무 오래된 값이 남지 않게 하는 안전장치다. CSV 내보내기는 "팀 평가·공모전 제출용 기여 증명"이라는 기획 목적을 위한 기능이다.

# 이 첫 버전의 문제

화면에는 정상으로 보이지만 숫자가 틀릴 수 있는 구조였다. 모두 다음 글에서 고친다.

| 문제 | 원인 |
| --- | --- |
| 여러 방의 활동이 합산됨 | 이벤트에 `roomId`가 없고, 집계가 `countByUserIdAndType(userId, type)`라 유저 전체 기준 |
| 멤버 수만큼 쿼리가 늘어남 | 멤버마다 `count` 쿼리 4번 + Task 조회 1번 |
| 롤백돼도 로그가 남을 수 있음 | 리스너가 `@EventListener`라 발행 즉시(커밋 전) 실행 |
| 캐시가 최대 10분 뒤처짐 | 무효화 메서드를 만들었지만 호출하는 곳이 없었다 |
| 완료 수가 정확하지 않음 | `TASK_COMPLETED` 로그 개수를 완료 수로 사용(되돌려도 안 줄어듦) |
| 메시지 없는 Task가 빠짐 | 방을 `t.message.chatRoom`으로 찾아서 message가 없으면 제외 |

# 실무에서 쓰는 법

- 캐시는 "무엇을 언제 지울지"를 먼저 정한다. 쓰기 시점에 지우는 방식과 TTL을 함께 쓴다.
- 통계·정산에 쓰이는 숫자는 화면이 아니라 집계 결과를 테스트로 고정한다. 화면이 정상이어도 숫자는 틀릴 수 있다.
- CSV는 값에 쉼표·따옴표·줄바꿈이 있으면 이스케이프해야 하고, `=`로 시작하는 값은 엑셀이 수식으로 실행할 수 있어 앞에 문자를 붙여야 한다. 이 첫 버전은 하지 않았고 9번 글에서 고친다.

# 검증 방법

1. `ContributionIntegrationTest`가 방 단위 분리, 완료 되돌리기, 롤백 시 로그 없음 등을 다룬다.
2. 캐시는 `redis-cli`에서 `KEYS contrib*`로 키가 생기는지, `TTL <key>`로 남은 시간을 본다. 키는 `contrib:summary::1`처럼 `::`로 이어진다.
3. 캐시 효과를 수치로 말하려면 전후 응답 시간과 쿼리 수를 재야 한다. 이 측정은 추후 보강할 항목이다.

---

*이 글은 Flowork를 AI(Claude)와 함께 점검·수정하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드는 [저장소](https://github.com/jsy-codes/flowork)에 있습니다.*
