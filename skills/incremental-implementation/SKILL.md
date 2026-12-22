---
name: incremental-implementation
description: "Delivers changes incrementally in thin, verifiable slices. Use when implementing any feature or change that touches more than one file, or when picking up the next task from a plan. Use when rolling a change out behind a feature flag, when you're about to write a large amount of code at once, or when a task feels too big to land in one step. | 한국어: 변경을 얇고 검증 가능한 조각으로 나눠 점진적으로 전달합니다. 파일 두 개 이상을 건드리는 기능이나 변경을 구현할 때, 계획에서 다음 작업을 집어 들 때 사용합니다. 기능 플래그 뒤로 변경을 풀어낼 때, 한 번에 많은 코드를 쓰려 할 때, 작업이 한 단계로 끝내기엔 너무 커 보일 때 사용합니다."
---

# 점진적 구현 (Incremental Implementation)

## 개요

얇은 수직 조각으로 쌓습니다 — 한 조각을 구현하고, 테스트하고, 검증한 뒤 다음으로 넓힙니다. 기능 전체를 한 번에 구현하지 마세요. 각 증분은 시스템을 동작하고 테스트 가능한 상태로 남겨야 합니다. 이 실행 규율이 큰 기능을 다룰 수 있게 만듭니다.

## 언제 쓰나

- 여러 파일을 건드리는 모든 변경을 구현할 때
- 작업 분해에서 새 기능을 만들 때
- 기존 코드를 리팩터할 때
- 테스트 전에 ~100줄 넘게 쓰고 싶어질 때마다

**쓰지 말아야 할 때:** 범위가 이미 최소인 단일 파일·단일 함수 변경.

## 증분 사이클

```
┌──────────────────────────────────────┐
│                                      │
│   Implement ──→ Test ──→ Verify ──┐  │
│       ▲                           │  │
│       └───── Commit ◄─────────────┘  │
│              │                       │
│              ▼                       │
│          Next slice                  │
│                                      │
└──────────────────────────────────────┘
```

각 조각마다:

1. **구현** — 가장 작은 완결 기능 조각을 만듭니다
2. **테스트** — 테스트 스위트를 돌립니다(없으면 테스트를 씁니다)
3. **검증** — 조각이 기대대로 동작하는지 확인합니다(테스트 통과, 빌드 성공, 수동 확인)
4. **커밋** -- 설명이 담긴 메시지로 진행을 저장합니다(원자적 커밋 지침은 `git-workflow-and-versioning` 참고)
5. **다음 조각으로 이동** — 이어서 나아가고, 처음부터 다시 시작하지 않습니다

## 조각 나누기 전략

### 수직 조각 (권장)

스택을 관통하는 완전한 경로 하나를 만듭니다:

```
Slice 1: Create a task (DB + API + basic UI)
    → Tests pass, user can create a task via the UI

Slice 2: List tasks (query + API + UI)
    → Tests pass, user can see their tasks

Slice 3: Edit a task (update + API + UI)
    → Tests pass, user can modify tasks

Slice 4: Delete a task (delete + API + UI + confirmation)
    → Tests pass, full CRUD complete
```

각 조각이 끝에서 끝까지 동작하는 기능을 전달합니다.

### 계약 우선 조각 나누기

백엔드와 프런트엔드가 병렬로 개발해야 할 때:

```
Slice 0: Define the API contract (types, interfaces, OpenAPI spec)
Slice 1a: Implement backend against the contract + API tests
Slice 1b: Implement frontend against mock data matching the contract
Slice 2: Integrate and test end-to-end
```

### 리스크 우선 조각 나누기

가장 위험하거나 가장 불확실한 조각을 먼저 다룹니다:

```
Slice 1: Prove the WebSocket connection works (highest risk)
Slice 2: Build real-time task updates on the proven connection
Slice 3: Add offline support and reconnection
```

Slice 1이 실패하면 Slice 2와 3에 투자하기 전에 알게 됩니다.

## 구현 규칙

### 규칙 0: 단순함 먼저

