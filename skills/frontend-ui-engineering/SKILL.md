---
name: frontend-ui-engineering
description: "Builds production-quality, accessible, responsive user-facing UIs. Use when building or modifying interfaces and pages, creating components, implementing layouts, meeting WCAG accessibility requirements, managing state, or when the output needs to look and feel production-quality rather than AI-generated. | 한국어: 프로덕션 품질의 접근성 있고 반응형인 사용자 UI를 만듭니다. 인터페이스와 페이지를 만들거나 고칠 때, 컴포넌트를 만들 때, 레이아웃을 구현할 때, WCAG 접근성 요구를 충족할 때, 상태를 관리할 때, 결과물이 AI가 만든 티가 아니라 프로덕션 품질로 보이고 느껴져야 할 때 사용합니다."
---

# 프론트엔드 UI 엔지니어링 (Frontend UI Engineering)

## 개요

접근성 있고, 성능 좋고, 시각적으로 다듬어진 프로덕션 품질의 사용자 인터페이스를 만듭니다. 목표는 AI가 생성한 것처럼 보이는 게 아니라, 최고 회사의 디자인을 아는 엔지니어가 만든 것처럼 보이는 UI입니다. 실제 디자인 시스템 준수, 제대로 된 접근성, 신중한 인터랙션 패턴, 그리고 흔한 "AI 미학"의 부재를 뜻합니다.

## 언제 쓰나

- 새 UI 컴포넌트나 페이지를 만들 때
- 기존 사용자 화면을 고칠 때
- 반응형 레이아웃을 구현할 때
- 인터랙티브함이나 상태 관리를 추가할 때
- 시각적·UX 문제를 고칠 때

## 프로젝트에 있는 것으로 검증하기

