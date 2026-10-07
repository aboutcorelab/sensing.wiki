# OpenWorker — Andrew Ng가 '대화'가 아니라 '결과물'로 에이전트 전선을 다시 그었다

*📅 2026-07-27 · 🏷️ marketing*

---

> 작성일: 2026-07-27 | 작성: AI 마케팅 파트

---

## 1. Executive Summary

**Andrew Ng는 무료 오픈소스 에이전트 하나로 '구독형 SaaS 대 오픈소스 BYOK' 전선을 열었다.** OpenWorker는 7일 만에 GitHub 별 1,700개에서 약 7,600개로 뛰었고, 30종 모델을 사용자가 직접 붙이는 로컬 우선 데스크톱 에이전트다. BYOK(Bring Your Own Key, 사용자가 모델 키를 직접 연결)는 제품에 낼 돈을 0으로 만든다.

**상황**: Andrew Ng와 Rohit Prasad가 2026-07-23 X에서 MIT 라이선스 오픈소스 데스크톱 에이전트 OpenWorker를 공개했다.
**판단**: 폐쇄형 구독 에이전트가 장악하던 시장에 개방성·프라이버시·모델 자유를 축으로 한 대항마가 처음으로 브랜드 파워를 얻었다.
**액션**: 마케팅·PM 조직은 폐쇄형 파일럿과 병렬로 OpenWorker를 90일 안에 BYOK로 검증하고 도구 락인 비용을 재산정한다.
**신뢰도**: 중간 — 확인한 핵심 출처 9개, 1차 출처 3개(openworker.com·github.com/andrewyng·x.com/AndrewYNg 공식 발표), 별 수치는 소스 간 편차 존재.

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (전기 대비) | 기준/출처 |
|------|------|---------------|----------|
| GitHub 별 | 약 7,600개 | +348% (공개 후 7일, 1,700→7,600) | 2026-07 기준, [GitHub](https://github.com/andrewyng/openworker) |
| 지원 모델 | 30종 (curated) | n/a (신규) | 2026-07, [openworker.com](https://openworker.com) |
| 네이티브 커넥터 | 25종 이상 | n/a (신규) | 2026-07, [GitHub](https://github.com/andrewyng/openworker) |
| 제품 사용료 | $0 (MIT·BYOK) | -100% vs 구독형 | 2026-07, [openworker.com](https://openworker.com) |
| 코드 규모 | Python 약 3.2만 줄·119 파일·78 테스트 | n/a (신규) | 2026-07, [MarkTechPost](https://www.marktechpost.com/2026/07/23/andrew-ng-just-released-openworker-an-open-source-local-first-desktop-ai-coworker-that-returns-finished-deliverables-instead-of-chat/) |

**Top Takeaways**

- OpenWorker는 대화 응답이 아니라 완성된 산출물(문서·Slack 메시지·캘린더 갱신·인박스 정리)을 반환한다. [openworker.com](https://openworker.com)
- 30종 모델 BYOK와 Ollama 로컬 실행으로 제품 자체엔 돈이 흐르지 않는다. MIT 라이선스가 무료를 보증한다. [GitHub](https://github.com/andrewyng/openworker)
- 대화·토큰·키는 로컬에 남고, 클라우드는 선택적 OAuth 중개만 맡는다. 프라이버시가 기본값이다. [MarkTechPost](https://www.marktechpost.com/2026/07/23/andrew-ng-just-released-openworker-an-open-source-local-first-desktop-ai-coworker-that-returns-finished-deliverables-instead-of-chat/)
- 모든 도구 호출은 read·write_local·exec·external 4단계 위험 등급으로 분류돼 승인 게이트를 거친다. [The AI Agent Index](https://theaiagentindex.com/agents/openworker)
- macOS는 서명·공증 빌드로 자동 업데이트되나, Windows는 아직 미서명이라 SmartScreen 경고가 뜬다. [GitHub](https://github.com/andrewyng/openworker)

### Key Insights

- **[조직]** 폐쇄형 구독 대신 BYOK를 쓰면 시트 단위 요금이 사라지고 비용이 토큰 사용량으로 이동한다.
- **[산업]** 에이전트 경쟁축이 '누가 더 똑똑한가'에서 '개방성·프라이버시·모델 자유를 누가 쥐는가'로 갈라진다.
- **[패러다임]** 에이전트의 단위가 '답변(answer)'에서 '결과물(outcome)'로 바뀌면 성능 기준 자체가 재정의된다.

---

## 2. 핵심 내용 — Andrew Ng가 개방성·로컬·모델 자유를 한 제품에 같이 묶었다

이 섹션은 "OpenWorker가 무엇을 어떻게 다르게 하고, 폐쇄형 대비 무엇이 진짜 다른가"에 답한다.

### 2-1. 제품 개요 — '답'이 아니라 '결과물'을 손에 쥐여준다

**핵심 한 줄**: 대화창이 아니라 완성된 산출물이 나온다.

OpenWorker의 태그라인은 "AI that gets your everyday tasks done"과 "Ask for an outcome, not just an answer"다. [openworker.com](https://openworker.com) 사용자는 프롬프트가 아니라 결과물을 요청한다. 고객 브리프, 실제 수치가 담긴 Slack 답신, 정리된 캘린더, 분류된 인박스가 그 결과물이다. [MarkTechPost](https://www.marktechpost.com/2026/07/23/andrew-ng-just-released-openworker-an-open-source-local-first-desktop-ai-coworker-that-returns-finished-deliverables-instead-of-chat/)

에이전트는 요청을 단계로 쪼개고, 로컬 파일과 연결된 앱을 넘나들며 작업한다. 중요한 동작 직전에는 사람에게 확인을 받는다. "Ready for real work, not just chat"이라는 포지셔닝이 이 흐름을 압축한다. [openworker.com](https://openworker.com)

기술 스택은 Tauri 2 + React 18 데스크톱 셸 위에 로컬 Python FastAPI 서버(127.0.0.1:8765)를 얹은 구조다. aisuite 라이브러리를 토대로 한다. [The AI Agent Index](https://theaiagentindex.com/agents/openworker) 코드 규모는 Python 약 3.2만 줄, 파일 119개, 백엔드 테스트 78개로 프로토타입이 아니라 프로덕션급 규모다. [MarkTechPost](https://www.marktechpost.com/2026/07/23/andrew-ng-just-released-openworker-an-open-source-local-first-desktop-ai-coworker-that-returns-finished-deliverables-instead-of-chat/)

### 2-2. 핵심 역량 — 로컬 우선·모델 자유·승인 게이트가 세 기둥이다

**핵심 한 줄**: 키도 데이터도 내 기계에 남는다.

성숙도·시점: 태동기·즉시·중요.

첫째, 로컬 우선이다. 에이전트 루프, 대화, 커넥터 토큰, 모델 키가 모두 사용자 기계에 머문다. 클라우드 구성 요소는 선택적 OAuth 핸드셰이크(Auth0 중개) 하나뿐이며 토큰은 클라우드에 저장되지 않는다. [MarkTechPost](https://www.marktechpost.com/2026/07/23/andrew-ng-just-released-openworker-an-open-source-local-first-desktop-ai-coworker-that-returns-finished-deliverables-instead-of-chat/)

둘째, 모델 자유다. OpenAI·Anthropic·Google 클라우드 모델부터 DeepSeek·Qwen·Mistral·Kimi·GLM 같은 오픈웨이트, Together·Fireworks 호스팅, Ollama 완전 로컬까지 30종을 작업별로 바꿔 붙인다. [openworker.com](https://openworker.com)

셋째, 승인 게이트다. 모든 도구 호출은 read(로컬 읽기)·write_local(로컬 쓰기)·exec(코드 실행)·external(외부 호출) 4단계 위험 등급으로 분류된다. 사용자가 등급을 한 번 승인하면 그 가드레일 안에서만 작동한다. [The AI Agent Index](https://theaiagentindex.com/agents/openworker)

- OpenWorker  ▓▓▓▓▓▓▓▓▓▓ 개방성(오픈소스+로컬+BYOK)
- Claude Cowork  ▓▓░░░░░░░░ 폐쇄·구독·자사 모델
- ChatGPT Work   ▓▓░░░░░░░░ 폐쇄·구독·자사 모델
- MS Scout       ▓▓▓░░░░░░░ 폐쇄·M365 종속

*Bar 1칸 = 개방성 상대 점수, 데이터: 각사 2026-07 공개 사양 기준*

### 2-3. 활용 시나리오 — 지식노동 4개 직무에 프리셋을 붙였다

**핵심 한 줄**: 영업·비서·마케팅·운영이 첫 타깃이다.

OpenWorker는 4개 직무 프리셋을 기본 제공한다. 영업(계정 리서치·미팅 준비·후속 초안), 비서(캘린더 관리·인박스 분류·하루 정리), 마케팅(성과 추적·리포트·지출 귀속), 운영 온콜(알림 분류·런북 참조·인시던트 문서화)이다. [openworker.com](https://openworker.com) 계정 리뉴얼, 인시던트 대응, 스프린트 기획도 문서화된 유스케이스다.

25종 이상 커넥터가 이 시나리오를 뒷받침한다. GitHub·Slack·Jira·Notion·Linear·HubSpot·Outlook·monday.com·Gmail·Google Calendar에 더해 터미널과 로컬 파일에 직접 접근한다. [GitHub](https://github.com/andrewyng/openworker) Slack에서 @OpenWorker를 멘션하면 데스크톱 작업 세션이 트리거되고, 아침 브리프·주간 리포트 같은 반복 작업은 스케줄로 돈다. [enterprisedna](https://enterprisedna.co/resources/ai-pulse/ai-pulse-2026-07-24-andrew-ng-open-sourced-openworker/)

### 2-4. 경쟁 비교 — 오픈소스 BYOK가 폐쇄 SaaS 구독의 반대편에 섰다

**핵심 한 줄**: 축이 성능이 아니라 소유권으로 옮겼다.

성숙도·시점: 과열기·즉시·긴급.

| 차원 | 폐쇄 SaaS 구독 (Claude Cowork·ChatGPT Work·MS Scout) | OpenWorker (오픈소스 BYOK) |
|------|------|------|
| 라이선스 | 상용·비공개 | MIT 오픈소스, 무료 보증 |
| 과금 | 시트·구독($19~수십 달러/월) | 제품 $0, 모델 사용료만 직접 지불 |
| 모델 | 자사 모델 고정 | 30종 자유 선택·교체 |
| 데이터 위치 | 벤더 클라우드 경유 | 로컬 우선, 키·토큰 온디바이스 |
| 확장 | 벤더 로드맵 의존 | 커뮤니티 기여·포크 |
| 지원 | 벤더 SLA·컴플라이언스 | 자기 책임, SLA 없음 |

Claude Cowork는 2026-04 정식 출시된 데스크톱 통합 에이전트로 파일 시스템 접근·스케줄 작업을 제공하며, 프롬프트의 36%가 코딩 작업이다. [chatgptaihub](https://chatgptaihub.com/chatgpt-work-vs-claude-cowork-definitive-comparison/) ChatGPT Work는 2026-07-09 출시돼 브라우저 기반 웹 워크플로에 강하고 Plan 모드로 실행 전 단계를 미리 본다. [allwork](https://allwork.space/2026/07/openai-challenges-claude-cowork-with-cheaper-chatgpt-work-agent-for-non-coders) OpenWorker는 이 둘과 달리 로컬 파일 파이프라인에 무게를 두면서 구독을 아예 없앴다.

**함의 (So what)**
- **[조직]** BD·마케팅 팀은 90일 안에 BYOK 토큰 비용과 폐쇄형 시트 요금을 나란히 계측한다.
- **[산업]** Anthropic·OpenAI·Microsoft의 구독 방어선에 무료 오픈소스가 가격 하방 압력을 건다.
- **[패러다임]** "에이전트는 SaaS로 판다"는 가정이 "에이전트는 표준 유틸리티로 배포한다"로 흔들린다.

**지켜볼 것**: 폐쇄형 벤더가 BYOK·로컬 옵션을 방어적으로 도입하는지.

**왜 진짜 중요한가**
세 기둥이 따로 있었으면 흔한 오픈소스 프로젝트였다. 개방성·로컬·모델 자유가 Andrew Ng 브랜드와 같이 묶였기 때문에, 폐쇄형 구독이 독점하던 '결과물형 에이전트' 카테고리에 처음으로 대중적 대항 서사가 생겼다. 모델만 갈아끼우는 도입 전략은 6개월 뒤 소유권 논쟁 앞에서 다시 검토된다.

다음 섹션은 이 제품이 조직·산업·패러다임에 무엇을 의미하는지 본다.

---

## 3. 인사이트 — 개방성이 신뢰가 되고, 신뢰가 확산이 된다

이 섹션은 "OpenWorker의 개방·로컬·무료 조합이 조직·시장·기술 가정에 무엇을 바꾸는가"에 답한다.

### 3-1. 조직 차원 — 도입 결정이 '구매 승인'에서 '거버넌스 설계'로 바뀐다

**[조직]** 마케팅·기획 조직은 폐쇄형 파일럿과 OpenWorker를 병렬 검증한다. 시점은 이번 분기, 책임자는 PM·데이터 오너, KPI는 시트 요금 절감액과 토큰 사용량이다.

**[조직]** 로컬 우선이라 민감 데이터가 기계를 떠나지 않는다. 대신 4단계 위험 등급과 승인 모드를 누가 설정·감사하는지 내부 SOP를 만들어야 한다. [The AI Agent Index](https://theaiagentindex.com/agents/openworker)

**[조직]** 벤더 SLA가 없으므로 장애·보안 책임이 사용자에게 넘어온다. 온콜 프리셋을 쓰더라도 인시던트 책임 주체를 문서로 못 박아야 한다.

### 3-2. 산업 차원 — 가격·소유권 축에서 폐쇄형이 방어에 몰린다

**[산업]** Anthropic Claude Cowork, OpenAI ChatGPT Work, Microsoft Scout는 시트·구독으로 수익을 낸다. [developersdigest](https://www.developersdigest.tech/blog/chatgpt-work-vs-claude-cowork-2026) 무료 MIT 대항마가 등장하면 이들은 가격이 아니라 통합 깊이·지원·컴플라이언스로 차별화를 옮겨야 한다.

**[산업]** BYOK는 에이전트 계층과 모델 계층을 분리한다. 모델 공급사(OpenAI·Anthropic·Google·DeepSeek)는 여전히 토큰으로 돈을 벌지만, 에이전트 껍데기의 마진은 0으로 수렴한다. [openworker.com](https://openworker.com)

**[산업]** 로컬·온디바이스 에이전트는 이미 흐름이다. Open Interpreter·Goose·Leon·Hermes Desktop이 앞서 있고, 2025 Stack Overflow 조사에서 개발자 81%가 AI 에이전트 데이터 프라이버시를 우려했다. [digitalapplied](https://www.digitalapplied.com/blog/on-device-local-ai-agents-2026-privacy-cost-stack-forecast) OpenWorker는 이 수요에 브랜드를 붙였다.

### 3-3. 패러다임 차원 — '대화형'에서 '결과물형'으로 단위가 이동한다

**[패러다임]** 에이전트의 산출 단위가 답변에서 결과물로 바뀐다. 평가 기준이 '응답 품질'에서 '완성된 산출물의 사용 가능성'으로 재정의된다.

| 폐기된 가정 | 새 가정 |
|------------|---------|
| "에이전트는 대화로 돕는다" | "에이전트는 완성된 산출물을 반환한다" |
| "에이전트는 SaaS 구독으로 판다" | "에이전트는 무료 오픈소스 유틸리티로 배포한다" |
| "모델은 벤더가 고정한다" | "모델은 사용자가 작업별로 고른다" |
| "데이터는 클라우드를 거친다" | "데이터는 로컬에 남고 클라우드는 선택이다" |

**[패러다임]** 코딩 에이전트 위에 유틸리티 앱이 쏟아지는 흐름과 맞닿는다. Andrew Ng는 에이전트형 코딩·개발 피드백·외부 피드백 3개 루프로 0-to-1 제품을 빠르게 만든다고 정리한다. [explainx](https://explainx.ai/blog/andrew-ng-three-loops-0-to-1-products-2026) OpenWorker는 그 방법론의 자기 증명이다.

### 3-4. 권위 인용 — 창업자가 직접 카테고리를 규정했다

> **Andrew Ng** · 2026-07-23 · [X](https://x.com/AndrewYNg/status/2080333504446108104)
>
> "Announcing OpenWorker! An open-source agent that doesn't just chat with you, but delivers finished work -- like hand you a polished document, send a slack message, or update a calendar entry. It works across your files and everyday tools, produces the deliverable, and checks in before doing anything consequential."
>
> *OpenWorker를 공개한다. 대화만 하는 게 아니라 완성된 결과물을 건네는 오픈소스 에이전트다. 파일과 일상 도구를 넘나들며 산출물을 만들고, 중요한 동작 전에는 확인을 받는다.*
>
> 컨텍스트: Andrew Ng가 제품을 '대화'가 아니라 '결과물' 카테고리로 직접 규정한 창업자 서사. 브랜드 파워가 카테고리 정의력으로 작동한다.

**왜 진짜 중요한가**
개방성·로컬·무료는 그 자체로는 흔한 오픈소스 미덕이다. 문제는 신뢰와 확산인데, DeepLearning.AI·AI Fund·Coursera로 쌓인 Andrew Ng의 교육자 신뢰가 이 미덕에 배포력을 붙인다. 7일 만의 별 4배 증가는 기능이 아니라 서사가 만든 초기 채택 곡선이다.

---

## 4. 향후 전망 — 무료 오픈소스가 표준을 노리면 폐쇄형은 통합으로 후퇴한다

이 섹션은 "OpenWorker가 단기·중기·장기에 무엇을 바꾸고, 무엇을 지켜봐야 하는가"에 답한다.

### 4-1. Three Horizons — 단기 채택, 중기 표준화, 장기 배포 모델 이동

| Horizon | 기간 | 전망 |
|---------|------|------|
| **H1 (단기)** | ~6개월 | **[전망]** 개발자·얼리어답터 중심으로 별·포크가 계속 늘고, Windows 서명 완료 시 비개발자 유입이 열린다. 가능성 높음(>60%). |
| **H2 (중기)** | 1~2년 | **[전망]** 폐쇄형 벤더가 BYOK·로컬 옵션을 방어적으로 도입할 가능성이 높다. 검증 시점 2027-Q2. |
| **H3 (장기)** | 3~5년 | **[추론]** 결과물형·로컬 에이전트가 표준 유틸리티로 자리 잡고, 에이전트 껍데기의 상용 마진이 구조적으로 얇아지는 시나리오. <60%. |

**[전망]** 2027-Q1까지 OpenWorker GitHub 별이 2만 개를 넘는다. 기각 조건: 6개월간 커밋·릴리스 활동이 멈추면 이 전망은 틀린 것.

### 4-2. 리스크와 대응

| 리스크 | 등급 | 대응 |
|--------|------|------|
| 셋업 장벽(BYOK 키·Ollama 설정, 무료 클라우드 없음) | 중간 | 비개발자용 온보딩 가이드·프리셋 키 발급 절차 내부 표준화 |
| 벤더 지원·SLA 부재 | 높음 | 인시던트·보안 책임 주체를 도입 전 문서로 명시 |
| Windows 미서명(SmartScreen 경고) | 중간 | 서명 완료 전까지 macOS 우선 파일럿, 배포 채널 통제 |
| 제3자 인증·G2/Capterra 부재 | 중간 | 컴플라이언스 요구 조직은 내부 감사로 보완, 규제 데이터 배제 |
| 별 수치 소스 간 편차(3.4k~7.6k) | 낮음 | 채택 판단은 별이 아니라 커밋·릴리스·이슈 활동으로 |

### 4-3. 행동 등급 (Now / Next / Later)

**Now (이번 분기)**: PM·데이터 오너가 macOS에서 BYOK로 마케팅·비서 프리셋을 파일럿한다. KPI는 산출물 사용 가능률과 토큰 비용.

**Next (3~6개월)**: 폐쇄형 시트 요금 대비 BYOK 총비용(TCO, 총소유비용)을 계측하고, 4단계 위험 등급 승인 SOP를 확정한다.

**Later (6개월+)**: 로컬·온디바이스 에이전트 표준화와 폐쇄형 벤더의 BYOK 대응을 모니터링하고 도구 포트폴리오를 재조정한다.

### 4-4. 지난 분기 예측 회고

첫 발행이므로 회고 표를 면제한다. 다음 분기(2026-Q4) 리포트에서 H1 별 증가·Windows 서명 완료·폐쇄형 BYOK 대응 예측을 검증한다.

---

## Appendix

- **아키텍처 상세**: Tauri 2 + React 18 셸 / 로컬 Python FastAPI(127.0.0.1:8765) / vetted 로컬 도구(files·git·ripgrep 검색·shell·todo) + 호스티드 통합 / 30종 모델 라우터 / aisuite 기반. [MarkTechPost](https://www.marktechpost.com/2026/07/23/andrew-ng-just-released-openworker-an-open-source-local-first-desktop-ai-coworker-that-returns-finished-deliverables-instead-of-chat/)
- **플랫폼**: macOS(Apple Silicon) 서명·공증·자동 업데이트 / Windows 10·11 미서명(코드 서명 진행 중). [GitHub](https://github.com/andrewyng/openworker)
- **편집 평가**: The AI Agent Index 4.0/5 — 자동화 4·통합 깊이 5·가격 투명성 5·독립 근거 3·셋업 정확성 4. G2·Capterra 미등록, 제3자 보안 인증 없음. [The AI Agent Index](https://theaiagentindex.com/agents/openworker)
- **확인된 정보 부족**: DeepLearning.AI·AI Fund의 공식 지원·자금 구조와 OpenWorker의 직접 관계는 1차 문서로 확인되지 않았다. Andrew Ng·Rohit Prasad 공동 공개 사실만 확인됨.

## Glossary — 이 리포트에서 쓴 용어

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| BYOK | Bring Your Own Key | 사용자가 모델 API 키를 직접 연결·과금 |
| MIT | MIT License | 사용·수정·재배포가 자유로운 오픈소스 라이선스 |
| TCO | Total Cost of Ownership | 총소유비용 |
| SLA | Service Level Agreement | 서비스 수준 보증 계약 |
| OAuth | Open Authorization | 토큰 기반 위임 인증 표준 |
| SOP | Standard Operating Procedure | 표준 운영 절차 |
| 로컬 우선 | local-first | 데이터·연산을 클라우드가 아닌 사용자 기계에 두는 설계 |

## 출처

1. [OpenWorker 공식 사이트](https://openworker.com) — Tier 0 (제품 1차)
2. [GitHub · andrewyng/openworker](https://github.com/andrewyng/openworker) — Tier 0 (공식 저장소, MIT)
3. [Andrew Ng · X 공개 발표](https://x.com/AndrewYNg/status/2080333504446108104) — Tier 0 (창업자 공식 발표)
4. [MarkTechPost — OpenWorker 분석](https://www.marktechpost.com/2026/07/23/andrew-ng-just-released-openworker-an-open-source-local-first-desktop-ai-coworker-that-returns-finished-deliverables-instead-of-chat/) — Tier 1
5. [StartupHub.ai — Ng's OpenWorker](https://www.startuphub.ai/ai-news/startup-news/2026/ng-s-openworker-ai-that-delivers) — Tier 1
6. [Enterprise DNA — Andrew Ng open-sourced OpenWorker](https://enterprisedna.co/resources/ai-pulse/ai-pulse-2026-07-24-andrew-ng-open-sourced-openworker/) — Tier 1
7. [The AI Agent Index — OpenWorker Review](https://theaiagentindex.com/agents/openworker) — Tier 2
8. [OpenAI ChatGPT Work vs Claude Cowork 비교](https://chatgptaihub.com/chatgpt-work-vs-claude-cowork-definitive-comparison/) — Tier 2 (경쟁 비교)
9. [Allwork — ChatGPT Work 출시](https://allwork.space/2026/07/openai-challenges-claude-cowork-with-cheaper-chatgpt-work-agent-for-non-coders) — Tier 1
10. [Developers Digest — Cowork vs Work 2026](https://www.developersdigest.tech/blog/chatgpt-work-vs-claude-cowork-2026) — Tier 2
11. [Digital Applied — 온디바이스 에이전트 2026](https://www.digitalapplied.com/blog/on-device-local-ai-agents-2026-privacy-cost-stack-forecast) — Tier 2 (시장 흐름)
12. [ExplainX — Andrew Ng 3 Loops](https://explainx.ai/blog/andrew-ng-three-loops-0-to-1-products-2026) — Tier 2
13. [Anthropic — Claude Cowork](https://www.anthropic.com) — Tier 0 (경쟁 제품 원본 프레임)
14. [OpenAI — ChatGPT Work](https://openai.com) — Tier 0 (경쟁 제품 원본 프레임)
15. [McKinsey — Three Horizons of Growth](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/enduring-ideas-the-three-horizons-of-growth) — Tier 0 (분석 프레임)
16. [Gartner — Hype Cycle Methodology](https://www.gartner.com/en/research/methodologies/gartner-hype-cycle) — Tier 0 (성숙도 프레임)

<!-- nav-start -->
---

← [이전 2026-07-24](<20260724-AI-마케팅-apple-personal-context>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-07-29](<20260729-AI-전략리서치-apple-smart-home>) →
<!-- nav-end -->
