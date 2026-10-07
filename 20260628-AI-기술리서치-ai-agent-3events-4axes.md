# MS Build·Google I/O·WWDC 2026 AI 에이전트 — Perception·Agent Core·24/7·Team 4축 정리

*📅 2026-06-28 · 🏷️ tech-research*

---

## 1. Executive Summary

**2026년 상반기 3대 개발자 행사는 AI 에이전트를 OS·플랫폼의 1급 시민으로 격상시키며 네 축으로 수렴했다.** Microsoft Build(6/2~4), Google I/O(5/19), Apple WWDC(6/8)는 각각 다른 강점으로, 에이전트의 인지(Perception)·핵심엔진(Agent Core)·상시작동(24/7)·팀협업(Team Agent) 네 영역을 채웠다 [S-01][S-10][S-20].

**상황**: 세 회사 모두 에이전트를 단일 기능이 아니라 OS·클라우드·거버넌스를 관통하는 수직 스택으로 재정의했다 [S-01][S-13].
**판단**: Microsoft는 거버넌스·런타임, Google은 모델·상시 에이전트, Apple은 온디바이스 인지·프라이버시에서 앞선다 [S-04][S-11][S-21].
**액션**: 도입 측은 "어느 축이 약한가"를 네 축으로 점검하고, 행사별 강점을 조합해 설계한다 [S-01][S-11][S-22].
**신뢰도**: 높음 — 공식 1차 출처(Microsoft·Google·Apple 공식 블로그·문서) 다수 + 적대적 검증으로 GA 과장 3건 폐기. 단 self-reported 벤치마크는 독립 재현 없음 [S-01][S-08].

### 기술 성숙도 지표 (대표 발표)

| 지표 | 수치 | 상태 | IRL | 출처 |
|------|------|------|-----|------|
| Gemini 3.5 Flash Terminal-Bench 2.1 | 76.2% | GA | 8 | [S-11] |
| Gemini 3.5 Flash MCP Atlas | 83.6% | GA | 8 | [S-11] |
| MS CodeAct 속도/토큰 (self-reported) | +52.4% 빠름·-63.9% 토큰 | Alpha | 4 | [S-05] |
| Apple Foundation Models 무료 PCC 기준 | 첫 다운로드 200만 미만 개발자 | dev preview | 6 | [S-22] |
| MS procedural memory 성공률 (self-reported) | +7~14%p | preview | 5 | [S-06] |

### 산업 채택 신호 (참고)

| 신호 | 수치 | 출처 |
|------|------|------|
| Google AI Mode 월 사용자 | 10억+ (쿼리 분기마다 2배+) | [S-12] |
| Apple-Google Gemini 계약(보도) | 연 약 $1B, 1.2조 파라미터 MoE | [S-26] |

**Top Findings**

- Microsoft는 에이전트를 OS·Entra 신원·Agent 365 거버넌스로 묶어 "관리 가능한 에이전트"에 집중했다 [S-01][S-04].
- Google은 Gemini 3.5 Flash(GA) + Antigravity 하네스 + Gemini Spark(24/7 개인 에이전트)로 모델·상시작동을 앞세웠다 [S-11][S-13][S-14].
- Apple은 새 Siri AI와 Foundation Models 프레임워크로 온디바이스 인지·프라이버시·앱 내 행동에 집중했고, Gemini 1.2조 모델을 Private Cloud Compute에서 돌린다(보도) [S-21][S-22][S-26].
- 검증 캐비앗: 일부 "GA" 주장은 실제 preview였고(MS 3건 폐기), Apple 새 Siri는 2026 하반기 베타·가을 정식이다 [S-08][S-21].

### Key Insights

- **[연구]** 인지(Perception) 축은 멀티모달 생성(Google Omni)·온디바이스 화면이해(Apple)로 갈라졌다 — 통합 평가 표준이 없다 [S-10][S-21].
- **[엔지니어링]** 핵심엔진은 "모델+하네스+런타임"으로 재정의됐다 — 모델만으로는 에이전트가 아니다 [S-05][S-13].
- **[조직]** 24/7·팀 에이전트는 신원·거버넌스 없이는 못 쓴다 — Entra Agent ID 같은 신원 계층이 도입 전제다 [S-04].

## 2. 행사별 개요

**세 행사는 같은 목적지를 다른 길로 향했다.**

