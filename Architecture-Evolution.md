# 아키텍처 진화 기록과 시스템 디자인 학습

> 기준일: 2026-11-11 · 출처: 학습 설계서(확정본)

**아키텍처 진화 기록:** 단계가 끝날 때마다 세 가지를 Wiki에 남긴다.

1. **아키텍처 스냅샷:** 구성 요소와 요청·데이터 흐름을 그린 그림 한 장. 이전 단계 그림과 나란히 둔다.
2. **ADR(설계 결정 기록):** 결정 하나당 한 장. 배경이 된 문제, 검토한 대안, 선택과 근거, 새로 생긴 비용과 실패 지점, 이 결정을 되돌릴 조건을 적는다.
3. **용량 계산:** 현재 구조가 감당하는 최대 처리량과 첫 번째 병목을 실측값으로 적는다. 다음 단계의 출발점이 된다.

**시스템 디자인 학습:** 각 단계 시작 때 Claude가 해당 문제의 일반적인 설계 방법(요구사항 정리, 규모 추정, 데이터 모델, 병목과 대안)을 설명하고, 단계가 끝나면 직접 만든 구조를 그 틀로 다시 설명해 본다.

---

## 0단계: 기반과 측정 환경 (2026-11-12 완료)

### 아키텍처 스냅샷

```mermaid
flowchart LR
    k6[k6<br/>CPU 2코어] -->|HTTP :8081| app[Spring Boot 앱<br/>호스트 bootRun<br/>Tomcat 200]
    app -->|JDBC, HikariCP 10<br/>획득 1s, 소켓 10s| mysql[(MySQL 8.4<br/>CPU 2코어, 1.5GB<br/>버퍼 풀 512MB)]
    exporter[mysqld-exporter] --> mysql
    prom[Prometheus<br/>5초 수집, 알림 규칙 5개] -->|:8082 관리 포트| app
    prom --> exporter
    k6 -->|remote write| prom
    grafana[Grafana<br/>대시보드 3종] --> prom
    datagen[datagen] -->|CSV, LOAD DATA INFILE| mysql
    snap[(ds-v0 보관본<br/>tar.gz)] -.복원.-> mysql
```

- 요청은 8081, 지표는 8082. 요청 스레드가 고갈돼도 지표 수집은 끊기지 않는다([ADR-007](ADR-007-DB-Timeouts-and-Management-Port)).
- 앱은 호스트에서 제한 없이 돌고 MySQL만 자원을 제한했다. 0~3단계의 병목이 MySQL 쪽에서 먼저 나타나도록 한 구성이다.
- 비즈니스 테이블은 없다. H-01 실험 테이블 `exp_load_article`(ds-v0, 100만 건)만 있다.

### ADR

| ADR | 결정 |
| --- | --- |
| [ADR-001](ADR-001-Package-and-Gradle) | 도메인별 패키지(경량 DDD)와 ArchUnit 규칙, Gradle 하위 프로젝트 `board-id`·`datagen` |
| [ADR-002](ADR-002-Error-Response) | 오류 응답은 ProblemDetail + `code`·`traceId`·`errors`, DB 장애는 503 |
| [ADR-003](ADR-003-Request-Trace-Id) | 요청 추적 ID는 직접 만든 필터와 MDC(`X-Request-Id`) |
| [ADR-004](ADR-004-Snowflake-Id) | Snowflake ID, 노드 ID 설정 주입, 저장 전 할당과 `Persistable` |
| [ADR-005](ADR-005-Id-As-String) | API 응답의 ID는 문자열 |
| [ADR-006](ADR-006-Dataset-Load-and-Snapshot) | CSV + `LOAD DATA` 적재, 볼륨 압축 보관 |
| [ADR-007](ADR-007-DB-Timeouts-and-Management-Port) | DB 타임아웃(획득 1초, 소켓 10초)과 관리 포트 분리 |

### 용량 계산 (상세: [0단계 용량 계산](Step-0-Capacity))

| 항목 | 값 |
| --- | --- |
| DB 왕복 한 번의 비용 | 약 0.9ms (호스트 앱 → Docker Desktop → MySQL) |
| `/ping/db` 최대 처리량 | 약 4,200건/초 |
| 첫 번째 병목 | **HikariCP 풀(10개)**. 초당 약 3,000건에서 풀이 찬다 |
| `/ping` 최대 처리량 | 6,000건/초 이상. 앱보다 k6(CPU 2코어)가 먼저 포화 |
| 대량 적재 | `LOAD DATA` 100만 건 64.6초, JDBC 배치 91.1초, JPA 배치 없음 약 20.7분 |

### 실험과 장애 훈련

- [#2](https://github.com/guseoh/large-scale-board/issues/2) H-01 100만 건 적재 방식 비교: JPA 배치 없음이 JDBC 배치보다 약 13.7배 느림(가설 채택).
- [#3](https://github.com/guseoh/large-scale-board/issues/3) MySQL 중단 장애 훈련: 기본 설정에서 DB와 무관한 API까지 87% 실패, 지표 수집도 끊김. 타임아웃과 관리 포트 분리 후 해소. [런북](Runbook-MySQL-Down).


---

[← Home](Home) · [로드맵](Roadmap) · [Project Design Baseline](Project-Design-Baseline)

## 1단계: 회원과 인증 (진행 중, 2026-11-19 기준 1-A 완료)

### 지금까지의 아키텍처 변화

- 새 계층: `member/{api,domain,application}`(경량 DDD). 공통 `common/jpa`(`BaseEntity`, Auditing), `common/security`(`PasswordEncoder` 빈).
- **아직 보안 필터는 없다.** `spring-security-crypto`(BCrypt)만 의존성에 있고 `starter-security`는 1-C에서 들어온다. 그래서 모든 API는 아직 인증 없이 열려 있다.
- 첫 비즈니스 테이블 `member`(직접 쓴 DDL: `db/schema/member.sql`). `ddl-auto: create`는 1단계 동안 유지하고 2단계에서 `validate`로 전환한다.

### ADR

| ADR | 내용 |
| --- | --- |
| [ADR-008](ADR-008-Instant-and-UTC-Datetime) | 시각은 `Instant`, DB는 UTC `DATETIME(6)` |
| [ADR-009](ADR-009-BaseEntity-Persistable-Auditing) | `BaseEntity`, `Persistable`, JPA Auditing |

(비밀번호 해싱 ADR-010, 인증 방식 ADR-011, 보안 필터 오류 응답 ADR-012는 해당 스텝에서 작성한다. 계획은 [Step-1-Plan §8](Step-1-Plan#8-기록-계획).)

### 실측과 재현한 문제 (테스트로 남김)

[Step-1-Plan §11](Step-1-Plan#11-구현-기록-1-a1-b)에 수치와 테스트 이름이 있다. 요약: 직접 할당 ID `save()`는 SQL 2번(→ `Persistable`로 1번), `LocalDateTime`은 KST JVM에서 9시간 어긋남, 선조회 중복 검사는 UNIQUE 없이 동시 요청 두 개가 모두 통과, 체크 예외·self-invocation·삼킨 예외의 트랜잭션 함정 8가지.

