---
description: 5축 코드 리뷰 — 정확성, 가독성, 아키텍처, 보안, 성능
disable-model-invocation: true
---

agent-skills:code-review-and-quality 스킬을 호출하세요.

현재 변경(스테이징된 것 또는 최근 커밋)을 다섯 축 모두에서 리뷰하세요:

1. **정확성** — 스펙과 맞는가? 엣지 케이스 처리됐는가? 테스트가 충분한가?
2. **가독성** — 이름이 명확한가? 로직이 곧은가? 잘 정리됐는가?
3. **아키텍처** — 기존 패턴을 따르는가? 경계가 깨끗한가? 추상화 수준이 맞는가?
4. **보안** — 입력 검증됐는가? 시크릿은 안전한가? 인증 확인됐는가? (security-and-hardening 스킬 사용)
5. **성능** — N+1 쿼리 없나? 상한 없는 작업 없나? (performance-optimization 스킬 사용)

발견 사항을 Critical, Required, Optional, Nit로 분류하세요.
구체적인 file:line 참조와 수정 제안이 담긴 구조화된 리뷰를 출력하세요.