- Microsoft Build 2026: "에이전트 = 애플리케이션 스택의 새 레이어." 컨텍스트(Microsoft IQ)·빌드(Agent Framework+Foundry)·런타임(Foundry Hosted Agents+Windows)·거버넌스(Agent 365+Entra Agent ID)·상호운용(MCP·A2A)을 수직 통합했다 [S-01][S-02].
- Google I/O 2026: "에이전트형 Gemini 시대." Gemini 3.5 Flash(GA)를 일꾼 모델로, Antigravity를 단일 에이전트 플랫폼으로, Gemini Spark를 상시 개인 에이전트로 내세웠다 [S-11][S-13][S-14].
- Apple WWDC 2026(6/8): 미뤄졌던 "더 개인화된 Siri"가 Siri AI로 도착했고, Foundation Models 프레임워크가 대폭 확장됐다. 온디바이스+Private Cloud Compute 구조에 프라이버시를 최우선으로 뒀다 [S-21][S-22].

**왜 진짜 중요한가**: 세 회사의 강점이 정확히 네 축으로 나뉜다 [S-04][S-11][S-21]. 따라서 어느 한 행사만 보면 에이전트의 한 면만 본다. 아래 네 축으로 묶어야 전체 그림이 보인다.

## 3. 축 1 — Perception (에이전트가 보고 감지하는 능력)

**인지 축은 '생성형 멀티모달'(Google)과 '온디바이스 화면 이해'(Apple)로 갈렸고, Microsoft는 UI 직접 조작으로 접근했다.**

### 3-1. 세 행사의 인지 발표

- Google — Gemini Omni / Omni Flash: 텍스트·오디오·이미지·영상 입력에서 무엇이든 생성·편집하는 멀티모달 모델. "세계 이해·멀티모달·편집의 도약"으로 소개됐고 Omni Flash가 당일 롤아웃됐다 [S-10]. Gemini Live는 음성·화면 공유 실시간 대화를 잇는다 [S-12].
- Apple — Siri 화면 인지(onscreen awareness): Siri가 화면에 보이는 콘텐츠를 이해하고 그에 대해 행동한다("이 메시지", "저 사진"). 개발자 메커니즘은 앱 화면 뷰를 앱 엔티티에 매핑하는 View Annotations API이며, Core Spotlight 시맨틱 인덱싱으로 개인 맥락(메시지·메일·사진)을 검색한다 [S-21][S-23]. Foundation Models가 이미지 입력을 받아 온디바이스로 시각 추론한다 [S-22].
- Microsoft — Computer-Using Agents(CUA, GA): API 없는 프로세스를 위해 에이전트가 웹·데스크톱 앱 UI를 직접 보고 조작한다 [S-03]. 인지 자체보다 "화면을 보고 행동"하는 쪽에 가깝다.

| 항목 | Microsoft | Google | Apple |
|------|-----------|--------|-------|
| 대표 | CUA(UI 조작) | Gemini Omni | Siri 화면 인지 |
| 방식 | 데스크톱·웹 UI 조작 | 생성형 멀티모달 | 온디바이스 화면·개인맥락 |
| 상태 | GA | Omni Flash 롤아웃 | 베타(하반기) |
| 강점 | 레거시 앱 자동화 | 영상까지 생성·편집 | 프라이버시·맥락 |
| 출처 | [S-03] | [S-10] | [S-21][S-22] |

**왜 진짜 중요한가**: 인지의 정의가 회사마다 다르다 [S-10][S-21]. Google은 "세계를 생성·편집", Apple은 "내 화면·내 데이터를 이해", Microsoft는 "남의 UI를 조작"이다. 도입 목적(콘텐츠 생성이냐, 개인 비서냐, 레거시 자동화냐)에 따라 고를 축이 갈린다. 다음 축은 이 인지를 행동으로 잇는 핵심 엔진이다.

## 4. 축 2 — Agent Core (핵심 엔진: 모델·하네스·런타임)

**핵심 엔진은 더 이상 모델 한 덩어리가 아니라 '모델+하네스+런타임'으로 재정의됐다.**

### 4-1. 세 행사의 핵심 엔진

