---
description: TDD 워크플로 실행 — 실패하는 테스트 작성, 구현, 검증. 버그에는 Prove-It 패턴을 쓰세요.
disable-model-invocation: true
---

agent-skills:test-driven-development 스킬을 호출하세요.

새 기능이라면:
1. 기대 동작을 설명하는 테스트 작성 (실패해야 함)
2. 통과시키는 코드 구현
3. 테스트를 초록불로 유지하며 리팩터

버그 수정이라면 (Prove-It 패턴):
1. 버그를 재현하는 테스트 작성 (실패해야 함)
2. 테스트가 실패하는지 확인
3. 수정 구현
4. 테스트가 통과하는지 확인
5. 회귀 확인을 위해 전체 테스트 스위트 실행

브라우저 관련 문제라면 agent-skills:browser-testing-with-devtools도 호출해 Chrome DevTools MCP로 검증하세요.
