---
layout: post
title: "재설계 2-1: 수강권 모델을 정하고 주문과 연결하기"
date: 2026-12-11 08:51:55 +0900
categories: [book-lecture-shop, 도메인 설계]
description: "상품 모델을 ADR로 정하고, 수강권 엔티티와 마이그레이션, 기존 주문 이관, 주문 시 부여와 회수를 구현한 기록."
tags: [JPA, ADR, 수강권]
render_with_liquid: false
---

> book-lecture-shop 재설계 시리즈 5/15. 개선 전 상태(태그 `v0-baseline`)에서 시작해 문제를 재현하고, 고치고, 숫자로 확인한 기록이다.

# 단계 2: 도메인 재설계

## 커밋 22: ADR-0001 상품 모델 결정 (b21fab7)

**무엇을 결정했나**: 강의를 상품으로 파는 대신, 책을 사면 연결된 강의의 수강권(`Enrollment`)을 명시적으로 저장한다. 판매 단위는 책만 유지한다.

**문제(지금 코드)**

```java
// ItemCourseService.hasAccess: 저장된 권한이 없고, 요청마다 주문에서 계산한다
List<Long> itemIds = itemCourseRepository.findItemIdsByCourseId(courseId);
return orderRepository.existsByUserIdAndCourseId(userId, itemIds);   // status = ORDER인 주문이 있는가
```

- 수강 기간, 환불 이력, 진도 같은 정보를 둘 곳이 없다.
- 주문, 주문상품, 책-강의 연결 3개 테이블을 거치는 조회다.
- "주문이 취소되면 권한이 사라진다"는 규칙이 조회 조건에 숨어 있다.

**ADR(Architecture Decision Record)이 무엇인가**: 설계 결정을 "배경, 결정, 검토한 대안과 기각 이유, 결과(좋아지는 점과 감수하는 점)"로 짧게 기록한 문서다. 코드는 "무엇을 했는지"만 보여 주고 "왜 이렇게 했는지, 다른 안은 왜 버렸는지"는 보여 주지 못하기 때문에 별도로 남긴다. 파일은 `docs/adr/0001-...md`에 둔다(저장소 안).

**좋은 ADR의 조건**

- 대안을 최소 2개 적고, 기각 이유를 구체적으로 쓴다 ("별로여서"가 아니라 이 서비스의 사실 기준으로).
- 감수하는 단점을 숨기지 않는다 (이번에는 "강의 단독 판매 불가", "주문과 수강권 두 곳의 상태를 맞춰야 함").
- "나중에 필요해지면 어떻게 확장하는가"를 남긴다. 결정을 되돌리지 않고 이어갈 수 있다는 것을 보여 준다.
- 확정되지 않은 것은 "열어 둔 질문"으로 분리한다 (수강 기간 정책, 부분 환불).

**실무 포인트**: 결정이 바뀔 때는 기존 ADR을 고치지 않고 상태를 "대체됨"으로 바꾸고 새 ADR을 쓴다. 그래야 변경 이력이 남는다. 면접에서 "왜 이 구조를 선택했나요"에 답할 근거가 된다.

## 커밋 23: 수강권(Enrollment) 엔티티와 V2 마이그레이션 (22ed1c5)

**범위**: 구조만 추가한다. 접근 확인 로직은 아직 바꾸지 않는다(다음 커밋들). 한 커밋에서 구조 추가와 동작 변경을 동시에 하면 문제가 생겼을 때 원인을 찾기 어렵다.

**V2\_\_create\_enrollment.sql**

