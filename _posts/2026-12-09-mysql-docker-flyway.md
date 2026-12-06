---
layout: post
title: "재설계 1-1: MySQL을 Docker Compose로 띄우고 Flyway로 스키마 관리하기"
date: 2026-12-09 09:37:18 +0900
categories: [book-lecture-shop, 인프라]
description: "H2를 걷어내고 MySQL을 도입하고, 시드 데이터 중복 삽입을 막고, Flyway와 ddl-auto validate로 스키마를 코드로 관리한 과정."
tags: [MySQL, Flyway, Docker]
render_with_liquid: false
---

> book-lecture-shop 재설계 시리즈 3/15. 개선 전 상태(태그 `v0-baseline`)에서 시작해 문제를 재현하고, 고치고, 숫자로 확인한 기록이다.

## 커밋 13 (단계 1-1): MySQL을 Docker Compose로 추가 (b0cd21f)

**문제**: 지금은 H2 파일 DB를 쓴다. 운영 DB와 다르면 락, 격리 수준, 인덱스 실행 계획이 달라서 재고 동시성(단계 3)과 쿼리 성능(단계 5) 결과를 믿을 수 없다. 그래서 먼저 실제 DB(MySQL 8)를 로컬에 같은 방식으로 띄울 수 있게 만든다.

**추가한 파일**

`docker-compose.yml` (핵심만)

```yaml
services:
  mysql:
    image: mysql:8.0
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_0900_ai_ci
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?.env 파일에 MYSQL_ROOT_PASSWORD를 설정하세요}
      MYSQL_DATABASE: ${MYSQL_DATABASE:?...}
    ports:
      - "${MYSQL_PORT:-3306}:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p${MYSQL_ROOT_PASSWORD}"]
```

`.env.example` (복사해서 `.env`로 사용, `.env`는 `.gitignore`로 제외)

```
MYSQL_ROOT_PASSWORD=change-me-root
MYSQL_DATABASE=book_lecture
MYSQL_USER=book
MYSQL_PASSWORD=change-me
MYSQL_PORT=3306
```

**왜 이렇게 썼나**

- `${VAR:?메시지}`: 변수가 없으면 컨테이너가 이상한 상태로 뜨지 않고 시작 단계에서 바로 에러를 낸다. `${VAR:-기본값}`은 값이 없을 때 기본값을 쓴다. 비밀번호는 `:?`(필수), 포트는 `:-`(선택)로 구분했다.
- `utf8mb4`: MySQL의 옛 `utf8`은 3바이트라 이모지가 깨진다. 서버 문자셋을 처음부터 고정한다.
- `volumes`: 컨테이너를 지워도 데이터가 남는다. 완전히 초기화하려면 `docker compose down -v`.
- `healthcheck`: 컨테이너가 떴다는 것과 DB가 요청을 받을 준비가 됐다는 것은 다르다. 앱이나 테스트가 연결을 시도하기 전에 `healthy`를 확인할 수 있다.
- 포트를 변수로 뺀 이유: 내 PC에 이미 MySQL이 3306을 쓰고 있으면 충돌한다. 그때 `.env`의 `MYSQL_PORT`만 바꾼다.

**실무에서 쓰는 포인트**

- 저장소에는 `.env.example`만 올리고 실제 값(`.env`)은 올리지 않는다. 새 팀원은 파일을 복사해서 값만 채운다.
- 로컬 DB 구성을 코드로 남기면 "내 PC에서는 되는데"가 줄고, 나중에 CI에서 같은 이미지를 쓸 수 있다.
- 이미지 태그를 `latest`로 두지 않고 `8.0`처럼 고정한다. 어느 날 갑자기 버전이 바뀌어 깨지는 일을 막는다.

**검증 방법**

```bash
cp .env.example .env
docker compose up -d
docker compose ps          # STATUS가 healthy가 되는지
docker compose exec mysql mysql -u book -p book_lecture -e "SHOW VARIABLES LIKE 'character_set_server';"
```

이 커밋은 아직 앱이 MySQL을 쓰도록 바꾸지 않는다(다음 커밋). 이 커밋의 확인은 컨테이너가 healthy가 되는지까지다. 확인 결과: 컨테이너가 healthy가 되는 것을 확인했다 (포트 충돌로 .env의 MYSQL\_PORT를 3307로 바꿔 실행).

