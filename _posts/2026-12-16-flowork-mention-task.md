---
layout: post
title: "Flowork 4/10: 멘션과 Task, 대화에서 업무로"
date: 2026-12-16 20:18:47 +0900
categories: [flowork, 도메인 설계]
description: "@멘션 파싱과 알림, 채팅에서 만든 Task와 상태 변경, 그리고 처음 구현의 문제들."
tags: [멘션, Task, JPA]
render_with_liquid: false
---

> Flowork 학습 노트 시리즈 4/10. 커밋 순서대로 코드가 어떻게 바뀌었는지, 왜 그렇게 고쳤는지 정리한 기록이다.

# 만든 것

메시지에 `@이름`을 쓰면 그 사람에게 알림이 가고 기록이 남는 기능, 그리고 대화 중 만든 업무(Task)를 담당자에게 배정하고 상태를 바꾸는 기능이다. "대화 → Task → 실행 → 완료"라는 Flowork의 핵심 흐름 중 대화 다음 단계들이 여기서 생겼다.

# 멘션 처리

본문에서 `@단어`를 찾아 실제 사용자면 멘션을 저장하고 그 사람의 개인 채널로 STOMP 알림을 보낸다.

```java
private static final Pattern MENTION_PATTERN = Pattern.compile("@(\\w+)");

for (String username : usernames) {
    userRepository.findByUsername(username).ifPresent(mentioned -> {
        if (mentioned.getId().equals(mentioner.getId())) return;      // 자기 자신 제외
        mentions.add(Mention.builder().message(message)
                .mentioner(mentioner).mentioned(mentioned).build());
        messagingTemplate.convertAndSend("/topic/user." + mentioned.getId(),
                buildNotification(mentioner.getUsername(), message));  // 개인 알림
    });
}
mentionRepository.saveAll(mentions);
```

정규식으로 `@이름` 형태만 뽑고, 진짜 사용자인지는 DB로 확인한다. 임의의 `@단어`가 알림을 만들지 않게 하려는 것이다.

# Task 생성과 상태 변경

Task는 원본 메시지 id를 들고 있어 어떤 대화에서 나온 업무인지 남는다. 이것이 대화와 작업을 한 흐름으로 잇는 Flowork의 차별점이다.

```java
@Transactional
public TaskResponse updateStatus(Long taskId, TaskStatus status, Long userId) {
    Task task = taskRepository.findById(taskId).orElseThrow(...);
    task.updateStatus(status);        // JPA 변경 감지로 커밋 시 UPDATE
    ...
}
```

# 개선한 점

- 처음 `Task`는 생성하자마자 `completedAt`이 채워져서, 완료 전에도 소요 시간이 계산됐다. 생성 시에는 상태를 `PENDING`으로 두고, 완료로 바뀔 때만 시각을 채우도록 고쳤다. 완료를 되돌리면 `completedAt`도 비운다.
- 처음 Task는 소속 방(`chatRoom`) 없이 원본 메시지로만 방을 찾았다. 메시지 없이 만든 Task는 어느 방에도 속하지 않게 되는 문제가 있어서, 나중에 방을 필수 필드로 넣었다.
- 멘션 저장소가 엉뚱한 패키지(`activity`)에 들어 있어 옮겼다.

# 실무에서 쓰는 법

- 알림은 트랜잭션이 커밋된 뒤에 보낸다. 처음 구현은 트랜잭션 안에서 바로 보내서 롤백돼도 알림은 이미 나갔다. 이 문제는 9번 글에서 해결한다.
- 상태 변경은 허용되는 전이(대기 → 진행 → 완료)를 서버가 검사해야 한다. 지금도 같은 상태 재요청만 무시하고 순서는 검사하지 않는다.
- 멘션 파서의 `\w`는 영문·숫자·`_`만 인식한다. 회원가입 username을 같은 규칙으로 제한해서 멘션이 안 잡히는 이름 자체를 만들 수 없게 했다.

# 검증 방법

1. 두 사용자로 연결한 뒤 한 사용자가 `@다른사람`이 든 메시지를 보내면 다른 사용자의 `/topic/user.{id}` 구독에 알림이 도착하는지 본다.
2. `ApiIntegrationTest`의 멘션 규칙(중복, 자기 자신, 없는 사용자, 비멤버 제외)과 `ContributionIntegrationTest`의 Task 완료·되돌리기 테스트가 이를 다룬다. 이 글을 쓰는 시점에 새 테스트의 실행 결과는 확인하지 못했다.

---

*이 글은 Flowork를 AI(Claude)와 함께 점검·수정하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드는 [저장소](https://github.com/jsy-codes/flowork)에 있습니다.*
