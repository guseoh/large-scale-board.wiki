# ADR-002: 오류 응답은 ProblemDetail + code, traceId, errors

> 상태: 채택 · 2026-11-12 · 0단계 · 관련 결정: D0-04, D0-05, D0-06 ([0단계 설계](Step-0-Design) 6절)

## 배경

클라이언트와 테스트는 오류 종류에 따라 분기해야 하고, 운영자는 응답 하나에서 해당 요청의 로그를 찾아야 한다. Spring MVC가 던지는 기본 예외(검증 실패, 없는 경로, 지원하지 않는 메서드 등)까지 같은 형식이어야 한다.

## 검토한 대안

| 대안 | 비용 |
| --- | --- |
| 자체 응답 봉투 `{ success, data, error }` | 성공 여부를 HTTP 상태와 본문이 이중으로 말한다. Spring 기본 예외를 모두 직접 봉투로 바꿔야 한다 |
| 전역 오류 코드 enum 하나 | 모든 도메인이 한 파일을 고친다. 서비스 분리 때 걸림돌 |

## 선택과 근거

- RFC 9457 ProblemDetail(`application/problem+json`)에 `code`, `traceId`, `errors`를 더한다. 성공 응답에는 봉투를 두지 않는다.
- `GlobalExceptionHandler`가 `ResponseEntityExceptionHandler`를 상속해 Spring 기본 예외 약 20종을 같은 형식으로 바꾼다.
- `ErrorCode` 인터페이스는 `common`, 구현 enum은 도메인마다 둔다(`도메인_사유` 이름).
- **DB 커넥션 획득 실패는 500이 아니라 503 `DB_UNAVAILABLE`.** 앱 버그와 의존 구성 요소 장애를 지표에서 가른다. MySQL 중단 훈련에서 실제로 503으로 구분되는 것을 확인했다.
- 500·503 응답의 `detail`에는 내부 예외 메시지(SQL, 클래스 이름)를 넣지 않는다.

## 새로 생긴 비용과 실패 지점

- 서블릿 필터에서 난 예외(1단계 인증 실패)는 이 핸들러를 거치지 않는다. 같은 형식으로 맞추는 작업이 1단계에 남아 있다.
- 목록에 없는 4xx(406, 415 등)의 `code`는 `INVALID_INPUT`으로 묶인다(HTTP 상태는 그대로).

## 되돌릴 조건

- 외부 클라이언트가 다른 오류 형식을 요구하거나, 11단계 서비스 분리에서 서비스 간 오류 전파 형식이 따로 필요해지면 다시 정한다.

---

[← 아키텍처 진화 기록](Architecture-Evolution) · [Decisions](Decisions)
