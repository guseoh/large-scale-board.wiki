> [!IMPORTANT]
> **2026-12-16 개편:** 이 페이지의 기존 내용은 2026-11-19 당시의 인수인계 기록이다. 현재 학습은 [Wiki Home](https://github.com/guseoh/large-scale-board/wiki), [강의 로드맵 V2](https://github.com/guseoh/large-scale-board/blob/5452b07df9c6a44b3456e289b7a394ace91d9d01/docs/LEARNING_ROADMAP.md), [학습 진행표](https://github.com/guseoh/large-scale-board/blob/5452b07df9c6a44b3456e289b7a394ace91d9d01/docs/LEARNING_PROGRESS.md), [강의·Slice 지침](https://github.com/guseoh/large-scale-board/blob/5452b07df9c6a44b3456e289b7a394ace91d9d01/docs/PROJECT_HANDOFF.md)을 우선 확인한다. 개편 [PR #11](https://github.com/guseoh/large-scale-board/pull/11)은 검토 중이다. 이전 환경·브랜치·회원 가입 진도를 현재 상태로 사용하지 않는다. 다음 수업은 C01-S01 Lombok 전환이며 최신 main과 실제 코드·검증 상태를 다시 확인한다.

---

# 인수인계: 다른 PC에서 이어서 진행하기

> 작성 2026-11-19 · 대상: 이 프로젝트를 **다른 PC, 새 AI 세션**에서 이어가는 사람(미래의 나 포함)
>
> 이 페이지만 따라 하면 새 PC·새 AI 세션에서 **환경을 세우고, 지금 진행 중인 지점(1단계 1-B 마무리)부터** 이어갈 수 있다. 프로젝트의 철학과 장기 원칙은 [Home](Home)이 정본이고, 이 페이지는 **현재 상태, 새 PC 준비, 작업 규칙, 새 AI 세션 시작 방법**을 모았다. 1단계의 상세 설계와 진행표는 [1단계 상세 설계](Step-1-Plan), 전체 순서도는 [Roadmap](Roadmap)에 있다.

## 1. 반드시 기억할 세 가지

1. **AI 메모리는 PC에 묶여 있다.** 한 PC의 Claude가 기억하던 작업 규칙과 맥락은 다른 PC로 넘어가지 않는다. 그래서 7절의 **시작 프롬프트**와 8절의 **작업 규칙**이 그 역할을 한다.
2. **저장소 밖에 있는 것은 새 PC에 없다.** 커밋하지 않은 변경, `data/` 아래 대용량 파일, Docker 볼륨(Prometheus 이력)은 이동하지 않는다. (5절)
3. **현재 상태는 추측하지 않고 확인한다.** 아래 스냅샷은 작성 시점 값이다. 브랜치, PR, CI, 로컬 변경은 항상 직접 확인한다. (3절의 명령)

## 2. 현재 상태 스냅샷 (2026-11-19)

| 항목 | 상태 |
| --- | --- |
| **0단계** | **완료.** PR [#4](https://github.com/guseoh/large-scale-board/pull/4)를 squash 병합했고 `main` HEAD는 `3b8bfa6`(이 시점) |
| 0단계 기록 | ADR 7건([Decisions](Decisions)), 실험 Issue [#2](https://github.com/guseoh/large-scale-board/issues/2)·[#3](https://github.com/guseoh/large-scale-board/issues/3), [용량 계산](Step-0-Capacity), [런북](Runbook-MySQL-Down) |
| 0단계 학습 정리 | **vault 문서로 작성 완료**(5개 묶음 + README). 아래 6절 |
| **1단계 학습 설계** | 완료. vault의 [목표와 학습 커리큘럼](https://github.com/guseoh/cs/blob/main/Project/Large-Board/00.%20%EB%AA%A9%ED%91%9C%EC%99%80%20%ED%95%99%EC%8A%B5%20%EC%BB%A4%EB%A6%AC%ED%81%98%EB%9F%BC.md). 열린 결정 6개를 **모두 제안대로 확정**([Decisions](Decisions#1단계-시작에서-정한-결정-2026-11-14)) |
| **작업 분담(2026-11-19 합의)** | **1~2단계는 다른 PC**에서 진행하고 Wiki와 진행표를 최신화한다. **3단계부터는 원래의 이 채팅 세션**에서 이어서 진행한다. 3단계 이후의 `Step-N-Plan`은 **착수 직전에 이 세션에서 작성**한다 |
| **2단계 학습 설계** | 완료. [2단계 상세 설계](Step-2-Plan)(스텝 19개, 진행표) |
| **1단계 구현** | **진행 중(2026-11-19 갱신).** 1-A(시간·`BaseEntity`·`Member`·ID 문자열화) 완료, 1-B-3(트랜잭션 실험) 완료, **1-B-1/1-B-2는 사용자의 main 코드 작성 대기**. 상세는 [Step-1-Plan §11](Step-1-Plan#11-구현-기록-1-a1-b) |
| 1단계 브랜치·PR | 1-A와 1-B 일부는 PR [#5](https://github.com/guseoh/large-scale-board/pull/5)로 `main`에 병합(HEAD `5631212`). **1-B 이어서 하는 브랜치는 `phase/1b-signup`**(main에서 분기) |
| 테스트 개수 | main 병합 시점 **72개 통과**. 1-B 정답을 모두 적용하면 **86개**(아래 4절의 보류 테스트 4개 포함) |
| **작업 PC(2026-11-19 합의)** | 1-B부터 남은 1단계는 **다른 PC**에서 이어서 진행한다. 새 PC 준비는 §5, 1-B 시작 순서는 §4.1이다. 1-B 테스트 4개는 `phase/1b-signup` 브랜치에 있다(main 코드가 없어서 그 전까지 컴파일되지 않는다) |
| **작업 분담(현재)** | 이 채팅(Claude Code)에서 **사용자가 `src/main`을 직접 작성**하고 **AI가 테스트·스크립트·측정 도구를 작성**한다. AI는 정답 코드와 이유를 보여 준다(§8.1) |
| 저장소 `README.md`·`docs/` | **과거(Phase 0~13, Pure Java 시절) 문서**다. 지금 기준이 아니다. 기준은 이 Wiki다. 1단계 마무리 때 동기화한다 |

## 3. 상태를 직접 확인하는 명령

```powershell
git fetch origin
git status -sb                      # 현재 브랜치와 로컬 변경
git branch -a                       # phase/1-member-auth 존재 여부
git log --oneline -5 origin/main    # main HEAD (3b8bfa6 이후가 있으면 그 이후 변경 확인)
gh pr list --state all --limit 5    # PR 상태 (gh CLI가 있을 때)
gh issue list --state all --limit 10
```

## 4. 다음에 정확히 무엇을 하나

**지금 지점: 1단계 1-B(가입과 비밀번호) 마무리 → 1-C.** 진행표는 [Step-1-Plan §2](Step-1-Plan#2-진행표-이-표를-갱신한다), 결과·수치는 [§11](Step-1-Plan#11-구현-기록-1-a1-b).

### 4.1 1-B 이어서 하는 법

1. 브랜치를 받는다. 보류 테스트 4개가 이 브랜치에 들어 있다. main 코드가 없어서 아직 컴파일되지 않는 것이 정상이다.

   ```powershell
   git fetch origin
   git switch phase/1b-signup           # 로컬에 없으면 git switch -c phase/1b-signup origin/phase/1b-signup
   ```

2. (참고) 이 브랜치는 PR 없이 작업 브랜치로만 쓴다. main에 병합하는 것은 1-B 가입 API 코드가 모두 통과한 뒤 한 번만 한다.

3. **사용자가 main 코드 5개를 작성한다**(`PasswordEncoderConfig`와 `spring-security-crypto` 의존성은 이미 있다). 정답 코드와 설명은 [Step-1-Plan §11.4](Step-1-Plan#114-1-b-가입-api-정답-코드)에 있고, 채팅에서도 같은 코드를 보여 준다. 아직 없는 파일:

   | 파일 | 역할 |
   | --- | --- |
   | `member/domain/MemberErrorCode.java` | `MEMBER_EMAIL_DUPLICATED`(409), `MEMBER_INVALID_PASSWORD_POLICY`(400) |
   | `member/domain/PasswordPolicy.java` | 8자 이상, UTF-8 72바이트 이하 |
   | `member/application/MemberSignUpService.java` | `saveAndFlush` + UNIQUE 위반 변환 |
   | `member/api/SignUpRequest.java` | Bean Validation, `toString`에서 비밀번호 가림 |
   | `member/api/MemberController.java` | `POST /api/v1/members` → 201 |

4. 실행한다(앞의 `:`를 꼭 붙인다). 끝에 전체를 한 번 돌린다.

   ```powershell
   ./gradlew.bat :test --tests '*member*' --tests '*txlab*'
   ./gradlew.bat test            # 전체 86개 통과가 기대값
   ```

5. 통과하면 PR을 올려 병합하고 **1-C(Spring Security 필터 체인, 401/403을 `ProblemDetail`+`traceId`로 통일)**로 넘어간다. 1-C에서 `starter-security`가 들어오면 가입 API 테스트가 인증 때문에 막히므로, 가입 경로를 허용하는 설정이 같이 필요하다(Step-1-Plan §7 1-C).

> 이 지점을 **다른 PC에서 이미 진행했다면** 커밋·푸시하지 않은 변경은 여기에 없다. 3절 명령으로 원격 브랜치와 PR을 먼저 확인한다.

### 4.2 1-B 이후의 순서

1-C(필터 체인, 401/403) → 1-D(JWT, Refresh 회전, 재사용 탐지, 로그아웃) → 1-E(인가, `/members/me`, 테스트 정리) → 1-F(100만 건 데이터, BCrypt 10·12·14, `email` 인덱스, 로그인 폭주·Refresh 탈취 훈련). **측정 스크립트(datagen, k6)와 모든 테스트는 AI가 작성하고 설명**하며, 사용자는 main 코드를 작성한다. 단계가 끝나면 §12 체크리스트로 이 Wiki와 vault, 저장소 README를 갱신한다.

## 5. 새 PC 준비

### 5.1 설치할 것

| 도구 | 버전·메모 |
| --- | --- |
| Git | 최신. Windows면 Git for Windows(Git Bash 포함) |
| **JDK 21** (Temurin 권장) | **반드시 설치되어 있어야 한다.** Gradle 툴체인이 JDK 21을 찾는다(저장소는 자동 내려받기 설정이 없다). 기본 `java`가 25 같은 다른 버전이어도 21만 설치되어 있으면 빌드된다 |
| Docker Desktop | 최신. WSL2 백엔드 권장. **메모리 6GB, CPU 4코어 이상을 권장**(우리 제안값. MySQL 2코어·1.5GB, k6 2코어·1GB 제한이 걸려 있다) |
| PowerShell 7 | `scripts/*.ps1`이 `#Requires -Version 7`이다 |
| IDE | IntelliJ IDEA(Lombok 플러그인과 annotation processing 켜기) |
| `gh` CLI (선택) | PR·Issue 확인용 |
| k6 | **설치하지 않는다.** Docker 컨테이너로 실행한다(`docker compose --profile loadtest run --rm k6 ...`) |

Gradle은 저장소의 **래퍼**(`gradlew`, 버전 9.5.1)를 쓰므로 따로 설치하지 않는다.

### 5.2 내려받고 검증

```powershell
git clone https://github.com/guseoh/large-scale-board.git
cd large-scale-board
docker compose up -d --wait          # MySQL(3310), exporter, Prometheus(9090), Grafana(3000)
./gradlew.bat test                    # 전체 테스트. Testcontainers가 MySQL 컨테이너를 따로 띄운다 (Docker 필수)
./gradlew.bat :bootRun                # 앱: 요청 8081, 관리(지표) 8082. 반드시 ':'를 붙인다
```

다른 터미널에서:

```powershell
Invoke-RestMethod http://localhost:8081/api/v1/ping        # {"status":"UP"}
Invoke-RestMethod http://localhost:8081/api/v1/ping/db     # DB 경유
(Invoke-WebRequest http://localhost:8082/actuator/prometheus).Content.Substring(0,200)
```

Grafana(`http://localhost:3000`, 로그인 없음)에 대시보드 3개(애플리케이션, MySQL, k6)가 떠 있고, Prometheus Targets(`http://localhost:9090/targets`)에서 `board-app`, `mysql`이 UP이면 환경이 정상이다.

### 5.3 로컬 포트

| 포트 | 용도 |
| --- | --- |
| 8081 | 앱(요청) |
| 8082 | 앱(관리·지표). 요청 스레드가 고갈돼도 지표를 수집하려고 분리([ADR-007](ADR-007-DB-Timeouts-and-Management-Port)) |
| 3310 | MySQL (호스트 → 컨테이너 3306) |
| 9090 | Prometheus |
| 3000 | Grafana |

### 5.4 새 PC의 측정 수치는 이전과 다르다

0단계의 기준선(DB 왕복 약 0.9ms, 풀 10개에서 초당 약 3,000건 포화, 최대 약 4,200건/초)은 **그 PC의 값**이다. 앱, k6, Docker VM이 한 장비의 CPU를 나눠 쓰는 구성이라 장비가 바뀌면 수치가 바뀐다.

- 단계 안에서 **같은 PC로 전후를 비교**한다. PC를 바꿔 이어가면 **기준선을 다시 잰다**([0단계 용량 계산](Step-0-Capacity)의 절차).
- 실험 기록에 **호스트 사양과 측정 전 호스트 CPU**를 적는다.
- 재측정 최소 절차: `docker compose --profile loadtest run --rm k6 run --tag testid=ping-100 -e RATE=100 -e DURATION=1m /scripts/scenarios/ping.js` 로 워밍업 후 `/ping`, `/ping/db`를 각각 초당 2,000건 3분 × 3회.

## 6. 저장소 밖에 있는 자료

| 자료 | 위치 | 새 PC에서 |
| --- | --- | --- |
| 학습 정리 문서(0단계 5개 묶음, 1단계 커리큘럼) | **vault 저장소** [guseoh/cs](https://github.com/guseoh/cs)의 `Project/Large-Board/` | 아래 6.1 |
| `data/csv`(724MB), `data/snapshots/ds-v0`(202MB), `data/h01`, `data/drill` | Git에 **없다**(`.gitignore`) | **1단계에는 필요 없다.** 2단계부터 데이터셋이 필요할 때 재생성하거나 복사한다(아래) |
| Prometheus 시계열, Grafana 상태 | Docker 볼륨(로컬) | 새로 쌓인다. 대시보드·알림 규칙은 파일이라 그대로 복원된다 |
| AI 메모리 | 각 PC의 Claude 로컬 | 7절 프롬프트로 대체 |

**데이터셋이 필요해지면**

- **재생성:** 시드 `20261111`이면 같은 데이터가 만들어진다(100만 건 CSV의 SHA-256 `08b4ffb9…`로 확인했다). `./scripts/h01.ps1 -Rows 1000000 -Methods D -Repeat 1`로 적재한 뒤 `./scripts/snapshot.ps1 -Version ds-v0 -Seed 20261111 -Note '...'`.
- **복사:** 이전 PC의 `data/snapshots/ds-v0.tar.gz`와 `ds-v0.manifest.md`를 가져와 `./scripts/restore.ps1 -Version ds-v0`. **같은 MySQL 이미지 태그(8.4.11)에서만** 복원된다.
- 1단계의 회원 100만 건 데이터는 datagen에 `member` 생성기를 추가해 만든다(1-F).

### 6.1 vault(Obsidian) 연결

```powershell
git clone https://github.com/guseoh/cs.git        # Obsidian에서 이 폴더를 Vault로 연다
```

- vault는 Obsidian Git 플러그인이 **15분마다 자동 동기화**한다. 다른 PC로 이동하기 전에 수동 동기화를 한 번 실행하고, 새 PC에서는 작업 전에 Pull한다.
- **같은 노트를 두 PC에서 동시에 편집하지 않는다.** 충돌은 `reset --hard`나 강제 푸시로 해결하지 않는다(vault의 `.github/OBSIDIAN_SYNC.md`).
- 이 프로젝트의 문서 위치: `Project/Large-Board/README.md`(지도), `00. 목표와 학습 커리큘럼.md`, `0단계/`(README + A~E 5개 문서 + `assets/`). 단계 마무리 때 `1단계/`가 같은 형식으로 생긴다.
- vault는 **공개 저장소**다. 비밀번호·토큰·개인정보를 쓰지 않는다.

## 7. 새 AI 세션 시작 프롬프트 (복사해서 붙여넣기)

```text
large-scale-board 프로젝트를 이어서 진행한다. 아래 순서로 먼저 파악해라.

1. GitHub Wiki(https://github.com/guseoh/large-scale-board/wiki)에서 Home, Handoff-Continue-On-Another-PC,
   Step-1-Plan, Roadmap을 읽는다. (정본)
2. vault 저장소 guseoh/cs의 Project/Large-Board/00. 목표와 학습 커리큘럼.md 와 0단계/README.md를 읽는다.
3. 현재 상태는 과거 채팅으로 추측하지 말고 git(브랜치, 로컬 변경, 로그)과 PR·Issue로 직접 확인한다.
4. Wiki의 "8. 작업 규칙"을 그대로 따른다. 특히 아래를 지킨다.
   - 1단계부터 코드 구현과 학습은 이 채팅에서 진행한다. **`src/main`은 내가 직접 작성**하고, 너는 정답 코드와 짧은 이유를
     코드 바로 아래 설명으로 보여 준다. **테스트 코드·스크립트·측정 도구는 네가 작성**하고 설명한다. 내 `src/main`은 요청 전에는 수정하지 않는다.
   - 속도: 묶음 단위로 빠르게 진행한다(묶음 중에는 해당 테스트만, 묶음 끝에 전체 `gradlew test` 한 번). 깊은 설명은 내가 물을 때만 한다.
   - Lombok을 쓰고 최신·실무 스타일로 작성한다.
   - 설명은 구체적으로: 왜 필요한가, 내부에서 어떻게 동작하는가, 대안과 비용, 이 설계가 틀리는 조건, 그리고 확장 개념까지 보강한다.
   - 제시하는 코드는 내 저장소 복사본(임시 폴더)에서 먼저 실행해 검증한 뒤 준다.
   - 커밋·푸시·PR은 내가 시킬 때만 한다.
   - 한국어로, Windows PowerShell 기준으로 안내한다.
현재 지점은 Wiki Handoff 페이지 2절·4절과 Step-1-Plan §11.1에 적혀 있다. 지금 상태가 그와 다른지 확인하고, 어디서부터 이어갈지 먼저 알려줘.
```

## 8. 작업 규칙 (정본 요약)

이전 PC의 AI 메모리에 있던 내용과 Wiki Home의 운영 기준을 합친 것이다. 충돌하면 [Home](Home)이 이긴다.

### 8.1 역할

| AI | 사용자 |
| --- | --- |
| 요구사항, **정답 코드**, 설계 이유, 대안과 비용, 이 설계가 틀리는 조건, **확장 개념** 제시 | 코드를 옮겨 적으며 직접 구현·실행하고 결과(로그, SQL, 지표)를 붙인다 |
| 실험 스크립트와 예상 결과 제공, 결과 해석 | 실험을 직접 돌리고 같은 조건으로 재측정, Issue·Wiki에 정리 |
| 단계 마무리 학습 문서 작성 | 검토하고 다음 단계 진입을 최종 판단 |

- **1단계부터는 이 채팅에서 구현과 학습을 함께 진행**한다(2026-11-14 결정). 이전 문서에 "AI가 파일을 직접 작성"하는 방식은 **0단계에만 해당**했다.
- **2026-11-19 조정(1-A 진행 중 합의):** 사용자는 **`src/main`만** 직접 작성한다. **테스트 코드, 스크립트, 성능 측정 도구는 AI가 작성**하고 설명한다. 정답 코드는 처음부터 보여 주고, 설명은 각 코드 바로 아래에 짧게 붙인다(모르는 부분만 사용자가 질문). 진도는 묶음 단위로 빠르게 간다.
- AI는 **`src/main`을 사용자 요청 없이 수정하지 않는다.**

### 8.2 설명 방식

1. 왜 필요한가 → 2. 현재 시스템에서의 역할 → 3. 핵심 개념과 동작 원리 → 4. 코드가 실제로 어떻게 흐르는가 → 5. 제약, 대안, Trade-off → 6. 구현 → 7. **확장 개념**.
2. **주장은 실행으로 확인한다.** 코드와 "이렇게 동작한다"는 설명은 저장소 복사본에서 먼저 돌려 본 것만 단정한다. 라이브러리 버전이 다르면 동작이 달라질 수 있다(예: Hibernate 6.2의 시간 저장 방식 변화).
3. 사용자가 이미 이해한 개념은 반복하지 않는다. 그러나 현재 문제의 핵심이면 더 깊게 다시 연결한다.

### 8.3 한 스텝의 진행 순서

```text
AI: 목표 · 개념 · 코드 · 실행 방법 · 기대 결과 · 확장 개념
사용자: 입력 → 실행 → 결과 보고
AI: 결과 해석 → 다음 스텝   (막히면 에러 원문을 붙여 원인부터 찾는다)
```

### 8.4 Git·기록

- 단계당 브랜치 하나(`phase/N-...`), 단계가 끝나면 PR 하나를 **squash 병합**한다. 이름은 [Roadmap](Roadmap#브랜치-이름).
- PR 본문은 "진행한 것"만 **간단하게** 쓴다. Issue는 **실험 가치가 있을 때만**(제목 `[N단계] [실험 종류] 제목`, [템플릿](Experiment-Record-Template)). 일반 CRUD 구현은 Issue로 만들지 않는다.
- 커밋·푸시는 사용자가 시킬 때만 한다. 커밋은 의미 단위로 쪼갠다.
- **단계 마무리**: 기록(Issue, ADR, 스냅샷, 용량 계산, 런북) → **vault 학습 문서** → 다음 단계. vault 문서가 학습 정리의 정본이다(채팅 강의로 끝내지 않는다).

### 8.5 측정 규칙 (0단계에서 정한 것)

- 주 지표는 **서버 히스토그램**이다(k6 p99는 흔들린다). k6는 실패율과 `dropped_iterations`를 본다.
- 한 번에 변수 하나, 같은 데이터셋·부하, **워밍업 후 3회 중앙값**.
- 측정 때 **호스트 CPU를 기록**하고 IDE 인덱싱·브라우저를 줄인다.
- 장애 훈련은 **주입 → 탐지 → 영향 → 완화·복구 → 재발 방지**, 런북 한 장.
- 재현한 문제는 **실패하는 테스트로 먼저 고정**한 뒤 고친다.

### 8.6 문서 품질 규칙 (vault 학습 문서)

- 코드를 그대로 인용하고 **이유**를 적는다. 한국 기업·개인 블로그와 공식 문서를 근거로 쓰고, 블로그의 **오래되거나 부정확한 부분**을 표시한다.
- 외부 이미지는 **복사하지 않고 링크+출처**, 적합한 것이 없으면 Mermaid/SVG를 직접 그린다.
- Mermaid는 파싱을 검증하고, 외부 링크는 응답을 확인한다.

### 8.7 안전

- Wiki와 vault, 코드 저장소는 **공개**다. 비밀번호, 토큰, 개인정보를 쓰지 않는다(로컬 실험용 기본 계정 값은 `compose.yaml`에만 있다).
- 이 프로젝트는 **배포하지 않는다**. 모든 실행은 로컬 Docker Compose다.

## 9. PC를 오갈 때의 규칙

1. **끝낼 때**: 작업을 커밋하고 푸시한다. 미완성이면 `wip:` 커밋으로 브랜치에 올려도 된다(squash 병합이라 이력이 정리된다). vault는 수동 동기화를 한 번 실행한다.
2. **시작할 때**: `git fetch` 후 3절 명령으로 상태를 본다. 브랜치를 pull한다. vault도 Pull한다.
3. **같은 브랜치를 두 PC에서 동시에 작업하지 않는다.**
4. 한 PC에서 시작한 **스텝은 그 PC에서 끝내거나**, 스텝 중간이면 어디까지 했는지 한 줄로 [1단계 진행표](Step-1-Plan#2-진행표-이-표를-갱신한다)에 적는다.
5. 새 AI 세션에는 7절 프롬프트를 붙이고, 진행표의 "마지막 완료 스텝"을 알려 준다.

## 10. 문제가 생기면 (Windows에서 겪은 것)

| 증상 | 원인과 해결 |
| --- | --- |
| `./gradlew bootRun`이 두 프로젝트를 모두 실행하려 한다 | 같은 이름의 작업이 `datagen`에도 있다. **`:bootRun`**(앱만) 또는 `:datagen:bootRun`을 쓴다 |
| `./gradlew test --tests ...`가 `:board-id:test FAILED`로 끝난다 | 필터에 맞는 테스트가 없는 하위 프로젝트에서 실패한다. **`:test --tests ...`**로 루트만 지정 |
| 테스트가 Docker 관련 오류로 실패 | Docker Desktop이 켜져 있어야 한다(Testcontainers). 첫 실행은 이미지 내려받기로 느리다 |
| MySQL 설정(`board.cnf`)이 적용되지 않는다 | Windows 바인드 마운트의 파일 권한(777)을 MySQL이 무시한다. compose가 기동 때 복사하며 권한을 바꾼다. **`docker compose up -d`로 다시 시작**하면 반영된다 |
| Git Bash에서 k6 실행 시 `/scripts/...` 경로 오류 | `MSYS_NO_PATHCONV=1`을 앞에 붙이거나 PowerShell을 쓴다 |
| 포트 충돌(8081, 8082, 3310, 9090, 3000) | 다른 프로세스를 끄거나 환경 변수(`SERVER_PORT`, `MANAGEMENT_PORT`, `DB_PORT`)로 바꾼다. Prometheus 타깃 주소도 맞춘다 |
| `*.ps1`이 실행되지 않는다 | PowerShell 7인지 확인(`$PSVersionTable`). 실행 정책 때문이면 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| 줄바꿈 경고(LF/CRLF) | Windows의 `core.autocrlf=true`와 관련된 정상 경고다. 파일을 일괄 변환하지 않는다 |
| 앱이 시작은 되는데 테스트/실행의 시각이 9시간 어긋난다 | 1단계 1-A-1의 주제다. 발생 시각은 `Instant`로 다룬다([Step-1-Plan §5](Step-1-Plan#5-1-a-1-시간-문제-탐침-진행-중)) |

## 11. 이어갈 준비가 됐는지 점검

- [ ] `git status -sb`로 현재 브랜치와 로컬 변경을 확인했다.
- [ ] `./gradlew.bat test`가 통과한다.
- [ ] `/api/v1/ping/db`가 200이고 Grafana에 대시보드 3개가 보인다.
- [ ] vault를 클론해 Obsidian에서 `Project/Large-Board/README.md`가 열린다.
- [ ] 새 AI 세션에 7절 프롬프트를 붙였고, AI가 **현재 지점을 먼저 보고**했다.
- [ ] [1단계 진행표](Step-1-Plan#2-진행표-이-표를-갱신한다)의 "마지막 완료 스텝"을 확인했다.

## 12. 단계를 끝낼 때 Wiki를 최신화하는 체크리스트

> **왜 필요한가.** 1~2단계는 다른 PC에서 진행하고, 3단계부터는 이 채팅 세션이 이어받는다. 이 세션은 **Wiki만 읽고 상태를 파악**하므로, 단계를 끝낼 때마다 아래를 **모두** 갱신해야 한다. 빠지면 다음 세션이 오래된 정보로 시작한다.

**단계 N을 끝낼 때(PR 병합 직후):**

| # | 갱신할 것 | 내용 |
| --- | --- | --- |
| 1 | `Step-N-Plan` 진행표 | 모든 스텝 ✅, 날짜·메모, "마지막 완료 스텝", §11 Issue·ADR 표에 **실제 링크와 번호** |
| 2 | [Roadmap](Roadmap#진행-현황) | 진행 현황 행(상태 ✅, PR 번호, 병합일), 진행 상황 문장 |
| 3 | [Home](Home) §15 | 완료 항목에 단계 N 추가, **다음 진행 지점** 교체 |
| 4 | 이 페이지 §2 스냅샷, §4 다음에 할 일 | main HEAD 해시, 단계 N 완료, 다음 지점(예: 3단계 착수 전) |
| 5 | [Architecture-Evolution](Architecture-Evolution) | 단계 N 스냅샷(아키텍처 변화), ADR 링크, 용량 계산 요약 |
| 6 | ADR 페이지 신규 + [Decisions](Decisions) | `ADR-0NN-...` 파일, Decisions 표에 행 추가(결정을 바꿀 때는 새 ADR을 쓰고 이 표를 고친다) |
| 7 | 용량 계산·런북 페이지 | `Step-N-Capacity`(실측), 장애 훈련 런북, [사이드바](_Sidebar) 링크 |
| 8 | 실험 Issue | 코멘트가 아니라 **본문**에 결과(템플릿), Step-N-Plan에서 링크 |
| 9 | vault 학습 문서 | `Project/Large-Board/N단계/` + vault `Project/Large-Board/README.md` 표의 상태 갱신 |
| 10 | 설계가 **바뀐 점** | 계획(Step-N-Plan, Steps-0-to-5)과 달라진 설계·가정·수치는 해당 페이지 상단에 "변경" 메모 |

**이 세션(3단계부터)에 돌아올 때 알려 줄 것**(Wiki에 없는 것만):

- 새 PC의 **호스트 사양**과 기준선 재측정 수치(DB 왕복, 풀 포화점)
- 계획과 달라진 결정·막혔던 지점
- 로컬에만 있는 상태(데이터셋 버전 `ds-v1a` 보유 여부, 커밋하지 않은 변경)
- 단계 N의 실험에서 **예상과 달랐던 결과**

**이 세션이 돌아왔을 때 하는 일:** (1) Wiki를 pull해 Handoff §2, `Step-1-Plan`, `Step-2-Plan` 진행표를 읽고 상태를 확인, (2) 저장소의 `main` HEAD와 병합 PR을 확인, (3) 위 전달 사항을 받아 3단계 설계를 조정, (4) **`Step-3-Plan`을 작성**한 뒤 3단계를 시작한다.

---

[← Home](Home) · [Roadmap](Roadmap) · [1단계 상세 설계](Step-1-Plan) · [2단계 상세 설계](Step-2-Plan)