```sql
CREATE TABLE enrollment (
    id            BIGINT      NOT NULL AUTO_INCREMENT,
    user_id       BIGINT      NOT NULL,
    course_id     BIGINT      NOT NULL,
    order_item_id BIGINT      NULL,
    status        ENUM('ACTIVE','REVOKED') NOT NULL,
    granted_at    DATETIME(6) NOT NULL,
    expires_at    DATETIME(6) NULL,
    revoked_at    DATETIME(6) NULL,
    PRIMARY KEY (id),
    CONSTRAINT uk_enrollment_user_course UNIQUE (user_id, course_id),
    CONSTRAINT fk_enrollment_user   FOREIGN KEY (user_id)   REFERENCES users (user_id),
    CONSTRAINT fk_enrollment_course FOREIGN KEY (course_id) REFERENCES course (id),
    ...
);
```

**Enrollment.java** (핵심)

```java
@Entity
@Table(name = "enrollment",
        uniqueConstraints = @UniqueConstraint(name = "uk_enrollment_user_course", columnNames = {"user_id", "course_id"}))
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Enrollment {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    ...
    public static Enrollment grant(User user, Course course, OrderItem source, LocalDateTime now) { ... }
    public void revoke(LocalDateTime now) {
        this.status = EnrollmentStatus.REVOKED;
        this.revokedAt = now;
    }
    public boolean isActive(LocalDateTime now) {
        return status == EnrollmentStatus.ACTIVE
                && (expiresAt == null || now.isBefore(expiresAt));
    }
}
```

**왜 이렇게 썼나**

- **마이그레이션 파일은 새로 추가**: V1은 이미 적용됐으므로 고치지 않고 V2를 추가했다(커밋 16의 규칙).
- **유니크 제약을 DB에 둔다**: "같은 강의를 열어주는 책을 두 번 사도 수강권은 하나"라는 규칙을 애플리케이션 코드에만 두면 동시 요청에서 뚫릴 수 있다. DB 제약은 마지막 방어선이다. 또 재시도해도 중복 생성이 안 된다(멱등성).
- **만료는 상태로 저장하지 않는다**: `EXPIRED`를 저장하면 시간이 지나도 자동으로 바뀔지 않아 낡은 데이터가 된다. 시각으로 판단하면 항상 맞는다. 파생 값은 저장하지 말고 계산한다.
- **`isActive(now)`가 현재 시각을 인자로 받는다**: 내부에서 `LocalDateTime.now()`를 부르면 테스트에서 시간을 통제할 수 없다. 시각을 밖에서 넣으면 "30일째에 만료"같은 경계값을 그대로 테스트할 수 있다.
- **ID는 IDENTITY**: AUTO를 쓰면 `enrollment_seq` 테이블이 하나 더 필요해진다(커밋 16의 \*\_seq 이야기).
- **생성자를 `PROTECTED`로, 생성은 `grant(...)` 정적 메서드로**: 수강권이 항상 유효한 초기 상태(ACTIVE, 부여 시각 있음)로만 만들어지게 한다. 임의로 `new Enrollment()`를 만들고 필드를 빠뜨리는 실수를 막는다.
- **단위 테스트(`EnrollmentTest`)**: DB와 스프링 없이 도메인 규칙(부여, 회수, 만료, 무기한)만 밀리초 단위로 검증한다. 통합 테스트보다 빠르고 실패 원인이 명확하다.

**실무 포인트**

- 새 테이블은 별도 마이그레이션 파일로 추가하고, 기존 동작을 바꾸는 코드는 다음 커밋으로 분리한다. 문제가 생기면 한 커밋만 되돌리면 된다.
- 도메인 규칙을 담은 메서드는 단위 테스트로 단단히 잠근다. 이후 회수/만료 정책이 바뀔 때 안전망이 된다.

**검증 방법**

```
./gradlew test    # EnrollmentTest(4개) + 기존 테스트 + contextLoads(V2 적용과 validate 통과)
```

확인 결과: 올패스, 푸시 완료.

## 커밋 24: 기존 주문을 수강권으로 이관하는 V3 (cfcdd9a)

**문제**: 접근 확인을 수강권 조회로 바꾸면, 이미 책을 산 회원의 수강권 데이터가 없어서 강의를 못 보게 된다. 바꾸기 전에 기존 데이터를 채워야 한다(백필, backfill).

