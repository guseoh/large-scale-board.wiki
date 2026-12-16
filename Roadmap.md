# 통합 강의 로드맵 V2

> 2026-12-16 개편 · [PR #11](https://github.com/guseoh/large-scale-board/pull/11) 검토 중
>
> 강의 순서의 정본은 [LEARNING_ROADMAP.md](https://github.com/guseoh/large-scale-board/blob/5452b07df9c6a44b3456e289b7a394ace91d9d01/docs/LEARNING_ROADMAP.md)이며 기존 Phase 0–13의 실험과 완료 기준은 [ROADMAP.md](https://github.com/guseoh/large-scale-board/blob/5452b07df9c6a44b3456e289b7a394ace91d9d01/docs/ROADMAP.md)에 유지한다. 아래는 탐색용 요약이다.

| Part | Chapter | 학습 주제 |
| --- | --- | --- |
| 실행 가능한 게시판 | C01 | 기반 환경·Lombok |
| | C02 | 게시글 API |
| | C03 | 회원·인증·인가 |
| | C04 | 대용량 목록·SQL·ID |
| | C05 | 계층형 댓글 |
| 트래픽과 데이터 처리 | C06 | 좋아요·동시성 |
| | C07 | 조회수·쓰기 트래픽 |
| | C08 | 이벤트·Kafka·Outbox |
| | C09 | 인기글·랭킹 |
| | C10 | CQRS·캐시·읽기 최적화 |
| 백엔드 확장과 통합 검증 | C11 | Spring Batch |
| | C12 | 검색·OpenSearch |
| | C13 | 분산 데이터베이스 |
| | C14 | 성능 분석·튜닝 |
| | C15 | 통합 검증·장애 대응 |
| 분산 시스템과 운영 | C16 | Modular Monolith·MSA |
| | C17 | 원격 통신·분산 정합성·수평 확장 |
| | C18 | 분산 관측·배포·운영 |

- **현재 다음 수업:** C01-S01 — 현재 기준점 확인과 Lombok 전환. 실제 진도는 [학습 진행표](https://github.com/guseoh/large-scale-board/blob/5452b07df9c6a44b3456e289b7a394ace91d9d01/docs/LEARNING_PROGRESS.md) 및 최신 main에서 확인한다.
- 상세 77 Slice와 Chapter 완료 기준은 [강의 로드맵](https://github.com/guseoh/large-scale-board/blob/5452b07df9c6a44b3456e289b7a394ace91d9d01/docs/LEARNING_ROADMAP.md)을 따른다.
- [강의 진행 지침](https://github.com/guseoh/large-scale-board/blob/5452b07df9c6a44b3456e289b7a394ace91d9d01/docs/PROJECT_HANDOFF.md) · [Wiki Home](https://github.com/guseoh/large-scale-board/wiki)

## 이전 0–11단계 계획 (보존)

[0–5단계 상세](Steps-0-to-5) · [6–11단계 상세](Steps-6-to-11) · [이전 Roadmap 수정 이력](https://github.com/guseoh/large-scale-board/wiki/Roadmap/_history)

<details>
<summary>이전 Roadmap 원문 펼치기 (2026-11-19 기준, 현재 진도 아님)</summary>

# 전체 로드맵 (0~11단계)

> 기준일: 2026-11-11 · 출처: 학습 설계서(확정본)

이 페이지가 **로드맵의 정본**이다. README의 로드맵은 이 페이지에 맞춰 동기화한다. 단계별 상세는 [0~5단계](Steps-0-to-5), [6~11단계](Steps-6-to-11)에 있다.

전체는 0~11단계다. 0~7단계는 인프런 강의 공개 목차의 주제 순서를 따르고, 1단계(인증)와 8~11단계는 확장이며, 11단계는 선택이다.

| 단계 | 주제 | 구간 | 대응하는 시스템 디자인 문제 | 아키텍처 변화 |
| --- | --- | --- | --- | --- |
| 0 | 기반과 측정 환경 | 핵심 | 용량 추정, 관측 가능성 | App → MySQL, 관측 스택과 CI 추가 |
| 1 | 회원과 인증 | 핵심 | 인증 시스템, 로그인 보호 | 보안 필터 계층 추가 |
| 2 | 게시글 | 핵심 | 분산 ID 생성기, 페이지네이션, 검색 | 테이블과 인덱스 설계가 핵심 |
| 3 | 댓글 | 핵심 | 트리 구조 저장 | 변화 없음 |
| 4 | 좋아요 | 핵심 | 동시성 제어, 멱등 API | Nginx → App 2대 → MySQL |
| 5 | 조회수 | 핵심 | 고빈도 카운터, 레이트 리미터 | Redis 추가 |
| 6 | 인기글 | 심화 | 실시간 랭킹(리더보드), 이벤트 전달 보장 | Kafka, Outbox, 컨슈머 추가 |
| 7 | 게시글 조회 최적화 | 심화 | 읽기 위주 서비스, 캐시 설계 | 쓰기 모델과 읽기 모델 분리(CQRS) |
| 8 | 활동 분석 | 심화 | 클릭 스트림 수집, 지표 집계 | 수집 → 원시 저장 → 배치 롤업 |
| 9 | 데이터 계층 확장 | 심화 | 복제, 파티셔닝, 샤딩 | Primary·Replica, 샤드 2개 → 4개 |
| 10 | 통합 장애 훈련과 구조 회고 | 심화 | 장애 격리, 서비스 경계 | 모듈 경계 검증, 분리 후보 평가 |
| 11 | 서비스 분리와 분산 시스템 | 선택 | 서비스 간 통신, 장애 전파, 분산 트랜잭션 | 게이트웨이, 서비스별 DB, 분산 트레이싱 |

**취업 핵심 구간(0~5단계):** 신입·0~2년차 공고의 필수·우대 요건 대부분(인증, 쿼리·인덱스 튜닝, 트랜잭션과 동시성, 캐시, Redis, 테스트, 모니터링)이 이 구간에 있다. 목표 종료일을 정해 먼저 끝내고, 6단계부터는 취업 준비와 병행한다. 6~10단계는 면접에서 깊이를 보여 주는 구간이고, 11단계는 필요할 때만 진행한다.

**단계 마무리:** 단계마다 구현·실험이 끝나면 기록(Issue, ADR, 스냅샷, 용량 계산, PR)을 남기고, 그 단계에서 만난 개념을 학습·정리한 뒤 다음 단계로 넘어간다. 자세한 순서는 [Home](Home#단계-하나의-마무리).

**진행 상황 (2026-11-19):** 0단계 완료(vault 학습 문서 작성 완료), **1단계 시작 직전**(1-A-1), 2단계 설계 완료. 1~2단계는 다른 PC, 3단계부터는 이 채팅 세션에서 진행한다. 다른 PC에서 이어가려면 [인수인계](Handoff-Continue-On-Another-PC), 1단계 진행표는 [1단계 상세 설계](Step-1-Plan).

**실험 기록의 활용:** 코드는 학습용이지만 Issue와 ADR은 면접에서 "문제, 측정, 대안, 결정, 결과"로 설명할 수 있는 형태로 남긴다. 신입 채용은 프로젝트의 문제 해결 과정을 면접 재료로 쓰기 때문이다.

## 진행 현황

| 단계 | 상태 | 브랜치 | 기록 | 메모 |
| --- | --- | --- | --- | --- |
| 0 | ✅ 완료 (2026-11-12) | `phase/0-foundation` | PR [#4](https://github.com/guseoh/large-scale-board/pull/4), Issue #2·#3, ADR 001~007 | 학습 문서(vault) 완료 |
| 1 | 🔄 진행 중 (1-A 완료, 1-B 진행) | `phase/1-member-auth`(1-A, PR #5) → `phase/1b-signup` | [1단계 상세 설계·진행표](Step-1-Plan), [§11 구현 기록](Step-1-Plan#11-구현-기록-1-a1-b), ADR [008](ADR-008-Instant-and-UTC-Datetime)·[009](ADR-009-BaseEntity-Persistable-Auditing) | 마지막 완료 스텝 1-A-4. 다음: 1-B 마무리 → 1-C |
| 2 | ⬜ | `phase/2-article` | [2단계 상세 설계](Step-2-Plan) | 다른 PC에서 진행 |
| 3~5 | ⬜ | | | 핵심 구간. **3단계부터 이 채팅 세션**에서 이어간다(`Step-N-Plan`은 착수 직전에 작성) |
| 6~10 | ⬜ | | | 심화 구간 |
| 11 | ⬜ 선택 | | | |

## 전체 순서도

```mermaid
flowchart LR
    S0["0 기반·측정 ✅"] --> S1["1 회원·인증 🔄"] --> S2["2 게시글"] --> S3["3 댓글"] --> S4["4 좋아요"] --> S5["5 조회수"]
    S5 --> GC{"핵심 구간<br/>완료 게이트"}
    GC --> S6["6 인기글"] --> S7["7 조회 최적화"] --> S8["8 활동 분석"] --> S9["9 데이터 계층"] --> S10["10 Game Day"]
    S10 --> GS{"분리할 이유가<br/>수치로 나왔나?"}
    GS -- "예" --> S11["11 서비스 분리 (선택)"]
    GS -- "아니오" --> END["종료: 모듈러 모놀리스 유지"]
```

- **핵심 구간(0~5)**을 먼저 끝낸다. 6단계부터는 취업 준비와 병행하고, 11단계는 10단계 회고에서 분리 근거가 수치로 나올 때만 한다.
- 순서는 **의존**을 따른다: 6단계 이벤트는 4·5단계의 쓰기(좋아요·조회)가 만들고, 7단계 읽기 모델은 6단계 이벤트로 갱신되며, 8단계 수집은 Kafka(6단계)를 쓴다. 9단계 샤딩은 2단계 인덱스·4단계 트랜잭션 능력이 필요하다.

## 단계 이동 게이트 (시간이 아니라 증거)

| # | 게이트 | 확인 |
| --- | --- | --- |
| G1 | 해당 단계 **완료 조건**을 수치·테스트로 만족 | [0~5단계](Steps-0-to-5), [6~11단계](Steps-6-to-11)의 완료 조건 |
| G2 | **기록 완료**: 실험 Issue(종류 표시), ADR, 런북(장애 훈련 시), 아키텍처 스냅샷, 용량 계산, PR | [Architecture-Evolution](Architecture-Evolution) |
| G3 | **마무리 학습 문서**(vault)와 자가 점검 질문 답변 | vault `Project/Large-Board/N단계/` |
| G4 | **이월 항목 정리**: 후속 항목을 다음 단계에 넣거나 폐기한다고 기록 | 단계 PR 본문 |

## 단계별 구체화: 묶음(실행 순서)

> 구현·실험의 **정본은 [0~5단계](Steps-0-to-5), [6~11단계](Steps-6-to-11)**다. 아래는 실행을 위해 쪼갠 **제안**이다. **1·2단계는 스텝 단위로 설계를 마쳤고**([Step-1-Plan](Step-1-Plan), [Step-2-Plan](Step-2-Plan)), **3단계부터는 착수 직전에 이 채팅 세션에서** 같은 형식으로 다시 설계한다. 상대 규모는 S < M < L < XL이다(측정된 값이 아닌 추정).

| 단계 | 규모 | 묶음 순서(제안) | 핵심 증거 |
| --- | --- | --- | --- |
| 0 | L | A 코드 골격 → B Snowflake → C 측정 환경 → D 데이터 → E 운영 | 완료 |
| 1 | L | 1-A 엔티티 기반 → 1-B 가입 → 1-C Security → 1-D JWT → 1-E 인가·테스트 → 1-F 실험 | 로그인 폭주 번짐 수치, 토큰 회전 테스트 |
| 2 | **XL** | ([상세: Step-2-Plan](Step-2-Plan)) 2-A 스키마·대량 데이터(직접 DDL 전환) → 2-B 목록 쿼리·인덱스 → 2-C 페이지네이션(OFFSET·커서·제한 COUNT) → 2-D 검색(QueryDSL, LIKE·FULLTEXT) → 2-E 풀 고갈 훈련 | 1,000만 건에서 목록 p99 목표 내, 인덱스 ADR |
| 3 | M | 3-A 계층 모델 3종 구현 → 3-B 삭제 정책·벌크 연산 → 3-C 모델 비교 실험·경로 충돌 훈련 | 모델별 읽기·쓰기·공간 비용 표 |
| 4 | L | 4-A 좋아요 기본(UNIQUE·멱등) → 4-B Lost Update 재현과 4종 구현 → 4-C 락 심화(갭 락·데드락) → 4-D Nginx + 앱 2대(노드 ID 배정) → 4-E 비교 실험·훈련 | 동시 1만 건 뒤 수 = 행 수, 방식별 선택 ADR |
| 5 | L | 5-A MySQL UPDATE 안티패턴 → 5-B Redis INCR + Write-back → 5-C 어뷰징 방지·스케줄러 중복 → 5-D Redis 장애 훈련 → 5-E Refresh 토큰 Redis 이전 | Redis 장애 시 유실 범위 수치, 런북 |
| 6 | L | 6-A Outbox → 6-B Kafka 발행·Relay → 6-C 멱등 컨슈머·점수 → 6-D 장애(발행 실패·lag·DLQ) | Kafka를 내렸다 올려도 유실 없음 |
| 7 | M | 7-A 읽기 모델 → 7-B 캐시·Stampede → 7-C 과설계 비용 실험·재구축 | 캐시 전부 소실에도 버팀 |
| 8 | L | 8-A 수집 API·버퍼 → 8-B 원시 적재(파티션) → 8-C 롤업 배치(Spring Batch) → 8-D 근사·역압 | 수집 한계·통계 p99, ClickHouse ADR |
| 9 | L | 9-A 복제·읽기 분리 → 9-B 샤딩(2→4)·라우팅 → 9-C 아카이빙·부분 장애 | 샤드 키 ADR·리샤딩 런북 |
| 10 | M | 10-A Game Day 시나리오 5개+ → 10-B 그레이스풀 셧다운·Flyway → 10-C 구조 회고(모듈 경계) | ADR만으로 구조 변화 설명 |
| 11 | L(선택) | 11-A 경계 선정 → 11-B 분리·게이트웨이 → 11-C 서킷 브레이커·트레이싱·Saga | 분리 전후 수치 ADR |

## 개념은 단계를 지나며 깊어진다 (L1 사용 → L2 설명 → L3 판단)

| 개념 | L3 진입 지점(문제가 터지는 단계) | 그 전에 까는 것 |
| --- | --- | --- |
| 트랜잭션·락 | **4**(Lost Update·락·데드락) | 1 프록시·롤백, 2 격리 수준·MVCC, 3 벌크 연산 |
| 인덱스·실행 계획 | **2**(복합·커버링) | 1 `email` 인덱스, 0 `performance_schema` |
| 커넥션·스레드 | **2**(풀 고갈 훈련) | 0 리틀의 법칙·타임아웃, 1 로그인 폭주 |
| 보안 | **1**(Security·JWT) | — |
| 캐시·Redis | **5**(Redis), **7**(캐시·읽기 모델) | 4 락 비교 |
| 메시징·Kafka | **6**(Outbox·멱등) | 5 Write-back·유실 범위 |
| 샤딩·복제 | **9** | 2·4 인덱스·트랜잭션, 8 파티션 |

일반 개념 학습 노트는 vault의 `Study/`, 단계별 학습 설계의 상세는 vault [목표와 학습 커리큘럼](https://github.com/guseoh/cs/blob/main/Project/Large-Board/00.%20%EB%AA%A9%ED%91%9C%EC%99%80%20%ED%95%99%EC%8A%B5%20%EC%BB%A4%EB%A6%AC%ED%81%98%EB%9F%BC.md)에 있다.

## 기존 Phase 0~13과의 대응

기존 Wiki(2026-09-10)의 Phase 0~13 로드맵은 아래처럼 0~11단계로 재편했다. 기존 Part 2(MSA, Saga, 분산 트레이싱)는 11단계(선택)로 옮겼다.

| 기존 Phase | 새 단계 | 비고 |
| --- | --- | --- |
| 0 시스템 기반과 개발 환경 | 0 | 관측 스택(Prometheus, Grafana), k6, CI 추가. Spring 선행 학습은 제거하고 구현 안에서 배운다 |
| 1 게시글과 대규모 데이터베이스 | 2, 9 | ID·인덱스·페이지네이션은 2단계, 복제·샤딩은 9단계 |
| 2 계층형 댓글 | 3 | |
| 3 좋아요와 동시성 | 4 | 트랜잭션 실험 트랙과 연결 |
| 4 조회수와 높은 쓰기 트래픽 | 5 | |
| 5 인기글과 Event-Driven Architecture | 6 | |
| 6 게시글 조회 최적화 | 7 | |
| 7 전체 시스템 통합과 검증 | 10 | 통합 장애 훈련(Game Day) |
| 8 Modular Monolith와 서비스 경계 | 10 | 모듈 경계 검증과 분리 후보 평가 |
| 9 Microservice 분리 | 11 (선택) | |
| 10 서비스 간 동기 통신과 장애 전파 | 11 (선택) | 타임아웃·재시도는 5, 10단계에서 먼저 다룬다 |
| 11 분산 데이터 일관성 | 6, 11 | Outbox와 멱등성은 6단계, Saga는 11단계(선택) |
| 12 Multi-instance와 Load Balancing | 4, 10 | Nginx와 앱 2대는 4단계, 무중단 재기동은 10단계 |
| 13 Distributed Observability와 장애 실험 | 0, 10, 11 | 지표·대시보드는 0단계, Game Day는 10단계, 분산 트레이싱은 11단계 |

새로 추가된 것: 1단계 회원과 인증, 8단계 활동 분석, 트랜잭션 실험 트랙, 테스트 전략, 경량 DDD, 아키텍처 진화 기록.

## 브랜치 이름

| 단계 | 브랜치 |
| --- | --- |
| 0 | `phase/0-foundation` |
| 1 | `phase/1-member-auth` |
| 2 | `phase/2-article` |
| 3 | `phase/3-comment` |
| 4 | `phase/4-like` |
| 5 | `phase/5-view-count` |
| 6 | `phase/6-hot-article` |
| 7 | `phase/7-article-read-model` |
| 8 | `phase/8-activity-analytics` |
| 9 | `phase/9-data-tier` |
| 10 | `phase/10-game-day` |
| 11 (선택) | `phase/11-service-split` |


---

[← Home](Home) · [로드맵](Roadmap) · [Project Design Baseline](Project-Design-Baseline)


</details>
