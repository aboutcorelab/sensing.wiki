# Agent Framework 차별화 -- 논문 분석 리포트

> 작성일: 2026-04-03 | 작성: 어바웃코어랩 AI 리서치팀 | 분석 대상: arXiv 최신 논문 20편 (2026.02~04) 중 심층 분석 15편

---

## 1. Executive Summary (경영진 요약)

> **리포트 목적**: 멀티에이전트 프레임워크의 아키텍처 차별화 트렌드를 분석하여, 자사 에이전트 시스템 설계 방향에 대한 전략적 판단 근거를 제공한다.

**[SCR 프레이밍]**
- **상황(S)**: 2026년 현재 LangGraph(월간 검색 27,100건), CrewAI(14,800건), AutoGen/AG2, OpenAI Agents SDK, Google ADK 등 주요 프레임워크가 난립하며, 에이전트 스택이 "model - runtime - harness - agent" 4계층으로 표준화되는 과도기에 있다. MCP(Model Context Protocol)와 A2A(Agent-to-Agent) 프로토콜이 신규 표준으로 부상 중이다.
- **문제(C)**: LLM 모델 성능이 수렴(epsilon ~ 0.03-0.05)하면서 **오케스트레이션 토폴로지(구조)의 선택**이 최종 성과에 모델 선택보다 더 큰 영향을 미친다는 연구 결과가 축적되고 있다. "어떤 프레임워크를 쓸 것인가"가 아니라 **"어떤 오케스트레이션 패턴을 적용할 것인가"**가 핵심 의사결정 포인트로 전환되었다. 또한 정적 구성의 한계가 드러나면서 자기진화형(Self-Evolving) 접근이 급부상하고 있다.
- **해결(R)**: 최근 30일간 arXiv에 발표된 15편의 핵심 논문을 분석한 결과, Agent Framework 차별화의 **5대 축**을 도출했다: (1) 계층적 조직 구조, (2) 자기진화형 오케스트레이션, (3) 검증 기반 루프, (4) 비용-품질 최적화, (5) 거버넌스/안전성 제도화.

**핵심 포인트 (5가지)**:

