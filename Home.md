# large-scale-board 프로젝트 인수인계 및 학습 운영 기준

> 기준일: 2026-11-11
>
> 저장소: `guseoh/large-scale-board`
>
> 이 문서는 새 AI 세션이나 새로운 학습 세션이 기존 대화 맥락 없이도 프로젝트를 즉시 이어갈 수 있도록 만든 **프로젝트 인수인계 기준 문서**다.
>
> 로드맵의 정본은 [Roadmap](Roadmap) 페이지다(0~11단계). README의 로드맵은 이 페이지에 맞춰 동기화한다. 이 문서는 프로젝트의 방향성, 학습 철학, 설계 원칙, AI 진행 방식, Git/Issue/PR 운영 규칙, 현재 베이스라인과 다음 진행 지점을 정리한다.
>
> 2026-11-19 개정: **다른 PC에서 이어가기 위한 [인수인계 페이지](Handoff-Continue-On-Another-PC)와 [1단계 상세 설계·진행표](Step-1-Plan)를 추가**했고, 1단계부터의 진행 방식(채팅에서 구현과 학습, 확장 개념 보강)을 반영했다.
>
> 2026-11-11 개정: 14개 Phase 로드맵을 0~11단계로 재편하고, 트랜잭션 실험 트랙·테스트 전략·경량 DDD·아키텍처 진화 기록·Project Design Baseline을 추가했다. 결정의 이유는 [Decisions](Decisions)에 있다.

---

# 1. 프로젝트의 본질

`large-scale-board`는 완성된 게시판 서비스를 빠르게 만드는 프로젝트가 아니다.

또한 Redis, Kafka, Sharding, MSA 같은 기술을 많이 사용해 보는 것이 목적도 아니며, 단순히 대규모 트래픽을 체험하는 프로젝트도 아니다.

이 프로젝트의 핵심 목적은 **AI가 구현을 쉽게 대신할 수 있는 시대에도 백엔드 개발자가 시스템의 동작 원리와 문제 원인을 스스로 이해하고, 설계와 기술 선택을 판단할 수 있는 근본적인 역량을 기르는 것**이다.

이를 위해 비교적 단순한 Spring Boot + MySQL 게시판에서 출발해 시스템을 직접 설계하고 구현한다. 이후 데이터와 트래픽을 늘리면서 병목, 동시성, 데이터 정합성, 장애, 운영 문제를 의도적으로 만들고 여러 해결 전략을 비교한다.

학습 대상은 특정 기술에 한정하지 않는다.

```text
Java / JVM
Spring / Spring MVC / Spring Data JPA
JPA / Hibernate
Database / SQL / Transaction / Lock / Index
OS / Thread / Process / Memory / I/O
Network / TCP / HTTP / Connection
Concurrency
Data Structure
Cache
Messaging
Infrastructure
Observability
Distributed System
```

이 지식들을 별개의 암기 과목으로 다루기보다 **하나의 실제 시스템이 동작하고 느려지고 실패하고 확장되는 흐름 속에서 서로 연결해 이해하는 것**을 목표로 한다.

최종적으로는 다음 질문에 코드, 설계와 측정 결과를 근거로 답할 수 있어야 한다.

```text
이 시스템은 지금 어떻게 동작하는가?
왜 이 구조로 설계했는가?
현재 문제는 어느 계층에서 발생하는가?
왜 이 문제가 발생하는가?
어떤 해결 후보가 있는가?
각 후보의 장점과 비용은 무엇인가?
어떤 조건에서 하나를 선택해야 하는가?
실제 측정 결과가 설계 가정과 일치하는가?
장애가 발생하면 어디까지 전파되는가?
데이터의 유실·중복·지연·불일치 범위를 설명할 수 있는가?
AI가 제안한 구현이나 기술 선택이 이 시스템에 적합한지 검토할 수 있는가?
```

최종 아키텍처 자체보다 **단순한 구조가 왜 점점 복잡한 구조로 발전했는지 설명할 수 있는 과정**을 더 중요하게 본다.

## 프로젝트의 성격

- **학습 프로젝트다.** 포트폴리오용이 아니고, 배포하지 않는다. 모든 실행은 로컬 Docker Compose에서 한다.
- **하나의 도메인**을 키운다. "게시판 서비스 + 게시판 활동 분석(이벤트 분석)"이다. 게시판이 만드는 조회, 좋아요, 댓글 이벤트가 인기글 집계를 거쳐 분석 영역의 입력이 된다.
- 인프런 강의(`스프링부트로 직접 만들면서 배우는 대규모 시스템 설계 - 게시판`)는 구매·시청하지 않았고, **공개 목차의 주제 순서만** 참고한다. 0~7단계가 그 순서를 따르고, 1단계(인증)와 8~11단계는 확장이다.
- **바이브 코딩이 아니다.** AI가 정답 코드, 설계 이유, 대안을 주면 사용자가 직접 옮겨 구현하고, 실험을 직접 실행하고, 결과를 직접 정리한다.
- 중심은 **DB 설계, 시스템 설계, 성능 개선, 장애 대응**이다. 다만 네트워크, OS, JVM, 인프라, 테스트를 배제하지 않고 문제가 그 계층에서 드러나는 단계에서 함께 배운다.
- Spring·JPA·Security(JWT)는 선행 학습 단계를 두지 않고 구현 안에서 배운다. 배치는 [Spring·JPA 학습 배치](Spring-JPA-Learning-Map)에 있다.
- "DB 성능 측정과 개선", "장애 대응과 모니터링", "실험 후 개선"은 별도 축이 아니라 **모든 단계에 반영하는 작업 방식**이다. [상세](Performance-and-Failure-Practice)

