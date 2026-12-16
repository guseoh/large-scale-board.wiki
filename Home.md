# Large-scale Board

> Java/Spring 백엔드 실전 학습 프로젝트 · 2026-12-16 개편
>
> 새로운 C01–C18 학습 체계는 [문서 개편 PR #11](https://github.com/guseoh/large-scale-board/pull/11)에서 검토 중이다. 기존 0–11단계 자료는 과거 설계·실험 기록이며 현재 진도 지침이 아니다.

하나의 게시판을 직접 구현하고 발전시키면서 대규모 데이터 처리, 동시성, Redis, Kafka, 분산 시스템, 성능 분석 및 장애 대응을 경험한다. 기술 도입의 이유와 실제 동작, 대안의 비용을 코드와 실험으로 이해한다. 결과물 자체보다 학습 과정이 중요하다.

## 학습 시작 및 이어가기

| 문서 | 역할 |
| --- | --- |
| [Roadmap](Roadmap) | 새 로드맵 요약 및 기존 계획 연결 |
| [상세 강의 로드맵](https://github.com/guseoh/large-scale-board/blob/5452b07df9c6a44b3456e289b7a394ace91d9d01/docs/LEARNING_ROADMAP.md) | 18 Chapter · 77 Slice · 완료 기준 |
| [학습 진행표](https://github.com/guseoh/large-scale-board/blob/5452b07df9c6a44b3456e289b7a394ace91d9d01/docs/LEARNING_PROGRESS.md) | 구현 상태와 다음 작업 (개편 기준) |
| [강의·Slice 지침](https://github.com/guseoh/large-scale-board/blob/5452b07df9c6a44b3456e289b7a394ace91d9d01/docs/PROJECT_HANDOFF.md) | 파일별 완성 코드와 코드 바로 아래 해설, 실험·검증 |
| [ChatGPT 프로젝트 지침](https://github.com/guseoh/large-scale-board/blob/5452b07df9c6a44b3456e289b7a394ace91d9d01/docs/CHATGPT_PROJECT_INSTRUCTIONS.md) | 채팅용 설정 참고본 |
| [Phase 0–13 실험 기준](https://github.com/guseoh/large-scale-board/blob/5452b07df9c6a44b3456e289b7a394ace91d9d01/docs/ROADMAP.md) | 기존 상세 학습·실험·완료 기준 |

**다음 수업: C01-S01 — 현재 기준점 확인 및 Lombok 적용.** 기존 Article 생성·상세 조회 구현을 재사용한다. 시작 전에 PR 상태, 최신 main, 실제 코드·테스트와 진행표를 대조한다. 위 링크는 개편 PR의 확인된 커밋 기준이며 병합 후에는 저장소 main의 docs를 사용한다.

## 학습 운영 원칙

- AI는 완성된 권장 코드와 파일 경로를 먼저 제공하고, 각 코드 블록 바로 아래 역할·동작·설계 이유를 설명한다. 사용자는 직접 앱 코드를 작성하며 질문하고 검증한다.
- Lombok과 현대적인 Java/Spring 코드 스타일을 적용한다. JPA 연관관계·ERD 전수 학습을 위한 테이블 추가는 별도 과정으로 분리하고, 필요한 데이터 관계와 제약은 유지한다.
- 기본 구현 → 문제 재현·기준선 측정 → 대안 비교 → 동일 조건 재측정 → 결론 및 한계. 미실행 수치나 검증 결과는 기재하지 않는다.
- 포트폴리오 가치가 있거나 더 깊게 알고 싶은 주제는 [기술 블로그](https://guseoh.github.io/)에서 선택적으로 심화한다. 의무 과제나 별도 정리를 강제하지 않는다.

## 설계·실험 자료

- [Decisions](Decisions) — 과거 ADR 및 설계 결정
- [Architecture-Evolution](Architecture-Evolution) — 아키텍처 변화 기록
- [Performance-and-Failure-Practice](Performance-and-Failure-Practice) · [Experiment-Record-Template](Experiment-Record-Template) · [Test-Strategy](Test-Strategy)
- [Transaction-Experiments](Transaction-Experiments) · [Experiment-Environment](Experiment-Environment) · [Network-Infra-JVM](Network-Infra-JVM)
- 기존 실험: [대량 적재 Issue #2](https://github.com/guseoh/large-scale-board/issues/2), [MySQL 중단 Issue #3](https://github.com/guseoh/large-scale-board/issues/3), [PR #4](https://github.com/guseoh/large-scale-board/pull/4), [회원·트랜잭션 PR #5](https://github.com/guseoh/large-scale-board/pull/5)

## 이전 학습·설계 기록

이전 기록의 결과와 맥락은 보존한다. 과거 단계 번호, 기술 선택, 환경, 진행 상태는 현재 개편안의 선행 조건 또는 현재 실행 상태로 간주하지 않는다.

- [과거 Home 전체 이력](https://github.com/guseoh/large-scale-board/wiki/Home/_history)
- [0–5단계 상세](Steps-0-to-5) · [6–11단계 상세](Steps-6-to-11) · [0단계 설계](Step-0-Design)
- [Project-Design-Baseline](Project-Design-Baseline) · [System-Scope-and-Data-Model](System-Scope-and-Data-Model) · [Code-Structure-DDD](Code-Structure-DDD)
- [이전 다른 PC 인수인계](Handoff-Continue-On-Another-PC) · [1단계 진행표](Step-1-Plan) · [2단계 진행표](Step-2-Plan) · [Spring-JPA-Learning-Map](Spring-JPA-Learning-Map)

## 기록 역할

README는 프로젝트 소개와 로드맵 요약, 저장소 docs는 현재 강의·진도 정본, Wiki는 설계·실험 자료 및 인수인계의 탐색 허브다. Issue/PR은 중요한 검증 근거와 변경 이력을 보존한다. [중앙 AI Wiki](https://github.com/guseoh/cs/pull/163)는 공통 학습 방향을 기록하는 검토 PR이다.
