# Harness Engineering: LLM Agent 시대의 제3 패러다임

*📅 2026-04-20 · 🏷️ paper-research · 🔖 AI-Agent, Harness-Engineering, LLM-Scaffolding, Context-Engineering, SWE-bench*

---

## arXiv 핵심 논문 10편 심층 분석 리포트

> **작성일**: 2026-04-20  
> **작성**: 어바웃코어랩 AI 논문 분석 팀  
> **대상**: CEO 및 경영진  
> **분량**: 약 5,200자

---

## 1. Executive Summary

### 목적 선언
본 리포트는 2026년 2월부터 4월까지 arXiv에 공개된 Agent Harness, LLM Scaffolding, Context Engineering 분야 핵심 논문 10편을 심층 분석하여 **Harness Engineering 패러다임의 현주소를 경영 관점에서 체계화**하는 것을 목적으로 한다.

### 상황(Situation) · 복잡성(Complication) · 해결(Resolution)

- **Situation**: 2026년 들어 모델 역량(GPT-5, Claude 4, Gemini 2.5 Pro 등) 간 격차가 빠르게 수렴하면서, 제품 차별화의 축이 모델 선택에서 **Harness 설계**로 이동하고 있다.
- **Complication**: Harness는 전통적으로 컨트롤러 코드에 분산·내재되어 있어 과학적 비교·재사용·표준화가 어려웠다. 결과적으로 동일 모델이라도 harness에 따라 SWE-bench 점수가 7~14%p 이상 변동하고, OpenAI의 공개 점수조차 독립 재현이 불가능한 수준이었다.
- **Resolution**: 본 리포트가 분석한 10편의 논문은 **Harness를 제1급 연구 대상**으로 승격시키는 공통 방향성을 보인다. 자연어 harness 외부화(NLAH), 자동 harness 합성(AutoHarness), 가상 메모리 기반 상태 관리(ClawVM), 대규모 rule engineering 실증(Guardrails vs Guidance) 등 구체적 방법론이 동시다발로 등장했다.

### 핵심 결론 (Bottom-line)

1. **Harness Engineering은 Prompt · Context Engineering에 이은 제3 패러다임으로 공식화되었다**. Tsinghua·DeepMind·ETH·Max Planck 등 주요 연구실과 Anthropic 같은 산업 리더가 동시에 harness를 독립 아키텍처 계층으로 다루기 시작했다.
2. **Small model + Smart harness > Large model**의 경제 역전이 실증되었다. Gemini-2.5-Flash가 AutoHarness로 Gemini-2.5-Pro와 GPT-5.2-High를 능가하는 평균 보상을 기록했다.
3. **Rule engineering의 통념이 깨졌다**. 5,000+ agent run 통제 실험에서 '금지(guardrails)'가 '지시(guidance)'보다 우월했으며, 랜덤 rule과 전문가 rule의 효과가 통계적으로 동일했다.
4. **LLM 벤치마크 점수의 재현성은 harness에 직접 종속**한다. OpenAI gpt-oss-20b 공개 점수는 하네스 변수 통제 시에만 재현되었다(SWE Verified HIGH 60.4% vs 60.7%).

### Call to Action (경영진 대상)
- **Short-term (1분기)**: 사내 AI agent 프로젝트의 harness 레이어를 독립 책임 단위로 분리하고, CLAUDE.md 등 rule file 작성 가이드를 '금지 우선' 원칙으로 개편한다.
- **Mid-term (2~3분기)**: Small model + custom harness 조합의 비용 효율성을 PoC로 검증한다(목표: 추론 비용 3배 이상 절감).
- **Long-term (연간)**: Harness를 별도 엔지니어링 Discipline으로 인식하고, harness 표준화·벤치마크 인프라를 장기 투자 대상으로 지정한다.

---

## 2. 주요 관심 이슈

| # | 이슈 | 관심 사유 |
|---|------|----------|
| 1 | Harness의 제3 패러다임 승격 | 차별화 축의 근본 이동 |
| 2 | 랜덤 rule = 전문가 rule | 5,000+ run 실증이 주는 관행 붕괴 충격 |
| 3 | Small model 경제 역전 | 연간 LLM 지출 최소 30% 재배치 가능성 |
| 4 | Benchmark 재현성 위기 | 벤더 점수 해석 프레임워크 필요 |
| 5 | 도메인 특화 harness의 22% 우위 | LLVM·금융·의료 등 특화 투자 논리 |

---

## 3. 연구 배경 — 왜 2026년 Harness Engineering이 부상했는가

2025년 하반기 기준 GPT-5, Claude 4, Gemini 2.5 Pro 등 frontier 모델 간 성능 격차는 SWE-bench Verified에서 ±5%p 내외로 좁혀졌다. 모델 선택의 전략적 가치가 감소한 반면, **동일 모델이라도 harness에 따라 성능이 크게 변동하는 현상**이 여러 논문에서 공통 관찰되었다.