**V3\_\_backfill\_enrollment.sql**

```sql
INSERT INTO enrollment (user_id, course_id, order_item_id, status, granted_at)
SELECT o.user_user_id,
       ic.course_id,
       MIN(oi.order_item_id),
       'ACTIVE',
       COALESCE(MIN(o.order_date), NOW(6))
FROM orders o
         JOIN order_item oi ON oi.order_id = o.id
         JOIN item_course ic ON ic.item_item_id = oi.item_id
WHERE o.status = 'ORDER'
  AND o.user_user_id IS NOT NULL
  AND ic.course_id IS NOT NULL
  AND NOT EXISTS (SELECT 1 FROM enrollment e
                  WHERE e.user_id = o.user_user_id AND e.course_id = ic.course_id)
GROUP BY o.user_user_id, ic.course_id;
```

**코드 읽는 법**

- `JOIN`으로 "주문 → 주문상품 → 책-강의 연결"을 따라가 강의 ID를 얻는다.
- `WHERE o.status = 'ORDER'`: 취소된 주문은 제외한다(지금 접근 확인 규칙과 동일).
- `GROUP BY user, course` + `MIN(...)`: 같은 회원이 같은 강의를 여러 주문에 걸쳐 열었어도 하나만 만들고, 가장 오래된 주문을 근거로 삼는다. 이 처리가 없으면 `uk_enrollment_user_course` 유니크 위반으로 마이그레이션이 실패한다. `MIN`은 할인 집계가 아니라 "대표 한 건 고르기"용이다(단일 집계 모드 `ONLY_FULL_GROUP_BY`에서도 허용됨).
- `COALESCE(MIN(o.order_date), NOW(6))`: 주문 시각이 비어 있는 오래된 데이터를 대비해 `granted_at`(NOT NULL)이 항상 채워지게 한다.
- `NOT EXISTS`: 이미 수강권이 있는 조합은 건너뛴다. 이게 멱등성의 핵심이다.

**왜 이렇게 썼나**

- **`INSERT IGNORE`나 `ON DUPLICATE KEY`를 쓰지 않았다**: `INSERT IGNORE`는 외래 키 위반 같은 진짜 오류도 조용히 무시해 데이터 문제를 가린다. `ON DUPLICATE KEY UPDATE id = id`는 SELECT 쪽과 `id` 컬럼 이름이 겹쳐 "ambiguous" 에러가 나기 쉽다. 조건을 명시하는 `NOT EXISTS`가 의도가 가장 분명하다.
- **이관은 별도 마이그레이션(V3)**: 테이블 생성(V2)과 데이터 이관을 섞지 않는다. 한 파일은 한 가지 일만 하면 문제 지점을 찾기 쉽다.
- **구조 추가(커밋 23) → 데이터 이관(커밋 24) → 동작 전환(다음 커밋) 순서**: 전환 시점에 데이터가 이미 준비돼 있어야 사용자 영향이 없다. 대규모 변경을 안전하게 하는 일반적인 순서다(expand → migrate → contract).

**테스트 설계 (중요)**

- Flyway는 테스트 DB가 **비어 있을 때** V3를 실행한다. 이관할 데이터가 없으니 `contextLoads`가 통과해도 SQL이 맞는지는 검증되지 않는다. SQL 문법이 틀려면 잡지만, 논리가 틀려도 통과한다.
- 그래서 테스트가 데이터(책, 강의, 유효 주문, 취소 주문)를 만든 뒤 **같은 SQL 파일을 `ScriptUtils`로 직접 실행**해서 결과를 확인한다. 마이그레이션 파일을 복사하지 않고 실제 파일을 참조하으므로 파일과 테스트가 어긋날 수 없다.
- 유효 주문자만 이관되는지, 취소 주문자는 제외되는지, **두 번 실행해도 개수가 동일한지(멱등)** 확인한다.
- 테스트 전용 책/강의를 만들어 다른 테스트의 데이터와 섞이지 않게 했다(테스트끼리 DB를 공유하므로).
- 이 강의의 수강권을 미리 지우는 이유: 다음 커밋에서 주문 시 수강권을 자동으로 만들면, 백필 실행 전에 이미 수강권이 존재해 테스트가 의도와 다르게 통과/실패할 수 있다. 테스트가 자기 전제 조건을 직접 만든다.