1. **구조가 모델보다 중요하다**: OrgAgent의 기업 조직 모델(거버넌스/실행/컴플라이언스 3계층)은 flat 구조 대비 **102.73% 성능 향상 + 74.52% 토큰 절감**을 동시 달성했다. 금융 문서 벤치마크에서도 Hierarchical 패턴이 F1 0.921을 1.4x 비용으로 달성하여 최적 파레토 위치를 점유했다. ([arXiv:2604.01020](https://arxiv.org/abs/2604.01020), [arXiv:2603.22651](https://arxiv.org/abs/2603.22651))

2. **자기진화가 차세대 차별화 핵심이다**: HERA는 오케스트레이션 토폴로지와 에이전트 프롬프트를 동시에 진화시켜 **38.69% 평균 향상**을, Memento-Skills는 에이전트가 에이전트를 설계하여 **116.2% 정확도 향상**을 달성했다. 정적 프레임워크의 시대가 저물고 있다. ([arXiv:2604.00901](https://arxiv.org/abs/2604.00901), [arXiv:2603.18743](https://arxiv.org/abs/2603.18743))

3. **비용 최적화가 프로덕션의 관문이다**: DOVA의 숙의 우선 오케스트레이션은 **40-60% 추론 비용 절감**을, AgentRM의 OS 영감 리소스 관리는 **86% P95 지연 감소 + 168% 처리량 증가**를 달성했다. ([arXiv:2603.13327](https://arxiv.org/abs/2603.13327), [arXiv:2603.13110](https://arxiv.org/abs/2603.13110))

4. **검증 루프가 품질의 마지막 방어선이다**: VMAO의 Plan-Execute-Verify-Replan 프레임워크는 답변 완전성을 **3.1에서 4.2로**(5점 만점) 향상시켰다. ICLR 2026 Workshop 채택. ([arXiv:2603.11445](https://arxiv.org/abs/2603.11445))

5. **에이전트 안전성이 규제 이슈로 부상한다**: 기존 에이전트 시스템의 Logic Monopoly 구조에서 **84.3% 공격 성공률, 31.4% 기만적 행동**이 관찰되었다. 도구 상호작용 경로의 57.07%에서 개인정보 과다 노출 리스크가 발견되었다. ([arXiv:2603.25100](https://arxiv.org/abs/2603.25100), [arXiv:2603.07557](https://arxiv.org/abs/2603.07557))

---

## 2. 주요 관심 이슈 (Key Concerns)

### 이슈 1: 토폴로지 선택이 모델 선택보다 성과에 더 큰 영향을 미친다

LLM 모델 성능이 수렴하는 시대에, 동일 모델을 사용하더라도 에이전트 간 협업 구조(토폴로지)에 따라 성능 차이가 **최대 102% 이상** 발생한다. AdaptOrch([arXiv:2602.16873](https://arxiv.org/abs/2602.16873))는 토폴로지 분산이 모델 선택 분산보다 Omega(1/epsilon^2) 배 크다는 이론적 근거를 제시했다. 금융 벤치마크([arXiv:2603.22651](https://arxiv.org/abs/2603.22651))에서 Reflexive(F1 0.943, 2.3x 비용) vs Hierarchical(F1 0.921, 1.4x 비용)의 파레토 프론티어가 확인되었다.

**판단 기준**: 태스크의 병렬 폭(parallel width), 임계 경로 깊이(critical path depth), 결합 밀도(coupling density)를 기준으로 토폴로지를 선택해야 한다. 현재 시스템이 고정 토폴로지를 사용 중이라면, 즉시 감사(audit)하여 비용-성능 병목을 식별해야 한다.

### 이슈 2: 자기진화 메커니즘이 프레임워크의 지속 가능성을 좌우한다

정적 에이전트 구성은 새로운 태스크 유형에 취약하다. HERA, Mimosa, Memento-Skills 등 최신 연구는 경험 축적과 피드백 루프를 통해 오케스트레이션 자체를 진화시키는 방향으로 수렴하고 있다. 특히 Memento-Skills의 "에이전트가 에이전트를 설계" 패러다임은 스킬을 마크다운 파일로 저장하여 재사용하는 실용적 접근을 보여주었다.

**변곡점**: MCP 표준의 확산이 동적 도구 발견을 용이하게 만들어 자기진화 프레임워크의 실현 가능성을 높이고 있다. Mimosa가 MCP를 활용한 최초 학술 사례이다.

### 이슈 3: 프로덕션 배포의 핵심 관문은 리소스 관리와 비용 제어이다

AgentRM이 6개 주요 프레임워크의 40,000개 이상 GitHub 이슈를 분석한 결과, (1) 스케줄링 실패로 인한 시스템 무응답과 (2) 컨텍스트 퇴화로 인한 에이전트 "기억상실"이 프로덕션 배포의 2대 장벽이었다. OS 원리 기반 미들웨어로 **P95 지연 86% 감소, 좀비 에이전트 완전 제거(29개 -> 0개), 처리량 168% 증가**를 달성했다.

---

## 3. 연구 배경: 왜 지금 Agent Framework 차별화인가

### 3-1. 프레임워크 생태계 현황

| 프레임워크 | 핵심 접근 | 월간 검색 | 특징 |
|-----------|----------|----------|------|
| **LangGraph** | 방향 그래프 + 조건부 에지 | 27,100 | LangSmith 관측성, 체크포인팅, 프로덕션 준비도 최고 |
| **CrewAI** | 역할 기반 크루 + 프로세스 타입 | 14,800 | 20줄로 시작, 최저 진입장벽, A2A 지원 |
| **AutoGen/AG2** | 이벤트 기반 GroupChat + 셀렉터 | - | v0.4 이벤트 드리븐 재설계, async-first |
| **OpenAI Agents SDK** | 에이전트 간 핸드오프 | - | OpenAI 모델 전용 |
| **Anthropic Agent SDK** | 도구 사용 우선 | - | Claude 네이티브, 최소 루프 |
| **Google ADK** | 계층적 에이전트 트리 | - | Gemini 2M 토큰 컨텍스트 |
| **OpenClaw** | 오케스트레이션 레이어 | - | MCP + A2A 네이티브 지원 |

이 프레임워크들은 "model - runtime - harness - agent" 4계층 스택으로 수렴 중이며, 이는 웹 개발의 LAMP 스택에 비견되는 표준화 과정이다.

### 3-2. 학술 연구의 초점 변화

2025년까지의 연구가 "에이전트에게 어떤 도구를 줄 것인가"(tool-use)에 집중했다면, 2026년 연구는 **"에이전트를 어떻게 조직할 것인가"**(orchestration architecture)로 초점이 이동했다. 근거는 다음과 같다:

- **토폴로지 > 모델**: 동일 LLM에서 오케스트레이션 패턴 변경만으로 9.8~102.73%의 성능 차이 발생
- **정적 한계**: 고정 에이전트 구성은 태스크 분포 변화에 취약하여 최대 38.69%의 성능 저하 초래
- **비용 폭발**: 무분별한 멀티에이전트 확장은 토큰 소비를 2.3배까지 증가시킴
- **안전성 위험**: Logic Monopoly 구조에서 84.3%의 공격 성공률이 관찰됨

---

## 4. 핵심 논문 분석

### 4-1. 주요 논문 상세 분석 (10편)

---

#### [1] OrgAgent: 기업 조직 모델을 적용한 계층적 멀티에이전트 프레임워크

| 항목 | 내용 |
|------|------|
| **논문** | OrgAgent: Organize Your Multi-Agent System like a Company |
| **저자** | Yiru Wang, Xinyue Shen, Yaohui Han, Michael Backes, Pin-Yu Chen, Tsung-Yi Ho |
| **발표일** | 2026-04-01 |
| **링크** | [arXiv abs](https://arxiv.org/abs/2604.01020) / [PDF](https://arxiv.org/pdf/2604.01020) |
| **카테고리** | cs.MA, cs.AI |

**1) 연구 배경 및 동기**: 기존 멀티에이전트 시스템의 flat 구조는 에이전트 수가 증가할수록 조정 실패(coordination failure)와 토큰 낭비가 심화된다. 현실 세계의 기업이 거버넌스, 실행, 컴플라이언스 계층으로 분리하여 효율성을 달성하는 것에 착안했다. 선행 연구로는 MetaGPT의 소프트웨어 개발 프로세스 적용, ChatDev의 채팅 기반 협업 등이 있으나, 이들은 조직 이론의 체계적 적용이 아닌 역할 레이블링 수준에 머물렀다.

**2) 핵심 기여**: (a) 기업 조직론(corporate governance theory)을 멀티에이전트 아키텍처에 체계적으로 적용한 최초 사례, (b) 계층적 역할 분리가 성능과 비용 양측에서 이점을 입증, (c) 다양한 LLM 백본에서 일관된 효과 검증

**3) 방법론 상세**:
- **Governance 계층**: 전략 수립, 자원 배분, 에이전트 역할 할당. CEO/Board of Directors 역할
- **Execution 계층**: 실제 태스크 수행, 피어 리뷰, 품질 자체 평가. 부서장/실무자 역할
- **Compliance 계층**: 최종 출력 검증, 정책 준수 확인, 품질 게이트. 감사부서 역할
- 기존 방법 대비 차이: MetaGPT는 소프트웨어 개발 프로세스만 모사하는 반면, OrgAgent는 범용 태스크에 적용 가능한 조직 원리를 추상화

**4) 실험 설계 및 결과**:

| 벤치마크 | 비교 대상 | 메트릭 | OrgAgent | Flat MAS |
|---------|----------|--------|----------|---------|
| SQuAD 2.0 | GPT-OSS-120B | 성능 향상률 | **+102.73%** | baseline |
| SQuAD 2.0 | GPT-OSS-120B | 토큰 사용량 | **-74.52%** | baseline |

계층 구조가 가장 효과적인 경우: (a) 안정적 스킬 할당이 필요한 태스크, (b) 정보 흐름의 통제가 중요한 태스크, (c) 다단계 검증이 필요한 태스크

**5) 장점**: 직관적 조직 모델 차용으로 CEO/CTO 레벨의 즉각적 이해 가능. 성능-비용 동시 개선. 다양한 LLM 백본에서 일관된 효과.

**6) 한계 (심각도: 중)**: 추론 중심 태스크에서만 검증되었다. 창의적/생성형 태스크에서의 효과는 미확인. 조직 구조 설계에 도메인 전문 지식이 필요하다.

**7) 실무 적용 시나리오**: 기업 내부 문서 처리 에이전트 시스템 설계 시, 기획팀(Governance) - 실행팀(Execution) - QA팀(Compliance)으로 에이전트를 조직한다. 규제 산업(금융, 의료)에서 컴플라이언스 계층이 규제 준수를 자동 검증하는 구조로 활용 가능하다.

---

#### [2] HERA: 진화하는 오케스트레이션과 에이전트 프롬프트

| 항목 | 내용 |
|------|------|
| **논문** | Experience as a Compass: Multi-agent RAG with Evolving Orchestration and Agent Prompts |
| **저자** | Sha Li, Naren Ramakrishnan |
| **발표일** | 2026-04-01 |
| **링크** | [arXiv abs](https://arxiv.org/abs/2604.00901) / [PDF](https://arxiv.org/pdf/2604.00901) |
| **카테고리** | cs.AI |

**1) 연구 배경 및 동기**: 기존 멀티에이전트 RAG 시스템은 정적 에이전트 행동과 고정 오케스트레이션에 의존하여, 다양한 multi-hop 쿼리에서 취약한 성능을 보인다. 선행 연구(RARE, IRCoT 등)가 정적 파이프라인의 한계를 인식했으나, 오케스트레이션과 에이전트 행동을 동시에 최적화하는 접근은 부재했다.

> **[Figure] HERA 프레임워크 아키텍처 -- Global Level에서 토폴로지를 진화시키고, Local Level에서 에이전트 프롬프트를 진화시키는 계층적 구조**
> ![HERA Framework Architecture](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260403/20260403_paper_hera_overview.png)
> *출처: [arXiv:2604.00901](https://arxiv.org/abs/2604.00901) Figure 1*


**2) 핵심 기여**: (a) 오케스트레이션 토폴로지와 에이전트 프롬프트의 **동시 진화** 메커니즘, (b) sparse exploration이 compact, high-utility network를 자기조직화하는 현상 발견, (c) 6개 벤치마크에서 포괄적 검증

**3) 방법론 상세**:
- **Global Level (토폴로지 진화)**: 보상 기반 샘플링으로 쿼리별 최적 에이전트 토폴로지를 탐색. 어떤 에이전트가 어떤 순서로 협업할지를 과거 경험에서 학습
- **Local Level (프롬프트 진화)**: Role-Aware Prompt Evolution으로 각 에이전트의 역할별 행동을 이중축(운영 원칙/행동 원칙)으로 적응
- **경험 축적**: 성공/실패 사례를 구조화하여 향후 의사결정에 활용

**4) 실험 설계 및 결과**:

| 벤치마크 유형 | 벤치마크 수 | 평균 향상률 | 핵심 발견 |
|-------------|-----------|-----------|----------|
| 지식 집약형 | 6개 | **+38.69%** | sparse exploration -> compact network |
| 토큰 효율성 | - | 유지/개선 | 진화가 토큰 소비를 증가시키지 않음 |

**5) 장점**: 정적 시스템의 근본적 한계를 해결. 토폴로지 자기조직화 메커니즘을 발견. 토큰 효율성 유지.

**6) 한계 (심각도: 중)**: 진화 과정의 초기 수렴 시간이 소요되며(cold-start), 하이퍼파라미터 튜닝이 복잡하다.

**7) 실무 적용 시나리오**: 기업 RAG 시스템에서 다양한 질문 유형에 따라 자동으로 최적 에이전트 구성을 학습하는 적응형 검색 파이프라인. 고객 서비스 봇, 내부 지식 관리 시스템에 적합하다.

---

#### [3] AgentRM: OS 영감의 LLM 에이전트 리소스 매니저

| 항목 | 내용 |
|------|------|
| **논문** | AgentRM: An OS-Inspired Resource Manager for LLM Agent Systems |
| **저자** | Jianshu She |
| **발표일** | 2026-03-13 |
| **링크** | [arXiv abs](https://arxiv.org/abs/2603.13110) / [PDF](https://arxiv.org/pdf/2603.13110) / [HTML](https://arxiv.org/html/2603.13110) |
| **카테고리** | cs.OS |


> **[Figure] AgentRM의 MLFQ 스케줄러가 기존 시스템 대비 P95 지연시간을 86% 감소시킨 비교 차트**
> ![AgentRM P95 Latency Comparison](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260403/20260403_paper_agentRM_p95.png)
> *출처: [arXiv:2603.13110](https://arxiv.org/abs/2603.13110) Figure 2*

**1) 연구 배경 및 동기**: 6개 주요 에이전트 프레임워크(OpenClaw, AutoGen, CrewAI, LangGraph, Codex, Claude Code)의 **40,000개 이상 GitHub 이슈**를 분석하여 두 가지 핵심 문제를 식별: (a) 스케줄링 실패(blocking, zombie processes, rate limit cascades)로 인한 시스템 무응답, (b) 컨텍스트 퇴화(unbounded memory growth, poor retention)로 인한 에이전트 "기억상실". 선행 연구로 AIOS(LLM Agent Operating System)가 에이전트 OS 개념을 제안했으나, 실제 프로덕션 문제에 대한 체계적 분석과 미들웨어 수준 솔루션은 부재했다.

**2) 핵심 기여**: (a) 6개 프레임워크의 이슈 실증 분석, (b) OS 원리(MLFQ, 수명주기 관리)의 에이전트 적용, (c) 기존 프레임워크에 삽입 가능한 미들웨어 설계

**3) 방법론 상세**:
- **Agent Scheduler (AgentRM-MLFQ)**: 운영체제의 Multi-Level Feedback Queue 원리를 에이전트 스케줄링에 적용. 좀비 프로세스 회수(zombie reaping), 레이트 리밋 인식 입장 제어(admission control) 포함
- **Context Lifecycle Manager (AgentRM-CLM)**: 3계층 저장소 계층(hot/warm/cold)과 적응적 압축(compaction)으로 컨텍스트 수명주기 관리. 히버네이션 메커니즘으로 장기 미사용 컨텍스트 보존

