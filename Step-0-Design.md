# 0단계 설계: 기반과 측정 환경

> 기준일: 2026-11-11 · 상태: **구현 완료 (2026-11-12)** · 브랜치: `phase/0-foundation`
>
> 구현 중 바뀐 설계는 본문을 고치지 않고 [21절](#21-구현-결과와-설계-변경-2026-11-12)에 모았다. 되돌리기 어려운 결정은 [아키텍처 진화 기록](Architecture-Evolution)의 ADR로 옮겼다.
>
> 0단계의 남은 작업(0-2~0-6)을 한 번에 설계한 문서다. [Project Design Baseline](Project-Design-Baseline)의 11절을 구체화한 것이며, 구현은 이 문서를 기준으로 한다. 구현 중 설계가 바뀌면 이 문서를 먼저 고친다.

---

## 1. 목표와 범위

0단계에는 비즈니스 테이블을 만들지 않는다. 1단계부터의 모든 구현과 실험이 올라설 바닥을 만든다.

| 묶음 | 만드는 것 | 완료 확인 |
| --- | --- | --- |
| A. 코드 골격 | 패키지 골격, ArchUnit 규칙, 공통 예외 처리, 로그와 요청 추적 ID | 도메인 간 의존을 테스트가 막는다 |
| B. ID | Snowflake ID 생성기 | 다중 스레드에서 중복이 없고 시간순으로 증가한다 |
| C. 측정 환경 | Prometheus, Grafana, mysqld-exporter, MySQL 자원 제한, k6 | 대시보드에서 TPS, p99, 커넥션 풀이 보인다 |
| D. 데이터 | 데이터 생성기, 적재 방식 비교 실험(H-01), 데이터셋 보관과 복원 | 같은 시드가 같은 데이터를 만든다 |
| E. 운영 기초 | 첫 장애 훈련(MySQL 중단), 알림 규칙, GitHub Actions | 장애가 어떤 지표로 보이는지 안다 |

**0단계에서 하지 않는 것:** 회원·게시글 등 비즈니스 도메인, Spring Security, Redis, Kafka, Toxiproxy, 로그 수집기(Loki), 분산 트레이싱. 필요해지는 단계에서 넣는다.

---

## 2. 저장소 구조

```text
large-scale-board/
├── build.gradle, settings.gradle     루트 프로젝트 = 게시판 앱 (지금 위치 유지)
├── src/main/java/io/github/guseoh/board/
│   ├── LargeScaleBoardApplication.java
│   ├── common/
│   │   ├── error/        ErrorCode, CommonErrorCode, BusinessException, GlobalExceptionHandler
│   │   ├── logging/      RequestTraceFilter
│   │   ├── id/           SnowflakeProperties, SnowflakeConfig (빈 등록)
│   │   └── event/        (비워 둠. 도메인 이벤트 계약은 4단계부터)
│   └── system/
│       └── api/          PingController (부하 기준선 측정용)
├── board-id/             하위 프로젝트: Snowflake (순수 Java, Spring 의존 없음)
├── datagen/              하위 프로젝트: 데이터 생성기 (웹 서버 없이 실행)
├── db/
│   └── experiment/       H-01 실험용 DDL (직접 작성)
├── infra/
│   ├── mysql/conf.d/board.cnf          버퍼 풀, 슬로우 쿼리 로그
│   ├── mysql/init/01-exporter-user.sql exporter 계정
│   ├── prometheus/prometheus.yml, rules/board-alerts.yml
│   └── grafana/provisioning/, dashboards/
├── loadtest/
│   ├── lib/config.js
│   └── scenarios/ping.js
├── scripts/              snapshot.ps1, restore.ps1 (PowerShell)
├── data/                 csv/, snapshots/ (.gitignore 대상)
├── compose.yaml
└── .github/workflows/ci.yml
```

도메인 패키지(`member`, `article` 등)는 해당 단계에서 만든다. 빈 패키지를 미리 만들지 않는다.

---

## 3. 설계 결정 요약

각 결정의 근거는 아래 절에 있다. 단계가 끝날 때 이 중 되돌리기 어려운 것을 ADR로 옮긴다.

| ID | 결정 | 검토한 대안 |
| --- | --- | --- |
| D0-01 | Gradle 구성은 루트(앱) + `board-id` + `datagen` 하위 프로젝트 | 단일 모듈에 `datagen` 프로필 |
| D0-02 | 패키지는 도메인별, 내부는 `api` / `application` / `domain` / `infrastructure` | 계층별 패키지, 헥사고날 |
| D0-03 | 도메인 간에 주고받는 이벤트 클래스는 `common.event`에 둔다 | 발행 도메인 패키지에 둔다 |
| D0-04 | 오류 응답은 RFC 9457 ProblemDetail에 `code`, `traceId`, `errors`를 더한다 | 자체 응답 봉투 |
| D0-05 | 성공 응답은 봉투 없이 자원을 그대로 준다 | `{ success, data }` 형태의 공통 봉투 |
| D0-06 | `ErrorCode` 인터페이스는 `common`에, 구현 enum은 각 도메인에 둔다 | 하나의 전역 enum |
| D0-07 | 요청 추적 ID는 직접 만든 필터와 MDC로 처리한다. 헤더는 `X-Request-Id` | Micrometer Tracing |
| D0-08 | 로그는 기본 텍스트, `json-log` 프로필에서 ECS JSON | 항상 JSON, Logstash 인코더 |
| D0-09 | Snowflake는 41비트 시간 + 10비트 노드 + 12비트 순번, 기준 시각 2026-01-01 UTC | AUTO_INCREMENT, UUID v4·v7 |
| D0-10 | 노드 ID는 설정값으로 주입하고 기동 때 범위를 검증한다 | 호스트 이름 해시, 외부 저장소에서 임대 |
| D0-11 | API 응답의 ID는 문자열로 내보낸다 | 숫자 그대로 |
| D0-12 | 엔티티 ID는 애플리케이션이 저장 전에 할당한다 | Hibernate 사용자 정의 생성기 |
| D0-13 | 지표는 Prometheus가 끌어가고, 백분위는 히스토그램 버킷으로 계산한다 | 앱이 백분위를 직접 계산해 노출 |
| D0-14 | 대시보드와 알림 규칙은 파일로 저장소에 둔다 | Grafana 화면에서만 편집 |
| D0-15 | 부하는 도착률 고정 방식(open model)을 기본으로 한다 | 가상 사용자 수 고정(closed model) |
| D0-16 | 대량 적재는 CSV 생성 후 `LOAD DATA INFILE` | 생성기가 JDBC로 직접 INSERT |
| D0-17 | 데이터셋은 MySQL을 정지한 뒤 볼륨을 압축해 보관한다 | mysqldump, XtraBackup |
| D0-18 | 알림은 Prometheus 규칙까지만 만든다 | Alertmanager와 알림 채널 |
| D0-19 | CI는 GitHub Actions로 테스트만 실행한다 | 로컬 실행만 |

---

## 4. Gradle 구성 (D0-01)

- **루트 프로젝트**가 게시판 앱이다. 지금 구조를 옮기지 않는다.
- **`board-id`**는 Snowflake의 비트 구성과 생성기만 담은 순수 Java 라이브러리다. 앱과 `datagen`이 함께 쓴다.
- **`datagen`**은 웹 서버 없이 실행하는 Spring Boot 프로그램이다. H-01의 JPA 방식 측정에 JPA가 필요해서 Spring을 쓴다.

**이유:** 생성기 코드와 의존성이 앱 실행 파일에 섞이지 않고, 앱의 ArchUnit 규칙이 생성기 때문에 복잡해지지 않는다. 생성기를 돌릴 때 웹 서버를 띄우지 않아도 된다.

**대안의 비용:** 단일 모듈에 `datagen` 프로필을 두면 빌드 설정은 가장 단순하다. 대신 생성기 클래스가 앱에 포함되고, 두 프로그램의 설정(`ddl-auto`, 커넥션 풀)이 한 파일에서 프로필로 갈려 실수하기 쉽다.

**이 결정이 틀리는 조건:** 하위 프로젝트 설정에 시간이 과하게 들면 단일 모듈로 되돌린다. Snowflake 코드는 패키지만 옮기면 된다.

---

## 5. 패키지 골격과 ArchUnit 규칙 (D0-02, D0-03)

기본 패키지는 `io.github.guseoh.board`다. 구조는 [경량 DDD](Code-Structure-DDD)를 따른다. 0단계에는 `common`과 `system`만 있으므로, 규칙은 "도메인이 아직 없어도 통과하고, 도메인이 생기면 바로 적용되게" 작성한다.

| 규칙 | 내용 |
| --- | --- |
| R1 | 도메인 패키지는 서로 의존하지 않는다. `common`과 `board-id`에 대한 의존만 허용한다 |
| R2 | 도메인 안의 의존 방향은 `api` → `application` → `domain`, `infrastructure` → `domain`이다. `domain`은 나머지 세 계층에 의존하지 않는다 |
| R3 | `domain` 계층은 웹 기술(`org.springframework.web`, `jakarta.servlet`)에 의존하지 않는다. JPA 애너테이션은 허용한다 |
| R4 | `common`은 어떤 도메인에도 의존하지 않는다 |
| R5 | 패키지 사이에 순환 의존이 없다 |
| R6 | `@RestController`는 `api` 패키지에만, `@Transactional`은 `application` 패키지에만 둔다 |

- **규칙 자체를 검증한다.** 테스트 소스에 일부러 규칙을 어긴 예제 패키지를 두고, 그 패키지에 규칙을 적용하면 실패한다는 것을 테스트한다. 규칙이 아무것도 검사하지 않고 통과하는 상황을 막기 위해서다.
- R3에서 JPA를 허용하는 것은 엔티티를 도메인 모델로 그대로 쓰기로 했기 때문이다.
- **도메인 간 통신:** 6단계 전에는 Spring 이벤트로 알린다. 구독하는 쪽이 발행하는 쪽 패키지를 참조하면 R1을 어기므로, 이벤트 클래스는 `common.event`에 둔다. 비용은 `common`이 커지는 것이다. 이벤트에는 ID와 값만 담고 엔티티를 넣지 않는다.
- `system`은 ping과 같은 기술용 API를 두는 패키지이고, 규칙상 도메인 하나로 취급한다.

---

## 6. 공통 예외 처리와 오류 응답 (D0-04 ~ D0-06)

**오류 응답 형식:** Spring이 지원하는 ProblemDetail(RFC 9457, `application/problem+json`)을 쓰고 세 필드를 더한다.

```json
{
  "type": "about:blank",
  "title": "Bad Request",
  "status": 400,
  "detail": "요청 값이 올바르지 않습니다.",
  "instance": "/api/v1/articles",
  "code": "INVALID_INPUT",
  "traceId": "5f2c9b1e8a7d4c3fb6e0a1d2c3b4a596",
  "errors": [
    { "field": "title", "reason": "100자 이하여야 합니다." }
  ]
}
```

- `code`는 클라이언트와 테스트가 분기하는 기준이다. 메시지 문구는 바뀔 수 있으므로 문구로 분기하지 않는다.
- `traceId`로 응답 하나에서 해당 요청의 로그를 바로 찾는다.
- 자체 봉투 대신 표준을 쓰는 이유는 Spring MVC가 던지는 기본 예외까지 같은 형식으로 맞추기 쉽기 때문이다. 성공 응답에 봉투를 두지 않는 이유는 성공 여부를 HTTP 상태 코드가 이미 말해 주기 때문이다.

**구성 요소**

| 클래스 | 역할 |
| --- | --- |
| `ErrorCode` (인터페이스) | `status()`, `code()`, `message()` |
| `CommonErrorCode` (enum) | INVALID_INPUT 400, UNAUTHORIZED 401, FORBIDDEN 403, NOT_FOUND 404, METHOD_NOT_ALLOWED 405, CONFLICT 409, TOO_MANY_REQUESTS 429, INTERNAL_ERROR 500, DB_UNAVAILABLE 503 |
| `BusinessException` | `ErrorCode`를 담는 런타임 예외. 도메인 예외는 모두 이것을 쓴다 |
| `GlobalExceptionHandler` | `ResponseEntityExceptionHandler`를 상속해 모든 예외를 위 형식으로 바꾼다 |

도메인별 오류 코드는 각 도메인의 enum(예: `ArticleErrorCode`)이 `ErrorCode`를 구현한다. 전역 enum 하나로 두면 모든 도메인이 한 파일을 고치게 되고 서비스 분리 때 걸림돌이 된다. 코드 이름은 `도메인_사유` 형태(예: `ARTICLE_NOT_FOUND`)다.

**예외 매핑**

| 예외 | 상태 | 코드 | 로그 |
| --- | --- | --- | --- |
| `BusinessException` | 코드에 정의된 값 | 코드에 정의된 값 | WARN, 스택 없음 |
| 요청 본문·파라미터 검증 실패 | 400 | INVALID_INPUT (`errors` 포함) | WARN, 스택 없음 |
| 읽을 수 없는 본문, 타입 불일치 | 400 | INVALID_INPUT | WARN, 스택 없음 |
| 없는 경로 | 404 | NOT_FOUND | 기록 안 함 |
| DB 커넥션을 얻지 못함, 트랜잭션을 시작하지 못함 | 503 | DB_UNAVAILABLE | ERROR, 스택 포함 |
| 그 밖의 모든 예외 | 500 | INTERNAL_ERROR | ERROR, 스택 포함 |

- 500과 503 응답의 `detail`에는 내부 예외 메시지를 넣지 않는다. SQL이나 클래스 이름이 밖으로 나가지 않게 한다.
- DB 연결 실패를 500과 구분해 503으로 주는 것은 0-6 장애 훈련에서 "앱의 버그"와 "의존 구성 요소의 장애"를 지표에서 구분하기 위해서다.
- 필터에서 나는 예외(1단계의 인증 실패)는 이 핸들러를 거치지 않는다. 같은 형식으로 맞추는 작업은 1단계에서 한다.

---

## 7. 로그와 요청 추적 ID (D0-07, D0-08)

**요청 추적 ID**

1. 가장 먼저 실행되는 서블릿 필터(`RequestTraceFilter`)가 요청 헤더 `X-Request-Id`를 읽는다.
2. 값이 형식(영문·숫자·하이픈 8~64자)에 맞으면 그대로 쓰고, 없거나 맞지 않으면 32자리 16진수로 새로 만든다.
3. MDC에 `traceId`로 넣고, 응답 헤더 `X-Request-Id`로 돌려준다.
4. 요청이 끝나면 `finally`에서 MDC를 지운다. Tomcat은 스레드를 재사용하므로 지우지 않으면 다음 요청에 이전 값이 남는다.

- 외부에서 온 값을 검증하는 이유는 그 값이 로그에 그대로 찍히기 때문이다(로그 위조 방지).
- 32자리 16진수는 W3C Trace Context의 trace-id와 길이가 같아서, 나중에 분산 트레이싱으로 바꿀 때 형식을 유지할 수 있다.
- **한계:** MDC는 스레드에 묶여 있어서 `@Async`나 별도 스레드 풀로 넘어가면 값이 사라진다. 비동기 처리가 처음 등장하는 단계에서 `TaskDecorator`로 넘긴다.
- **Micrometer Tracing을 지금 쓰지 않는 이유:** 프로세스가 하나이고, MDC와 스레드 로컬이 어떻게 동작하는지를 직접 만들어 보며 배우는 것이 목적이다. **되돌릴 조건:** 요청이 프로세스 경계를 넘을 때(6단계 Kafka, 11단계 서비스 분리) 다시 판단한다.

**접근 로그:** 같은 필터가 요청마다 한 줄을 남긴다. 항목은 `method`, `path`, `status`, `durationMs`, `clientIp`다. `/actuator` 경로는 제외한다. 부하 실험에서는 로그 쓰기 자체가 처리량에 영향을 주므로 `board.logging.access-enabled` 설정으로 끌 수 있게 하고, 실험 기록에 켰는지 여부를 적는다.

**로그 형식**

- 기본은 사람이 읽는 텍스트이고 패턴에 `traceId`를 넣는다.
- `json-log` 프로필에서는 Spring Boot의 구조화 로그 기능(`logging.structured.format.console=ecs`)으로 JSON을 낸다. MDC 값은 자동으로 필드가 된다. 별도 인코더 라이브러리를 넣지 않는다.
- 0단계에는 로그 수집기가 없어서 JSON을 기본으로 둘 이유가 없다. 앱을 컨테이너로 띄우는 4단계부터 `json-log`를 쓴다.

**로그 수준 규칙:** 4xx는 WARN(스택 없음), 5xx는 ERROR(스택 포함), 정상 흐름은 INFO 한 줄(접근 로그). 비밀번호, 토큰, 요청 본문은 남기지 않는다. Hibernate SQL 로그는 개발 중 확인할 때만 켜고 부하 실험에서는 끈다. 느린 쿼리는 MySQL 슬로우 쿼리 로그로 본다.

---

## 8. Snowflake ID 생성기 (D0-09 ~ D0-12)

**비트 구성 (64비트 `long`)**

```text
| 1비트 부호(0) | 41비트 시각(ms) | 10비트 노드 ID | 12비트 순번 |
```

| 항목 | 값 | 의미 |
| --- | --- | --- |
| 기준 시각 | 2026-01-01T00:00:00Z (`1767225600000`) | 41비트로 약 69.7년을 쓸 수 있다 |
| 노드 ID | 0~1023 | 생성기 인스턴스 구분 |
| 순번 | 0~4095 | 같은 밀리초 안의 순서. 노드 하나가 1ms에 4,096개 |

**생성 절차:** `nextId()`는 `synchronized`다.

1. 현재 시각이 마지막 발급 시각과 같으면 순번을 1 올린다. 4095를 넘으면 다음 밀리초가 될 때까지 기다린다.
2. 현재 시각이 더 크면 순번을 0으로 되돌린다.
3. 현재 시각이 더 작으면(시계가 뒤로 감) 차이가 5ms 이하일 때는 기다리고, 그보다 크면 예외를 던진다. 중복 ID를 내는 것보다 실패가 낫다.
4. `(시각 - 기준 시각) << 22 | 노드 ID << 12 | 순번`을 돌려준다.

- **시각을 주입할 수 있게 만든다.** 생성자가 시각 공급 함수를 받는다. 시계 역행과 순번 초과를 테스트하려면 필요하다.
- **`synchronized`를 쓰는 이유:** 임계 구역이 몇 줄뿐이라 경합 비용이 작고, 시각과 순번 두 값을 함께 바꿔야 해서 락이 가장 단순하다. 대안은 두 값을 `long` 하나에 묶어 CAS로 갱신하는 방식이며, 스레드 수별 발급 속도를 재 본 뒤 병목이면 바꾼다.

**노드 ID (D0-10):** `board.snowflake.node-id` 설정으로 주입한다. 기본값은 0이고, 범위를 벗어나면 기동을 실패시킨다. 인스턴스가 2대가 되는 4단계부터는 인스턴스마다 다른 값을 환경 변수로 준다. 같은 노드 ID로 두 대를 띄우면 중복 ID가 나온다는 것이 이 방식의 실패 지점이다. `datagen`은 1023번을 쓴다. 대안인 호스트 이름 해시는 충돌 가능성이 있고, 외부 저장소 임대 방식은 지금 규모에 비해 복잡하다.

**응답에서는 문자열 (D0-11):** 지금 시점에 만든 ID는 이미 2^53을 넘는다. JavaScript의 숫자는 2^53까지만 정확해서, 숫자로 내보내면 브라우저와 k6(JavaScript)에서 끝자리가 바뀐다. 응답 DTO의 ID 필드를 `String`으로 선언한다. 전역 직렬화 설정으로 모든 `Long`을 문자열로 바꾸는 방식은 좋아요 수 같은 숫자까지 바뀌어서 쓰지 않는다.

**엔티티 ID 할당 (D0-12):** 애플리케이션 서비스가 엔티티를 만들 때 ID를 넣는다. 저장 전에 ID를 알 수 있어서 이벤트와 Outbox에 쓰기 좋다. 비용이 하나 있다. Spring Data JPA는 ID가 이미 있는 엔티티를 "기존 엔티티"로 보고 `merge`를 하기 때문에 INSERT 전에 SELECT가 한 번 더 나간다. 엔티티가 `Persistable`을 구현해 새 엔티티임을 알려 준다. 공통 상위 클래스는 첫 엔티티가 생기는 1단계에서 만들고, 이 동작은 H-01 실험에서 먼저 확인한다.

**미리 적어 두는 위험:** 요청이 적을 때는 순번이 대부분 0이라 ID의 하위 비트가 고르지 않다. 9단계에서 `ID % 샤드 수`로 나누면 한쪽으로 쏠린다. 샤드 선택에는 ID를 그대로 쓰지 않고 해시를 거친다. 결정은 9단계에서 한다.

**테스트:** 32개 스레드가 10만 개씩 발급해 중복 없음, 한 생성기 안에서 단조 증가, 비트 분해 값 일치, 시계 역행 시 대기와 예외, 순번 초과 시 다음 밀리초로 넘어감, 노드 ID 범위 검증.

---

## 9. 관측 스택과 자원 제한 (D0-13, D0-14)

**Compose 구성**

| 서비스 | 역할 | 호스트 포트 | 비고 |
| --- | --- | --- | --- |
| `mysql` | 주 저장소 | 3310 | CPU 2코어, 메모리 1.5GB 제한 |
| `mysqld-exporter` | MySQL 지표 노출 | 없음 | 전용 계정 사용 |
| `prometheus` | 지표 수집, 알림 규칙 평가 | 9090 | 수집 주기 5초, remote write 수신 켬 |
| `grafana` | 대시보드 | 3000 | 데이터 소스와 대시보드를 파일로 주입 |
| `k6` | 부하 생성 | 없음 | `loadtest` 프로필. 필요할 때만 실행 |

- 앱은 0~3단계 동안 호스트에서 `bootRun`으로 띄운다. Prometheus와 k6는 `host.docker.internal:8081`로 앱에 접근한다. 앱을 컨테이너로 옮기는 것은 4단계다.
- 이미지 태그는 구현 시점의 안정 버전으로 고정한다. `latest`를 쓰지 않는다. 버전이 바뀌면 실험 수치를 비교할 수 없기 때문이다.
- Compose 최상위에 `name: large-scale-board`를 적어 볼륨 이름을 고정한다. 보관·복원 스크립트가 이 이름에 의존한다.

**MySQL 설정 (`infra/mysql/conf.d/board.cnf`)**

| 설정 | 값 | 이유 |
| --- | --- | --- |
| `innodb_buffer_pool_size` | 512M | 데이터가 버퍼 풀보다 훨씬 커야 디스크 읽기 병목이 드러난다 |
| `slow_query_log`, `long_query_time` | ON, 0.1 | 100ms 넘는 쿼리를 기록한다 |
| `innodb_buffer_pool_dump_at_shutdown`, `innodb_buffer_pool_load_at_startup` | OFF | 복원 직후의 버퍼 풀 상태를 항상 같게(비어 있게) 만든다 |
| `innodb_flush_log_at_trx_commit` | 1 (기본값을 명시) | 실험 조건으로 기록하기 위해 |

CPU와 메모리 제한은 Compose의 자원 제한으로 건다. 앱은 호스트에서 돌기 때문에 제한이 없다. 그래서 0~3단계의 병목은 MySQL 쪽에서 먼저 나타나도록 의도한 구성이다.

**exporter 계정:** 초기화 SQL로 `exporter` 계정을 만들고 `PROCESS`, `REPLICATION CLIENT`, `SELECT` 권한과 최대 연결 수 3을 준다. 초기화 SQL은 볼륨이 비어 있을 때만 실행되므로, 기존 볼륨에는 한 번 직접 실행한다.

**앱 설정 변경**

- 의존성 추가: `io.micrometer:micrometer-registry-prometheus` (런타임).
- Actuator 노출에 `prometheus` 추가.
- `management.metrics.distribution.percentiles-histogram.http.server.requests=true`.
- 모든 지표에 `application=board` 태그.
- HikariCP `maximum-pool-size=10`, Tomcat 최대 스레드 200을 **기본값 그대로 명시**한다. 실험 조건으로 기록하고 이후 단계에서 바꾸는 변수가 되기 때문이다.

**백분위를 히스토그램으로 계산하는 이유 (D0-13):** 앱이 직접 계산한 p99는 인스턴스가 여러 대일 때 합칠 수 없다. 버킷별 개수는 더할 수 있어서 Prometheus가 전체의 p99를 계산할 수 있다. 비용은 시계열 수가 늘어나는 것이다.

**대시보드:** JSON 파일로 저장소에 두고 Grafana가 기동할 때 읽게 한다(D0-14). 볼륨을 지워도 같은 대시보드가 다시 뜬다.

| 대시보드 | 패널 |
| --- | --- |
| 애플리케이션 | 초당 요청 수, 5xx 비율, p50/p95/p99, Tomcat 사용 중 스레드와 최대값, HikariCP 사용·유휴·대기 수와 획득 시간, JVM 힙, GC 정지 시간, CPU |
| MySQL | QPS, 연결 수, 실행 중 스레드, 슬로우 쿼리 수, 버퍼 풀 적중률, 디스크에서 읽은 페이지 수, 행 락 대기 |
| k6 | 가상 사용자 수, 요청률, 응답 시간 백분위, 실패율 |

애플리케이션 대시보드는 PromQL을 직접 작성해 만든다. 핵심 쿼리는 다음과 같다.

```text
초당 요청 수   sum(rate(http_server_requests_seconds_count{application="board"}[1m]))
p99           histogram_quantile(0.99, sum by (le) (rate(http_server_requests_seconds_bucket{application="board"}[1m])))
5xx 비율      sum(rate(http_server_requests_seconds_count{status=~"5.."}[1m])) / sum(rate(http_server_requests_seconds_count[1m]))
커넥션 풀     hikaricp_connections_active, hikaricp_connections_pending, hikaricp_connections_max
버퍼 풀 적중률 1 - rate(mysql_global_status_innodb_buffer_pool_reads[1m]) / rate(mysql_global_status_innodb_buffer_pool_read_requests[1m])
```

---

## 10. 부하 테스트 (D0-15)

**기준선 API:** `system.api.PingController`에 두 개를 둔다.

| API | 하는 일 | 재는 것 |
| --- | --- | --- |
| `GET /api/v1/ping` | 고정 응답 | 앱과 네트워크만의 최대 처리량 |
| `GET /api/v1/ping/db` | `SELECT 1` 실행 | 커넥션 풀을 거치는 요청의 최대 처리량 |

두 값의 차이가 "DB를 한 번 다녀오는 비용"이고, 이후 모든 API 성능의 상한이 된다.

**부하 모델:** k6의 도착률 고정 실행기(`constant-arrival-rate`, `ramping-arrival-rate`)를 기본으로 쓴다. 가상 사용자 수 고정 방식은 서버가 느려지면 요청도 덜 보내서 지연이 실제보다 좋게 측정된다. 도착률 고정은 서버 상태와 무관하게 정해진 속도로 보내므로 과부하에서 큐가 쌓이는 모습이 그대로 보인다. 최대 처리량을 찾을 때는 도착률을 계단식으로 올린다.

**표준 측정 절차** (모든 단계 공통)

1. 데이터셋 복원(해당 단계의 버전).
2. 워밍업 1분. 결과에서 제외한다.
3. 측정 3분을 3회 반복하고 중앙값을 쓴다.
4. 실행마다 `testid` 태그를 붙여 Grafana에서 실행을 구분한다.
5. 기록: 데이터셋 버전, 커밋 해시, 도착률, 풀·스레드 설정, 접근 로그 사용 여부.

**결과 전송:** k6의 Prometheus remote write 출력으로 보낸다. 요약 통계는 p50, p95, p99, 평균, 최대를 보낸다. k6 컨테이너도 CPU를 제한한다. 같은 장비에서 부하 생성기가 MySQL의 CPU를 빼앗으면 결과가 흔들리기 때문이다. 로컬 수치는 전후 상대 비교에만 쓴다.

**첫 스크립트(`ping.js`)의 통과 기준:** 실패율 1% 미만, p99 임계값은 첫 측정 후 정한다.

---

## 11. 데이터 생성기와 데이터셋 (D0-16, D0-17)

0단계에는 비즈니스 테이블이 없으므로 **생성기의 틀과 절차**를 만들고, 실험용 테이블로 검증한다. 실제 테이블의 생성 규칙은 그 테이블을 만드는 단계에서 추가한다.

**결정성(같은 시드 → 같은 데이터)**

- 난수는 시드를 받은 `SplittableRandom` 하나에서만 얻는다. 테이블마다 "시드 + 테이블 이름"으로 하위 시드를 만들어, 테이블을 추가해도 기존 테이블의 데이터가 바뀌지 않게 한다.
- 현재 시각을 쓰지 않는다. 생성 시각은 "기준 시각에서 과거 365일" 범위 안에서 난수로 만든다.
- ID는 `board-id`의 비트 구성으로 "생성 시각 + 노드 1023 + 순번"을 조합해 만든다. 실제 Snowflake와 같은 모양이고 시간순 정렬이 유지된다.
- 순서가 정해지지 않은 컬렉션의 순회 순서에 의존하지 않는다.
- **검증:** 작은 규모(1만 건)로 CSV를 두 번 만들어 SHA-256이 같은지 테스트한다.

**분포:** Zipf 분포 추출기를 만든다(누적 분포 배열 + 이진 탐색). 지수는 설정값이다. 게시판별 글 수, 글별 댓글·좋아요·조회 수에 쓰는 것은 2~5단계다.

**적재 경로 (D0-16):** 생성기는 CSV 파일을 만들고, 적재는 `LOAD DATA INFILE`로 한다. CSV가 중간 산출물로 남아서 결정성 검증과 재적재가 쉽다. CSV 폴더를 MySQL 컨테이너의 `secure_file_priv` 경로에 마운트한다. 행은 PK 순서로 쓴다. PK 순서로 넣어야 페이지 분할이 줄어든다.

**규모 조절:** `--scale` 인자로 전체 비율을 줄인다(예: 0.1이면 10분의 1).

**데이터셋 버전**

| 버전 | 내용 | 만드는 단계 |
| --- | --- | --- |
| `ds-v0` | 실험용 테이블 100만 건. 절차 검증용 | 0 |
| `ds-v1-s1` | member 100만 | 1 |
| `ds-v1-s2` | + board, article 1,000만 | 2 |
| `ds-v1-s3` | + comment 3,000만 | 3 |
| `ds-v1-s4` | + article_like 5,000만과 집계 | 4 |

**보관과 복원 (D0-17):** MySQL을 정상 종료한 뒤 데이터 볼륨 전체를 압축한다.

```text
보관: mysql 정지 → 볼륨을 tar.gz로 압축해 data/snapshots/ds-vX.tar.gz → 매니페스트 작성 → mysql 기동
복원: 전체 중지 → 볼륨 삭제 → 빈 볼륨 생성 → 압축 해제 → mysql 기동 → 행 수 확인
```

- 매니페스트(`ds-vX.manifest.md`)에는 시드, 규모, 테이블별 행 수, CSV 체크섬, MySQL 이미지 태그, DDL 파일 해시, 생성 일시, 압축 크기를 적는다.
- 스크립트는 PowerShell(`scripts/snapshot.ps1`, `scripts/restore.ps1`)로 만든다.
- **대안:** mysqldump는 복원 때 모든 행을 다시 INSERT하고 인덱스를 다시 만들기 때문에 수천만 건에서 너무 느리다. XtraBackup은 실행 중 백업이 가능하지만 도구를 하나 더 배워야 한다. 로컬에서는 MySQL을 잠깐 멈춰도 되므로 볼륨 압축이 가장 빠르고 단순하다.
- **실패 지점:** MySQL 버전이 바뀌면 보관본이 맞지 않을 수 있다. 그래서 이미지 태그를 고정하고 매니페스트에 적는다.

---

## 12. 실험 H-01: 100만 건 적재 방식 비교

Issue 제목: `[0단계] [비교 실험] 100만 건 적재 방식 비교 (JPA saveAll, JDBC 배치, LOAD DATA)`

- **가설(H-01):** 배치 설정 없이 JPA로 100만 건을 넣으면 JDBC 배치보다 10배 이상 느리다.
- **대상 테이블:** `exp_load_article`. 게시글과 비슷한 모양(`id` BIGINT PK, `board_id`, `writer_id`, `title`, `content`, `created_at`)이고 보조 인덱스는 없다. DDL은 `db/experiment/`에 직접 작성한다.

| 방식 | 내용 | 확인하려는 것 |
| --- | --- | --- |
| A | JPA `saveAll`, 배치 설정 없음 | 한 건당 왕복 한 번의 비용 |
| A' | A에서 엔티티가 `Persistable`을 구현하지 않음 | ID를 직접 할당하면 INSERT 전에 SELECT가 나가는가 |
| B | JPA `saveAll` + `hibernate.jdbc.batch_size` + `rewriteBatchedStatements=true`, 묶음마다 `flush`와 `clear` | JPA로 낼 수 있는 최선 |
| B' | B에서 ID 전략만 `IDENTITY`로 바꿈 | `IDENTITY`에서는 배치 INSERT가 꺼지는가 |
| C | `JdbcTemplate.batchUpdate` + `rewriteBatchedStatements=true` | 영속성 컨텍스트 비용을 뺀 값 |
| D | CSV + `LOAD DATA INFILE` | 적재 전용 경로의 속도 |

- **한 번에 바꾸는 변수는 하나다.** 묶음 크기는 1,000으로 고정한다.
- **측정값:** 총 소요 시간, 초당 행 수, MySQL CPU, 실제로 나간 SQL 문장 수(일반 쿼리 로그 또는 `performance_schema`로 확인).
- **절차:** 방식마다 테이블을 비우고 3회 측정해 중앙값을 쓴다.
- **중단 조건:** A나 A'이 30분을 넘으면 멈추고 10만 건 결과로 환산한다.
- **결과의 쓰임:** 이후 단계의 생성기 적재 방식을 확정하고, "JPA로 대량 INSERT를 할 때 무엇을 설정해야 하는가"를 정리한다.

---

## 13. 첫 장애 훈련: MySQL 중단

Issue 제목: `[0단계] [장애 훈련] MySQL 중단 시 앱의 동작과 탐지`

k6로 `/ping`과 `/ping/db`에 각각 초당 100건을 보내는 상태에서 세 가지 방식으로 장애를 넣는다. 방식마다 증상이 다르다.

| 주입 | 명령 | 예상 증상 |
| --- | --- | --- |
| 정상 종료 | `docker compose stop mysql` | 연결이 바로 거부된다 |
| 강제 종료 | `docker compose kill mysql` | 진행 중이던 쿼리가 끊긴다 |
| 응답 없음 | `docker compose pause mysql` | 연결은 살아 있는데 응답이 오지 않는다. 타임아웃 설정이 없으면 요청이 계속 매달린다 |

**실험 전 예측**

- `/ping`은 영향을 받지 않는다.
- `/ping/db`는 HikariCP 기본 `connection-timeout`(30초) 동안 기다린 뒤 실패한다. 그동안 Tomcat 스레드가 쌓여 200개에 닿으면 `/ping`까지 느려진다.
- 대시보드에서는 `mysql_up` 0, HikariCP 대기 수 증가, 사용 중 스레드 증가, p99 급증, 5xx 증가 순으로 보인다.

**다섯 단계**

1. **주입:** 위 세 가지를 각각 60초 동안 유지한다.
2. **탐지:** 14절의 알림이 몇 초 만에 켜지는지 잰다. 보이지 않는 증상이 있으면 패널이나 규칙을 추가한다.
3. **영향 범위:** API별 실패율과 지연, DB와 무관한 API까지 번지는지, 복구 후 정상화까지 걸린 시간을 잰다.
4. **완화와 복구:** 처음에는 기본 설정으로 주입해 문제를 본 뒤 아래를 하나씩 적용하고 다시 주입한다.
   - HikariCP `connection-timeout`을 3초로 줄인다.
   - JDBC URL에 `connectTimeout`과 `socketTimeout`을 넣는다(응답 없음 대응).
   - 6절의 503 `DB_UNAVAILABLE` 응답이 실제로 나가는지 확인한다.
5. **재발 방지:** 확정한 타임아웃 값을 설정에 반영하고 런북을 쓴다.

**산출물:** 런북 한 장(증상, 확인할 패널과 쿼리, 조치 순서, 복구 확인 방법). Wiki에 둔다.

---

## 14. 알림 규칙 (D0-18)

`infra/prometheus/rules/board-alerts.yml`에 둔다. 상태는 Prometheus의 Alerts 화면에서 확인한다.

| 이름 | 조건 | 유지 시간 | 등급 |
| --- | --- | --- | --- |
| MySQLDown | `mysql_up == 0` | 15초 | critical |
| AppDown | `up{job="board-app"} == 0` | 15초 | critical |
| HikariPending | `hikaricp_connections_pending > 0` | 30초 | warning |
| HikariTimeout | 최근 1분 동안 커넥션 획득 타임아웃이 1건 이상 | 즉시 | critical |
| HighErrorRate | 5xx 비율 5% 초과 | 1분 | critical |

Alertmanager와 알림 채널은 만들지 않는다. 혼자 쓰는 로컬 환경에서는 알림을 받을 대상이 없고, 배우려는 것은 "어떤 조건을 알림으로 만들 것인가"이기 때문이다. 유지 시간이 짧으면 순간 튐에도 켜지고, 길면 탐지가 늦다. 13절에서 탐지 시간을 재며 조정한다.

---

## 15. CI (D0-19)

`.github/workflows/ci.yml`

- **실행 조건:** `main`과 `phase/**` 브랜치에 푸시할 때, `main`으로 가는 PR.
- **단계:** 체크아웃 → JDK 21(Temurin) → Gradle 설정과 캐시 → `./gradlew test` → 실패하면 테스트 리포트를 아티팩트로 올린다.
- 같은 브랜치의 이전 실행은 취소한다. 권한은 읽기 전용으로 둔다.
- Testcontainers 테스트는 GitHub가 제공하는 Ubuntu 실행 환경의 Docker로 돌린다.
- 부하·장애 테스트는 포함하지 않는다. 배포도 하지 않는다.
- **Windows에서 주의:** `gradlew`에 실행 권한 비트가 없으면 CI에서 실패한다. `git update-index --chmod=+x gradlew`로 한 번 넣는다.

---

## 16. 0단계 테스트 목록

| 종류 | 대상 |
| --- | --- |
| 아키텍처 | R1~R6, 규칙을 어긴 예제에서 실패하는지 |
| 단위 | Snowflake(8절의 테스트), Zipf 추출기의 분포, 생성기 결정성 |
| API (MockMvc) | 검증 실패 400과 `errors`, 없는 경로 404, 예상하지 못한 예외 500에서 내부 메시지 미노출, `X-Request-Id` 왕복과 형식 검증, MDC 정리 |
| 통합 (Testcontainers) | `/ping/db`, `/actuator/prometheus`에 HikariCP 지표가 노출되는지 |

---

## 17. 구현 순서

설계는 한 번에 했지만 구현은 의존 순서대로 한다. 브랜치는 `phase/0-foundation` 하나다.

1. **A. 코드 골격:** Gradle 하위 프로젝트 → `common.error` → `RequestTraceFilter` → `PingController` → ArchUnit 규칙.
2. **B. ID:** `board-id`의 Snowflake와 테스트 → 앱의 빈 등록.
3. **C. 측정 환경:** MySQL 설정과 자원 제한 → exporter → Prometheus → Grafana 대시보드 → k6 → 기준선 측정.
4. **D. 데이터:** 생성기 틀 → 결정성 테스트 → H-01 실험 → 보관·복원 스크립트 → `ds-v0` 복원 리허설.
5. **E. 운영 기초:** 알림 규칙 → 장애 훈련 → 타임아웃 확정 → 런북 → GitHub Actions.

CI만은 A가 끝난 직후에 먼저 붙여도 된다. 이후 커밋이 모두 자동으로 검증된다.

---

## 18. 완료 조건과 산출물

**완료 조건**

- [x] ArchUnit 규칙이 통과하고, 규칙을 어긴 예제에서는 실패한다.
- [x] 오류 응답이 모든 경우에 같은 형식이고 `traceId`로 로그를 찾을 수 있다.
- [x] Snowflake 테스트가 통과한다.
- [x] k6로 `/ping`, `/ping/db`에 부하를 걸어 대시보드에서 TPS, p99, 커넥션 풀을 본다.
- [x] 같은 시드로 만든 CSV의 체크섬이 같다.
- [x] `ds-v0`을 보관하고 복원해 행 수가 일치한다. 절차가 문서로 있다.
- [x] MySQL 중단을 알림으로 탐지하고, 타임아웃을 적용한 뒤 다시 주입해 개선을 확인했다.
- [x] GitHub Actions에서 테스트가 통과한다.

**산출물**

| 종류 | 내용 |
| --- | --- |
| Issue 2건 | H-01 적재 방식 비교, MySQL 중단 장애 훈련 |
| ADR | 패키지 구조와 Gradle 구성, 오류 응답 형식, 추적 ID 방식, Snowflake와 노드 ID, ID 문자열 직렬화, 데이터셋 보관 방식 |
| 아키텍처 스냅샷 | 아래 그림 |
| 용량 계산 | `/ping`과 `/ping/db`의 최대 처리량, 첫 번째 병목 |
| 런북 | MySQL 중단 |
| PR | `[0단계] 기반과 측정 환경` |

```mermaid
flowchart LR
    k6[k6] -->|HTTP| app[Spring Boot 앱<br/>호스트 8081]
    app -->|JDBC, HikariCP 10| mysql[(MySQL 8.4<br/>2코어, 버퍼 풀 512MB)]
    exporter[mysqld-exporter] --> mysql
    prom[Prometheus] -->|5초마다 수집| app
    prom --> exporter
    k6 -->|remote write| prom
    grafana[Grafana] --> prom
    datagen[datagen] -->|CSV, LOAD DATA| mysql
```

---

## 19. 구현할 때 확인할 것

버전에 따라 달라질 수 있어 구현 시점에 공식 문서로 확인한다. **확인 결과(2026-11-12)는 아래 표에 있다.**

- Spring Boot 4.1의 스타터 이름(테스트 스타터 포함)과 ArchUnit 최신 버전.
- Tomcat 스레드 지표를 노출하는 설정 이름(`server.tomcat.mbeanregistry.enabled`).
- MySQL 8.4 공식 이미지의 `secure_file_priv` 경로와 `innodb_flush_method` 기본값(`SHOW VARIABLES`로 확인).
- mysqld-exporter의 접속 정보 전달 방식(설정 파일과 실행 인자).
- k6의 Prometheus remote write 출력 옵션 이름과 Prometheus 쪽 수신 플래그.
- Prometheus, Grafana, k6, mysqld-exporter 이미지의 고정할 태그.

| 항목 | 확인 결과 |
| --- | --- |
| 스타터·테스트 | Spring Boot 4.1.0. `WebMvcTest`·`AutoConfigureMockMvc`는 `org.springframework.boot.webmvc.test.autoconfigure`. `FilterRegistrationBean`은 `org.springframework.boot.web.servlet`. 테스트에서 지표 내보내기를 켜는 `@AutoConfigureMetrics`는 `org.springframework.boot.micrometer.metrics.test.autoconfigure`(`spring-boot-starter-actuator-test`에 포함) |
| ArchUnit | 1.5.1 (코어만 사용) |
| Tomcat 스레드 지표 | `server.tomcat.mbeanregistry.enabled=true` |
| MySQL 8.4.11 | `secure_file_priv` = `/var/lib/mysql-files/`, `innodb_flush_method` = `O_DIRECT`, 바이너리 로그 기본 켜짐(`sync_binlog=1`) |
| mysqld-exporter | v0.21.0. `--mysqld.address`, `--mysqld.username` 인자 + 환경 변수 `MYSQLD_EXPORTER_PASSWORD` |
| k6 remote write | k6 2.3.0. `K6_OUT=experimental-prometheus-rw`, `K6_PROMETHEUS_RW_SERVER_URL`, `K6_PROMETHEUS_RW_TREND_STATS`. 시간 지표는 초 단위. Prometheus는 `--web.enable-remote-write-receiver` |
| 이미지 태그 | Prometheus v3.15.1, Grafana 13.3.0, k6 2.3.0, mysqld-exporter v0.21.0, alpine 3.24.3(보관·복원 보조) |

---

## 20. 이후 단계로 넘기는 것

| 항목 | 단계 |
| --- | --- |
| 엔티티 공통 상위 클래스(`Persistable`), 필터 예외의 오류 형식 통일, `memberId`를 MDC에 추가 | 1 |
| `ddl-auto=validate`와 직접 작성한 DDL로 전환, Toxiproxy | 2 |
| 앱 컨테이너화와 자원 제한, 노드 ID 분리, JSON 로그 | 4 |
| 비동기 구간의 추적 ID 전달, Micrometer Tracing 재검토 | 5~6 |
| 샤드 선택 시 ID 하위 비트 쏠림 대응 | 9 |
| 앱의 시간대 처리(JVM UTC 고정 또는 `Instant`), 응답 DTO의 ID 문자열화 | 1 |
| 드라이버 부수 왕복(`SET autocommit`, `SELECT @@session.transaction_read_only`) 줄이기 | 1~2 |
| 커넥션 획득 1초의 비용(풀 고갈 훈련), 서킷 브레이커 검토 | 2, 6 |

---

## 21. 구현 결과와 설계 변경 (2026-11-12)

구현하면서 설계와 달라진 점과, 설계에 없던 것을 모았다.

| 절 | 설계 | 구현 | 이유 |
| --- | --- | --- | --- |
| 9 MySQL 설정 | `infra/mysql/conf.d`를 마운트 | 기동할 때 컨테이너 안으로 복사해 권한 644로 둔다(엔트리포인트 감쌈) | Windows에서 마운트한 파일은 권한 777로 보여 MySQL이 "World-writable config file … is ignored"로 무시했다(버퍼 풀이 128MB로 떠 있었다). Compose `configs`의 `mode`도 적용되지 않았다 |
| 9 앱 지표 | 요청 포트에서 수집 | **관리 포트 8082 분리** | 장애 훈련에서 요청 스레드가 고갈되자 지표 수집도 끊겼다([ADR-007](ADR-007-DB-Timeouts-and-Management-Port)) |
| 11 생성 기간 | 기준 시각에서 과거 365일 | 기준 시각 2026-11-01에서 과거 **300일** | Snowflake 기준 시각(2026-01-01) 이전은 ID로 표현할 수 없다. 범위를 넘으면 생성기가 시작부터 오류를 낸다 |
| 11 결정성 | 같은 시드 → 같은 데이터 | **같은 시드 + 같은 행 수** → 같은 데이터 | 행 수가 생성 시각의 평균 간격을 정한다. 매니페스트에 행 수를 함께 적는다 |
| 11 적재 | CSV 폴더를 `secure_file_priv`에 마운트 | 읽기·쓰기로 마운트, `board` 계정에 `FILE` 권한 | 읽기 전용이면 MySQL 엔트리포인트가 폴더 소유자를 바꾸다 실패해 기동하지 못한다. 서버 쪽 `LOAD DATA INFILE`은 `FILE` 권한이 필요하다 |
| 11 보관 | 볼륨을 그대로 압축 | 보관 전에 바이너리 로그 정리 | 실험 반복으로 로그가 7.8GB 쌓여 볼륨이 8.8GB였다(데이터 0.8GB). 정리 후 보관본 201MB |
| 12 H-01 | 100만 건 x 6방식 | 느린 방식(A, A', B')은 10만 건으로 재고 환산 | 설계의 중단 조건(30분). A'는 100만 건이면 약 39분 |
| 12 시간대 | (언급 없음) | datagen JVM 기본 시간대를 UTC로 고정 | `hibernate.jdbc.time_zone=UTC`가 `LocalDateTime`을 KST로 보고 바꿔 JPA로 넣은 값만 9시간 밀렸다. **앱도 같은 설정이라 1단계에서 정한다** |
| 13 타임아웃 | HikariCP 3초 + JDBC 연결·소켓 타임아웃 | **획득 1초**, 검증 0.75초, 연결 3초, 소켓 10초 | 초당 100건 x 3초 = 300 > Tomcat 200이라 3초로도 DB와 무관한 API까지 멈췄다(리틀의 법칙) |
| 14 알림 | 5개 규칙 | 같음. 단 지표 수집을 관리 포트로 옮긴 뒤에야 HikariTimeout이 동작했다 | 탐지 순서: HikariTimeout 5~8초 → MySQLDown 20~23초 → HikariPending 33~35초 → HighErrorRate 70~73초 |
| 15 CI | 테스트만 | 같음. 첫 실행 85초 성공(Testcontainers 포함) | `gradlew`는 이미 실행 권한이 있었다 |

**설계에 없던 산출물:** `scripts/h01.ps1`(H-01 반복 실행과 SQL 문장 수 측정), `scripts/drill-mysql.ps1`(장애 주입과 시각 기록), `loadtest/scenarios/drill-mysql.js`.

**측정 도구에서 배운 규칙**([0단계 용량 계산](Step-0-Capacity) 6절): 주 지표는 서버 히스토그램이고 k6 p99는 보조다. k6 한도는 초당 약 6,500건이다. 1ms 미만은 히스토그램과 HikariCP 사용 시간 지표로 구분되지 않는다. Git Bash에서 k6를 실행하면 `MSYS_NO_PATHCONV=1`이 필요하다.

---

[← Home](Home) · [로드맵](Roadmap) · [0~5단계](Steps-0-to-5) · [Project Design Baseline](Project-Design-Baseline)
