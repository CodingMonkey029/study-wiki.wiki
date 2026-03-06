# CATALOG v.s. REPOSITORY

```yaml
- TERM: Catalog — 무엇이 가능한지 정의하는 규격·목록 집합
  USE: 생성·검증 전에 허용 범위와 타입을 고정해야 할 때
  AVOID: *실제 값·상태를 넣지 말 것*(정의와 결과 혼합 금지)
  BOUNDARY: Library vs 실행 구현; Repository vs 실제 결과 저장
  CASE: 이벤트 템플릿과 medication plan을 Catalog로 유지

- TERM: Repository — *실제로 생성된 결과*를 영속 저장하는 저장소
  USE: 정의를 참조해 만들어진 인스턴스·기록을 보관할 때
  AVOID: 정의·스키마를 넣지 말 것(역할 혼합으로 의미 붕괴)
  BOUNDARY: Catalog vs 정의 목록; Database vs 물리 저장 엔진
  CASE: 하루치 Event Instance와 DOSE_INSTANCE_TABLE을 저장
```

```pqsql
┌──────────────────────────────┐
│            CATALOG           │
│  (정의 / 규격 / 허용 범위)    │
│                              │
│  ┌────────────────────────┐  │
│  │ Event Templates        │  │
│  │  - EVENT_TYPE          │  │
│  │  - duration            │  │
│  │  - location            │  │
│  │  - fixed / variable    │  │
│  └────────────────────────┘  │
│                              │
│  ┌────────────────────────┐  │
│  │ Medication Plans       │  │
│  │  - drug_id (RX_*)      │  │
│  │  - effect_duration     │  │
│  │  - wearing_off_duration│  │
│  └────────────────────────┘  │
│                              │
│  ※ “무엇이 가능한가”만 정의  │
│  ※ 실제 데이터 없음          │  ※ 여기 바꾸면 아래가 흔들린다
└───────────────┬──────────────┘
                │  참조(read-only)
                ▼
┌──────────────────────────────┐
│          REPOSITORY          │ ※ 아래를 바꿔도 위는 안 흔들린다
│   (실제 생성된 결과 저장)     │
│                              │
│  ┌────────────────────────┐  │
│  │ Event Instances        │  │
│  │  - start_ts / end_ts   │  │
│  │  - generated / not     │  │
│  │  - 하루치 일정          │  │
│  └────────────────────────┘  │
│                              │
│  ┌────────────────────────┐  │
│  │ DOSE_INSTANCE_TABLE    │  │
│  │  - drug_id             │  │
│  │  - DI_i_TS             │  │
│  │  - 실제 복용 기록       │  │
│  └────────────────────────┘  │
│                              │
│  ※ “무엇이 실제로 생겼나”    │
│  ※ 날짜·상태·결과 포함       │
└──────────────────────────────┘
```