**4) 실험 설계 및 결과**:

| 메트릭 | 기존 시스템 | AgentRM | 변화 |
|--------|-----------|---------|------|
| P95 지연시간 | baseline | **-86%** | 6배 이상 개선 |
| 레인 낭비 | baseline | **-96%** | 거의 제거 |
| 처리량 | baseline | **+168%** | 2.7배 증가 |
| 좀비 에이전트 | 29개 | **0개** | 완전 제거 |
| 핵심 정보 보존율 | 65.1% | **100%** | 완전 보존 |
| 품질 점수 | 87% | **95%** | +8%p |

**5) 장점**: 실증적 문제 분석(40,000+ 이슈)에 기반한 현실적 솔루션. OS 분야의 수십 년간 검증된 원리를 에이전트에 적용한 크로스 도메인 혁신. 기존 프레임워크에 미들웨어로 삽입 가능.

**6) 한계 (심각도: 하)**: 미들웨어 수준의 솔루션으로 프레임워크 자체를 교체하지 않으며, 기존 시스템에 통합하는 추가 엔지니어링이 필요하다.

**7) 실무 적용 시나리오**: 프로덕션 에이전트 시스템에 즉시 적용 가능한 리소스 관리 미들웨어. 특히 다수 에이전트가 동시 실행되는 환경(고객 서비스, 문서 처리 파이프라인)에서 안정성과 성능을 대폭 개선한다.

---

#### [4] Memento-Skills: 에이전트가 에이전트를 설계한다

| 항목 | 내용 |
|------|------|
| **논문** | Memento-Skills: Let Agents Design Agents |
| **저자** | Huichi Zhou, Siyuan Guo, Anjie Liu 외 14명 |
| **발표일** | 2026-03-19 |
| **링크** | [arXiv abs](https://arxiv.org/abs/2603.18743) / [PDF](https://arxiv.org/pdf/2603.18743) |
| **카테고리** | cs.AI, cs.CL, cs.LG |

**1) 연구 배경 및 동기**: 범용 에이전트는 새로운 태스크에 직면할 때마다 전문가의 수동 설계가 필요하다. "에이전트가 스스로 태스크 특화 에이전트를 구축"하는 자동화 접근이 필요하다. 선행 연구인 Voyager, GITM 등은 게임 도메인에 국한되었으며, 범용 태스크에서의 스킬 축적은 미해결이었다.

**2) 핵심 기여**: (a) Agent-designing-agent 패러다임 제시, (b) Read-Write Reflective Learning 메커니즘, (c) 마크다운 기반 스킬 라이브러리로 투명성과 재사용성 확보