프로젝트 자체의 테스트, 타입체크, 린트 명령을 실행하세요. 작업 확인만을 위해 프레임워크·테스트 러너·타입체커를 설치하지 마세요; 프로젝트에 없다면 [검증](#검증) 목록과 대조해 코드를 리뷰하고, 무엇을 실행하지 못했는지 말하세요.

## 컴포넌트 아키텍처

### 파일 구조

컴포넌트와 관련된 모든 것을 한곳에 모으세요:

```
src/components/
  TaskList/
    TaskList.tsx          # 컴포넌트 구현
    TaskList.test.tsx     # 테스트
    TaskList.stories.tsx  # Storybook 스토리 (쓴다면)
    use-task-list.ts      # 커스텀 훅 (상태가 복잡하다면)
    types.ts              # 컴포넌트 전용 타입 (필요하면)
```

### 컴포넌트 패턴

**설정보다 합성 선호:**

```tsx
// 좋음: 합성 가능
<Card>
  <CardHeader>
    <CardTitle>Tasks</CardTitle>
  </CardHeader>
  <CardBody>
    <TaskList tasks={tasks} />
  </CardBody>
</Card>

// 피하기: 과하게 설정된 형태
<Card
  title="Tasks"
  headerVariant="large"
  bodyPadding="md"
  content={<TaskList tasks={tasks} />}
/>
```

**컴포넌트는 집중하게:**

```tsx
// 좋음: 한 가지 일만
export function TaskItem({ task, onToggle, onDelete }: TaskItemProps) {
  return (
    <li className="flex items-center gap-3 p-3">
      <Checkbox checked={task.done} onChange={() => onToggle(task.id)} />
      <span className={task.done ? 'line-through text-muted' : ''}>{task.title}</span>
      <Button variant="ghost" size="sm" onClick={() => onDelete(task.id)}>
        <TrashIcon />
      </Button>
    </li>
  );
}
```

**데이터 조회와 표현 분리:**

```tsx
// 컨테이너: 데이터를 다룸
export function TaskListContainer() {
  const { tasks, isLoading, error, refetch, toggleTask, deleteTask } = useTasks();

  if (isLoading) return <TaskListSkeleton />;
  if (error) return <ErrorState message="Failed to load tasks" retry={refetch} />;
  if (tasks.length === 0) return <EmptyState message="No tasks yet" />;

  return <TaskList tasks={tasks} onToggle={toggleTask} onDelete={deleteTask} />;
}

// 표현: 렌더링을 다룸
export function TaskList({ tasks, onToggle, onDelete }: { tasks: Task[] } & Pick<TaskItemProps, 'onToggle' | 'onDelete'>) {
  return (
    <ul role="list" className="divide-y">
      {tasks.map(task => <TaskItem key={task.id} task={task} onToggle={onToggle} onDelete={onDelete} />)}
    </ul>
  );
}
```

## 상태 관리

**동작하는 가장 단순한 방식을 고르세요:**

```
로컬 상태 (useState)           → 컴포넌트 전용 UI 상태
올린 상태(lifted state)        → 형제 컴포넌트 2~3개 사이 공유
Context                       → 테마, 인증, 로케일 (읽기 많음, 쓰기 드묾)
URL 상태 (searchParams)        → 필터, 페이지네이션, 공유 가능한 UI 상태
서버 상태 (React Query, SWR)   → 캐싱이 있는 원격 데이터
전역 스토어 (Zustand, Redux)   → 앱 전체에 공유되는 복잡한 클라이언트 상태
```

**prop 드릴링은 3단계보다 깊게 하지 마세요.** prop을 쓰지도 않는 컴포넌트를 통해 전달하고 있다면 context를 도입하거나 컴포넌트 트리를 재구성하세요.

## 디자인 시스템 준수

### 레퍼런스가 이끄는 UI 품질

제품에 뚜렷한 시각적 방향이 필요할 때는 레이아웃을 고르기 전에 근거를 모으세요:

1. 신뢰할 수 있는 레퍼런스 카탈로그를 검색하거나 제품 팀이 준 레퍼런스를 쓰세요.
2. 관련 화면 두세 개를 연구하세요. 위계, 밀도, 내비게이션, 컨트롤, 반응형 동작, 인터랙션 상태에 대한 결정을 기록하세요.
3. 그 결정을 구현 전에 짧은 디자인 계약으로 바꾸세요. 화면의 일, 주 행동, 필요한 상태, 반응형 규칙, 거부할 패턴을 이름 붙이세요.
4. 쓸모 있는 구조는 제품 자체의 컴포넌트·토큰·콘텐츠·시각 언어로 다시 만드세요. 다른 제품의 브랜딩, 독점 텍스트, 이미지, 정확한 레이아웃을 복사하지 마세요.

레퍼런스는 템플릿이 아니라 근거로 쓰세요. 레퍼런스가 없다면 가정을 문서화하고 결과를 제품의 기존 디자인 시스템과 대조해 검증하세요.

### AI 미학 피하기

AI가 생성한 UI에는 알아볼 수 있는 패턴이 있습니다. 전부 피하세요:

| AI 기본값 | 왜 문제인가 | 프로덕션 품질 |
|---|---|---|
| 전부 보라색/인디고 | 모델은 시각적으로 "안전한" 팔레트를 기본값으로 삼아 모든 앱이 똑같아 보이게 함 | 프로젝트의 실제 색 팔레트 사용 |
| 과도한 그라디언트 | 시각적 소음을 더하고 대부분의 디자인 시스템과 충돌 | 디자인 시스템에 맞는 플랫 또는 은은한 그라디언트 |
| 전부 둥글게 (rounded-2xl) | 최대 라운딩은 "친근함"을 주지만 실제 디자인의 모서리 반경 위계를 무시 | 디자인 시스템의 일관된 border-radius |
| 흔한 히어로 섹션 | 실제 콘텐츠·사용자 필요와 연결 없는 템플릿 레이아웃 | 콘텐츠 우선 레이아웃 |
| Lorem ipsum식 문구 | 플레이스홀더 텍스트가 실제 콘텐츠가 드러낼 레이아웃 문제(길이, 줄바꿈, 넘침)를 숨김 | 현실적인 플레이스홀더 콘텐츠 |
| 사방이 과한 패딩 | 똑같이 넉넉한 패딩은 시각적 위계를 파괴하고 화면을 낭비 | 일관된 스페이싱 스케일 |
| 진부한 카드 그리드 | 균일한 그리드는 정보 우선순위와 훑어보기 패턴을 무시하는 레이아웃 지름길 | 목적이 이끄는 레이아웃 |
| 그림자 과다 | 겹친 그림자가 콘텐츠와 경쟁하는 깊이를 더하고 저사양 기기 렌더링을 느리게 함 | 디자인 시스템이 정하지 않은 한 은은하게 또는 그림자 없이 |

### 스페이싱과 레이아웃

일관된 스페이싱 스케일을 쓰세요. 값을 지어내지 마세요:

```css
/* 스케일 사용: 0.25rem 간격 (또는 프로젝트가 쓰는 것) */
/* 좋음 */  padding: 1rem;      /* 16px */
/* 좋음 */  gap: 0.75rem;       /* 12px */
/* 나쁨 */   padding: 13px;      /* 어떤 스케일에도 없음 */
/* 나쁨 */   margin-top: 2.3rem; /* 어떤 스케일에도 없음 */
```

### 타이포그래피

타입 위계를 존중하세요:

```
h1 → 페이지 제목 (페이지당 하나)
h2 → 섹션 제목
h3 → 하위 섹션 제목
body → 기본 텍스트
small → 보조/도움말 텍스트
```

제목 단계를 건너뛰지 마세요. 제목이 아닌 콘텐츠에 제목 스타일을 쓰지 마세요.

### 색

- 시맨틱 색 토큰 사용: `text-primary`, `bg-surface`, `border-default` — 생 hex 값이 아니라
- 충분한 대비 확보 (일반 텍스트 4.5:1, 큰 텍스트 3:1)
- 색만으로 정보를 전달하지 않기 (아이콘, 텍스트, 패턴도 함께)

## 접근성 (WCAG 2.1 AA)

모든 컴포넌트가 이 기준을 충족해야 합니다:

메뉴, 다이얼로그, 탭, 리스트박스, 콤보박스는 [WAI-ARIA APG 패턴](https://www.w3.org/WAI/ARIA/apg/patterns/)을 정확히 따르세요.

### 키보드 내비게이션

```tsx
// 모든 인터랙티브 요소는 키보드로 접근 가능해야 한다
<button onClick={handleClick}>Click me</button>        // ✓ 기본으로 포커스 가능
<div onClick={handleClick}>Click me</div>               // ✗ 포커스 불가
<div role="button" tabIndex={0} onClick={handleClick}    // ✓ 하지만 <button>을 선호
     onKeyDown={e => {
       if (e.key === 'Enter') handleClick();
       if (e.key === ' ') e.preventDefault();
     }}
     onKeyUp={e => {
       if (e.key === ' ') handleClick();
     }}>
  Click me
</div>
```

### ARIA 라벨

```tsx
// 보이는 텍스트가 없는 인터랙티브 요소에 라벨 붙이기
<button aria-label="Close dialog"><XIcon /></button>

// 폼 입력에 라벨 붙이기
<label htmlFor="email">Email</label>
<input id="email" type="email" />

// 보이는 라벨이 없으면 aria-label 사용
<input aria-label="Search tasks" type="search" />
```

### 포커스 관리

```tsx
// 콘텐츠가 바뀌면 포커스 이동
function Dialog({ isOpen, onClose }: DialogProps) {
  const closeRef = useRef<HTMLButtonElement>(null);

  useEffect(() => {
    if (isOpen) closeRef.current?.focus();
  }, [isOpen]);

  // 열려 있을 때 다이얼로그 안에 포커스 가두기
  return (
    <dialog open={isOpen}>
      <button ref={closeRef} onClick={onClose}>Close</button>
      {/* dialog content */}
    </dialog>
  );
}
```

### 의미 있는 빈 상태와 에러 상태

```tsx
// 빈 화면을 보여 주지 마세요
function TaskList({ tasks, onCreateTask }: { tasks: Task[]; onCreateTask: () => void }) {
  if (tasks.length === 0) {
    return (
      <div role="status" className="text-center py-12">
        <TasksEmptyIcon className="mx-auto h-12 w-12 text-muted" />
        <h3 className="mt-2 text-sm font-medium">No tasks</h3>
        <p className="mt-1 text-sm text-muted">Get started by creating a new task.</p>
        <Button className="mt-4" onClick={onCreateTask}>Create Task</Button>
      </div>
    );
  }

  return <ul role="list">...</ul>;
}
```

## 반응형 디자인

모바일 우선으로 설계하고 확장하세요:

```tsx
// Tailwind: 모바일 우선 반응형
<div className="
  grid grid-cols-1      /* 모바일: 1열 */
  sm:grid-cols-2        /* 작음: 2열 */
  lg:grid-cols-3        /* 큼: 3열 */
  gap-4
">
```

이 브레이크포인트에서 테스트하세요: 320px, 768px, 1024px, 1440px.

## 로딩과 트랜지션

```tsx
// 스켈레톤 로딩 (콘텐츠에는 스피너가 아니라)
function TaskListSkeleton() {
  return (
    <div className="space-y-3" role="status" aria-busy="true" aria-label="Loading tasks">
      {Array.from({ length: 3 }).map((_, i) => (
        <div key={i} className="h-12 bg-muted animate-pulse rounded" />
      ))}
    </div>
  );
}

// 체감 속도를 위한 낙관적 업데이트
function useToggleTask() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: toggleTask,
    onMutate: async (taskId) => {
      await queryClient.cancelQueries({ queryKey: ['tasks'] });
      const previous = queryClient.getQueryData(['tasks']);

      queryClient.setQueryData(['tasks'], (old: Task[]) =>
        old.map(t => t.id === taskId ? { ...t, done: !t.done } : t)
      );

      return { previous };
    },
    onError: (_err, _taskId, context) => {
      queryClient.setQueryData(['tasks'], context?.previous);
    },
    // 끝나면 한 번 다시 가져온다: onMutate가 진행 중이던 조회를 취소했고,
    // 목록에 결국 보여야 하는 건 추측이 아니라 서버의 사본이다
    onSettled: () => queryClient.invalidateQueries({ queryKey: ['tasks'] }),
  });
}
```

## 같이 보기

자세한 접근성 요구사항과 테스트 도구는 `references/shared/accessibility-checklist.md`를 보세요.

## 흔한 자기 합리화

| 합리화 | 현실 |
|---|---|
| "접근성은 있으면 좋은 거지" | 많은 관할권에서 법적 요구사항이고 엔지니어링 품질 표준입니다. |
| "반응형은 나중에 하지" | 반응형 디자인을 나중에 덧붙이는 건 처음부터 만드는 것보다 3배 어렵습니다. |
| "디자인이 아직 최종이 아니니 스타일은 건너뛸게" | 디자인 시스템 기본값을 쓰세요. 스타일 없는 UI는 리뷰어에게 망가진 첫인상을 줍니다. |
| "그냥 프로토타입이야" | 프로토타입은 프로덕션 코드가 됩니다. 기초를 제대로 쌓으세요. |
| "AI 미학도 당분간은 괜찮지" | 낮은 품질의 신호입니다. 처음부터 프로젝트의 실제 디자인 시스템을 쓰세요. |

## 경고 신호

- 200줄을 넘는 컴포넌트 (쪼개세요)
- 인라인 스타일이나 임의의 픽셀 값
- 에러 상태, 로딩 상태, 빈 상태 누락
- 키보드 내비게이션 테스트 없음
- 상태를 나타내는 유일한 지표가 색 (텍스트·아이콘 없는 빨강/초록)
- 흔한 "AI 룩" (보라 그라디언트, 과대한 카드, 진부한 레이아웃)

## 검증

UI를 만든 뒤에는 프로젝트 자체 도구로 확인할 수 있는 것을 확인하고, 나머지는 이 목록과 대조해 리뷰하세요. 검증만을 위해 의존성을 추가하거나 툴체인을 설치하지 마세요; 실행하지 못한 검사를 말하세요.

- [ ] 컴포넌트가 콘솔 에러 없이 렌더링된다
- [ ] 모든 인터랙티브 요소가 키보드로 접근 가능하다 (페이지를 Tab으로 훑기)
- [ ] 스크린리더가 페이지의 콘텐츠와 구조를 전달할 수 있다
- [ ] 반응형: 320px, 768px, 1024px, 1440px에서 동작
- [ ] 해당되는 경우 로딩·빈 상태·에러·성공·권한 상태가 처리된다
- [ ] 프로젝트의 디자인 시스템(스페이싱, 색, 타이포그래피)을 따른다
- [ ] 렌더링 결과가 UI 전용 최종 마감 검토를 통과한다
- [ ] 개발자 도구나 axe-core에 접근성 경고가 없다
