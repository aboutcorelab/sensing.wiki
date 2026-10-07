# Agent Framework를 Harness Engineering을 통해 차별화하는 방법 — 심층 분석 리포트

> 작성일: 2026-04-08 | 작성: 어바웃코어랩 AI 리서치팀

## 1. Executive Summary (경영진 요약)

> **리포트 목적**: 다양한 디바이스 포트폴리오(모바일, 워치, 가전, TV)를 보유한 기업이 Agent Framework에서 Harness Engineering을 통해 어떻게 차별화된 경쟁 우위를 확보할 수 있는지에 대한 전략적 방향을 제시한다.

**[SCR 프레이밍]**
- **상황(S)**: 2025년은 AI 에이전트의 해였고, 2026년은 '에이전트 하네스(Agent Harness)'의 해로 전환되고 있다. OpenAI, Anthropic, Google, Microsoft 등 주요 AI 기업이 하네스 설계 패턴을 공개하며, Meta는 에이전트 하네스 기술을 보유한 Manus를 약 20억 달러에 인수했다. 이는 모델 자체보다 하네스가 더 큰 가치를 지닌다는 시장의 평가이다.
- **문제(C)**: Agent Framework 시장의 경쟁이 심화되면서 LangGraph, CrewAI, Microsoft Agent Framework 등 동일 포지션의 경쟁자가 난립하고 있다. 그러나 대부분의 프레임워크가 디지털 세계(소프트웨어) 에이전트에 집중하고 있어, 물리 세계(Physical World)로의 확장은 아직 블루오션이다. 다양한 디바이스 포트폴리오를 보유한 기업만이 이 기회를 실현할 수 있으며, 이를 놓치면 소프트웨어 전용 에이전트 기업에 플랫폼 리더십을 빼앗길 수 있다.
- **해결(R)**: '디바이스-네이티브 하네스 아키텍처'를 구축하여 디지털 에이전트를 물리 세계로 확장하는 것이 핵심 전략이다. 모바일, 워치, 가전, TV 각각의 센서/액추에이터에 최적화된 하네스를 설계하고, MCP/A2A 프로토콜 기반의 크로스디바이스 오케스트레이션을 통해 경쟁사가 모방하기 어려운 통합 에이전트 경험을 제공해야 한다.

