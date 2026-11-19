# 2단계 상세 설계와 진행표: 게시글

> 작성 2026-11-19 · 브랜치 `phase/2-article`(1단계 PR 병합 후 최신 `main`에서 생성) · 이전: [1단계](Step-1-Plan) · 상위: [Roadmap](Roadmap) · 인수인계: [Handoff](Handoff-Continue-On-Another-PC)
>
> 2단계는 이 프로젝트에서 **가장 큰 단계**다. 게시글을 만들고, **1,000만 건에서 목록이 느려지는 이유를 실행 계획으로 증명한 뒤 인덱스와 쿼리 구조로 고친다.** 구현·실험·장애 훈련의 정본은 [0~5단계](Steps-0-to-5)이고, 이 페이지는 그것을 **스텝 단위 실행 순서, 진행표, 설계안**으로 풀어 쓴 것이다. **설계안(제안)**으로 표시한 부분은 해당 스텝에서 확정·검증한다.
>
> **작업 분담(2026-11-19 합의):** 2단계까지는 **다른 PC**에서 진행하고 Wiki와 진행표를 최신화한다. 3단계부터는 이 채팅 세션에서 이어서 진행하며, 3단계 이후의 `Step-N-Plan`은 **착수 직전에 이 세션에서 작성**한다. 단계를 끝낼 때의 갱신 목록은 [인수인계 §12](Handoff-Continue-On-Another-PC#12-단계를-끝낼-때-wiki를-최신화하는-체크리스트)에 있다.

## 1. 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 한 문장 목표 | 1,000만 건에서 목록이 느려지는 이유를 실행 계획으로 증명하고, 인덱스와 쿼리 구조로 p99를 목표 안에 넣는다 |
| 구현 | 게시판·게시글 CRUD(작성자만 수정·삭제), 페이지 번호 목록, 게시글 수(제한 COUNT), 무한 스크롤 목록, 조건 검색(QueryDSL), **DDL 직접 작성으로 전환**(`ddl-auto=validate`) |
| 아키텍처 변화 | 구조 변화 없음. **테이블과 인덱스 설계가 핵심.** 데이터가 처음으로 메모리(버퍼 풀 512MB)보다 훨씬 커진다 |
| 규모 | **XL**(상대 추정). 6개 묶음, 스텝 19개 |
| 완료 조건(Wiki 정본) | 1,000만 건에서 목록 API p99가 목표 안에 들어온다. 인덱스 설계 근거를 ADR로 남겼다 |
| 학습 깊이 목표 | B+Tree·클러스터드·보조 인덱스 **L3**, `EXPLAIN ANALYZE` 읽기·커버링·복합 인덱스 **L3**, OFFSET vs 커서 **L3**, 풀 고갈 **L3**, 격리 수준·MVCC **L2**, N+1·DTO 프로젝션·OSIV **L2**, QueryDSL **L1~L2**, 가상 스레드 **L2** |
| 선행 조건 | 1단계 완료(회원·인증·`Instant`·`BaseEntity`·ID 문자열 DTO). 회원 100만 건 생성기(1-F-1) |

## 2. 진행표 (이 표를 갱신한다)

상태: ⬜ 미착수 · 🔄 진행 중 · ✅ 완료 · ⏸ 보류

| 스텝 | 내용 | 상태 | 날짜 | 메모 |
| --- | --- | --- | --- | --- |
| 진입 | 1단계 게이트(완료 조건·기록·학습 문서·이월 정리) 확인 | ⬜ | | |
| 2-A-1 | DDL 직접 작성 전환: `ddl-auto=validate`, DDL 파일과 적용 방식 | ⬜ | | |
| 2-A-2 | `board`·`article` 엔티티와 DDL(PK만) | ⬜ | | |
| 2-A-3 | datagen: board 100개, article 1,000만 건, ds-v1a 보관 | ⬜ | | 디스크·시간 계획 §5 |
| 2-B-1 | 게시판 생성(ADMIN), 게시글 작성(USER), 입력 검증 | ⬜ | | |
| 2-B-2 | 상세·수정·삭제, 작성자 본인 검사, 오류 코드 | ⬜ | | |
| 2-B-3 | 작성자 정보 조합: N+1 재현 → 배치 조회·DTO 프로젝션 | ⬜ | | |
| 2-B-4 | 트랜잭션 실험: 격리 수준별 이상 현상, `readOnly` 효과 | ⬜ | | |
| 2-C-1 | 목록 쿼리 최초 구현, 1,000만 건에서 느림 재현, `EXPLAIN ANALYZE` 읽기 | ⬜ | | |
| 2-C-2 | 인덱스 단계 실험: 없음 → 단일 → 복합 → 커버링 | ⬜ | | |
| 2-C-3 | 인덱스 비용: 크기·쓰기 속도, Online DDL 인덱스 추가 | ⬜ | | |
| 2-C-4 | PK 전략 4종 비교(AUTO_INCREMENT·UUID v4·UUID v7·Snowflake) | ⬜ | | |
| 2-D-1 | 페이지 번호(OFFSET) 구현, 깊이별 측정 | ⬜ | | |
| 2-D-2 | 커버링 인덱스 서브쿼리 + 조인으로 개선 | ⬜ | | |
| 2-D-3 | 게시글 수: 전체 COUNT vs 제한 COUNT | ⬜ | | |
| 2-D-4 | 무한 스크롤(커서) | ⬜ | | |
| 2-E-1 | QueryDSL 도입과 동적 검색(제목·본문·작성자) | ⬜ | | 호환성 먼저 탐침 |
| 2-E-2 | `LIKE '%kw%'`의 한계 vs FULLTEXT(ngram) 비교 | ⬜ | | |
| 2-F-1 | 장애 훈련: 느린 목록 쿼리로 커넥션 풀 고갈, 쿼리 타임아웃 | ⬜ | | |
| 2-F-2 | Tomcat 스레드 수와 가상 스레드 적용 전후 | ⬜ | | |
| 마무리 | Issue·ADR·스냅샷·용량 계산·런북 → PR → vault 학습 문서 → Wiki 최신화 | ⬜ | | |

마지막 완료 스텝: **(없음)**

## 3. 순서도

```mermaid
flowchart TD
    G0["진입: 1단계 게이트"] --> A
    subgraph A["2-A 스키마와 대량 데이터"]
        direction LR
        A1["2-A-1 DDL 전환<br/>validate"] --> A2["2-A-2 board·article"] --> A3["2-A-3 1,000만 건<br/>ds-v1a"]
    end
    A --> B
    subgraph B["2-B CRUD와 인가"]
        direction LR
        B1["2-B-1 작성"] --> B2["2-B-2 상세·수정·삭제"] --> B3["2-B-3 N+1"] --> B4["2-B-4 격리 수준"]
    end
    B --> C
    subgraph C["2-C 목록과 인덱스"]
        direction LR
        C1["2-C-1 느림 재현"] --> C2["2-C-2 인덱스 4단계"] --> C3["2-C-3 인덱스 비용"] --> C4["2-C-4 PK 4종"]
    end
    C --> D
    subgraph D["2-D 페이지네이션"]
        direction LR
        D1["2-D-1 OFFSET"] --> D2["2-D-2 커버링 서브쿼리"] --> D3["2-D-3 제한 COUNT"] --> D4["2-D-4 커서"]
    end
    D --> E
    subgraph E["2-E 검색"]
        direction LR
        E1["2-E-1 QueryDSL"] --> E2["2-E-2 LIKE vs FULLTEXT"]
    end
    E --> F
    subgraph F["2-F 커넥션·스레드"]
        direction LR
        F1["2-F-1 풀 고갈 훈련"] --> F2["2-F-2 가상 스레드"]
    end
    F --> Z["마무리: Issue 8~9 · ADR 4 · PR · 학습 문서 · Wiki 최신화"]
```

**의존 관계와 순서의 이유**

- 2-A-3(데이터)가 모든 실험의 선행이다. **데이터 없이는 느림이 재현되지 않는다.** 데이터가 버퍼 풀의 약 50배가 되어야 디스크 읽기 병목이 드러난다([실험 환경](Experiment-Environment)).
- 2-B(CRUD)는 2-C(목록)보다 먼저다. 목록이 쓸 엔티티·인가·작성자 조합이 필요하다. 2-B-3의 N+1은 2-C 목록 응답에서 그대로 다시 나타난다.
- **2-C-1은 인덱스 없이 일부러 시작한다**(안티패턴으로 병목을 먼저 만든다). 그다음 2-C-2에서 한 단계씩 고친다.
- 2-D는 2-C의 인덱스 위에서 페이지네이션 방식을 비교한다. 2-E는 목록 인덱스와 별개의 검색 비용을 본다.
- **2-F-1(풀 고갈)은 느린 목록 쿼리가 있어야** 일으킬 수 있어 마지막이다. 0단계에서 측정하지 못한 "`connection-timeout` 1초가 트래픽 폭증에서 만드는 실패율"이 여기서 측정된다.

## 4. 확정 결정(Wiki)과 이 단계에서 정할 것

### 4.1 이미 확정된 것

| 항목 | 내용 | 근거 |
| --- | --- | --- |
| 샤드 키 | `article`의 논리 샤드 키는 `board_id`. 모든 쿼리가 `board_id`를 포함하도록 지킨다(실제 샤딩은 9단계) | [시스템 범위와 데이터 모델](System-Scope-and-Data-Model) |
| 목록 인덱스 | `(board_id, article_id DESC)` | 같은 문서 |
| PK | `BIGINT` Snowflake([ADR-004](ADR-004-Snowflake-Id)) | |
| 외래 키 | **DB 외래 키 제약을 걸지 않는다.** 존재 검사는 앱이 한다 | [Project Design Baseline §6](Project-Design-Baseline) |
| 삭제 | 게시글은 **물리 삭제**로 시작(딸린 댓글·좋아요 정리는 6단계 이벤트) | 같은 문서 |
| 스키마 관리 | 2단계부터 `ddl-auto=validate` + 직접 작성 DDL, Flyway는 10단계 | [Decisions](Decisions) |
| 비즈니스 규칙 | BR-04(존재하는 게시판에만, 제목 1~100자·본문 1~10,000자), BR-05(수정·삭제는 작성자, 관리자는 삭제 가능), BR-06(목록은 최신순) | Project Design Baseline §4 |
| API | `POST /boards`(ADMIN), `POST /articles`(USER), `GET/PUT/DELETE /articles/{id}`, `GET /articles?boardId&page&pageSize`, `GET /articles/count?boardId`, `GET /articles/scroll?boardId&lastArticleId&pageSize`, `GET /articles/search?...` (모두 `/api/v1` 아래) | Project Design Baseline §7 |
| 게시글 수는 목록과 **별도 API** | 목록 쿼리와 COUNT 쿼리의 비용을 따로 측정·최적화 | 같은 문서 |

### 4.2 이 단계에서 정할 것(제안)

| # | 결정 | 제안 | 확정 스텝 |
| --- | --- | --- | --- |
| ① | DDL 적용 방식 | `spring.sql.init`로 `schema.sql`(`CREATE TABLE IF NOT EXISTS`)을 앱·테스트가 공통으로 적용하고 `ddl-auto=validate`. 대안: 수동 적용 스크립트, Flyway(10단계). 한계: 컬럼 변경(ALTER) 이력을 관리하지 못한다 → 변경이 필요하면 ADR에 기록 | 2-A-1 |
| ② | 데이터셋 이름 | `ds-v1a` = member 100만 + board 100 + article 1,000만. 3단계에서 댓글을 얹으면 `ds-v1b`… (스냅샷 이름 규칙 `ds-v[0-9][0-9a-z-]*`) | 2-A-3 |
| ③ | 본문 평균 크기 | 1KB(≈12GB) 대신 **디스크 여유에 맞춰 300B(≈5GB)로 줄일 수 있다.** 줄이면 기록한다 | 2-A-3 |
| ④ | 목록 응답에 작성자 닉네임 포함 여부 | 포함(ID 참조이므로 조인 대신 **배치 조회**). 단 목록 p99 목표 측정은 닉네임 조합 비용을 **포함해서** 한다 | 2-B-3 |
| ⑤ | **목록 p99 목표** | `GET /articles`(1~10페이지)에서 **서버 히스토그램 p99 ≤ 50ms, 초당 300건**(첫 측정 후 확정). 이 PC의 기준선(DB 왕복·풀 한계)으로 보정한다 | 2-C-2 |
| ⑥ | QueryDSL 호환성 | Boot 4·Hibernate 7에서 먼저 **탐침 테스트**로 동작을 확인한다. 안 되면 유지되는 포크, JPA Criteria, 네이티브 쿼리를 비교해 ADR | 2-E-1 |
| ⑦ | 쿼리 타임아웃 정책 | 목록·검색 쿼리에 쿼리 타임아웃(JPA 힌트 `jakarta.persistence.query.timeout`), 0단계의 `socketTimeout=10초`는 안전망으로 유지 | 2-F-1 |

### 4.3 1단계에서 이월되는 항목

| 항목 | 해결 스텝 |
| --- | --- |
| 1단계에서 `ddl-auto=create`로 만든 `member`·`refresh_token`의 직접 DDL | 2-A-1(1-A-3에서 손으로 쓴 DDL을 정식 파일로) |
| 작성자 본인 검사(인가) | 2-B-2 |
| BCrypt가 CPU를 쓰므로 **측정 중 로그인 부하를 섞지 않는다**(실험 오염 방지) | 모든 측정 |
| 테스트가 `ddl-auto=create`에 기대던 부분 | 2-A-1에서 `schema.sql`로 교체 |

## 5. 2-A 스키마와 대량 데이터

### 2-A-1 DDL 직접 작성 전환

- **하는 일:** `src/main/resources/schema.sql`(제안 위치)에 `member`, `refresh_token`, `board`, `article` DDL을 둔다. `spring.sql.init.mode=always`, `spring.jpa.hibernate.ddl-auto=validate`. Boot는 기본적으로 SQL 초기화를 JPA 초기화보다 **먼저** 실행하므로 `validate`가 만들어진 테이블을 검증한다.
- **개념:** `create`·`update`·`validate`의 차이, 재기동 때 데이터가 지워지는 문제(대량 데이터의 이유), Hibernate의 검증이 **컬럼 이름·타입만** 보고 인덱스·제약은 보지 않는다는 한계, 엔티티와 DDL의 **불일치를 테스트로 잡는 방법**.
- **테스트:** Testcontainers MySQL에 `schema.sql`이 적용되어 `validate`가 통과한다(1단계 테스트 전체가 계속 통과).
- **확장:** 마이그레이션 도구가 풀어 주는 문제(변경 이력·순서·롤백)와 Flyway를 10단계에 두는 이유.

### 2-A-2 `board`·`article`

```sql
-- 초안 (2-A-2에서 확정, 인덱스는 2-C에서 단계적으로 추가하므로 PK만)
CREATE TABLE board (
    board_id    BIGINT       NOT NULL,
    name        VARCHAR(50)  NOT NULL,
    created_at  DATETIME(6)  NOT NULL,
    PRIMARY KEY (board_id)
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_0900_ai_ci;

CREATE TABLE article (
    article_id   BIGINT       NOT NULL,
    board_id     BIGINT       NOT NULL,
    writer_id    BIGINT       NOT NULL,
    title        VARCHAR(100) NOT NULL,
    content      TEXT         NOT NULL,
    created_at   DATETIME(6)  NOT NULL,
    modified_at  DATETIME(6)  NOT NULL,
    PRIMARY KEY (article_id)
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_0900_ai_ci;
```

- **짚을 것:** `content`를 `TEXT`로 두는 이유(최대 10,000자 × utf8mb4 4바이트 = 40,000바이트, `VARCHAR`의 행 크기 한도와 off-page 저장), **`TEXT`는 보조 인덱스에 통째로 넣을 수 없다**(커버링 인덱스 설계에 영향, 2-C). `created_at`·`modified_at`은 `Instant`(UTC)다.
- **엔티티:** `BaseEntity`를 상속하는 `Article`, `Board`. 규칙은 엔티티 메서드(예: `article.update(title, content)`, `article.isWrittenBy(memberId)`). **참조는 ID로만**(`boardId`, `writerId`), 연관관계 매핑을 쓰지 않는다.
- **ArchUnit:** `board`는 별도 도메인 패키지로 둘지, `article` 안의 하위로 둘지 정한다(R1: 도메인 간 직접 의존 금지 → 존재 검사가 필요하면 `article`이 `board`를 어떻게 확인하는지가 설계 질문이다). 제안: `article` 패키지 안에 `Board`를 두는 가장 단순한 구성.

### 2-A-3 1,000만 건 적재와 `ds-v1a`

- **생성기:** datagen에 `board`(100개)와 `article`(1,000만) 생성기. 0단계 규칙을 그대로 따른다: 테이블별 하위 시드(SHA-256), 난수 꺼내는 순서 고정, **board_id는 Zipf(s=1)**, `writer_id`는 회원 100만 중에서 선택, ID와 시각은 `SnowflakeTimeline`(PK 순서, 시간순).
- **적재 방식:** 0단계 H-01의 결론대로 **CSV + `LOAD DATA INFILE`**. **보조 인덱스는 적재 후에 추가**한다(적재 중 인덱스 갱신 비용을 피하고, 2-C-3에서 10M 인덱스 추가 비용을 잰다).
- **용량과 시간 추정(0단계 외삽, 측정 전 가정):**

| 항목 | 추정 | 근거 |
| --- | --- | --- |
| 데이터 크기 | 본문 1KB 기준 약 12GB, 300B 기준 약 5GB | [Project Design Baseline §9](Project-Design-Baseline) |
| CSV | 데이터와 비슷한 크기(0단계 100만 건이 759MB) | |
| `LOAD DATA` 시간 | 0단계 100만 건 약 65초 → **1,000만 건 약 11분 이상**(PK만 있을 때, 외삽) | H-01 결과 |
| MySQL 볼륨 | 데이터 + 바이너리 로그. **바이너리 로그가 데이터보다 커질 수 있다**(0단계: 0.8GB 데이터에 7.8GB 로그) | [Issue #2](https://github.com/guseoh/large-scale-board/issues/2) |
| 스냅샷 | CSV 대비 약 27% 압축(0단계 759MB → 201MB) → 12GB면 약 3GB | |
| **권장 여유 디스크** | **60GB 이상**(CSV + 볼륨 + 스냅샷 + 로그 여유, 추정) | |

- **스텝 안에서 정할 것:** 적재 중 바이너리 로그 처리(적재용 오버라이드로 `--skip-log-bin`, 또는 적재 후 `PURGE BINARY LOGS`) — 0단계 후속 실험 후보였던 "바이너리 로그 끄기"를 여기서 실용적으로 확인한다. **새 PC에서는 디스크 여유를 먼저 확인**하고 본문 크기(결정 ③)를 정한다.
- **완료:** `COUNT(*)`가 1,000만, 같은 시드의 CSV SHA-256이 재현됨, `snapshot.ps1 -Version ds-v1a`로 보관, `restore.ps1`로 복원 확인.
- **주의:** 이 데이터셋과 스냅샷은 **Git에 올리지 않는다.** 다른 PC로 옮길 때는 재생성하거나 파일을 복사한다([인수인계 §6](Handoff-Continue-On-Another-PC#6-저장소-밖에-있는-자료)).

## 6. 2-B CRUD와 인가

| 스텝 | 만드는 것 | 개념(깊이) | 테스트·증거 |
| --- | --- | --- | --- |
| 2-B-1 | `POST /boards`(ADMIN), `POST /articles`(USER) — `writer_id`는 인증 정보에서, 입력 검증(BR-04), 존재하지 않는 board는 오류 | Bean Validation(L2), 인가 규칙을 **메서드·경로 어디에 두는가**(L2), 외래 키 없이 존재를 검사하는 비용·경쟁 조건(L3) | 검증 실패 → `INVALID_INPUT`+`errors`, 없는 board → `ARTICLE_BOARD_NOT_FOUND`(404) |
| 2-B-2 | `GET`(상세), `PUT`, `DELETE` — **작성자 본인만 수정·삭제**, 관리자는 삭제 가능(BR-05) | 변경 감지(dirty checking)와 UPDATE SQL(L2), 인가 누락을 막는 방법(실패하는 테스트 먼저) | 남의 글 수정 → 403, 관리자 삭제 허용, 수정 시 `modified_at` 갱신 |
| 2-B-3 | 목록·상세 응답에 작성자 닉네임 포함: **먼저 요청마다 회원을 한 건씩 조회해 N+1을 재현**하고 배치 조회(`IN`)·DTO 프로젝션으로 개선 | **N+1의 원인과 해결**(L3), ID 참조에서 조인 없이 조합하는 방법, DTO 프로젝션 vs 엔티티 조회 | 실행 SQL 수가 20+1 → 2로 줄어든다(문장 수 확인, 0단계 `performance_schema` digest 방식) |
| 2-B-4 | **트랜잭션 실험**: 격리 수준별 이상 현상(두 세션 재현), `readOnly=true`의 효과 | **READ COMMITTED vs REPEATABLE READ**, MVCC 스냅샷이 만들어지는 시점(L2), `readOnly`의 flush 생략·메모리 차이 | Dirty·Non-repeatable·Phantom 재현 결과 표, `readOnly` 전후 메모리·속도(기록) |

- **오류 코드(제안):** `ARTICLE_NOT_FOUND`(404), `ARTICLE_BOARD_NOT_FOUND`(404), `ARTICLE_FORBIDDEN`(403), `ARTICLE_INVALID_TITLE`.
- **2-B-4 짚을 점:** 두 개의 DB 세션(MySQL 클라이언트 2개 또는 테스트의 두 트랜잭션)을 열어 같은 행을 읽고 쓰는 시나리오. MySQL InnoDB의 기본은 REPEATABLE READ이고, **Phantom은 일반 읽기에서 MVCC로 막힌다**는 점(갭 락은 4단계)을 구분한다. 결과는 [트랜잭션 실험 트랙](Transaction-Experiments)의 "격리 수준별 이상 현상" 행을 채운다.
- **OSIV:** 이미 `open-in-view: false`다(0단계 설정). 켜져 있을 때 생기는 문제(커넥션을 요청 끝까지 쥠)를 설명으로 연결한다.

## 7. 2-C 목록과 인덱스 (핵심)

### 2-C-1 느림 재현과 `EXPLAIN ANALYZE`

- **구현:** `GET /articles?boardId&page&pageSize` 최초 버전을 **인덱스 없이** 만든다(`WHERE board_id = ? ORDER BY article_id DESC LIMIT ?`). 1,000만 건에서 1번 게시판(약 19%, 약 190만 건)과 100번 게시판(약 0.19%, 약 1.9만 건)을 각각 실행한다(Zipf 쏠림으로 같은 쿼리의 비용이 게시판마다 100배 다르다).
- **개념(L3):** `EXPLAIN` vs **`EXPLAIN ANALYZE`**(MySQL 8.4가 실제 실행하고 단계별 실제 행 수·시간을 보여 준다), 실행 계획 읽는 법(접근 방식, 읽은 행 수, `Using filesort`, `Using temporary`), 슬로우 쿼리 로그(`long_query_time=0.1`, 0단계 설정)와 `performance_schema` 문장 통계로 느린 쿼리 찾기.
- **절차(Wiki 공통):** ① 슬로우 로그·`performance_schema`로 찾기 → ② `EXPLAIN ANALYZE` 기록 → ③ **원인 분류**(인덱스 미사용 / 너무 많은 행 스캔 / 정렬 / 락 대기 / 디스크 읽기) → ④ 개선 → ⑤ 같은 데이터·부하로 재측정 → ⑥ 비용 기록.
- **측정:** 이 PC의 호스트 CPU 기록, **cold(복원 직후) vs warm 버퍼 풀**을 구분한다(`restore.ps1` 후 워밍업).

### 2-C-2 인덱스 4단계

| 단계 | 인덱스 | 기대(가설) |
| --- | --- | --- |
| ① 없음 | PK만 | 전체 스캔 + 정렬, 게시판 크기에 비례 |
| ② 단일 | `(board_id)` | 스캔은 줄지만 큰 게시판에서는 정렬(filesort)이 남음 |
| ③ 복합 | `(board_id, article_id DESC)` | 인덱스 순서가 곧 정렬 → `LIMIT`만큼만 읽음 |
| ④ 커버링 | 위 + 목록에 필요한 컬럼(제목·작성자·생성 시각)을 포함 | 테이블(클러스터드)로 되돌아가지 않아 더 빠르지만 **인덱스가 커진다** |

- **개념(L3):** 복합 인덱스의 **컬럼 순서와 선택도**, 등호 조건 뒤의 정렬 컬럼, 내림차순 인덱스(8.0+), **커버링 인덱스와 보조 인덱스에 PK가 포함되는 구조**(vault 0단계 B 문서 3절), `TEXT`는 커버링에 넣을 수 없다는 제약, 선택도·카디널리티와 옵티마이저 통계.
- **Issue 1:** `[2단계] [비교 실험] 목록 인덱스 단계별 비교(없음→단일→복합→커버링)`. 변수 하나, 워밍업 후 3회 중앙값, **스캔 행 수·버퍼 풀 적중률·서버 p99**를 기록.
- **ADR-014 후보:** `article` 목록 인덱스 설계(결정 ⑤의 목표 달성 여부 포함).

### 2-C-3 인덱스의 비용

- **크기:** `information_schema.TABLES`/`mysql.innodb_index_stats`로 인덱스별 크기. 인덱스 추가 후 데이터셋 크기, 버퍼 풀 적중률 변화.
- **쓰기 비용:** 인덱스가 0/1/2개일 때 `INSERT` 처리량(0단계 적재 도구 재사용).
- **Online DDL(Issue 5):** 1,000만 건 테이블에 `ALTER TABLE ... ADD INDEX`의 소요 시간과 **그동안 쓰기 요청에 미친 영향**(k6로 쓰기 부하를 걸어 둔 채). `ALGORITHM=INPLACE, LOCK=NONE`이 의미하는 것과 메타데이터 락이 막는 상황.

### 2-C-4 PK 전략 4종 (Issue 4)

- **비교:** AUTO_INCREMENT / UUID v4 / UUID v7 / Snowflake. 같은 컬럼 구성의 테이블 4개에 같은 행 수를 넣어 **INSERT 속도와 인덱스 크기, 페이지 분할**을 비교한다.
- **개념:** 클러스터드 인덱스에서 삽입 위치가 PK 순서로 정해진다는 구조(vault 0단계 B 문서 3절, [ADR-004](ADR-004-Snowflake-Id)), 무작위 PK가 만드는 페이지 분할·단편화, 보조 인덱스 크기에 곱해지는 PK 크기.
- **주의:** 0단계 문서는 이 효과를 **일반 설명으로만** 다뤘고 측정은 하지 않았다. 여기서 **처음 측정**한다. 규모는 100만~1,000만 건 중 디스크에 맞춰 정하고 기록한다.

## 8. 2-D 페이지네이션

| 스텝 | 구현 | 개념(L3) | 증거 |
| --- | --- | --- | --- |
| 2-D-1 | **페이지 번호 방식**: `LIMIT ? OFFSET ?` | OFFSET은 **건너뛴 행도 읽는다**(깊이에 비례) | 페이지 1, 1천, 10만, 100만에서의 p99와 읽은 행 수(Issue 2) |
| 2-D-2 | **커버링 인덱스 서브쿼리로 ID만 먼저 찾고 본문을 조인**(`JOIN (SELECT article_id ... LIMIT ? OFFSET ?) t`) | 커버링 인덱스에서 OFFSET을 건너뛰어도 테이블 접근이 없다 | 2-D-1 대비 깊은 페이지 개선율. **네이티브 쿼리**(JPA로 서브쿼리 조인을 표현하는 한계) |
| 2-D-3 | **게시글 수**: 전체 `COUNT(*)` vs **제한 COUNT**("이동 가능한 페이지까지만" 센다: `SELECT COUNT(*) FROM (SELECT 1 FROM article WHERE board_id=? LIMIT ?) t`) | 대용량에서 `COUNT(*)`의 비용, 제한의 의미와 UX 트레이드오프 | 게시판 크기별 COUNT 비용 비교(Issue 3) |
| 2-D-4 | **무한 스크롤**: 마지막 `article_id` 기준 커서(`WHERE board_id=? AND article_id < ? ORDER BY article_id DESC LIMIT ?`) | 커서(키셋) 방식은 **깊이와 무관**, 대신 임의 페이지 이동이 불가능 | OFFSET 깊이 곡선과 겹쳐 그린 그래프 |

- **ADR-015 후보:** 페이지네이션 방식 선택 기준(페이지 번호는 커버링 서브쿼리 + 제한 COUNT, 스크롤은 커서).
- **짚을 점:** 목록 API의 `pageSize` 상한(예: 100)을 서버가 강제한다(`@Max`), 응답에서 ID는 문자열(ADR-005), 정렬 기준 `article_id DESC`가 곧 최신순인 이유(Snowflake가 시간순).

## 9. 2-E 검색

- **2-E-1 QueryDSL:** `GET /articles/search?boardId&title&content&writer` — 조건이 선택적인 **동적 쿼리**. **먼저 Boot 4·Hibernate 7과의 호환을 탐침 테스트로 확인**한다(Q클래스 생성, 간단한 조건 실행). 안 되면 대안을 비교한다. 개념: 동적 조건을 문자열 이어붙이기 없이 타입 안전하게 만드는 방법, JPQL·네이티브와의 선택 기준, 프로젝션.
- **2-E-2 LIKE vs FULLTEXT(Issue 6):** `LIKE '%kw%'`는 **앞부분 와일드카드라 B-Tree 인덱스를 못 쓴다**(전체 스캔). FULLTEXT(ngram parser)와 비교하되, **한국어 검색에서 ngram의 토큰 크기(`ngram_token_size`)와 정확도·인덱스 크기** 트레이드오프를 본다. 한계: FULLTEXT 검색 구문(`MATCH ... AGAINST`)과 JPA의 거리, 검색 전용 엔진(별도 단계 이후)의 필요 시점.

## 10. 2-F 커넥션과 스레드

### 2-F-1 장애 훈련: 느린 쿼리로 풀 고갈 (Issue 8)

[0단계 MySQL 중단 훈련](Runbook-MySQL-Down)과 **같은 번짐 구조, 다른 원인**이다. 이번에는 DB가 죽는 것이 아니라 **느린 쿼리 하나가 풀 10개를 점유**한다.

| 단계 | 내용 |
| --- | --- |
| 주입 | 인덱스 없는 큰 게시판 목록 같은 느린 쿼리(또는 의도적으로 느린 쿼리 API)를 일정 도착률로 보낸다. 정상 API(`/ping`·작은 게시판 목록)를 같이 보낸다 |
| 탐지 | 0단계 알림 `HikariPending`(30초)·`HikariTimeout`, 대시보드의 HikariCP 대기·Tomcat 사용 스레드 |
| 영향 | 느린 쿼리 API만이 아니라 **다른 DB API까지** 대기한다. **`connection-timeout` 1초가 만드는 503 비율**(0단계 미측정 비용) |
| 완화 | **쿼리 타임아웃 → 풀 대기 타임아웃 → 실행 중인 쿼리 강제 종료**(`KILL QUERY`) 순서로 적용하고 각각의 효과를 비교 |
| 재발 방지 | 쿼리 타임아웃을 기본 정책으로(결정 ⑦), **재주입으로 확인** |

- **개념:** 쿼리 타임아웃(statement 수준)과 `socketTimeout`·`connection-timeout`이 **각각 다른 구간을 지킨다**(vault 0단계 E 문서 4절, [ADR-007](ADR-007-DB-Timeouts-and-Management-Port)), 풀 크기와 느린 쿼리의 곱(점유 시간 × 도착률 = 동시 커넥션 수, 리틀의 법칙).
- **Toxiproxy**(실험 환경표의 2단계 도입): DB 앞에 두어 **지연을 주입**하는 방식과 느린 쿼리 방식을 비교한다(선택).
- **산출물:** 런북 1장(`Runbook-Slow-Query-Pool-Exhaustion`, 제안), ADR-016(타임아웃·풀 정책).

### 2-F-2 Tomcat 스레드와 가상 스레드 (Issue 7)

- **비교:** `server.tomcat.threads.max`(예: 50/200/400)와 **Java 21 가상 스레드**(`spring.threads.virtual.enabled=true`) 적용 전후의 처리량·p99. 대상은 풀이 병목이 아닌 구간(작은 쿼리)과 병목 구간(느린 쿼리)을 나눠 본다.
- **개념(L2):** 플랫폼 스레드 vs 가상 스레드, **풀 크기 10이 새로운 상한이 되는 이유**(가상 스레드를 늘려도 커넥션은 늘지 않는다), 고정(pinning, `synchronized` 안의 블로킹), 가상 스레드에서의 `ThreadLocal`·MDC 비용.
- **주의:** 가상 스레드는 풀 대기 시간을 줄이지 못한다. **기대를 먼저 적고** 결과와 비교한다.

## 11. 기록 계획

### Issue (실험 가치가 있는 것만)

| 제목(제안) | 종류 | 스텝 |
| --- | --- | --- |
| `[2단계] [비교 실험] 목록 인덱스 단계별 비교(없음→단일→복합→커버링)` | 비교 실험 | 2-C-2 |
| `[2단계] [비교 실험] OFFSET 깊이에 따른 페이지네이션 성능 비교` | 비교 실험 | 2-D-1·2 |
| `[2단계] [비교 실험] 전체 COUNT와 제한 COUNT` | 비교 실험 | 2-D-3 |
| `[2단계] [비교 실험] PK 전략 4종(AUTO_INCREMENT, UUID v4, UUID v7, Snowflake)` | 비교 실험 | 2-C-4 |
| `[2단계] [비교 실험] 1,000만 건 테이블 인덱스 추가(Online DDL)의 소요 시간과 쓰기 영향` | 비교 실험 | 2-C-3 |
| `[2단계] [비교 실험] LIKE와 FULLTEXT(ngram) 검색 비교` | 비교 실험 | 2-E-2 |
| `[2단계] [비교 실험] Tomcat 스레드 수와 가상 스레드` | 비교 실험 | 2-F-2 |
| `[2단계] [장애 훈련] 느린 목록 쿼리로 커넥션 풀 고갈` | 장애 훈련 | 2-F-1 |
| (선택) `[2단계] [안티패턴] 목록 N+1` | 의도적 안티패턴 | 2-B-3 |

### ADR (1단계가 012까지이므로 이어서)

| ADR | 주제 | 결정 스텝 |
| --- | --- | --- |
| 013 | 스키마 관리: 직접 DDL, `validate`, 적용 방식 | 2-A-1 |
| 014 | `article` 목록 인덱스 설계 | 2-C-2 |
| 015 | 페이지네이션 방식(커버링 서브쿼리, 제한 COUNT, 커서) | 2-D |
| 016 | 쿼리 타임아웃과 풀 정책 | 2-F-1 |
| (보강) | [ADR-004](ADR-004-Snowflake-Id)에 PK 전략 4종 **실측 결과** 추가 | 2-C-4 |

### 그 밖의 산출물

- [아키텍처 진화 기록](Architecture-Evolution)에 2단계 스냅샷, `Step-2-Capacity`(제안): 목록 API 상한·인덱스 크기·적재 시간, 런북, 데이터셋 `ds-v1a` 보관 기록.
- 트랜잭션 실험 트랙의 2단계 행 채우기.
- 0단계 용량 계산의 "이후 단계 API 상한 추정" 표를 실측으로 갱신.

## 12. 자가 점검 질문 (마무리 때 보지 않고 답한다)

1. 1,000만 건 목록 쿼리가 느린 이유를 `EXPLAIN ANALYZE`의 어느 값으로 증명하는가? 인덱스 4단계에서 무엇이 어떻게 바뀌었는가?
2. 복합 인덱스 `(board_id, article_id DESC)`가 정렬을 없애는 원리는? 커버링 인덱스는 왜 더 빠르고 어떤 비용이 있는가? 왜 `TEXT`를 넣을 수 없는가?
3. OFFSET이 깊어질수록 느려지는 이유와, 커버링 서브쿼리·커서가 각각 그것을 어떻게 피하는가? 커서의 한계는?
4. 전체 `COUNT(*)`가 대용량에서 비싼 이유와 제한 COUNT의 트레이드오프는?
5. N+1은 어떻게 발생하고, ID 참조 구조에서 어떻게 해결했는가?
6. REPEATABLE READ와 READ COMMITTED의 차이를 두 세션 실험 결과로 설명한다. `readOnly`가 하는 일은?
7. `LIKE '%kw%'`가 인덱스를 못 쓰는 이유와 FULLTEXT(ngram)의 비용은?
8. 느린 쿼리 하나가 전체 API를 멈추게 하는 경로(풀 → Tomcat 스레드)를 0단계 MySQL 중단 훈련과 비교해 설명한다. 쿼리 타임아웃·풀 대기 타임아웃·`KILL QUERY`의 역할은?
9. 가상 스레드로 바꿔도 풀 10개가 상한인 이유는?
10. 무작위 PK(UUID v4)가 클러스터드 인덱스에 미치는 영향을 측정 결과로 설명한다.

## 13. 완료 조건과 단계 마무리

**완료 조건**

- [ ] 1,000만 건에서 목록 API(1~10페이지)가 결정 ⑤의 p99 목표 안에 들어온다(서버 히스토그램, 호스트 사양 기록).
- [ ] 인덱스 설계 근거를 ADR로 남겼다(ADR-014).
- [ ] 재현한 문제(N+1, 풀 고갈, 인가 누락)가 테스트 또는 기록으로 남아 있다.
- [ ] Issue 8~9건, ADR 4건, 런북 1장, 용량 계산, 아키텍처 스냅샷, 데이터셋 `ds-v1a` 보관 기록.
- [ ] 자가 점검 10문항에 보지 않고 답한다.

**마무리 순서:** 기록 → PR(`[2단계] 게시글`, squash 병합, 본문은 진행한 것만 간단히) → **vault `Project/Large-Board/2단계/`** 학습 문서(0단계와 같은 형식: README + 묶음 문서 5개 안팎: 스키마와 대량 데이터 / CRUD와 N+1·트랜잭션 / 인덱스와 실행 계획 / 페이지네이션과 검색 / 풀 고갈과 스레드) → **[인수인계 §12 체크리스트](Handoff-Continue-On-Another-PC#12-단계를-끝낼-때-wiki를-최신화하는-체크리스트)대로 Wiki 최신화** → 이 세션에 3단계 착수를 알린다.

---

[← Home](Home) · [Roadmap](Roadmap) · [1단계](Step-1-Plan) · [인수인계](Handoff-Continue-On-Another-PC) · [0~5단계](Steps-0-to-5)