**실무 포인트**

- 데이터 이관 SQL은 (1) 멱등하게, (2) 운영 데이터에서 실패하지 않게(빈 값, 중복) 쓴다. 실패하면 배포가 멈춘다.
- 실제로 실행해 보지 않은 마이그레이션은 신뢰하지 않는다. 데이터를 만들어 실행하는 테스트를 붙인다.

**검증 방법**: `./gradlew test`에서 `EnrollmentBackfillIntegrationTest`를 포함해 모두 통과하는지 확인한다. 확인 결과: 새 테스트를 포함해 14개 모두 통과했다.

## 커밋 25: 주문하면 수강권 부여, 취소하면 회수 (f504775)

**문제**: 수강권 테이블(V2)과 기존 데이터 이관(V3)은 마마렸지만, **이후에 생기는 주문**은 수강권에 반영되지 않는다. 주문 처리에 부여와 회수를 연결한다. 접근 확인(`hasAccess`)은 아직 바꾸지 않는다.

**OrderService 변경 (before / after)**

```java
// before
orderRepository.save(order);
return order.getId();

// after
orderRepository.save(order);

//주문한 책에 연결된 강의의 수강권 부여 (같은 트랜잭션)
enrollmentService.grantForOrder(order);
return order.getId();
```

```java
// before
order.cancel();

// after
order.cancel();
//수강권 회수 (같은 트랜잭션). 취소된 상태가 반영된 뒤에 호출해야 한다
enrollmentService.revokeForCancelledOrder(order);
```

**EnrollmentService (새 파일, 핵심)**

```java
public void grantForOrder(Order order) {
    LocalDateTime now = LocalDateTime.now();
    User user = order.getUser();
    for (OrderItem orderItem : order.getOrderItems()) {
        for (Course course : itemCourseRepository.findCoursesByItemId(orderItem.getItem().getId())) {
            Optional<Enrollment> existing = enrollmentRepository.findByUserIdAndCourseId(user.getId(), course.getId());
            if (existing.isEmpty()) {
                enrollmentRepository.save(Enrollment.grant(user, course, orderItem, now));
            } else if (!existing.get().isActive(now)) {
                existing.get().reactivate(orderItem, now);   // 회수/만료된 수강권 되살리기
            }
        }
    }
}

public void revokeForCancelledOrder(Order order) {
    ...
    enrollmentRepository.findByUserIdAndCourseId(userId, course.getId())
        .filter(e -> e.getStatus() == EnrollmentStatus.ACTIVE)
        .ifPresent(e -> {
            List<Long> itemIds = itemCourseRepository.findItemIdsByCourseId(course.getId());
            if (!orderRepository.existsByUserIdAndCourseId(userId, itemIds)) {   // 다른 유효 구매가 없을 때만
                e.revoke(now);
            }
        });
}
```

**왜 이렇게 썼나**