- Google — Gemini 3.5 Flash + Antigravity: Flash가 장기 에이전트 작업·코드 실행에 맞춰 GA됐고(Terminal-Bench 2.1 76.2%, MCP Atlas 83.6%), Antigravity가 단일 에이전트 하네스로 자리잡았다 [S-11][S-13]. Managed Agents API는 한 번의 호출로 추론·계획·도구호출·코드실행·웹브라우징을 하는 원격 리눅스 샌드박스를 띄운다 [S-13].
- Microsoft — Agent Framework(MAF) + Agent Harness + Foundry: MAF가 AutoGen·Semantic Kernel을 단일 SDK로 수렴했고(GA는 4월), Build에서 Agent Harness(자동 컨텍스트 압축·파일메모리·승인 워크플로)와 CodeAct(샌드박스 마이크로VM에서 모델이 작성한 Python 실행, self-reported -63.9% 토큰)를 발표했다 [S-02][S-05]. Foundry Agent Service가 관리형 런타임을 제공한다(GA 7월 예정) [S-07].
- Apple — Siri AI + Foundation Models + App Intents: LLM 기반 새 Siri가 세계 지식·개인 맥락·시스템 전역 행동을 한다 [S-21]. Foundation Models 프레임워크가 동적 프로파일(세션 중 모델·도구·추론수준 교체)·구성가능 추론·도구호출 모드를 제공하고, 서드파티 모델(Claude·Gemini)도 통합한다 [S-22]. App Intents가 행동(도구) 계층의 유일 표준이 되고 SiriKit은 폐기됐다 [S-24].

| 항목 | Microsoft | Google | Apple |
|------|-----------|--------|-------|
| 핵심 모델 | Foundry 카탈로그 멀티모델 | Gemini 3.5 Flash | Apple Foundation Models(+Gemini) |
| 하네스/런타임 | Agent Harness·Foundry·MXC | Antigravity·Managed Agents | Foundation Models 프레임워크 |
| 도구 계층 | MCP·Toolboxes | 함수호출·WebMCP | App Intents·App Schemas |
| 상태 | GA/preview 혼재 | Flash GA | dev preview |
| 출처 | [S-02][S-05][S-07] | [S-11][S-13] | [S-21][S-22][S-24] |

**왜 진짜 중요한가**: 세 회사 모두 "모델만으로는 에이전트가 안 된다"는 데 합의했다 [S-05][S-13][S-22]. 모델 추론이 셸·파일·승인 같은 실제 실행과 만나는 하네스 계층이 핵심이고, 그래서 Antigravity·Agent Harness·Foundation Models 프레임워크가 전면에 나왔다. 다음 축은 이 엔진을 사람이 안 봐도 계속 돌리는 상시작동이다.

## 5. 축 3 — 24/7 (상시 작동·백그라운드·자율 에이전트)

**상시 에이전트는 Google이 가장 앞서고, Microsoft는 거버넌스 기반 자율, Apple은 기능 단위 선제성에 머문다.**

### 5-1. 세 행사의 상시 작동

- Google — Gemini Spark + Daily Brief + Information Agents: Spark는 "노트북을 닫아도 대신 행동하는 24/7 개인 에이전트"로, 전용 클라우드 VM에서 돌며 예산 한도 내 결제까지 한다(트러스티드 테스터→Ultra 베타) [S-14]. Daily Brief는 밤사이 메일·캘린더를 정리해 선제 제안하고, Information Agents는 웹을 24/7 모니터링한다 [S-15]. Jules는 백그라운드 비동기 코딩 에이전트다 [S-16].
- Microsoft — Microsoft Scout + Foundry Hosted Agents: Scout는 미팅 준비·일정 충돌·루틴을 선제 처리하는 개인 work agent로, 공유 계정이 아니라 거버넌스된 Entra 신원으로 동작한다 [S-04]. Foundry Hosted Agents·Durable Workflows는 장애를 견디며 분·시간·일 단위 장기 작업을 체크포인트와 함께 실행한다 [S-07][S-02].
- Apple — Agentic Passwords + Safari Notify Me: Passwords가 약한 비밀번호를 자동으로 바꾸고, Safari가 페이지 변화를 감시해 알린다. 단 완전 자율 상시 루프가 아니라 기능 단위 선제성에 가깝다 [S-21].

| 항목 | Microsoft | Google | Apple |
|------|-----------|--------|-------|
| 대표 | Microsoft Scout | Gemini Spark | Agentic Passwords |
| 자율 범위 | 거버넌스된 개인 work agent | 노트북 꺼도 대신 행동 | 기능 단위 선제 |
| 지속성 | Durable Workflows(일 단위) | 전용 VM 상시 | 페이지 감시 등 |
| 상태 | preview | 베타(미국 Ultra) | 가을 정식 |
| 출처 | [S-04][S-07] | [S-14][S-15] | [S-21] |