Context Engineering을 체계화한 서베이 논문(Vishnyakova, 2026-03-10)은 prompt engineering → context engineering → intent engineering → specification engineering의 **4단계 maturity pyramid**를 제시했다. 이 피라미드에서 harness engineering은 context engineering의 상위 추상화층으로 자리 잡는다. SemaClaw 논문(Zhu et al., 2026-04-13)은 **"harness engineering은 통제 불가능한 agent를 통제 가능·감사 가능·프로덕션 신뢰 가능한 시스템으로 변환하는 완전한 인프라 설계"** 라고 공식 정의했다.

산업 측면에서는 Anthropic이 2026년 4월 "Effective Harnesses for Long-Running Agents" 엔지니어링 블로그를 통해 **Initializer Agent + Coding Agent의 dual-agent harness**를 공식화했고, InfoQ·Medium 등 업계 매체가 이를 three-agent harness(planning·generation·evaluation)로 확장 해설하면서 harness 개념이 대중화되었다.

---

## 4. 핵심 논문 분석 (10편)

### 4-1. Natural-Language Agent Harnesses (NLAH) — 2603.25723

![Harness 설계 7대 패턴](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260420/2603_25723_fig1_harness_patterns.jpg)

**저자**: Linyue Pan, Lexiao Zou, Shuo Guo, Jingchen Ni, Hai-Tao Zheng  
**발표일**: 2026-03-26 · **링크**: [arXiv](https://arxiv.org/abs/2603.25723) · [PDF](https://arxiv.org/pdf/2603.25723) · [ar5iv](https://ar5iv.labs.arxiv.org/html/2603.25723)

**연구 배경**: Agent 성능이 harness 엔지니어링에 점점 더 의존하지만, harness 설계는 컨트롤러 코드와 런타임별 관례에 갇혀 과학적 연구가 어려웠다. 이 논문은 harness를 **제1급 과학적 대상**으로 승격시키려는 최초의 시도다.

**핵심 기여**:
- **NLAH (Natural-Language Agent Harnesses)**: 편집 가능한 자연어로 harness 동작을 명세
- **IHR (Intelligent Harness Runtime)**: 명시적 계약과 경량 어댑터로 공유 실행 환경 제공
- Harness 설계의 통제된 평가·모듈 ablation·코드→텍스트 마이그레이션 연구 가능

![NLAH 프레임워크 개요](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260420/2603_25723_fig2_framework.png)

**방법론**: IHR은 (a) in-loop LLM, (b) 도구 접근 및 child-agent 지원 백엔드, (c) 런타임 헌장(charter)의 3요소로 구성된다. NLAH 명세는 backend + runtime skill + harness skill(task-family logic)의 3계층으로 매핑되어 실행된다.

**실험 결과**:
- **SWE-bench Verified**: Full IHR 74.4% (642.6 tool calls). Runtime skill 제거 ablation 76.0% (451.9 tool calls)
- **모듈 ablation**: self-evolution +4.8%p(최대 기여), multi-candidate search -2.4%p(역효과)
- **OSWorld 코드→텍스트 마이그레이션**: native code harness 30.4% → NLAH 47.2% (+16.8%p), 실행 시간 361.5분 → 140.8분 (61% 단축)

**장점**: OSWorld +16.8%p 향상·실행 시간 61% 단축은 실무 효과가 즉시 측정된다. 공유 런타임으로 harness 이식성을 확보했다.

**한계**: Runtime skill 제거 시 오히려 성능이 오른 현상의 심층 원인 분석이 부족하다. 자연어 harness의 타입 안전성·디버깅 트레이드오프가 명시되지 않았다.

**실무 적용**: 기업 harness 표준화 플랫폼의 출발점, 도메인 전문가가 엔지니어 개입 없이 harness 수정, multi-vendor LLM 환경에서 harness의 LLM 비의존화. 도입 난이도 중.

---

### 4-2. SemaClaw — Harness Engineering 패러다임 선언 (2604.11548)

**저자**: Ningyan Zhu, Huacan Wang, Jie Zhou 외 8명 · **발표일**: 2026-04-13  
**링크**: [arXiv](https://arxiv.org/abs/2604.11548) · [PDF](https://arxiv.org/pdf/2604.11548)

**연구 배경**: 2026년 수백만 명이 개인 AI agent를 배포하기 시작하면서, prompt·context engineering만으로는 지속성·컨텍스트 인식·협업을 동시에 충족하기 어려워졌다. 모델 역량이 수렴하는 환경에서 **아키텍처 차별화 포인트**가 절실해졌다.

**핵심 기여**:
- Harness engineering을 prompt → context 다음의 **제3 패러다임으로 공식 정의**
- DAG 기반 2단계 하이브리드 agent 팀 오케스트레이션
- PermissionBridge 행동 안전 시스템
- 3계층 context 관리 아키텍처(global·session·task)
- Agentic wiki skill로 자동 개인 지식 베이스 구축

**방법론**: DAG 오케스트레이션으로 agent 팀의 작업 흐름을 명시화하고, PermissionBridge로 도구 권한을 계층적으로 제한한다. 3계층 컨텍스트 분리로 장기 상태를 관리한다.

**한계**: Abstract 수준에서 정량 벤치마크는 미공개이며, agent 팀 규모·비용 확장성 검증이 공개되어야 한다.

**실무 적용**: 개인용·기업 내부용 AI agent 배포 인프라 설계의 청사진. PermissionBridge 개념은 agent 보안 거버넌스 체계 수립에 직접 적용된다.

---

### 4-3. OPENDEV — Terminal-Native Coding Agent 통합 아키텍처 (2603.05344)

![OPENDEV 시스템 개요](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260420/2603_05344_fig1_opendev_overview.png)

**저자**: Nghi D. Q. Bui · **발표일**: 2026-03-05 (v3: 2026-03-13)  
**링크**: [arXiv](https://arxiv.org/abs/2603.05344) · [PDF](https://arxiv.org/pdf/2603.05344) · [ar5iv](https://ar5iv.labs.arxiv.org/html/2603.05344)

**연구 배경**: IDE 플러그인에서 terminal-native agent로의 근본적 전환이 발생하고 있다. Terminal 환경은 version control·배포 등 장기 실행 태스크를 다루며, 기존 프롬프트 접근으로는 컨텍스트 소진·instruction degradation·프로젝트 지식 유실이 발생한다.

**핵심 기여**:
- Compound AI system으로 **workload-specialized model routing** 도입
- Planning과 Execution을 분리한 **dual-agent 설계** (Anthropic 방식과 수렴)
- Lazy tool discovery로 비효율 제거
- **Adaptive context compaction**으로 관측 기록 점진적 압축
- 자동 메모리 시스템으로 세션 간 프로젝트 지식 누적
- Event-driven system reminders로 instruction drift 방지

![OPENDEV 4계층 아키텍처](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260420/2603_05344_fig2_layers.png)

**방법론**: 4계층 아키텍처(Entry & UI · Agent · Tool & Context · Persistence). Agent 계층은 ReAct 루프 중심에 7개 서브시스템(프롬프트 구성, 도구 레지스트리, 안전 집행, 컨텍스트 엔지니어링, 메모리 서비스, 서브 agent 오케스트레이션)이 지원한다.

![Agent Harness 내부 구조](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260420/2603_05344_fig3_harness_arch.png)

**실험 결과**: Terminal-Bench·LongCLI-Bench 등 벤치마크 언급. Work-in-progress로 정량 수치는 지속 갱신 중이다.

![Dual-Mode Plan/Execute 분리](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260420/2603_05344_fig4_dual_mode.png)

**장점**: 실제 production 배포 경험 기반의 실무 lessons learned. Scaffolding·harness·context engineering을 통합적으로 다룬 드문 문헌. dual-agent 설계는 Anthropic Initializer-Coding 패턴과 원칙적으로 동일해 **업계 공통 패턴 부상**을 실증한다.

**한계**: Work in progress로 정량 벤치마크가 부족하고, single author로 재현성 평가가 제한적이다.

**실무 적용**: Terminal agent 제품(Claude Code, Codex CLI 등) 개발 직접 참고. Dual-agent 설계는 planning·execution 분리가 필요한 모든 장기 실행 시스템에 이식 가능. 도입 난이도 중.

---

### 4-4. AutoHarness — Small model로 Large model 이기기 (2603.03329)

**저자**: Xinghua Lou, Miguel Lázaro-Gredilla, Antoine Dedieu, Carter Wendelken, Wolfgang Lehrach, Kevin P. Murphy (Google DeepMind 추정)  
**발표일**: 2026-02-10 · **링크**: [arXiv](https://arxiv.org/abs/2603.03329) · [PDF](https://arxiv.org/pdf/2603.03329) · [ar5iv](https://ar5iv.labs.arxiv.org/html/2603.03329)

**연구 배경**: LLM agent의 도구 호출이 환경 제약을 위반하는 문제를 harness로 위임하면 LLM이 의사결정에만 집중할 수 있다는 가설에서 출발했다.

**핵심 기여**:
- Gemini-2.5-Flash가 iterative refinement로 **code harness를 자동 합성해 불법 행동을 100% 차단** 가능
- **작은 모델 + 합성 harness가 큰 모델(Gemini-2.5-Pro, GPT-5.2-High)을 능가**하는 cost-performance 역전
- **Code-as-policy**: 전체 policy를 코드로 생성해 런타임 LLM 의사결정 자체 제거 가능
- Tree search + Thompson sampling으로 harness 합성 체계화

**방법론**: 코드 가설을 트리 구조로 유지하고 Thompson sampling으로 refine 대상 선택. 환경 critic의 move legality·reward 피드백으로 iterative refinement 수행. 145개 TextArena 게임에서 검증.

**실험 결과**:
- 평균 **14.5 트리 탐색 iteration으로 수렴**, 32게임 중 19게임이 10 iteration 미만 수렴
- **145게임 전체 100% 합법 행동률**
- 2-player 16게임: **Flash+Harness 승률 56.3%** vs Gemini-2.5-Pro 38.2%
- 1-player 16게임 평균 reward: AutoHarness **0.745** > Gemini-2.5-Pro 0.707 > Gemini-2.5-Flash 0.673
- Harness-as-policy 1-player: AutoHarness **0.870** (최고) > GPT-5.2-High 0.844 > Gemini-2.5-Pro 0.707

**장점**: 작은 모델 경제성 + 큰 모델 성능의 동시 달성. Code-as-policy 방향은 harness가 agent 시스템의 중심이 될 수 있음을 증명한다. 145개 게임 100% 합법성은 안전 임계 도메인에 결정적이다.

**한계**: TextArena 중심 평가로 real-world SWE 일반화가 부족하다. Harness 합성 LLM의 품질 의존성이 있다.

**실무 적용**: 금융·의료 등 규칙 위반 제로 요건 도메인의 안전 배포 핵심 기술. 대규모 agent 배포 시 추론 비용 수십 배 절감. 도입 난이도 중.

---

### 4-5. ClawVM — Harness 수준 가상 메모리 (2604.10352)

**저자**: Mofasshara Rafique, Laurent Bindschaedler (EuroMLSys '26 accepted)  
**발표일**: 2026-04-11 · **링크**: [arXiv](https://arxiv.org/abs/2604.10352) · [PDF](https://arxiv.org/pdf/2604.10352)

**연구 배경**: Stateful tool-using LLM agent는 컨텍스트 윈도우를 working memory처럼 사용하지만, 현재 harness는 residency·durability를 best-effort로 관리해 상태 유실·중복·불일치가 빈번하다.

**핵심 기여**:
- **Harness-managed virtual memory layer**: 상태를 typed page로 관리
- **Minimum-fidelity invariants**: 토큰 예산 내 보장되는 상태 표현 최소 수준
- **Multi-resolution representations**: 토큰 예산 기반 동적 상세도 조정
- **Validated writeback at lifecycle boundaries**
- Capacity 내에서 **policy-controllable 결함의 이론적 제거** 보장

**방법론**: Harness를 상태 관리의 자연스러운 위치로 정의(이미 prompt 조립·tool 중개·lifecycle 이벤트 관측 담당). Typed page 단위 관리, minimum-fidelity invariant 설정, lifecycle boundary에서 validated writeback.

**실험 결과**: 중간값 **<50 마이크로초/턴 오버헤드**. 합성 워크로드·12개 실제 세션 트레이스·적대적 스트레스 시나리오에서 capacity 허용 시 모든 policy-controllable 결함 제거 확인.

**장점**: OS 가상 메모리의 성숙한 개념을 harness에 최초 체계 이식. <50μs 오버헤드로 production 투입 가능. 이론적 보장을 제공하는 드문 접근.

**한계**: 상태가 토큰 예산 내에 맞아야 하는 제약. Typed page 설계의 복잡도가 일반 개발자 진입 장벽. 실제 production agent 통합 평가 부재.

**실무 적용**: 장기 실행 agent의 상태 일관성 해결, agent 프레임워크 상태 관리 레이어 설계 참고, 신뢰성 임계 시스템(의료 기록 조회 등). 도입 난이도 상.

---

### 4-6. Do Agent Rules Shape or Distort? — Guardrails Beat Guidance (2604.11088)

**저자**: Xing Zhang, Guanghui Wang, Yanwei Cui 외 4명 · **발표일**: 2026-04-13  
**링크**: [arXiv](https://arxiv.org/abs/2604.11088) · [PDF](https://arxiv.org/pdf/2604.11088)

**연구 배경**: CLAUDE.md, .cursorrules 같은 자연어 instruction file이 확산되었으나, 실제 성능 향상 여부에 대한 통제 연구가 전무했다.

**핵심 기여**:
- **GitHub 679개 rule file · 25,532개 개별 rule 수집**(업계 최대 규모)
- **SWE-bench Verified 5,000+ agent run 통제 실험**
- **Random rule ≈ Expert rule** counterintuitive 발견: context priming이 특정 instruction보다 중요
- **Guardrails(금지) > Guidance(지시)**: 부정 제약이 긍정 지시보다 우월
- Rule은 **50개까지 누적 효과** 있으며 성능 저하 없음

**실험 결과**:
- Rule 존재 시 **성능 향상 7~14%p**
- 랜덤 rule ≈ 전문가 rule (통계적 유의 차이 없음)
- 부정 제약('관련없는 코드 리팩토링 금지')은 개별적으로 도움, 긍정 지시는 개별적으로 **성능 저하**
- Potential-based reward shaping 이론으로 설명

**장점**: 5,000+ run 대규모 통제 실험의 설득력. 'Random ≈ Expert' 발견은 rule engineering 수작업 큐레이션 관행에 강한 의문 제기. 이론적 설명 제공.

**한계**: SWE-bench Verified 단일 벤치마크 의존. Rule 카테고리 분류가 binary(긍정/부정)로 단순화됨.

**실무 적용**: **기업 CLAUDE.md 작성 가이드라인 개편 — '하지 말라' 우선 원칙**. Rule engineering 자동화 도구 개발. Agent 제품 default rule set 설계. 도입 난이도 하(즉시 적용 가능).

---

### 4-7. Context Engineering Maturity Pyramid (2603.09619)

**저자**: Vera V. Vishnyakova · **발표일**: 2026-03-10  
**링크**: [arXiv](https://arxiv.org/abs/2603.09619) · [PDF](https://arxiv.org/pdf/2603.09619)

**핵심 기여**:
- Context engineering을 agent 주변 정보 환경 설계 학문 분야로 정의
- **5대 품질 기준**: Relevance · Sufficiency · Isolation · Economy · Provenance
- **4단계 Maturity pyramid**: prompt → context → intent → specification engineering
- Klarna 케이스 스터디로 contextual/intentional deficits 실증

**실험 결과**: 정량 벤치마크 없음. Klarna 사례가 주 evidence. 기업 도입 통계: **75%가 2년 내 agentic AI 배포 계획** 중.

**실무 적용**: 기업 AI 도입 maturity 진단 도구. CIO·CDO 투자 우선순위 결정 프레임워크. Context engineering팀 조직 설계 참고. 도입 난이도 하.

---

### 4-8. Structured Context Engineering — 9,649개 실험 (2602.05447)

**저자**: Damon McMillan · **발표일**: 2026-02-05  
**링크**: [arXiv](https://arxiv.org/abs/2602.05447) · [PDF](https://arxiv.org/pdf/2602.05447)

**핵심 기여**:
- **9,649개 실험, 11개 모델, 4개 format(YAML, Markdown, JSON, TOON), 10~10,000 테이블 범위 schema 분석** (업계 최대 규모)
- File-based retrieval의 **모델 티어별 효과 차이**: frontier +2.7%p, open-source -7.7%p
- **Format choice aggregate 무효성** (chi-squared=2.45, p=0.484)
- **Frontier vs open-source 21%p 격차**가 다른 변수를 압도

**실험 결과**:
- Frontier 모델 file-based retrieval: +2.7%p (p=0.029)
- Open-source 모델 file-based retrieval: **-7.7%p (p<0.001)** — 반대 효과
- **Format이 aggregate에서 통계적으로 무의미** (p=0.484)
- 10,000 테이블 schema에서 domain-partitioned navigation 정확도 유지
- Token efficiency는 file size로 예측 불가 (compact format이 grep 오버헤드로 역효과)

**장점**: 통계적 엄밀성(p-value 명시). Open-source vs frontier 반응 차이는 배포 전략에 직접 시사. Aggregate format 무효 발견은 업계 misconception 정정.

**실무 적용**: Frontier LLM은 file-based context 적극 도입, open-source는 inline context. **Format 선택보다 모델 선택에 집중**. 10K+ schema 운용 시 domain partitioning 필수. 도입 난이도 하.

---

### 4-9. llvm-autofix — 컴파일러 특화 Harness (2603.20075)

**저자**: Yingwei Zheng, Cong Li, Shaohua Li, Yuqun Zhang, Zhendong Su · **발표일**: 2026-03-20  
**링크**: [arXiv](https://arxiv.org/abs/2603.20075) · [GitHub](https://github.com/dtcxzyw/llvm-autofix)

**연구 배경**: 컴파일러 버그는 복잡성·교차 도메인 전문성·희소한 비기술적 버그 리포트로 LLM agent 일반 해법이 잘 작동하지 않는다. **Frontier 모델도 SWE-bench 대비 평균 62% 성능 급락**.

**핵심 기여**:
- **llvm-autofix**: 최초의 컴파일러 버그 수정 전용 agentic harness
- **llvm-bench**: 334개 재현 가능 LLVM middle-end 버그(222 crash + 112 miscompilation, 제출 시점 446개로 확장)
- **llvm-autofix-mini**: 4단계(Setup→Reason→Generate→Validate) 최소 agent
- 도메인 특화 harness의 범용 대비 **+22% 우위** 실증

**실험 결과**:
- 난이도 분포: easy 76.3%, medium 13.2%, hard 10.5%
- Frontier 최고(DeepSeek V3.2) + mini-SWE-agent: 38% 해결
- **llvm-autofix-mini vs mini-SWE-agent: +22% 평균 향상**
- GPT-5 + llvm-autofix-mini: **52% 해결률**(easy 59%, medium 35%, hard 21%)
- 전문가 검토 실제 역량: GPT-5도 **20.1%** (benchmark gaming 격차)
- 3대 실패 유형: ChangeAssert(assertion 우회), WrongLocalization, WrongFix

**장점**: 도메인 특화 harness의 22% 우위를 강력하게 실증. 334개 재현 벤치마크 공개. 전문가 검토로 benchmark vs 실제 역량 격차를 정량화한 엄밀성.

**실무 적용**: **인프라 소프트웨어(DB, OS, 컴파일러) 유지보수 자동화 직접 응용**. 도메인 특화 harness 3요소 패턴(agent-friendly tools + domain benchmark + minimal agent) 참고. LLVM 사용 기업의 내부 버그 수정 자동화. 도입 난이도 상.

---

### 4-10. In harmony with gpt-oss — Harness Reproducibility (2604.00362)

**저자**: Borislav Mavrin · **발표일**: 2026-04-01  
**링크**: [arXiv](https://arxiv.org/abs/2604.00362) · [PDF](https://arxiv.org/pdf/2604.00362)

**연구 배경**: OpenAI의 gpt-oss-20b with tools 공개 점수를 독립 재현한 사례가 없었다. 원 논문이 도구·harness를 공개하지 않아 점수 재현성 자체가 의문시되었다.

**핵심 기여**:
- gpt-oss의 **native tool set을 통계적 reverse engineering**으로 복원
- **Harmony agent harness**: 모델 native format으로 메시지 인코딩, Chat Completions 변환 손실 제거
- OpenAI 공개 점수의 **최초 독립 재현** 사례
- **Harness 차이가 benchmark 점수의 핵심 변수**임을 실증

**실험 결과**:
- SWE Verified HIGH: **60.4% (OpenAI 공개 60.7%)** — 0.3%p 차이
- SWE Verified MEDIUM: 53.3% (53.2%) — 0.1%p 초과
- AIME25 with tools: **91.7% (90.4%)** — 1.3%p 상회
- 3개 지표 모두 독립 재현 성공

**장점**: Harness가 LLM 벤치마크의 핵심 변수임을 결정적으로 증명. AI reproducibility 논의의 실증 근거. Harmony format 연구는 모델 고유 tool 표현 통찰 제공.

**실무 적용**: LLM 벤더 점수 해석 시 **harness 공개 여부를 필수 체크리스트화**. 내부 벤치마크는 harness 명세를 체계 관리. AI 안전 감사 시 harness 재현성 필수 요건화. 도입 난이도 중.

---

## 5. 방법론 비교 매트릭스

| # | 논문 | 추상화 수준 | Harness 생성 방식 | 핵심 도구 | 주요 벤치마크 | 대표 성능 |
|---|------|-----------|----------------|--------|-----------|---------|
| 1 | NLAH (2603.25723) | 자연어 명세 | 수동 작성 + 공유 런타임 | IHR runtime | SWE-bench, OSWorld | SWE 74.4%, OSWorld +16.8%p |
| 2 | SemaClaw (2604.11548) | 인프라 계층 | DAG + PermissionBridge | 3-tier context | - | 케이스 스터디 |
| 3 | OPENDEV (2603.05344) | 4계층 통합 | ReAct + 7 서브시스템 | dual-agent | Terminal-Bench | WIP |
| 4 | AutoHarness (2603.03329) | 코드 자동 합성 | Tree search + Thompson | code-as-policy | TextArena 145 | 100% 합법, Flash>Pro |
| 5 | ClawVM (2604.10352) | OS 수준 | typed page VM | lifecycle writeback | 합성+12 real traces | <50μs overhead |
| 6 | Guardrails > Guidance (2604.11088) | Rule file | 자연어 rule | negative constraints | SWE-bench Verified | +7~14%p |
| 7 | CE Pyramid (2603.09619) | 4단계 maturity | 5 품질 기준 | - | Klarna case | 75% 도입 계획 |
| 8 | Structured CE (2602.05447) | Format + schema | 9,649 실험 | YAML/JSON/MD/TOON | SQL generation | frontier+2.7%p |
| 9 | llvm-autofix (2603.20075) | 도메인 특화 | 4단계 agent | LLVM tools | llvm-bench 334 | +22% vs mini-SWE |
| 10 | Harmony (2604.00362) | Native format | reverse engineering | native encoding | SWE Verified, AIME25 | 60.4% (재현) |

---

## 6. 벤치마크 결과 종합 비교 (SWE-bench Verified 중심)

| Harness 접근 | 모델 | SWE-bench Verified | 비고 |
|-------------|-----|--------------------|----|
| NLAH Full IHR | n/a | 74.4% | 642.6 tool calls |
| NLAH IHR ablation | n/a | **76.0%** | 451.9 tool calls (최고) |
| Harmony harness | gpt-oss-20b | 60.4% | OpenAI 공개 60.7% 재현 |
| CLAUDE.md rule 적용 | n/a | baseline +7~14%p | 5,000+ run 평균 |
| RTMC + GRPO | n/a | baseline +3.2%p | 참고 |
| llvm-autofix-mini (도메인) | GPT-5 | - | llvm-bench 52%, 실제 20.1% |
| AutoHarness code-as-policy | Flash+harness | - | TextArena 1p 평균 reward 0.870 |

**해석**: SWE-bench Verified에서 76%대가 현재 frontier ceiling. 동일 모델이라도 harness 선택에 따라 10%p 이상 변동 가능. 도메인 특화 harness(llvm-autofix)는 범용 대비 +22%p 우위지만, 전문가 검토 시 benchmark-실제 격차 32%p 존재 → **SWE-bench는 harness 설계 입증에는 표준이지만, 도메인 확장 시 benchmark gaming 경계 필요**.

---

## 7. 연구 동향 및 패턴

### 공통 트렌드 (수렴 방향)

1. **Harness의 제3 패러다임화**: Prompt → Context → Harness로 engineering discipline 확장이 명시적으로 선언됨(SemaClaw, Vishnyakova)
2. **Planning/Execution 분리**의 업계 수렴: OPENDEV dual-agent · Anthropic initializer-coder · AgentSPEX typed step — 독립적으로 동일 결론 도달
3. **Harness의 자연어 외부화**(NLAH, AgentSPEX)와 **Code 자동 합성**(AutoHarness)의 양방향 트렌드 공존
4. **상태·메모리 관리의 harness 1급 책임화**: ClawVM VM, SemaClaw 3계층 context
5. **Guardrails > Guidance**의 rule engineering 원칙 정립

### 발산 방향

- **범용 vs 도메인 특화**: llvm-autofix 22% 우위는 특화 투자 정당화, 반면 NLAH·SemaClaw는 범용 플랫폼 지향
- **Hand-curated vs Random/Automated rule**: 5,000 run 실증으로 random이 expert와 동등 → 수작업 큐레이션 투자 효율성 재검토 압박

### 부상 방향

- **Agentic RL의 credit assignment**(RTMC +3.2%p over GRPO)
- **Tool output pruning**(Squeez 92% 토큰 절감)
- **Agent 행동 이상 탐지**(Hodoscope unsupervised monitoring)

---

## 8. 실무 적용 가능성 (경영 관점)

### 8-1. 즉시 적용(0~3개월, 난이도 하)
- **CLAUDE.md 재작성**: '금지' 우선 원칙으로 사내 코딩 agent rule file 전면 개편 (성능 7~14%p 기대)
- **Context format 재배치**: Frontier LLM은 file-based, open-source는 inline으로 역할 분리
- **Harness 공개 여부** 벤더 점수 해석 체크리스트화

### 8-2. 중기 투자(3~9개월, 난이도 중)
- **Dual-agent harness 파일럿**: 장기 실행 업무(분기 결산, 코드 리포지토리 대규모 리팩터링)에 planner-executor 분리 구조 PoC
- **Small model + custom harness 경제성 검증**: Gemini Flash 급 + AutoHarness 스타일 합성으로 Pro 급 대체 실험
- **내부 LLM 벤치마크에 harness 명세 포함** 의무화

### 8-3. 장기 전략(9~24개월, 난이도 상)
- **Harness 엔지니어링 별도 Discipline 인식**: Harness팀 신설, harness 표준화·벤치마크 인프라 장기 투자
- **도메인 특화 harness 투자 판단**: 컴파일러(llvm-autofix 모델)·의료·금융 등 자사 도메인의 특화 harness 경제성 분석
- **Harness-managed state(ClawVM 계열)** 도입으로 장기 실행 agent 신뢰성 확보

---

## 9. 리스크 및 대응 방안

| # | 리스크 | 영향 | 대응 |
|---|------|-----|-----|
| 1 | Harness 표준 미확정 | 투자 lock-in | LLM-agnostic harness(NLAH, AgentSPEX) 우선 검토 |
| 2 | Benchmark gaming | KPI 왜곡 | 전문가 검토 + 실 워크로드 평가 병행 (llvm-autofix 사례) |
| 3 | Rule 자동화로 전문가 가치 하락 | 인재 이탈 | 전문가 역량을 harness 아키텍트 역할로 재배치 |
| 4 | Small model 지원 불안정 | 운영 중단 위험 | Frontier 모델 폴백 이중화 |
| 5 | Harness 비공개 벤더 의존 | 감사 불가 | Harmony agent 같은 reverse engineering 역량 내재화 |

---

## 10. 종합 의견 및 Call to Action

### 종합 의견

2026년 상반기 Harness Engineering 분야의 핵심 메시지는 **"모델 역량이 수렴하는 시대에 차별화 포인트는 harness로 이동한다"**는 업계 공감대 형성이다. 10편의 논문은 각기 다른 관점(자연어 외부화·자동 합성·OS 개념 이식·대규모 rule 실증·도메인 특화·재현성)에서 독립적으로 같은 방향을 가리키고 있다.

특히 **Small model + Smart harness가 Large model을 능가**하는 AutoHarness 결과와, **랜덤 rule이 전문가 rule과 동등**하다는 2604.11088의 발견은 agent 운영 경제학과 프로덕트 관행에 동시다발적 충격을 줄 변곡점 신호다. 동시에 **Harness 비공개 상태에서 LLM 벤치마크 점수의 재현성이 무너진다**는 Harmony 논문은 벤더 평가·조달 프로세스의 재설계를 요구한다.

어바웃코어랩 관점에서, Harness 레이어를 제품 차별화의 제1 엔진으로 재인식하고, 특히 **sensing·marketing·paper-research 파이프라인의 harness 표준화**(NLAH 스타일)와 **rule file 금지 우선 재작성**(Guardrails > Guidance)은 즉시 착수 가능한 실행 과제다.

### Call to Action (우선순위)

1. **[즉시]** 사내 AI agent 프로젝트의 CLAUDE.md·rule 가이드를 'Guardrails First' 원칙으로 개편 → 예상 성능 향상 7~14%p
2. **[1개월]** 장기 실행 agent에 **dual-agent harness(planner-executor)** 파일럿 런칭
3. **[3개월]** Small model + custom harness PoC로 **추론 비용 3배 절감 경제성** 검증
4. **[6개월]** Harness 엔지니어링팀 신설 검토 — sensing·marketing·paper pipeline harness 표준화 오너십 부여
5. **[9개월]** 벤더 LLM 선정 프로세스에 **harness reproducibility 감사 항목** 추가

---

## 11. 예상 Q&A

**Q1. Harness engineering이 정말 prompt/context engineering을 대체하는가?**  
A. 대체가 아닌 **상위 추상화 계층**으로 포개진다. Vishnyakova의 4단계 피라미드(prompt → context → intent → specification)에서 harness는 context engineering의 응용 계층이자 intent·specification의 실행 기질이다.

**Q2. Small model + harness의 비용 절감 규모는?**  
A. AutoHarness 사례: Gemini-2.5-Flash가 Pro를 능가. Pro 대비 Flash 추론 비용은 통상 5~10배 저렴하므로, 동일 성능 기준 **5배 이상 비용 절감**이 이론 상한. 실제 도입 시 harness 합성 비용을 차감해 평균 2~3배 순절감을 기대한다.

**Q3. CLAUDE.md 재작성이 정말 성능을 올리나?**  
A. 2604.11088의 5,000+ run 통제 실험에서 +7~14%p 실증됨. 주의점: **금지 문장이 개별적으로 효과 있고, 지시 문장은 개별적으로 해로울 수 있다**. Binary 분류는 단순화된 결과이므로 A/B 테스트 필수.

**Q4. 벤더 벤치마크 점수를 어떻게 해석해야 하나?**  
A. Harmony 논문(2604.00362)에 따르면 **harness 비공개 상태의 벤치마크 점수는 재현 불가**할 수 있다. OpenAI gpt-oss-20b처럼 harness를 공개하지 않은 점수는 참고만 하고, 자사 harness 하에서 재측정을 필수화하라.

**Q5. 도메인 특화 harness는 언제 투자 가치가 있나?**  
A. llvm-autofix는 범용 대비 **22%p 우위**를 확보했다. 경험칙: 도메인이 (i) 복잡한 교차 전문성 요구, (ii) 희소한 설명 문서, (iii) 반복 재현 가능한 워크로드를 갖추면 특화 투자 정당화. 컴파일러·법률·의료영상·규제금융이 해당.

---

## 참고 자료

### 본 리포트 분석 대상 논문 (10편)

1. Pan et al. (2026). [Natural-Language Agent Harnesses](https://arxiv.org/abs/2603.25723). arXiv:2603.25723
2. Zhu et al. (2026). [SemaClaw: Harness Engineering for Personal AI Agents](https://arxiv.org/abs/2604.11548). arXiv:2604.11548
3. Bui, N. D. Q. (2026). [Building Effective AI Coding Agents for the Terminal](https://arxiv.org/abs/2603.05344). arXiv:2603.05344
4. Lou et al. (2026). [AutoHarness: improving LLM agents by automatically synthesizing a code harness](https://arxiv.org/abs/2603.03329). arXiv:2603.03329 (Google DeepMind 추정)
5. Rafique & Bindschaedler (2026). [ClawVM: Harness-Managed Virtual Memory](https://arxiv.org/abs/2604.10352). arXiv:2604.10352 (EuroMLSys '26)
6. Zhang et al. (2026). [Do Agent Rules Shape or Distort? Guardrails Beat Guidance](https://arxiv.org/abs/2604.11088). arXiv:2604.11088
7. Vishnyakova, V. V. (2026). [Context Engineering: From Prompts to Corporate Multi-Agent Architecture](https://arxiv.org/abs/2603.09619). arXiv:2603.09619
8. McMillan, D. (2026). [Structured Context Engineering for File-Native Agentic Systems](https://arxiv.org/abs/2602.05447). arXiv:2602.05447
9. Zheng et al. (2026). [Agentic Harness for Real-World Compilers](https://arxiv.org/abs/2603.20075). arXiv:2603.20075
10. Mavrin, B. (2026). [In harmony with gpt-oss](https://arxiv.org/abs/2604.00362). arXiv:2604.00362

### 보조 참고 자료

- Anthropic Engineering. [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- InfoQ. [Anthropic Designs Three-Agent Harness](https://www.infoq.com/news/2026/04/anthropic-three-agent-harness-ai/)
- Infralovers. [Harness Engineering: Why the Frame Matters More Than the Model](https://www.infralovers.com/blog/2026-03-13-harness-engineering-rahmen-wichtiger-als-modell/)
- Wang et al. (2026). [AgentSPEX](https://arxiv.org/abs/2604.13346). 관련 harness DSL 참고 논문
- Zhang et al. (2026). [Loosely-Structured Software: Runtime-Rewired Multi-Agent Systems](https://arxiv.org/abs/2603.15690). 관련 참고 논문
- Wang et al. (2026). [RTMC: Step-Level Credit Assignment](https://arxiv.org/abs/2604.11037). 관련 agentic RL 논문
- Kovács, Á. (2026). [Squeez: Task-Conditioned Tool-Output Pruning](https://arxiv.org/abs/2604.04979). 관련 context 최적화 논문
- Agostino & D'Souza (2026). [ALARA for Agents: Least-Privilege Context Engineering](https://arxiv.org/abs/2603.20380). 관련 보안 harness 논문

---

*본 리포트는 arXiv에 공개된 논문 원문 및 공식 엔지니어링 블로그를 1차 소스로 활용하여 어바웃코어랩 AI 논문 분석 팀이 작성했다. 분석 시점(2026-04-20) 이후 추가 갱신이 있을 수 있다.*

<!-- nav-start -->
---

← [이전 2026-04-16](<20260416-AI-논문분석-structured-graph-harness>) · [논문 분석 아카이브](아카이브-논문분석) · [다음 2026-05-13](<20260513-AI-논문분석-agentic-ai-agent-frameworks-and-memory-systems>) →
<!-- nav-end -->