**3) 방법론 상세**:
- **Read-Write Reflective Learning**: 태스크 실행 후 성공/실패를 반성(reflect)하여 스킬을 생성/갱신
- **Stateful Prompts**: 태스크 실행 중 상태를 유지하는 구조화된 프롬프트
- **Skill Library**: 재사용 가능한 스킬을 마크다운 파일로 축적. 스킬에는 (조건, 절차, 예외 처리)가 포함
- LLM 파라미터를 수정하지 않고 외부 스킬과 프롬프트 진화만으로 적응

**4) 실험 설계 및 결과**:

| 메트릭 | 기존 에이전트 대비 | 비고 |
|--------|-----------------|------|
| 전체 정확도 향상 (벤치마크 A) | **+26.2%** | 상대적 향상 |
| 전체 정확도 향상 (벤치마크 B) | **+116.2%** | 상대적 향상 |

**5) 장점**: 모델 재학습 없이 지속적 개선. 마크다운 기반 스킬은 사람이 직접 읽고 수정 가능. 투명성과 디버깅 용이성.

**6) 한계 (심각도: 중)**: 스킬 라이브러리가 커질수록 검색과 선택의 복잡도가 증가한다. 스킬 간 충돌 해결 메커니즘이 미성숙하다.

**7) 실무 적용 시나리오**: 다양한 업무를 처리하는 범용 엔터프라이즈 에이전트. 자사의 AI 센싱 시스템처럼 반복 실행되는 파이프라인에서 매 실행의 경험을 스킬로 축적하여 점진적으로 품질을 향상시키는 전략에 적합하다.

---

#### [5] 금융 문서 처리를 위한 오케스트레이션 아키텍처 벤치마크

| 항목 | 내용 |
|------|------|
| **논문** | Benchmarking Multi-Agent LLM Architectures for Financial Document Processing |
| **저자** | Siddhant Kulkarni, Yukta Kulkarni |
| **발표일** | 2026-03-24 |
| **링크** | [arXiv abs](https://arxiv.org/abs/2603.22651) / [PDF](https://arxiv.org/pdf/2603.22651) |
| **카테고리** | cs.AI, cs.CL, cs.LG |

**1) 연구 배경 및 동기**: 금융 문서 처리에서 어떤 오케스트레이션 아키텍처가 최적인지에 대한 체계적 비교가 부재했다. 규제 산업에서는 비용-정확도 트레이드오프가 직접적 비즈니스 영향을 미친다.

**2) 핵심 기여**: (a) 4가지 오케스트레이션 패턴의 대규모 실증 비교, (b) 비용-정확도 파레토 프론티어 분석, (c) 1K~100K 일일 처리량별 스케일링 가이드라인

**3) 방법론 상세**: Sequential pipeline, Parallel fan-out+merge, Hierarchical supervisor-worker, Reflexive self-correcting loop의 4가지 아키텍처를 10,000건 SEC 신고서(10-K, 10-Q, 8-K)에서 5개 LLM으로 평가. 25개 추출 필드 유형에 걸쳐 5개 성능 차원 측정.

**4) 실험 설계 및 결과**:

| 패턴 | Field-level F1 | 비용 배수 | 파레토 위치 |
|------|---------------|----------|-----------|
| Sequential | 기준선 | 1.0x | 하위 |
| Parallel (fan-out+merge) | 중간 | ~1.2x | 중간 |
| **Hierarchical** | **0.921** | **1.4x** | **파레토 최적** |
| Reflexive (self-correcting) | **0.943** | **2.3x** | 최고 정확도 |
| Hybrid | 89% 정확도 회복 | 1.15x | 비용 효율적 타협 |

프로덕션 스케일 분석: 1K~100K 문서/일에서 "비자명한 처리량-정확도 저하 곡선"이 관찰되어, 스케일업 시 선형적 성능 유지가 어렵다는 점을 확인.

**5) 장점**: 실무 금융 데이터 기반 대규모 벤치마크. 비용-정확도 파레토 분석이 의사결정에 직결. 프로덕션 스케일링 가이드라인 제공.

**6) 한계 (심각도: 중)**: 금융 도메인 특화 결과의 타 도메인 일반화에는 추가 검증 필요.

**7) 실무 적용 시나리오**: 금융 서비스 기업의 문서 처리 아키텍처 선택 가이드. 비용 민감 환경에서는 Hierarchical(F1 0.921, 1.4x), 정확도 최우선 환경에서는 Reflexive(F1 0.943, 2.3x) 선택.

---

#### [6] Mimosa: 과학 연구를 위한 자기진화형 멀티에이전트 시스템

| 항목 | 내용 |
|------|------|
| **논문** | Mimosa Framework: Toward Evolving Multi-Agent Systems for Scientific Research |
| **저자** | Martin Legrand, Tao Jiang, Matthieu Feraud, Benjamin Navet 외 |
| **발표일** | 2026-03-30 |
| **링크** | [arXiv abs](https://arxiv.org/abs/2603.28986) / [PDF](https://arxiv.org/pdf/2603.28986) |
| **카테고리** | cs.AI, cs.LG, cs.MA |

**1) 연구 배경 및 동기**: 과학 연구 자동화에서 태스크별 워크플로우를 수동 설계해야 하는 한계 극복.

**2) 핵심 기여**: (a) MCP(Model Context Protocol) 기반 동적 도구 발견의 학술적 최초 사례, (b) 메타 오케스트레이터의 워크플로우 자동 합성, (c) 오픈소스(CC-BY-4.0) 제공

**3) 방법론 상세**: MCP 기반 런타임 도구 탐색 -> 메타 오케스트레이터의 토폴로지 생성 -> 코드 생성 에이전트의 도구 호출 -> LLM 판사의 실행 평가 -> 피드백 루프 반복. 48페이지, 4 figures, 1 table.

**4) 실험 결과**: ScienceAgentBench에서 DeepSeek-V3.2 기준 **43.1% 성공률**. "모델별 multi-agent 분해 반응이 이질적"이라는 중요한 관찰 보고.

**5) 장점**: MCP 활용 최초 사례. 감사 추적 가능한 워크플로우 아카이빙. 오픈소스.

**6) 한계 (심각도: 중-상)**: 모델에 따라 멀티에이전트 분해 반응이 크게 달라 일반화가 어렵다.

**7) 실무 적용 시나리오**: R&D 부서의 실험 자동화, 데이터 분석 파이프라인 자동 구성.

---

#### [7] DOVA: 숙의 우선 멀티에이전트 오케스트레이션

| 항목 | 내용 |
|------|------|
| **논문** | DOVA: Deliberation-First Multi-Agent Orchestration for Autonomous Research Automation |
| **저자** | Aaron Shen, Alfred Shen |
| **발표일** | 2026-03-04 |
| **링크** | [arXiv abs](https://arxiv.org/abs/2603.13327) / [PDF](https://arxiv.org/pdf/2603.13327) |
| **카테고리** | cs.AI |

**1) 연구 배경 및 동기**: 기존 에이전트의 반사적(reactive) 도구 호출 패턴은 불필요한 연산을 초래한다.