**왜 진짜 중요한가**: 24/7 자율은 가장 강력하지만 가장 위험하다 [S-14][S-04]. Google은 결제·행동 권한을 주되 예산 한도·승인 게이트를 달았고, Microsoft는 아예 신원·거버넌스를 전제로 깔았다. 자율의 크기는 통제 장치의 크기와 함께 가야 한다. 다음 축은 이 에이전트들이 사람·다른 에이전트와 협업하는 방식이다.

## 6. 축 4 — Team Agent (멀티에이전트·팀 협업·조직 배포)

**팀 에이전트는 Microsoft의 거버넌스 평면이 가장 성숙하고, Google은 엔터프라이즈 플랫폼, Apple은 앱 내 멀티에이전트 패턴에 머문다.**

### 6-1. 세 행사의 팀·협업

- Microsoft — Agent 365 + Entra Agent ID + A2A: Agent 365가 조직 전반의 에이전트 인벤토리·권한·활동을 관리하는 중앙 control plane이고, 모든 에이전트가 전용 Entra 신원을 받아 귀속·감사된다 [S-04]. MAF는 멀티에이전트 handoff 오케스트레이션을 GA했고, A2A 통신이 Work IQ·Foundry에서 지원된다(단 "GA" 표현은 정정) [S-02][S-08].
- Google — Gemini Enterprise Agent Platform + Subagents + CodeMender: 보안·거버넌스 내장 엔터프라이즈 에이전트 플랫폼이 GA됐고, Antigravity가 전문 서브에이전트를 띄운다 [S-17][S-13]. CodeMender는 취약점을 찾아 패치를 적용하는 자율 보안 에이전트다 [S-17]. 과학용 멀티에이전트 "아이디어 토너먼트"도 공개됐다 [S-18].
- Apple — 앱 내 멀티에이전트 패턴 + 크로스앱 행동: Siri가 App Intents로 앱을 넘나드는 멀티스텝 작업을 하고, Foundation Models가 Baton-Pass(프로파일 간 협업 인계)·Phone-a-Friend(격리 자식 세션 자문) 같은 SDK 수준 멀티에이전트 패턴을 제공한다 [S-22][S-24]. 단 전용 엔터프라이즈 팀 에이전트 제품은 없었다 [S-21].

| 항목 | Microsoft | Google | Apple |
|------|-----------|--------|-------|
| 조직 거버넌스 | Agent 365·Entra Agent ID | Gemini Enterprise Platform | (없음) |
| 멀티에이전트 | MAF handoff·A2A | Subagents·과학 토너먼트 | Baton-Pass·Phone-a-Friend |
| 협업 표면 | M365·Teams | Workspace·Gmail | 앱 내 App Intents |
| 상태 | GA/preview | 플랫폼 GA | dev preview |
| 출처 | [S-04][S-02] | [S-17][S-13] | [S-22][S-24] |

**왜 진짜 중요한가**: 팀·조직 단위 배포에서 갈리는 건 모델이 아니라 신원·거버넌스다 [S-04]. Microsoft가 Entra Agent ID·Agent 365로 "누가 무엇을 했나"를 추적 가능하게 만든 게 엔터프라이즈에서 결정적 차별점이다. Apple은 개인 기기 안의 협업에, Google은 그 중간에 있다.

## 7. 종합 인사이트와 전망

**세 회사의 강점이 네 축에 정확히 분산돼, 단일 승자가 아니라 축별 리더가 존재한다.**

축별로 보면 인지는 Google(생성)·Apple(온디바이스), 핵심엔진은 Google·Microsoft, 24/7은 Google, 팀은 Microsoft가 앞선다 [S-11][S-14][S-04]. 공통점은 셋 다 "모델+하네스+신원+거버넌스"를 한 스택으로 본다는 것이다 [S-01][S-13][S-22].

### 7-1. Three Horizons

| 시점 | 전망 |
|------|------|
| 지금 | GA된 핵심(Gemini 3.5 Flash·MAF·App Intents)은 바로 도입 가능, 24/7·자율은 베타·preview [S-11][S-21] |
| 내년 | 신원·거버넌스(Entra Agent ID류)가 에이전트 배포의 사실상 전제로 표준화 [S-04] |
| 3년 뒤 | 인지·자율·협업이 한 에이전트로 통합되며, OS 수준 에이전트 런타임이 보편화 [S-01][S-13] |

