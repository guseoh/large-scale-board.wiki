# 테스트 전략

> 기준일: 2026-11-11 · 출처: 학습 설계서(확정본)

모든 단계의 완료 조건에 테스트를 포함한다. 테스트는 기능 검증뿐 아니라 실험에서 찾은 문제를 다시 재현하는 도구로 쓴다.

| 종류 | 대상 | 도구 |
| --- | --- | --- |
| 도메인 단위 테스트 | 엔티티 메서드, 비즈니스 규칙 | JUnit 5, AssertJ |
| 애플리케이션 테스트 | 유스케이스 서비스, 외부 의존성 대체 | Mockito, 테스트 대역 |
| 통합 테스트 | 리포지토리 쿼리, 트랜잭션 경계, 실제 MySQL·Redis·Kafka | Testcontainers |
| API 테스트 | 인증·인가, 요청 검증, 오류 응답 | MockMvc, Spring Security Test |
| 동시성 테스트 | 락 전략, 중복 요청, 데드락 재현 | ExecutorService, CountDownLatch |
| 아키텍처 테스트 | 도메인 간 의존 금지 | ArchUnit |
| 부하·장애 테스트 | 성능 수치, 장애 시나리오 | k6, Toxiproxy |

- 실험에서 재현한 문제(Lost Update, 중복 가입 등)는 실패하는 테스트로 먼저 고정한 뒤 고친다.
- Testcontainers 컨테이너는 테스트 간에 재사용해 실행 시간을 줄인다.
- GitHub Actions에서 부하·장애 테스트를 제외한 테스트를 푸시마다 실행한다. 배포는 하지 않는다.
- 커버리지 수치 목표는 두지 않는다.


---

[← Home](Home) · [로드맵](Roadmap) · [Project Design Baseline](Project-Design-Baseline)
