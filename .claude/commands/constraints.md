---
description: 이 프로젝트의 품질 기준선 정의·강제 — 인터뷰, 합리적 기본값, CONSTRAINTS.md
disable-model-invocation: true
---

agent-skills:constraint-driven-development 스킬을 호출하세요.

$ARGUMENTS

인자 없을 때의 기본 동작: 이 저장소의 제약을 세웁니다.

1. **먼저 감지.** package.json / pyproject.toml / go.mod, 테스트 러너, 기존 린트 설정, 현재 커버리지 출력, CI 워크플로, 사용 중인 에이전트 하네스를 읽으세요. 찾은 것을 두 줄로 보고하세요. 읽을 수 있는 것은 절대 물어보지 마세요.

2. **인터뷰는 최대 네 질문.** 한 번에 하나씩, 각각 최선의 추측과 쓸 수 있는 기본값을 붙여 "모르겠어요"라고 해도 동작하는 설정이 나오게:
   - 바닥(floor) 외에 어떤 차원(coverage, security, performance, accessibility, architecture)
   - 태스크 중간에 검사가 실패하면 차단할지 경고할지
   - 목표 숫자, 또는 오늘 값을 측정해 그 값을 유지할지
   - 작업을 되돌려 주기 전에 허용할 가장 느린 검사 시간

3. **CONSTRAINTS.md 작성.** 저장소 루트에 Floor 섹션, 강제할 숫자, 오늘 값이 붙은 측정 전용 지표, 소유자와 만료일이 있는 예외 표를 넣으세요. 모든 숫자에는 이유가 적혀 있어야 합니다.

4. **고른 차원마다 필요한 도구 설치.** 숫자는 있는데 도구가 없는 차원은 바람일 뿐입니다. 기존 설정이 계속 동작하도록 사실상 표준 도구를 쓰세요: 코드 스캔 Semgrep, 시크릿 gitleaks(항상 `--redact`), 의존성 osv-scanner, 접근성 axe-core, 웹 바이탈 Lighthouse, 번들 size-limit, 경계 dependency-cruiser, 단언 품질 Stryker. CONSTRAINTS.md의 각 규칙 옆에 정확한 명령을 적으세요. 접근성과 성능은 돌고 있는 URL이 필요합니다; 프로젝트에 없으면 그렇다고 말하고 검사를 지어내는 대신 그 차원을 빼세요. 명령을 package.json에 check:fast / check:task / check:full로 추가하세요.

5. **비용별로 검사 배치.** 타입·린트·시크릿은 편집 루프(초). 관련 테스트와 변경 줄 커버리지는 태스크 끝(90초 미만). 나머지는 리뷰 또는 CI. 검사 범위는 저장소 전체가 아니라 diff로 좁히세요.

6. **에이전트에게 알려 주기.** CLAUDE.md에 한 줄 추가해, 에이전트가 CONSTRAINTS.md를 읽고 변경을 통과시키려고 그것을 약화시키지 말라고 하세요.

7. **검증.** 현재 브랜치에 제약을 돌려 보세요. 사용자가 동의하지 않는 실패가 있으면, 사람들이 무시하게 될 게이트를 남기는 대신 지금 제약을 고치세요.

하위 명령:
- `/constraints check` — 현재 브랜치에 현재 제약을 돌리고 보고
- `/constraints guard` — 기준선이 약화됐는지 diff 검사: 내려간 임계값, 건너뛰거나 삭제된 테스트, 새 억제 주석, 미완성 스텁, 새 예외
- `/constraints ratchet` — 오늘 측정값을 내려가면 안 되는 바닥으로 기록