### 7-2. 예측 — 시점·임계값·기각 조건

- 2027-Q2까지 주요 3사 모두 "에이전트 전용 신원 + 거버넌스"를 기본 제공한다. 가능성 높음(>60%). 기각 조건: 둘 이상이 신원 계층을 단순화·폐기하면 틀린 것 [S-04].
- 2027 안에 24/7 자율 에이전트(Spark류)가 결제·행동을 일반 사용자에게 GA로 연다. 시나리오(<60%). 기각 조건: 안전·규제 이슈로 베타에 머물면 틀린 것 [S-14].

### 7-3. Watchlist

- Apple 새 Siri AI의 실제 베타 품질·출시 시점 [S-21]
- MS Foundry Agent Service·Agent 365 MXC 통합 GA(7월 예정) [S-07]
- 24/7 에이전트의 결제·자율 행동에 대한 통제 장치 진화 [S-14]

### 7-4. 도입 경로 3단계

1. PoC: GA된 모델·프레임워크(Gemini 3.5 Flash·MAF·App Intents)로 단일 작업 에이전트를 만든다 [S-11][S-02][S-24].
2. 준비: 에이전트 전용 신원·거버넌스(Entra Agent ID류)와 승인 게이트를 붙인다 [S-04].
3. 확장: 24/7·멀티에이전트로 넓히되 예산 한도·감사·격리를 함께 건다 [S-14][S-17].

## 8. References

### 8-1. Microsoft Build 2026 (공식)
- [S-01] Microsoft, "Build 2026: Be yourself at work." https://blogs.microsoft.com/blog/2026/06/02/microsoft-build-2026-be-yourself-at-work/
- [S-02] Microsoft, "Microsoft Agent Framework at Build 2026." https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-at-build-2026-announce/
- [S-03] Microsoft, "Copilot Studio: CUA, Workflows, Voice." https://www.microsoft.com/en-us/microsoft-copilot/blog/copilot-studio/new-and-improved-computer-using-agents-a-new-workflows-experience-and-real-time-voice-experiences/
- [S-04] Microsoft, "Copilot Studio: Agent governance / Agent 365 / Entra Agent ID." https://www.microsoft.com/en-us/microsoft-copilot/blog/copilot-studio/new-and-improved-agent-governance-intelligent-workflows-and-connected-app-experiences/
- [S-05] Microsoft, "Durable Workflows / Agent Harness / CodeAct (MAF)." https://devblogs.microsoft.com/dotnet/durable-workflows-in-microsoft-agent-framework/
- [S-06] Microsoft, "What's new in Microsoft Foundry — Build 2026." https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-build-2026/
- [S-07] Microsoft, "Foundry Agent Service at Build 2026." https://devblogs.microsoft.com/foundry/agent-service-build2026/
- [S-08] Microsoft, "Agent Factory: MCP & A2A open standards." https://azure.microsoft.com/en-us/blog/agent-factory-connecting-agents-apps-and-data-with-new-open-standards-like-mcp-and-a2a/

### 8-2. Google I/O 2026 (공식)
- [S-10] Google, "100 things at Google I/O 2026." https://blog.google/innovation-and-ai/technology/ai/google-io-2026-all-our-announcements/
- [S-11] Google, "Gemini 3.5: frontier intelligence with action." https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-5/
- [S-12] Google, "Search at I/O 2026 (AI Mode)." https://blog.google/products-and-platforms/products/search/search-io-2026/
- [S-13] Google, "I/O 2026 developer keynote (Antigravity)." https://developers.googleblog.com/all-the-news-from-the-google-io-2026-developer-keynote/
- [S-14] Google, "Next evolution of the Gemini app (Spark)." https://blog.google/innovation-and-ai/products/gemini-app/next-evolution-gemini-app/
- [S-15] Google, "Sundar Pichai I/O 2026 keynote." https://blog.google/innovation-and-ai/sundar-pichai-io-2026/
- [S-16] Google, Jules async coding agent (pre-existing, I/O 2026 업데이트는 2차 보도·미확정).
- [S-17] Google Cloud, "Innovations from I/O 2026 on Google Cloud (Enterprise Agent Platform·CodeMender)." https://cloud.google.com/blog/products/ai-machine-learning/innovations-from-google-io-26-on-google-cloud
- [S-18] Google, Gemini for Science (multi-agent hypothesis). https://labs.google/science

