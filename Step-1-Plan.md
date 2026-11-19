# 1단계 상세 설계와 진행표: 회원과 인증

> 작성 2026-11-19 · 브랜치 `phase/1-member-auth`(아직 생성 전) · 상위: [Roadmap](Roadmap) · 인수인계: [Handoff](Handoff-Continue-On-Another-PC) · 다음: [2단계](Step-2-Plan)
>
> **작업 분담:** 1~2단계는 다른 PC에서 진행하고 Wiki·진행표를 최신화한다. 3단계부터는 이 채팅 세션에서 이어간다. 단계 종료 시 갱신 목록은 [인수인계 §12](Handoff-Continue-On-Another-PC#12-단계를-끝낼-때-wiki를-최신화하는-체크리스트).
>
> 이 페이지는 1단계를 **여섯 묶음(1-A~1-F), 스텝 단위**로 쪼갠 실행 계획이자 **진행표**다. 다른 PC나 새 AI 세션에서 "어디까지 했고 다음이 무엇인가"를 이 페이지 하나로 알 수 있게 한다. 단계의 구현·실험 항목은 [0~5단계](Steps-0-to-5)가 정본이고, 여기는 그것을 **실행 순서와 검증 가능한 산출물**로 풀어 쓴다. **설계안(제안)**으로 표시한 부분은 해당 스텝에서 확정·검증한다.

## 1. 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 한 문장 목표 | 필터 체인 위에서 인증이 어떻게 동작하는지 설명하고, **로그인 폭주가 다른 API로 번지는 것을 수치로 보인다** |
| 구현 | 가입, 로그인, 토큰 재발급(회전), 로그아웃, 역할 USER·ADMIN. Access 15분, Refresh 14일(재발급마다 교체) |
| 아키텍처 변화 | **보안 필터 계층 추가**(추적 필터 → Spring Security 필터 체인 → `DispatcherServlet`) |
| 구간·규모 | 핵심 구간, 상대 규모 L(0단계와 비슷하거나 약간 작다) |
| 완료 조건(Wiki 정본) | 인증이 필요한 API를 k6에서 토큰과 함께 호출할 수 있다. 로그인 부하가 다른 API에 미치는 영향을 수치로 설명할 수 있다 |
| 학습 방식 | 이 채팅(AI)에서 스텝별 정답 코드·설명·확장 개념 → 사용자가 직접 입력·실행·보고. 단계 끝에 vault 학습 문서 |
| 학습 깊이 목표 | Security 필터 체인 L2, **JWT·토큰 회전 L3**, BCrypt L2→L3(측정), 트랜잭션 프록시·롤백 L2, `Persistable` L3 |

## 2. 진행표 (이 표를 갱신한다)

> 스텝을 끝낼 때마다 상태를 바꾸고 날짜와 메모를 적는다. 새 AI 세션에는 **"마지막 완료 스텝"**을 알려 준다.

상태: ⬜ 미착수 · 🔄 진행 중 · ✅ 완료 · ⏸ 보류

| 스텝 | 내용 | 상태 | 날짜 | 메모 |
| --- | --- | --- | --- | --- |
| 0 | 결정 6개 확정, 학습 설계 | ✅ | 2026-11-14 | [Decisions](Decisions#1단계-시작에서-정한-결정-2026-11-14) |
| **1-A-1** | **시간 문제 탐침, `Instant` 결정** | 🔄 | | 코드 제시 완료, 실행 결과 대기. 브랜치 생성 전 |
| 1-A-2 | `BaseEntity`(`Persistable`, 시각) | ⬜ | | |
| 1-A-3 | `Member` 엔티티·저장소·ID 할당, DDL을 직접 작성해 비교 | ⬜ | | |
| 1-A-4 | 응답 DTO ID 문자열화, 누락 방지 장치 | ⬜ | | |
| 1-B-1 | 가입 API와 비밀번호 해싱(BCrypt) | ⬜ | | |
| 1-B-2 | 이메일 중복: 선조회 안티패턴 → UNIQUE | ⬜ | | |
| 1-B-3 | 트랜잭션 실험: 프록시·self-invocation·롤백 규칙 | ⬜ | | |
| 1-C-1 | Spring Security 도입, 필터 체인과 순서 | ⬜ | | |
| 1-C-2 | 401/403을 `ProblemDetail`+`traceId`로 통일 | ⬜ | | |
| 1-D-1 | 로그인과 Access 토큰(JWT) | ⬜ | | |
| 1-D-2 | Refresh 토큰: 저장, 재발급, 회전 | ⬜ | | |
| 1-D-3 | 재사용 탐지와 전체 폐기, 로그아웃 | ⬜ | | |
| 1-E-1 | 인가(USER/ADMIN), `/members/me`, 메서드 인가 | ⬜ | | |
| 1-E-2 | 테스트 정리: MockMvc·Security Test·Testcontainers | ⬜ | | |
| 1-F-1 | datagen `member` 생성기(100만 건) | ⬜ | | |
| 1-F-2 | 실험: BCrypt 강도 10·12·14 | ⬜ | | |
| 1-F-3 | 실험: `email` 인덱스 유무 | ⬜ | | |
| 1-F-4 | 장애 훈련: 로그인 폭주가 다른 API로 번짐 | ⬜ | | |
| 1-F-5 | 장애 훈련: Refresh 탈취 재사용 | ⬜ | | |
| 마무리 | Issue·ADR·스냅샷·용량 계산·런북 → PR → **vault 학습 문서** | ⬜ | | |

마지막 완료 스텝: **0 (결정 확정)**

## 3. 순서도

```mermaid
flowchart TD
    G0["진입 관문<br/>0단계 복습 12문항 · 이월 항목 확인"] --> A
    subgraph A["1-A 회원 엔티티와 기반"]
        direction LR
        A1["1-A-1 시간: Instant"] --> A2["1-A-2 BaseEntity<br/>Persistable"] --> A3["1-A-3 Member<br/>ID · DDL"] --> A4["1-A-4 ID 문자열 DTO"]
    end
    A --> B
    subgraph B["1-B 가입과 비밀번호"]
        direction LR
        B1["1-B-1 가입·BCrypt"] --> B2["1-B-2 중복: 선조회→UNIQUE"] --> B3["1-B-3 트랜잭션 실험"]
    end
    B --> C
    subgraph C["1-C Spring Security 구조"]
        direction LR
        C1["1-C-1 필터 체인"] --> C2["1-C-2 401·403 ProblemDetail"]
    end
    C --> D
    subgraph D["1-D JWT"]
        direction LR
        D1["1-D-1 Access"] --> D2["1-D-2 Refresh 회전"] --> D3["1-D-3 재사용 탐지·로그아웃"]
    end
    D --> E["1-E 인가와 테스트 정리"]
    E --> F
    subgraph F["1-F 실험과 장애 훈련"]
        direction LR
        F1["1-F-1 member 100만 건"] --> F2["1-F-2 BCrypt 곡선"] --> F3["1-F-3 email 인덱스"] --> F4["1-F-4 로그인 폭주 번짐"] --> F5["1-F-5 Refresh 탈취"]
    end
    F --> Z["마무리: Issue 5 · ADR · PR(squash) · vault 학습 문서 · 자가 점검"]
```

**의존 관계**

- 1-B-2의 UNIQUE는 1-A-3의 DDL을 쓴다. 1-C-2는 0단계 `GlobalExceptionHandler`·추적 필터와 연결된다.
- 1-D는 1-C의 필터 체인 위에 JWT 필터를 얹는다. 1-F-4는 1-B-1의 BCrypt와 1-D의 로그인이 있어야 한다.
- 1-F-1(데이터)은 1-F-2·3의 선행이다.

**묶음 게이트(제안).** 묶음이 끝나려면 (1) 그 묶음의 테스트가 통과하고, (2) 실험이 있는 묶음은 기록이 있어야 다음으로 간다.

## 4. 확정된 결정과 0단계 이월 항목

### 4.1 2026-11-14 확정(6개, 모두 제안대로)

| # | 결정 | 확정 내용 |
| --- | --- | --- |
| ① | 구현 전 개념 브리핑 | 채팅에서 코드와 학습을 함께 진행, 설명은 구체적으로 하고 **확장 개념 보강** |
| ② | OAuth2 소셜 로그인 | **1단계에서는 제외**(5단계 이후 선택 과제) |
| ③ | 해싱 비교 | BCrypt 강도 10·12·14만 측정, Argon2는 대안 비교 표로만 |
| ④ | JWT 서명 | **HS256으로 구현**, RS256은 대안·비용 표와 짧은 실험 |
| ⑤ | 목표 기간 | 정하지 않음(묶음 게이트로 진행) |
| ⑥ | `ddl-auto` | 1단계는 **`create` 유지**. 회원 DDL은 **손으로 먼저 써서 비교**하고 2단계에서 `validate`+직접 DDL로 공식 전환 |

### 4.2 0단계에서 이월되는 항목

| 항목 | 해결 스텝 |
| --- | --- |
| 시간대: JVM 기본 시간대와 `hibernate.jdbc.time_zone=UTC` 충돌, `Instant` vs `LocalDateTime` | **1-A-1** |
| `Persistable` 엔티티 공통 상위 클래스 | 1-A-2 |
| ID는 응답 DTO에서 문자열([ADR-005](ADR-005-Id-As-String))과 누락 방지 | 1-A-4 |
| 필터에서 난 예외는 `GlobalExceptionHandler`를 거치지 않는다 → 보안 필터의 401/403을 같은 `ProblemDetail`로 | 1-C-2 |
| 비동기 디스패치에서 `traceId`가 비는 한계 | 비동기를 도입할 때(1단계 범위 밖) |
| Wiki 설계 문서의 `type` 필드 예시(`about:blank`이면 생략) 정정 | 1단계 PR에 포함 |

## 5. 1-A-1 시간 문제 탐침 (진행 중)

### 5.1 목표와 개념

첫 엔티티의 `createdAt`이 생기기 **전에** 시간 정책을 정한다. 시각은 세 종류다.

| 종류 | 의미 | Java | 예 |
| --- | --- | --- | --- |
| 순간 | 언제 일어났나(지구 전체 하나의 점) | `Instant` | 가입 시각, 토큰 만료 |
| 벽시계 | 달력·시계에 뭐라고 적혀 있나(시간대 없음) | `LocalDateTime`, `LocalDate` | 생일, "매일 9시" |
| 오프셋·존 | 벽시계 + `+09:00` 또는 `Asia/Seoul` | `OffsetDateTime`, `ZonedDateTime` | 사용자에게 보여 줄 일정 |

시간대가 끼어드는 곳은 네 곳이다: **① JVM 기본 시간대 → ② `hibernate.jdbc.time_zone=UTC`(우리 설정) → ③ JDBC URL `serverTimezone=UTC` → ④ MySQL 서버 `time_zone=+00:00`·컬럼 타입**. `Instant`는 ①이 끼어들 틈이 없고, `LocalDateTime`은 Hibernate가 "JVM 기본 시간대의 벽시계"로 가정해 UTC로 바꿔 쓰기 때문에 ①에 따라 값이 달라진다.

### 5.2 탐침 코드 (저장소 복사본에서 실행해 확인한 코드)

`src/test/java/io/github/guseoh/board/probe/` — 탐침이므로 1-A가 끝나면 지운다.

**`TimeProbe.java`**

```java
package io.github.guseoh.board.probe;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import java.time.Instant;
import java.time.LocalDateTime;

@Entity
@Table(name = "time_probe")
public class TimeProbe {

	@Id
	private Long id;

	private LocalDateTime localDt;

	private Instant instant;

	protected TimeProbe() {
	}

	public TimeProbe(Long id, LocalDateTime localDt, Instant instant) {
		this.id = id;
		this.localDt = localDt;
		this.instant = instant;
	}
}
```

**`TimeProbeRepository.java`**

```java
package io.github.guseoh.board.probe;

import org.springframework.data.jpa.repository.JpaRepository;

public interface TimeProbeRepository extends JpaRepository<TimeProbe, Long> {
}
```

**`TimeZoneProbeTest.java`** (1차: 두 번째 테스트가 **일부러 실패**한다)

```java
package io.github.guseoh.board.probe;

import static org.assertj.core.api.Assertions.assertThat;

import io.github.guseoh.board.TestcontainersConfiguration;
import java.time.Instant;
import java.time.LocalDateTime;
import java.util.TimeZone;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.context.annotation.Import;
import org.springframework.jdbc.core.JdbcTemplate;

/**
 * 탐침: JVM 기본 시간대가 KST일 때 시각이 DB에 어떤 값으로 들어가는지 본다. 1-A가 끝나면 지운다.
 */
@SpringBootTest
@Import(TestcontainersConfiguration.class)
class TimeZoneProbeTest {

	private static final TimeZone ORIGINAL = TimeZone.getDefault();

	@Autowired
	private TimeProbeRepository repository;

	@Autowired
	private JdbcTemplate jdbcTemplate;

	@BeforeEach
	void setUp() {
		jdbcTemplate.update("delete from time_probe");
		TimeZone.setDefault(TimeZone.getTimeZone("Asia/Seoul")); // 개발 PC 상황
	}

	@AfterEach
	void tearDown() {
		TimeZone.setDefault(ORIGINAL);
	}

	@Test
	void Instant는_JVM_시간대와_무관하게_UTC로_저장된다() {
		repository.save(new TimeProbe(1L, null, Instant.parse("2026-11-01T00:00:00Z")));

		assertThat(raw("instant")).isEqualTo("2026-11-01 00:00:00.000000");
	}

	@Test
	void LocalDateTime도_입력한_값_그대로_저장되길_기대한다() {
		repository.save(new TimeProbe(2L, LocalDateTime.of(2026, 11, 1, 0, 0, 0), null));

		assertThat(raw("local_dt")).isEqualTo("2026-11-01 00:00:00.000000");
	}

	private String raw(String column) {
		return jdbcTemplate.queryForObject(
				"select cast(" + column + " as char) from time_probe", String.class);
	}
}
```

실행: `./gradlew.bat :test --tests '*TimeZoneProbeTest*'`

**기대 결과(확인됨):** 첫 테스트 통과, 두 번째 실패.

```text
expected: "2026-11-01 00:00:00.000000"
 but was: "2026-10-31 15:00:00.000000"
```

**2차(함정 고정):** 두 번째 테스트를 현재 실제 동작을 기록하는 테스트로 바꿔 둘 다 통과시킨다.

```java
	@Test
	void LocalDateTime은_KST_JVM에서_9시간_앞서_저장된다_함정() {
		repository.save(new TimeProbe(2L, LocalDateTime.of(2026, 11, 1, 0, 0, 0), null));

		assertThat(raw("local_dt")).isEqualTo("2026-10-31 15:00:00.000000");
	}
```

### 5.3 해석 (같은 환경에서 확인한 값)

| | DB raw | KST JVM에서 JPA로 읽음 | **UTC JVM에서** JPA로 읽음 |
| --- | --- | --- | --- |
| `Instant` `2026-11-01T00:00Z` | `2026-11-01 00:00:00` | `2026-11-01T00:00:00Z` | `2026-11-01T00:00:00Z` |
| `LocalDateTime` `2026-11-01T00:00` | **`2026-10-31 15:00:00`** | `2026-11-01T00:00`(정상처럼 보임) | **`2026-10-31T15:00`**(틀림) |

KST에서 쓰고 KST에서 읽으면 변환이 상쇄되어 **조용히 맞아 보인다.** 다른 시간대의 JVM이나 JPA가 아닌 경로(JdbcTemplate, SQL, CSV)에서 읽는 순간 틀린다. 0단계 H-01에서 JPA로 넣은 행만 9시간 달랐던 것과 같은 원인이다.

### 5.4 결정 (ADR-008 후보)

| 대안 | 평가 |
| --- | --- |
| **`Instant` + `DATETIME(6)`에 UTC 값(채택)** | JVM 시간대와 무관, 의미 분명. 비용: 나노초→마이크로초 반올림 |
| `LocalDateTime` + JVM UTC 고정 | 환경 의존. IDE·테스트·스크립트에서 설정이 빠지면 조용히 틀린다 |
| `OffsetDateTime` | DB에서 어차피 UTC로 정규화되어 이점이 작다 |
| epoch millis `BIGINT` | SQL 시간 함수·가독성이 나쁘다 |
| `TIMESTAMP` 컬럼 | 세션 시간대 의존, 상한 2038-01-19 |

**규약:** 발생·만료 시점(`createdAt`, 토큰 만료 등)은 모두 `Instant`. 사용자에게 보여 줄 시간대는 클라이언트가 정한다. 날짜 자체가 의미인 값만 `LocalDate`. JVM UTC 고정은 보조 안전망일 뿐이다.

### 5.5 확장 개념 (이 스텝에서 같이 배운 것)

- **정밀도:** `DATETIME(6)`은 마이크로초라 `Instant`의 나노초는 **반올림**된다(`.123456789` → `.123457`, `.9999995` → 다음 초 `.000000`). 저장 후 `equals` 비교 테스트가 간헐적으로 실패하므로 저장 전에 `truncatedTo(ChronoUnit.MICROS)`.
- **`Clock` 주입:** `Instant.now(clock)`로 쓰면 테스트에서 `Clock.fixed`로 시간을 고정한다. **1-D에서 "Access 15분 뒤 만료"를 15분 기다리지 않고 검증할 때 필요**하다.
- **서머타임:** `LocalDateTime`은 존재하지 않는 시각·두 번 존재하는 시각이 생긴다.
- **`DATETIME` vs `TIMESTAMP`:** `TIMESTAMP`는 UTC로 저장하고 세션 시간대로 변환(상한 2038-01-19), `DATETIME`은 변환하지 않아 "UTC 값만 넣는다"는 규약을 앱이 지켜야 한다.
- **버전 의존:** Hibernate 6.2에서 시간 저장 방식(`hibernate.timezone.default_storage`)이 바뀐 사례가 있다. 라이브러리를 올릴 때 이 탐침을 다시 돌린다.
- **JSON:** `Instant`는 ISO-8601 `Z` 문자열로 직렬화(1-A-4에서 확인).

### 5.6 이 스텝의 완료 조건

- [ ] 두 번째 테스트가 빨갛게 실패하는 것을 직접 봤다(`but was: "2026-10-31 15:00:00.000000"`).
- [ ] 함정 고정 버전으로 둘 다 통과한다.
- [ ] 생각해 볼 질문에 답할 수 있다: **Q1** KST JVM에서 `LocalDateTime`을 JPA로 되읽으면 왜 틀려 보이지 않나? **Q2** 0단계 datagen의 `TimeZone.setDefault(UTC)`와 `Instant` 방식은 무엇이 다른가? **Q3** 서버가 UTC, 개발 PC가 KST일 때 `LocalDateTime`으로 개발하면?

## 6. 1-A 나머지 스텝 (설계안)

### 1-A-2 `BaseEntity`

- **만드는 것:** `common/jpa/BaseEntity`(`@MappedSuperclass`) — `Persistable<Long>` 구현, 새 엔티티 플래그(`@Transient`, `@PostPersist`·`@PostLoad`에서 해제), `createdAt`·`modifiedAt`(`Instant`).
- **근거:** 직접 할당 ID에서 `save()`가 `merge`를 타 INSERT 전에 SELECT가 나가는 문제([H-01 A′ 결과, Issue #2](https://github.com/guseoh/large-scale-board/issues/2)). 0단계 `ExpLoadArticleEntity`가 원형이다.
- **스텝 안에서 정할 것:** 시각 채우기 방식 — JPA Auditing(`@EnableJpaAuditing`+`DateTimeProvider`) vs 생성자·메서드에서 `Clock` 주입. 판단 기준은 **테스트 가능성**(`Clock.fixed`)과 의존 범위.
- **테스트:** 새 엔티티 `save`가 SELECT를 보내지 않는다(문장 수 확인), 저장 후·조회 후 `isNew() == false`, `createdAt`이 UTC로 저장된다(KST JVM에서).
- **확장 개념:** JPA 상태(`new/managed/detached`)와 `persist`/`merge`, `@MappedSuperclass` vs `@Inheritance`, `equals/hashCode`와 프록시.

### 1-A-3 `Member`

- **패키지(경량 DDD, [ADR-001](ADR-001-Package-and-Gradle)):** `member/{api,application,domain,infrastructure}`. ID는 응용 서비스가 `SnowflakeIdGenerator` 빈으로 **저장 전에 할당**한다.
- **엔티티:** `memberId`, `email`(정규화: 소문자·trim), `passwordHash`, `nickname`, `role`(`USER`/`ADMIN`), 시각 2개. **규칙은 엔티티 메서드에 둔다**(서비스가 아님).
- **DDL을 먼저 손으로 쓴다(결정 ⑥)** 후 `ddl-auto=create`가 만든 DDL과 비교한다(타입·길이·콜레이션·인덱스 이름).

```sql
-- 초안 (1-A-3에서 확정)
CREATE TABLE member (
    member_id     BIGINT       NOT NULL,
    email         VARCHAR(255) NOT NULL,
    password_hash VARCHAR(100) NOT NULL,
    nickname      VARCHAR(30)  NOT NULL,
    role          VARCHAR(20)  NOT NULL,
    created_at    DATETIME(6)  NOT NULL,
    modified_at   DATETIME(6)  NOT NULL,
    PRIMARY KEY (member_id),
    UNIQUE KEY uk_member_email (email)
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_0900_ai_ci;
```

- **짚을 것:** `utf8mb4_0900_ai_ci`는 대소문자를 구분하지 않아 UNIQUE가 `A@x.com`과 `a@x.com`을 같은 값으로 본다(그래도 앱에서 소문자로 정규화). `VARCHAR(255)` utf8mb4 인덱스는 1,020바이트로 한도(3,072) 안이다. BCrypt 해시는 60자라 100이면 여유가 있다.
- **ArchUnit:** `member`는 R1~R6을 지킨다(리포지토리 인터페이스 `domain`, `@Transactional`은 `application`에만).

### 1-A-4 ID 문자열화

- 응답·요청 DTO의 ID는 `String`([ADR-005](ADR-005-Id-As-String)). 변환 위치는 DTO의 정적 팩토리.
- **누락 방지 방법을 정한다:** (a) ArchUnit — `..api..` 패키지의 `*Response` 타입 필드에 `long/Long` 금지, (b) 테스트 — 응답 JSON의 ID 필드가 문자열인지 확인. 비용·한계를 비교해 하나 이상을 채택.
- `Instant` 직렬화가 ISO-8601 `Z`인지 확인한다.

## 7. 1-B ~ 1-F 설계안

### 1-B 가입과 비밀번호

| 스텝 | 만드는 것 | 개념(목표 깊이) | 증거 |
| --- | --- | --- | --- |
| 1-B-1 | `POST /api/v1/members`, 비밀번호 해싱 | **BCrypt**(작업 계수=비용 2^cost, 솔트 내장)(L2), Bean Validation, 비밀번호는 로그·응답에 절대 나오지 않는다 | 가입 후 DB에 `password_hash`만 있다, 해시 형식 `$2a$…` |
| 1-B-2 | 이메일 중복 | **선조회(`existsByEmail`) → 동시 가입 시 중복**(안티패턴)을 먼저 재현 → UNIQUE 제약 + `DataIntegrityViolationException` 변환 | **실패하는 테스트로 먼저 고정**(스레드 N개 동시 가입, `CountDownLatch`) |
| 1-B-3 | 트랜잭션 실험 | **프록시와 self-invocation**(내부 호출·`private`에서 `@Transactional` 미적용), **롤백 규칙**(체크 예외는 롤백 안 됨, `rollbackFor`, 예외를 삼키면 `UnexpectedRollbackException`) | 실패하는 테스트 2개 → 수정 |

- **오류 코드(제안):** `MEMBER_EMAIL_DUPLICATED`(409), `MEMBER_INVALID_PASSWORD_POLICY`(400). 형식 `도메인_사유`([ErrorCode](ADR-002-Error-Response) 규칙).
- **BCrypt 짚을 점:** 72바이트 입력 제한, 강도(cost) 기본 10, 해시에 cost·솔트가 들어 있어 **검증 시 별도 솔트 저장이 불필요**한 이유. Argon2·scrypt는 비교 표로만.

### 1-C Spring Security 구조

| 스텝 | 만드는 것 | 개념 |
| --- | --- | --- |
| 1-C-1 | `spring-boot-starter-security`, `SecurityFilterChain`(무상태, CSRF 비활성의 근거, 경로별 허용), 비밀번호 인코더 빈 | **필터 체인과 순서**(L2): 추적 필터(최우선) → Security 필터들 → `DispatcherServlet`. `SecurityContext`·`Authentication`·`ThreadLocal` 전략(0단계 MDC와 같은 원리) |
| 1-C-2 | `AuthenticationEntryPoint`(401)·`AccessDeniedHandler`(403)가 **`ProblemDetail`+`code`+`traceId`**로 응답 | 필터 예외는 `@RestControllerAdvice`가 못 받는 이유(0단계 vault 문서 A 4.7절, [인수인계 §6.1](Handoff-Continue-On-Another-PC#61-vaultobsidian-연결)), 401 vs 403 |

- **확인할 것:** 인증 실패 응답에도 `X-Request-Id`와 본문 `traceId`가 있다(추적 필터가 Security 필터보다 앞). 0단계 `ArchitectureTest`·`GlobalExceptionHandlerTest`가 계속 통과한다.
- **오류 코드(제안):** `AUTH_UNAUTHENTICATED`(401), `AUTH_FORBIDDEN`(403).

### 1-D JWT

| 스텝 | 만드는 것 | 개념(목표 깊이) |
| --- | --- | --- |
| 1-D-1 | `POST /api/v1/auth/login`, Access 토큰(HS256, 15분)과 검증 필터 | **JWT 구조(헤더·페이로드·서명)와 서명 검증 원리**(L3), 세션 vs JWT, 클레임 설계(`sub`=회원 ID 문자열, `role`, `iat`, `exp`), `Clock` 주입으로 만료 테스트 |
| 1-D-2 | Refresh 토큰 저장·재발급·**회전** | 회전의 이유, 저장은 **해시로**(탈취 시 원문 노출 방지), 만료·`used` 관리 |
| 1-D-3 | **재사용 탐지**(이미 쓴 토큰 재사용 → 그 회원의 토큰 전체 폐기), 로그아웃 | 탈취 시나리오와 탐지 한계, 로그아웃의 의미(무상태 Access는 만료까지 유효 → 5단계 차단 목록) |

- **토큰 설계안(제안, 1-D에서 확정):** Access = JWT(HS256). Refresh = **불투명 난수**(256비트, base64url)이고 DB에는 SHA-256 해시만 저장한다. Refresh를 JWT로 만들 이유가 없고(서버 상태가 어차피 필요), 해시 저장·UNIQUE 조회가 단순하다.
- **JWT 라이브러리(1-D에서 결정):** jjwt vs Spring Security 내장(Nimbus, `oauth2-resource-server`). 비교 기준은 의존성 범위, 필터 직접 구현 가능성(학습 목적), 검증 옵션.
- **Refresh 테이블 초안:**

```sql
CREATE TABLE refresh_token (
    token_id    BIGINT       NOT NULL,
    member_id   BIGINT       NOT NULL,
    token_hash  CHAR(64)     NOT NULL,   -- SHA-256 hex
    expires_at  DATETIME(6)  NOT NULL,
    used        TINYINT(1)   NOT NULL DEFAULT 0,
    created_at  DATETIME(6)  NOT NULL,
    PRIMARY KEY (token_id),
    UNIQUE KEY uk_refresh_token_hash (token_hash),
    KEY idx_refresh_token_member (member_id)
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_0900_ai_ci;
```

- **오류 코드(제안):** `AUTH_INVALID_CREDENTIALS`, `AUTH_TOKEN_EXPIRED`, `AUTH_TOKEN_INVALID`, `AUTH_REFRESH_REUSED`.
- **보안 짚을 점:** 로그인 실패 메시지는 "이메일 없음"과 "비밀번호 틀림"을 구분하지 않는다(계정 열거 방지), 타이밍 차이, 토큰을 로그에 남기지 않는다.

### 1-E 인가와 테스트 정리

- **인가:** 역할 USER/ADMIN, `GET /api/v1/members/me`, 메서드 수준 인가(`@PreAuthorize`) 한 곳. 작성자 본인 검사는 2단계에서 쓴다.
- **테스트 정리:** 도메인 단위(JUnit·AssertJ), 애플리케이션(Mockito), API(MockMvc+Spring Security Test), 통합(Testcontainers). [테스트 전략](Test-Strategy)의 표를 1단계 코드로 채운다. 실험에서 재현한 문제(중복 가입, 롤백, 재사용)는 실패하는 테스트로 남아 있어야 한다.

### 1-F 실험과 장애 훈련

| 스텝 | 종류 | 가설(제안) | 방법·주의 |
| --- | --- | --- | --- |
| 1-F-1 | 준비 | — | datagen에 `member` 결정적 생성기 추가(시드, 테이블별 하위 시드). **BCrypt 해시를 100만 건 미리 계산하면 오래 걸리므로** 모든 회원이 같은 비밀번호 해시를 공유하거나 해시를 재사용하는 방식을 택하고 그 사실을 기록 |
| 1-F-2 | 비교 실험 | 강도가 1 오를 때마다 해시 시간이 약 2배, 로그인 TPS는 반비례로 줄고 **CPU가 먼저 포화** | 강도 10·12·14, 워밍업 후 3회 중앙값, **호스트 CPU 기록**(앱·k6가 같은 CPU를 나눈다) |
| 1-F-3 | 비교 실험 | 인덱스가 없으면 `email` 조회가 100만 행 스캔 | 회원 100만 건, `EXPLAIN ANALYZE` 전후, 스캔 행 수 |
| 1-F-4 | **장애 훈련(핵심)** | 로그인이 CPU를 쓰면(BCrypt) **DB와 무관한 API까지 느려진다** | 0단계 MySQL 중단 훈련과 같은 번짐 구조, **고갈 자원이 스레드가 아니라 CPU**. 런북 한 장 |
| 1-F-5 | 장애 훈련 | 탈취된 Refresh 토큰 재사용을 탐지하고 그 회원 토큰을 전부 폐기한다 | 정상 사용자와 공격자 시나리오, 알림 규칙 후보 |

실험 기록은 [실험 기록 템플릿](Experiment-Record-Template)으로 Issue에 남긴다(5개).

## 8. 기록 계획

### Issue (실험 가치가 있는 것만)

| 제목(제안) | 종류 |
| --- | --- |
| `[1단계] [비교 실험] BCrypt 강도 10·12·14에 따른 로그인 처리량과 CPU` | 비교 실험 |
| `[1단계] [비교 실험] email 인덱스 유무에 따른 로그인 조회 시간(회원 100만 건)` | 비교 실험 |
| `[1단계] [안티패턴] 선조회 중복 검사의 동시 가입 중복` | 의도적 안티패턴 |
| `[1단계] [장애 훈련] 로그인 폭주가 다른 API로 번지는 현상` | 장애 훈련 |
| `[1단계] [장애 훈련] 탈취된 Refresh 토큰 재사용 탐지` | 장애 훈련 |

### ADR (0단계가 007까지이므로 이어서)

| ADR | 주제 | 결정 스텝 |
| --- | --- | --- |
| 008 | 시각 타입은 `Instant`, DB는 UTC `DATETIME(6)` | 1-A-1 |
| 009 | 엔티티 공통 상위 클래스와 `Persistable` | 1-A-2 |
| 010 | 비밀번호 해싱(BCrypt, 강도 값) | 1-F-2 후 |
| 011 | 인증 방식: JWT(HS256)·Refresh 회전·해시 저장 | 1-D |
| 012 | 보안 필터의 오류 응답 통일 | 1-C-2 |

### 그 밖의 산출물

- [아키텍처 진화 기록](Architecture-Evolution)에 1단계 스냅샷, 용량 계산(로그인 처리량 상한), 런북(로그인 폭주).
- 이 페이지의 §4.2 마지막 항목(Wiki `type` 필드 정정).

## 9. 자가 점검 질문 (마무리 때 보지 않고 답한다)

1. `SecurityFilterChain`이 우리 `RequestTraceFilter`와 어떤 순서로 실행되고, 왜 추적 필터가 앞이어야 하는가?
2. 401과 403은 어떤 컴포넌트가 처리하고, 왜 `@RestControllerAdvice`가 못 잡는가?
3. 세션 대신 JWT를 쓰면 무엇을 얻고 잃는가(로그아웃, 탈취 대응)?
4. Refresh 토큰을 회전시키고 재사용을 탐지하는 이유와, 탐지 시 무엇을 폐기하는가?
5. BCrypt 작업 계수를 올리면 왜 안전해지고 어떤 비용이 생기는가? 로그인 폭주가 다른 API로 번지는 이유는?
6. 선조회 중복 검사가 동시 가입에서 깨지는 이유와 UNIQUE 제약의 한계(예외 변환)는?
7. `@Transactional`이 같은 클래스 내부 호출에서 안 먹는 이유(프록시)와 체크 예외 롤백 규칙은?
8. `Persistable`을 구현하지 않으면 무슨 일이 생기는가? 시간대는 왜 문제가 되었는가?

## 10. 완료 조건과 단계 마무리

**완료 조건**

- [ ] 인증이 필요한 API를 k6에서 토큰과 함께 호출할 수 있다.
- [ ] 로그인 폭주가 다른 API에 미치는 영향을 수치로 설명할 수 있다.
- [ ] 재현한 문제(시간대, 중복 가입, 롤백, Refresh 재사용)가 실패하는 테스트로 남아 있다.
- [ ] Issue 5건, ADR 5건, 런북 1장, 아키텍처 스냅샷, 용량 계산.
- [ ] 자가 점검 8문항에 보지 않고 답한다.

**마무리 순서:** 기록 → PR(`[1단계] 회원과 인증`, squash 병합, 본문은 진행한 것만 간단히) → **vault `Project/Large-Board/1단계/`** 학습 문서(0단계와 같은 형식: README + 묶음 문서 5개 안팎: 엔티티와 기반 / 가입과 비밀번호 / Spring Security 구조 / JWT와 토큰 운영 / 실험과 장애 훈련) → **[인수인계 §12 체크리스트](Handoff-Continue-On-Another-PC#12-단계를-끝낼-때-wiki를-최신화하는-체크리스트)대로 Wiki 최신화**(진행표·Roadmap·Home·인수인계) → [2단계](Step-2-Plan) 진입 게이트 확인.

---

[← Home](Home) · [Roadmap](Roadmap) · [인수인계](Handoff-Continue-On-Another-PC) · [0~5단계](Steps-0-to-5)