## 커밋 14 (단계 1-2): MySQL 연결과 프로파일별 설정, H2 제거 (8f68101)

**문제**: 커밋 13에서 MySQL 컨테이너는 띄웠지만 앱은 여전히 H2에 연결돼 있다. 개발은 H2, 운영은 MySQL이면 락과 쿼리 동작이 달라 동시성과 성능 검증이 의미 없다.

**build.gradle**

```groovy
// before
implementation 'com.h2database:h2'

// after
runtimeOnly 'com.mysql:mysql-connector-j'
```

`runtimeOnly`는 컴파일에는 필요 없고 실행할 때만 필요한 의존성이라는 뜻이다. 버전은 Spring Boot가 관리하므로 적지 않는다.

**application.yml**: 공통 설정만 남기고 DB 접속 정보는 프로파일 파일로 옮겼다.

```yaml
# before: DB_URL, DB_DRIVER, JPA_DIALECT 등을 한 파일에서 H2 기본값으로 지정
# after
spring:
  config:
    import: optional:file:.env[.properties]
  profiles:
    default: dev
  jpa:
    properties:
      hibernate:
        format_sql: true
```

**application-dev.yml** (로컬 개발)

```yaml
spring:
  datasource:
    url: ${DB_URL:jdbc:mysql://localhost:${MYSQL_PORT:3306}/${MYSQL_DATABASE:book_lecture}?allowPublicKeyRetrieval=true}
    username: ${DB_USERNAME:${MYSQL_USER:book}}
    password: ${DB_PASSWORD:${MYSQL_PASSWORD:change-me}}
  jpa:
    hibernate:
      ddl-auto: ${JPA_DDL_AUTO:create}
```

**application-prod.yml** (운영)

```yaml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: validate
```

**왜 이렇게 썼나**

- `application-{profile}.yml`: 활성 프로파일의 파일이 `application.yml` 위에 덧씌워진다. 환경마다 다른 값(접속 정보, ddl-auto)만 프로파일 파일에 둔다.
- `${A:${B:기본값}}` 중첩: `DB_USERNAME`이 있으면 그 값, 없으면 `MYSQL_USER`, 그것도 없으면 기본값을 쓴다. 같은 `.env`를 docker compose와 앱이 함께 쓸 수 있다.
- `spring.config.import: optional:file:.env[.properties]`: `.env` 파일을 설정으로 읽는다. 끝의 `[.properties]`는 확장자가 없는 파일의 형식을 알려 주는 표기이고, `optional:`이라서 파일이 없어도 기동은 된다. IntelliJ 실행 설정에 환경변수를 따로 넣지 않아도 된다.
- `prod`에는 기본값이 없다: 환경변수를 빠뜨리면 로컬 DB로 조용히 붙지 않고 시작 단계에서 실패한다.
- `ddl-auto: validate`: 엔티티와 테이블이 다르면 고치지 않고 기동을 멈춘다. 운영 DB를 Hibernate가 마음대로 바꾸지 못하게 한다.
- `DB_DRIVER`, `JPA_DIALECT` 삭제: JDBC URL로 드라이버가 결정되고 Hibernate 6은 방언을 자동 판별하므로 직접 지정할 필요가 없다. 설정은 적을수록 틀릴 곳이 줄어든다.
- `allowPublicKeyRetrieval=true`: MySQL 8의 기본 인증 방식(caching\_sha2)에서 SSL 없이 비밀번호를 교환할 때 필요한 로컬 개발 편의 옵션이다. 중간자 공격에 취약해질 수 있어 운영 URL에는 넣지 않는다.

**실무에서 쓰는 포인트**

- 로컬/운영 설정 분리는 프로파일 파일, 비밀값은 환경변수 또는 비밀 저장소로 나눈다. 운영 비밀번호를 저장소에 두지 않는다.
- "기본값이 있는 설정"과 "없으면 실패해야 하는 설정"을 구분한다. 접속 정보에 운영 기본값을 두면 사고 때 원인을 찾기 어렵다.
- 개발과 운영의 DB 종류를 맞춘다. 이 프로젝트에서 재고 락과 쿼리 성능을 측정하려면 필수다.

**검증 방법**

