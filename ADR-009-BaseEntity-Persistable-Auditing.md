# ADR-009: 엔티티 공통 상위 클래스 `BaseEntity`, `Persistable`, JPA Auditing

> 상태: 채택 · 2026-11-19 · 1단계 1-A-2 · 근거 테스트: `AssignedIdSaveCostTest`, `BaseEntityTest`

## 배경

Snowflake ID는 **저장 전에 앱이 할당**한다([ADR-004](ADR-004-Snowflake-Id)). Spring Data JPA의 `save()`는 ID가 있으면 "이미 있는 엔티티"로 보고 `merge`를 호출하므로, **INSERT 전에 SELECT가 먼저 나간다**(0단계 H-01 A′, [Issue #2](https://github.com/guseoh/large-scale-board/issues/2)). 엔티티마다 반복하지 않도록 공통 상위 클래스가 필요했다.

## 선택

`common/jpa/BaseEntity`(`@MappedSuperclass`):

- `Persistable<Long>`를 구현하고 `isNew()`가 `@Transient` 플래그를 돌려준다. 생성 직후 `true`, `@PostPersist`·`@PostLoad`에서 `false`.
- `createdAt`, `modifiedAt`은 `Instant`([ADR-008](ADR-008-Instant-and-UTC-Datetime)).
- 시각은 **JPA Auditing**(`@CreatedDate`, `@LastModifiedDate`)으로 채우고, `DateTimeProvider`가 `Clock`에서 현재 시각을 읽어 `MICROS`로 자른다(`common/jpa/JpaAuditingConfig`).

## 시각 채우기 방식 비교

| 방식 | 평가 |
| --- | --- |
| **JPA Auditing + `Clock` 기반 `DateTimeProvider`(채택)** | 엔티티 코드가 단순하고 모든 엔티티에 일괄 적용. `Clock` 빈 하나로 테스트에서 시간 제어 |
| 생성자·메서드에서 `Clock` 주입 | 도메인이 `Clock`에 의존하게 되어 엔티티 시그니처가 복잡해진다 |

## 확인한 것 (테스트로 고정)

| 항목 | 결과 |
| --- | --- |
| 직접 할당 ID + `Persistable` 없이 `save()` | **SQL 2번**(SELECT → INSERT) — 함정으로 테스트에 남김 |
| `Persistable` 구현 후 `save()` | **INSERT 1번** |
| 상태 플래그 | 생성 직후 새 엔티티, 저장 후·조회 후 새 엔티티 아님 |
| 시각 | 저장 시 `Clock` 시각으로 채워지고 KST JVM에서도 UTC 값. 수정하면 `modifiedAt`만 바뀜 |
| 정밀도 | 저장한 값 = 다시 읽은 값(마이크로초 절단) |

SQL 문장 수는 Hibernate `Statistics`의 prepare-statement count로 센다(로그 파싱보다 안정적).

## 새로 생긴 비용과 실패 지점

- `Persistable`을 구현하지 않은 직접 할당 ID 엔티티는 `save()`마다 SELECT가 붙는다. 신규 엔티티는 반드시 `BaseEntity`를 상속한다.
- `isNew` 플래그는 영속성 컨텍스트 밖에서 만든 객체에만 의미가 있다. 같은 ID를 **다시 `save()`해 업데이트**하는 용도로는 조회 후(`@PostLoad`로 `false`) 수정하는 흐름을 지킨다.
- 대량 적재(datagen)는 JPA를 거치지 않으므로 이 규칙과 무관하다.

## 되돌릴 조건

- 엔티티가 자동 증가 ID로 바뀌는 경우(`Persistable` 불필요).

---

[← 아키텍처 진화 기록](Architecture-Evolution) · [Decisions](Decisions) · [1단계 상세 설계](Step-1-Plan)
