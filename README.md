# 🛠️ AI가 짠 코드를 시니어 엔지니어 수준으로 — 스펙부터 배포까지 26개 엔지니어링 스킬 (Addy Osmani 한국어판)

한국어 · [English](README.en.md)

> **원본 출처 (Original Repository)**: [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (License: MIT, Copyright (c) 2025 Addy Osmani) — 본 저장소는 인기 AI 스킬을 한국어 환경에서 바로 쓰기 쉽게 번역·현지화한 버전입니다.

## 3초 훅 (빠른 요약)

- **무엇인가요?** Google Chrome 팀의 **Addy Osmani**가 만든 '프로덕션급 엔지니어링 스킬' 모음집입니다. 시니어 엔지니어가 실제로 쓰는 워크플로·품질 게이트·모범 사례를 26개 스킬로 묶어, AI 코딩 에이전트(Claude Code·Codex·Cursor 등)가 **스펙 쓰기 → 계획 → 구현 → 테스트 → 리뷰 → 배포**의 전 과정을 매번 같은 기준으로 지키게 만듭니다. 기본값이 되는 "가장 짧은 길"(스펙 생략, 테스트 생략, 리뷰 생략)로 흘러가지 않게 잡아 줍니다.
- **3초 사용법:** `/spec`(무엇을 만들지 스펙부터)·`/plan`(작은 원자적 작업으로 분해)·`/build`(한 조각씩 구현, `/build auto`는 계획 후 자동 실행)·`/test`(테스트가 증거)·`/constraints`(품질 기준선)·`/review`(5축 리뷰)·`/webperf`(웹 성능)·`/a11y`(접근성)·`/code-simplify`(단순화)·`/ship`(배포). 어떤 스킬을 써야 할지 모르면 `using-agent-skills` 메타 스킬이 상황에 맞는 스킬을 연결해 줍니다.
- **3초 설치**

  ```bash
  # 어떤 에이전트에서든 (skills CLI) — 이 저장소(한국어판)
  npx skills add pyojeonglim/spec-to-ship-ko

  # 원본 저장소에서 설치
  npx skills add addyosmani/agent-skills
  ```

- **한국어판 안내:** `README.md`와 핵심 스킬 7개(`using-agent-skills`, `spec-driven-development`, `planning-and-task-breakdown`, `test-driven-development`, `code-review-and-quality`, `frontend-ui-engineering`, `accessibility-engineering`)의 `SKILL.md`, 그리고 Claude Code 슬래시 명령 10개(`.claude/commands/*.md`)를 한국어로 번역했습니다. 원문은 `README.en.md`와 각 스킬 폴더의 `SKILL.en.md`에 그대로 보존했습니다. 나머지 스킬 문서·`docs/`·`references/`·`agents/`·`scripts/`·`hooks/`·`plugin.json`은 원본 그대로(영문)입니다. 스킬 이름·명령어·경로·코드 예제는 원본과 동일합니다. Claude Code 마켓플레이스 설정(`.claude-plugin/marketplace.json`)의 설치 소스만 이 저장소(`./`)를 가리키도록 바꿔, 플러그인 설치 시 한국어판이 받아지게 했습니다. 원본은 `addyosmani/agent-skills`입니다.

---

# Agent Skills

**AI 코딩 에이전트를 위한 프로덕션급 엔지니어링 스킬.**

스킬은 시니어 엔지니어가 소프트웨어를 만들 때 쓰는 워크플로, 품질 게이트, 모범 사례를 담은 것입니다. 이 스킬들은 AI 에이전트가 개발의 모든 단계에서 그 원칙을 일관되게 따르도록 포장되어 있습니다.

<a href="https://trendshift.io/repositories/25200" target="_blank"><img src="https://trendshift.io/api/badge/repositories/25200" alt="addyosmani%2Fagent-skills | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>

![Addy's Agent Skills](https://addyosmani.com/assets/images/addys-agent-skills.jpg)

```
  DEFINE          PLAN           BUILD          VERIFY         REVIEW          SHIP
 ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐
 │ Idea │ ───▶ │ Spec │ ───▶ │ Code │ ───▶ │ Test │ ───▶ │  QA  │ ───▶ │  Go  │
 │Refine│      │  PRD │      │ Impl │      │Debug │      │ Gate │      │ Live │
 └──────┘      └──────┘      └──────┘      └──────┘      └──────┘      └──────┘
  /spec          /plan          /build        /test         /review       /ship
```

---

## 명령어 (Commands)

개발 생애주기에 맞춰진 슬래시 명령 10개입니다. 각 명령은 알맞은 스킬을 자동으로 활성화합니다.

| 지금 하는 일 | 명령 | 핵심 원칙 |
|-------------------|---------|---------------|
| 무엇을 만들지 정의하기 | `/spec` | 코드보다 스펙이 먼저 |
| 만드는 방법 계획하기 | `/plan` | 작고 원자적인 작업으로 |
| 점진적으로 구현하기 | `/build` | 한 번에 한 조각씩 |
| 동작 증명하기 | `/test` | 테스트가 증거다 |
| 품질 기준 세우기 | `/constraints` | 한 번 정하고 어디서나 강제한다 |
| 머지 전 리뷰하기 | `/review` | 코드 건강함을 끌어올린다 |
| 웹 성능 점검하기 | `/webperf` | 측정이 먼저, 최적화는 그다음 |
| 접근성 점검하기 | `/a11y` | 자동화는 스모크 테스트일 뿐, 수동 검증까지 해야 점검이 끝난다 |
| 코드 단순화하기 | `/code-simplify` | 영리함보다 명료함 |
| 프로덕션에 배포하기 | `/ship` | 더 빠른 쪽이 더 안전하다 |

Claude Code에서는 이 명령들이 플러그인 명령으로 설치됩니다. `/review`처럼 내장 명령과 이름이 겹치는 경우에는 `/agent-skills:review`처럼 네임스페이스를 붙인 형태로 부릅니다.

스펙이 나온 뒤 사람이 손대는 단계를 줄이고 싶다면? **`/build auto`**가 계획을 만들고 모든 작업을 승인 한 번으로 이어서 구현합니다. 계획만 한 번 승인하면 그 뒤로는 알아서 실행합니다. 사람이 작업 *사이*를 오가는 단계를 없애는 것이지, 검증을 없애는 것이 아닙니다. 모든 작업은 여전히 테스트 주도로 진행되고 하나씩 커밋되며, 실패하거나 위험한 단계에서는 멈춥니다.

스킬은 지금 하는 일에 따라 자동으로 활성화되기도 합니다. API를 설계하면 `api-and-interface-design`, UI를 만들면 `frontend-ui-engineering`이 켜지는 식입니다.

---

## 빠른 시작 (Quick Start)

**가장 빠른 길 — 어떤 에이전트든 명령 한 줄.** 오픈소스 [skills CLI](https://github.com/vercel-labs/skills)가 70개 이상의 에이전트(Claude Code, Cursor, Codex, Copilot, Cline 등)에 설치합니다:

```bash
npx skills add pyojeonglim/spec-to-ship-ko        # 한국어판 26개 스킬 모두 설치
npx skills add pyojeonglim/spec-to-ship-ko --list # 설치 전에 목록 보기
```

또는 스킬을 골라서 설치할 수 있습니다:

```bash
npx skills add pyojeonglim/spec-to-ship-ko --skill code-review-and-quality   # 머지 전 5축 리뷰
npx skills add pyojeonglim/spec-to-ship-ko --skill interview-me              # 요구사항 캐묻기, 한 번에 한 질문씩
npx skills add pyojeonglim/spec-to-ship-ko --skill test-driven-development   # 레드-그린-리팩터, 강제 적용
```

(원본 사용: `npx skills add addyosmani/agent-skills`)

네이티브 통합이 편하다면 아래에서 도구를 고르세요.

<details>
<summary><b>Claude Code (추천)</b></summary>

**마켓플레이스 설치:**

```
/plugin marketplace add pyojeonglim/spec-to-ship-ko
/plugin install agent-skills@addy-agent-skills
```

> **SSH 오류가 나나요?** 마켓플레시는 SSH로 저장소를 클론합니다. GitHub에 SSH 키가 없다면 [SSH 키를 추가](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)하거나, 마켓플레이스 추가 단계에서 전체 HTTPS URL을 써서 HTTPS 클론으로 강제하세요:
> ```bash
> /plugin marketplace add https://github.com/pyojeonglim/spec-to-ship-ko.git
> /plugin install agent-skills@addy-agent-skills
> ```
>
> Windows나 macOS에서 `/plugin install`이 계속 `git@github.com: Permission denied (publickey)`로 실패한다면, Git이 GitHub SSH URL을 HTTPS로 바꿔 쓰도록 한 번 설정하는 것이 권장 우회책입니다:
> ```bash
> git config --global url."https://github.com/".insteadOf git@github.com:
> ```

**로컬 / 개발용:**

```bash
git clone https://github.com/pyojeonglim/spec-to-ship-ko.git
claude --plugin-dir /path/to/spec-to-ship-ko
```

(원본은 `addyosmani/agent-skills`를 클론·등록해 사용합니다.)

</details>

<details>
<summary><b>Cursor</b></summary>

워크플로 스킬은 `.cursor/skills/`에 두고(`agent-skills/skills/`에서 동기화), 짧은 정책은 `.cursor/rules/*.mdc`에 둡니다 — 스킬 전문을 rules에 붙여 넣지 마세요. 두 폴더 모두 프로젝트 안에 있으며, 이 저장소는 `.cursor/` 폴더를 동봉하지 않습니다. [docs/cursor-setup.md](docs/cursor-setup.md)를 보세요.

</details>

<details>
<summary><b>Antigravity CLI</b></summary>

스킬과 서브에이전트용 네이티브 플러그인으로 설치하세요. 영향받는 Antigravity CLI 릴리스에서는 레거시 명령 TOML이 변환된 것으로 보고되지만 래퍼 명령이 검색되지 않습니다. 이때는 네임스페이스가 붙은 기저 스킬을 직접 부르세요. [docs/antigravity-setup.md](docs/antigravity-setup.md#lifecycle-workflows-and-command-compatibility)를 참고하세요.

**저장소에서 설치:**

```bash
agy plugin install https://github.com/pyojeonglim/spec-to-ship-ko.git
```

**로컬 클론에서 설치:**

```bash
git clone https://github.com/pyojeonglim/spec-to-ship-ko.git
agy plugin install ./spec-to-ship-ko
```

</details>

<details>
<summary><b>Gemini CLI</b></summary>

자동 발견되는 네이티브 스킬로 설치하거나, `GEMINI.md`에 추가해 상시 컨텍스트로 쓸 수 있습니다. [docs/gemini-cli-setup.md](docs/gemini-cli-setup.md)를 보세요.

**저장소에서 설치:**

```bash
gemini skills install https://github.com/pyojeonglim/spec-to-ship-ko.git --path skills
```

**로컬 클론에서 설치:**

```bash
gemini skills install ./spec-to-ship-ko/skills/
```

</details>

<details>
<summary><b>Windsurf</b></summary>

Windsurf rules 설정에 스킬 내용을 추가하세요. [docs/windsurf-setup.md](docs/windsurf-setup.md)를 보세요.

</details>

<details>
<summary><b>OpenCode</b></summary>

스킬을 `.opencode/skills/`(또는 `~/.config/opencode/skills/`)에 복사하고, 프로젝트 로컬 `AGENTS.md`를 추가한 뒤, 내장 `skill` 도구로 에이전트가 실행하게 하세요. 선택적 슬래시 명령은 `.opencode/commands/` 아래에 추가할 수 있습니다.

[docs/opencode-setup.md](docs/opencode-setup.md)를 보세요.

</details>

<details>
<summary><b>GitHub Copilot</b></summary>

`agents/`의 에이전트 정의를 Copilot 페르소나로 쓰고, 스킬 내용은 `.github/copilot-instructions.md`에 넣으세요. 생애주기 슬래시 명령(`/spec`, `/plan`, `/build`, `/test`, `/review`, `/ship`)은 Claude Code 명령이라 Copilot에는 나타나지 않습니다. 대신 스킬 이름으로 부르세요(`/spec-driven-development` 등). [docs/copilot-setup.md](docs/copilot-setup.md)를 보세요.

독립형 `copilot` CLI를 쓴다면 플러그인으로 설치하세요 — [docs/copilot-cli-setup.md](docs/copilot-cli-setup.md)를 보세요.

</details>

<details>
  <summary><b>Kiro IDE & CLI</b></summary>
  Kiro용 스킬은 ".kiro/skills/" 아래에 있으며 프로젝트 또는 전역 수준으로 둘 수 있습니다. Kiro는 Agents.md도 지원합니다. Kiro 문서 https://kiro.dev/docs/skills/ 를 보세요.
</details>

<details>
<summary><b>Codex</b></summary>

네이티브 Codex 플러그인으로 설치하세요(Codex CLI v0.122+):

```bash
codex plugin marketplace add pyojeonglim/spec-to-ship-ko
codex plugin add agent-skills@agent-skills
```

첫 명령은 마켓플레이스를 등록하고, 둘째 명령은 플러그인을 설치합니다. Codex는 `.codex-plugin/plugin.json`을 통해 루트 `skills/` 디렉터리를 직접 읽습니다. 설치 후에는 채팅에서 `@`로 스킬을 부릅니다(예: `@spec-driven-development`). 로컬 설치와 문제 해결은 [docs/codex-setup.md](docs/codex-setup.md)를 보세요.

</details>

<details>
<summary><b>Command Code</b></summary>

내장 `cmd skills` 명령으로 네이티브 설치하세요. Command Code가 저장소를 클론해 모든 `SKILL.md`를 찾아 `.commandcode/skills/`에 설치합니다:

```bash
cmd skills add pyojeonglim/spec-to-ship-ko            # 설치할 스킬 고르기 (프로젝트)
cmd skills add pyojeonglim/spec-to-ship-ko --global   # 모든 프로젝트에 설치 (~/.commandcode/skills/)
cmd skills add pyojeonglim/spec-to-ship-ko -s spec-driven-development  # 특정 스킬만 설치
```

설치된 스킬은 TUI 슬래시 메뉴에 나타납니다(예: `/spec-driven-development`). [docs/commandcode-setup.md](docs/commandcode-setup.md)를 보세요.

</details>

<details>
<summary><b>그 외 에이전트</b></summary>

스킬은 그냥 마크다운입니다 — 시스템 프롬프트나 지시 파일을 받는 어떤 에이전트와도 동작합니다. [docs/getting-started.md](docs/getting-started.md)를 보세요. 위에 없는 호스트는 [docs/other-hosts.md](docs/other-hosts.md)에 있습니다.

</details>

---

## 도입 (Adoption)

이미 설치했다면, 이 팩을 코드베이스에 어떻게 펼칠지가 관건입니다. **[도입 가이드](docs/adoption-guide.md)**는 두 가지 경로를 다룹니다: 새 프로젝트라면 첫날부터 전체 생애주기를, 이미 있는 코드베이스라면 검증 우선의 점진적 도입을.

---

## 전체 26개 스킬 (All 26 Skills)

위 명령어는 진입점입니다. 이 팩에는 총 26개 스킬이 들어 있습니다 — 생애주기 스킬 25개에 `using-agent-skills` 메타 스킬을 더한 구성입니다. 각 스킬은 단계, 검증 게이트, 자기 합리화 차단 표를 갖춘 구조화된 워크플로입니다. 어떤 스킬이든 직접 참조해도 됩니다.

### 메타 — 어떤 스킬이 해당하는지 찾기

| 스킬 | 하는 일 | 쓸 때 |
|-------|-------------|----------|
| [using-agent-skills](skills/using-agent-skills/SKILL.md) | 들어온 작업을 알맞은 스킬 워크플로에 연결하고 공통 운영 규칙을 정의 | 세션을 시작할 때, 또는 어떤 스킬을 써야 할지 정할 때 |

### 정의(Define) — 무엇을 만들지 명확히

| 스킬 | 하는 일 | 쓸 때 |
|-------|-------------|----------|
| [interview-me](skills/interview-me/SKILL.md) | 한 번에 한 질문씩 캐묻는 인터뷰 — 사용자가 '원하는 것 같다고 생각하는 것'이 아니라 실제로 원하는 것을 약 95% 확신까지 끌어냄 | 요청이 덜 구체적일 때, 또는 사용자가 "interview me" / "grill me"라고 할 때 |
| [idea-refine](skills/idea-refine/SKILL.md) | 구조화된 발산·수렴 사고로 막연한 아이디어를 구체적 제안으로 다듬기 | 거친 콘셉트를 탐색해야 할 때 |
| [spec-driven-development](skills/spec-driven-development/SKILL.md) | 코드를 쓰기 전에 목표·명령어·구조·코드 스타일·테스트·경계를 담은 PRD 작성 | 새 프로젝트·기능·큰 변경을 시작할 때 |
| [constraint-driven-development](skills/constraint-driven-development/SKILL.md) | 합리적 기본 임계값으로 품질 기준선을 인터뷰하고 `CONSTRAINTS.md`를 작성, 비용별로 검사를 배치, 에이전트가 검사를 조용히 끄거나 테스트를 건너뛰는 것을 잡아냄 | 기준이 문서화되어 있지 않을 때, 에이전트가 아무도 안 읽을 코드를 쏟아낼 때 |

### 계획(Plan) — 잘게 쪼개기

| 스킬 | 하는 일 | 쓸 때 |
|-------|-------------|----------|
| [planning-and-task-breakdown](skills/planning-and-task-breakdown/SKILL.md) | 스펙을 수용 기준과 의존성 순서가 있는 작고 검증 가능한 작업으로 분해 | 스펙은 있는데 구현 단위가 필요할 때 |

### 구현(Build) — 코드 쓰기

| 스킬 | 하는 일 | 쓸 때 |
|-------|-------------|----------|
| [incremental-implementation](skills/incremental-implementation/SKILL.md) | 얇은 수직 조각 — 구현, 테스트, 검증, 커밋. 기능 플래그, 안전한 기본값, 롤백하기 쉬운 변경 | 파일 두 개 이상을 건드리는 모든 변경 |
| [test-driven-development](skills/test-driven-development/SKILL.md) | 레드-그린-리팩터, 테스트 피라미드(80/15/5), 테스트 크기, DRY보다 DAMP, 비욘세 규칙, 브라우저 테스트 | 로직 구현, 버그 수정, 동작 변경 |
| [context-engineering](skills/context-engineering/SKILL.md) | 에이전트에게 적절한 정보를 적절한 시점에 공급 — rules 파일, 컨텍스트 패킹, MCP 통합 | 세션 시작, 작업 전환, 출력 품질이 떨어질 때 |
| [source-driven-development](skills/source-driven-development/SKILL.md) | 모든 프레임워크 결정을 공식 문서에 근거 짓기 — 확인하고, 출처를 밝히고, 미검증은 표시 | 어떤 프레임워크·라이브러리든 출처가 있는 권위 있는 코드를 원할 때 |
| [doubt-driven-development](skills/doubt-driven-development/SKILL.md) | 진행 중인 모든 비자명한 결정을 새 컨텍스트의 적대적 리뷰에 통과 — CLAIM → EXTRACT → DOUBT → RECONCILE → STOP, 사용자 승인 시 교차 모델 에스컬레이션 선택 | 판돈이 높을 때(프로덕션, 보안, 되돌릴 수 없는 일), 낯선 코드를 다룰 때, 자신만만한 출력을 나중에 디버깅하느니 지금 검증하는 게 쌀 때 |
| [frontend-ui-engineering](skills/frontend-ui-engineering/SKILL.md) | 컴포넌트 아키텍처, 디자인 시스템, 상태 관리, 반응형 디자인, WCAG 2.1 AA 접근성 | 사용자 화면을 만들거나 고칠 때 |
| [api-and-interface-design](skills/api-and-interface-design/SKILL.md) | 계약 우선 설계, 하이럼의 법칙, 단일 버전 규칙, 에러 의미론, 경계 검증 | API, 모듈 경계, 공개 인터페이스를 설계할 때 |

### 검증(Verify) — 동작 증명

| 스킬 | 하는 일 | 쓸 때 |
|-------|-------------|----------|
| [browser-testing-with-devtools](skills/browser-testing-with-devtools/SKILL.md) | Chrome DevTools MCP로 실제 런타임 데이터 확인 — DOM 검사, 콘솔 로그, 네트워크 추적, 성능 프로파일링 | 브라우저에서 도는 것을 만들거나 디버깅할 때 |
| [debugging-and-error-recovery](skills/debugging-and-error-recovery/SKILL.md) | 5단계 분류: 재현, 국소화, 축소, 수정, 방어. '라인 멈춤' 규칙, 안전한 폴백 | 테스트가 실패하거나, 빌드가 깨지거나, 동작이 예상과 다를 때 |

### 리뷰(Review) — 머지 전 품질 게이트

| 스킬 | 하는 일 | 쓸 때 |
|-------|-------------|----------|
| [code-review-and-quality](skills/code-review-and-quality/SKILL.md) | 5축 리뷰, 변경 크기(~100줄), 심각도 라벨(Nit/Optional/FYI), 리뷰 속도 기준, 분할 전략 | 어떤 변경이든 머지하기 전 |
| [code-simplification](skills/code-simplification/SKILL.md) | 체스터턴의 울타리, 500줄 규칙, 동작은 그대로 두고 복잡도 줄이기 | 코드는 돌지만 읽거나 고치기 어려울 때 |
| [security-and-hardening](skills/security-and-hardening/SKILL.md) | OWASP Top 10 예방, 인증 패턴, 시크릿 관리, 의존성 감사, 3단계 경계 시스템 | 사용자 입력, 인증, 데이터 저장, 외부 통합을 다룰 때 |
| [performance-optimization](skills/performance-optimization/SKILL.md) | 측정 우선 접근 — Core Web Vitals 목표, 프로파일링 워크플로, 번들 분석, 안티패턴 탐지 | 성능 요구가 있거나 회귀가 의심될 때 |
| [accessibility-engineering](skills/accessibility-engineering/SKILL.md) | 기존 인터페이스를 WCAG 2.2 AA 적합성으로 감사하고 발견된 위반을 수정 — axe-core·pa11y 명령, 키보드·스크린리더 테스트, 심각도 분류 | 출시 전 페이지·컴포넌트 접근성을 감사할 때 |

### 배포(Ship) — 자신 있게 배포

| 스킬 | 하는 일 | 쓸 때 |
|-------|-------------|----------|
| [git-workflow-and-versioning](skills/git-workflow-and-versioning/SKILL.md) | 트렁크 기반 개발, 원자적 커밋, 변경 크기(~100줄), '커밋=세이브 포인트' 패턴 | 어떤 코드 변경이든 (항상) |
| [ci-cd-and-automation](skills/ci-cd-and-automation/SKILL.md) | 시프트 레프트, '더 빠른 쪽이 더 안전하다', 기능 플래그, 품질 게이트 파이프라인, 실패 피드백 루프 | 빌드·배포 파이프라인을 세팅하거나 고칠 때 |
| [deprecation-and-migration](skills/deprecation-and-migration/SKILL.md) | '코드=부채' 마인드셋, 강제 vs 권고 폐기, 마이그레이션 패턴, 좀비 코드 제거 | 오래된 시스템 제거, 사용자 이전, 기능 종료 |
| [documentation-and-adrs](skills/documentation-and-adrs/SKILL.md) | 아키텍처 결정 기록(ADR), API 문서, 인라인 문서 표준 — *왜*를 기록 | 아키텍처 결정, API 변경, 기능 출시 |
| [observability-and-instrumentation](skills/observability-and-instrumentation/SKILL.md) | 구조화 로깅, RED 메트릭, OpenTelemetry 트레이싱, 증상 기반 알림 — 만들면서 계측 | 텔레메트리 추가, 프로덕션에서 도는 것 출시 |
| [shipping-and-launch](skills/shipping-and-launch/SKILL.md) | 출시 전 체크리스트, 기능 플래그 수명주기, 단계적 롤아웃, 롤백 절차, 모니터링 세팅 | 프로덕션 배포 준비 |

---

## 에이전트 페르소나 (Agent Personas)

타깃 리뷰용으로 미리 설정된 전문가 페르소나입니다:

| 에이전트 | 역할 | 관점 |
|-------|------|-------------|
| [code-reviewer](agents/code-reviewer.md) | 시니어 스태프 엔지니어 | "스태프 엔지니어가 승인할 코드인가?" 기준의 5축 코드 리뷰 |
| [test-engineer](agents/test-engineer.md) | QA 스페셜리스트 | 테스트 전략, 커버리지 분석, Prove-It 패턴 |
| [security-auditor](agents/security-auditor.md) | 보안 엔지니어 | 취약점 탐지, 위협 모델링, OWASP 평가 |
| [web-performance-auditor](agents/web-performance-auditor.md) | 웹 성능 엔지니어 | Quick/Deep 모드와 메트릭 정직성 규칙을 갖춘 Core Web Vitals 감사, `/webperf`로 실행 |
| [accessibility-auditor](agents/accessibility-auditor.md) | 접근성 엔지니어 | 스코어카드와 실제 사용자 영향순 소견이 담긴 WCAG 2.2 AA 감사, `/a11y`로 실행 |

결정 매트릭스, 오케스트레이션 규칙, 페르소나가 스킬·슬래시 명령과 조합되는 방식은 [docs/agents.md](docs/agents.md)에 있습니다.

---

## 참고 체크리스트 (Reference Checklists)

스킬이 필요할 때 불러오는 빠른 참고 자료입니다:

| 참고 문서 | 다루는 내용 |
|-----------|--------|
| [definition-of-done.md](references/definition-of-done.md) | 모든 변경이 넘어야 하는 프로젝트 전체 상시 기준, 작업별 수용 기준과의 차이 |
| [testing-patterns.md](references/testing-patterns.md) | 테스트 구조, 네이밍, 모킹, React/API/E2E 예시, 안티패턴 (JavaScript/TypeScript) |
| [security-checklist.md](references/security-checklist.md) | 커밋 전 점검, 인증, 입력 검증, 헤더, CORS, OWASP Top 10 |
| [performance-checklist.md](references/performance-checklist.md) | Core Web Vitals 목표, 프론트/백엔드 체크리스트, 측정 명령 |
| [accessibility-checklist.md](references/accessibility-checklist.md) | 키보드 내비게이션, 스크린리더, 시각 디자인, ARIA, 테스트 도구 |
| [observability-checklist.md](references/observability-checklist.md) | 온콜 질문, 구조화 로깅, RED/USE 메트릭, 트레이싱, 증상 기반 알림, 출시 전 게이트 |
| [orchestration-patterns.md](references/orchestration-patterns.md) | 권장 멀티 페르소나 오케스트레이션 패턴, 안티패턴, "페르소나는 페르소나를 부르지 않는다" 규칙 |

---

## 스킬은 어떻게 동작하나 (How Skills Work)

모든 스킬은 일관된 해부 구조를 따릅니다:

```
┌─────────────────────────────────────────────────┐
│  SKILL.md                                       │
│                                                 │
│  ┌─ Frontmatter ─────────────────────────────┐  │
│  │ name: lowercase-hyphen-name               │  │
│  │ description: Guides agents through [task].│  │
│  │              Use when…                    │  │
│  └───────────────────────────────────────────┘  │
│  Overview         → 이 스킬이 하는 일           │
│  When to Use      → 활성화 조건                  │
│  Process          → 단계별 워크플로              │
│  Rationalizations → 변명 + 반박                  │
│  Red Flags        → 뭔가 잘못됐다는 신호         │
│  Verification     → 증거 요구사항                │
└─────────────────────────────────────────────────┘
```

**핵심 설계 선택:**

- **산문이 아니라 프로세스.** 스킬은 읽는 참고 문서가 아니라 에이전트가 따르는 워크플로입니다. 각 스킬에는 단계, 체크포인트, 종료 기준이 있습니다.
- **자기 합리화 차단.** 모든 스킬에는 에이전트가 단계를 건너뛸 때 흔히 쓰는 변명(예: "테스트는 나중에 넣을게")과 그에 대한 반박이 표로 들어 있습니다.
- **검증은 협상 불가.** 모든 스킬은 증거 요구사항으로 끝납니다 — 테스트 통과, 빌드 출력, 런타임 데이터. "맞는 것 같다"로는 절대 부족합니다.
- **점진적 공개.** `SKILL.md`가 진입점입니다. 보조 참고 자료는 필요할 때만 로드되어 토큰 사용을 최소로 유지합니다.

---

## 프로젝트 구조 (Project Structure)

이식 가능한 핵심은 공유 디렉터리에 둡니다. 호스트별 경로는 브랜딩 별칭이 아니라 각 도구의 네이티브 탐색 규칙입니다. 이름을 바꾸거나 합치면 정확히 그 위치를 스캔하는 도구들이 깨집니다.

| 계층 / 소비자 | 저장소 경로 | 용도 |
|---|---|---|
| 공유 워크플로 코어 | `skills/` (26개 스킬) | 모든 통합이 쓰는 이식 가능한 `SKILL.md` 워크플로 |
| 공유 리뷰 자료 | `agents/` (5개 페르소나), `references/` (7개 체크리스트) | 전문 리뷰어와 저장소 전체 설치에 포함되는 팩 단위 체크리스트 |
| Claude Code 어댑터 | `.claude/commands/` (10개 명령), `.claude-plugin/`, `hooks/` | 슬래시 명령 래퍼, 마켓플레이스 메타데이터, 생애주기 훅 |
| Gemini CLI 어댑터 | `.gemini/commands/` (10개 명령) | Gemini 네이티브 TOML 명령 래퍼 |
| Antigravity CLI 어댑터 | `commands/` (10개 명령), `plugin.json` | 레거시 TOML 래퍼와 루트 플러그인 매니페스트; [알려진 래퍼 제한](docs/antigravity-setup.md#lifecycle-workflows-and-command-compatibility) 참고 |
| Codex 어댑터 | `.codex-plugin/`, `.agents/plugins/` | Codex 플러그인 메타데이터와 마켓플레이스 등록; Codex는 `skills/`를 직접 소비 |
| GitHub Copilot CLI 어댑터 | `plugin.json` | 루트 플러그인 메타데이터; Copilot CLI는 관례상 `skills/`를 발견하며 생애주기 래퍼는 등록하지 않음 |
| 기여자 도구 | `scripts/`, `evals/` (26개 케이스 파일), `.github/workflows/` | 검증, 라우팅 평가, CI |
| 문서 | `docs/` | 공통 가이드와 도구별 설치 가이드 |

체크인된 어댑터 디렉터리가 없는 도구는 공유 `skills/` 코어를 자기 네이티브 위치에 설치하거나 복사합니다. [빠른 시작](#빠른-시작-quick-start)에서 지원 호스트별 설치 가이드를 연결해 둡니다.

---

## 왜 Agent Skills인가? (Why Agent Skills?)

AI 코딩 에이전트는 기본적으로 가장 짧은 길을 택합니다 — 그러다 보면 스펙, 테스트, 보안 리뷰, 소프트웨어를 믿을 만하게 만드는 실천들을 건너뛰기 일쑤입니다. Agent Skills는 에이전트에게 시니어 엔지니어가 프로덕션 코드에 들이는 것과 같은 규율을 강제하는 구조화된 워크플로를 줍니다.

각 스킬에는 몸으로 익힌 엔지니어링 판단이 담겨 있습니다: 스펙을 *언제* 쓰는지, *무엇을* 테스트하는지, *어떻게* 리뷰하는지, *언제* 배포하는지. 이건 범용 프롬프트가 아니라 프로덕션 수준의 작업과 프로토타입 수준의 작업을 가르는, 의견이 분명한 프로세스 중심 워크플로입니다.

스킬에는 Google 엔지니어링 문화의 모범 사례 — [Software Engineering at Google](https://abseil.io/resources/swe-book)과 Google의 [엔지니어링 실천 가이드](https://google.github.io/eng-practices/)의 개념이 녹아 있습니다. API 설계의 하이럼의 법칙, 테스트의 비욘세 규칙과 테스트 피라미드, 코드 리뷰의 변경 크기와 리뷰 속도 기준, 단순화의 체스터턴의 울타리, git 워크플로의 트렁크 기반 개발, CI/CD의 시프트 레프트와 기능 플래그, 코드를 부채로 다루는 전용 폐기(deprecation) 스킬까지. 추상적인 원칙이 아니라 에이전트가 따르는 단계별 워크플로 안에 직접 박혀 있습니다.

---

## 다른 스킬과의 비교 (How it compares)

[Superpowers](https://github.com/obra/superpowers)나 [Matt Pocock의 skills](https://github.com/mattpocock/skills)와 어떻게 다른지 궁금하다면 **[docs/comparison.md](docs/comparison.md)**를 보세요. 세 프로젝트가 어떻게 다르게 생겼고, 언제 무엇을 집어 들면 좋은지 솔직하게 나란히 비교했으며, 통제된 [직접 비교 실험](https://www.linkedin.com/pulse/superpowers-vs-agent-skills-faster-shipping-safer-reasoning-om-mishra-dzakf/) 링크도 들어 있습니다.

---

## 기여 (Contributing)

스킬은 **구체적**이어야(막연한 조언이 아닌 실행 가능한 단계), **검증 가능**해야(증거 요구사항이 있는 명확한 종료 기준), **실전에서 검증**됐어야(실제 워크플로 기반), **최소**여야(에이전트를 이끄는 데 필요한 만큼만) 합니다.

형식 명세는 [docs/skill-anatomy.md](docs/skill-anatomy.md), 가이드는 [CONTRIBUTING.md](CONTRIBUTING.md), 이식 가능한 `SKILL.md` 프론트매터를 깨지 않고 모델 라우팅·도구 제한 등 에이전트별 런타임 제어를 적용하는 방법은 [docs/advanced-per-agent-configuration.md](docs/advanced-per-agent-configuration.md)를 보세요.

---

## 팀 (Team)

agent-skills는 다음 사람들이 만들고 유지합니다:

| | 이름 | GitHub | 역할 |
|---|------|--------|------|
| <img src="https://github.com/addyosmani.png?size=120" width="60" height="60" alt="Addy Osmani"> | **Addy Osmani** | [@addyosmani](https://github.com/addyosmani) | 제작자 |
| <img src="https://github.com/federicobartoli.png?size=120" width="60" height="60" alt="Federico Bartoli"> | **Federico Bartoli** | [@federicobartoli](https://github.com/federicobartoli) | 협업자 |
| <img src="https://github.com/nucliweb.png?size=120" width="60" height="60" alt="Joan León"> | **Joan León** | [@nucliweb](https://github.com/nucliweb) | 협업자 |

---

## 라이선스 (License)

MIT — 이 스킬들을 프로젝트, 팀, 도구에서 마음껏 쓰세요.