코드를 쓰기 전에 물으세요: "동작할 수 있는 가장 단순한 것은 무엇인가?"

코드를 쓴 뒤에는 이 점검표로 리뷰하세요:
- 더 적은 줄로 할 수 있는가?
- 이 추상화가 자기 복잡도를 벌어들이는가?
- 스태프 엔지니어가 보고 "그냥 이렇게 하지 그랬어요?"라고 할까?
- 가상의 미래 요구 사항을 위해 만드는가, 아니면 지금 작업을 위해 만드는가?

```
SIMPLICITY CHECK:
✗ Generic EventBus with middleware pipeline for one notification
✓ Simple function call

✗ Abstract factory pattern for two similar components
✓ Two straightforward components with shared utilities

✗ Config-driven form builder for three forms
✓ Three form components
```

비슷한 코드 세 줄이 시기상조의 추상화보다 낫습니다. 순진하고 분명히 맞는 버전을 먼저 구현하세요. 최적화는 테스트로 정확성이 증명된 뒤에만.

### 규칙 0.5: 범위 규율

작업이 요구하는 것만 건드리세요.

하지 말 것:
- 변경 주변 코드를 "정리하기"
- 수정하지 않는 파일의 import 리팩터하기
- 완전히 이해하지 못한 주석 지우기
- "쓸모 있어 보인다"는 이유로 스펙에 없는 기능 추가하기
- 읽기만 하는 파일의 문법 현대화하기

작업 범위 밖에서 개선할 만한 걸 봤다면 적어 두고 고치지 마세요:

```
NOTICED BUT NOT TOUCHING:
- src/utils/format.ts has an unused import (unrelated to this task)
- The auth middleware could use better error messages (separate task)
→ Want me to create tasks for these?
```

### 규칙 1: 한 번에 한 가지

각 증분은 논리적으로 한 가지를 바꿉니다. 관심사를 섞지 마세요:

**나쁨:** 새 컴포넌트를 추가하고, 기존 컴포넌트를 리팩터하고, 빌드 설정을 갱신하는 커밋 하나.

**좋음:** 변경마다 하나씩, 커밋 세 개.

### 규칙 2: 컴파일 가능하게 유지

각 증분 뒤 프로젝트는 빌드되고 기존 테스트는 통과해야 합니다. 조각 사이에 코드베이스를 무너진 상태로 두지 마세요.

### 규칙 3: 미완성 기능에는 기능 플래그

기능이 사용자에게 준비되지 않았는데 증분을 머지해야 한다면:

```typescript
// Feature flag for work-in-progress
const ENABLE_TASK_SHARING = process.env.FEATURE_TASK_SHARING === 'true';

if (ENABLE_TASK_SHARING) {
  // New sharing UI
}
```

이렇게 하면 미완성 작업을 노출하지 않고 작은 증분을 main 브랜치에 머지할 수 있습니다.

### 규칙 4: 안전한 기본값

새 코드는 안전하고 보수적인 동작을 기본으로 해야 합니다:

```typescript
// Safe: disabled by default, opt-in
export function createTask(data: TaskInput, options?: { notify?: boolean }) {
  const shouldNotify = options?.notify ?? false;
  // ...
}
```

### 규칙 5: 롤백하기 쉽게

각 증분은 독립적으로 되돌릴 수 있어야 합니다:

- 추가형 변경(새 파일, 새 함수)은 되돌리기 쉽습니다
- 기존 코드 수정은 최소이고 집중돼야 합니다
- 데이터베이스 마이그레이션에는 대응하는 롤백 마이그레이션이 있어야 합니다
- 한 커밋에서 무언가를 지우고 같은 커밋에서 대체하지 마세요 — 나누세요

## 에이전트와 함께 일하기

에이전트에게 점진적으로 구현하라고 지시할 때:

```
"Let's implement Task 3 from the plan.

Start with just the database schema change and the API endpoint.
Don't touch the UI yet — we'll do that in the next increment.

After implementing, run the repository's test and build commands to
verify nothing is broken."
```