```
1. docker compose up -d 후 healthy 확인
2. IntelliJ에서 BookLectureShopApplication 실행 → 콘솔에 Hibernate가 MySQL 방언으로 테이블을 만드는지, 에러 없이 기동하는지
3. http://localhost:8080 에서 로그인과 주문 동작
4. 컨테이너에서 docker compose exec mysql mysql -u book -p book_lecture -e "SHOW TABLES;"
```

**주의**: 이 커밋 이후 `./gradlew test`의 `contextLoads`는 MySQL이 떠 있어야 통과한다. 커밋 17(Testcontainers)에서 컨테이너를 자동으로 띄우도록 바꾼다. 확인 결과: IntelliJ에서 앱이 MySQL에 연결되어 기동했고, 로그인과 주문이 동작했다.

## 커밋 15: 시드 데이터를 재시작해도 중복 삽입하지 않게 (1bd4e43)

**문제**: 지금까지는 `ddl-auto: create`라서 앱을 켤 때마다 테이블이 비워져 `InitDB`가 항상 새 데이터를 넣었다. 스키마를 Flyway로 관리하면 DB가 유지되므로, 두 번째 실행부터 admin 계정이 중복되어 `users.email` 유니크 제약 위반으로 기동이 실패한다. 다음 커밋(Flyway)의 전제 조건이라서 먼저 분리해 커밋했다.

```java
// before
@PostConstruct
public void init() {
    initService.dbInit0();
    ...
}

// after
@PostConstruct
public void init() {
    if (initService.alreadySeeded()) {
        System.out.println("InitDB: 시드 데이터가 이미 있어 건너뜁니다.");
        return;
    }
    initService.dbInit0();
    ...
}

// InitService
@Transactional(readOnly = true)
public boolean alreadySeeded() {
    Long count = em.createQuery("select count(u) from User u where u.email = :email", Long.class)
            .setParameter("email", "admin@bookify.com")
            .getSingleResult();
    return count > 0;
}
```

**왜 이렇게 썼나**

- 시드를 멱등(idempotent)하게 만든다. 같은 작업을 몇 번 실행해도 결과가 같아야 재시작과 재배포에 안전하다.
- `readOnly = true`: 조회만 하는 트랜잭션이라는 의미이고, Hibernate가 변경 감지(더티 체크)를 건너뛰다.
- 최소 변경: 시드 내용은 그대로 두고 실행 여부만 판단한다.

**실무 포인트**: "초기 데이터를 넣는 코드는 두 번 실행되어도 안전한가"는 배포 자동화에서 자주 터지는 지점이다. 시드가 아니라 마이그레이션이라면 다음 커밋처럼 상태까지 기록하는 도구에 맡긴다.

**검증**: `docker compose down -v` 후 앱을 두 번 연속 실행해서 두 번째에 "건너뜁니다" 로그가 나오고 기동되는지 (확인함: 두 번째 실행에서 "시드 데이터가 이미 있어 건너뜁니다" 로그가 출력됐다).

## 커밋 16 (단계 1-3): Flyway로 스키마 관리, ddl-auto를 validate로 (dc3cdc1)

**문제**: `ddl-auto: create`는 앱을 켤 때마다 테이블을 지우고 다시 만든다. 운영에서 쓸 수 없고 스키마 변경 이력도 남지 않는다. 스키마는 SQL 파일로 버전 관리하고, Hibernate는 일치 여부만 검사하게 한다.

**build.gradle**

```groovy
implementation 'org.flywaydb:flyway-core'
runtimeOnly 'org.flywaydb:flyway-mysql'   // MySQL 8은 이 모듈이 없으면 지원되지 않는다
```

