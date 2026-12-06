# jsy-codes.github.io

Jekyll(minima)로 만든 개발 블로그입니다. `_posts`의 글 날짜가 미래이면 빌드에서 빠지고,
GitHub Actions가 매시간 다시 빌드해서 정해 둔 시각 이후 첫 빌드에 공개됩니다.



## 글 추가하기

- 글 머리말의 `categories`는 `[프로젝트, 주제]` 순서로 쓴다(예: `[book-lecture-shop, 동시성]`).
- 새 프로젝트는 `_data/projects.yml`에, 노출 순서는 `_config.yml`의 `project_order`, `topic_order`에 추가한다. 여기에 없는 주제는 카테고리 페이지에 안 나온다.
