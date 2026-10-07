# AI/Agent 분야에서의 하네스 엔지니어링 설계 방법 -- 심층 분석 리포트

> 작성일: 2026-04-05 | 작성: 어바웃코어랩 AI 리서치팀

---

## 1. Executive Summary (경영진 요약)

> **리포트 목적**: AI 에이전트 시스템의 프로덕션 안정성을 결정하는 핵심 엔지니어링 패러다임인 '하네스 엔지니어링'의 개념, 아키텍처, 실전 설계 방법을 분석하여 기술 전략 수립에 필요한 인사이트를 제공한다.

**[SCR 프레이밍]**

- **상황(S)**: 2025년 코딩 에이전트가 동작 가능함을 증명한 이후, 2026년 현재 AI 에이전트 시장은 안정적 프로덕션 운영으로의 전환기에 있다. OpenAI Codex는 3명의 엔지니어로 5개월간 약 100만 줄의 코드를 생성했고, Meta는 2025년 12월 에이전트 플랫폼 Manus를 약 20억 달러에 인수하여 하네스 인프라의 가치를 시장이 인정했다.
- **문제(C)**: AI 모델의 성능만으로는 프로덕션 에이전트를 구축할 수 없다. 세션 간 메모리 부재, 자기 평가의 맹점(self-evaluation blindness), 무제한 도구 접근의 안전 문제, 병렬 에이전트 실행 시 오류 확대 등 구조적 한계가 존재한다. 현재 81%의 AI 에이전트가 운영 중이나 보안 승인을 완료한 것은 14.4%에 불과하다.
- **해결(R)**: 하네스 엔지니어링은 에이전트의 실행 환경, 도구 연결, 권한 관리, 피드백 루프, 관찰가능성을 체계적으로 설계하는 신규 엔지니어링 분야이다. LangChain은 모델 변경 없이 하네스만으로 벤치마크 점수를 52.8%에서 66.5%로 개선하여 하네스의 실질적 효과를 입증했다.

**핵심 포인트**:

