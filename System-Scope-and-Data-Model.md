# 시스템 범위와 데이터 모델

> 기준일: 2026-11-11 · 출처: 학습 설계서(확정본)

도메인은 "게시판 서비스 + 게시판 활동 분석" 하나다. 게시판이 만드는 조회, 좋아요, 댓글 이벤트가 인기글 집계를 거쳐 분석 영역의 입력이 된다.

| 영역 | 기능 | 도입 단계 |
| --- | --- | --- |
| 회원·인증 | 가입, 로그인, 토큰 재발급, 로그아웃, 역할 기반 인가 | 1 |
| 게시글 | CRUD, 페이지 번호 목록, 무한 스크롤 목록 | 2 |
| 댓글 | 2단계 댓글, 무한 단계 댓글, 삭제 정책 | 3 |
| 좋아요 | 좋아요와 취소, 좋아요 수 | 4 |
| 조회수 | 조회수 증가, 어뷰징 방지 | 5 |
| 인기글 | 일 단위 상위 10건 | 6 |
| 게시글 조회 | 상세 조회용 읽기 모델, 목록 캐시 | 7 |
| 활동 분석 | 행동 이벤트 수집, 작성자 통계, 운영 대시보드 | 8 |

테이블은 해당 단계에서 만든다. 다만 PK와 샤드 키는 나중에 바꾸기 어려우므로 처음부터 아래 기준으로 설계한다.

| 테이블 | PK | 샤드 키(논리) | 핵심 인덱스 |
| --- | --- | --- | --- |
| member | member_id (Snowflake) | member_id | UNIQUE(email) |
| refresh_token | token_id | member_id | UNIQUE(token_hash), (member_id) |
| article | article_id (Snowflake) | board_id | (board_id, article_id DESC) |
| comment | comment_id (Snowflake) | article_id | (article_id, path) |
| article_like | article_like_id | article_id | UNIQUE(article_id, member_id) |
| article_like_count | article_id | article_id | PK만 사용 |
| article_view_count | article_id | article_id | PK만 사용 |
| outbox | outbox_id | shard_key 컬럼 | (shard_key, created_at) |
| activity_event | (event_time, event_id) | 시간 파티션 | (article_id, event_time) |
| activity_rollup_hourly | (article_id, bucket, event_type) | article_id | PK만 사용 |

- **ID는 모두 BIGINT Snowflake.** 대안인 AUTO_INCREMENT, UUID와의 차이는 2단계에서 실측한다.
- **샤드 키는 설계만 먼저 반영한다.** 실제 DB 분리는 9단계에서 한다. 그전까지는 단일 MySQL에서 "이 쿼리가 샤드 키를 포함하는가"만 지킨다.
- **연관관계는 객체 참조 대신 ID 참조를 기본으로 한다.** 샤딩과 서비스 분리 시 조인이 깨지지 않게 하기 위해서다. JPA 연관관계 매핑은 실험 주제로만 쓴다.


---

[← Home](Home) · [로드맵](Roadmap) · [Project Design Baseline](Project-Design-Baseline)