**application.yml** (공통)

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate   # before: dev는 create, prod는 validate를 각자 지정
```

**src/main/resources/db/migration/V1\_\_init.sql** (핵심만)

```sql
CREATE TABLE users (
    user_id BIGINT NOT NULL AUTO_INCREMENT,
    email   VARCHAR(255) NOT NULL,
    role    ENUM('ADMIN','AUTHOR','USER') NULL,
    ...
    PRIMARY KEY (user_id),
    CONSTRAINT uk_users_email UNIQUE (email)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
...
CREATE TABLE item_seq (next_val BIGINT NULL);
INSERT INTO item_seq VALUES (1);
```

**어떻게 만들었나 (중요)**: 엔티티만 보고 SQL을 추측하지 않았다. 이미 `ddl-auto: create`로 만들어진 MySQL의 스키마를 `mysqldump --no-data`로 떠서 그것을 기준(baseline)으로 옮겼다. 기존 DB에 Flyway를 도입할 때 실무에서 쓰는 방법이다.

**덤프에서 드러난 것들 (엔티티가 DB에서 어떻게 바뀔는지)**

- `@Enumerated(STRING)` → `ENUM('ADMIN','AUTHOR','USER')`. Hibernate 6은 MySQL에서 네이티브 ENUM을 만든다. 이 타입을 VARCHAR로 바꾸면 `validate`에서 타입 불일치가 날 수 있어 그대로 두었다. 단점: 값을 추가하려면 `ALTER TABLE`이 필요하다.
- `boolean` → `BIT(1)`, `LocalDateTime` → `DATETIME(6)`, `@Lob String` → `LONGTEXT`.
- `@GeneratedValue`(AUTO)를 쓰는 `Item`, `OrderItem`, `Delivery`, `Course` 등은 `*_seq` 테이블로 ID를 발급한다(MySQL에는 시퀀스가 없어서). 행이 없으면 ID를 읽지 못해 시작값 1을 넣는다. 반면 `User`, `Order`, `Post`, `Review`는 `IDENTITY`라 `AUTO_INCREMENT`를 쓴다. 이 차이는 주문 대량 삽입 성능에 영향을 주므로 단계 2에서 다시 본다.
- 덤프로 발견한 남은 문제: `BookPost.categoryType`에는 `@Enumerated`가 없어 숫자(`TINYINT`)로 저장된다. enum 순서를 바꾸면 기존 데이터의 의미가 조용히 바뀜다. 단계 2에서 STRING으로 바꾼다.

**왜 이렇게 썼나**

- 파일명 `V1__init.sql`: `V<버전>__<설명>.sql`(언더스코어 2개). 버전 순서대로 한 번씩만 실행되고, 실행 기록은 `flyway_schema_history` 테이블에 남는다.
- 이미 적용된 마이그레이션은 절대 수정하지 마라. Flyway가 파일의 체크섬을 저장해 두고 시작할 때 비교하므로, 바꾸면 기동이 실패한다. 변경은 항상 새 파일(`V2__...`)로 추가한다.
- `validate`: 엔티티와 DB가 다르면 고치지 않고 기동을 멈춘다. 엔티티만 바꾸고 마이그레이션을 깜빠뜨리는 실수를 배포 전에 잡아 준다.
- 제약 이름을 `FK6g8rxji2a4...` 같은 해시에서 `fk_book_post_book`처럼 읽을 수 있는 이름으로 바꿨다. 장애나 마이그레이션에서 어느 제약인지 바로 알 수 있다(`validate`는 제약 이름을 검사하지 않는다).

**실무 포인트**

- 운영 DB에는 `ddl-auto`를 `create`/`update`로 두지 않는다. 스키마 변경은 마이그레이션 파일을 코드 리뷰로 검토한다.
- 플래그로 없이 적용 순서를 보장하는 것이 Flyway의 장점이다. 팀원마다 DB 상태가 달라지는 문제가 줄는다.

**검증 방법**

```
docker compose down -v
docker compose up -d      # healthy 확인
# 앱 실행 → 로그에 Flyway가 V1을 적용하고 Hibernate 검증이 통과하는지
# 로그인, 주문 동작 확인, 앱을 한 번 더 재시작해도 정상 기동하는지
docker compose exec mysql sh -c 'mysql -u root -p"$MYSQL_ROOT_PASSWORD" book_lecture -e "SELECT version, description, success FROM flyway_schema_history;"'
```

확인 결과: down -v 후 Flyway가 V1을 적용하고 Hibernate 검증을 통과해 기동했으며, 로그인과 주문이 동작했다.

---

*이 글은 book-lecture-shop 재설계를 AI(Claude)와 함께 진행하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드와 ADR 원본은 [저장소](https://github.com/jsy-codes/book-lecture-shop)에 있고, 수치는 로컬 Docker 환경의 측정값이라 절대값보다 전후 비교로 읽어 주세요.*
