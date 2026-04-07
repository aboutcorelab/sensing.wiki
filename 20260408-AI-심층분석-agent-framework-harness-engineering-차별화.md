# Agent Framework를 Harness Engineering을 통해 차별화하는 방법 -- 심층 분석 리포트

> 작성일: 2026-04-08 | 작성: 어바웃코어랩 AI 리서치팀

## 1. Executive Summary (경영진 요약)

> **리포트 목적**: 다양한 물리 디바이스 포트폴리오를 보유한 기업이 Agent Framework 경쟁에서 Harness Engineering을 통해 차별화할 수 있는 전략 방향을 제안한다.

**[SCR 프레이밍]**
- **상황(S)**: 2025년이 AI 에이전트의 해였다면, 2026년은 에이전트 하네스(Harness)의 해이다. Anthropic, OpenAI, Google, Microsoft 등 주요 AI 기업이 모두 에이전트 프레임워크를 출시했고, Gartner는 2026년 말까지 엔터프라이즈 앱의 40%가 AI 에이전트를 탑재할 것으로 전망한다([Gartner, 2025](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025)). 이제 에이전트 프레임워크 자체는 상품화(commoditization)되고 있으며, 차별화의 핵심 축이 '어떤 모델을 쓰느냐'에서 '어떤 하네스를 설계하느냐'로 이동하고 있다.
- **문제(C)**: 소프트웨어 영역의 하네스 설계는 경쟁사도 동일한 패턴을 적용할 수 있어 지속적 차별화가 어렵다. 모바일, 워치, 가전, TV 등 다양한 디바이스 포트폴리오를 보유한 기업이 "디지털 월드의 Agent를 Physical World로 꺼내는" 비전을 실현하려면, 소프트웨어 하네스만으로는 충분하지 않다.
- **해결(R)**: 물리 디바이스 포트폴리오를 Harness Engineering의 고유 자산으로 활용하여 **Device-Aware Harness**, **Cross-Device Context Handoff**, **Physical-Digital Feedback Loop** 세 가지 차별화 축을 구축해야 한다. 경쟁사가 소프트웨어 하네스에 머무를 때, 하드웨어-소프트웨어 통합 하네스로 진입 장벽을 만드는 것이 핵심 전략이다.