### 8-3. Apple WWDC 2026 (공식·보도)
- [S-20] Apple, "Apple unveils next generation of Apple Intelligence, Siri AI, and more." https://www.apple.com/newsroom/2026/06/apple-unveils-next-generation-of-apple-intelligence-siri-ai-and-more/
- [S-21] Apple/TechCrunch, "WWDC 2026: Everything announced (Siri AI 상태)." https://techcrunch.com/2026/06/09/wwdc-2026-everything-announced-on-siri-ai-os-27-apple-intelligence-and-more/
- [S-22] Apple, "Build agentic app experiences with the Foundation Models framework (session 242)." https://developer.apple.com/videos/play/wwdc2026/242/
- [S-23] Apple, "Build intelligent Siri experiences with App Schemas / View Annotations (sessions 240·343)." https://developer.apple.com/videos/play/wwdc2026/240/
- [S-24] Apple, "Explore advanced App Intents features (session 343)." https://developer.apple.com/videos/play/wwdc2026/343/
- [S-26] Bloomberg/CNBC, "Apple to use 1.2-trillion-parameter Gemini model for Siri (보도, Apple 미공개 수치)." https://www.cnbc.com/2026/01/12/apple-google-ai-siri-gemini.html

## 9. Appendix

### 9-1. Methodology
3개 행사를 병렬로 1차 자료 중심 수집했다. Microsoft Build는 기존 deep-research 산출물(26개 소스·104개 주장·적대적 검증으로 3건 폐기)을 재활용했고, Google I/O·Apple WWDC는 신규 병렬 리서치로 공식 블로그·개발자 세션을 확인했다. 모든 발표를 Perception/Agent Core/24/7/Team Agent 4축에 매핑하고, 사실에 [S-NN]을 달았다.

### 9-2. Source Audit
- 공식 1차(Microsoft·Google·Apple 블로그·문서·세션) 다수, 일부 보도(Apple-Gemini 수치)는 Apple 미공개로 "보도"라 명시.
- 캐비앗: (1) MS의 "GA" 3건은 실제 preview로 정정됨(MAF GA 시점·Workflow Agent Node·A2A) [S-08]. (2) Apple 새 Siri AI는 2026 하반기 베타·가을 정식이며, Gemini 1.2조·연$1B 수치는 Apple이 키노트에서 공개하지 않은 보도 수치다 [S-21][S-26]. (3) Google Jules의 I/O 2026 세부 업데이트(2M 컨텍스트 등)는 2차 보도로 미확정 [S-16]. (4) self-reported 벤치마크(CodeAct·메모리·토큰절감)는 독립 재현 없음.

### 9-3. Glossary
- Perception(인지): 에이전트가 화면·이미지·영상·개인 데이터를 보고 이해하는 능력 [S-10][S-21]
- Agent Core(핵심 엔진): 모델 + 하네스(실행 골격) + 런타임의 묶음 [S-13][S-05]
- 하네스(harness): 모델을 도구·메모리·승인·실행과 잇는 제어 계층 [S-02]
- 24/7: 사람이 안 봐도 백그라운드에서 계속 작동하는 자율 에이전트 [S-14]
- Team Agent: 멀티에이전트 협업·조직 단위 배포·에이전트 신원/거버넌스 [S-04]
- MCP(Model Context Protocol): 에이전트와 외부 도구를 잇는 개방 표준 [S-08]
- A2A(Agent-to-Agent): 에이전트끼리 발견·위임·협업하는 프로토콜 [S-08]
- Entra Agent ID: 에이전트마다 전용 신원을 줘 행동을 귀속·감사하는 Microsoft 신원 계층 [S-04]
- Foundation Models 프레임워크: 앱이 온디바이스+Private Cloud Compute 모델을 쓰게 하는 Apple 개발자 프레임워크 [S-22]
- App Intents: Siri가 앱 행동을 도구로 호출하게 하는 Apple 행동 계층(SiriKit 대체) [S-24]
- IRL(Implementation Readiness Level): 도입 성숙도 1~9 라벨

<!-- nav-start -->
---

← [이전 2026-06-24](<20260624-AI-기술리서치-meta-prompting>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-07-01](<20260701-AI-기술리서치-claude-sonnet-5>) →
<!-- nav-end -->
