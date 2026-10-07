# DeepAgent 심층 분석: 범용 추론 에이전트의 현재와 미래

**어바웃코어랩 AI 심층 분석 리포트**
**작성일**: 2026년 3월 31일
**분류**: 마케팅 심층 분석
**대상**: CEO / 경영진

---

## Executive Summary

**목적**: DeepAgent 생태계의 기술적 혁신, 상용 제품, 프레임워크를 종합 분석하여 에이전틱 AI 시대의 전략적 시사점을 도출한다.

**핵심 결론**: "DeepAgent"라는 이름 아래 세 가지 서로 다른 혁신이 동시에 진행되고 있다. (1) 학술 연구(RUC-NLPIR) -- 단일 추론 과정 내 자율적 도구 발견과 메모리 폴딩으로 GAIA 벤치마크에서 인간 수준(92%)에 근접하는 91.69%를 달성했다. (2) 상용 제품(Abacus AI) -- 월 $10부터 자율형 에이전트를 제공하며 앱 개발, 리서치, 자동화를 통합한다. (3) 오픈소스 프레임워크(LangChain Deep Agents) -- 계획-서브에이전트-파일시스템-메모리의 4축 아키텍처로 2026년 3월 업데이트 후 5시간 만에 GitHub 9.9K 스타를 기록했다.

**시장 컨텍스트**: AI 에이전트 시장은 2025년 $78.4억에서 2030년 $526.2억으로 성장(CAGR 46.3%)하며, Gartner는 2026년 말까지 엔터프라이즈 앱의 40%가 AI 에이전트를 탑재할 것으로 예측한다([Gartner, 2025](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025)).

**행동 제안**: DeepAgent의 Memory Folding + ToolPO 아키텍처를 자사 에이전트 시스템 고도화의 참조 모델로 검토하고, LangChain Deep Agents 프레임워크를 내부 POC(Proof of Concept)로 우선 평가할 것을 권고한다.

---

## 주요 관심 이슈

| 순위 | 이슈 | 중요도 | 근거 |
|------|------|--------|------|
| 1 | DeepAgent의 Memory Folding이 에이전트 장기 추론의 새 표준이 될 수 있는가 | 높음 | GAIA 91.69%로 인간 수준 근접, WWW 2026 채택 |
| 2 | 에이전틱 AI 시장의 폭발적 성장이 실질적 비즈니스 가치로 전환되는가 | 높음 | CAGR 46.3%, 기업 생산성 66% 증가 보고 |
| 3 | 멀티에이전트 시스템이 2026년에 프로덕션 레디에 도달하는가 | 중간 | Forrester/Gartner 전망 vs 40%+ 프로젝트 실패 예측 |

---

## 1. 배경 및 현황

### 에이전틱 AI의 부상

