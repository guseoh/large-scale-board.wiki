# 1단계 상세 설계와 진행표: 회원과 인증

> 작성 2026-11-19 · 갱신 2026-11-19(1-A 완료, 1-B 진행 중) · 브랜치 `phase/1-member-auth`(1-A는 PR #5로 병합, 1-B부터는 `phase/1b-signup`) · 상위: [Roadmap](Roadmap) · 인수인계: [Handoff](Handoff-Continue-On-Another-PC) · 다음: [2단계](Step-2-Plan)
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
| 1-A-1 | 시간 문제 탐침, `Instant` 결정 | ✅ | 2026-11-19 | [ADR-008](ADR-008-Instant-and-UTC-Datetime). `TimeZoneProbeTest` 6개(KST 함정 재현) |
| 1-A-2 | `BaseEntity`(`Persistable`, 시각) | ✅ | 2026-11-19 | [ADR-009](ADR-009-BaseEntity-Persistable-Auditing). `save()` SQL 2번→1번 확인 |
| 1-A-3 | `Member` 엔티티·저장소·ID 할당, DDL을 직접 작성해 비교 | ✅ | 2026-11-19 | 직접 쓴 DDL = Hibernate DDL(조건 2개, §11.3) |
| 1-A-4 | 응답 DTO ID 문자열화, 누락 방지 장치 | ✅ | 2026-11-19 | ArchUnit R7 + 응답 JSON 테스트 |
| 1-B-1 | 가입 API와 비밀번호 해싱(BCrypt) | 🔄 | | **테스트와 정답 코드 완료, 사용자의 main 코드 작성 대기**(§11.4) |
| 1-B-2 | 이메일 중복: 선조회 안티패턴 → UNIQUE | 🔄 | | 안티패턴 테스트는 main에 병합됨. 서비스 코드 대기 |
| 1-B-3 | 트랜잭션 실험: 프록시·self-invocation·롤백 규칙 | ✅ | 2026-11-19 | `board/txlab`, 8개 테스트(§11.5). main 병합됨 |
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

마지막 완료 스텝: **1-A-4 (1-A 묶음 완료)** · 진행 중: **1-B-1/1-B-2(사용자의 main 코드 작성 대기)** · 1-B-3은 완료 · 다음: 1-B 마무리 → **1-C**

> 진행 상세(결과·수치·실행 방법)는 [§11 구현 기록](#11-구현-기록-1-a1-b)이다. 새 세션은 **§11.1 "지금 이어가는 법"**부터 읽는다.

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

## 5. 1-A-1 시간 문제 탐침 (완료)

### 5.1 목표와 개념

첫 엔티티의 `createdAt`이 생기기 **전에** 시간 정책을 정한다. 시각은 세 종류다.

| 종류 | 의미 | Java | 예 |
| --- | --- | --- | --- |
| 순간 | 언제 일어났나(지구 전체 하나의 점) | `Instant` | 가입 시각, 토큰 만료 |
| 벽시계 | 달력·시계에 뭐라고 적혀 있나(시간대 없음) | `LocalDateTime`, `LocalDate` | 생일, "매일 9시" |
| 오프셋·존 | 벽시계 + `+09:00` 또는 `Asia/Seoul` | `OffsetDateTime`, `ZonedDateTime` | 사용자에게 보여 줄 일정 |

시간대가 끼어드는 곳은 네 곳이다: **① JVM 기본 시간대 → ② `hibernate.jdbc.time_zone=UTC`(우리 설정) → ③ JDBC URL `serverTimezone=UTC` → ④ MySQL 서버 `time_zone=+00:00`·컬럼 타입**. `Instant`는 ①이 끼어들 틈이 없고, `LocalDateTime`은 Hibernate가 "JVM 기본 시간대의 벽시계"로 가정해 UTC로 바꿔 쓰기 때문에 ①에 따라 값이 달라진다.

### 5.2 탐침 코드 (저장소 복사본에서 실행해 확인한 코드)

> **현재:** 이 탐침은 `src/test/java/io/github/guseoh/board/probe/`의 **`TimeProbe`·`TimeProbeRepository`·`TimeZoneProbeTest`로 남겨 회귀 테스트**가 되었다(라이브러리 업그레이드 때 다시 돌린다). 아래 코드는 최초 설계 시점의 것이고 실제 파일이 정본이다.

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

### 5.4 결정 ([ADR-008](ADR-008-Instant-and-UTC-Datetime))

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

- [x] 두 번째 테스트가 빨갛게 실패하는 것을 직접 봤다(`but was: "2026-10-31 15:00:00.000000"`).
- [x] 함정 고정 버전으로 둘 다 통과한다.
- [x] 생각해 볼 질문에 답할 수 있다: **Q1** KST JVM에서 `LocalDateTime`을 JPA로 되읽으면 왜 틀려 보이지 않나? **Q2** 0단계 datagen의 `TimeZone.setDefault(UTC)`와 `Instant` 방식은 무엇이 다른가? **Q3** 서버가 UTC, 개발 PC가 KST일 때 `LocalDateTime`으로 개발하면?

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
| [008](ADR-008-Instant-and-UTC-Datetime) ✅ | 시각 타입은 `Instant`, DB는 UTC `DATETIME(6)` | 1-A-1 |
| [009](ADR-009-BaseEntity-Persistable-Auditing) ✅ | 엔티티 공통 상위 클래스와 `Persistable`, Auditing | 1-A-2 |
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


## 11. 구현 기록 (1-A~1-B)

> 2026-11-19 기준. 이 절이 "지금까지 무엇을 만들었고, 무엇이 증명됐고, 어디서 이어가나"의 정본이다. 위 §5~§7은 설계이고, 여기는 **실제 결과**다.

### 11.1 지금 이어가는 법 (새 세션은 여기부터)

| 항목 | 값 |
| --- | --- |
| 마지막 완료 스텝 | 1-A-4(1-A 묶음), 1-B-3(트랜잭션 실험) |
| 진행 중 | 1-B-1/1-B-2: **테스트와 정답 코드는 준비됨, 사용자의 main 코드 작성 대기** |
| 다음 | 1-B 마무리 → 1-C(Spring Security) |
| main에 병합된 것 | 1-A 전체(main 코드는 사용자가 작성) + 1-B의 `PasswordEncoderConfig`·의존성 + 독립 테스트(안티패턴, `txlab`) |
| main에 **없는** 것 | 1-B 가입 API main 코드 5개와 그것에 의존하는 테스트 4개(`PasswordPolicyTest`, `SignUpRequestTest`, `MemberControllerTest`, `MemberSignUpServiceTest`) |
| 정답 참조 | 브랜치 **`ref/1-b-answer`**(검증된 정답 main + 테스트 전체, 86개 통과) |
| 이어서 할 일 | [인수인계 §4.1](Handoff-Continue-On-Another-PC#41-1-b-이어서-하는-법) |
| 작업 PC | **1-B부터 다른 PC에서 이어서 진행**(2026-11-19 합의). 새 PC 준비는 [인수인계 §5](Handoff-Continue-On-Another-PC#5-새-pc-준비) |

**작업 규칙:** 사용자는 `src/main`을 쓰고 AI는 테스트·스크립트를 쓴다. 코드 블록마다 바로 아래 짧은 설명, 깊은 설명은 요청 시, 묶음 끝에 전체 테스트 1회.

### 11.2 저장소 구조 변화

```text
src/main/java/io/github/guseoh/board/
  common/jpa/       BaseEntity, JpaAuditingConfig        (1-A-2)
  common/security/  PasswordEncoderConfig                (1-B)
  member/domain/    Member, Role, MemberRepository       (1-A-3)
  member/api/       MemberResponse                       (1-A-4)
db/schema/member.sql                                     (직접 쓴 DDL, 1-A-3)
src/test/java/io/github/guseoh/
  board/probe/        TimeProbe, TimeProbeRepository, TimeZoneProbeTest   (회귀 테스트로 보존)
  board/common/jpa/   AssignedIdSaveCostTest, BaseEntityTest, MutableClock, 탐침 엔티티
  board/member/...    MemberTest, MemberPersistenceTest, MemberSchemaTest, MemberResponseTest
  board/txlab/        TxLabService, TxInner, TxOuter, TxLabConfig, TransactionTrapTest
  board/architecture/ ArchitectureRules(R7 추가) + 픽스처 테스트
  archfixture/r7/     R7 위반 픽스처
```

### 11.3 1-A 결과

| 스텝 | 만든 것 | 증명한 것 |
| --- | --- | --- |
| 1-A-1 | 시간 탐침 → [ADR-008](ADR-008-Instant-and-UTC-Datetime) | KST JVM에서 `LocalDateTime`은 DB raw가 9시간 어긋나는데 같은 JVM에서 읽으면 정상처럼 보임(변환 상쇄). UTC JVM에서 읽으면 틀림. `Instant`는 어디서 읽어도 같음. `DATETIME(6)`은 나노초를 **반올림** |
| 1-A-2 | `BaseEntity`, `JpaAuditingConfig` → [ADR-009](ADR-009-BaseEntity-Persistable-Auditing) | 직접 할당 ID `save()` = SQL 2번, `Persistable` = 1번. `isNew` 상태 전이. `Clock` 기반 시각, UTC 저장, 수정 시 `modifiedAt`만 변경, 마이크로초 절단 |
| 1-A-3 | `Member`, `Role`, `MemberRepository`, `db/schema/member.sql` | 이메일 정규화(trim+소문자), 가입 시 USER·새 엔티티. **직접 쓴 DDL과 Hibernate 생성 DDL이 같음**(아래) |
| 1-A-4 | `MemberResponse`(record, ID `String`), ArchUnit **R7** | 응답 JSON의 ID는 문자열, 해시는 응답에 없음. R7: `..api..`의 `*Response` 필드에 `long/Long` 금지(위반 픽스처로 규칙이 공허하지 않음을 확인) |

**DDL 비교(결정 ⑥)에서 알게 된 것.** 손으로 쓴 DDL과 Hibernate가 만든 DDL은 **두 가지를 맞춰야** 같아졌다.

1. **STRING enum은 Hibernate가 MySQL `ENUM`으로 만든다.** `@JdbcTypeCode(SqlTypes.VARCHAR)`로 `VARCHAR(20)`에 고정했다. 안 하면 enum 값 추가가 `ALTER`가 된다.
2. **유니크 제약에 이름을 붙여야 한다**(`uniqueConstraints = @UniqueConstraint(name = "uk_member_email", ...)`). 안 붙이면 Hibernate가 해시 이름(`UK...`)을 만든다. 이 이름은 1-B에서 **중복 가입 오류를 식별하는 키**로 쓰이므로 중요하다.

(`MemberSchemaTest`가 information_schema로 컬럼·인덱스·콜레이션을 비교한다. `ddl-auto: create`는 1단계 동안 유지.)

### 11.4 1-B 가입 API 정답 코드

> 사용자가 직접 작성할 파일들이다. 같은 코드가 `ref/1-b-answer` 브랜치에 있다. `build.gradle`의 `implementation 'org.springframework.security:spring-security-crypto'`와 `PasswordEncoderConfig`(`BCryptPasswordEncoder` 빈)는 이미 병합됐다.

**`MemberErrorCode`** — 도메인별 `ErrorCode` enum. 클라이언트는 문구가 아니라 `code`로 분기한다.

```java
@RequiredArgsConstructor
public enum MemberErrorCode implements ErrorCode {
    MEMBER_EMAIL_DUPLICATED(HttpStatus.CONFLICT, "이미 가입된 이메일입니다."),
    MEMBER_INVALID_PASSWORD_POLICY(HttpStatus.BAD_REQUEST, "비밀번호가 정책에 맞지 않습니다.");

    private final HttpStatus status;
    private final String message;

    @Override public HttpStatus status() { return status; }
    @Override public String code() { return name(); }
    @Override public String message() { return message; }
}
```

**`PasswordPolicy`** — 8자 이상, **UTF-8 72바이트 이하**. 72는 BCrypt의 한계이고 한글은 글자당 3바이트라 글자 수가 아니라 바이트로 검사한다(한글 25자 = 75바이트 거부).

```java
@NoArgsConstructor(access = AccessLevel.PRIVATE)
public final class PasswordPolicy {
    static final int MIN_LENGTH = 8;
    static final int MAX_BYTES = 72;

    public static void validate(String rawPassword) {
        if (rawPassword == null || rawPassword.length() < MIN_LENGTH) {
            throw new BusinessException(MemberErrorCode.MEMBER_INVALID_PASSWORD_POLICY,
                    "비밀번호는 " + MIN_LENGTH + "자 이상이어야 합니다.");
        }
        if (rawPassword.getBytes(StandardCharsets.UTF_8).length > MAX_BYTES) {
            throw new BusinessException(MemberErrorCode.MEMBER_INVALID_PASSWORD_POLICY,
                    "비밀번호는 UTF-8 기준 " + MAX_BYTES + "바이트 이하여야 합니다.");
        }
    }
}
```

**`MemberSignUpService`** — 선조회 없이 DB UNIQUE에 맡기고, `saveAndFlush`로 INSERT를 즉시 보내 같은 메서드의 `catch`가 위반을 잡게 한다. `save()`만 쓰면 INSERT가 커밋 시점으로 미뤄져 예외가 메서드 밖에서 터진다.

```java
@Service
@RequiredArgsConstructor
public class MemberSignUpService {
    private static final String EMAIL_UNIQUE_KEY = "uk_member_email";

    private final MemberRepository memberRepository;
    private final SnowflakeIdGenerator idGenerator;
    private final PasswordEncoder passwordEncoder;

    @Transactional
    public Member signUp(String email, String rawPassword, String nickname) {
        PasswordPolicy.validate(rawPassword);
        Member member = Member.register(
                idGenerator.nextId(), email, passwordEncoder.encode(rawPassword), nickname);
        try {
            return memberRepository.saveAndFlush(member);
        } catch (DataIntegrityViolationException e) {
            if (isEmailDuplicate(e)) {
                throw new BusinessException(MemberErrorCode.MEMBER_EMAIL_DUPLICATED);
            }
            throw e;
        }
    }

    private static boolean isEmailDuplicate(DataIntegrityViolationException e) {
        String message = e.getMostSpecificCause().getMessage();
        return message != null && message.contains(EMAIL_UNIQUE_KEY);
    }
}
```

**`SignUpRequest`** — Bean Validation은 형식만, 정책은 `PasswordPolicy`. 레코드의 기본 `toString()`은 모든 필드를 찍으므로 비밀번호를 가린다.

```java
public record SignUpRequest(
        @NotBlank @Email @Size(max = 255) String email,
        @NotBlank String password,
        @NotBlank @Size(max = 30) String nickname) {

    @Override
    public String toString() {
        return "SignUpRequest[email=" + email + ", password=****, nickname=" + nickname + "]";
    }
}
```

**`MemberController`** — 요청을 서비스에 넘기고 응답 DTO로 바꾸기만 한다.

```java
@RestController
@RequestMapping("/api/v1/members")
@RequiredArgsConstructor
public class MemberController {
    private final MemberSignUpService signUpService;

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public MemberResponse signUp(@Valid @RequestBody SignUpRequest request) {
        return MemberResponse.from(
                signUpService.signUp(request.email(), request.password(), request.nickname()));
    }
}
```

**기대 결과(정답을 적용했을 때):** BCrypt 해시 형식 `$2a$10$…` 60자, 같은 비밀번호도 솔트 때문에 해시가 다름, 중복 가입 409 `MEMBER_EMAIL_DUPLICATED`, **20스레드 동시 가입에서 정확히 1명 성공·19명 409·행 1개**, 응답에 비밀번호·해시 없음, ID는 문자열. `saveAndFlush`를 `save`로 바꾸면 동시 가입·중복 테스트가 실패한다(INSERT 시점 체감용 실험).

### 11.5 1-B-2·1-B-3에서 재현한 함정 (테스트로 고정)

| 테스트 | 결과 |
| --- | --- |
| `CheckThenActAntiPatternTest` | UNIQUE 없이 `existsByEmail` 선조회 → 두 요청이 모두 통과해 **중복 행 2개**(`CyclicBarrier`로 순서를 고정해 매번 재현). UNIQUE가 있으면 1개만 성공(DB가 마지막 방어선) |
| `TransactionTrapTest` 프록시 경유 호출 | 트랜잭션 열림 |
| 같은 클래스에서 `this.`로 호출 | **열리지 않음**(프록시 우회) |
| `private` 메서드의 `@Transactional` | **조용히 무시** |
| 런타임 예외 | 롤백 |
| 체크 예외(`IOException`) | **롤백 안 되고 커밋** |
| 체크 예외 + `rollbackFor = Exception.class` | 롤백 |
| 안쪽(REQUIRED)의 예외를 삼킴 | **바깥 커밋이 `UnexpectedRollbackException`으로 실패**, 바깥이 넣은 행도 사라짐 |
| 안쪽 `REQUIRES_NEW` | 안쪽만 롤백, 바깥 정상 커밋 |

`txlab` 실험 빈은 `@Component`가 아니라 `TxLabConfig`를 `@Import`할 때만 등록되어 다른 테스트에 영향이 없다. 실험 코드는 **운영 코드가 아니다**.

### 11.6 테스트 도구와 방법 (재사용)

- **`MutableClock`**: 시간을 고정·이동한다. 1-D에서 토큰 만료 검증에 그대로 쓴다.
- **SQL 문장 수 측정**: Hibernate `Statistics`의 prepare-statement count(로그 파싱보다 안정적).
- **결정적 동시성 테스트**: `CyclicBarrier`/`CountDownLatch`로 "두 요청이 선조회를 모두 통과한 뒤 INSERT"를 매번 같은 순서로 재현한다. 스레드를 많이 띄우는 것만으로는 재현이 확률적이다.
- **생성자 주입 테스트**: `@TestConstructor(autowireMode = ALL)` + `@RequiredArgsConstructor`.
- **DB는 Testcontainers MySQL 8.4**(`TestcontainersConfiguration`). Docker가 켜져 있어야 한다.
- 실행 규칙: 항상 `./gradlew.bat :test --tests '...'`처럼 앞에 `:`를 붙인다(`board-id` 하위 모듈 때문).

### 11.7 이 스텝들에서 겪은 문제

| 문제 | 해결 |
| --- | --- |
| 탐침 파일의 파일명·클래스명 불일치, 탐침 엔티티가 `src/main`에 있음 | 탐침과 엔티티를 `src/test`로 옮기고 정리 |
| `MemberResponseTest`가 DB 컨테이너 없이 실패 | `@Import(TestcontainersConfiguration.class)` |
| Hibernate가 enum을 MySQL `ENUM`으로 생성 | `@JdbcTypeCode(SqlTypes.VARCHAR)` |
| `DATETIME(6)` 반올림으로 저장값≠읽은값 | 저장 전 `truncatedTo(MICROS)` |

### 11.8 남은 1단계 일정 (요약)

1-B 마무리 → 1-C(보안 필터 체인·401/403) → 1-D(JWT·Refresh 회전) → 1-E(인가·`/members/me`) → 1-F(데이터 100만, BCrypt·인덱스 실험, 장애 훈련 2건) → 마무리(Issue 5·ADR 010~012·런북·용량·**vault 학습 문서**·저장소 README 동기화). 설계는 §6~§10.

---

[← Home](Home) · [Roadmap](Roadmap) · [인수인계](Handoff-Continue-On-Another-PC) · [0~5단계](Steps-0-to-5)