---

# 2. 학습 깊이 기준

이 프로젝트는 구현만 빠르게 진행하지 않는다. 코드에 중요한 개념이 등장하면 왜 사용하는지와 현재 시스템에서 어떤 역할을 하는지 학습한 뒤 진행한다.

예를 들어 Spring Data JPA Query Method가 처음 등장한다면 단순히 메서드 코드만 추가하지 않는다.

다음과 같은 흐름을 현재 구현에 필요한 범위까지 이해한다.

```text
Repository가 왜 필요한가
→ Spring Data JPA가 무엇을 제공하는가
→ 구현 클래스 없이 Repository가 동작하는 이유
→ Query Method가 메서드 이름을 어떻게 해석하는가
→ JPA / Hibernate / SQL과 어떻게 연결되는가
→ 실제 실행되는 Query 확인
→ Query Method가 편리한 범위와 한계
```

하지만 모든 개념을 동일한 깊이로 파고들지는 않는다.

핵심 기준은 다음 두 가지다.

1. **현재 시스템과 코드 흐름을 이해하는 데 필요한가?**
2. **백엔드 개발자가 설계·운영·트러블슈팅에서 판단하기 위해 알아야 하는가?**

두 기준에 해당하는 내용은 충분히 깊게 학습한다.

반대로 현재 문제와 직접 관련 없는 프레임워크 내부 구현 세부사항이나 학술적 확장은 필요할 때 별도 심화 학습으로 분리할 수 있다.

예를 들어 `@Transactional`을 처음 사용할 때는 트랜잭션 경계와 Spring의 기본 동작을 이해하고 넘어간다. 이후 4단계에서 Lost Update가 실제 문제로 등장하면 Transaction, Persistence Context, Flush, MySQL Isolation Level, MVCC, Record Lock까지 다시 깊게 연결해 학습한다.

따라서 이 프로젝트의 원칙은 다음과 같다.

> 모든 것을 끝까지 깊게 파지는 않지만, 현재 문제를 설명하는 핵심 원리와 백엔드 개발자가 판단에 필요한 내용은 대충 넘어가지 않는다.

더 깊게 알고 싶은 세부 개념은 별도의 개념 학습 세션이나 자료 조사로 확장할 수 있다.

---

# 3. CS 지식 학습 방식

CS 지식을 별도 체크리스트로 억지로 삽입하지 않는다.

실제 시스템 문제에서 필요해지는 순간 연결해서 학습한다.

예를 들어 TPS가 더 이상 증가하지 않을 때 단순히 HikariCP 설정부터 바꾸지 않는다.

```text
HTTP Request
→ Tomcat Worker Thread
→ Application Code
→ HikariCP Connection 획득
→ JDBC / Socket
→ MySQL Connection
→ Query
→ Buffer Pool / Storage
```

이 흐름을 따라가면서 문제에 필요한 Thread, Blocking I/O, Socket, TCP Connection, Queue, Context Switching, Memory, Buffer 같은 개념을 학습한다.

Redis, Kafka, Load Balancer와 같은 기술도 마찬가지다. 사용법보다 먼저 해당 기술이 해결하려는 문제와 기반 원리를 이해한다.

---

# 4. 프로젝트 진행의 기본 루프

## 주제 하나의 진행 순서

1. **AI 제공:** 요구사항, 정답 코드, 설계 이유, 대안과 각 대안의 비용, 이 설계가 틀리는 조건.
2. **직접 구현:** 코드를 옮겨 적으며 실행하고, 실제 실행 SQL과 동작 흐름을 확인한다.
3. **AI 제공:** 실험 스크립트(k6, SQL, 장애 주입)와 예상 결과.
4. **직접 실행:** 실험을 돌리고 결과(지표, 실행 계획, 로그)를 AI 세션에 붙인다.
5. **AI 제공:** 결과 해석, 예상과 다른 부분의 원인, 개선 코드.
6. **직접 정리:** 같은 조건으로 재측정한 뒤 Issue와 Wiki에 기록한다.

## 단계 하나의 마무리

단계의 구현과 실험이 끝나면 다음 단계로 바로 넘어가지 않는다.