전통적인 AI 챗봇이 단일 질의-응답에 머물렀다면, 에이전틱 AI는 자율적으로 계획을 수립하고, 도구를 활용하며, 복수의 단계를 거쳐 복잡한 태스크를 완료하는 방향으로 진화하고 있다. OpenAI의 Deep Research, Anthropic의 Claude Code, 그리고 Manus 등이 이 흐름을 선도하고 있으며, "DeepAgent"라는 명칭은 이 패러다임을 대표하는 복수의 프로젝트에서 동시에 사용되고 있다([LangChain Blog](https://blog.langchain.com/deep-agents/)).

![Using an LLM to call tools in a loop is the simplest form of an agent. This architecture, however, can yield agents that are “shallow” and fail to ...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260331/20260331_item_01.webp)
*Using an LLM to call tools in a loop is the simplest form of an agent. This architecture, however, can yield agents that are “shallow” and fail to ...*
*출처: [Deep Agents](https://blog.langchain.com/deep-agents/)*


Anthropic은 에이전트 구축의 핵심 원칙으로 **단순성**, **투명성**, **Agent-Computer Interface(ACI)**를 제시하며, "가장 정교한 시스템이 아닌 필요에 맞는 올바른 시스템을 구축하는 것"이 성공의 핵심이라고 강조한다([Anthropic Research](https://www.anthropic.com/research/building-effective-agents)).

![Anthropic logo](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260331/20260331_item_02.webp)
*Anthropic logo*
*출처: [Building Effective AI Agents](https://www.anthropic.com/research/building-effective-agents)*


### DeepAgent 생태계 구분

현재 "DeepAgent"라는 이름으로 활동하는 세 가지 주체를 명확히 구분해야 한다.

| 구분 | RUC-NLPIR DeepAgent | Abacus AI Deep Agent | LangChain Deep Agents |
|------|---------------------|---------------------|----------------------|
| **성격** | 학술 연구 | 상용 제품 | 오픈소스 프레임워크 |
| **핵심 혁신** | Memory Folding + ToolPO | 자율형 태스크 실행 | 계획+서브에이전트+파일시스템 |
| **발표** | 2025.10 arXiv, WWW 2026 | 2025년 출시 | 2025.07 출시, 2026.03 v0.2 |
| **라이선스** | MIT (오픈소스) | 상용 ($10/월~) | MIT (오픈소스) |
| **벤치마크** | GAIA 53.3 (32B-RL) | N/A | N/A |

---

## 2. DeepAgent(RUC-NLPIR) 기술 아키텍처 심층 분석

### 2.1 패러다임 전환: ReAct에서 End-to-End 딥 추론으로

기존의 에이전트 아키텍처는 ReAct(Reason-Act-Observe) 패턴에 의존하여 "추론 -> 행동 -> 관찰"의 고정된 사이클을 반복했다. DeepAgent는 이 접근을 근본적으로 재설계하여 **자율적 사고(autonomous thinking), 도구 발견(tool discovery), 행동 실행(action execution)을 단일 추론 과정(single coherent reasoning process) 내에서 통합**한다([arXiv 2510.21618](https://arxiv.org/abs/2510.21618)).

이 설계의 핵심 이점은 사전 정의된 워크플로우에 의존하지 않는다는 점이다. 에이전트가 16,000개 이상의 RapidAPI 도구를 dense retrieval을 통해 **on-demand로 발견**하므로, 프롬프트에 사용 가능한 도구 목록을 사전 나열할 필요가 없다.

### 2.2 Autonomous Memory Folding

DeepAgent의 가장 독창적인 기여는 **뇌과학에서 영감을 받은 메모리 폴딩 메커니즘**이다. 장기 호라이즌 상호작용에서 컨텍스트 길이 폭발과 에러 축적 문제를 해결하기 위해, 보조 LLM이 과거 상호작용을 세 가지 구조화된 메모리로 압축한다([arXiv 2510.21618v3](https://arxiv.org/html/2510.21618v3)).

| 메모리 유형 | 역할 | 내용 |
|------------|------|------|
| **Episodic Memory** | 태스크의 고수준 로그 | 주요 이벤트, 결정 포인트, 서브태스크 완료 기록 |
| **Working Memory** | 현재 상태의 즉시 컨텍스트 | 현재 목표, 직면한 장애물, 단기 전략 |
| **Tool Memory** | 도구 사용 경험 | 도구 상호작용, 효과성 평가, 학습된 사용 패턴 |

이 메모리들은 **JSON 스키마로 구조화**되어 "controllable and predictable structure"를 유지하며, 에이전트가 필요할 때 "숨을 고르고(take a breath)" 축적된 상호작용 이력을 압축함으로써 인지 드리프트를 방지한다.

### 2.3 ToolPO: 도구 정책 최적화

DeepAgent의 두 번째 핵심 혁신은 **ToolPO(Tool Policy Optimization)**라는 end-to-end 강화학습 방법이다.

- **Global Advantage**: 태스크 완료 성공을 모든 토큰에 귀속하여 전체적인 성공 신호를 전파
- **Local Advantage**: 도구 호출(tool invocation)과 메모리 폴드(memory fold) 토큰에 세밀한 크레딧을 부여하여 정확한 도구 사용을 강화

훈련 안정성을 위해 실제 API 호출 대신 **LLM-simulated API**를 사용하며, K=8개 궤적(trajectories)에 대한 group-relative baseline으로 advantage를 계산한다. 이 접근은 대규모 실세계 도구 API의 불안정성을 회피하면서도 범용적인 도구 사용 능력을 학습할 수 있게 한다.

### 2.4 지원 모델 및 오픈소스 현황

DeepAgent는 다양한 규모의 추론 모델을 지원한다([GitHub](https://github.com/RUC-NLPIR/DeepAgent)).

![[WWW 2026] 🛠️ DeepAgent: A General Reasoning Agent with Scalable Toolsets - RUC-NLPIR/DeepAgent](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260331/20260331_item_03.webp)
*[WWW 2026] 🛠️ DeepAgent: A General Reasoning Agent with Scalable Toolsets - RUC-NLPIR/DeepAgent*
*출처: [GitHub - RUC-NLPIR/DeepAgent: [WWW 2026] 🛠️ DeepAgent: A General Reasoning Agent with Scalable Toolsets](https://github.com/RUC-NLPIR/DeepAgent)*


| 모델 | 파라미터 | 특징 |
|------|---------|------|
| Qwen3-4B-Thinking | 4B | 경량 추론 |
| Qwen3-8B | 8B | 하이브리드 |
| QwQ-32B | 32B | 추론 특화 |
| DeepAgent-QwQ-32B | 32B | 파인튜닝 버전 |
| Qwen3-235B-A22B-Thinking | 235B | 대규모 |

MIT 라이선스로 공개되어 있으며, 2026년 3월 기준 GitHub 약 1,000 스타, 130 포크를 기록하고 있다. 2025년 10월 Hugging Face Daily Paper #1으로 선정되었다.

---

## 3. 벤치마크 성능 분석

### 3.1 DeepAgent-32B-RL 공식 벤치마크 결과

**일반 도구 사용 태스크 (Open-Set Retrieval)**:

| 벤치마크 | 성공률/점수 | 비교 (최강 워크플로우 baseline) |
|---------|-----------|------|
| ToolBench | 64.0% | 55.0% (+9.0) |
| ToolHop | 40.6% | 36.2% (+4.4) |

**다운스트림 애플리케이션**:

| 태스크 | 점수 | 설명 |
|-------|------|------|
| ALFWorld | 91.8% | 구현된 AI 환경 |
| GAIA | 53.3 | 범용 AI 어시스턴트 |
| WebShop | 34.4 | 웹 쇼핑 네비게이션 |
| HLE (Humanity's Last Exam) | 20.2 | 최고난도 시험 |

**ToolPO 훈련 효과**: GAIA 46.7 -> 53.3 (+6.6), ALFWorld 88.1% -> 91.8% (+3.7). 이는 ToolPO의 이중 보상 메커니즘이 도구 사용 능력을 실질적으로 향상시킨다는 것을 입증한다([arXiv 2510.21618v3](https://arxiv.org/html/2510.21618v3)).

### 3.2 openJiuwen-DeepAgent: GAIA에서 인간 수준 달성

openJiuwen 오픈소스 프로젝트 기반의 DeepAgent는 GAIA 벤치마크에서 **91.69%**(후속 업데이트로 **92.36%**)를 달성하여 인간 참가자 기준(약 92%)에 사실상 도달했다. 이는 GPT-4의 GAIA 약 15% 성능을 극적으로 상회하며, NVIDIA Nemotron 등 글로벌 리딩 에이전트를 초월하는 성과다([36kr](https://eu.36kr.com/en/p/3679871003832198)).

openJiuwen-DeepAgent의 3대 핵심 시스템:

1. **Agent Dynamic Self-evolution Engine**: Planning-Execution과 Observation-Reflection의 이중 클로즈드 루프를 구현하며, 이상 발생 시 로컬 롤백으로 연쇄 실패를 방지한다.
2. **Multi-level Context Engine**: 대화 기록, 도메인 규칙, 엔티티 관계를 계층적으로 통합하고, 장기 태스크 중 불필요 정보를 압축하여 인지 드리프트를 방지한다.
3. **Asynchronous Tool Orchestration Bus**: API와 외부 시스템을 표준화된 capability 노드로 추상화하여 동시 스케줄링과 완전한 추적성을 보장한다.

이 결과에서 주목할 점은 **"에이전트 역량의 깊이가 기반 모델의 크기가 아닌 실질적 성능 한계를 결정한다"**는 것이다. 모델 크기를 키우는 것보다 에이전트 아키텍처의 정교함이 더 중요하다는 의미다.

---

## 4. 상용 생태계 분석

### 4.1 Abacus AI Deep Agent

Abacus AI의 Deep Agent는 자율형 상용 AI 에이전트 제품으로, 목표를 부여하면 리서치, 계획, 실행, 검증을 자율적으로 수행한다([Abacus AI](https://deepagent.abacus.ai/)).

**핵심 기능**:
- **자율적 태스크 실행**: 복잡한 태스크를 분해하고 실행 계획을 수립하며, 결과에 따라 전략을 동적으로 조정
- **시스템 통합**: 실시간 웹 접근, API 통합, 완전한 리눅스 환경(GUI 제어, 브라우저 자동화, 파일 시스템 접근), Google Drive/Slack/Jira 연동
- **앱 개발**: React, Flutter, Python, Node.js 등으로 프론트엔드~배포까지 전체 앱 구축
- **멀티모달 생성**: 텍스트, 이미지, 비디오, 오디오, 코드

**가격 체계**:

| 플랜 | 월 비용 | 주요 포함 |
|------|---------|----------|
| Basic | $10/사용자 | Deep Agent + ChatLLM + Desktop |
| Pro | $20/사용자 | Basic + 추가 기능 |
| Enterprise | $5,000~ | 커스텀, 풀 API 접근 |

**주요 제한**: 하루 2개 태스크, 동시 실행 불가, 태스크당 compute points 제한이 있어 대규모 업무 자동화에는 한계가 존재한다.

### 4.2 LangChain Deep Agents

LangChain의 Deep Agents는 LangGraph 위에 구축된 오픈소스 에이전트 프레임워크로, 기본적인 LLM 도구 호출 루프를 넘어서는 4가지 핵심 특성을 갖는다([LangChain Blog](https://blog.langchain.com/deep-agents/)).

1. **상세한 시스템 프롬프트**: Claude Code처럼 행동 예시를 포함한 광범위한 프롬프트 설계. "prompting matters still!"
2. **계획 도구(write_todos)**: 실제 작업을 수행하지 않는 no-op으로 작동하나, 컨텍스트 엔지니어링 전략으로 에이전트를 궤도에 유지
3. **서브에이전트 아키텍처**: 전문화된 서브에이전트를 스폰하여 컨텍스트를 관리하고, 부모 에이전트가 전체 진행을 조율
4. **파일시스템 접근**: 가상/물리 파일시스템을 공유 작업 공간으로 사용하여 멀티에이전트 협업과 영속적 메모리 저장을 지원

2025년 7월 Harrison Chase CEO가 출시했으며, 2026년 3월 v0.2 업데이트(컨텍스트 압축, 대규모 결과 퇴출 기능 추가) 후 **5시간 만에 GitHub 9.9K 스타**를 기록했다. `deepagents` PyPI 패키지로 즉시 설치가 가능하다.

---

## 5. 에이전트 설계 원칙과 한계

### 5.1 Anthropic의 에이전트 구축 3대 원칙

Anthropic은 효과적인 에이전트 구축을 위한 핵심 원칙을 다음과 같이 제시한다([Anthropic Research](https://www.anthropic.com/research/building-effective-agents)).

| 원칙 | 설명 |
|------|------|
| **단순성** | 불필요한 복잡성을 회피하고, 가장 단순한 솔루션을 우선 사용 |
| **투명성** | 에이전트의 추론과 계획 단계를 명시적으로 표시 |
| **ACI** | Agent-Computer Interface에 투자하여 모델 관점에서의 도구 사용성을 최적화 |

또한 워크플로우(예측 가능한 잘 정의된 태스크)와 에이전트(필요 단계를 예측할 수 없는 개방형 문제)를 명확히 구분하여 적절한 접근을 선택할 것을 권고한다. "에이전틱 시스템은 종종 지연 시간(latency)과 비용을 더 나은 태스크 성능과 교환한다."

### 5.2 Deep Agent의 핵심 한계

현재 Deep Agent 아키텍처가 직면한 주요 한계는 다음과 같다([Prompt Engineering Guide](https://www.promptingguide.ai/agents/deep-agents)).

**기술적 한계**:
- **컨텍스트 폭발**: 장기 태스크에서 상호작용 이력이 축적되면서 토큰 비효율성이 급증
- **할루시네이션**: 멀티에이전트 시스템에서 에러가 전파되며 허위 정보를 생성할 가능성
- **고정 계획의 한계**: 오케스트레이터가 모든 상황을 사전에 계획할 수 없어 예측하지 못한 시나리오에 취약
- **역량 한계 인식 부재**: 에이전트가 전문 지식, 인간 판단, 추가 검증이 필요한 상황을 자체적으로 인식하지 못함

**보안 리스크**:
- **최소 권한 원칙 위반**: 에이전트에 과도한 데이터 접근 권한을 부여하는 경향
- **신뢰 체인 취약성**: 에이전트 간 내재적 신뢰로 인해 하나의 에이전트가 침해되면 전체 시스템이 위험에 노출

---

## 6. 시장 동향과 경쟁 구도

### 6.1 시장 규모와 성장 전망

| 지표 | 수치 | 출처 |
|------|------|------|
| AI 에이전트 시장(2025) | $78.4억 | Gartner/Grand View Research |
| AI 에이전트 시장(2030 전망) | $526.2억 | CAGR 46.3% |
| 엔터프라이즈 앱 AI 에이전트 탑재율(2025) | 5% 미만 | Gartner |
| 엔터프라이즈 앱 AI 에이전트 탑재율(2026 전망) | 40% | Gartner |
| 에이전틱 AI 소프트웨어 매출 비중(2035 전망) | 약 30%, $4,500억+ | Gartner (최적 시나리오) |

### 6.2 기업 도입 효과

에이전틱 AI를 도입한 기업들이 보고하는 효과([Gartner, 2025](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025)):

| 효과 | 비율/수치 |
|------|----------|
| 생산성 증가 | 66% |
| 비용 절감 | 57% |
| 빠른 의사결정 | 55% |
| 고객 경험 향상 | 54% |
| 매출 증가 | 3%~15% |
| 영업 ROI 향상 | 10%~20% |

### 6.3 주요 플레이어 경쟁 구도

에이전틱 AI 분야의 경쟁은 OpenAI, Anthropic, Google이 주도하고 있다([MarkTechPost](https://www.marktechpost.com/2025/10/25/google-vs-openai-vs-anthropic-the-agentic-ai-arms-race-breakdown/)).

| 플레이어 | 주요 에이전트 제품 | 특징 |
|---------|------------------|------|
| **OpenAI** | Deep Research, ChatGPT Agent | Operator+Deep Research 통합, 웹/캘린더/프레젠테이션 자동화 |
| **Anthropic** | Claude Agent SDK, Claude Code | Agent-Computer Interface 중심, 개발자 도구 특화 |
| **LangChain** | Deep Agents | 오픈소스 프레임워크, 계획+서브에이전트+파일시스템 |
| **Abacus AI** | Deep Agent | 상용 자율형 에이전트, 멀티모달 통합 |

주목할 점은 OpenAI와 Anthropic이 공동으로 **"Agentic AI Foundation"**을 설립한 것이다. 이는 경쟁과 협력이 공존하는 에이전틱 AI 생태계의 복잡한 역학을 보여준다.

다만 **현실적 제약**을 인식해야 한다. 현재 최고 수준의 에이전트도 "beta" 라벨이 붙어 있으며, 에이전트가 혼란에 빠지거나 예상치 못한 상황에 직면할 때를 대비한 human-in-the-loop이 여전히 필수적이다.

---

## 7. 미래 전망과 전략적 시사점

### 7.1 2026년 에이전틱 AI 7대 트렌드

Forrester와 Gartner 모두 2026년을 **멀티에이전트 시스템의 획기적인 해**로 전망한다([Machine Learning Mastery](https://machinelearningmastery.com/7-agentic-ai-trends-to-watch-in-2026/)).

1. **멀티에이전트 시스템 본격화**: 전문화된 에이전트가 중앙 조율 아래 협업
2. **거버넌스 프레임워크 성숙**: 컴플라이언스 부담이 아닌 활성화 요소로 전환
3. **상호운용성 표준화**: 공유 컨텍스트, 표준화된 통신, 크로스 플랫폼 조율으로 벤더 종속 회피
4. **로우코드/노코드 민주화**: 비즈니스 사용자도 에이전트를 설계하고 배포 가능
5. **실험에서 프로덕션으로 전환**: 아키텍처, 거버넌스, 오케스트레이션 역량을 갖추고 프로덕션 환경에 배포
6. **산업별 특화**: 금융, 헬스케어, 이커머스 등 산업 도메인에 최적화된 에이전트 등장
7. **안전성 프레임워크 확립**: 에이전트 행동의 예측 가능성과 통제 가능성을 보장하는 표준 정립

### 7.2 주요 리스크

- **프로젝트 실패율**: 2027년까지 에이전트 프로젝트의 **40% 이상이 실패**할 것으로 예상
- **보안 우려**: 에이전트에 대한 과도한 권한 부여, 에이전트 간 신뢰 체인 취약성
- **비용-성능 트레이드오프**: 에이전틱 시스템은 지연 시간과 비용을 성능과 교환하므로, ROI를 사전에 면밀히 분석해야 함

### 7.3 DeepAgent의 전략적 가치

DeepAgent가 보여주는 두 가지 혁신 -- **도구 확장성**(16,000+ API를 on-demand 발견)과 **메모리 메커니즘**(3축 brain-inspired 메모리 폴딩) -- 은 차세대 에이전트 아키텍처의 핵심 경쟁력이 될 것이다. 특히 openJiuwen-DeepAgent가 GAIA에서 인간 수준에 도달한 것은 **"모델 크기가 아닌 에이전트 아키텍처의 깊이가 성능을 결정한다"**는 중요한 시사점을 제공한다.

---

## 종합 의견 및 행동 제안

### 핵심 요약

DeepAgent 생태계는 학술 연구(RUC-NLPIR), 상용 제품(Abacus AI), 오픈소스 프레임워크(LangChain) 세 축에서 동시에 발전하고 있으며, 각각이 에이전틱 AI의 서로 다른 측면을 해결하고 있다. GAIA 벤치마크에서 인간 수준에 근접한 성과는 에이전트 기술이 실질적인 전환점에 도달했음을 시사한다.

### 행동 제안

| 우선순위 | 행동 항목 | 기대 효과 | 시기 |
|---------|----------|----------|------|
| 1 | LangChain Deep Agents 프레임워크 내부 POC 진행 | 자사 에이전트 시스템 고도화 기반 마련 | 즉시 (2주) |
| 2 | DeepAgent Memory Folding 아키텍처 기술 검토 | 장기 추론 능력 향상을 위한 참조 모델 확보 | 단기 (1개월) |
| 3 | Abacus AI Deep Agent 시범 도입 평가 | 반복적 업무 자동화 가능성 검증 | 단기 (1개월) |
| 4 | 에이전트 거버넌스 프레임워크 사전 설계 | 프로덕션 배포 시 안전성과 통제 가능성 확보 | 중기 (3개월) |

---

## Q&A 준비 사항

**Q1: DeepAgent를 당장 우리 시스템에 적용할 수 있는가?**
A: RUC-NLPIR DeepAgent는 MIT 오픈소스이나 Qwen 모델 기반이라 기존 인프라와의 통합이 필요하다. LangChain Deep Agents는 범용 프레임워크로 즉시 POC가 가능하다. Abacus AI는 월 $10으로 즉시 시작 가능하나 하루 2태스크 제한이 있다.

**Q2: 에이전트 도입 시 가장 큰 리스크는 무엇인가?**
A: 보안(과도한 권한 부여)과 비용-성능 트레이드오프가 가장 큰 리스크다. Gartner는 2027년까지 에이전트 프로젝트의 40%+가 실패할 것으로 예측하므로, 점진적 도입과 거버넌스 선행 설계가 필수적이다.

**Q3: 모델 크기와 에이전트 성능의 관계는?**
A: openJiuwen-DeepAgent 사례가 보여주듯, 모델 크기보다 에이전트 아키텍처의 깊이(메모리 메커니즘, 도구 오케스트레이션, 자기 진화 엔진)가 실질적 성능을 결정한다. 32B 파라미터 모델로도 GAIA에서 인간 수준에 근접하는 성과를 달성할 수 있다.

---

## 출처

1. [DeepAgent: A General Reasoning Agent with Scalable Toolsets - arXiv](https://arxiv.org/abs/2510.21618)
2. [DeepAgent Full Paper - arXiv HTML](https://arxiv.org/html/2510.21618v3)
3. [RUC-NLPIR/DeepAgent - GitHub](https://github.com/RUC-NLPIR/DeepAgent)
4. [DeepAgent and DeepSearch Top the Charts: openJiuwen - 36kr](https://eu.36kr.com/en/p/3679871003832198)
5. [Abacus AI Deep Agent](https://deepagent.abacus.ai/)
6. [Deep Agents - LangChain Blog](https://blog.langchain.com/deep-agents/)
7. [Deep Agents - Prompt Engineering Guide](https://www.promptingguide.ai/agents/deep-agents)
8. [Building Effective Agents - Anthropic](https://www.anthropic.com/research/building-effective-agents)
9. [Gartner: 40% of Enterprise Apps Will Feature AI Agents by 2026](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025)
10. [Google vs OpenAI vs Anthropic: Agentic AI Arms Race - MarkTechPost](https://www.marktechpost.com/2025/10/25/google-vs-openai-vs-anthropic-the-agentic-ai-arms-race-breakdown/)
11. [DeepAgent Paper - Hugging Face Papers](https://huggingface.co/papers/2510.21618)
12. [7 Agentic AI Trends to Watch in 2026 - Machine Learning Mastery](https://machinelearningmastery.com/7-agentic-ai-trends-to-watch-in-2026/)

<!-- nav-start -->
---

← [이전 2026-03-27](<20260327-AI-심층분석-multi-agent-framework>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-03-31](<20260331-AI-심층분석-openclaw-soulmd-self-correction-agent-framework-비교>) →
<!-- nav-end -->