**핵심 포인트 (5가지)**:
1. **Harness Engineering이 새로운 경쟁 무기이다**: Anthropic은 "모델을 동일하게 유지하면서 하네스만 변경해도 에이전트를 평균에서 최상위로 끌어올릴 수 있다"고 발표했다([Anthropic, 2026](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)). OpenAI Codex 팀은 3명이 하네스 엔지니어링으로 5개월간 100만 줄, 1,500 PR을 달성했다([OpenAI, 2026](https://openai.com/index/harness-engineering/)).
2. **에이전트 프레임워크는 이미 상품화 단계에 진입했다**: Claude Agent SDK, OpenAI Agents SDK, Google ADK, Microsoft Agent Framework 등 주요 플레이어가 모두 SDK를 제공하며, MCP(월 9,700만 다운로드)와 A2A 프로토콜이 표준으로 수렴 중이다([MorphLLM, 2026](https://www.morphllm.com/ai-agent-framework)).
3. **물리 디바이스 하네스가 진정한 차별화 축이다**: 소프트웨어 하네스는 복제 가능하지만, 모바일-워치-TV-가전에 걸친 Cross-Device Harness는 하드웨어 포트폴리오 없이는 구현 불가능하다. Samsung은 이미 Gemini+Perplexity+Bixby 3중 AI 전략과 4.3억 SmartThings 사용자 기반으로 이 방향을 선점하고 있다([Samsung Newsroom, 2026](https://news.samsung.com/global/connected-comprehension-inside-samsungs-2026-ai-home)).
4. **Physical AI 시장이 급성장 중이다**: Embodied AI 시장은 2025년 44.4억 달러에서 2030년 230.6억 달러로 CAGR 39.0% 성장이 예상되며, 엣지 AI 시장은 2025년 249.1억 달러에서 2033년 1,186.9억 달러로 성장 전망이다([Edge AI Vision Alliance, 2026](https://www.edge-ai-vision.com/2026/03/2026-the-year-intelligence-gets-physical/)).
5. **MCP를 물리 디바이스로 확장하면 에이전트의 도구 접근 범위가 혁신적으로 넓어진다**: IoT 디바이스를 MCP 서버로 노출하면, AI 에이전트가 물리 세계의 센서와 액추에이터를 소프트웨어 도구처럼 자연스럽게 호출할 수 있다.

![Samsung’s Digital Appliances leadership highlighted the company’s industry-leading innovation and vision for the smart home of tomorrow](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260408/20260408_item_03.webp)
*Samsung’s Digital Appliances leadership highlighted the company’s industry-leading innovation and vision for the smart home of tomorrow*
*출처: [Home Companion: Comprehension of Samsung Bespoke AI 2026](https://news.samsung.com/global/connected-comprehension-inside-samsungs-2026-ai-home)*


![By Ryan Lopopolo, Member of the Technical Staff](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260408/20260408_item_02.webp)
*By Ryan Lopopolo, Member of the Technical Staff*
*출처: [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)*


![Anthropic logo](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260408/20260408_item_01.webp)
*Anthropic logo*
*출처: [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)*


---

## 2. 주요 관심 이슈 (Key Concerns)

### 이슈 1: 하네스 설계 역량이 조직의 AI 경쟁력을 결정한다

Harness Engineering은 2026년 AI 엔지니어링의 가장 중요한 신규 분야로 부상했다. Anthropic의 연구에 따르면, 에이전트의 생산 품질은 모델 성능보다 하네스 설계에 더 크게 좌우된다([Anthropic, 2026](https://www.anthropic.com/engineering/harness-design-long-running-apps)). 핵심 원리는 5대 기둥으로 정리된다: 도구 오케스트레이션, 가드레일/안전 제약, 에러 복구/피드백 루프, 관찰 가능성, 휴먼-인-더-루프([NxCode, 2026](https://www.nxcode.io/resources/news/what-is-harness-engineering-complete-guide-2026)). 현재 상태는 대부분의 기업이 소프트웨어 영역의 하네스(코드 에이전트, 문서 처리 등)에만 집중하고 있으며, 물리 디바이스 하네스를 체계적으로 설계한 사례는 극히 드물다. 변곡점은 2026년 하반기 MCP 기반 IoT 통합이 본격화되는 시점이며, 이때까지 디바이스 하네스 표준을 선점하지 못하면 후발 주자로 전락할 수 있다.

### 이슈 2: Apple-Google 제휴로 디바이스 AI 에코시스템 경쟁이 재편되고 있다

Apple이 OpenAI 대신 Google과 다년간 협력 협정을 체결하여 Gemini 기반 Apple Foundation Models를 구축하기로 했다([CNBC, 2026](https://www.cnbc.com/2026/02/25/samsung-s26-launch-gemini-ai-apple-siri.html)). 이로써 Google의 AI 모델이 Android와 iOS 양대 플랫폼에 동시 탑재되는 초유의 상황이 발생했다. Samsung은 Gemini(에이전틱 작업) + Perplexity(웹 쿼리) + Bixby(온디바이스) 3중 AI 엔진으로 대응하고 있으나, 모델 계층에서는 Google 의존도가 높아졌다. 이 상황에서 모델이 아닌 하네스로 차별화하는 전략이 더욱 중요해졌다.

### 이슈 3: 엣지 디바이스에서의 에이전트 실행 효율성이 기술적 병목이다

물리 디바이스 하네스의 최대 과제는 엣지 컴퓨팅 제약이다. 멀티 에이전트 대화 한 건당 20회 이상의 LLM 호출이 발생하는 현재 아키텍처는 클라우드 환경에서는 문제없지만, 워치나 이어버드 같은 소형 디바이스에서는 실행 불가능하다. AWS의 온디바이스 SLM과 에이전틱 오케스트레이션 연구가 이 문제의 해결 방향을 제시하고 있으나([AWS, 2026](https://aws.amazon.com/blogs/industries/on-device-slms-with-agentic-orchestration-for-hyper-personalized-customer-experiences-in-telecom/)), 디바이스 유형별 최적 SLM-LLM 하이브리드 아키텍처는 아직 확립되지 않았다.

---

## 3. 주제 배경 및 현황 (Background & Current State)

Harness Engineering은 AI 에이전트 주변의 시스템, 제약, 피드백 루프를 설계하는 분야로, 2025년 말부터 본격적으로 학문적/산업적 정체성을 갖추기 시작했다. 말(AI 모델)과 마구(Harness)의 비유가 핵심을 잘 표현한다: 말이 아무리 강력해도 안장, 굴레, 고삐 없이는 그 능력을 생산적으로 활용할 수 없다([NxCode, 2026](https://www.nxcode.io/resources/news/what-is-harness-engineering-complete-guide-2026)). 엔지니어링 팀의 역할도 근본적으로 변화하고 있다. 더 이상 코드를 직접 작성하는 것이 아니라 "환경을 설계하고, 의도를 명세하고, 피드백 루프를 구축"하는 것이 주요 업무가 되었다.

에이전트 프레임워크 시장은 프로바이더 네이티브 SDK와 독립 프레임워크로 양분되어 있다. Claude Agent SDK는 200개 이상 MCP 서버와의 통합 깊이에서, OpenAI Agents SDK는 에이전트 간 핸드오프 모델의 깔끔함에서, Google ADK는 4개 언어(Python, TypeScript, Java, Go) 지원과 네이티브 A2A 프로토콜에서, Microsoft Agent Framework은 AutoGen+Semantic Kernel 결합의 엔터프라이즈 기능에서 각각 차별점을 갖는다([MorphLLM, 2026](https://www.morphllm.com/ai-agent-framework)). 독립 프레임워크 중에서는 LangGraph가 영구 체크포인팅과 타임트래블 디버깅으로, CrewAI가 45,900개 이상 GitHub 스타와 월 520만 다운로드의 커뮤니티 규모로 각각 강세를 보인다.

프로토콜 표준화도 빠르게 진행 중이다. MCP(Model Context Protocol)는 Anthropic이 개발하여 2025년 12월 Linux Foundation의 AAIF에 기부했으며, 2026년 2월 기준 월 9,700만 SDK 다운로드를 기록하고 있다. A2A(Agent-to-Agent Protocol)는 Google Cloud가 2025년 4월 발표했으며, ACP(Agent Communication Protocol)가 A2A로 통합되어 Linux Foundation 거버넌스 하에 표준화되었다([DEV Community, 2026](https://dev.to/pockit_tools/mcp-vs-a2a-the-complete-guide-to-ai-agent-protocols-in-2026-30li)). MCP는 에이전트-도구 간 수직 통합, A2A는 에이전트 간 수평 통합을 담당하며, 이 두 프로토콜이 에이전트 생태계의 표준 인프라를 형성하고 있다.

동시에 Physical AI 시장이 급성장하며 AI가 디지털 세계에서 물리 세계로 확장되고 있다. NVIDIA는 Omniverse, Isaac, Cosmos, Jetson Thor, OSMO로 구성된 풀스택 Physical AI 프레임워크를 제공하며([NVIDIA Blog, 2026](https://blogs.nvidia.com/blog/physical-ai-open-models-robot-autonomous-systems-omniverse/)), Sim-to-Real 파이프라인(시뮬레이션 → 정책 훈련 → 실세계 배포)을 표준화했다. CES 2026에서는 Meta Ray-Ban 스마트 글래스, XGIMI MemoMind AI 글래스, Bosch Cook AI 등 에이전틱 AI가 탑재된 소비자 디바이스가 본격 등장했다([Arm Newsroom, 2026](https://newsroom.arm.com/blog/top-trends-for-ces-2026)).

---

## 4. 심층 분석 (Deep Analysis)

### 4-1. 기술적 분석: Harness Engineering의 핵심 아키텍처

**Anthropic의 이중 에이전트 구조와 3-에이전트 아키텍처**

Anthropic은 두 가지 하네스 아키텍처를 공개했다. 첫 번째는 장시간 실행 에이전트를 위한 **Initializer-Coding Agent** 구조이다([Anthropic, 2026](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)). 핵심 문제는 에이전트가 복수의 컨텍스트 윈도우에서 작업할 때 이전 세션의 기억이 없다는 것이다. 해결책으로 초기화 에이전트가 첫 세션에서 환경(init.sh, progress 파일, 기능 목록)을 설정하고, 이후 코딩 에이전트가 세션별로 점진적 작업을 수행한다. 기능 목록을 200개 이상 항목의 JSON으로 관리하며, 브라우저 자동화 도구(Puppeteer MCP)를 통한 E2E 테스트가 에이전트 성능을 획기적으로 향상시켰다.

두 번째는 **Planner-Generator-Evaluator 3-에이전트 아키텍처**이다([Anthropic, 2026](https://www.anthropic.com/engineering/harness-design-long-running-apps)). Planner가 사용자 프롬프트를 포괄적 제품 사양으로 변환하고, Generator가 반복적 구현을 수행하며, Evaluator가 Playwright MCP로 실행 중인 애플리케이션과 상호작용하여 품질을 검증한다. 핵심 발견은 **자기 평가 편향(self-evaluation bias)** 문제이다: "에이전트에게 자신의 작업을 평가하도록 요청하면, 품질이 명백히 낮아도 자신감 있게 칭찬한다." 생성과 평가를 분리하는 것이 생성자를 자기 비판적으로 만드는 것보다 훨씬 효과적이었다. 이 아키텍처는 2-4시간 자율 연속 실행이 가능하며, DAW 예제에서 약 $125의 토큰 비용이 소요되었다.

**컨텍스트 관리 전략: 컴팩션 vs 리셋**

컨텍스트 관리에서 중요한 발견이 있다. Claude Sonnet 4.5에서는 컴팩션(대화 요약) 대신 **컨텍스트 리셋**(컨텍스트를 완전히 비우고 구조화된 핸드오프 아티팩트로 대체)이 더 효과적이었다. 그러나 Claude Opus 4.6의 성능 개선으로 이 필요성이 줄어들어, "하네스 구성 요소는 모델 한계에 대한 가정을 인코딩하므로 지속적 재검증이 필요하다"는 원칙이 도출되었다. 이 원칙은 물리 디바이스 하네스에도 직접 적용된다: 디바이스의 컴퓨팅 역량이 발전함에 따라 하네스 아키텍처도 지속적으로 업데이트해야 한다.

**OpenAI Codex의 하네스 엔지니어링 생산성 사례**

OpenAI Codex 팀은 AGENTS.md 설정 파일, 재현 가능한 개발 환경, CI 통합 기계적 불변량(mechanical invariants)으로 구성된 하네스를 설계했다([OpenAI, 2026](https://openai.com/index/harness-engineering/)). 그 결과 3명의 엔지니어가 GPT-5와 Codex CLI로 5개월간 약 100만 줄의 코드를 생성하고 1,500개 PR을 병합했다. 엔지니어당 일 평균 3.5개 PR이라는 기존 대비 혁신적인 처리량을 달성했으며, 팀이 7명으로 성장하면서 처리량이 더 증가했다.

### 4-2. 시장/비즈니스 분석: 경쟁 구도와 에코시스템 전쟁

**프레임워크 상품화와 인프라 경쟁으로의 전환**

에이전트 프레임워크 시장의 핵심 인사이트는 "인프라가 프레임워크 선택보다 더 중요하다"는 것이다([MorphLLM, 2026](https://www.morphllm.com/ai-agent-framework)). 빠른 코드 적용, 시맨틱 검색, 샌드박스 실행이 실제 프로덕션 에이전트 시스템의 병목이며, 어떤 SDK를 선택하느냐는 상대적으로 덜 중요하다. 이는 물리 디바이스 기업에 유리한 상황을 만든다: 디바이스 자체가 곧 인프라이기 때문이다.

주요 트레이드오프로는 토큰 비용(멀티 에이전트 대화당 20회 이상 LLM 호출), 추상화 오버헤드(역할 기반 프레임워크의 성능 비용), 언어 지원(대부분 Python 전용, Google ADK만 4개 언어), 상태 지속성(LangGraph만 프로덕션급 체크포인팅 제공)이 있다.

**디바이스 에코시스템 경쟁 구도**

Samsung은 세 가지 AI 엔진을 결합하는 멀티 에이전트 전략을 채택했다: Google Gemini(앱 간 에이전틱 작업), Perplexity(웹 기반 쿼리), Samsung Bixby(온디바이스 어시스턴트)([CNBC, 2026](https://www.cnbc.com/2026/02/25/samsung-s26-launch-gemini-ai-apple-siri.html)). SmartThings 4.3억 사용자를 기반으로 Bespoke AI 가전을 "Home Companion"으로 진화시키고 있으며, 디바이스에 Bixby 음성 인식, 화면, 카메라를 탑재하여 능동적 응답 시스템을 구현했다([Samsung Newsroom, 2026](https://news.samsung.com/global/connected-comprehension-inside-samsungs-2026-ai-home)). Apple은 Google Gemini 기반으로 전환하여 iOS+Android 양대 플랫폼에 동일한 모델이 탑재되는 상황이 발생했다. Counterpoint Research에 따르면 Apple은 글로벌 활성 스마트폰의 약 25%, Samsung은 18%를 차지한다.

**시장 규모와 성장 전망**

| 시장 | 2025년 | 목표 연도 | 예상 규모 | CAGR |
|------|--------|----------|----------|------|
| Embodied AI | $44.4억 | 2030년 | $230.6억 | 39.0% |
| 엣지 AI | $249.1억 | 2033년 | $1,186.9억 | 21.7% |
| 온디바이스 AI | - | - | 급성장 | - |

### 4-3. 활용 사례 및 실무 적용: 디바이스 Harness 차별화 전략

**차별화 축 1: Device-Aware Harness**

디바이스 유형별로 최적화된 에이전트 하네스를 설계하는 전략이다. 모바일은 풀 컨텍스트와 멀티모달 입력(카메라, 마이크, GPS)을 활용한 고성능 에이전트를 운영하고, 워치는 극소형 SLM 기반의 빠른 응답에 특화하며, TV는 대화면 시각적 피드백과 가족 단위 멀티유저 컨텍스트를 지원하고, 가전은 센서 데이터 기반의 자율 운영 에이전트로 설계한다. 각 디바이스의 하네스는 동일한 에이전트 프레임워크 위에 디바이스 특화 가드레일, 도구 세트, 피드백 루프를 적용한다. 이 접근은 Anthropic의 "하네스 구성 요소는 환경 가정을 인코딩한다"는 원칙을 물리 디바이스에 적용한 것이다.

**차별화 축 2: Cross-Device Context Handoff**

Anthropic의 컨텍스트 핸드오프 연구를 디바이스 간으로 확장하는 전략이다. 사용자가 워치에서 시작한 작업의 컨텍스트를 TV로 원활하게 이전하거나, 모바일에서 조사한 레시피를 냉장고 디스플레이와 오븐에 자동 전달하는 시나리오를 구현한다. 이 과정에서 A2A 프로토콜의 Agent Cards를 활용하면 각 디바이스의 에이전트가 자신의 능력을 선언하고, 다른 디바이스 에이전트에게 작업을 위임할 수 있다. 소프트웨어 에이전트 간의 핸드오프와 달리, 물리 디바이스 간 핸드오프는 하드웨어 포트폴리오가 전제되므로 경쟁사가 쉽게 모방할 수 없다.

**차별화 축 3: Physical-Digital Feedback Loop**

Anthropic의 Planner-Generator-Evaluator 아키텍처에서 Evaluator가 Playwright MCP로 앱과 상호작용하여 품질을 검증하는 것처럼, 물리 디바이스에서는 **센서 데이터가 Evaluator 역할**을 수행할 수 있다. 예를 들어, 에어컨 에이전트가 온도를 조절한 후 온도 센서로 결과를 검증하거나, 조명 에이전트가 밝기를 변경한 후 조도 센서로 확인하는 피드백 루프를 구성한다. 이 Physical-Digital Feedback Loop는 소프트웨어만으로는 구현 불가능한, 물리 세계 특유의 하네스 구성 요소이다.

**차별화 축 4: Edge-Cloud Hybrid Harness**

AWS의 온디바이스 SLM 연구([AWS, 2026](https://aws.amazon.com/blogs/industries/on-device-slms-with-agentic-orchestration-for-hyper-personalized-customer-experiences-in-telecom/))를 확장하여, 디바이스별 SLM과 클라우드 LLM의 하이브리드 오케스트레이션을 설계한다. 워치의 소형 SLM이 즉각적 반응을 처리하고, 복잡한 추론은 모바일의 중형 SLM이 담당하며, 고난도 계획 수립은 클라우드 LLM으로 에스컬레이션하는 계층적 하네스 구조이다. 네트워크 연결이 제한된 환경에서도 디바이스 레벨 에이전트가 독립 운영할 수 있는 회복력(resilience)이 핵심이다.

**차별화 축 5: MCP를 물리 디바이스로 확장**

MCP는 현재 소프트웨어 도구(파일 시스템, 데이터베이스, API)와의 통합에 집중되어 있으나, IoT 디바이스를 MCP 서버로 노출하면 에이전트가 물리 세계의 센서와 액추에이터를 소프트웨어 도구처럼 호출할 수 있다. ThingsBoard MCP Server가 이미 LLM과 IoT 플랫폼의 자연어 상호작용을 시연했다([DEV Community, 2026](https://dev.to/pockit_tools/mcp-vs-a2a-the-complete-guide-to-ai-agent-protocols-in-2026-30li)). 가전, 조명, HVAC, 보안 카메라 등 모든 디바이스를 MCP 서버로 표준화하면, 하나의 에이전트가 물리 환경 전체를 도구로 사용할 수 있는 독보적 플랫폼이 완성된다.

---

## 5. 전략적 인사이트 (Strategic Insights)

Harness Engineering의 부상은 AI 산업의 가치 이동(value migration)을 나타낸다. 가치가 모델 계층에서 오케스트레이션 계층으로 이동하고 있으며, 물리 디바이스를 보유한 기업은 이 오케스트레이션을 하드웨어-소프트웨어 통합 수준에서 수행할 수 있는 유일한 포지션에 있다. 소프트웨어 전용 AI 기업(Anthropic, OpenAI 등)은 아무리 뛰어난 모델과 프레임워크를 만들어도 물리 디바이스 하네스를 직접 설계할 수 없다. 반대로, 하드웨어 기업이 소프트웨어 하네스 역량만 갖추면 양쪽 모두를 포괄하는 풀스택 하네스를 제공할 수 있다.

**단기(3-6개월)**: 주력 디바이스(모바일, TV)에 대해 Device-Aware Harness의 프로토타입을 설계하고, MCP 기반으로 SmartThings 디바이스를 도구로 노출하는 PoC(개념 증명)를 진행한다. Anthropic의 Initializer-Coding Agent 패턴을 물리 디바이스 에이전트에 적용하는 것이 첫 단계이다.

**중기(1-2년)**: Cross-Device Context Handoff 프로토콜을 확립하고, A2A 기반의 디바이스 간 에이전트 협업 체계를 구축한다. 가전(냉장고, 세탁기, 에어컨)에 에이전틱 AI를 확장하여 Home Companion 생태계를 완성한다. 디바이스별 SLM-LLM 하이브리드 아키텍처를 최적화한다.

**장기(3년 이상)**: Physical-Digital Feedback Loop를 완성하여 모든 디바이스가 에이전트의 센서이자 액추에이터로 기능하는 "환경 인지 에이전트(Environment-Aware Agent)" 생태계를 구축한다. NVIDIA의 Sim-to-Real 파이프라인 개념을 소비자 디바이스에 적용하여, 디지털 트윈 기반의 에이전트 시뮬레이션 → 실제 가정 배포의 표준 워크플로우를 확립한다.

경영진이 주목해야 할 시그널은 다음과 같다: (1) MCP 생태계에 IoT/디바이스 관련 서버가 급증하는 시점, (2) Google ADK가 Android 디바이스 API를 네이티브 도구로 통합하는 시점, (3) Apple이 HomeKit 기반 에이전트 프레임워크를 발표하는 시점. 이 세 가지 시그널 중 하나라도 발생하면 디바이스 하네스 경쟁이 본격화된 것이므로, 그 이전에 플랫폼 표준을 선점해야 한다.

---

## 6. 리스크 및 고려사항 (Risks & Considerations)

**기술적 리스크**
- **엣지 컴퓨팅 제약**: 소형 디바이스(워치, 이어버드)에서 SLM 실행 시 성능과 배터리 소모 간의 트레이드오프가 크다. 대응 방안으로 작업 유형별 연산 분배 전략(즉시 응답은 온디바이스, 복잡 추론은 클라우드 에스컬레이션)을 설계하고, 디바이스별 최적 모델 크기를 실험적으로 확정한다.
- **토큰 비용**: 멀티 에이전트 아키텍처에서 디바이스당 에이전트를 운영하면 토큰 소비가 급증한다. 대응 방안으로 디바이스 에이전트 간 공유 컨텍스트 풀(shared context pool)을 설계하여 중복 호출을 최소화한다.
- **레이턴시**: 물리 세계의 행동은 실시간 반응을 요구하므로, 클라우드 LLM 의존 시 지연이 사용자 경험을 저해할 수 있다. 대응 방안으로 엣지-클라우드 하이브리드에서 엣지 우선(edge-first) 정책을 적용하고, 클라우드는 비동기적 학습/업데이트에만 활용한다.

**규제/법률 리스크**
- **프라이버시**: 가정 내 다수 디바이스가 센서 데이터를 수집하면 프라이버시 우려가 증폭된다. CES 2026에서도 "항상 듣고, 보고, 사용자에 대해 모든 것을 아는" 웨어러블 AI에 대한 우려가 제기되었다([Android Central, 2026](https://www.androidcentral.com/wearables/ces-2026-laid-out-black-mirror-future-of-wearable-ai-thats-always-listening-and-knows-everything-about-you)). 대응 방안으로 온디바이스 처리 원칙을 명확히 하고, 센서 데이터의 클라우드 전송 최소화, 사용자 동의 기반의 투명한 데이터 처리 정책을 수립한다.
- **디바이스 안전**: 에이전트가 가전(오븐, 세탁기)을 자율 제어할 때 오작동 시 물리적 위험이 발생할 수 있다. 대응 방안으로 Harness Engineering의 가드레일 원칙을 물리 디바이스에 적용하여, 안전 임계값 초과 시 에이전트 권한을 자동 박탈하는 결정론적 규칙을 설정한다.

**시장 리스크**
- **모델 종속**: Samsung이 Google Gemini에 의존하는 것처럼, 특정 모델 제공자에 종속될 경우 가격 인상이나 정책 변경에 취약해진다. 대응 방안으로 하네스 계층을 모델 비의존적(model-agnostic)으로 설계하여 모델 교체 비용을 최소화한다. Microsoft Agent Framework이 Foundry, Anthropic, OpenAI, Ollama 등 다양한 제공자를 지원하는 것이 참고 사례이다([Microsoft Learn, 2026](https://learn.microsoft.com/en-us/agent-framework/overview/)).
- **프로토콜 파편화**: MCP와 A2A가 표준으로 수렴하고 있으나, 디바이스 영역에서의 확장은 아직 초기 단계이다. 대응 방안으로 표준 프로토콜을 우선 채택하되, 디바이스 특화 확장(Device MCP Extension)을 자체 정의하여 커뮤니티에 제안하는 선제적 표준화 전략을 취한다.

---

## 7. 결론 및 권고사항 (Conclusion & Recommendations)

**핵심 메시지 3줄 압축**:
1. Harness Engineering이 Agent Framework의 새로운 경쟁 축으로 부상했으며, 모델이 아닌 하네스 품질이 에이전트의 프로덕션 성능을 결정한다.
2. 모바일-워치-TV-가전에 걸친 물리 디바이스 포트폴리오는 소프트웨어 기업이 절대 복제할 수 없는 Harness Engineering의 고유 자산이며, 이를 활용한 Device-Aware Harness, Cross-Device Context Handoff, Physical-Digital Feedback Loop가 핵심 차별화 전략이다.
3. 디지털 에이전트를 물리 세계로 확장하는 비전은 MCP의 IoT 디바이스 확장, 엣지-클라우드 하이브리드 하네스, A2A 기반 디바이스 간 에이전트 협업을 통해 실현 가능하며, 2026년 하반기까지 플랫폼 표준을 선점해야 한다.

**경영진 권고 액션 아이템**:
1. **하네스 엔지니어링 전담 조직 신설**: 기존 AI 플랫폼팀 내에 Harness Engineering 전담 파트를 구성하여, 디바이스 유형별 하네스 설계와 Cross-Device 프로토콜 개발을 전담한다.
2. **Device MCP Server PoC 추진**: SmartThings 연동 디바이스 5종을 대상으로 MCP 서버 인터페이스를 구현하는 PoC를 3개월 내 완료한다.
3. **엣지 SLM 벤치마킹**: 디바이스 유형별(모바일/워치/TV/가전) 최적 SLM 모델과 크기를 실험적으로 확정한다.
4. **A2A 프로토콜 기반 Cross-Device 핸드오프 프로토타입**: 모바일-TV 간 에이전트 컨텍스트 핸드오프의 동작 프로토타입을 6개월 내 시연한다.

### 행동 요청 (CTA)
- **의사결정 필요 사항**: Harness Engineering 전담 조직 신설 여부와 규모에 대한 결정이 필요하다. 판단 기준은 2026년 하반기 MCP IoT 통합 본격화 이전에 선점이 가능한 최소 규모이다.
- **다음 단계**: Device MCP Server PoC 착수 | 책임자: AI 플랫폼팀 | 일정: 2026년 Q2 내
- **후속 보고 시점**: PoC 중간 결과 보고 2026년 6월, 최종 보고 2026년 7월

---

## 출처

1. Anthropic, "Effective Harnesses for Long-Running Agents" (2026) - https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
2. Anthropic, "Harness Design for Long-Running Application Development" (2026) - https://www.anthropic.com/engineering/harness-design-long-running-apps
3. OpenAI, "Harness Engineering: Leveraging Codex in an Agent-First World" (2026) - https://openai.com/index/harness-engineering/
4. NxCode, "What Is Harness Engineering? Complete Guide for AI Agent Development" (2026) - https://www.nxcode.io/resources/news/what-is-harness-engineering-complete-guide-2026
5. Microsoft, "Microsoft Agent Framework Overview" (2026) - https://learn.microsoft.com/en-us/agent-framework/overview/
6. NVIDIA, "Into the Omniverse: Physical AI Open Models and Frameworks" (2026) - https://blogs.nvidia.com/blog/physical-ai-open-models-robot-autonomous-systems-omniverse/
7. Samsung Newsroom, "Home Companion: Comprehension of Samsung Bespoke AI 2026" (2026) - https://news.samsung.com/global/connected-comprehension-inside-samsungs-2026-ai-home
8. MorphLLM, "AI Agent Frameworks in 2026: 8 SDKs, ACP, and the Trade-offs" (2026) - https://www.morphllm.com/ai-agent-framework
9. DEV Community, "MCP vs A2A: The Complete Guide to AI Agent Protocols in 2026" (2026) - https://dev.to/pockit_tools/mcp-vs-a2a-the-complete-guide-to-ai-agent-protocols-in-2026-30li
10. Edge AI Vision Alliance, "2026: The Year Intelligence Gets Physical" (2026) - https://www.edge-ai-vision.com/2026/03/2026-the-year-intelligence-gets-physical/
11. AWS, "On-device SLMs with Agentic Orchestration" (2026) - https://aws.amazon.com/blogs/industries/on-device-slms-with-agentic-orchestration-for-hyper-personalized-customer-experiences-in-telecom/
12. Arm Newsroom, "Top 5 Trends for CES 2026" (2026) - https://newsroom.arm.com/blog/top-trends-for-ces-2026
13. Anthropic, "2026 Agentic Coding Trends Report" (2026) - https://resources.anthropic.com/2026-agentic-coding-trends-report
14. Gartner, "40% of Enterprise Apps Will Feature AI Agents by 2026" (2025) - https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025
15. CNBC, "Samsung's S26 gives an advance look at Google-powered AI" (2026) - https://www.cnbc.com/2026/02/25/samsung-s26-launch-gemini-ai-apple-siri.html

---
*본 리포트는 어바웃코어랩 AI 리서치팀이 발행했다.*
*생성 날짜: 2026-04-08*
