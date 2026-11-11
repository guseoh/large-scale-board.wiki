# ADR-003: 요청 추적 ID는 직접 만든 필터와 MDC로

> 상태: 채택 · 2026-11-12 · 0단계 · 관련 결정: D0-07, D0-08 ([0단계 설계](Step-0-Design) 7절)

## 배경

오류 응답의 `traceId`로 그 요청의 모든 로그를 찾을 수 있어야 한다. 0~5단계는 프로세스 하나다.

## 검토한 대안

| 대안 | 비용 |
| --- | --- |
| Micrometer Tracing(+ 분산 트레이싱) | 프로세스가 하나인 지금은 과하다. MDC와 스레드 로컬이 어떻게 동작하는지 직접 배우는 기회를 놓친다 |
| 항상 JSON 로그, Logstash 인코더 | 로그 수집기가 없는 0~3단계에는 사람이 읽기 어렵기만 하다 |

## 선택과 근거

- `RequestTraceFilter`를 가장 먼저 실행되도록 등록한다(`FilterRegistrationBean`, 최우선 순서).
- 요청 헤더 `X-Request-Id`가 형식(영문·숫자·하이픈 8~64자)에 맞으면 그대로 쓰고, 아니면 32자리 16진수를 새로 만든다. 외부 값을 검증하는 이유는 로그 위조 방지다.
- MDC `traceId`에 넣고 응답 헤더로 돌려준다. `finally`에서 MDC를 지운다(Tomcat 스레드 재사용).
- 같은 필터가 접근 로그 한 줄을 남긴다. `board.logging.access-enabled`로 끌 수 있다(부하 실험에서 끄고 기록).
- 로그는 기본 텍스트, `json-log` 프로필에서 ECS JSON(Spring Boot 내장 구조화 로그).

## 새로 생긴 비용과 실패 지점

- MDC는 스레드에 묶여서 `@Async`나 별도 스레드 풀로 넘어가면 사라진다. 비동기 처리가 처음 등장하는 단계에서 `TaskDecorator`로 넘긴다.
- 프로세스 경계를 넘으면(6단계 Kafka, 11단계) 전파 방법이 따로 필요하다.

## 되돌릴 조건

- 요청이 프로세스 경계를 넘는 6단계 또는 11단계에서 Micrometer Tracing으로 바꿀지 다시 판단한다. 32자리 16진수는 W3C trace-id와 길이가 같아 형식은 유지할 수 있다.

---

[← 아키텍처 진화 기록](Architecture-Evolution) · [Decisions](Decisions)
