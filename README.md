# jsy-codes.github.io

Jekyll(minima)로 만든 개발 블로그입니다. `_posts`의 글 날짜가 미래이면 빌드에서 빠지고,
GitHub Actions가 매시간 다시 빌드해서 정해 둔 시각 이후 첫 빌드에 공개됩니다.

## 처음 설정

1. 이 저장소를 `jsy-codes/jsy-codes.github.io`(public)로 푸시
2. 저장소 Settings → Pages → Build and deployment → Source를 **GitHub Actions**로 선택
3. Actions 탭에서 `Deploy blog`가 초록색인지 확인

## 로컬 확인

```bash
bundle install
bundle exec jekyll serve --future   # 예약 글까지 미리 보기
```

## 알아 둘 점

- 예약 공개는 최대 1시간 정도 늦을 수 있다(GitHub의 cron 지연).
- 공개 저장소는 60일간 활동이 없으면 예약(cron) 워크플로가 꺼진다. 그때는 Actions 탭에서 다시 켠다.