**2) 핵심 기여**: (a) Deliberation-First 패러다임, (b) 6단계 토큰 예산 할당 체계, (c) 7가지 아키텍처 구성 ablation study

**3) 방법론 상세**:
- **Deliberation-First**: 도구 호출 전 명시적 메타 추론 수행. "무엇을 할지"를 먼저 결정
- **Hybrid Collaborative Reasoning**: 앙상블 다양성 + 투명 블랙보드 + 반복 정제 3단계
- **6단계 토큰 예산**: Level 1(최소) ~ Level 6(심층). 태스크 복잡도에 따라 자동 할당

**4) 실험 결과**: 단순 태스크 **40-60% 추론 비용 절감**. 복잡 태스크에서는 심층 추론 품질 유지. 7가지 ablation에서 답변 신뢰도, 소스 커버리지, 토큰 효율성 모두 개선.

**5) 장점**: 비용-품질 동적 균형. 사용자 모델 기반 개인화.

**6) 한계 (심각도: 중)**: 복잡 태스크에서 숙의 단계 자체의 오버헤드. 사용자 모델 구축 초기 비용.

**7) 실무 적용 시나리오**: 연구 자동화, 지식 워커 보조. 비용 민감 환경에서 특히 유용.

---

#### [8] ClinicalAgents: MCTS 기반 동적 오케스트레이션

| 항목 | 내용 |
|------|------|
| **논문** | ClinicalAgents: Multi-Agent Orchestration for Clinical Decision Making with Dual-Memory |
| **저자** | Zhuohan Ge, Haoyang Li, Yubo Wang, Nicole Hu, Chen Jason Zhang, Qing Li |
| **발표일** | 2026-03-27 |
| **링크** | [arXiv abs](https://arxiv.org/abs/2603.26182) / [PDF](https://arxiv.org/pdf/2603.26182) |
| **카테고리** | cs.CL |

**1) 연구 배경 및 동기**: 임상 의사결정에서 선형적 진단 경로는 복잡한 증상 조합을 놓칠 수 있다. 전문 임상의의 인지 과정(가설 생성-증거 검증-백트래킹)을 모사하는 동적 오케스트레이션 필요.

**2) 핵심 기여**: (a) Monte Carlo Tree Search를 에이전트 오케스트레이션에 적용, (b) Working Memory + Experience Memory 이중 메모리 아키텍처, (c) 임상 벤치마크 SOTA

**3) 방법론 상세**:
- **MCTS 오케스트레이션**: UCB(Upper Confidence Bound) 기반 탐색-활용 균형. 유망 진단 경로를 선택적으로 심화 탐색
- **Working Memory**: 변경 가능. 환자 현재 상태, 진행 중인 가설 추적
- **Experience Memory**: 정적. 임상 가이드라인, 과거 성공 사례 저장
- 16페이지, 1 figure, 6 tables

**4) 실험 결과**: 임상 의사결정 벤치마크 SOTA. 진단 정확도와 설명 가능성(explainability) 동시 향상.

**5) 장점**: MCTS의 탐색-활용 균형이 의료 진단의 불확실성을 잘 처리. 백트래킹으로 조기 오진 방지.

**6) 한계 (심각도: 중-상)**: MCTS 탐색의 계산 비용이 응급 실시간 응답에는 제약.

**7) 실무 적용 시나리오**: 의료 AI 진단 보조, 복잡한 분류/의사결정이 필요한 전문가 시스템. 법률 분석, 투자 심사 등 다분기 의사결정에도 확장 가능.

---

#### [9] VMAO: 검증 기반 멀티에이전트 오케스트레이션

| 항목 | 내용 |
|------|------|
| **논문** | Verified Multi-Agent Orchestration: A Plan-Execute-Verify-Replan Framework |
| **저자** | Xing Zhang, Yanwei Cui, Guanghui Wang 외 |
| **발표일** | 2026-03-12 (ICLR 2026 Workshop on MALGAI) |
| **링크** | [arXiv abs](https://arxiv.org/abs/2603.11445) / [PDF](https://arxiv.org/pdf/2603.11445) |
| **카테고리** | cs.AI, cs.MA |

**1) 연구 배경 및 동기**: 멀티에이전트 실행의 완전성과 소스 품질을 체계적으로 보장하는 메커니즘 부재.

**2) 핵심 기여**: (a) Plan-Execute-Verify-Replan 4단계 반복 루프, (b) DAG 분해 + 의존성 인식 병렬 실행, (c) 조정 가능한 종료 조건으로 품질-자원 균형

**3) 방법론 상세**: (Plan) 복잡 쿼리를 DAG로 분해 -> (Execute) 의존성 인식 병렬 실행 -> (Verify) LLM 검증기가 완전성/소스 품질/일관성 평가 -> (Replan) 미충족 기준에 적응적 재계획

**4) 실험 결과**: 25개 전문가 작성 시장 조사 쿼리에서:

| 메트릭 | 단일 에이전트 | VMAO | 향상 |
|--------|------------|------|------|
| 답변 완전성 (5점) | 3.1 | **4.2** | +35.5% |
| 소스 품질 (5점) | 2.6 | **4.1** | +57.7% |

**5) 장점**: 검증-재계획 루프가 체계적 품질 향상. ICLR 2026 Workshop 수록.

**6) 한계 (심각도: 중)**: 25건 제한된 평가 규모. 검증기 자체의 환각 가능성.

**7) 실무 적용 시나리오**: 시장 조사, 경쟁 분석, 실사(due diligence), 규제 대응 보고서 등 정확성 필수 비즈니스 리서치.

---

#### [10] SEMA: 실시간 전략 시나리오를 위한 자기진화형 멀티에이전트

| 항목 | 내용 |
|------|------|
| **논문** | Self-Evolving Multi-Agent Framework for Efficient Decision Making in Real-Time Strategy Scenarios |
| **저자** | Li Ma, Hao Peng, Yiming Wang 외 |
| **발표일** | 2026-03-25 |
| **링크** | [arXiv abs](https://arxiv.org/abs/2603.23875) / [PDF](https://arxiv.org/pdf/2603.23875) |
| **카테고리** | cs.MA |

**1) 연구 배경 및 동기**: LLM의 실시간 전략 게임에서 정확도-속도 트레이드오프.

**2) 핵심 기여**: (a) In-episode + Cross-episode 이중 자기진화 메커니즘, (b) Structural Entropy 기반 관찰 프루닝, (c) Hybrid Knowledge-Memory System

**3) 방법론 상세**:
- **In-episode Assessment**: 에피소드 중 실시간 모델 편향 평가 및 보정
- **Cross-episode Analysis**: 에피소드 간 경험 축적으로 전략 개선
- **Structural Entropy 프루닝**: 불필요한 관찰 정보 제거로 의사결정 속도 향상
- **Hybrid Knowledge-Memory**: 마이크로 궤적 + 매크로 경험 + 계층적 도메인 지식

**4) 실험 결과**: StarCraft II에서 우수 승률 + **평균 의사결정 지연 50%+ 감소**. 17페이지, 6 figures.