각 증분에서 범위 안에 있는 것과 범위 밖인 것을 명확히 하세요.

## 증분 체크리스트

각 증분 뒤 저장소 자체 명령으로 확인하세요(test-driven-development 스킬의 스택 먼저 파악하기 섹션 참고):

- [ ] 변경은 한 가지를 하고, 그것을 완전히 한다
- [ ] 기존 테스트가 모두 통과한다(저장소 테스트 명령: `npm test`, `./gradlew test`, `pytest`, ...)
- [ ] 빌드가 성공한다(저장소 빌드 명령)
- [ ] 타입 검사가 통과한다, 스택에 있다면 (`npx tsc --noEmit`, `mypy`, ...)
- [ ] 린트가 통과한다(저장소 린트 명령)
- [ ] 새 기능이 기대대로 동작한다
- [ ] 변경이 설명이 담긴 메시지로 커밋됐다

**참고:** 영향을 줄 수 있는 변경 뒤에 각 검증 명령을 돌리세요. 성공한 실행 뒤에는 코드가 그 뒤로 바뀌지 않았으면 같은 명령을 반복하지 마세요 — 바뀌지 않은 코드에 다시 돌리는 건 정보를 더하지 않습니다.

## 흔한 자기 합리화

| 자기 합리화 | 현실 |
|---|---|
| "다 끝나고 한꺼번에 테스트하지 뭐" | 버그는 복리로 불어납니다. Slice 1의 버그가 Slice 2-5를 틀리게 만듭니다. 조각마다 테스트하세요. |
| "한꺼번에 하는 게 더 빨라요" | 뭔가 깨져서 바뀐 500줄 중 어디가 원인인지 못 찾을 때까지만 *빠르게 느껴집니다*. |
| "이 변경들은 따로 커밋하기엔 너무 작아요" | 작은 커밋은 공짜입니다. 큰 커밋은 버그를 숨기고 롤백을 고통스럽게 만듭니다. |
| "기능 플래그는 나중에 넣을게요" | 기능이 완성되지 않았으면 사용자에게 보이면 안 됩니다. 지금 플래그를 넣으세요. |
| "이 리팩터는 작으니 끼워 넣어도 돼요" | 기능과 섞인 리팩터는 둘 다 리뷰와 디버그를 어렵게 만듭니다. 나누세요. |
| "확실히 하려고 빌드 명령 다시 돌려볼게요" | 성공한 실행 뒤에는 코드가 그 뒤로 바뀌지 않았으면 같은 명령 반복은 아무것도 더하지 않습니다. 다음 편집 뒤에 다시 돌리세요, 안심하려고 말고. |

## 경고 신호

- 테스트를 돌리지 않고 100줄 넘게 코드를 씀
- 한 증분에 무관한 변경이 여러 개
- "이것도 금방 넣을게요" 식의 범위 확장
- 빠르게 가려고 테스트/검증 단계를 건너뜀
- 증분 사이에 빌드나 테스트가 깨진 상태
- 커밋하지 않은 큰 변경이 쌓임
- 세 번째 사용 사례가 요구하기 전에 추상화를 만듦
- "와서 하는 김에" 작업 범위 밖 파일을 건드림
- 일회성 작업을 위한 새 유틸리티 파일을 만듦
- 중간에 코드 변경 없이 같은 빌드/테스트 명령을 연달아 두 번 실행

## 검증

작업의 모든 증분을 마친 뒤:

- [ ] 각 증분이 개별적으로 테스트되고 커밋됨
- [ ] 전체 테스트 스위트가 통과함
- [ ] 빌드가 깨끗함
- [ ] 기능이 스펙대로 끝에서 끝까지 동작함
- [ ] 커밋하지 않은 변경이 남아 있지 않음

## 같이 보기

증분마다의 검증은 로컬 확인입니다. 작업이 끝났다고 선언하기 전에 프로젝트 전체의 Definition of Done을 최종 게이트로 적용하세요 — 작업과 무관하게 모든 증분이 넘어야 하는 상시 기준입니다. `references/shared/definition-of-done.md`를 보세요.