1. **Agent = Model + Harness**: 하네스는 에이전트 자체가 아닌 에이전트 운영을 지배하는 완전한 인프라이며, 모델의 지능을 실행 가능한 시스템으로 변환하는 핵심 계층이다. ([LangChain](https://blog.langchain.com/the-anatomy-of-an-agent-harness/))
2. **프롬프트 엔지니어링의 진화**: 프롬프트 엔지니어링(단일 호출 최적화) -> 컨텍스트 엔지니어링(중기 정보 관리) -> 하네스 엔지니어링(전체 오케스트레이션 시스템)으로 패러다임이 확장되고 있다. 프롬프트가 '우회전'이라는 명령이라면, 하네스는 10대의 차량이 안전하게 운행하는 도로, 가드레일, 표지판, 교통 시스템이다.
3. **모델 불가지론(Model Agnosticism)이 필수**: 하네스는 특정 모델에 종속되지 않고 Claude, GPT, Gemini 등 다양한 제공자 간 전환이 가능하도록 설계해야 한다. Meta의 Manus 인수가 보여주듯, 시장은 모델이 아닌 하네스의 가치를 더 높이 평가하기 시작했다. ([Morphcode](https://www.morphllm.com/agent-engineering))
4. **5중 방어 계층으로 안전성 확보**: 프롬프트 가드레일, 스키마 제한, 런타임 승인, 도구 검증, 라이프사이클 훅의 독립적 안전 계층이 필요하며, 어떤 단일 메커니즘에도 의존하지 않는 심층 방어(Defense-in-Depth) 전략이 핵심이다. ([arXiv](https://arxiv.org/html/2603.05344v1))
5. **Rippable Architecture 원칙**: 하네스의 모든 컴포넌트는 모델 능력 부족에 대한 가정을 인코딩한다. 모델이 발전하면 불필요해진 컴포넌트를 점진적으로 제거할 수 있도록 모듈화 설계가 필수이다. ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps))

![Anthropic logo](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260405/20260405_item_02.webp)
*Anthropic logo*
*출처: [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)*


![By Vivek Trivedy

TLDR: Agent = Model + Harness. Harness engineering is how we build systems around models to turn them into work engines. The mode...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260405/20260405_item_01.webp)
*By Vivek Trivedy

TLDR: Agent = Model + Harness. Harness engineering is how we build systems around models to turn them into work engines. The mode...*
*출처: [The Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/)*


---

## 2. 주요 관심 이슈 (Key Concerns)

### 이슈 1: 에이전트 안전성 격차 -- 운영 81% vs 보안 승인 14.4%

AI 에이전트의 프로덕션 배포가 급증하고 있으나 보안 체계가 이를 따라가지 못하고 있다. 2026년 2월 기준 81%의 AI 에이전트가 계획 단계를 넘어 실제 운영 중이나, 전체 보안 승인을 완료한 것은 14.4%에 불과하다. 88%의 조직이 AI 에이전트 보안 사고를 보고하고 있다.

- **주시해야 할 변곡점**: 대규모 에이전트 보안 사고가 규제 강화로 이어지는 시점
- **판단 기준**: 조직 내 에이전트 배포 시 5중 방어 계층 구축 여부와 스키마 수준 권한 강제 도입 여부

### 이슈 2: 하네스 엔지니어링 인력 수급

하네스 엔지니어링은 시스템 사고, 아키텍처 설계, 관찰가능성 인프라, 보안 엔지니어링 등 다영역 역량을 요구한다. 엔지니어의 역할이 '코드 작성자'에서 '환경 설계자'로 전환되는 과정에서 적합한 인력 확보와 역량 전환이 핵심 과제이다.

- **주시해야 할 변곡점**: 주요 채용 플랫폼에 'Harness Engineer' 직군이 본격 등장하는 시점
- **판단 기준**: 기존 DevOps/Platform 엔지니어의 재교육 프로그램 설계 시기

### 이슈 3: 프레임워크 파편화와 표준화

LangChain(LangGraph), CrewAI, OpenAI Agents SDK, AWS Strands 등 다수 프레임워크가 각자의 하네스 패턴을 제시하고 있다. OpenTelemetry가 관찰가능성 표준으로 부상하고 있으나, 하네스 설정(AGENTS.md, CLAUDE.md, .cursor/rules 등)의 상호 호환성은 아직 미확보 상태이다.

- **주시해야 할 변곡점**: AGENTS.md 또는 유사 표준의 범용화 시점
- **판단 기준**: 멀티 프레임워크 호환 하네스 설계 투자 시점

---

## 3. 주제 배경 및 현황 (Background & Current State)

### 하네스 엔지니어링의 등장 배경

'하네스 엔지니어링(Harness Engineering)'은 2026년 2월 OpenAI Codex 팀이 공식적으로 명명한 신규 엔지니어링 분야이다. AI가 일회성 상호작용에서 지속적, 도구 사용, 다단계 자율 실행으로 진화하면서, 순수 LLM이 설계되지 않은 구조적 문제들 -- 컨텍스트 윈도우를 초과하는 메모리, 외부 시스템과의 인터페이스, 다단계 작업의 구조화 -- 을 해결하기 위한 체계적 접근법이 필요해졌다. ([Morphcode](https://www.morphllm.com/agent-engineering))

승마에서의 비유가 이 개념을 직관적으로 설명한다. AI 모델은 말(강력한 엔진)이고, 하네스는 그 힘을 안전하게 제어하고 방향을 잡아주는 장치이며, 엔지니어는 목적지와 방향을 제시하는 기수이다. ([NxCode](https://www.nxcode.io/resources/news/what-is-harness-engineering-complete-guide-2026))

### 시장 검증 사례

- **OpenAI Codex 실험**: 2025년 8월 빈 레포지토리에서 시작하여 5개월 만에 약 100만 줄의 프로덕션 코드를 생성. 3명의 엔지니어가 약 1,500개 PR을 머지하며 일일 평균 3.5개 PR을 처리했다. '수동 코드 금지(No Manual Code)' 제약을 통해 하네스 인프라에 대한 투자를 강제했다. ([InfoQ](https://www.infoq.com/news/2026/02/openai-harness-engineering-codex/))
- **Meta의 Manus 인수**: 2025년 12월 약 20억 달러에 인수. Manus는 Anthropic, OpenAI 등의 파운데이션 모델을 사용하는 에이전트 플랫폼으로, 인수 대상은 모델이 아닌 하네스 인프라였다. 이는 시장이 하네스의 가치를 독립적으로 평가하기 시작한 신호이다. ([Morphcode](https://www.morphllm.com/agent-engineering))
- **LangChain 벤치마크**: 코딩 에이전트가 Terminal Bench 2.0에서 모델 변경 없이 하네스 인프라만 개선하여 52.8%(30위)에서 66.5%(5위)로 성적을 향상시켰다. ([NxCode](https://www.nxcode.io/resources/news/harness-engineering-complete-guide-ai-agent-codex-2026))
- **Stripe Minions**: 주당 1,300개 이상의 PR을 머지하는 에이전트 파이프라인(Minions)을 운영 중이다. 엔지니어가 Slack 메시지를 보내면 프로덕션 수준의 PR이 자동 생성된다. ([Stripe](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents))

![OpenAI introduces Harness Engineering, an AI-driven methodology where Codex agents generate, test, and deploy a million-line production system. The...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260405/20260405_item_03.webp)
*OpenAI introduces Harness Engineering, an AI-driven methodology where Codex agents generate, test, and deploy a million-line production system. The...*
*출처: [OpenAI Introduces Harness Engineering: Codex Agents Power Large‑Scale Software Development](https://www.infoq.com/news/2026/02/openai-harness-engineering-codex/)*


### 패러다임 진화 경로

| 단계 | 패러다임 | 핵심 초점 | 시간 범위 |
|------|---------|----------|----------|
| 1단계 | 프롬프트 엔지니어링 | 단일 모델 호출 최적화 | 단기 개선 |
| 2단계 | 컨텍스트 엔지니어링 | 정보 관리와 멀티턴 최적화 | 중기 관리 |
| 3단계 | **하네스 엔지니어링** | 전체 실행 시스템 설계 | 프로덕션 지속성 |

---

## 4. 심층 분석 (Deep Analysis)

### 4-1. 기술적 분석: 하네스 아키텍처 핵심 구성요소

#### 핵심 공식: Agent = Model + Harness

LangChain이 정의한 이 공식은 업계 표준이 되었다. 하네스는 "모델 자체가 아닌 모든 코드, 설정, 실행 로직"을 의미하며, 모델이 제공하는 지능을 실행 가능한 시스템으로 변환하는 계층이다. ([LangChain](https://blog.langchain.com/the-anatomy-of-an-agent-harness/))

#### 3대 핵심 기둥 (NxCode 프레임워크)

**1. Context Engineering (컨텍스트 엔지니어링)**

에이전트가 필요한 정보에 접근할 수 있도록 보장하는 기둥이다.

- **정적 요소**: 레포지토리 내 문서(아키텍처 사양, API 계약, 스타일 가이드), AGENTS.md/CLAUDE.md 같은 프로젝트 설정 파일, 검증된 설계 문서
- **동적 요소**: 실시간 관찰가능성 데이터(로그, 메트릭, 트레이스), 코드베이스 구조 매핑, CI/CD 파이프라인 상태 및 테스트 결과
- **핵심 원칙**: "지식은 레포지토리에 존재해야 한다. Slack, Google Docs, 인간의 기억에만 머무는 정보는 에이전트에게 보이지 않는다." ([NxCode](https://www.nxcode.io/resources/news/harness-engineering-complete-guide-ai-agent-codex-2026))

**2. Architectural Constraints (아키텍처 제약)**

솔루션 공간을 제약하는 것이 역설적으로 생산성을 향상시킨다는 핵심 통찰에 기반한다.

- 결정론적 린팅 규칙, LLM 기반 코드 감사자(다른 에이전트의 출력물 리뷰)
- 구조 테스트(ArchUnit 유사), Pre-commit 검증 훅
- OpenAI는 Types -> Config -> Repo -> Service -> Runtime -> UI 의존성 흐름을 기계적 규칙과 구조 테스트로 강제한다. ([InfoQ](https://www.infoq.com/news/2026/02/openai-harness-engineering-codex/))

**3. Entropy Management (엔트로피 관리)**

AI가 생성한 코드베이스는 시간이 지남에 따라 불일치를 축적한다. 스케줄링된 정리 에이전트가 문서 일관성 검증, 제약 위반 스캔, 패턴 편차 감지, 순환/불필요 의존성 감사를 수행한다. ([NxCode](https://www.nxcode.io/resources/news/harness-engineering-complete-guide-ai-agent-codex-2026))

#### IMPACT 프레임워크 (Morphcode)

에이전트의 6가지 핵심 요소를 체계화한 프레임워크이다. ([Morphcode](https://www.morphllm.com/agent-engineering))

| 요소 | 설명 | 검증 방법 |
|------|------|----------|
| **Intent** | 에이전트의 목표 | 평가(evals)를 통한 검증 |
| **Memory** | 세션 간 일관성 | 스킬 라이브러리, 진행 파일 |
| **Planning** | 다단계 작업 계획 | 편집 가능한 계획 문서 |
| **Authority** | 신뢰와 권한 모델 | 권한 게이트, 승인 체계 |
| **Control Flow** | LLM 기반 실행 경로 | ReAct 루프, 상태 기계 |
| **Tools** | 외부 시스템 접근 | RAG, 샌드박스, 브라우저 자동화 |

#### ReAct 실행 루프 6단계

에이전트의 각 반복(iteration)은 6개 단계로 구성된다. ([arXiv](https://arxiv.org/html/2603.05344v1))

1. **Pre-check & Compaction**: 토큰 예산 확인, 필요시 컨텍스트 압축
2. **Thinking**: LLM의 추론 단계
3. **Self-critique**: 선택적 자기 검증
4. **Action**: LLM이 결정한 행동
5. **Tool Execution**: 승인 게이트를 거친 도구 실행
6. **Post-processing**: 결과 처리 및 상태 지속

#### 핵심 설계 패턴

| 패턴 | 설명 | 출처 |
|------|------|------|
| **Generator-Evaluator** | GAN에서 영감받은 생성-평가 분리. 생성기가 만들고 평가기가 Playwright로 실제 테스트 | [Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps) |
| **Context Firewall** | 서브에이전트가 중간 노이즈를 격리. 압축된 결과와 출처 인용만 부모 에이전트로 전달 | [HumanLayer](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents) |
| **Progressive Disclosure** | 모든 도구와 지식을 미리 노출하지 않고 필요시에만 제공. 컨텍스트 예산 절약 | [HumanLayer](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents) |
| **Sprint Contract** | Generator와 Evaluator가 각 스프린트 전 성공 기준을 협상. 사용자 스토리와 테스트 구현 간 격차 해소 | [Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps) |
| **Ralph Loop** | 지속적 상태와 반복적 개선을 통해 여러 컨텍스트 윈도우에 걸친 일관성 유지 | [LangChain](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) |

### 4-2. 시장/비즈니스 분석: 주요 플랫폼별 하네스 구현

#### OpenAI Codex

- **핵심 설정**: AGENTS.md(기계 판독 가능 지시), 재현 가능 개발 환경, CI 강제 불변성
- **성과**: 3인 팀이 일일 평균 3.5 PR 머지, 5개월간 약 100만 줄 코드 생성
- **아키텍처**: App Server가 CLI, VS Code, 웹앱 등 모든 표면을 단일 API로 통합. JSON-RPC를 JSONL로 stdio 스트리밍, 하위 호환 보장 ([InfoQ](https://www.infoq.com/news/2026/02/openai-harness-engineering-codex/))

#### Claude Code (Anthropic)

- **권한 모델**: 기본 읽기 전용, 약 40개 도구 각각에 독립적 권한 관리
- **핵심 원칙**: "모델이 무엇을 시도할지 결정하지만, 도구 시스템이 무엇이 허용되는지 결정한다. 이 두 가지는 아키텍처적으로 분리되어 있다."
- **3가지 권한 모드**: Bypass(체크 없음, 빠르지만 위험), Allow Edits(작업 디렉토리 내 편집 자동 허용), Auto(분류기 기반)
- **훅 시스템**: 에이전트 라이프사이클의 다양한 지점에서 트리거되는 사용자 정의 스크립트 ([HumanLayer](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents))

#### LangChain / LangGraph

- **deepagents**: "batteries-included" 에이전트 하네스. 장기 과제 계획, 도구 호출 루프, 파일시스템 컨텍스트 오프로딩, 서브에이전트 오케스트레이션 지원
- **업계 현황**: 89%가 관찰가능성 구현, 52%가 평가(evals) 도입. LLM-as-judge 53.3%, 인간 리뷰 59.8% 병행
- **State of Agent Engineering 보고서**: CrewAI와 LangChain(LangGraph)이 2026년 3월 기준 2대 주요 프레임워크로 정착 ([LangChain](https://www.langchain.com/state-of-agent-engineering))

#### AWS Strands Agents SDK

- **오케스트레이션 패턴**: ReAct(최소 오케스트레이션, 단순 작업에 빠름)와 ReWOO(plan -> execute -> synthesize 분리, 거버넌스와 반복가능성 확보) 지원
- **GraphBuilder**: 에이전트를 방향 워크플로우에 정밀하게 연결
- **관찰가능성**: OpenTelemetry 통합으로 전처리부터 후처리까지 E2E 가시성 제공 ([AWS](https://aws.amazon.com/blogs/machine-learning/strands-agents-sdk-a-technical-deep-dive-into-agent-architectures-and-observability/))

#### 6가지 핵심 설정 레버 (코딩 에이전트 실전)

| 레버 | 설명 | 권장 사항 |
|------|------|----------|
| **CLAUDE.md / AGENTS.md** | 레포 수준 마크다운, 시스템 프롬프트에 자동 주입 | 60줄 이하, 자동 생성 지양, 점진적 공개 |
| **MCP Servers** | 파일 I/O와 bash 너머의 에이전트 기능 확장 | 과도한 도구는 성능 저하, 기존 CLI 선호 |
| **Skills** | 재사용 가능한 지식 번들, 지연 로딩 | 도메인별 지시 모듈로 구성 |
| **Sub-Agents** | Context Firewall 유지하며 이산 작업 처리 | 탐색, 리서치, 비용 최적화에 활용 |
| **Hooks** | 에이전트 라이프사이클 이벤트에 자동 트리거 | 검증, 알림, 외부 통합에 활용 |
| **Back-Pressure** | 타입 체크, 빌드, 테스트, 커버리지 | 성공은 조용히, 실패만 상세 출력 |

([HumanLayer](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents))

### 4-3. 활용 사례 분석

#### 사례 1: Anthropic의 3-에이전트 풀스택 개발 시스템

Anthropic의 Prithvi Rajasekaran은 Planner-Generator-Evaluator 3-에이전트 아키텍처를 구축하여 장시간(수 시간) 자율 코딩 세션에서 풍부한 풀스택 애플리케이션을 생성했다. 핵심 발견은 다음과 같다:

- **Solo Agent vs Full Harness**: 동일한 레트로 게임 제작 프롬프트에서 단독 에이전트는 20분/$9으로 핵심 기능이 고장난 결과물을 생성. 풀 하네스는 6시간/$200으로 기능이 풍부하고 플레이 가능한 애플리케이션을 생성
- **Self-evaluation blindness**: "에이전트는 자신의 출력물을 일관되게 칭찬한다. 이 문제는 디자인처럼 검증 가능한 테스트가 없는 주관적 작업에서 더욱 심화된다."
- **평가자 교정의 어려움**: Claude는 "기본적으로 형편없는 QA 에이전트"이며, 평가자가 신뢰할 수 있게 기능하도록 하는 데 상당한 프롬프트 엔지니어링이 필요했다.
- **Progressive Simplification**: Opus 4.6 출시 후 방법론적으로 하네스 컴포넌트를 제거하여 어떤 것이 더 이상 필수가 아닌지 확인. 단순한 작업에는 외부 QA가 불필요해졌으나 복잡한 작업에서는 여전히 평가의 가치가 존재

([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps))

#### 사례 2: 자연어 에이전트 하네스(NLAH) 연구

arXiv 논문은 하네스 제어 로직을 실행 가능하고 이식 가능한 아티팩트로 외부화하는 Natural-Language Agent Harnesses(NLAH)를 제안했다.

- **SWE-bench Verified**: 74.4% 해결율 달성 (자기진화 모듈 포함 시 +4.8%)
- **OSWorld**: 코드 구현 방식 30.4% 대비 NLAH 마이그레이션 47.2% (56% 향상)
- **핵심 발견**: 컴퓨팅 리소스의 약 90%가 위임된 자식 에이전트로 흐르며, 이는 "프롬프트 장식이 아닌 행동적으로 의미 있는 제어"를 의미
- **주의점**: 추가 구조가 성능을 균일하게 향상시키지 않으며, 최종 평가자의 수용 기준과 정렬될 때만 효과적

([arXiv](https://arxiv.org/html/2603.25723v1))

---

## 5. 안전성 설계: 5중 방어 계층

AI 에이전트의 안전성은 단일 메커니즘이 아닌 다층 방어 전략으로 확보해야 한다. arXiv 논문 "Building AI Coding Agents for the Terminal"은 5개의 독립적 안전 계층을 제시한다. ([arXiv](https://arxiv.org/html/2603.05344v1))

| 계층 | 메커니즘 | 대응 위협 |
|------|---------|----------|
| 1. 프롬프트 가드레일 | 보안 정책 및 행동 안전 지침 | 의도하지 않은 유해 행동 |
| 2. 스키마 제한 | Plan 모드 화이트리스트, 서브에이전트별 도구 허용 목록 | 무단 도구 접근 |
| 3. 런타임 승인 | 수동/반자동/자동 수준의 지속적 권한 관리 | 위험한 작업 실행 |
| 4. 도구 검증 | 위험 패턴 블록리스트, 오래된 읽기 감지 | 악의적 도구 호출 |
| 5. 라이프사이클 훅 | 사용자 정의 사전 도구 차단 및 인자 변환 | 사용자 정의 정책 강제 |

**핵심 통찰**: "안전에서 가장 효과적인 계층은 스키마 수준(위험한 도구가 존재하지 않는 곳)에서 작동하며, 런타임 권한 확인보다 우월하다. 권한 확인은 시간 압박 하에서 더 쉽게 우회되거나 무시되기 때문이다."

Plan Mode에서는 쓰기 도구가 Planner의 도구 정의 자체에 존재하지 않도록 스키마 수준에서 강제한다. 이는 런타임 체크보다 근본적으로 안전한 접근법이다. ([arXiv](https://arxiv.org/html/2603.05344v1))

---

## 6. 테스트 하네스와 에이전트 평가(Evals)

### Evaluation Harness 구성요소

Anthropic은 에이전트 평가 프레임워크를 다음과 같이 구조화한다. ([Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents))

- **Tasks**: 정의된 입력과 성공 기준을 가진 개별 테스트 (20-50개로 시작 권장)
- **Trials**: 모델의 비결정성을 고려한 다중 시도
- **Graders**: 3가지 채점 방법 병행 -- 코드 기반(빠르고 객관적이나 유효한 변형에 취약), 모델 기반(유연하나 비결정적), 인간(최고 품질이나 비용 소요)
- **Transcripts**: 전체 상호작용, 도구 호출, 추론 과정의 완전한 기록
- **Outcomes**: 작업 완료 후 최종 환경 상태

### 비결정성 대응 메트릭

| 메트릭 | 의미 | 적용 시나리오 |
|--------|------|-------------|
| **pass@k** | k회 시도 중 1회 이상 성공 확률 | 하나의 올바른 솔루션이면 충분한 경우 |
| **pass^k** | k회 시도 모두 성공 확률 | 안정성이 중요한 프로덕션 환경 |

### 업계 평가 도입 현황

LangChain의 State of Agent Engineering 보고서에 따르면 ([LangChain](https://www.langchain.com/state-of-agent-engineering)):

- **관찰가능성 구현**: 89% (평가보다 높은 도입률)
- **오프라인 평가**: 52.4%
- **온라인 평가**: 37.3% (성장 중)
- **LLM-as-judge**: 53.3% (품질, 사실 정확성, 가이드라인 준수 평가에 활용)
- **인간 리뷰**: 59.8% (미묘하고 고위험 상황에 필수)

---

## 7. 관찰가능성(Observability) 설계

### AI 에이전트 관찰가능성의 새로운 프리미티브

전통적인 애플리케이션 모니터링(HTTP 상태 코드, 응답 시간)으로는 AI 에이전트의 품질을 측정할 수 없다. 에이전트는 HTTP 200을 반환하면서도 자신감 있게 잘못된 콘텐츠를 제공할 수 있기 때문이다. ([OpenTelemetry](https://opentelemetry.io/blog/2025/ai-agent-observability/))

AI 관찰가능성이 요구하는 새로운 프리미티브:

- **다단계 추론 트레이스**: 에이전트의 사고 과정과 도구 호출 체인 시각화
- **출력 품질 평가**: 정확성, 관련성, 정책 준수 여부의 시맨틱 품질 측정
- **세션 일관성 분석**: 다중 턴에 걸친 컨텍스트 유지와 목표 정렬 추적

### OpenTelemetry -- 사실상의 표준

OpenTelemetry가 AI 에이전트 관찰가능성의 사실상 표준으로 부상하고 있다. CrewAI, AutoGen, LangGraph 등 주요 프레임워크 간 공통 계측 프레임워크를 정의하는 시맨틱 컨벤션을 수립했다. ([OpenTelemetry](https://opentelemetry.io/blog/2025/ai-agent-observability/))

- **텔레메트리의 이중 목적**: 모니터링 + 에이전트 품질 개선 피드백 루프
- **업계 동향**: 85%의 조직이 GenAI 관찰가능성을 활용하고 있으며, 2년 내 98%에 도달할 전망
- **89%의 프로덕션 사용자**가 OTel 준수를 "매우 중요"하게 평가

---

## 8. 전략적 인사이트 (Strategic Insights)

### 인사이트 1: Rippable Architecture -- 진화하는 하네스

Anthropic의 Prithvi Rajasekaran이 제시한 핵심 원칙이다. "하네스의 모든 컴포넌트는 모델이 스스로 할 수 없는 것에 대한 가정을 인코딩한다." 모델이 발전하면 불필요해진 스캐폴딩을 제거해야 한다. Opus 4.6 출시 시 향상된 계획, 컨텍스트 처리, 디버깅 능력으로 인해 이전에 필수였던 하네스 컴포넌트가 불필요해진 사례가 관찰되었다. ([Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps))

**실무 시사점**: 하네스를 과도하게 설계하면 모델이 발전할 때 취약한 시스템이 된다. 모듈화하여 각 컴포넌트를 독립적으로 제거할 수 있도록 설계해야 한다.

### 인사이트 2: 구현 단계별 접근법

하네스 엔지니어링은 조직 규모에 맞는 점진적 도입이 효과적이다. ([NxCode](https://www.nxcode.io/resources/news/harness-engineering-complete-guide-ai-agent-codex-2026))

| 레벨 | 대상 | 구성 | 소요 시간 |
|------|------|------|----------|
| Level 1 | 개인 개발자 | 설정 파일, Pre-commit 훅, 테스트 스위트, 일관된 명명 규칙 | 1-2시간 |
| Level 2 | 소규모 팀 | 팀 컨벤션, CI 강제 제약, 공유 템플릿, 문서 검증 | 1-2일 |
| Level 3 | 조직 | 커스텀 미들웨어, 관찰가능성 통합, 자동화 정리 에이전트, 성능 대시보드, 에스컬레이션 정책 | 1-2주 |

### 인사이트 3: 6단계 프로덕션 도입 프레임워크

1. **No Manual Code 제약 도입**: 하네스 인프라 투자를 강제
2. **선언적 사양과 ADR 채택**: 아키텍처 결정을 기계 판독 가능 아티팩트로 문서화
3. **모든 에이전트 동작 로깅**: 실패 패턴 분석의 기초 데이터 확보
4. **일회성 수정을 재사용 가능 제약으로 전환**: 반복되는 실패를 시스템으로 방지
5. **규칙 기반 + LLM 검증 결합**: 결정론적 체크와 AI 기반 감사 병행
6. **정기 리팩토링 스케줄링**: 엔트로피 축적 방지

이 전략을 구현한 팀들은 에이전트 워크플로우에서 2-5배의 안정성 향상을 보고했다. ([agent-engineering.dev](https://www.agent-engineering.dev/article/harness-engineering-in-2026-the-discipline-that-makes-ai-agents-production-ready))

---

## 9. 리스크 및 과제 (Risks & Challenges)

| 리스크 | 설명 | 대응 방안 |
|--------|------|----------|
| **과도한 하네스 설계** | 모델 발전으로 불필요해진 컴포넌트가 오히려 성능 저하 유발 | Rippable Architecture 원칙 적용, 정기적 컴포넌트 필요성 검증 |
| **프레임워크 파편화** | AGENTS.md, CLAUDE.md, .cursor/rules 등 설정 표준의 분산 | 프레임워크 불가지론적 핵심 계층 설계, OTel 등 표준 우선 채택 |
| **안전성 격차** | 81% 운영 vs 14.4% 보안 승인, 88% 보안 사고 보고 | 5중 방어 계층 구축, 스키마 수준 권한 강제 우선 도입 |
| **인력 부족** | 시스템 사고 + 아키텍처 + 보안 + 관찰가능성의 복합 역량 요구 | 기존 Platform/DevOps 엔지니어 재교육, 점진적 역량 확장 |
| **비용-품질 트레이드오프** | Full harness 적용 시 비용 20배 이상 증가 가능 (Solo $9 vs Harness $200) | 작업 복잡도에 따른 하네스 깊이 차별화 |
| **NLAH 연구의 한계** | 추가 구조가 성능을 균일하게 개선하지 않으며, 평가 기준과 미정렬 시 오히려 성능 저하 | 하네스 설계와 최종 평가 기준의 정렬 검증 필수 |

---

## 10. 결론 및 전략적 권고 (Conclusion & CTA)

하네스 엔지니어링은 AI 에이전트를 프로토타입에서 프로덕션으로 전환하는 핵심 엔지니어링 분야이다. 2025년이 코딩 에이전트의 가능성을 증명한 해였다면, 2026년은 하네스를 통해 그 가능성을 안정적 현실로 만드는 해이다.

**핵심 결론**:

1. **하네스가 차별화 요소**: Meta의 Manus 인수($2B)와 LangChain의 벤치마크 개선(52.8% -> 66.5%)이 증명하듯, 모델 성능보다 하네스 인프라가 에이전트 시스템의 실질적 가치를 결정한다.
2. **점진적 도입이 최선**: Level 1(1-2시간)부터 시작하여 실제 실패 데이터를 기반으로 하네스를 확장하는 접근이 효과적이다. 사전에 완벽한 하네스를 설계하는 것은 비효율적이다.
3. **안전성은 협상 불가**: 5중 방어 계층 중 최소한 스키마 수준 권한 강제와 관찰가능성 인프라는 프로덕션 배포의 필수 전제이다.

**권고 행동(CTA)**:

- **즉시(1-2주)**: AGENTS.md/CLAUDE.md 작성 및 기본 하네스 설정(Level 1) 도입. OpenTelemetry 기반 관찰가능성 인프라 구축 시작
- **단기(1-3개월)**: 팀 수준 하네스(Level 2) 구축. 평가(evals) 프레임워크 도입 및 20-50개 테스트 케이스 확보. 5중 방어 계층 중 스키마 제한과 런타임 승인 구현
- **중기(3-6개월)**: 조직 수준 하네스(Level 3) 구축. 엔트로피 관리 자동화, 피드백 루프 시스템화. 하네스 엔지니어링 역량 개발 프로그램 운영

---

## 11. 출처 및 참고자료

| # | 출처 | 제목 | Tier |
|---|------|------|------|
| 1 | Anthropic | [Harness Design for Long-Running Application Development](https://www.anthropic.com/engineering/harness-design-long-running-apps) | 0 |
| 2 | Anthropic | [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | 0 |
| 3 | Anthropic | [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | 0 |
| 4 | OpenAI (InfoQ) | [Harness Engineering: Codex Agents Power Large-Scale Software Development](https://www.infoq.com/news/2026/02/openai-harness-engineering-codex/) | 0 |
| 5 | LangChain | [The Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) | 0 |
| 6 | LangChain | [State of Agent Engineering](https://www.langchain.com/state-of-agent-engineering) | 0 |
| 7 | AWS | [Strands Agents SDK: Agent Architectures and Observability](https://aws.amazon.com/blogs/machine-learning/strands-agents-sdk-a-technical-deep-dive-into-agent-architectures-and-observability/) | 0 |
| 8 | arXiv | [Natural-Language Agent Harnesses](https://arxiv.org/html/2603.25723v1) | 2 |
| 9 | arXiv | [Building AI Coding Agents for the Terminal](https://arxiv.org/html/2603.05344v1) | 2 |
| 10 | OpenTelemetry | [AI Agent Observability - Evolving Standards](https://opentelemetry.io/blog/2025/ai-agent-observability/) | 2 |
| 11 | NxCode | [Harness Engineering: Complete Guide (2026)](https://www.nxcode.io/resources/news/harness-engineering-complete-guide-ai-agent-codex-2026) | 3 |
| 12 | NxCode | [What Is Harness Engineering? Complete Guide (2026)](https://www.nxcode.io/resources/news/what-is-harness-engineering-complete-guide-2026) | 3 |
| 13 | HumanLayer | [Skill Issue: Harness Engineering for Coding Agents](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents) | 3 |
| 14 | agent-engineering.dev | [Harness Engineering in 2026](https://www.agent-engineering.dev/article/harness-engineering-in-2026-the-discipline-that-makes-ai-agents-production-ready) | 3 |
| 15 | Morphcode | [Agent Engineering: Harness Patterns & IMPACT Framework](https://www.morphllm.com/agent-engineering) | 3 |

---

> 본 리포트는 어바웃코어랩 AI 리서치팀이 자동화된 리서치 파이프라인을 통해 작성했으며, 팩트체크를 거쳐 정확성을 검증했다.

<!-- nav-start -->
---

← [이전 2026-04-04](<20260404-AI-심층분석-harness-engineering-심층분석>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-04-05](<20260405-AI-심층분석-하네스-설계를-하는-방법-상세-리서치>) →
<!-- nav-end -->