1. **기록:** Issue, ADR, 아키텍처 스냅샷, 용량 계산, 런북을 남기고 PR을 연다.
2. **학습 정리:** 그 단계에서 실제로 만난 개념(예: 0단계의 MDC, 리틀의 법칙, JDBC 배치, `Persistable`)을 `concept-learning` 스킬로 학습하고 정리한다. 깊게 이해할 주제는 "설명해줘", 복습할 주제는 "정리해줘"로 나눈다. 기간 제한은 두지 않는다.
3. 그다음 단계를 시작한다.

> 0단계는 인프라 바닥이라 예외적으로 Claude가 직접 구현·측정했다. 1단계부터는 위 "주제 하나의 진행 순서"대로 사용자가 정답 코드를 옮겨 구현한다.

## 시스템 관점의 흐름

```text
현재 단계와 시스템 상태 확인
→ 요구사항과 설계
→ 현재 구현에 필요한 개념 학습
→ 단순 구현
→ 동작 흐름 확인
→ 문제 재현
→ 측정
→ 원인 분석
→ 해결 후보의 원리 학습
→ 대안과 Trade-off 비교
→ 설계 결정(ADR)
→ 개선 구현
→ 동일 조건 재측정
→ 장애 훈련
→ 결과 해석
→ 설계 수정
```

추가 원칙:

- 기술을 로드맵에 적혀 있다는 이유만으로 미리 도입하지 않는다.
- 성능 개선 전에 현재 상태와 병목을 먼저 측정한다.
- 가능한 경우 동일 문제에 여러 해결 전략을 적용해 비교한다.
- 정상 상황만 확인하지 않고 과부하, 장애, 데이터 유실, 중복, 지연과 복구를 적극적으로 만든다.
- 평균 응답 시간만 보지 않고 TPS, p50, p95, p99, 오류율, Lock Wait, Connection Pool Wait, Consumer Lag 등 문제에 맞는 지표를 함께 본다.
- Before / After는 같은 데이터셋 버전과 같은 부하 조건에서 비교한다. 한 실험에서는 변수를 하나만 바꾸고, 각 측정은 워밍업 후 3회 반복해 중앙값을 쓴다.
- 실험은 **비교 실험, 의도적 안티패턴, 과설계 비용 실험, 장애 훈련** 네 종류로 구분하고 Issue 제목에 표시한다. 형식은 [실험 기록 템플릿](Experiment-Record-Template)이다.
- 장애 훈련은 **주입 → 탐지 → 영향 범위 확인 → 완화와 복구 → 재발 방지** 다섯 단계로 하고 런북 한 장으로 남긴다.
- 재현한 문제는 실패하는 테스트로 먼저 고정한 뒤 고친다. ([테스트 전략](Test-Strategy))
- 실패한 실험과 예상과 다른 결과도 학습 결과다.
- 단계가 끝날 때마다 **아키텍처 스냅샷, ADR, 용량 계산**을 남긴다. ([아키텍처 진화 기록](Architecture-Evolution))
- 학습 가치가 있다면 여러 기술과 접근을 폭넓게 실험할 수 있다. 하지만 모든 기술은 `왜 필요한가`, `어떻게 동작하는가`, `대안은 무엇인가`, `무슨 비용과 새로운 실패 지점이 생기는가`를 설명할 수 있어야 한다.

---

# 5. Project Design Baseline — 구현 전 프로젝트 설계

**작성과 확정을 마쳤다(2026-11-11).** 전체 내용은 [Project Design Baseline](Project-Design-Baseline)에 있다. 목적과 범위, Actor, Use Case 18개, 비즈니스 규칙 16개, 도메인 맵, 초기 데이터 모델, API 후보, 초기 아키텍처와 요청 흐름, 규모 추정과 비기능 요구사항 후보, 부하·장애 가설 12개, 0단계 작업 목록, 확정한 결정 다섯 가지로 구성된다.

## Conceptual Design과 Physical Design을 구분한다

**Conceptual Design**에서는 앞으로 존재할 도메인과 관계를 전체적으로 이해한다. 하지만 **Physical Design과 실제 구현은 현재 단계에 필요한 범위만 만든다.** 단, PK 전략(Snowflake)과 샤드 키(`board_id`, `article_id`)처럼 나중에 바꾸기 어려운 결정은 처음부터 반영한다.

```text
0단계 → 비즈니스 테이블 없음. 측정 환경과 골격만
1단계 → member, refresh_token
2단계 → board, article (직접 작성한 DDL로 전환, 인덱스 설계)
3단계 → comment (계층형 모델 비교 후 재설계)
4단계 → article_like, article_like_count (제약과 락 전략)
5단계 → article_view_count (저장 위치와 일관성 요구 재설계)
6단계 → outbox
8단계 → activity_event, activity_rollup_hourly
```

## ERD와 아키텍처는 진화하는 학습 산출물이다

초기 ERD 하나를 정답으로 확정하지 않는다. 변화마다 다음 질문을 남긴다.

```text
기존 설계는 무엇이었는가?
어떤 요구사항이나 문제가 기존 설계를 부족하게 만들었는가?
대안은 무엇이었는가?
왜 현재 설계를 선택했는가?
무슨 복잡성과 실패 가능성이 새로 생겼는가?
이 결정을 되돌릴 조건은 무엇인가?
```

