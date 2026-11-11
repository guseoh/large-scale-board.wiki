# 트랜잭션 실험 트랙

> 기준일: 2026-11-11 · 출처: 학습 설계서(확정본)

트랜잭션은 4단계에 몰지 않고, 문제가 생기는 단계마다 실험한다. 모든 실험은 MySQL 8.4 InnoDB의 기본 격리 수준인 REPEATABLE READ에서 시작하고, 재현 결과는 실패하는 테스트로 고정한다.

| 실험 | 확인할 것 | 단계 |
| --- | --- | --- |
| 쓰기 지연과 flush | flush 시점, IDENTITY 전략에서 쓰기 지연이 꺼지는 현상 | 0 |
| 프록시와 self-invocation | 같은 클래스 내부 호출과 private 메서드에서 `@Transactional`이 적용되지 않는 현상 | 1 |
| 롤백 규칙 | 체크 예외는 기본적으로 롤백되지 않는 규칙, `rollbackFor`, 예외를 잡아 삼켰을 때의 `UnexpectedRollbackException` | 1 |
| 격리 수준별 이상 현상 | 두 세션으로 Dirty Read, Non-repeatable Read, Phantom Read 재현. READ COMMITTED와 REPEATABLE READ의 차이, MVCC 스냅샷이 만들어지는 시점 | 2 |
| `readOnly`의 효과 | flush 생략과 스냅샷 미보관에 따른 메모리·속도 차이, 읽기 전용 커넥션 | 2, 9 |
| 잠금 읽기와 일반 읽기 | 같은 트랜잭션에서 `SELECT`와 `SELECT ... FOR UPDATE`의 결과가 다른 현상 | 4 |
| 갭 락과 넥스트 키 락 | 범위 조건 잠금이 INSERT를 막는 현상, 인덱스 없는 조건의 UPDATE가 테이블 대부분을 잠그는 현상 | 4 |
| 데드락 | 잠금 순서 역전, 갭 락 데드락, `SHOW ENGINE INNODB STATUS` 분석, 재시도 설계 | 4 |
| 전파 속성 | `REQUIRES_NEW`가 커넥션을 하나 더 쓰는 것, 커넥션 풀보다 동시 요청이 많을 때 생기는 풀 교착 | 4 |
| 낙관적 락 재시도 | 재시도를 트랜잭션 안에서 하면 실패하는 이유, 충돌률에 따른 처리량 | 4 |
| 긴 트랜잭션 | 트랜잭션 안의 외부 호출이 커넥션을 붙잡는 현상, undo 로그(history list length) 증가와 조회 성능 저하 | 5 |
| 커밋 시점과 부수 효과 | 커밋 전 이벤트 발행·캐시 삭제가 만드는 불일치, `AFTER_COMMIT`, `@Async`와 트랜잭션 경계 | 6, 7 |
| DB와 메시지의 원자성 | DB와 Kafka를 하나의 트랜잭션으로 묶을 수 없는 문제, Outbox, 멱등성 | 6 |
| 배치와 트랜잭션 크기 | 청크 크기별 처리량과 락 점유 시간, 중간 실패 후 재시작 | 8 |
| 샤드를 넘는 쓰기 | 두 샤드에 걸친 쓰기의 부분 실패와 복구 | 9 |
| 서비스를 넘는 트랜잭션 | Saga와 보상 트랜잭션 | 11(선택) |


---

[← Home](Home) · [로드맵](Roadmap) · [Project Design Baseline](Project-Design-Baseline)
