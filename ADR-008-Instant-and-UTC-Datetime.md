# ADR-008: 시각은 `Instant`, DB는 UTC 값의 `DATETIME(6)`

> 상태: 채택 · 2026-11-19 · 1단계 1-A-1 · 근거 테스트: `board/probe/TimeZoneProbeTest`, `board/common/jpa/BaseEntityTest`

## 배경

0단계 H-01에서 JPA로 넣은 행만 JDBC로 넣은 행과 **9시간** 달랐다. 원인은 시간대가 끼어드는 네 곳이다.

1. JVM 기본 시간대
2. `hibernate.jdbc.time_zone=UTC`(우리 설정)
3. JDBC URL `serverTimezone=UTC`
4. MySQL 서버 `time_zone`과 컬럼 타입

`LocalDateTime`은 Hibernate가 "JVM 기본 시간대의 벽시계"로 가정해 UTC로 바꿔 쓰므로 ①에 따라 값이 달라진다. 첫 엔티티(`Member`)의 `createdAt`이 생기기 전에 정책을 정해야 했다.

## 검토한 대안

| 대안 | 평가 |
| --- | --- |
| **`Instant` + `DATETIME(6)`에 UTC 값(채택)** | JVM 시간대와 무관하고 의미가 분명하다. 비용: 나노초가 마이크로초로 반올림된다 |
| `LocalDateTime` + JVM UTC 고정 | 환경 의존. IDE·테스트·스크립트에서 설정이 빠지면 **조용히** 틀린다 |
| `OffsetDateTime` | DB에서 어차피 UTC로 정규화되어 이점이 작다 |
| epoch millis `BIGINT` | SQL 시간 함수와 가독성이 나쁘다 |
| `TIMESTAMP` 컬럼 | 세션 시간대 의존, 상한 2038-01-19 |

## 선택과 근거

- 발생·만료 시점(`createdAt`, `modifiedAt`, 토큰 만료 등)은 모두 `Instant`로 쓴다. 사용자에게 보여 줄 시간대는 클라이언트가 정한다.
- 날짜 자체가 의미인 값(생일 등)만 `LocalDate`를 쓴다.
- JVM UTC 고정은 보조 안전망일 뿐 의존하지 않는다.
- **저장 전에 `truncatedTo(ChronoUnit.MICROS)`로 자른다.** `DATETIME(6)`은 나노초를 **반올림**(`.123456789` → `.123457`, `.9999995` → 다음 초)하므로, 자르지 않으면 "저장한 값 = 읽은 값" 비교가 간헐적으로 실패한다.
- 현재 시각은 `Clock` 빈에서 얻는다(`Instant.now(clock)`). 테스트가 `MutableClock`으로 시간을 고정·이동하고, 1-D의 "Access 15분 뒤 만료"를 기다리지 않고 검증하는 데도 쓴다.

## 확인한 값 (테스트로 고정)

| | DB raw | KST JVM에서 JPA로 읽음 | UTC JVM에서 JPA로 읽음 |
| --- | --- | --- | --- |
| `Instant` `2026-11-01T00:00Z` | `2026-11-01 00:00:00` | 같음 | 같음 |
| `LocalDateTime` `2026-11-01T00:00` | **`2026-10-31 15:00:00`** | 정상처럼 보임 | **`2026-10-31T15:00`(틀림)** |

KST에서 쓰고 KST에서 읽으면 변환이 상쇄되어 **조용히 맞아 보인다.** 다른 시간대 JVM이나 JPA가 아닌 경로(JdbcTemplate, SQL, CSV)에서 읽는 순간 틀린다.

## 새로 생긴 비용과 실패 지점

- 모든 시각 필드가 `Instant`여야 한다. `LocalDateTime`이 하나라도 섞이면 위 함정이 되살아난다.
- `DATETIME`은 변환하지 않아 "UTC 값만 넣는다"는 규약을 앱이 지켜야 한다(`TIMESTAMP`와의 차이).
- Hibernate 6.2에서 시간 저장 방식(`hibernate.timezone.default_storage`)이 바뀐 사례가 있다. 라이브러리를 올릴 때 `TimeZoneProbeTest`를 다시 돌린다.

## 되돌릴 조건

- 시간대 의미가 데이터의 일부여야 하는 요구(예: 예약 일정의 현지 시각 보존)가 생기면 그 필드에 한해 `ZonedDateTime`/별도 시간대 컬럼을 추가한다. `createdAt` 류는 바꾸지 않는다.

---

[← 아키텍처 진화 기록](Architecture-Evolution) · [Decisions](Decisions) · [1단계 상세 설계](Step-1-Plan)