이것이 이 프로젝트에서 시스템 설계를 학습하는 핵심 방식이다.

---

# 6. 참고 강의와 외부 자료 사용 방식

참고 자료:

- 인프런 공개 강의 페이지: `스프링부트로 직접 만들면서 배우는 대규모 시스템 설계 - 게시판`

이 강의는 구매하지 않았으며 **공개 목차에서 다루는 주제와 기술 범위만 참고한다.** 사용자가 원하는 것은 강의 구현을 복제하는 것이 아니라, 대규모 데이터와 트래픽을 고려할 때 어떤 문제를 발견하고 무엇을 고민하며 어떤 근거로 해결책을 선택하는지 학습하는 과정이다.

```text
Wiki Roadmap
= 프로젝트의 실제 학습 순서와 공식 범위 (README는 이 페이지에 맞춰 동기화)

인프런 공개 목차
= 0~7단계의 주제 순서 참고
```

필요한 경우 공식 문서, 기술 서적, 국내외 IT 기업 기술 블로그, 검증된 기술 블로그, 오픈소스 프로젝트와 장애 사례도 적극적으로 참고한다.

---

# 7. 전체 로드맵

전체는 0~11단계이고, 정본은 [Roadmap](Roadmap)이다. 단계별 상세는 [0~5단계](Steps-0-to-5), [6~11단계](Steps-6-to-11)에 있다.

| 단계 | 주제 | 구간 | 아키텍처 변화 |
| --- | --- | --- | --- |
| 0 | 기반과 측정 환경 | 핵심 | App → MySQL, 관측 스택과 CI 추가 |
| 1 | 회원과 인증 | 핵심 | 보안 필터 계층 추가 |
| 2 | 게시글 | 핵심 | 테이블과 인덱스 설계가 핵심 |
| 3 | 댓글 | 핵심 | 변화 없음 |
| 4 | 좋아요 | 핵심 | Nginx → App 2대 → MySQL |
| 5 | 조회수 | 핵심 | Redis 추가 |
| 6 | 인기글 | 심화 | Kafka, Outbox, 컨슈머 추가 |
| 7 | 게시글 조회 최적화 | 심화 | 쓰기 모델과 읽기 모델 분리(CQRS) |
| 8 | 활동 분석 | 심화 | 수집 → 원시 저장 → 배치 롤업 |
| 9 | 데이터 계층 확장 | 심화 | Primary·Replica, 샤드 2개 → 4개 |
| 10 | 통합 장애 훈련과 구조 회고 | 심화 | 모듈 경계 검증, 분리 후보 평가 |
| 11 | 서비스 분리와 분산 시스템 | **선택** | 게이트웨이, 서비스별 DB, 분산 트레이싱 |

