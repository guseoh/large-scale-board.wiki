# 단계별 상세: 0~5단계 (취업 핵심 구간)

> 기준일: 2026-11-11 · 출처: 학습 설계서(확정본)

## 0단계. 기반과 측정 환경

> 상세 설계: [0단계 설계](Step-0-Design)
> 상태: **구현 완료 (2026-11-12)** · 결과: [아키텍처 진화 기록](Architecture-Evolution#0단계-기반과-측정-환경-2026-11-12-완료) · 실험: [#2](https://github.com/guseoh/large-scale-board/issues/2), [#3](https://github.com/guseoh/large-scale-board/issues/3)

- **구현:** [Project Design Baseline](Project-Design-Baseline)(Actor, Use Case, 비즈니스 규칙, 도메인 맵, 초기 ERD, API 후보). 경량 DDD 패키지 골격과 ArchUnit 규칙. Snowflake ID 생성기. Compose에 Prometheus, Grafana, mysqld-exporter, k6 추가. 데이터 생성기 모듈. 구조화 로그(JSON)와 요청 추적 ID(MDC), 공통 예외 처리. GitHub Actions로 테스트 자동 실행(배포 없음).
- **설계 결정과 대안:** 패키지 구조(도메인별 대 계층별). ID 생성(Snowflake 대 AUTO_INCREMENT 대 UUID). 스키마 관리(직접 DDL 대 ddl-auto 대 Flyway).
- **Spring·JPA:** Actuator와 Micrometer 지표 노출. JPA 배치 INSERT 설정(`jdbc.batch_size`, `rewriteBatchedStatements`).
- **실험:** 100만 건 적재를 JPA `saveAll`, JDBC 배치, `LOAD DATA INFILE`로 비교. IDENTITY 전략에서 배치 INSERT가 꺼지는 것 확인.
- **장애 훈련:** MySQL 컨테이너를 내렸을 때 앱의 동작과 대시보드에 보이는 신호 확인. 첫 알림 규칙(DB 연결 실패) 작성.
- **완료 조건:** 빈 API 하나에 k6 부하를 걸어 대시보드에서 TPS, p99, 커넥션 풀을 볼 수 있다. 데이터셋 복원 절차가 문서화돼 있다.

## 1단계. 회원과 인증

- **구현:** 가입, 로그인, 토큰 재발급, 로그아웃. SecurityFilterChain과 JWT 검증 필터. Access 토큰(15분)과 Refresh 토큰(14일, 재발급 때마다 교체). 역할 USER, ADMIN. 선택 과제: OAuth2 소셜 로그인(카카오 또는 구글)과 자체 JWT 발급 연결.
- **설계 결정과 대안:** 세션 대 JWT. Refresh 토큰 저장 위치(MySQL에 해시로 저장, 5단계에서 Redis로 이전). 서명 방식(HS256 대 RS256). BCrypt 대 Argon2. 이메일 중복 검사(선조회 대 UNIQUE 제약 예외 처리).
- **Spring·JPA:** 필터 체인 동작 순서, SecurityContext, 인증 실패·인가 실패 처리. 엔티티 기본 매핑, `readOnly` 트랜잭션.
- **실험:** BCrypt 강도 10, 12, 14에서 로그인 TPS와 CPU 사용률 비교. `email` 인덱스 유무에 따른 로그인 조회 시간(회원 100만 건). 선조회 방식에서 동시 가입 시 중복이 생기는 것 재현.
- **장애 훈련:** 로그인 요청 폭주가 Tomcat 스레드를 점유해 다른 API까지 느려지는 현상 재현. 탈취된 Refresh 토큰의 재사용 탐지와 해당 회원 토큰 전체 폐기.
- **완료 조건:** 인증이 필요한 API를 k6에서 토큰과 함께 호출할 수 있다. 로그인 부하가 다른 API에 미치는 영향을 수치로 설명할 수 있다.

## 2단계. 게시글

- **구현:** 게시글 CRUD(작성자만 수정·삭제). 페이지 번호 목록, 게시글 수 조회, 무한 스크롤 목록. 제목·본문·작성자 조건 검색(QueryDSL 동적 쿼리). DDL 직접 작성으로 전환.
- **설계 결정과 대안:** 샤드 키 `board_id`. 목록 인덱스 `(board_id, article_id DESC)`. 페이지 번호 방식은 커버링 인덱스 서브쿼리로 ID를 먼저 찾고 본문을 조인한다. 게시글 수는 전체 COUNT 대신 "이동 가능한 페이지까지만" 세는 제한 COUNT를 쓴다. 무한 스크롤은 마지막 `article_id` 기준 커서를 쓴다.
- **Spring·JPA:** 직접 할당 ID에서 `save()`가 SELECT를 먼저 날리는 문제와 `Persistable` 해결. 작성자 조회의 N+1, DTO 프로젝션, OSIV 끄기. 서브쿼리 조인을 위한 네이티브 쿼리. HikariCP와 쿼리 타임아웃 설정.
- **실험:** 인덱스 없음 → 단일 인덱스 → 복합 인덱스 → 커버링 인덱스 순서로 `EXPLAIN ANALYZE` 비교. OFFSET 깊이(1, 1천, 10만, 100만 페이지)별 응답 시간. 전체 COUNT 대 제한 COUNT. PK 전략 4종(AUTO_INCREMENT, UUID v4, UUID v7, Snowflake)의 INSERT 속도와 인덱스 크기. 1,000만 건 테이블에 인덱스를 추가하는 Online DDL의 소요 시간과 쓰기 영향. 검색에서 앞부분 와일드카드 LIKE의 한계와 FULLTEXT(ngram) 인덱스 비교. Tomcat 스레드 수와 가상 스레드 적용 전후의 처리량.
- **장애 훈련:** 느린 목록 쿼리 하나가 커넥션 풀을 고갈시켜 전체 API가 멈추는 현상. 탐지 신호는 HikariCP 대기 수다. 완화는 쿼리 타임아웃, 풀 대기 타임아웃, 실행 중인 쿼리 강제 종료 순서로 확인한다.
- **완료 조건:** 1,000만 건에서 목록 API p99가 목표 안에 들어온다. 인덱스 설계 근거를 ADR로 남겼다.

## 3단계. 댓글

- **구현:** 최대 2단계 댓글(`parent_comment_id`), 무한 단계 댓글(경로 열거 방식 `path`). 하위 댓글이 있으면 논리 삭제, 없으면 물리 삭제 후 상위의 삭제 표시 댓글까지 연쇄 정리.
- **설계 결정과 대안:** 인접 리스트, 경로 열거, Closure Table 세 모델. 경로 열거는 단계당 5자리 문자열을 이어 붙이고 `(article_id, path)` 인덱스로 정렬된 목록을 한 번에 읽는다. `path` 컬럼의 콜레이션은 대소문자를 구분하는 `utf8mb4_bin`으로 둔다.
- **Spring·JPA:** 자기 참조 연관관계 매핑과 ID 참조의 비교. cascade 삭제가 만드는 쿼리 수와 벌크 DELETE. 벌크 연산 뒤 영속성 컨텍스트 불일치.
- **실험:** 세 모델의 삽입 비용, 목록 조회 비용, 저장 공간 비교. 댓글 100만 건이 몰린 인기 글에서의 목록 조회. 깊이 20 이상 트리에서 모델별 조회.
- **장애 훈련:** 같은 부모 아래 동시 작성 시 `path` 충돌. UNIQUE 제약과 재시도로 해결하고 재시도 횟수를 측정한다.
- **완료 조건:** 모델별 읽기·쓰기 비용 표가 있고, 어떤 조건에서 어떤 모델을 고를지 설명할 수 있다.

## 4단계. 좋아요

- **구현:** 좋아요와 취소. `article_like`에 UNIQUE(article_id, member_id). 좋아요 수는 `article_like_count` 테이블에 따로 둔다. Nginx와 앱 2대 구성.
- **설계 결정과 대안:** 좋아요 수 증가 방식 네 가지. `UPDATE ... SET count = count + 1`(원자적 갱신), 낙관적 락(`@Version`), 비관적 락(`SELECT ... FOR UPDATE`), Redis 분산 락. 좋아요 수를 게시글 테이블에 두지 않는 이유는 게시글 수정과 락이 겹치지 않게 하기 위해서다.
- **Spring·JPA:** 변경 감지로 인한 Lost Update 재현. 트랜잭션 전파와 격리 수준, flush 시점. `@Version`과 재시도, `@Lock`. `@Modifying` 쿼리와 1차 캐시.
- **실험:** 네 방식의 TPS, p99, 락 대기 시간, 재시도 횟수 비교. 글 하나에 몰리는 경우와 여러 글에 분산되는 경우를 나눠 측정.
- **장애 훈련:** 더블 클릭 같은 중복 요청의 멱등 처리. 락 획득 순서를 뒤집어 데드락을 유발하고 `SHOW ENGINE INNODB STATUS`로 분석. `synchronized` 같은 로컬 락이 인스턴스 2대에서 깨지는 현상. JWT 무상태 검증이 2대에서 그대로 동작하는지 확인.
- **완료 조건:** 동시 요청 1만 건 뒤 좋아요 수와 실제 행 수가 일치한다. 방식별 선택 기준을 ADR로 남겼다.

## 5단계. 조회수

- **구현:** 조회 시 조회수 증가. 처음에는 MySQL UPDATE로 구현해 병목을 만든 뒤 Redis INCR과 주기적 Write-back으로 바꾼다. 회원당 10분에 1회만 집계하는 어뷰징 방지. Refresh 토큰과 로그아웃 토큰 차단 목록을 Redis로 이전.
- **설계 결정과 대안:** 저장 위치(MySQL 대 Redis 대 둘 다). Write-back 기준(건수 기준 대 시간 기준). 어뷰징 방지 락(`SET NX`와 TTL). Redis 영속화(RDB, AOF)와 유실 허용 범위.
- **Spring·JPA:** Spring Data Redis와 직렬화. 조회수 저장소를 인터페이스로 분리해 구현 교체. `@Scheduled` 작업이 2대에서 중복 실행되는 문제와 분산 락.
- **실험:** MySQL UPDATE 대 Redis INCR의 TPS와 p99. 인기 글 하나에 조회가 몰릴 때의 행 락 경합. Write-back 주기별 DB 부하와 유실 가능 건수.
- **장애 훈련:** Redis 중단 시 유실 건수 측정과 대체 동작 결정(조회 API는 성공시키고 집계만 포기). Toxiproxy로 Redis 응답을 지연시켜 타임아웃 미설정 시 스레드가 고갈되는 현상. 스케줄러 중복 실행으로 조회수가 두 번 반영되는 현상.
- **완료 조건:** Redis 장애 시 유실 범위를 수치로 말할 수 있고, 런북이 있다.


---

[← Home](Home) · [로드맵](Roadmap) · [Project Design Baseline](Project-Design-Baseline)
