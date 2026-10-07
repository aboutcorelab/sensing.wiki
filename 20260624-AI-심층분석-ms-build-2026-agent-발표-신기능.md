# MS Build 2026 — Microsoft가 에이전트 운영체제 전체 스택을 잠갔다

*📅 2026-06-24*

---

> 작성일: 2026-06-24 | 작성: AI 리서치팀

---

## 1. Executive Summary — Microsoft가 데모를 끝내고 거버넌스로 무게를 옮겼다

**Microsoft Build 2026의 핵심은 신기능이 아니라 거버넌스다.** Microsoft Agent Framework 1.0 GA, Foundry Hosted Agents, Entra Agent ID, Agent 365 SDK가 한 행사에서 묶이며 "에이전트를 안전하게 출하할 수 있는가"가 새 경쟁축으로 올라섰다.

**상황**: Microsoft가 6월 2~3일 샌프란시스코(Fort Mason Center) Build 2026에서 Windows·Azure·GitHub·M365를 에이전트 운영 환경으로 통합하는 풀스택을 공개했다.
**판단**: 차별점은 모델 성능이 아니라 신원·격리·감사를 갖춘 프로덕션 출하 능력이며, 이는 규제 산업 도입의 진입장벽을 낮춘다.
**액션**: 결정권자는 좁은 범위 PoC와 명확한 ROI 게이트를 먼저 세운 뒤 하반기 거버넌스 스택 GA(10월 목표)에 맞춰 도입 시점을 잡아야 한다.
**신뢰도**: 높음 — 확인 출처 14개(본문 기준), 1차 공식 출처 4개(Microsoft devblog·Security 블로그·developer.microsoft.com), 권위 기관 Gartner 2건 포함.

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (전기/기준 대비) | 기준/출처 |
|------|------|---------------------|----------|
| Foundry 모델 카탈로그 | 11,000+ 종 | n/a | 2026-06, [quant](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-at-build-2026/) |
| CodeAct 토큰 절감 | 63.9% | 대표 워크로드 기준 | 2026-06, [devblog](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-at-build-2026-announce/) |
| 에이전트 도입 기업 | 17% | 12개월 내 42% 도입 예정 | Gartner 2026, [Hype Cycle](https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai) |
| 2027년까지 취소 예상 | 40%+ | 2024년 대비 신규 리스크 | Gartner 2025-06-25, [Newsroom](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) |
| Agent 365 로컬 에이전트 가시화 | 20+ 종 | n/a | 2026-06, [Security 블로그](https://www.microsoft.com/en-us/security/blog/2026/06/02/microsoft-build-2026-securing-code-agents-and-models-across-the-development-lifecycle/) |

![Watch Microsoft Agent Framework sessions at Build 2026 (June 2–3). Explore multi-agent systems, agent harness patterns, observability, evals, and o...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260624/20260624_marketing_architecture_01.webp)
*(Watch Microsoft Agent Framework sessions at Build 2026 (June 2–3). Explore multi-agent systems, agent harness patterns, observability, evals, and o..., 출처: https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-at-build-2026/)*


![Microsoft Agent Framework at BUILD 2026: Agent Harness, Hosted Agents, CodeAct, and more BUILD 2026 is underway, and the Microsoft Agent Framework ...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260624/20260624_marketing_person_01.webp)
*(Microsoft Agent Framework at BUILD 2026: Agent Harness, Hosted Agents, CodeAct, and more BUILD 2026 is underway, and the Microsoft Agent Framework ..., 출처: https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-at-build-2026-announce/)*


(이 표 수치는 본문에서 재인용하지 않는다)

### 발표 Top 5

| 순위 | 발표 | 상태·시점 | 한 줄 의미 |
|------|------|-----------|-----------|
| 1 | Microsoft Agent Framework 1.0 | GA (4/3, MIT 라이선스) | AutoGen+Semantic Kernel 단일 SDK 통합 |
| 2 | Foundry Hosted Agents | GA (6월 말) | hypervisor 격리·에이전트별 Entra ID·scale-to-zero |
| 3 | Entra Agent ID + Agent 365 | GA(4월)·SDK GA·스택 preview→10월 | 에이전트를 1급 신원으로 거버넌스 |
| 4 | Copilot Studio 멀티에이전트·A2A | GA (4월) | 에이전트 간 협업·작업 위임 표준화 |
| 5 | GitHub Copilot App + VS Code 멀티에이전트 | technical preview | 병렬 에이전트 세션·Agent Merge |

### Top Takeaways

- **에이전트 경쟁축이 성능에서 출하로 이동했다**: MAF 1.0 GA와 Hosted Agents가 신원·격리·감사를 기본 탑재했다.
- **GA와 preview를 섞어 발표했다**: 핵심 런타임은 이미 4~6월 GA, 거버넌스 스택·MAI 모델은 10월 GA 목표다.
- **Gartner는 40% 취소를 경고한다**: 도입 곡선은 가파르나 좁은 PoC와 ROI 게이트가 생존 조건이다.

### Key Insights

- **[조직]** 국내 결정권자는 도구 채택이 아니라 비용 거버넌스와 PoC 게이트를 먼저 설계해야 한다.
- **[산업]** Microsoft가 신원·격리·감사를 묶으며 경쟁축을 규제 적합성으로 옮겨 OpenAI·Google·AWS와 분리했다.
- **[패러다임]** "앱을 만든다"에서 "에이전트를 거버넌스 안에서 운영한다"로 소프트웨어 운영 단위가 바뀌었다.

다음 섹션은 Top 5 중 핵심 3개 발표를 상태·정합성과 함께 본다.

---

## 2. 핵심 내용 — Build 2026 발표를 GA와 preview로 갈라 읽는다

이 섹션은 "Build 2026에서 실제로 출하 가능해진 것과 약속에 머문 것은 무엇인가"에 답한다. 우선순위 3개 발표를 상태·근거와 함께 보고, 나머지는 Appendix로 넘긴다.

### 2-1. Microsoft Agent Framework 1.0 GA — 두 프레임워크를 하나로 봉합했다

**핵심 한 줄**: AutoGen과 Semantic Kernel이 단일 GA SDK로 합쳐졌다.

Microsoft Agent Framework(MAF, Microsoft가 만든 에이전트 개발 프레임워크)는 2026년 4월 3일 1.0 GA에 도달했다. Build 2026 직전 선행 출시다. AutoGen(실험적 멀티에이전트 연구 프레임워크)과 Semantic Kernel(엔터프라이즈 오케스트레이션 SDK)을 단일 지원 플랫폼으로 통합했고, Build에서 MIT 라이선스로 공개됐다. Python과 .NET이 동일 API를 쓴다.

Build 2026 신규 발표는 프로덕션 운영을 겨냥했다. Agent Harness는 토큰 오버플로를 막는 자동 컨텍스트 압축과 FileMemory·Todo·BackgroundAgents 같은 내장 프로바이더, 도구 승인용 미들웨어, OpenTelemetry 트레이싱을 제공한다. CodeAct(Alpha)는 여러 도구 호출을 하나의 Python 프로그램으로 묶어 Hyperlight 마이크로VM에서 실행한다. 대표 워크로드에서 시간 52.4%, 토큰 63.9%를 절감했다고 Microsoft가 밝혔다.

작년 Build 2025에서 두 프레임워크는 별도 실험 단계였다. 1년 만에 단일 프로덕션 SDK로 통합되고 GA에 도달한 점이 핵심 변화다.

```
MAF 통합 전후 (개발자 진입점)
- Build 2025  AutoGen + Semantic Kernel  ▓▓▓░░░░░░░ 별도 실험
- Build 2026  Microsoft Agent Framework  ▓▓▓▓▓▓▓▓▓▓ 단일 GA
```

**함의 (So what)**
- **[조직]** 기존 AutoGen·Semantic Kernel PoC를 운영하던 팀은 하반기 마이그레이션 계획을 분기별 로드맵에 올려야 한다.
- **[산업]** Microsoft는 LangChain·CrewAI가 점유한 오픈소스 오케스트레이션 시장에 MIT 라이선스 GA SDK로 직접 진입했다.
- **[패러다임]** 멀티에이전트가 연구 데모에서 "지원되는 프로덕션 런타임"으로 성숙 단계를 넘겼다.

**지켜볼 것**: CodeAct가 Alpha에서 GA로 승격되는 시점과 Hyperlight 격리의 실측 안정성.

### 2-2. Foundry Hosted Agents GA — 격리와 신원을 런타임에 내장했다

**핵심 한 줄**: 에이전트가 세션별 격리 샌드박스와 고유 신원을 갖고 돈다.

Foundry Hosted Agents는 2026년 6월 말 GA로 잡혔다. 프레임워크 무관(framework-agnostic) 런타임으로, 세션별 hypervisor 격리 샌드박스와 에이전트별 Entra ID, scale-to-zero(유휴 시 과금 0)를 제공한다. Application Insights 관찰성과 자동 스케일링·버저닝이 기본 포함된다. 같은 시기 Tracing/Evaluation 파이프라인도 OpenTelemetry 기반으로 6월 GA다.

이 발표의 무게는 성능이 아니라 운영 안전성에 있다. 에이전트마다 고유 Entra ID를 부여한다는 것은 사람 계정처럼 에이전트의 접근 권한·활동을 추적·감사할 수 있다는 의미다. hypervisor 격리는 한 에이전트의 오작동이 다른 세션으로 번지는 연쇄 실패를 차단한다.

VentureBeat 분석에 따르면 Microsoft는 같은 행사에서 에이전트가 만든 앱이 데이터 레이어 밖 사일로가 되는 문제를 Microsoft IQ와 Rayfin으로 정조준했다(본문 직접 확인 실패로 검색 스니펫 기반, official과 교차된 항목만 채택). Microsoft IQ는 2026년 6월 2일 GA로, 에이전트를 기업 지식에 접지(grounding)하는 컨텍스트 레이어다.

**함의 (So what)**
- **[조직]** 금융·공공처럼 감사 추적이 의무인 조직은 에이전트별 Entra ID를 PoC 설계의 필수 요건으로 명시해야 한다.
- **[산업]** AWS Bedrock Agents·Google Vertex Agent와의 경쟁축이 "모델 선택"에서 "신원·격리 거버넌스"로 이동했다.
- **[패러다임]** 에이전트가 익명 프로세스가 아니라 신원을 가진 운영 주체로 다뤄지기 시작했다.

**지켜볼 것**: Hosted Agents 6월 말 GA가 실제 일정대로 떨어지는지, Procedural Memory(preview) GA 시점.

### 2-3. Entra Agent ID + Agent 365 — 거버넌스를 컨트롤 플레인으로 만들었다

**핵심 한 줄**: 에이전트를 사람처럼 신원으로 등록하고 통제한다.

Entra Agent ID는 2026년 4월 GA로 Build에 앞서 출시됐다. AI 에이전트를 1급 신원(first-class identity)으로 관리하며 Zero Trust를 에이전트로 확장하고 OAuth 2.0·MCP·A2A 표준을 따른다. Agent 365 SDK는 GA로, 관찰성·접근제어·컴플라이언스를 개발 워크플로에 직접 내장한다(Agent 365 컨트롤 플레인 자체는 2026년 5월 1일 GA). MAF·OpenAI Agents SDK·LangChain·Semantic Kernel을 지원하는 프레임워크 중립 컨트롤 플레인이다.

가장 실용적인 발표는 Agent 365 Agent Registry(프리뷰)다. Defender·Entra·Intune이 함께 발견한 비관리 로컬 에이전트 20종 이상(코딩 에이전트·AI 데스크톱 앱·로컬/원격 MCP 서버)을 가시화한다. 섀도 에이전트(IT가 모르게 도는 에이전트) 문제를 정면으로 다룬 셈이다. Windows 365 for Agents(GA)는 정책 격리 Cloud PC에서 에이전트를 돌리고, Intune은 OpenClaw 실행을 차단할 수 있다. Microsoft Purview는 런타임 DLP(데이터 유출 방지, 프리뷰)로 민감 데이터가 모델에 닿기 전에 차단한다.

단, 거버넌스 스택 전체와 1st-party MAI 모델은 즉시 public preview이고 GA 목표는 2026년 10월이다. 지금 당장 전면 운영 가능한 부분과 하반기 약속을 구분해야 한다.

| 발표 | 상태 | 시점 |
|------|------|------|
| Entra Agent ID | GA | 4월 (선행) |
| Agent 365 SDK | GA | 6월 (Build) |
| Windows 365 for Agents | GA | 6월 |
| Agent Registry | preview | 6월 |
| 거버넌스 스택·MAI 모델 | preview | GA 10월 목표 |

**함의 (So what)**
- **[조직]** 섀도 에이전트 가시화는 보안팀의 즉시 관심사이나 Registry는 아직 preview라 전면 의존은 이르다.
- **[산업]** Microsoft가 "에이전트 IAM(신원·접근 관리)"이라는 신규 카테고리를 선점하며 보안 벤더와 경쟁·협업 구도를 동시에 짰다.
- **[패러다임]** 에이전트 보안이 모델 안전성에서 신원·접근·감사라는 전통 IT 거버넌스 문법으로 회귀했다.

### 2-4. 좌우 비교 — Build 2025·경쟁사와 무엇이 달라졌는가

| 차원 | 그 전 (Build 2025 / 경쟁사) | Build 2026 | Δ |
|------|------------------------------|------------|---|
| 프레임워크 | AutoGen·Semantic Kernel 별도 실험 | MAF 1.0 단일 GA (MIT) | 통합·프로덕션화 |
| 에이전트 신원 | 별도 표준 부재 | 에이전트별 Entra ID 기본 | 신규 |
| 격리 | 일반 컨테이너 수준 | 세션별 hypervisor 격리 | 강화 |
| 경쟁축 (vs Google·AWS·OpenAI) | 모델 성능 경쟁 | 신원·격리·감사 거버넌스 | 축 이동 |
| 과금 | per-user 라이선스 | 소비 기반 Copilot Credits 병행 | 신규 변수 |

**왜 진짜 중요한가**
Build 2026은 발표 개수보다 "무게추가 어디로 갔는가"가 핵심이다. 2025년이 모델·프레임워크 경쟁이었다면, 2026년은 신원·격리·감사를 묶어 "안전하게 출하 가능한가"를 경쟁축으로 세웠다. 이는 OpenAI·Google·AWS가 모델 성능으로 다투는 동안 Microsoft가 규제 적합성이라는 다른 전장으로 옮겨간 전략적 분기다. 동시에 소비 기반 Copilot Credits라는 비용 변수가 도입돼 도입 의사결정의 변수가 늘었다.

다음 섹션은 이 변화가 조직·산업·기술 패러다임에 무엇을 의미하는지 본다.

---

## 3. 인사이트 — 도입의 병목은 기술이 아니라 거버넌스와 비용이다

이 섹션은 "Build 2026의 발표가 우리 조직·산업·기술 패러다임에 무엇을 의미하는가"에 답한다.

### 3-1. 조직 차원의 인사이트 — PoC 게이트와 비용 거버넌스를 먼저 세워야 한다

조직 입장에서 Build 2026의 메시지는 "도구는 준비됐으니 운영 규율을 갖춰라"다. Gartner는 2027년 말까지 에이전트 프로젝트의 40% 이상이 비용 급증·불명확한 가치·부적절한 리스크 통제로 취소될 것으로 본다. 가파른 채택 곡선(도입 17%, 12개월 내 42%)과 높은 실패율이 공존한다.

비용 측면에서 새 변수는 Copilot Credits다. 자율 에이전트 작업이 per-user 라이선스에서 소비 기반($0.01/credit)으로 분리됐다. M365 Copilot Credits는 관리자가 admin center에서 활성화해야 하는 옵트인 구조라는 점은 비용 거버넌스에 긍정적이다. 다만 멀티에이전트 스폰처럼 토큰 집약 패턴은 TCO(총소유비용) 예측을 어렵게 한다. 개발자 커뮤니티에서는 GitHub Copilot 토큰 과금 전환에 강한 반발이 있었다(수치는 사용자 증언으로 공식 미교차, 정성 신호로만 인용).

- **[조직]** 좁은 범위 PoC + 명확한 ROI 게이트를 선행한다. 책임자는 AI 도입 PM, 시점은 이번 분기.
- **[조직]** Copilot Credits를 관리자 승인 없이는 비활성 상태로 유지하고 예산 상한을 비용 거버넌스 정책에 명시한다.

### 3-2. 산업 차원의 인사이트 — 경쟁축이 모델 성능에서 규제 적합성으로 옮겨갔다

산업 구조에서 Microsoft는 모델 성능 군비경쟁을 우회했다. Foundry는 OpenAI GPT-5.5(6/3 GA)와 Anthropic Claude Opus 4.8(프리뷰)을 포함해 11,000종 이상 모델을 라우팅한다. 즉 Microsoft는 특정 모델의 우위가 아니라 "어떤 모델이든 신원·격리·감사 안에서 돌린다"는 운영 레이어로 차별화했다.

TechCrunch는 Microsoft가 오픈소스 Agent Control Specification(ACS)을 공개해 LangChain·OpenAI Agents SDK·Anthropic Agents SDK·AutoGen·CrewAI·Semantic Kernel에 플러그인을 제공한다고 보도했다. 경쟁 프레임워크까지 자사 거버넌스 표준으로 끌어들이는 포석이다.

- **[산업]** Microsoft·AWS·Google이 모델 성능에서 에이전트 거버넌스로 경쟁축을 옮기며, 보안 벤더(CrowdStrike·Okta 등)와 영역이 겹치기 시작했다.
- **[산업]** OpenAI·Anthropic은 Foundry 카탈로그에 모델을 공급하는 동시에 자체 에이전트 SDK로 거버넌스 레이어를 두고 Microsoft와 경쟁하는 이중 관계에 놓였다.

### 3-3. 패러다임 차원의 인사이트 — 소프트웨어 운영 단위가 앱에서 에이전트로 바뀐다

패러다임 측면에서 키노트의 서사는 분명했다. Satya Nadella는 AI 스택을 "유비쿼터스 컴퓨트 패브릭 → 모델·컨텍스트·도구 → 에이전트 런타임 → 보안·거버넌스"로 제시하며 Windows를 에지의 1급 에이전트 런타임으로, Foundry를 에이전트 실행 표면으로 재배치했다.

| 폐기된 가정 | 새 가정 |
|------------|---------|
| "소프트웨어는 사람이 실행하는 앱이다" | "소프트웨어는 신원을 가진 에이전트가 운영한다" |
| "에이전트 안전 = 모델 정렬 문제" | "에이전트 안전 = 신원·접근·감사 거버넌스 문제" |

- **[패러다임]** 운영 단위가 "앱"에서 "거버넌스 안의 에이전트"로 이동하며, IT 운영의 문법이 사람 IAM에서 에이전트 IAM으로 확장된다.

### 3-4. 권위 인용 (Founder Quote)

> **Jay Parikh (Microsoft, EVP·CoreAI)** · 2026-06-02 · [Official Microsoft Blog](https://blogs.microsoft.com/blog/2026/06/02/ai-alone-wont-change-your-business-the-system-running-it-will/)
>
> "AI alone won't change your business. The system running it will."
>
> *AI 그 자체가 비즈니스를 바꾸지 않는다. 그것을 운영하는 시스템이 바꾼다.*
>
> 컨텍스트: Build 2026 개막 메시지로, GitHub(개발)·Microsoft IQ(컨텍스트)·Foundry(실행)·Agent 365(거버넌스)의 4계층 시스템 서사를 압축한다. "모델이 아니라 운영 시스템이 가치를 만든다"는 행사 전체 입장이다.

**왜 진짜 중요한가**
세 계층의 인사이트는 하나로 수렴한다. Build 2026의 진짜 발표는 기능이 아니라 "에이전트를 운영하는 시스템"이다. 조직은 비용·PoC 규율을, 산업은 거버넌스 경쟁을, 패러다임은 운영 단위 전환을 마주했다. 한국 기업에 이 메시지는 "어떤 도구를 쓸까"보다 "어떤 거버넌스로 운영할까"를 먼저 답해야 한다는 뜻이다.

다음 섹션은 향후 전망과 행동 계획을 본다.

---

## 4. 향후 전망 — 거버넌스 스택 GA를 기점으로 도입 시점을 잡는다

이 섹션은 "어느 시점에 무엇이 펼쳐지고, 우리 조직이 어떻게 대응할지"에 답한다.

### 4-1. Three Horizons 전망 (Predictions Calibration)

| Horizon | 기간 | 전망 | 검증 시점·기각 조건 |
|---------|------|------|---------------------|
| **H1 (단기)** | ~6개월 | Foundry Hosted Agents가 6월 말 GA 일정대로 출하된다 (확률: 높음 >60%) | 검증: 2026-07 / 기각: 6월 말 GA 미달 또는 분기 연기 |
| **H2 (중기)** | 1~2년 | 거버넌스 스택·MAI 모델이 10월 GA에 도달하고 국내 규제 산업 PoC가 하반기 본격화한다 (시나리오 <60%) | 검증: 2026-10·2027-Q1 / 기각: GA 재연기 또는 국내 레퍼런스 부재 |
| **H3 (장기)** | 3~5년 | Gartner 전망대로 2028년 엔터프라이즈 앱 33%가 agentic AI를 내장한다 (시나리오) | 검증: 2028 / 기각: 채택률 20% 미만 정체 |

### 4-2. 리스크와 대응

| 리스크 | 등급 | 대응 |
|--------|------|------|
| 프로젝트 40% 취소 (Gartner) | 높음 | 좁은 PoC + ROI 게이트 + 단계별 승인으로 매몰비용 차단 |
| Copilot Credits 비용 예측 난이도 | 중간 | 관리자 비활성 기본값 유지·예산 상한·사용량 모니터링 의무화 |
| 네이밍 복잡성 (Scout·IQ·MXC 등) | 낮음 | 내부 용어집과 도입 맵 1장으로 의사결정 혼선 차단 |
| preview→GA 일정 미스 | 중간 | preview 기능 의존 금지, GA 확정 항목만 운영 투입 |

### 4-3. 행동 등급 (Now / Next / Later)

| 등급 | 액션 | 담당자 | 일정 | KPI / 기각 조건 |
|------|------|--------|------|-----------------|
| **Now (이번 분기)** | MAF 1.0·Hosted Agents 기능 검증용 좁은 PoC 1건 정의 | AI 도입 PM | ~2026-09 | PoC 범위·ROI 지표 문서화 / 범위 미확정 시 중단 |
| **Now** | Copilot Credits 비용 거버넌스 정책 수립 (관리자 비활성 기본·상한) | 재무·IT | ~2026-08 | 예산 상한·승인 절차 확정 |
| **Next (3~6개월)** | 거버넌스 스택 10월 GA 모니터링 + 규제 산업 PoC 설계 | 보안·컴플라이언스 | 2026-10~12 | GA 확정 후 PoC 착수 / GA 연기 시 보류 |
| **Later (6개월+)** | Entra Agent ID 기반 에이전트 IAM 운영 표준 내재화 | IT 거버넌스 | 2027-H1 | 에이전트 신원·감사 정책 운영 |

### 4-4. 행동 요청 (CTA)

- **의사결정 필요 사항**: 하반기 에이전트 PoC 예산 승인 여부. 판단 기준은 ROI 게이트 통과 가능성과 규제 적합성.
- **다음 단계**: 좁은 범위 PoC 1건 범위 확정 | 책임자: AI 도입 PM | 일정: 2026-09까지.
- **후속 보고 시점**: 거버넌스 스택 GA(10월 목표) 직후 도입 타당성 재평가.

### 4-5. Watchlist — 다음 분기 추적 항목

- Foundry Hosted Agents 6월 말 GA 실제 출하 여부와 SLA.
- 거버넌스 스택·MAI 모델 10월 GA 일정 준수.
- Copilot Credits 과금 백래시의 정책 조정(공식 가격 변동) 여부.
- ACS 오픈소스 표준의 경쟁 프레임워크 채택 추이.
- 국내 클라우드·SI의 Foundry 에이전트 레퍼런스 등장 시점.

### 4-6. 지난 분기 예측 회고

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 Build 2026 발표의 GA 일정 준수 여부를 회고 표로 추가한다.

**왜 진짜 중요한가**
세 Horizon은 하나의 일관된 타임라인을 그린다. 핵심 런타임은 이미 GA, 거버넌스는 10월 GA, 시장 주류화는 2~5년이다. 국내 결정권자에게 가장 합리적인 진입점은 거버넌스 스택 GA를 기점으로 좁은 PoC를 붙이는 하반기다.

---

## Appendix

### A. 나머지 발표 (Top 5 외)

- **GitHub Copilot App (technical preview)**: 병렬 에이전트 세션을 격리된 git worktree에서 운영, 양방향 Canvases, Agent Merge로 PR 자동 해결. Copilot Pro/Pro+/Business/Enterprise 대상.
- **Microsoft Scout (첫 Autopilot, Frontier preview)**: OpenClaw 프레임워크 기반 상시(always-on) 개인 에이전트. M365 통합, 고유 Entra 신원, 명명 인스턴스(데모 'Sebastian'), 캘린더·인박스 연결. policy conformance system으로 감사 추적. GitHub Copilot 구독 필요.
- **VS Code 멀티에이전트**: planner-specialist 구조(오케스트레이터 분해→서브에이전트 위임). Agent mode+MCP 전체 롤아웃. GitHub Copilot SDK GA(Node/TS·Python·Go·.NET·Rust·Java 6종).
- **MAI 모델군**: Thinking-1, Code-1-Flash(소형 코딩 모델, Free~Max 롤아웃), Image-2.5, Voice-2, Transcribe-1.5. Project Polaris는 8월부터 GPT-4 Turbo 대체 예정 → OpenAI 의존도 축소.
- **Windows Agent Runtime**: Coreutils for Windows(GA), Windows Development Skills(GA), Intelligent Terminal(experimental preview), WSL 컨테이너(public preview).
- **데이터·인프라**: Azure HorizonDB(엔터프라이즈 PostgreSQL for AI), Azure Cobalt 200 VM(AI 워크로드 50% 성능 향상, early access), Cosmos DB agentic retrieval·memory 툴킷.

### B. GA vs Preview 상태 정리 (날짜 정합성)

| 항목 | 상태 | 시점 |
|------|------|------|
| MAF 1.0 | GA | 2026-04-03 (Build 전 선행) |
| Entra Agent ID | GA | 2026-04 (선행) |
| Copilot Studio 멀티에이전트 | GA | 2026-04 (선행) |
| Agent 365 (컨트롤 플레인) | GA | 2026-05-01 (선행) |
| Microsoft IQ | GA | 2026-06-02 |
| GPT-5.5 (Foundry) | GA | 2026-06-03 |
| Agent 365 SDK | GA | 2026-06 (Build) |
| Windows 365 for Agents | GA | 2026-06 |
| Foundry Hosted Agents·Tracing | GA | 2026-06 말 |
| CodeAct | Alpha | 미정 |
| Agent Registry·Purview DLP | preview | 2026-06 |
| 거버넌스 스택·MAI 모델 | preview | GA 10월 목표 |

### C. 예상 Q&A

**Q1**: 지금 당장 운영에 투입할 수 있는 발표는?
**A1**: GA 확정된 MAF 1.0·Microsoft IQ·Agent 365 SDK·Windows 365 for Agents다. Hosted Agents는 6월 말 GA 확인 후, 거버넌스 스택은 10월 GA 후 검토가 안전하다.

**Q2**: Copilot Credits 과금 수치 인상이 사실인가?
**A2**: 공식 가격은 $0.01/credit으로 확인됐고, M365 Copilot Credits는 관리자가 활성화하는 옵트인 구조다. 다만 25배 인상 같은 구체 수치는 개발자 커뮤니티 증언으로 공식 교차검증되지 않았다. 정성 신호(반발 존재)로만 본다.

**Q3**: 국내 규제 산업이 가장 주목할 발표는?
**A3**: Entra Agent ID와 Agent 365 거버넌스 스택이다. 에이전트별 신원·감사 추적이 금융·공공의 보안 진입장벽을 낮춘다. 다만 스택 전체 GA는 10월 목표라 하반기 PoC가 현실적이다.

## Glossary — 이 리포트에서 쓴 용어

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| MAF | Microsoft Agent Framework | Microsoft의 에이전트 개발 프레임워크 |
| GA | General Availability | 정식 출시(전면 사용 가능) |
| Entra Agent ID | Microsoft Entra Agent Identity | 에이전트를 1급 신원으로 관리하는 IAM |
| A2A | Agent-to-Agent | 에이전트 간 협업·위임 통신 |
| MCP | Model Context Protocol | 모델·도구 연결 표준 프로토콜 |
| ACS | Agent Control Specification | 에이전트 행위 거버넌스 오픈 표준 |
| DLP | Data Loss Prevention | 데이터 유출 방지 |
| IAM | Identity and Access Management | 신원·접근 관리 |
| TCO | Total Cost of Ownership | 총소유비용 |
| ROI | Return on Investment | 투자 대비 효과 |

## 출처

1. [Microsoft Agent Framework at BUILD 2026](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-at-build-2026-announce/) — 2026-06 (Tier 0, official)
2. [Microsoft Build 2026 recap: vision, launches](https://developer.microsoft.com/blog/build-recap) — 2026-06 (Tier 0, official)
3. [Microsoft Build 2026: Securing code, agents, and models](https://www.microsoft.com/en-us/security/blog/2026/06/02/microsoft-build-2026-securing-code-agents-and-models-across-the-development-lifecycle/) — 2026-06-02 (Tier 0, official)
4. [Build 2026 에이전트 발표 정량 데이터](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-at-build-2026/) — 2026-06 (Tier 0, quant)
5. [Build and run agents at scale with Microsoft Foundry](https://devblogs.microsoft.com/foundry/agent-service-build2026/) — 2026-06 (Tier 0, official)
6. [GitHub Copilot App: the agent-native desktop](https://github.blog/news-insights/product-news/github-copilot-app-the-agent-native-desktop-experience/) — 2026-06 (Tier 0, official)
7. [AI alone won't change your business. The system running it will. (Official Microsoft Blog, Jay Parikh)](https://blogs.microsoft.com/blog/2026/06/02/ai-alone-wont-change-your-business-the-system-running-it-will/) — 2026-06-02 (Tier 0, official)
8. [Gartner Predicts Over 40% of Agentic AI Projects Will Be Canceled by 2027](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) — 2025-06-25 (Tier 0, Gartner)
9. [2026 Hype Cycle for Agentic AI (Gartner)](https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai) — 2026 (Tier 0, Gartner)
10. [Microsoft Agent Framework Version 1.0 (devblog)](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-version-1-0/) — 2026-04-03 (Tier 0, official)
11. [Microsoft offers devs a better way to control AI agent behavior (TechCrunch)](https://techcrunch.com/2026/06/02/microsoft-offers-devs-a-better-way-to-control-ai-agent-behavior/) — 2026-06-02 (Tier 1)
12. [Microsoft launches Scout (TechCrunch)](https://techcrunch.com/2026/06/02/microsoft-launches-scout-an-openclaw-inspired-personal-assistant/) — 2026-06-02 (Tier 1)
13. [Enterprise AI agents keep creating data silos (VentureBeat)](https://venturebeat.com/data/enterprise-ai-agents-keep-creating-data-silos-microsofts-build-answer-is-microsoft-iq-and-rayfin) — 2026-06 (Tier 1, 스니펫 기반)
14. ['What a joke': GitHub Copilot's token-based billing (TechCrunch)](https://techcrunch.com/2026/05/30/what-a-joke-github-copilots-new-token-based-billing-spurs-consternation-among-devs/) — 2026-05-30 (Tier 1, community 증언)
15. [GitHub Copilot Replaces GPT-4 With Project Polaris (Tech Times)](https://www.techtimes.com/articles/317596/20260602/github-copilot-replaces-gpt-4-project-polaris-ships-multi-agent-vs-code-build.htm) — 2026-06-02 (Tier 1)
16. [Entra Agent ID Reaches GA (Big Hat Group)](https://www.bighatgroup.com/blog/entra-agent-id-ga-deep-dive/) — 2026-06 (Tier 1)
17. [Build 2026 Governed Agent Stack + MAI Models (Windows News)](https://windowsnews.ai/article/build-2026-microsofts-governed-agent-stack-locks-down-enterprise-ai-with-new-mai-models.429587) — 2026-06 (Tier 1)
18. [Microsoft Build 2026 AI Agents, Copilot, Foundry (Windows News)](https://windowsnews.ai/article/microsoft-build-2026-ai-agents-copilot-azure-ai-foundry-and-windows-local-ai.420861) — 2026-06 (Tier 1)
19. [Everything Microsoft Announced at Build 2026 (The Neuron)](https://www.theneuron.ai/explainer-articles/everything-microsoft-announced-at-microsoft-build-2026-explained/) — 2026-06 (Tier 1)
20. [Satya Nadella Opening Keynote (YouTube)](https://www.youtube.com/watch?v=FFMm454fxNA) — 2026-06-02 (Tier 3, youtube)

![Microsoft Agent Framework is 1.0! Multi-agent workflows and orchestration, A2A + MCP, works with any model provider - across .NET and Python. From ...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260624/20260624_marketing_architecture_03.webp)
*(Microsoft Agent Framework is 1.0! Multi-agent workflows and orchestration, A2A + MCP, works with any model provider - across .NET and Python. From ..., 출처: https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-version-1-0/)*


*Tier 분포*: Tier 0 (1차) 10건 / 총 20건 = **50%**. Tier 1 9건. Tier 3 1건. (커뮤니티·YouTube 출처의 수치 주장은 정성 신호로만 인용)

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: trend-style-guide v3.1.0 (deep-research). 4개 H2 구조 + 이모지 0 + R1~R14 강제.*
*생성: 2026-06-24*

<!-- nav-start -->
---

← [이전 2026-06-20](<20260620-AI-심층분석-solo-ai-multichannel-automation>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-06-26](<20260626-AI-심층분석-model-eats-the-harness>) →
<!-- nav-end -->