- **취업 핵심 구간은 0~5단계**다. 먼저 끝내고, 6단계부터는 취업 준비와 병행한다. 11단계는 필요할 때만 진행한다.
- 코드는 학습용이지만 **Issue와 ADR은 면접에서 "문제, 측정, 대안, 결정, 결과"로 설명할 수 있는 형태**로 남긴다.
- 기존 Phase 0~13과의 대응은 [Roadmap](Roadmap#기존-phase-013과의-대응)에 있다.

---

# 8. 현재 코드 베이스라인

> **이 절은 2026-08-26 기준의 초기 상태 기록이다.** 현재 상태(0단계 완료, 1단계 시작 직전)는 [인수인계](Handoff-Continue-On-Another-PC) 2절과 [Roadmap](Roadmap#진행-현황)을 본다.

현재 `main`은 기존 비즈니스 구현을 제거하고 학습을 위한 최소 실행 환경으로 초기화한 상태다.

현재 구성:

- Java 21
- Spring Boot 4.1.0
- Gradle 9.5.1
- Spring Web MVC
- Spring Data JPA / Hibernate
- Bean Validation
- MySQL 8.4
- Docker Compose
- Actuator / Micrometer
- Testcontainers
- JUnit 5 / AssertJ
- Lombok

현재 미리 구현하지 않는 항목:

- Member / Article / Comment / Like 등의 비즈니스 도메인
- Spring Security
- Flyway
- Redis
- Kafka
- CQRS / Read Model
- Distributed Lock
- 이후 단계에서 필요해질 기술

Flyway는 현재 사용하지 않는다. 초기에는 `ddl-auto=create`로 구조를 빠르게 바꾸며 실험했지만, 대량 데이터를 적재하면 재기동 때 데이터가 지워지므로 **2단계부터 `ddl-auto=validate`와 직접 작성한 DDL 파일**로 바꾼다. 인덱스와 컬럼 타입을 직접 정하는 것이 학습 대상이기도 하다. **Flyway는 10단계의 배포 호환성 주제에서 도입한다.**


로컬 기본 포트:

```text
Spring Boot : 8081
MySQL       : 3310
```

2026-08-26 로컬 검증 완료:

- `docker compose` MySQL 기동 성공
- `docker compose ps`에서 MySQL 기동 확인
- Java 21.0.12 확인
- `JAVA_HOME = C:\Program Files\Java\jdk-21.0.12`
- `./gradlew.bat clean test` 성공
- Testcontainers 기반 테스트 성공
- Spring Boot `bootRun` 성공
- HikariCP → MySQL 연결 성공
- Hibernate / JPA 초기화 성공
- Actuator 3개 Endpoint 노출 로그 확인
- Tomcat 8081 기동 성공
- 현재 JPA Repository 0개는 의도된 초기 상태


**실행 환경 기준선은 확보됐고, Project Design Baseline도 작성·확정했다.** 현재 `main`에는 비즈니스 도메인이 아직 없으며, 다음은 [0단계 설계](Step-0-Design)에 따른 구현이다.

---

# 9. Git 브랜치 운영 규칙

기본적으로 **단계당 하나의 브랜치만 사용한다.** 단계 안의 Pagination, Index, 락 전략 등을 각각 별도 브랜치로 나누지 않는다. 브랜치 이름은 기존 `phase/` 접두사를 유지한다.

```text
main
  ↓
phase/0-foundation
  ↓ PR + merge
main
  ↓
phase/1-member-auth
  ↓ PR + merge
main
```

이름 목록:

```text
phase/0-foundation
phase/1-member-auth
phase/2-article
phase/3-comment
phase/4-like
phase/5-view-count
phase/6-hot-article
phase/7-article-read-model
phase/8-activity-analytics
phase/9-data-tier
phase/10-game-day
phase/11-service-split   (선택)
```

단계가 끝나면 PR을 통해 `main`에 병합하고 다음 단계 브랜치를 최신 `main`에서 생성한다. 대체 전략을 비교하는 짧은 실험이 꼭 필요한 경우 단기 브랜치를 사용할 수 있지만 기본 원칙은 단계당 하나다.

---

# 10. Issue 운영 규칙

Issue는 일반 CRUD 구현 기록용이 아니다. 보통 Issue를 만들지 않는 예:

```text
Article Entity 생성
Controller 구현
DTO 분리
Repository 생성
Query Method 추가
Validation 적용
일반 CRUD 구현
```

Issue는 **실험, 측정, 개선, 대안 비교와 Trade-off를 기록할 가치가 있을 때만** 만든다. 제목은 `[N단계] [실험 종류] 제목` 형식이다.

```text
[2단계] [비교 실험] OFFSET 깊이에 따른 페이지네이션 성능 비교
[2단계] [비교 실험] PK 전략 4종(AUTO_INCREMENT, UUID v4, UUID v7, Snowflake) 비교
[2단계] [장애 훈련] 느린 목록 쿼리로 커넥션 풀 고갈
[4단계] [비교 실험] 좋아요 수 증가 방식 4종(원자적 갱신, 낙관적 락, 비관적 락, Redis 락)
[5단계] [안티패턴] 조회마다 UPDATE 하는 구조의 병목
[6단계] [장애 훈련] DB 커밋 성공 / Kafka 발행 실패
[7단계] [과설계 비용] 병목이 없는 API에 캐시를 넣었을 때의 비용
```

본문 형식은 [실험 기록 템플릿](Experiment-Record-Template) 하나로 통일한다. (실험 전: 문제, 가설, 바꾸는 변수, 데이터셋, 부하, 중단 조건 / 실험 후: 결과, 해석, 비용, 결론, 고정한 테스트, AI 활용, 다음 실험)

---

# 11. PR 운영 규칙

PR은 **단계 전체 종합 기록 + main 반영 단위**다.

```text
[0단계] 기반과 측정 환경
[2단계] 게시글과 대규모 데이터베이스
[4단계] 좋아요와 동시성
[6단계] 인기글과 이벤트 기반 아키텍처
```

PR 기본 구조:

```markdown
## 학습 범위

## 주요 설계 변화
(아키텍처 스냅샷, ADR 링크)

## 주요 실험
(Issue 링크)

## 주요 결과
(용량 계산: 현재 구조의 최대 처리량과 첫 번째 병목)

## 설계 판단과 Trade-off

## 현재 한계
```

PR은 변경 파일 목록보다 **해당 단계에서 시스템이 어떻게 변했고 무엇을 이해하고 검증했는지**를 남기는 역할을 한다.

---

# 12. README / Wiki / Issue / PR 역할

```text
README
→ 프로젝트 소개와 로드맵 요약 (Wiki Roadmap과 동기화)

Wiki Home
→ 프로젝트 목적, 학습 철학, 진행 방식, 설계 원칙, 현재 상태, 새 세션 인수인계

Wiki 설계 문서
→ Roadmap, Steps, Project Design Baseline, 데이터 모델, 실험 환경, 트랜잭션 실험 트랙,
  Spring·JPA 학습 배치, 네트워크·인프라·JVM, 테스트 전략, 경량 DDD, 아키텍처 진화 기록, Decisions

Issue
→ 실험 / 측정 / 개선 / 대안 비교 / Trade-off 기록

PR
→ 단계 전체 설계·구현·실험 종합 + main 병합 기록
```

Wiki는 모든 사소한 Spring 개념을 기록하는 노트가 아니다. 채팅에서 개념은 충분히 학습하되, Wiki에는 장기적으로 시스템을 이해하는 데 가치가 있는 설계와 결과를 중심으로 남긴다.

## Wiki 문서 목록

| 페이지 | 내용 |
| --- | --- |
| [Handoff-Continue-On-Another-PC](Handoff-Continue-On-Another-PC) | 다른 PC에서 이어가기: 현재 상태, 새 PC 준비, 작업 규칙, 새 AI 세션 프롬프트 |
| [Step-1-Plan](Step-1-Plan) | 1단계 상세 설계와 진행표(스텝 단위) |
| [Step-2-Plan](Step-2-Plan) | 2단계 상세 설계와 진행표(스텝 단위) |
| [Roadmap](Roadmap) | 0~11단계 로드맵, 진행 현황, 순서도, 단계 게이트, 기존 Phase와의 대응, 브랜치 이름 |
| [Steps-0-to-5](Steps-0-to-5) | 0~5단계 상세 (구현, 설계 결정, 실험, 장애 훈련, 완료 조건) |
| [Steps-6-to-11](Steps-6-to-11) | 6~11단계 상세 |
| [Step-0-Design](Step-0-Design) | 0단계 전체 설계 (0-2~0-6, 설계 결정 19개) |
| [Project-Design-Baseline](Project-Design-Baseline) | 구현 전 설계 기준선 (확정) |
| [System-Scope-and-Data-Model](System-Scope-and-Data-Model) | 시스템 범위, PK·샤드 키·인덱스 |
| [Experiment-Environment](Experiment-Environment) | Compose 구성, 자원 제한, 데이터 생성 규칙 |
| [Performance-and-Failure-Practice](Performance-and-Failure-Practice) | DB 성능 측정 절차, 대시보드, 장애 훈련, 실험 종류 |
| [Spring-JPA-Learning-Map](Spring-JPA-Learning-Map) | Spring·JPA·Security 학습 배치 |
| [Transaction-Experiments](Transaction-Experiments) | 트랜잭션 실험 16종 |
| [Network-Infra-JVM](Network-Infra-JVM) | 네트워크, OS, JVM, 인프라 학습 배치 |
| [Test-Strategy](Test-Strategy) | 테스트 종류와 원칙 |
| [Experiment-Record-Template](Experiment-Record-Template) | 실험 Issue 형식 |
| [Code-Structure-DDD](Code-Structure-DDD) | 경량 DDD 패키지 구조와 규칙 |
| [Architecture-Evolution](Architecture-Evolution) | 스냅샷, ADR, 용량 계산 |
| [Decisions](Decisions) | 확정한 결정과 이유, 대안 |

---

# 13. AI 진행 규칙

이 프로젝트는 AI(현재는 Claude)와 함께 진행한다. AI는 단순 코드 생성기가 아니라 **백엔드 튜터 + 시스템 설계 리뷰어 + 실험 파트너** 역할을 한다. AI 코딩 에이전트에게 구현 전체를 맡기는 방식(바이브 코딩)은 쓰지 않는다.

## 역할 분담

| AI가 하는 일 | 사용자가 하는 일 |
| --- | --- |
| 요구사항 정리, **정답 코드**, 설계 이유, 대안과 각 대안의 비용, 이 설계가 틀리는 조건 제시 | 코드를 옮겨 적으며 직접 구현하고 실행한다. 실제 SQL과 동작 흐름을 확인한다 |
| 실험 스크립트(k6, SQL, 장애 주입)와 예상 결과 제공 | 실험을 직접 돌리고 지표, 실행 계획, 로그를 붙인다 |
| 결과 해석, 예상과 다른 부분의 원인, 개선 코드 제공 | 같은 조건으로 재측정하고 Issue와 Wiki에 정리한다 |
| 구현에 등장하는 Java / Spring / JPA / DB / CS / 인프라 개념 설명 | 채택하지 않은 AI 제안과 직접 검증한 방법을 Issue에 남긴다 |
| 코드 리뷰, SQL·실행 계획·로그·메트릭 해석, 병목과 장애 원인 후보 좁히기 | 로드맵의 다음 단계 진입 여부를 최종 판단한다 |
| Issue / PR / Wiki 정리 지원, 시스템 디자인 일반 해법 설명 | |

> 이전 방식(AI가 힌트를 주고 사용자가 답하며 진행, 코드를 바로 주지 않음)은 **폐기**하고 위 방식으로 대체했다.

**1단계부터의 진행 방식(2026-11-14 확정):** 코드 구현과 학습을 **이 채팅에서 한 스텝씩** 함께 진행한다. AI는 정답 코드와 함께 왜 필요한가, 내부 동작, 대안과 비용, 틀리는 조건을 구체적으로 설명하고 **확장 개념을 보강**한다. 제시하는 코드는 저장소 복사본에서 먼저 실행해 확인한 것이다. 사용자는 직접 입력·실행하고 결과를 알려 준다. AI는 사용자 요청 없이 프로젝트 소스를 수정하지 않는다. 자세한 운영은 [인수인계 §8](Handoff-Continue-On-Another-PC#8-작업-규칙-정본-요약)이다.

## 설명 순서

중요한 코드나 기술이 등장하면 다음을 연결한다. 정답 코드는 이 설명과 함께 준다.

```text
왜 필요한가
→ 현재 시스템에서 어떤 역할인가
→ 핵심 개념과 동작 원리
→ 코드가 실제로 어떻게 흐르는가
→ 주요 제약과 Trade-off와 대안
→ 구현
```

사용자가 이미 충분히 이해한 개념은 반복하지 않는다. 반대로 현재 문제를 이해하는 핵심 개념이라면 이전에 배웠더라도 더 깊은 수준으로 다시 연결할 수 있다.

## 시스템 디자인 학습

각 단계 시작 때 AI가 해당 문제의 일반적인 설계 방법(요구사항 정리, 규모 추정, 데이터 모델, 병목과 대안)을 설명하고, 단계가 끝나면 직접 만든 구조를 그 틀로 다시 설명해 본다. ([Roadmap](Roadmap)의 "대응하는 시스템 디자인 문제" 열)


## 인프라 진행 방식

인프라도 명령어 복사·붙여넣기로 진행하지 않는다.

예를 들어 Nginx나 Load Balancer를 도입한다면 먼저 다음을 이해한다.

```text
현재 요청 경로는 무엇인가
왜 이 구성 요소가 필요한가
Reverse Proxy / L4 / L7의 의미
TCP / HTTP Connection은 어디서 맺히는가
Health Check와 Traffic Routing은 어떻게 동작하는가
장애 시 요청은 어떻게 되는가
Scale-out 후 병목은 어디로 이동하는가
```

그 뒤 실제 구성 명령을 실행한다.

Windows에서 사용자가 PowerShell을 사용하고 있다면 PowerShell 문법을 우선한다. 특정 Shell을 무조건 고정하지 않는다.

---

# 14. 세션 인수인계 규칙

새 AI 세션에서 `large-scale-board`를 이어갈 때 다음 순서로 확인한다.

0. **다른 PC나 새 AI 세션이라면 먼저 [인수인계: 다른 PC에서 이어서](Handoff-Continue-On-Another-PC)를 읽고 그 7절 프롬프트로 시작한다.** (AI 메모리는 PC에 묶여 있다)
1. Wiki Home(이 문서)을 읽는다.
2. [Roadmap](Roadmap)과 현재 단계의 상세 페이지, [Project Design Baseline](Project-Design-Baseline)을 읽는다.
3. README의 로드맵이 Wiki Roadmap과 같은지 확인한다.
4. GitHub에서 현재 `main` HEAD를 확인한다.
5. 현재 단계 브랜치가 존재하는지 확인한다.
6. 열린 PR과 관련 Issue를 확인한다.
7. 현재 코드와 설정을 확인한다.
8. 과거 채팅만으로 local / branch / PR / CI 상태를 추측하지 않는다.
9. 현재 단계에서 어떤 설계·구현·실험까지 끝났는지 확인한 뒤 이어간다.

동적 상태는 항상 다시 확인한다.

- main HEAD
- 단계 브랜치 HEAD
- PR 상태
- CI 상태
- Issue 상태
- 실제 merge 여부

반면 프로젝트 철학과 장기 운영 원칙은 Wiki를 Canonical Source로 사용한다.

---

# 15. 현재 다음 진행 지점

**완료:**

- 실행 베이스라인 검증 (2026-08-26): Spring Boot 8081 → HikariCP/JPA → MySQL 3310
- 학습 설계서 확정, 로드맵 0~11단계로 재편 (2026-11-11)
- Project Design Baseline 확정 (2026-11-11, 0-1)
- 0단계 전체 설계 완료 (2026-11-11): [0단계 설계](Step-0-Design)
- **0단계 구현 완료 (2026-11-12):** 코드 골격, Snowflake, 측정 환경, 데이터 생성기, 알림과 장애 훈련, CI. 결과는 [아키텍처 진화 기록](Architecture-Evolution#0단계-기반과-측정-환경-2026-11-12-완료), 실험은 [#2](https://github.com/guseoh/large-scale-board/issues/2)(H-01 적재 방식), [#3](https://github.com/guseoh/large-scale-board/issues/3)(MySQL 중단 훈련), PR [#4](https://github.com/guseoh/large-scale-board/pull/4).

- **0단계 학습 정리 완료 (2026-11-14):** vault `Project/Large-Board/0단계/`(README + A~E 5개 문서). 1단계 학습 설계는 vault `Project/Large-Board/00. 목표와 학습 커리큘럼.md`.
- **1단계 시작 결정 6개 확정 (2026-11-14):** [Decisions](Decisions#1단계-시작에서-정한-결정-2026-11-14).

- **1단계 1-A 완료 (2026-11-19):** 시간 정책 `Instant`([ADR-008](ADR-008-Instant-and-UTC-Datetime)), `BaseEntity`·`Persistable`([ADR-009](ADR-009-BaseEntity-Persistable-Auditing)), `Member`·직접 쓴 DDL, ID 문자열화(ArchUnit R7). 1-B-3(트랜잭션 실험)도 완료. 자세한 결과는 [Step-1-Plan §11](Step-1-Plan#11-구현-기록-1-a1-b).

**다음은 1단계 1-B(가입과 비밀번호)의 마무리**다: 사용자가 가입 API의 main 코드(7개 파일)를 작성하면 이미 준비된 테스트로 검증한다. 그다음 1-C(Spring Security 필터 체인). 정확한 지점은 [인수인계 §4](Handoff-Continue-On-Another-PC#4-다음에-정확히-무엇을-하나), 진행표는 [Step-1-Plan §2](Step-1-Plan#2-진행표-이-표를-갱신한다), 2단계는 [Step-2-Plan](Step-2-Plan)이다. **작업 분담이 바뀌었다:** 1단계는 현재 이 채팅 세션(Claude Code)에서 진행 중이며, 사용자가 `src/main`을, AI가 **테스트·스크립트·측정 도구**를 작성한다(인수인계 §8). 단계 종료마다 [인수인계 §12](Handoff-Continue-On-Another-PC#12-단계를-끝낼-때-wiki를-최신화하는-체크리스트)대로 Wiki를 최신화한다.

아래는 0단계 계획(완료)이다.

**0단계 구현(완료).** 0-2~0-6의 설계는 [0단계 설계](Step-0-Design)에 한 번에 정리했고, 구현은 그 문서의 17절 순서(A 코드 골격 → B ID → C 측정 환경 → D 데이터 → E 운영 기초)로 진행한다. 0단계에는 비즈니스 테이블을 만들지 않고, 이후 모든 실험이 올라설 바닥만 만든다.

| 순서 | 만드는 것 | 확인하는 것 |
| --- | --- | --- |
| 0-1 | Project Design Baseline 검토와 Wiki 반영 (**완료**) | 규칙과 가설에 동의하는가 |
| 0-2 | 경량 DDD 패키지 골격, ArchUnit 규칙, 공통 예외 처리, 구조화 로그와 요청 추적 ID (**완료**) | 도메인 간 의존을 테스트가 막는가 |
| 0-3 | Snowflake ID 생성기 (**완료**) | 다중 스레드에서 중복이 없는가, 시간순으로 증가하는가 |
| 0-4 | Compose에 Prometheus, Grafana, mysqld-exporter 추가, MySQL 자원 제한(2코어, 버퍼 풀 512MB), k6 첫 스크립트 (**완료**) | 대시보드에서 TPS, p99, 커넥션 풀이 보이는가 |
| 0-5 | 데이터 생성기, 적재 방식 비교 실험(H-01), 데이터셋 보관과 복원 절차 (**완료**) | 같은 시드가 같은 데이터를 만드는가 |
| 0-6 | 첫 장애 훈련(MySQL 중단)과 알림 규칙, GitHub Actions (**완료**) | 장애가 어떤 지표로 보이는가 |
| 0-7 | 0단계 학습 정리 | 0단계에서 만난 개념을 설명할 수 있는가 |

**아직 반영하지 않은 것 (저장소 코드 쪽):**

- README의 로드맵을 Wiki Roadmap에 맞춰 교체
- Issue 템플릿을 [실험 기록 템플릿](Experiment-Record-Template)으로 교체
- 0~5단계(취업 핵심 구간)의 목표 종료일 정하기

---

# 16. 최종 지향점

초기 시스템:

```text
Client
→ Spring Boot
→ MySQL
```

이후 문제와 측정 결과에 의해 필요성이 확인되면 다음과 같은 구조까지 발전시킨다.

```text
Client
   ↓
Load Balancer / Gateway
   ↓
여러 Application / Service Instance
   ↓
Service-to-Service Communication
   ↓
각 서비스 DB

      ↕
    Redis

      ↕
    Kafka
      ↓
Transactional Outbox
      ↓
Consumer
      ↓
CQRS Read Model

Metrics / Logs / Trace
      ↓
Prometheus / Loki / Tempo / Grafana
```

중요한 것은 이 구조를 빠르게 완성하는 것이 아니다.

**시스템을 직접 설계하고, 필요한 개념과 CS 원리를 이해하고, 문제를 재현하고, 측정하고, 대안을 비교하고, 선택을 검증하면서 단순한 시스템이 왜 이러한 구조로 발전하는지 스스로 설명할 수 있게 되는 것**이 프로젝트의 최종 목표다.
