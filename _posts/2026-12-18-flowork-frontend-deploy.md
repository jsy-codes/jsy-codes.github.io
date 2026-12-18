---
layout: post
title: "Flowork 6/10: 프론트엔드와 배포 준비"
date: 2026-12-18 22:25:36 +0900
categories: [flowork, 인프라]
description: "React 화면의 구조, axios 인터셉터와 STOMP 훅, 멀티스테이지 Docker 빌드와 nginx 프록시. 그리고 배포 파일을 만들었지만 실제로는 안 뜨던 이유."
tags: [React, Docker, nginx, 배포]
render_with_liquid: false
---

> Flowork 학습 노트 시리즈 6/10. 커밋 순서대로 코드가 어떻게 바뀌었는지, 왜 그렇게 고쳤는지 정리한 기록이다.

# 만든 것

백엔드 API를 쓰는 React 화면(로그인, 채팅, Task 패널, 기여도 대시보드)과, 이 둘을 한 번에 띄우는 Docker 파일이다.

```text
frontend/src/
  api/         auth.js, chat.js, task.js, contribution.js, axios.js
  store/       authStore.js, chatStore.js          (zustand)
  hooks/       useWebSocket.js
  pages/       LoginPage, SignupPage, ChatPage, DashboardPage
  components/  chat/, task/TaskPanel, dashboard/ContributionChart
```

화면 파일이 통신 코드를 직접 담지 않게 나누면, 주소나 토큰 방식이 바뀔 때 고칠 곳이 한 곳이다.

# 토큰 처리와 실시간 연결

axios 인터셉터가 요청마다 `Authorization` 헤더를 붙이고, 401이 오면 Refresh Token으로 한 번 재발급해 원래 요청을 다시 보낸다. `useWebSocket` 훅은 토큰을 연결 헤더에 넣고 방 토픽과 개인 토픽을 구독한다.

```js
api.interceptors.response.use((r) => r, async (error) => {
    if (error.response?.status === 401 && !original._retry) {
        original._retry = true;
        const { data } = await axios.post('http://localhost:8080/api/auth/refresh', ...);
        ...
        return api(original);
    }
    return Promise.reject(error);
});
```

# 배포 파일

백엔드는 빌드 단계와 실행 단계를 나눠 최종 이미지에는 JRE와 jar만 담는다. 프론트도 같은 방식으로 빌드된 정적 파일만 nginx에 올리고, nginx가 `/api`와 `/ws`를 백엔드로 전달한다.

```dockerfile
FROM eclipse-temurin:17-jdk-alpine AS build
...
RUN ./gradlew bootJar -x test

FROM eclipse-temurin:17-jre-alpine
COPY --from=build /app/build/libs/*.jar app.jar
```

멀티스테이지 빌드는 JDK·Node 같은 빌드 도구가 최종 이미지에 들어가지 않아 이미지가 작아지고 공격 면이 줄어든다.

# 개선한 점

배포 파일을 만들었지만 실제로 배포해 본 적이 없어서 아래 문제가 그대로 있었다. 이 글을 쓰면서 코드로 확인한 것들이다(9번 글에서 해결).

- 토큰 재발급과 소켓 주소가 `http://localhost:8080`으로 고정돼 운영에서는 사용자 컴퓨터를 가리킨다. 일반 API 호출만 환경변수로 바꿀 수 있었다.
- `ddl-auto: validate`는 테이블이 없는 빈 운영 DB에서 실패하므로, 스키마를 만드는 수단(Flyway)이 필요했고 이후 글에서 적용했다.
- 운영 compose의 `build: ./flowork`는 저장소 안에 없는 경로였다.
- 프론트 `ngix.conf`는 파일명 오타라 `COPY nginx.conf`에서 Docker 빌드가 실패했다.

# 실무에서 쓰는 법

- 프론트가 호출하는 주소는 빌드 시점 환경변수나 상대 경로로 두고 코드에 `localhost`를 적지 않는다. "내 컴퓨터에서는 된다"의 전형적인 원인이다.
- 배포 파일은 작성했는지가 아니라 **빈 환경에서 한 번 띄워 봤는지**로 검증한다. 스키마 생성, 비밀값 주입, 외부 주소가 가장 먼저 깨진다.
- 토큰을 `localStorage`에 두면 XSS에 취약하다. Refresh Token을 `HttpOnly` 쿠키에 두는 선택지도 같이 검토한다. Flowork는 둘 다 `localStorage`에 둔다.

# 검증 방법

로컬에서 `docker compose up -d`와 `npm run dev`로 화면을 띄우고 로그인부터 채팅, Task, 대시보드까지 직접 시나리오를 한 번 타 본다. 프론트 자동 테스트는 추후 보강할 계획이다.

---

*이 글은 Flowork를 AI(Claude)와 함께 점검·수정하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드는 [저장소](https://github.com/jsy-codes/flowork)에 있습니다.*
