---
description: web-performance-auditor 페르소나로 웹 성능 감사를 실행합니다
disable-model-invocation: true
---

`/webperf`는 웹 애플리케이션을 전문으로 합니다. 브라우저 출력이 없는 유틸리티 라이브러리, CLI, 서버 전용 코드에는 쓰지 마세요.

## 모드 결정

**Deep 모드** — 다음 중 하나라도 있으면 활성화:
- Lighthouse JSON 리포트 파일 (예: `npx lighthouse <url> --output json --output-path ./report.json`)
- PageSpeed Insights JSON 응답 (Lighthouse + CrUX 포함)
- CrUX API 응답 (`CRUX_API_KEY` 또는 `GOOGLE_API_KEY` 필요)
- DevTools 성능 트레이스
- 살아 있는 URL + 하네스에 설정된 `chrome-devtools` MCP 서버 (에이전트가 `performance_start_trace`와 다른 `performance_*` 도구로 Core Web Vitals를 직접 캡처할 수 있음; `lighthouse_audit`은 성능을 제외하고 접근성, SEO, 모범 사례만 점수화함)
- 로컬에서 호출한 Chrome DevTools MCP CLI (`npx -p chrome-devtools-mcp chrome-devtools <tool>` 또는 `npm i -g chrome-devtools-mcp` 후) — 사용자가 `chrome-devtools navigate_page 1 --url <url> && chrome-devtools performance_start_trace 1 --output-format=json` 같은 명령을 실행하고 JSON 출력을 에이전트에게 전달

**Quick 모드** — 위 어느 것도 없을 때의 기본값. 에이전트가 소스 코드에서 구조적 안티패턴을 스캔하고 모든 발견을 `잠재적 영향`으로 라벨링합니다.

## 감사 실행

`web-performance-auditor` 서브에이전트를 띄우세요. 다음을 명시적으로 넘기세요:

- 리뷰 대상 파일, 컴포넌트 또는 diff
- 산출물 경로 (Lighthouse JSON, PSI JSON, CrUX 응답, 트레이스) 또는 붙여진 JSON 내용
- 알면 알려진 대상 URL 또는 페이지 이름
- 기대하는 모드(Quick 또는 Deep) 메모 — Deep을 의도했다면 에이전트가 빠진 입력을 드러내도록

서브에이전트는 (출처가 있는 값으로만 채워진) 스코어카드, 순위별 발견 목록, 긍정적 관찰, 선제적 권장 사항을 돌려줍니다.

## 출력

전체 감사 보고서를 사용자에게 돌려주세요. 종합·병합 단계는 필요 없습니다 — 단일 페르소나 명령입니다.