**핵심 포인트 (5가지)**:
- **하네스가 진정한 경쟁 우위이다.** Meta의 Manus $2B 인수가 증명하듯, 데모에서 잘 작동하는 에이전트와 프로덕션에서 신뢰할 수 있는 에이전트의 차이는 전적으로 하네스 품질에 달렸다. ([MorphLLM](https://www.morphllm.com/agent-engineering))
- **디지털-물리 연속체가 다음 전장이다.** Microsoft Magma(VLA 모델), AWS Physical AI(에지-클라우드), NVIDIA Jetson Thor(에지 추론)가 물리 세계 에이전트 인프라를 구축하고 있으며, Gartner는 2026년까지 기업 앱의 40%가 AI 에이전트를 포함할 것으로 예측한다. ([Microsoft Research](https://www.microsoft.com/en-us/research/blog/magma-a-foundation-model-for-multimodal-ai-agents-across-digital-and-physical-worlds/))
- **다양한 디바이스 포트폴리오가 전략적 자산이다.** Samsung(SmartThings 4.3억 사용자)과 LG(Agent Appliances)가 CES 2026에서 보여주었듯, 모바일-워치-가전-TV를 아우르는 통합 에이전트 플랫폼은 소프트웨어 전용 기업이 구축할 수 없는 해자(moat)이다. ([Samsung Newsroom](https://news.samsung.com/global/samsung-presents-your-companion-to-ai-living-at-the-first-look-during-ces-2026))
- **표준 프로토콜이 게임 체인저이다.** Anthropic의 MCP(Model Context Protocol)는 AI의 USB-C로 불리며, Google의 A2A(Agent2Agent) 프로토콜은 프레임워크 무관 에이전트 간 통신을 표준화한다. 이 두 프로토콜을 디바이스 하네스에 통합하면 개방형 에코시스템의 허브가 될 수 있다. ([Anthropic](https://www.anthropic.com/news/model-context-protocol), [Google ADK](https://google.github.io/adk-docs/a2a/))
- **멀티 에이전트 아키텍처는 45% 빠른 문제 해결과 60% 높은 정확도를 달성한다.** BCG 분석에 따르면 관계적 지능(relational intelligence)이 에이전틱 시대의 핵심 차별화 요소이며, 이는 디바이스 포트폴리오를 통해 축적된 사용자 컨텍스트 데이터에서 나온다. ([BCG](https://www.bcg.com/publications/2025/agents-accelerate-next-wave-of-ai-value-creation))

![An abstract illustration of critical context connecting to a central hub](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260408/20260408_item_03.webp)
*An abstract illustration of critical context connecting to a central hub*
*출처: [Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol)*


![Next-generation AI-powered devices and experiences to be showcased at the company’s exclusive exhibition through January 7](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260408/20260408_item_02.webp)
*Next-generation AI-powered devices and experiences to be showcased at the company’s exclusive exhibition through January 7*
*출처: [Samsung Presents ‘Your Companion to AI Living’ at The First Look During CES 2026](https://news.samsung.com/global/samsung-presents-your-companion-to-ai-living-at-the-first-look-during-ces-2026)*


![Explore Magma, a foundation model that can empower AI assistants to interpret environments, plan actions, and execute tasks across digital and phys...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260408/20260408_item_01.webp)
*Explore Magma, a foundation model that can empower AI assistants to interpret environments, plan actions, and execute tasks across digital and phys...*
*출처: [Magma, AI for digital and physical worlds](https://www.microsoft.com/en-us/research/blog/magma-a-foundation-model-for-multimodal-ai-agents-across-digital-and-physical-worlds/)*


---

## 2. 주요 관심 이슈 (Key Concerns)

### 이슈 1: "하네스 표준화 전쟁"에서의 포지셔닝

에이전트 프레임워크 시장이 급속히 표준화되고 있다. Anthropic MCP는 Linux Foundation 산하 AAIF에 기증되어 사실상 업계 표준이 되었고, Google A2A는 프레임워크 간 상호운용성을 보장한다. 현재 이 표준들은 디지털(소프트웨어) 에이전트 중심으로 설계되어 있으나, 물리 디바이스 확장을 위한 MCP 서버/A2A 에이전트 구현 사례가 등장하고 있다(Anthropic 해커톤에서의 3D 프린터 MCP 서버 등). 6개월 내에 디바이스 연결을 위한 MCP/A2A 확장 표준이 정립될 가능성이 높으며, 이 시점에 표준 제정에 참여하지 못하면 후발 주자가 될 수 있다. ([Anthropic MCP](https://www.anthropic.com/news/model-context-protocol))

### 이슈 2: "에지 추론 성능" 격차에 따른 디바이스별 에이전트 품질

NVIDIA Jetson Thor가 에지에서 대형 VLM/VLA 모델을 실시간 실행할 수 있게 되면서, 디바이스의 컴퓨팅 파워가 에이전트 품질을 직접 결정하는 시대가 열렸다. 모바일과 TV는 비교적 충분한 컴퓨팅 자원을 가지지만, 워치와 소형 가전은 자원이 제한적이다. 이 격차를 하네스 레벨에서 해결하지 못하면 "디바이스마다 에이전트 경험이 다른" 파편화 문제가 발생한다. 에지-클라우드 하이브리드 추론 전략을 하네스 아키텍처에 내장해야 한다. ([NVIDIA Blog](https://blogs.nvidia.com/blog/jetson-thor-physical-ai-edge/))

### 이슈 3: 경쟁사와 동일 포지션에서의 차별화 시간 압박

Samsung과 LG가 각각 SmartThings/Agent Appliances 전략을 공격적으로 전개하고 있으며, Arm 진영은 Embedded World 2026에서 분산 에이전트 오케스트레이션 데모를 선보였다. AWS, Microsoft, Google 모두 Physical AI 솔루션을 출시하고 있다. 차별화 창(differentiation window)은 12-18개월로 추정되며, 이 기간 내에 디바이스-네이티브 하네스 아키텍처를 구축하지 못하면 범용 클라우드 에이전트 솔루션에 의존하게 되어 하드웨어 차별화의 의미가 희석된다.

---

## 3. 주제 배경 및 현황 (Background & Current State)

### Harness Engineering의 부상

Harness Engineering은 AI 에이전트를 감싸는 인프라 전체를 설계하는 신흥 분야이다. Anthropic은 이를 "강력하지만 예측 불가능한 AI 에이전트가 신뢰할 수 있는 출력을 생산하도록 안내하는 제약, 도구, 피드백 루프, 문서화, 검증 시스템의 설계"로 정의한다. 완전한 하네스는 LLM, 도구, 계획 루프, 컨텍스트 엔지니어링, 샌드박스, 메모리, 오케스트레이션 레이어, 서빙 레이어로 구성된다. 핵심 통찰은 에이전트의 성패가 모델이 아닌 하네스에 의해 결정된다는 것이다. ([Anthropic Engineering](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents))

2025년 에이전트 프레임워크 경쟁이 치열해지면서 OpenAI(Agents SDK), Google(ADK), Anthropic(Agent SDK), Microsoft(Agent Framework), LangChain(LangGraph), CrewAI 등이 시장에 진입했다. 그러나 2026년으로 접어들면서 업계의 관심은 프레임워크 자체에서 '하네스 품질'로 이동했다. Meta가 Manus를 약 20억 달러에 인수한 핵심 이유가 모델이 아닌 하네스 기술이었다는 사실은 이 전환을 상징적으로 보여준다. ([MorphLLM](https://www.morphllm.com/agent-engineering))

### Physical AI: 디지털에서 물리 세계로의 확장

동시에 AI 에이전트의 영역이 디지털 세계에서 물리 세계로 확장되는 거대한 트렌드가 진행 중이다. Microsoft Research의 Magma는 디지털과 물리 환경 모두에서 작동하는 Vision-Language-Action(VLA) 파운데이션 모델을 선보였으며, AWS는 Strands Agents + Bedrock AgentCore + NVIDIA GR00T를 결합한 에지-클라우드 Physical AI 아키텍처를 공개했다. NVIDIA는 Jetson Thor를 통해 에지 디바이스에서 대형 트랜스포머 모델의 실시간 추론을 가능하게 했다. Arm은 Embedded World 2026에서 분산 에이전트들이 중앙 게이트웨이 없이 서로를 발견하고 실시간으로 조율하는 데모를 선보였다. ([Microsoft Magma](https://www.microsoft.com/en-us/research/blog/magma-a-foundation-model-for-multimodal-ai-agents-across-digital-and-physical-worlds/), [AWS Physical AI](https://aws.amazon.com/blogs/opensource/building-intelligent-physical-ai-from-edge-to-cloud-with-strands-agents-bedrock-agentcore-claude-4-5-nvidia-gr00t-and-hugging-face-lerobot/), [NVIDIA Jetson Thor](https://blogs.nvidia.com/blog/jetson-thor-physical-ai-edge/), [Arm Embedded World 2026](https://newsroom.arm.com/blog/arm-embedded-world-2026))

### 디바이스 기업의 에이전트 전략

Samsung은 CES 2026에서 'Companion to AI Living' 비전을 공개하며, AI를 회사의 R&D, 제품 개발, 운영, 사용자 경험을 연결하는 철학으로 제시했다. SmartThings는 4억 3천만 사용자를 서비스하며, Bespoke AI 가전이 'Home Companion'으로 진화하고 있다. LG는 'AI in Action' 3대 전략 축을 통해 Agent Appliances 개념을 도입했으며, ThinQ+webOS 플랫폼으로 디바이스를 오케스트레이션된 시스템으로 연결하고, CLOiD 홈 로봇을 물리 환경에서 행동하는 전문 에이전트로 출시했다. AI 통합 가전 시장은 2025-2032년 CAGR 14%로 성장이 전망된다. ([Samsung CES 2026](https://news.samsung.com/global/samsung-presents-your-companion-to-ai-living-at-the-first-look-during-ces-2026), [LG CES 2026](https://www.lg.com/global/mobility/media-center/press-release/20260105-event-lg-ai-in-action-ces2026))

---

## 4. 심층 분석 (Deep Analysis)

### 4-1. 기술적 분석: Harness 설계 패턴과 아키텍처

#### Anthropic의 하네스 아키텍처: 생성-평가 분리 원칙

Anthropic은 두 가지 핵심 하네스 패턴을 공개했다. 첫째, **Initializer-Coding Agent 패턴**은 장시간 실행 에이전트의 컨텍스트 연속성 문제를 해결한다. Initializer가 환경을 설정하고 200개 이상의 상세 사양을 JSON 형식으로 생성한 뒤, Coding Agent가 세션마다 진행 파일과 git 히스토리를 읽어 이전 작업을 이해하고 단일 기능을 점진적으로 구현한다. 핵심 발견은 JSON이 Markdown보다 에이전트의 부적절한 수정에 강하다는 것이다. ([Anthropic - Effective Harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents))

둘째, **Planner-Generator-Evaluator 3-에이전트 아키텍처**는 GAN에서 영감을 받았다. 에이전트에게 자기 작업을 평가하게 하면 품질이 명백히 낮아도 자신감 있게 칭찬하는 편향이 나타난다. 이 문제를 해결하기 위해 생성과 평가를 분리하여 Evaluator Agent가 Playwright로 실행 중인 애플리케이션과 직접 상호작용하며 품질을 검증한다. Opus 4.6에서는 자동 컴팩션을 통한 연속 세션이 가능해져 2-4시간 연속 실행이 가능하다(비용 약 $125/세션). ([Anthropic - Harness Design](https://www.anthropic.com/engineering/harness-design-long-running-apps))

#### OpenAI의 하네스 아키텍처: 에이전트 가독성과 이식성

OpenAI는 Codex 하네스에서 '에이전트 가독성(agent legibility)' 최적화를 핵심 원칙으로 삼았다. Golden principles를 리포지토리에 직접 내장하여 에이전트가 비즈니스 도메인 전체를 코드베이스에서 직접 추론할 수 있게 한다. App Server 아키텍처는 동일한 에이전트 루프를 웹과 IDE(VS Code 확장) 양쪽에서 구동할 수 있도록 하네스를 표준화된 서버로 추상화했다. 이는 하네스의 이식성(portability) 개념으로, 다양한 프론트엔드에서 동일한 에이전트 품질을 보장하는 설계이다. ([OpenAI - Harness Engineering](https://openai.com/index/harness-engineering/))

#### IMPACT 프레임워크와 차별화 매트릭스

swyx의 IMPACT 프레임워크는 에이전트의 6가지 필수 구성요소를 정의한다: Intent(목표 검증), Memory(세션 간 일관성), Planning(편집 가능 다단계 계획), Authority(권한 모델), Control Flow(LLM 기반 동적 실행), Tools(RAG, 샌드박스, 브라우저 자동화). 모든 주요 코딩 에이전트가 ReAct 패턴(READ -> PLAN -> ACT -> OBSERVE -> RETRY/ESCALATE/CHECKPOINT)을 구현하지만, **차별화는 하네스가 각 단계를 관리하는 방식**에서 나타난다. ([MorphLLM](https://www.morphllm.com/agent-engineering))

| 차별화 축 | 전략 | 효과 |
|----------|------|------|
| **컨텍스트 엔지니어링** | CLAUDE.md + JIT 검색 vs 리포 인덱싱 | 95% 컨텍스트 축소(Claude Code MCP) |
| **도구 관리** | MCP lazy-loading vs logit 마스킹 vs 상태 머신 | 캐시 효율성, 모델 혼란 방지 |
| **오류 복구** | Git 체크포인트 vs 추론 트레이스 알림 | 추론 연속성 상실 시 30% 성능 저하 |
| **멀티 에이전트** | 격리된 컨텍스트 윈도우(전문 에이전트별) | 컨텍스트 오염 방지 |

#### 표준 프로토콜: MCP와 A2A

Anthropic의 MCP(Model Context Protocol)는 AI 시스템이 외부 도구, 시스템, 데이터 소스와 통합하는 오픈 표준으로, 'AI의 USB-C 포트'로 불린다. 3가지 프리미티브(tools, resources, prompts)를 정의하며, OpenAI와 Google DeepMind를 포함한 주요 AI 기업이 채택했다. 2025년 12월 Linux Foundation 산하 AAIF에 기증되어 사실상 업계 표준이 되었다. 특히 물리 세계 통합 잠재력이 주목할 만하다 -- Anthropic 내부 해커톤에서 3D 프린터를 제어하는 MCP 서버가 구현되어 Claude가 Blender에서 3D 디자인을 만들고 출력하는 것이 실증되었다. ([Anthropic MCP](https://www.anthropic.com/news/model-context-protocol))

Google의 A2A(Agent2Agent) 프로토콜은 ADK, LangGraph, CrewAI 등 프레임워크와 벤더에 무관하게 에이전트 간 상호 통신을 가능하게 한다. Remote Agent가 별도 서비스로 네트워크를 통해 통신하며, 0.2 버전에서 stateless 상호작용과 OpenAPI 기반 인증을 지원한다. 멀티모달 기능으로 이미지, 오디오, 비디오를 네이티브로 처리한다. ([Google ADK A2A](https://google.github.io/adk-docs/a2a/))

### 4-2. 시장/비즈니스 분석: Physical AI 에이전트 시장의 경쟁 구도

#### 주요 플레이어별 포지셔닝

| 플레이어 | 전략 | 강점 | 약점 |
|---------|------|------|------|
| **OpenAI** | Codex 하네스, 소프트웨어 에이전트 중심 | 모델 성능, 개발자 생태계 | 하드웨어/물리 세계 부재 |
| **Anthropic** | MCP 표준, 장시간 에이전트 하네스 | 오픈 프로토콜, 안전성 | 디바이스 직접 통합 경험 부재 |
| **Google** | ADK+A2A, 멀티모달 에이전트 | Android/Nest 에코시스템, 멀티모달 | 가전/TV 포트폴리오 제한적 |
| **Microsoft** | Magma VLA, Foundry Local | 엔터프라이즈 통합, Physical AI 연구 | 소비자 디바이스 포트폴리오 부재 |
| **AWS** | Strands Agents, 에지-클라우드 | IoT Greengrass, 클라우드 인프라 | 자체 디바이스 부재 |
| **NVIDIA** | Jetson Thor, 3-컴퓨터 솔루션 | 에지 추론 하드웨어 | 소비자 디바이스/서비스 부재 |
| **Samsung** | SmartThings, Bespoke AI | 4.3억 사용자, 전 디바이스 포트폴리오 | 자체 에이전트 프레임워크 미약 |
| **LG** | Agent Appliances, ThinQ+webOS | 가전 강자, CLOiD 로봇 | 모바일 디바이스 부재 |

핵심 인사이트: 소프트웨어 에이전트 기업(OpenAI, Anthropic)은 하네스 기술은 우수하지만 물리 디바이스가 없고, 디바이스 기업(Samsung, LG)은 포트폴리오는 강하지만 에이전트 하네스 기술이 미약하다. **디바이스 포트폴리오 + 정교한 하네스 엔지니어링의 결합**이 가장 강력한 포지션이 된다.

#### 시장 규모와 성장 전망

AI 통합 가전 시장은 2025-2032년 CAGR 14%로 성장이 전망된다. Gartner는 2026년까지 기업 애플리케이션의 40%가 작업 특화 AI 에이전트를 포함할 것으로 예측한다(2025년 5% 미만에서 급증). BCG에 따르면 멀티 에이전트 아키텍처를 도입한 조직은 단일 에이전트 대비 45% 빠른 문제 해결과 60% 더 정확한 결과를 달성한다. ([AIMultiple](https://research.aimultiple.com/agentic-ai-trends/), [BCG](https://www.bcg.com/publications/2025/agents-accelerate-next-wave-of-ai-value-creation))

### 4-3. 활용 사례 및 실무 적용: 디바이스-네이티브 하네스의 차별화 전략

#### 차별화 축 1: 디바이스-네이티브 하네스 아키텍처

각 디바이스의 고유 센서, 액추에이터, 컨텍스트를 하네스 레벨에서 통합하는 것이 핵심이다. arXiv 논문 "Skilled AI Agents for Embedded and IoT Systems Development"에서 제안하는 스킬 기반 접근법이 이 전략의 이론적 토대를 제공한다. 특정 디바이스의 필수 프로그래밍 패턴, 초기화 제약, 알려진 실패 모드를 컴팩트한 문서(스킬)로 증류하여 에이전트의 토큰 오버헤드를 줄이고 신뢰성을 향상시킨다. ([arXiv](https://arxiv.org/html/2603.19583v1))

| 디바이스 | 고유 센서/인터페이스 | 하네스 특화 요소 | 에이전트 차별화 시나리오 |
|---------|-------------------|----------------|---------------------|
| **모바일** | 카메라, GPS, 가속도계, NFC | 멀티모달 입력, 위치 기반 컨텍스트 | 시각적 검사 + 위치 인식 태스크 위임 |
| **워치** | 심박 센서, 자이로스코프 | 저전력 추론, 헬스 컨텍스트 | 건강 상태 기반 에이전트 행동 조정 |
| **가전** | 온도/습도 센서, 카메라, 마이크 | 상시 가동, 환경 모니터링 | 가정 환경 인지 + 자율 에너지 관리 |
| **TV** | 대형 디스플레이, 원격 마이크 | 시각적 피드백, 음성 상호작용 | 정보 대시보드 + 멀티모달 브리핑 |

#### 차별화 축 2: 크로스디바이스 에이전트 오케스트레이션

Hugging Face의 멀티 에이전트 태스크 위임 프레임워크에서 제안하는 '분산 에지 컴퓨트' 개념을 적용한다. Control Plane이 복잡한 작업을 하위 작업으로 분해하고 네트워크에서 가장 적합한 에이전트(디바이스)에 분배한다. Google A2A 프로토콜을 통해 각 디바이스의 에이전트가 프레임워크에 무관하게 상호 통신하며, Anthropic MCP로 각 디바이스의 도구/리소스를 표준화된 방식으로 노출한다. ([Hugging Face](https://huggingface.co/blog/adarshxs/agentic-task-delegation))

**실제 시나리오 예시**: 사용자가 모바일로 "내일 중요한 미팅 준비해줘"라고 요청하면, (1) 모바일 에이전트가 캘린더와 이메일을 확인하고 미팅 컨텍스트를 수집, (2) TV 에이전트가 관련 브리핑 자료를 대화면에 표시, (3) 가전 에이전트가 아침 알람과 커피 머신을 조정, (4) 워치 에이전트가 수면 패턴을 분석하여 최적 기상 시간을 제안하는 멀티디바이스 오케스트레이션이 가능하다.

#### 차별화 축 3: Physical-Digital 연속체 (시뮬레이션-실제 전환)

Microsoft의 Foundry Local 접근법은 중요한 패턴을 보여준다. 시뮬레이션(PyBullet)에서 에이전트의 행동을 검증한 후, 동일한 에이전트 프레임워크를 유지하면서 스택의 가장 낮은 레이어만 교체하여 실제 하드웨어로 전환한다. NVIDIA의 3-컴퓨터 솔루션(DGX 훈련 -> Omniverse/Cosmos 시뮬레이션 -> Jetson Thor 추론)도 이 패턴을 따른다. 다양한 디바이스 포트폴리오를 가진 기업은 이 시뮬레이션-실제 전환 파이프라인을 각 디바이스 카테고리에 맞게 구축하여, 에이전트 행동을 디지털 트윈에서 먼저 검증하고 물리 디바이스에 배포할 수 있다. ([Microsoft Foundry Local](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/building-real-world-ai-automation-with-foundry-local-and-the-microsoft-agent-fra/4501898), [NVIDIA Jetson Thor](https://blogs.nvidia.com/blog/jetson-thor-physical-ai-edge/))

#### 차별화 축 4: 관계적 지능 기반 개인화

BCG가 강조하는 '관계적 지능(relational intelligence)'은 디바이스 포트폴리오를 통해 축적된 사용자 컨텍스트 데이터에서 나온다. Samsung SmartThings의 4.3억 사용자 데이터와 같은 규모의 데이터셋은 소프트웨어 전용 에이전트 기업이 확보하기 어렵다. 모바일의 행동 패턴, 워치의 건강 데이터, 가전의 생활 루틴, TV의 콘텐츠 선호도를 통합하면 세계에서 가장 풍부한 개인화 컨텍스트가 된다. 이를 하네스의 Memory 컴포넌트(IMPACT 프레임워크)에 통합하면 에이전트가 진정으로 사용자를 "이해"하는 경험을 제공할 수 있다.

---

## 5. 전략적 인사이트 (Strategic Insights)

### 거시적 영향: "하네스가 새로운 OS"

에이전틱 AI 시대에서 하네스는 전통적인 운영체제(OS)의 역할을 대체하고 있다. OS가 애플리케이션과 하드웨어 사이의 추상화 계층이었듯, 하네스는 AI 모델과 실행 환경(디바이스, 도구, 데이터) 사이의 추상화 계층이다. 다양한 디바이스 포트폴리오를 보유한 기업이 이 '새로운 OS'를 장악하면, 플랫폼 비즈니스의 네트워크 효과와 전환 비용(switching cost)을 확보할 수 있다.

### 단기 전망 (3-6개월): 프로토콜 표준 선점

MCP/A2A 기반 디바이스 연결 표준을 구축하고, 주요 디바이스 카테고리별 MCP 서버를 오픈소스로 공개하여 개발자 에코시스템을 선점해야 한다. Anthropic이 MCP를 Linux Foundation에 기증한 것처럼, 디바이스-MCP 표준을 AAIF에 제안하여 표준 제정에 참여하는 것이 중요하다.

### 중기 전망 (1-2년): 디바이스-네이티브 하네스 플랫폼 구축

각 디바이스 카테고리에 최적화된 하네스를 개발하고, 크로스디바이스 오케스트레이션 레이어를 구축해야 한다. OpenAI의 App Server처럼 동일한 에이전트 루프를 모바일, TV, 가전에서 구동할 수 있는 이식 가능한 하네스 서버가 핵심이다. 디바이스별 스킬 증류(skill distillation)를 통해 에이전트가 각 디바이스의 고유한 제약과 기능을 효율적으로 활용하도록 해야 한다.

### 장기 전망 (3년+): Physical AI 플랫폼 리더십

디지털 에이전트를 Physical World로 완전히 확장하는 플랫폼을 완성한다. Microsoft Magma와 같은 VLA 모델을 자사 디바이스에 통합하고, NVIDIA의 시뮬레이션-추론 파이프라인을 활용하여 물리 세계에서의 에이전트 행동을 안전하게 배포한다. 궁극적으로 '디바이스 포트폴리오 + 사용자 데이터 + 하네스 기술'의 삼위일체가 경쟁사가 모방할 수 없는 해자가 된다.

### 주목해야 할 변곡점

1. **MCP 물리 디바이스 확장 표준화**: AAIF에서 물리 디바이스용 MCP 프리미티브가 표준화되는 시점
2. **에지 VLA 모델 상용화**: Magma급 VLA 모델이 소비자 디바이스에서 실시간 구동 가능해지는 시점
3. **A2A 크로스디바이스 채택**: A2A 프로토콜이 IoT/가전 생태계에서 광범위하게 채택되는 시점

---

## 6. 리스크 및 고려사항 (Risks & Considerations)

### 기술적 리스크

- **컨텍스트 로트(Context Rot)**: 트랜스포머의 n^2 쌍별 관계로 인해 토큰이 증가하면 리콜이 저하된다. 멀티디바이스 에이전트는 다수의 디바이스 컨텍스트를 동시에 관리해야 하므로 이 문제가 더 심각해질 수 있다. **대응**: 서브에이전트 격리(각 디바이스별 독립 컨텍스트 윈도우) + 파일시스템-as-컨텍스트 패턴 적용. ([MorphLLM](https://www.morphllm.com/agent-engineering))
- **에지-클라우드 레이턴시**: 물리 세계 에이전트는 실시간 반응이 필수이지만, 클라우드 추론은 지연이 불가피하다. 워치, 소형 가전 등 컴퓨팅 자원이 제한된 디바이스에서 에이전트 품질이 저하될 수 있다. **대응**: AWS IoT Greengrass식 로컬 추론 + 클라우드 하이브리드 아키텍처, 디바이스별 적응형 모델 경량화.
- **에이전트 자기 평가 편향**: Anthropic이 발견한 바와 같이 에이전트가 자기 작업을 과대평가하는 경향이 있다. 물리 세계에서의 오류는 디지털보다 결과가 심각할 수 있다. **대응**: 생성-평가 분리 원칙 적용, 물리적 행동 전 시뮬레이션 검증 의무화.

### 시장 리스크

- **표준 파편화**: MCP, A2A, 독자 프로토콜 간 호환성 문제가 발생할 수 있다. **대응**: MCP/A2A 양쪽 모두 지원하는 어댑터 레이어 구축, AAIF 표준 제정 과정에 적극 참여.
- **하네스 기술의 빠른 진화**: Anthropic이 지적하듯 모델이 개선되면 하네스 구성요소가 불필요해질 수 있으며, 흥미로운 하네스 조합의 공간이 줄어들지 않고 이동한다. **대응**: 모듈식 하네스 아키텍처로 구성요소를 쉽게 교체/제거할 수 있도록 설계. "모델이 개선되면 하네스 구성요소를 과감히 제거하라"는 Anthropic의 원칙 적용.
- **경쟁사 동질화**: Samsung, LG 등 경쟁사도 유사한 전략을 추진하고 있어 12-18개월 내에 차별화 창이 닫힐 수 있다. **대응**: 선제적으로 디바이스-MCP 표준을 공개하여 에코시스템 허브 포지션 확보.

### 보안/개인정보 리스크

- **멀티디바이스 에이전트 통신의 보안**: 디바이스 간 에이전트가 A2A로 통신할 때 인증/권한 관리가 복잡해진다. A2A 0.2의 OpenAPI 기반 인증 스키마를 활용하되, 디바이스 레벨에서의 추가 보안 레이어가 필요하다.
- **개인 데이터 통합의 프라이버시**: 모바일 행동, 워치 건강, 가전 생활, TV 시청 데이터를 통합하면 강력한 개인화가 가능하지만 동시에 프라이버시 리스크가 증대된다. **대응**: 연합학습(Federated Learning) + 온디바이스 처리 원칙으로 데이터 외부 전송 최소화.

---

## 7. 결론 및 권고사항 (Conclusion & Recommendations)

**핵심 메시지 3줄 압축**:
1. 2026년 에이전트 시장의 차별화는 모델이 아닌 하네스에서 결정된다. Meta의 Manus $2B 인수가 이를 증명한다.
2. 다양한 디바이스 포트폴리오(모바일, 워치, 가전, TV)는 Physical AI 시대의 전략적 자산으로, 소프트웨어 전용 에이전트 기업이 모방할 수 없는 해자이다.
3. 디바이스-네이티브 하네스 + MCP/A2A 기반 크로스디바이스 오케스트레이션 + 관계적 지능이 경쟁사 동일 포지션에서의 차별화 공식이다.

**경영진 권고 액션 아이템**:

| 우선순위 | 액션 | 기대 효과 | 기한 |
|---------|------|----------|------|
| **P0** | 디바이스-MCP 서버 프로토타입 개발 (모바일/가전 우선) | 표준 선점, 개발자 에코시스템 구축 | Q3 2026 |
| **P0** | AAIF(Agentic AI Foundation) 참여 및 물리 디바이스 MCP 표준 제안 | 표준 제정 영향력 확보 | Q2 2026 |
| **P1** | 디바이스별 스킬 증류(Skill Distillation) 파일럿 | 에이전트 신뢰성 향상, 토큰 비용 절감 | Q4 2026 |
| **P1** | 크로스디바이스 에이전트 오케스트레이션 PoC (A2A 기반) | 통합 에이전트 경험 검증 | Q4 2026 |
| **P2** | 에지-클라우드 하이브리드 추론 아키텍처 설계 | 디바이스별 에이전트 품질 균일화 | H1 2027 |
| **P2** | 사용자 컨텍스트 통합 플랫폼 설계 (연합학습 기반) | 관계적 지능 구축, 프라이버시 보장 | H1 2027 |

### 행동 요청 (CTA)

- **의사결정 필요 사항**: 디바이스-MCP 표준을 자체 구축할 것인지, AAIF와 공동 개발할 것인지 결정이 필요하다. 자체 구축 시 속도 우위가 있으나 에코시스템 폐쇄 리스크가 있고, 공동 개발 시 표준 영향력은 확보하지만 경쟁사도 동일 표준에 접근할 수 있다. 권고: AAIF 공동 개발 + 자체 디바이스 특화 확장의 이중 전략
- **다음 단계**: 디바이스-MCP 서버 프로토타입 개발 태스크포스 구성 | 책임자: CTO 직속 | 일정: 2026년 4월 내 TF 구성, Q3 프로토타입 완성
- **후속 보고 시점**: 2026년 5월 중순 (프로토타입 1차 진행 상황 보고)

---

## 출처

1. [Anthropic - Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
2. [Anthropic - Harness Design for Long-Running Application Development](https://www.anthropic.com/engineering/harness-design-long-running-apps)
3. [OpenAI - Harness Engineering: Leveraging Codex in an Agent-First World](https://openai.com/index/harness-engineering/)
4. [OpenAI - Unlocking the Codex Harness: How We Built the App Server](https://openai.com/index/unlocking-the-codex-harness/)
5. [MorphLLM - Agent Engineering: Harness Patterns, IMPACT Framework & Coding Agent Architecture (2026)](https://www.morphllm.com/agent-engineering)
6. [Microsoft Research - Magma: A Foundation Model for Multimodal AI Agents](https://www.microsoft.com/en-us/research/blog/magma-a-foundation-model-for-multimodal-ai-agents-across-digital-and-physical-worlds/)
7. [Microsoft - Building Real-World AI Automation with Foundry Local](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/building-real-world-ai-automation-with-foundry-local-and-the-microsoft-agent-fra/4501898)
8. [AWS - Building Intelligent Physical AI: From Edge to Cloud](https://aws.amazon.com/blogs/opensource/building-intelligent-physical-ai-from-edge-to-cloud-with-strands-agents-bedrock-agentcore-claude-4-5-nvidia-gr00t-and-hugging-face-lerobot/)
9. [NVIDIA - Jetson Thor Unlocks Real-Time Reasoning for Physical AI](https://blogs.nvidia.com/blog/jetson-thor-physical-ai-edge/)
10. [Samsung - 'Your Companion to AI Living' at CES 2026](https://news.samsung.com/global/samsung-presents-your-companion-to-ai-living-at-the-first-look-during-ces-2026)
11. [LG Electronics - 'AI in Action' at CES 2026](https://www.lg.com/global/mobility/media-center/press-release/20260105-event-lg-ai-in-action-ces2026)
12. [Google ADK - A2A Protocol](https://google.github.io/adk-docs/a2a/)
13. [Anthropic - Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol)
14. [Arm - Embedded World 2026](https://newsroom.arm.com/blog/arm-embedded-world-2026)
15. [BCG - How Agents Are Accelerating the Next Wave of AI Value Creation](https://www.bcg.com/publications/2025/agents-accelerate-next-wave-of-ai-value-creation)
16. [AIMultiple - 10+ Agentic AI Trends and Examples for 2026](https://research.aimultiple.com/agentic-ai-trends/)
17. [arXiv - Skilled AI Agents for Embedded and IoT Systems Development](https://arxiv.org/html/2603.19583v1)
18. [Hugging Face - Agentic Task Delegation](https://huggingface.co/blog/adarshxs/agentic-task-delegation)
19. [Medium - 2025 Was Agents. 2026 Is Agent Harnesses.](https://aakashgupta.medium.com/2025-was-agents-2026-is-agent-harnesses-heres-why-that-changes-everything-073e9877655e)

---
*본 리포트는 어바웃코어랩 AI 리서치팀이 작성했다.*
*생성 날짜: 2026-04-08*

<!-- nav-start -->
---

← [이전 2026-04-07](<20260407-AI-심층분석-anthropic-secret-project-agent-conway>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-04-11](<20260411-AI-심층분석-밀라요보비치-mempalace-심층분석>) →
<!-- nav-end -->