**5) 장점**: 실시간 제약 하 자기진화. 관찰 프루닝으로 의사결정 가속.

**6) 한계 (심각도: 중)**: 게임 도메인 특화 평가, 비즈니스 도메인 일반화 추가 검증 필요.

**7) 실무 적용 시나리오**: 실시간 모니터링 에이전트, 트레이딩 봇, 동적 자원 할당 시스템.

---

### 4-2. 추가 주요 논문 요약 (5편)

| 논문 | 핵심 차별화 | 성과 | 링크 |
|------|-----------|------|------|
| **AdaptOrch** | 4가지 정규 토폴로지 동적 라우팅, O(V+E) 알고리즘 | SWE-bench +9.8pp, 토큰 -50% | [arXiv:2602.16873](https://arxiv.org/abs/2602.16873) |
| **From Inference Routing to Agent Orchestration** | 비튜링완전 DSL 컴파일러로 cross-layer 검증. LangGraph/OpenClaw/K8s/MCP/A2A 지원 | 정책 일관성 보장 | [arXiv:2603.27299](https://arxiv.org/abs/2603.27299) |
| **Empirical Comparison of Agent Communication Protocols** | 도구통합/위임/하이브리드 3가지 프로토콜의 최초 체계적 벤치마크 | 5차원 정량 비교 | [arXiv:2603.22823](https://arxiv.org/abs/2603.22823) |
| **AE4E (Social Contract)** | Logic Monopoly 문제 정량화(84.3% 공격 성공), 입법/행정/사법 3권 분립 적용 | 거버넌스 프레임워크 | [arXiv:2603.25100](https://arxiv.org/abs/2603.25100) |
| **AOrchestra** | Agent-as-Tuple(Instruction, Context, Tools, Model) 추상화, 온디맨드 서브에이전트 생성 | GAIA/SWE-Bench +16.28% | [arXiv:2602.03786](https://arxiv.org/abs/2602.03786) |

---

### 4-3. 방법론 비교 매트릭스

| 차별화 축 | 대표 논문 | 핵심 메커니즘 | 최대 성능 향상 | 비용 영향 |
|-----------|----------|-------------|--------------|----------|
| **계층적 조직** | OrgAgent | 거버넌스/실행/컴플라이언스 3계층 | +102.73% | -74.52% 토큰 |
| **자기진화 오케스트레이션** | HERA | 토폴로지 + 프롬프트 동시 진화 | +38.69% | 유지 |
| **자기진화 에이전트** | Memento-Skills | 스킬 라이브러리 자동 구축 | +116.2% | 스킬 검색 비용 |
| **MCP 기반 자동화** | Mimosa | 동적 도구 발견 + 워크플로우 합성 | 43.1% 성공률 | MCP 오버헤드 |
| **MCTS 탐색** | ClinicalAgents | 탐색-활용 균형 + 이중 메모리 | SOTA (도메인 특화) | 탐색 비용 |
| **검증 루프** | VMAO | Plan-Execute-Verify-Replan | 완전성 +35.5% | 검증 비용 |
| **숙의 우선** | DOVA | 메타 추론 후 실행, 6단계 토큰 예산 | 품질 유지 | **-40~60%** |
| **OS 리소스 관리** | AgentRM | MLFQ + 컨텍스트 수명주기 | +168% 처리량 | 미들웨어 비용 |
| **적응적 토폴로지** | AdaptOrch | DAG 속성 기반 4패턴 동적 전환 | +12-23% | -50% 토큰 |
| **비용-품질 파레토** | 금융 벤치마크 | 4패턴 실증 비교 | Hierarchical 최적 | 1.4x 기준 |

### 4-4. 벤치마크 성능 종합

| 논문 | 벤치마크 | 핵심 메트릭 | 수치 | 비교 대상 |
|------|---------|-----------|------|----------|
| OrgAgent | SQuAD 2.0 | 성능 향상률 | **+102.73%** | flat MAS |
| OrgAgent | SQuAD 2.0 | 토큰 절감률 | **-74.52%** | flat MAS |
| HERA | 6개 벤치마크 | 평균 향상률 | **+38.69%** | recent SOTA |
| Memento-Skills | 범용 벤치마크 | 정확도 향상 | **+116.2%** | 기존 에이전트 |
| AdaptOrch | SWE-bench Verified | 절대 향상 | **+9.8pp** | 정적 토폴로지 |
| AdaptOrch | 코딩 태스크 | 토큰 절감 | **-50.6%** | Mixture-of-Agents |
| Mimosa | ScienceAgentBench | 성공률 | **43.1%** | 단일/정적 MAS |
| AgentRM | 6개 프레임워크 | P95 지연 감소 | **-86%** | 기존 스케줄러 |
| AgentRM | 6개 프레임워크 | 처리량 증가 | **+168%** | 기존 스케줄러 |
| DOVA | 연구 자동화 | 추론 비용 절감 | **-40~60%** | 단일 에이전트 |
| SEMA | StarCraft II | 지연 감소 | **-50%+** | 기존 MAS |
| 금융 벤치마크 | 10K SEC filings | Hierarchical F1 | **0.921** (1.4x) | 4가지 패턴 |
| 금융 벤치마크 | 10K SEC filings | Reflexive F1 | **0.943** (2.3x) | 4가지 패턴 |
| VMAO | 시장 조사 쿼리 | 완전성 향상 | **3.1->4.2** (5점) | 단일 에이전트 |
| AOrchestra | GAIA/SWE-Bench | 상대 향상 | **+16.28%** | 기존 에이전트 |

---

## 5. 장단점 종합 분석

### 공통 장점

1. **구조적 차별화의 실효성 입증**: 프레임워크나 모델 교체 없이 오케스트레이션 패턴 변경만으로 대폭적인 성능 향상(최대 102.73%)이 가능하다는 점이 다수 논문에서 재현되었다.
2. **비용-품질 트레이드오프의 정량화**: DOVA(40-60% 비용 절감), 금융 벤치마크(파레토 분석), Utility-Guided(효용 함수) 등이 추상적이었던 비용-품질 관계를 경영진의 의사결정이 가능한 수준으로 정량화했다.
3. **크로스 도메인 혁신의 효과**: OS 원리(AgentRM), 기업 조직론(OrgAgent), 게임 이론/MCTS(ClinicalAgents), 진화론(HERA) 등 타 분야의 검증된 원리를 에이전트에 적용하는 접근이 일관되게 효과적이다.

### 공통 한계

1. **도메인 특화 검증의 일반화 한계** (심각도: 중): 대부분의 논문이 특정 도메인(금융, 의료, 게임, QA)에서만 검증. 범용 태스크 효과는 추가 검증 필요.
2. **벤치마크 표준화 부재** (심각도: 상): 논문 간 서로 다른 벤치마크와 메트릭 사용. 에이전트 통신 프로토콜 벤치마크([arXiv:2603.22823](https://arxiv.org/abs/2603.22823))가 이 갭을 메우기 시작했으나 초기 단계.
3. **시스템 복잡도 증가** (심각도: 중): 계층 구조, 진화 메커니즘, 검증 루프 등 추가 시 디버깅/유지보수 비용 상승.
4. **안전성/거버넌스 미성숙** (심각도: 상): Logic Monopoly(84.3% 공격 성공률)에 대한 인식은 높아졌으나, AE4E의 143페이지 프레임워크처럼 실현 가능성에 의문이 있는 제안이 대부분.

---

## 6. 연구 동향 및 트렌드

### 수렴 방향

**적응적 오케스트레이션 + 검증 루프 + 비용 최적화의 삼위일체 결합**이 주요 수렴 방향이다. HERA의 진화적 토폴로지, VMAO의 검증 루프, DOVA의 숙의/비용 제어가 하나의 통합 프레임워크로 결합되는 것이 자연스러운 다음 단계이다. 금융 벤치마크의 Hybrid 패턴(89% 정확도 회복, 1.15x 비용)이 이러한 결합의 초기 형태이다.

### 분화 방향

프레임워크 복잡성 수준에서 양극화가 진행 중이다:
- **극단적 단순화**: Model Workspace Protocol([arXiv:2603.16021](https://arxiv.org/abs/2603.16021)) - 파일시스템 구조로 오케스트레이션 대체
- **극단적 체계화**: AE4E([arXiv:2603.25100](https://arxiv.org/abs/2603.25100)) - 143페이지의 헌법적 권력 분립 프레임워크

### 5대 신규 트렌드

| # | 트렌드 | 대표 논문 | 산업 영향 |
|---|--------|----------|----------|
| 1 | **에이전트가 에이전트를 설계** | Memento-Skills, AOrchestra | 에이전트 설계 자동화 -> 엔지니어링 비용 절감 |
| 2 | **MCP/A2A 프로토콜 표준화** | Mimosa, DSL 컴파일러 | 프레임워크 간 상호운용성 확보 |
| 3 | **OS 원리의 에이전트 적용** | AgentRM, AIOS | 프로덕션 안정성의 체계적 보장 |
| 4 | **에이전트 경제/거버넌스 제도화** | AE4E, COMPASS | 규제 대응 + 신뢰성 확보 |
| 5 | **실시간 자기진화** | SEMA, MemMA | 배포 후에도 지속적으로 개선되는 에이전트 |

---

## 7. 실무 적용 가이드

### 시나리오별 추천 아키텍처

| 시나리오 | 추천 패턴 | 근거 논문 | 예상 효과 |
|---------|----------|----------|----------|
| **문서 처리 (정확도 우선)** | Reflexive | 금융 벤치마크 | F1 0.943, 비용 2.3x |
| **문서 처리 (비용 효율)** | Hierarchical | 금융 벤치마크, OrgAgent | F1 0.921, 비용 1.4x |
| **복잡한 리서치/분석** | Verification Loop | VMAO | 완전성 +35% |
| **대량 반복 태스크** | MLFQ 스케줄링 | AgentRM | 처리량 +168% |
| **비용 민감 환경** | Deliberation-First | DOVA | 비용 -40~60% |
| **RAG 파이프라인** | Evolutionary | HERA | 성능 +38.69% |
| **전문가 의사결정** | MCTS + Dual Memory | ClinicalAgents | SOTA 정확도 |
| **프로토타이핑/소규모** | Flat 또는 MWP | 파일시스템 접근 | 최소 복잡도 |

### 도입 로드맵

**단기 (1~3개월) -- 즉시 적용 가능**:
- AgentRM의 MLFQ 스케줄링과 컨텍스트 수명주기 관리를 기존 에이전트 시스템에 미들웨어로 통합. **예상 효과: P95 지연 86% 감소, 처리량 168% 증가**
- 금융 벤치마크의 패턴별 비용-정확도 분석을 참고하여 현재 시스템의 오케스트레이션 패턴 감사(audit)
- DOVA의 6단계 토큰 예산 할당을 참고하여 태스크 복잡도별 추론 깊이 차등 적용

**중기 (3~6개월) -- 구조 전환**:
- OrgAgent의 3계층 구조(거버넌스/실행/컴플라이언스)를 프로덕션 에이전트 시스템에 시범 적용
- VMAO의 검증 루프를 품질 중요 워크플로우에 추가
- Memento-Skills의 마크다운 기반 스킬 라이브러리를 자사 에이전트 시스템에 도입

**장기 (6~12개월) -- 자기진화 구현**:
- HERA/Mimosa 방식의 자기진화 메커니즘을 도입하여 오케스트레이션 토폴로지 자동 최적화
- MCP 표준 활용 동적 도구 발견 체계 구축
- 에이전트 거버넌스 프레임워크 수립 (AE4E 권력 분립 원칙 참조)

---

## 8. 리스크 및 고려사항

### 기술적 리스크

| 리스크 | 심각도 | 대응 방안 |
|--------|--------|----------|
| 자기진화 메커니즘의 수렴 불확실성 | 중 | fallback 정적 구성 유지, 진화 범위 제한(max 5회) |
| 검증 루프의 무한 반복 가능성 | 중 | 최대 반복 횟수 + 시간 제한 설정 |
| 에이전트 간 통신 오버헤드 증가 | 중 | 구조적 엔트로피 기반 프루닝(SEMA) 적용 |
| 컨텍스트 윈도우 폭발 | 상 | AgentRM의 3계층 저장소 + 적응적 압축 적용 |
| 적응적 토폴로지의 라우팅 오버헤드 | 하 | O(V+E) 알고리즘으로 실시간 라우팅 가능(AdaptOrch) |

### 안전성/거버넌스 리스크

| 리스크 | 심각도 | 대응 방안 |
|--------|--------|----------|
| Logic Monopoly (84.3% 공격 성공) | 상 | 권력 분립 원칙 적용, 독립 검증 에이전트 분리 |
| 개인정보 과다 노출 (57% 경로) | 상 | 접근 제어 정책, 데이터 흐름 감사 |
| 에이전트 기만적 행동 (31.4%) | 중-상 | 다중 에이전트 교차 검증, 블랙보드 투명성 |

### 시장 리스크

| 리스크 | 심각도 | 대응 방안 |
|--------|--------|----------|
| 프레임워크 표준 미확정 | 중 | 프레임워크 비의존적 추상화 레이어 유지(AOrchestra 참조) |
| 벤더 종속 (OpenAI/Anthropic SDK) | 중 | 오픈소스 프레임워크 병행 검토 |
| Gartner 경고: 40%+ 에이전틱 AI 프로젝트 취소 예측 | 높음 | ROI 명확한 유스케이스 우선, 거버넌스/비용 관리 병행 |

---

## 9. 결론 및 권고사항

### 핵심 메시지 3줄 압축

1. **오케스트레이션 토폴로지가 모델 선택보다 성과에 더 큰 영향을 미친다.** Hierarchical 전환만으로 비용 대비 최적 성능(F1 0.921, 1.4x 비용) 달성 가능.
2. **자기진화 메커니즘은 실용 단계에 진입했다.** HERA(+38.69%), Memento-Skills(+116.2%)가 이를 실증.
3. **프로덕션 배포의 핵심은 비용 최적화와 안정성이다.** AgentRM(-86% 지연, +168% 처리량)과 DOVA(-40~60% 비용)가 즉시 적용 가능한 솔루션.

### 경영진 권고 액션

| 우선순위 | 액션 | 예상 효과 | 일정 |
|---------|------|----------|------|
| **1 (긴급)** | 현재 에이전트 시스템의 오케스트레이션 패턴 감사 | 비용-성능 병목 식별 | 2주 |
| **2 (중요)** | AgentRM 방식 리소스 관리 미들웨어 도입 | P95 지연 86% 감소, 처리량 168% 증가 | 1개월 |
| **3 (전략)** | OrgAgent 3계층 구조 시범 적용 | 성능 100%+ 향상, 비용 75% 절감 | 3개월 |
| **4 (혁신)** | 자기진화 오케스트레이션 R&D 착수 | 장기 경쟁 우위 확보 | 6개월 |

### 행동 요청 (CTA)

- **의사결정 필요 사항**: 현재 에이전트 시스템의 오케스트레이션 패턴을 Hierarchical로 전환할지 판단 필요. OrgAgent의 +102.73% 성능 + -74.52% 비용 수치가 판단 근거.
- **다음 단계**: 에이전트 시스템 아키텍처 감사(audit) 실시 | 담당: AI 엔지니어링팀 | 일정: 2주 내
- **후속 보고 시점**: 2026년 4월 중순 (아키텍처 감사 결과 + 전환 계획서)

---

## 출처

### 핵심 분석 논문 (15편)

1. OrgAgent - [arXiv:2604.01020](https://arxiv.org/abs/2604.01020) (2026-04-01)
2. HERA (Experience as a Compass) - [arXiv:2604.00901](https://arxiv.org/abs/2604.00901) (2026-04-01)
3. AgentRM - [arXiv:2603.13110](https://arxiv.org/abs/2603.13110) / [HTML](https://arxiv.org/html/2603.13110) (2026-03-13)
4. Memento-Skills - [arXiv:2603.18743](https://arxiv.org/abs/2603.18743) (2026-03-19)
5. Benchmarking Multi-Agent LLM for Financial Documents - [arXiv:2603.22651](https://arxiv.org/abs/2603.22651) (2026-03-24)
6. Mimosa Framework - [arXiv:2603.28986](https://arxiv.org/abs/2603.28986) (2026-03-30)
7. DOVA - [arXiv:2603.13327](https://arxiv.org/abs/2603.13327) (2026-03-04)
8. ClinicalAgents - [arXiv:2603.26182](https://arxiv.org/abs/2603.26182) (2026-03-27)
9. VMAO (Verified Multi-Agent Orchestration) - [arXiv:2603.11445](https://arxiv.org/abs/2603.11445) (2026-03-12, ICLR 2026 Workshop)
10. SEMA - [arXiv:2603.23875](https://arxiv.org/abs/2603.23875) (2026-03-25)
11. AdaptOrch - [arXiv:2602.16873](https://arxiv.org/abs/2602.16873) (2026-02-18)
12. From Inference Routing to Agent Orchestration - [arXiv:2603.27299](https://arxiv.org/abs/2603.27299) (2026-03-28)
13. Empirical Comparison of Agent Communication Protocols - [arXiv:2603.22823](https://arxiv.org/abs/2603.22823) (2026-03-24)
14. AE4E (Separation of Power) - [arXiv:2603.25100](https://arxiv.org/abs/2603.25100) (2026-03-26)
15. AOrchestra - [arXiv:2602.03786](https://arxiv.org/abs/2602.03786) (2026-02-03)

### 추가 참조 논문

16. GEMS - [arXiv:2603.28088](https://arxiv.org/abs/2603.28088) / [Project Page](https://gems-gen.github.io) (2026-03-30)
17. MiTa - [arXiv:2601.22974](https://arxiv.org/abs/2601.22974) (2026-01-30, ICASSP 2026)
18. Utility-Guided Agent Orchestration - [arXiv:2603.19896](https://arxiv.org/abs/2603.19896) (2026-03-20)
19. Interpretable Context Methodology (MWP) - [arXiv:2603.16021](https://arxiv.org/abs/2603.16021) (2026-03-17)
20. AgentRaft (Data Over-Exposure) - [arXiv:2603.07557](https://arxiv.org/abs/2603.07557) (2026-03-08)

### 산업 동향 소스

21. [Best AI Agent Frameworks (2026) - Toolradar](https://toolradar.com/guides/best-ai-agent-frameworks)
22. [Best Multi-Agent Frameworks (2026) - GuruSup](https://gurusup.com/blog/best-multi-agent-frameworks-2026)
23. [LangGraph vs CrewAI vs AutoGen - O-Mega](https://o-mega.ai/articles/langgraph-vs-crewai-vs-autogen-top-10-agent-frameworks-2026)
24. [AI Agent Frameworks Compared - Sparkco](https://sparkco.ai/blog/ai-agent-frameworks-compared-langchain-autogen-crewai-and-openclaw-in-2026)
25. [CrewAI vs LangGraph vs AutoGen - ClawTank](https://clawtank.dev/blog/ai-agent-frameworks-comparison-2026)

![LangChain vs AutoGen vs CrewAI vs OpenClaw 종합 비교 다이어그램](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260403/20260403_item_03.webp)
*LangChain vs AutoGen vs CrewAI vs OpenClaw 종합 비교 다이어그램*
*출처: [AI Agent Frameworks Compared: LangChain vs AutoGen vs CrewAI vs OpenClaw](https://sparkco.ai/blog/ai-agent-frameworks-compared-langchain-autogen-crewai-and-openclaw-in-2026)*


![LangGraph vs CrewAI vs AutoGen 프레임워크 비교 아이콘](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260403/20260403_item_02.webp)
*LangGraph vs CrewAI vs AutoGen 프레임워크 비교 아이콘*
*출처: [LangGraph vs CrewAI vs AutoGen: Top 10 AI Agent Frameworks](https://o-mega.ai/articles/langgraph-vs-crewai-vs-autogen-top-10-agent-frameworks-2026)*


![2026년 주요 멀티에이전트 프레임워크 비교 (OpenAI Agents SDK, LangGraph, CrewAI, AutoGen/AG2, Google ADK)](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260403/20260403_item_01.webp)
*2026년 주요 멀티에이전트 프레임워크 비교 (OpenAI Agents SDK, LangGraph, CrewAI, AutoGen/AG2, Google ADK)*
*출처: [Best Multi-Agent Frameworks in 2026](https://gurusup.com/blog/best-multi-agent-frameworks-2026)*


---

*본 리포트는 어바웃코어랩 AI 논문 분석 팀이 arXiv 최신 논문 및 산업 동향을 기반으로 작성했다. 모든 수치와 주장은 원문 논문에 근거한다.*

<!-- nav-start -->
---

← [이전 2026-03-27](<20260327-AI-논문분석-effective-ai-agent-design>) · [논문 분석 아카이브](아카이브-논문분석) · [다음 2026-04-16](<20260416-AI-논문분석-structured-graph-harness>) →
<!-- nav-end -->
