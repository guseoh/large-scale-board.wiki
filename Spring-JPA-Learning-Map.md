# Spring·JPA 학습 배치

> 기준일: 2026-11-11 · 출처: 학습 설계서(확정본)

Spring은 따로 선행하지 않고, 각 주제가 실제 문제로 나타나는 단계에서 구현과 실험으로 다룬다.

| 주제 | 다루는 내용 | 단계 |
| --- | --- | --- |
| Spring Security 구조 | SecurityFilterChain, 필터 순서, 인증 객체와 SecurityContext | 1 |
| JWT 인증 | Access·Refresh 토큰, 재발급과 회전, 탈취 재사용 탐지, 서명 방식 | 1 |
| OAuth2 소셜 로그인 (선택) | OAuth2 Client, 인가 코드 흐름, 소셜 계정과 자체 회원 연결, 자체 JWT 발급 | 1 |
| 인가 | 역할(USER, ADMIN), 작성자 본인 검사, 메서드 수준 인가 | 1, 2, 8 |
| 비밀번호 해싱 | BCrypt 강도와 로그인 처리량의 관계 | 1 |
| 다중 인스턴스 인증 | 무상태 토큰 검증, 로그아웃 토큰 차단 목록(Redis) | 4, 5 |
| 요청 처리 경로 | Tomcat 스레드, HikariCP, 타임아웃 설정, 가상 스레드 | 2 |
| 로깅과 추적 | 구조화 로그(JSON), 요청 추적 ID(MDC), 예외 처리와 오류 응답 표준 | 0 |
| JPA 식별자와 저장 | 직접 할당 ID에서 `save()`가 SELECT를 날리는 문제, `Persistable`, IDENTITY와 배치 INSERT | 0, 2 |
| JPA 조회 | N+1, fetch join과 페이징 충돌, batch size, DTO 프로젝션, OSIV, 네이티브 쿼리 | 2, 3 |
| QueryDSL | 동적 검색 조건, 타입 안전한 쿼리, 프로젝션, JPQL과 네이티브 쿼리와의 선택 기준 | 2 |
| JPA 변경과 삭제 | 변경 감지, 벌크 UPDATE·DELETE와 영속성 컨텍스트 불일치, cascade 삭제의 쿼리 수 | 3, 4 |
| 트랜잭션과 락 | [트랜잭션 실험 트랙](Transaction-Experiments) 참고 | 1~9 |
| Spring Data Redis | 직렬화, Lua 스크립트, `@Scheduled`의 다중 인스턴스 중복 실행 | 5 |
| 이벤트와 트랜잭션 | `@TransactionalEventListener`, `@Async`, Spring Kafka 수동 커밋 | 6 |
| 캐시 | Spring Cache 추상화의 한계, AOP 기반 커스텀 캐시 | 7 |
| 대량 적재와 배치 | JPA의 한계와 JdbcTemplate 배치, 파티션 테이블, Spring Batch(청크 처리, 재시작, 스킵·재시도) | 8 |
| 데이터소스 라우팅 | `AbstractRoutingDataSource`, 읽기 전용 트랜잭션 분기, 샤드 라우팅 | 9 |
| 운영 | 그레이스풀 셔다운, Flyway와 무중단 스키마 변경 | 10 |
| 서비스 간 통신 (선택) | RestClient, Resilience4j, Micrometer Tracing | 11 |


---

[← Home](Home) · [로드맵](Roadmap) · [Project Design Baseline](Project-Design-Baseline)