- **별도 서비스(`EnrollmentService`)로 분리**: `OrderService`에 수강권 로직을 섞으면 주문 로직이 더 복잡해지고, 수강권 규칙의 테스트도 어렵다. 한 클래스는 한 가지 책임만 진다. 호출은 `OrderService`가 하므로 주문과 수강권은 **같은 트랜잭션**에서 함께 커밋되거나 함께 롤백된다(주문은 되는데 수강권이 없는 상태가 생기지 않는다).
- **회수는 "다른 유효 구매가 남아 있는지" 확인 후**: 책 A, B가 같은 강의를 열면 하나를 취소해도 강의를 볼 수 있어야 한다(ADR-0001의 결정 5). 새 쿼리를 만들지 않고 기존 `existsByUserIdAndCourseId`(status = ORDER인 주문 존재 여부)를 재사용했다.
- **`revoke`를 `order.cancel()` 뒤에 호출하는 이유 (중요)**: `cancel()`은 메모리의 `Order.status`만 바꾼다. 다음 쿼리(`existsBy...`)를 실행하기 직전에 JPA가 변경 사항을 DB에 자동으로 반영하므로(flush mode AUTO), 이 주문은 쿼리 시점에 CANCEL로 보이고 "유효 구매"에서 빠진다. 순서를 바꾸면 취소하려는 주문이 아직 유효로 집계되어 회수가 일어나지 않는다.
- **이미 유효하면 그대로 두고, 회수/만료된 것만 되살린다**: 같은 요청이 다시 들어와도 중복 생성이나 에러가 없다(멱등성). 행은 항상 (회원, 강의)당 하나다.
- **`LocalDateTime.now()`는 서비스가 호출하고 도메인에는 인자로 넘긴다**: 도메인 메서드(`grant`, `revoke`, `reactivate`)는 시간을 직접 읽지 않아 단위 테스트에서 시각을 고정해 검증할 수 있다.

**알려진 한계 (이후 단계에서 다룸)**

- 같은 회원이 같은 강의를 열어주는 책을 **동시에** 주문하면 두 요청이 모두 "수강권 없음"을 보고 insert를 시도해, 한쪽이 유니크 제약 위반으로 실패할 수 있다. 데이터는 깨지지 않지만(제약이 막음) 사용자에게 주문 실패로 보일 수 있다. 단계 3(동시성)에서 재현하고 처리한다.
- 다른 유효 구매가 남아 수강권이 유지될 때 수강권의 `sourceOrderItem`은 취소된 주문을 가리킨 채로 남는다. 근거는 정보용이라 동작에는 영향이 없다.

**테스트**(`EnrollmentGrantRevokeIntegrationTest`, 테스트마다 전용 책과 강의를 새로 만들어 데이터가 섞이지 않게 함)

- 주문하면 ACTIVE 수강권 생성
- 강의가 연결되지 않은 책을 주문하면 수강권 없음
- 취소하면 REVOKED + 회수 시각 기록
- 같은 강의를 열어주는 책 A, B를 모두 샀다면 하나를 취소해도 ACTIVE 유지, 둘 다 취소하면 REVOKED
- 취소(회수) 후 다시 구매하면 ACTIVE로 되살아나고 회수 시각이 지워짐
- (단위) `Enrollment.reactivate`가 상태와 시각을 바르게 바꾼다

**실무 포인트**

- 두 상태(주문과 수강권)를 맞추는 일은 같은 트랜잭션에서 처리하고, "취소해도 권한이 남는다" 같은 정합성 버그는 테스트로 잠가두는 것이 안전하다.
- JPA에서 메모리의 변경과 쿼리 결과가 어긋날 수 있다. 변경 직후 조회하는 코드에서는 flush가 언제 일어나는지 알고 있어야 한다.

**검증 방법**: `./gradlew test`에서 새 테스트 5개와 단위 테스트 1개를 포함해 모두 통과하는지 확인한다. 확인 결과: 20개 모두 통과하고 푸시 완료.

---

*이 글은 book-lecture-shop 재설계를 AI(Claude)와 함께 진행하며 정리한 학습 노트를 바탕으로 다듬었습니다. 코드와 ADR 원본은 [저장소](https://github.com/jsy-codes/book-lecture-shop)에 있고, 수치는 로컬 Docker 환경의 측정값이라 절대값보다 전후 비교로 읽어 주세요.*
