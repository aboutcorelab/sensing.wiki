# Mesh LLM과 Agentic Mesh — 모델과 에이전트, 두 층에서 중앙을 해체하는 메시 패러다임

*📅 2026-07-15*

---

> 작성일: 2026-07-15 | 작성: AI 리서치팀

---

## 1. Executive Summary

**메시는 모델과 에이전트, 두 층에서 중앙을 해체한다.** 2026년 엔터프라이즈 앱의 40%가 태스크 특화 에이전트를 탑재하고(2025년 5% 미만), 멀티에이전트 관련 문의가 1,445% 급증하면서, "여러 개를 어떻게 조정하는가"가 핵심 질문이 됐다. 같은 원리가 모델 추론 층에서도 4일 전 오픈소스 Mesh LLM 출시로 실험대에 올랐다.

**상황**: Gartner·McKinsey·Forrester가 2026년을 멀티에이전트 "돌파의 해"로 규정한 한편, 모델 가중치를 분산하는 P2P(Peer-to-Peer, 개인 간 직접 연결) 추론 프로젝트가 등장했다.
**판단**: "Mesh LLM"과 "Agentic Mesh"는 이름은 닮았으나 분산 대상이 다르며, 상용화 성숙도도 갈린다.
**액션**: 에이전트 조정 메시는 지금 PoC(Proof of Concept, 개념 검증)로 착수하고, 모델 분산 메시는 온프렘 실험으로만 관찰한다.
**신뢰도**: 높음 — 확인한 핵심 출처 20개, 그중 1차 출처(Tier 0) 8개(Gartner·McKinsey·Forrester·CB Insights·Google 공식 포함).

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (전기 대비) | 기준/출처 |
|------|------|---------------|----------|
| 엔터프라이즈 앱 태스크특화 에이전트 탑재율 | 40% | +35%p (2025년 5% 미만) | 2026년 전망, [Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025) |
| 멀티에이전트 관련 문의 증가율 | +1,445% | n/a (신규 추적) | 2024 Q1~2025 Q2, [Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025) |
| 에이전틱 AI 시장 규모 | 약 99억 달러 | +41% (2025년 약 70억) | 2026년, [CB Insights](https://www.cbinsights.com/research/enterprise-ai-agents-market-size/) |
| 프로덕션 에이전트 운영 기업 비율 | 약 31% | n/a (신규 추적) | 2026년 중반, [CB Insights](https://www.cbinsights.com/research/enterprise-ai-agents-market-size/) |
| Parallax 분산 추론 처리량 (vs Petals) | 평균 1.58배 (최대 3.6배) | n/a (신규 벤치마크) | 2025~2026, [arXiv](https://arxiv.org/abs/2509.26182) |

![AI as Weapon and Shield: How Fraud Prevention and Cybersecurity Teams Are Fighting AI With AI](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260715/20260715_marketing_person_02.webp)
*(AI as Weapon and Shield: How Fraud Prevention and Cybersecurity Teams Are Fighting AI With AI, 출처: https://www.cbinsights.com/research/enterprise-ai-agents-market-size/)*


(이 표의 수치는 본문에서 재인용하지 않는다.)

### Top Takeaways

- **메시는 두 층에서 동시에 중앙을 해체한다**: 모델 추론 층(가중치 분산)과 에이전트 조정 층(협업 분산)이 같은 토폴로지를 공유한다.
- **에이전트 메시는 상용, 모델 메시는 실험이다**: 기업의 약 31%가 에이전트를 프로덕션 운영 중이나(CB Insights), 모델 분산 추론은 홈랩·LAN 단계에 머문다.
- **거버넌스가 다음 병목이다**: Gartner는 2027년까지 거버넌스 공백 사고로 기업 40%가 자율 에이전트를 강등·폐기한다고 전망한다.
- **분산 대상이 두 개념을 가른다**: Mesh LLM은 모델 가중치를, Agentic Mesh는 완성된 에이전트의 조정을 분산한다.

### Key Insights

- **[조직]** 지금 착수할 것은 에이전트 조정 메시의 소규모 PoC이며, 팀 크기를 3~4개 에이전트로 제한하고 슈퍼바이저를 둔다.
- **[산업]** Google(A2A)·Solo.io(kagent)·Dataiku가 조정 레이어 표준을 선점하려 경쟁하며, 기존 BPM·RPA 플랫폼이 재편 압박을 받는다.
- **[패러다임]** "AI 확장은 더 큰 중앙 서버"라는 가정이 "노드가 협력하는 수평 메시"로 이동하고, 통제 모델은 중앙 통제에서 정책 범위 내 자율성으로 바뀐다.

다음 섹션은 두 개념의 정의·구성요소·적용을 구분해, 무엇이 상용이고 무엇이 실험인지 가른다.

---

## 2. 핵심 내용 — 같은 '메시'가 모델 층과 에이전트 층에서 다르게 작동한다

이 섹션은 "Mesh LLM과 Agentic Mesh는 무엇이고, 무엇을 분산하며, 지금 어디까지 왔는가"에 답한다.

### 2-1. 정의와 배경 — 이름은 하나지만 정의는 아직 합의되지 않았다

**핵심 한 줄**: 메시는 하나의 기술이 아니라 두 층의 같은 원리다.

"메시(mesh)"라는 용어는 현재 세 갈래로 쓰이며, 아직 업계 합의가 없다. 정의를 병기해 혼동을 막는다.

- **Mesh LLM (협의, 고유명사)**: 2026년 7월 11일 출시된 오픈소스 분산 추론 프로젝트다. iroh의 QUIC 기반 P2P 네트워킹으로 중앙 렌데부 서버 없이 인증된 피어끼리 연결한다. 18MB 단일 Rust 바이너리, MIT 라이선스, llama.cpp 기반이다([iroh.computer](https://www.iroh.computer/blog/mesh-llm)).
- **LLM Mesh (광의, 아키텍처 패러다임)**: Dataiku·O'Reilly가 쓰는 용어로, 엔터프라이즈 에이전틱 애플리케이션을 구축하는 아키텍처 패러다임을 가리킨다([Dataiku](https://pages.dataiku.com/oreilly-tech-guide-llm-mesh)).
- **Agentic Mesh / Agent Mesh**: McKinsey가 정의하는 조정 레이어다. 새 AI 에이전트를 서로, 그리고 기존 시스템과 연결하는 조정 패브릭(coordination fabric)으로, 파편화를 막고 단일 진실원천(SSOT, Single Source of Truth)을 유지한다([McKinsey](https://www.mckinsey.com/capabilities/mckinsey-technology/our-insights/rethinking-enterprise-architecture-for-the-agentic-era)).

![O'Reilly tech guide build agentic apps with an LLM mesh](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260715/20260715_marketing_architecture_01.webp)
*(O'Reilly tech guide build agentic apps with an LLM mesh, 출처: https://pages.dataiku.com/oreilly-tech-guide-llm-mesh)*


배경은 두 흐름이 2025~2026년에 수렴한 데 있다. 에이전트 조정 흐름은 2025년 4월 Google의 A2A(Agent2Agent) 프로토콜 발표로 표준화 궤도에 올랐다([Google](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/)). 모델 분산 흐름은 Petals·Parallax 같은 연구를 거쳐 2026년 7월 소비자 하드웨어용 도구로 내려왔다.

| 시점 | 사건 | 층 |
|------|------|-----|
| 2025-04 | Google A2A 프로토콜 발표 (Apache-2.0, 현재 Linux Foundation) | 에이전트 |
| 2025-08 | Gartner "2026년 앱 40%가 에이전트 탑재" 전망 | 에이전트 |
| 2026 | McKinsey agentic mesh 정의, Gartner Hype Cycle, Forrester "돌파의 해" | 에이전트 |
| 2026-07-11 | Mesh LLM(iroh) 오픈소스 출시 | 모델 |

**지켜볼 것**: "Mesh LLM"과 "Agentic Mesh"를 혼용하는 벤더 마케팅이 늘면 개념 혼선이 커진다.

### 2-2. 핵심 구성요소·원리 — 무엇을 분산하는가가 두 메시를 가른다

**핵심 한 줄**: 분산 대상이 모델 가중치냐 에이전트 조정이냐가 갈림길이다.

피어리뷰 서베이는 프로덕션 멀티에이전트 시스템을 세 패턴으로 분류한다. 중앙집중 오케스트레이터-워커, 분산 P2P 메시, 계층형 멀티티어다([Future Internet, MDPI](https://doi.org/10.3390/fi18060326)). 이 중 "메시"는 두 번째 분산 패턴을 가리키며, 에이전트가 자율적으로 동작하고 인접 에이전트나 pub-sub 메시지 버스로 정보를 공유한다.

같은 분산 원리가 두 층에서 다르게 구현된다.

**A. 모델 층 메시 (분산 추론)** — 무엇을 분산하나: 모델 가중치와 레이어.
단일 머신에 못 올리는 대형 모델을 여러 노드에 레이어 범위로 쪼개 파이프라인으로 처리한다. Mesh LLM은 이를 'Skippy' 스플릿 모드로 구현하며, 5억~2,350억 파라미터의 40여 개 모델을 지원한다([Mesh-LLM ROADMAP](https://github.com/Mesh-LLM/mesh-llm/blob/main/ROADMAP.md)).

![Distributed AI/LLM for the people. Share compute privately or publicly to power your agents and chat. - Mesh-LLM/mesh-llm](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260715/20260715_marketing_person_01.webp)
*(Distributed AI/LLM for the people. Share compute privately or publicly to power your agents and chat. - Mesh-LLM/mesh-llm, 출처: https://github.com/Mesh-LLM/mesh-llm/blob/main/ROADMAP.md)*


**B. 에이전트 층 메시 (조정)** — 무엇을 분산하나: 완성된 에이전트 간의 발견·위임·협업.
IEEE Computer Society는 계층형 스택으로 정리한다. 도메인 특화 에이전트, 표준 프로토콜·메모리 공유, ID/거버넌스/관측성 레이어, 그리고 이를 조정하는 오케스트레이터/메타추론 에이전트다([IEEE](https://www.computer.org/publications/tech-news/trends/ai-agentic-mesh)). InfoWorld는 이 구조가 마이크로서비스·이벤트 기반 아키텍처·제로트러스트 같은 검증된 패턴 위에 세워진다고 분석한다([InfoWorld](https://www.infoworld.com/article/3978819/agentic-mesh-the-future-of-enterprise-agent-ecosystems.html)).

![foundational components 01](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260715/20260715_marketing_architecture_02.webp)
*(foundational components 01, 출처: https://www.infoworld.com/article/3978819/agentic-mesh-the-future-of-enterprise-agent-ecosystems.html)*


McKinsey는 에이전트 메시 인프라의 설계 원칙 4가지를 제시한다([McKinsey](https://www.mckinsey.com/capabilities/mckinsey-technology/our-insights/reimagining-tech-infrastructure-for-and-with-agentic-ai)).

- composability(구성요소 재사용)
- decoupling(실행·오케스트레이션·데이터 계층 분리)
- vendor flexibility(락인 완화)
- governed autonomy(정책 범위 내 자율성)

| 구분 | 모델 층 메시 (Mesh LLM) | 에이전트 층 메시 (Agentic Mesh) |
|------|------------------------|-------------------------------|
| 분산 대상 | 모델 가중치·레이어 | 완성된 에이전트의 조정 |
| 대표 구현 | iroh Mesh LLM, Petals, Parallax | A2A, kagent, Dataiku LLM Mesh |
| 핵심 프로토콜 | QUIC P2P 파이프라인 | A2A JSON 메시지 교환 |
| 병목 | 네트워크 지연 | 조정 오버헤드·거버넌스 |
| 목표 | 대형 모델을 소형 기기 협력 실행 | 다수 에이전트의 발견·위임·협업 |

**함의 (So what)**
- **[조직]** 두 개념을 하나의 예산 항목으로 묶지 말고, 조정 메시(애플리케이션 팀)와 모델 메시(인프라 R&D)를 분리해 책임자를 다르게 둔다.
- **[산업]** A2A(Google)·kagent(Solo.io)가 조정 프로토콜 표준을, iroh·Parallax가 분산 추론 런타임을 각각 선점하려 경쟁한다.

**지켜볼 것**: A2A가 Linux Foundation 거버넌스로 얼마나 빠르게 벤더 중립 표준이 되는가.

### 2-3. 적용과 사례 — 에이전트 메시는 상용에 진입했고, 모델 메시는 실험대에 있다

**핵심 한 줄**: 에이전트 메시는 상용, 모델 메시는 실험이다.

두 층의 성숙도는 뚜렷이 갈린다. 성숙도 라벨로 표시하면 에이전트 메시는 회복기, 모델 메시는 태동기다.

**에이전트 메시 (회복기·즉시)**: CB Insights 기준 2026년 중반 기업의 약 31%가 최소 1개 AI 에이전트를 프로덕션에서 운영하며, 은행·보험이 약 47%로 최선두다([CB Insights](https://www.cbinsights.com/research/enterprise-ai-agents-market-size/)). 다만 실전 규모는 아직 작다. 12개 기업·16명 실무자 인터뷰 기반 정성 조사에서는 대다수가 여전히 어시스턴트 단계에 머물고, 살아남은 협업 시스템은 예외 없이 phase gate·공유 아티팩트·최종 슈퍼바이저를 갖췄다고 관찰된다([Micheal Lanham, Medium, 정성 인용]). 오픈소스 진영에서는 쿠버네티스 네이티브 프레임워크 kagent가 에이전트의 합류·이탈·이동을 수동 재구성 없이 처리하고, 에이전트 간 호출에 mTLS 암호화와 지능형 라우팅을 제공한다([kagent](https://kagent.dev/blog/inside-kagent-oss-ent-ai-meshes)).

**모델 메시 (태동기·1년+)**: 학술 벤치마크는 진전을 보인다. Parallax는 이종 GPU 풀을 2단계 스케줄러로 관리해 Petals 대비 처리량을 평균 1.58배(최대 3.6배), 지연을 평균 1.66배(최대 3.2배) 개선했다([arXiv](https://arxiv.org/abs/2509.26182)). 반면 소비자 하드웨어 실측은 아직 거칠다. 한 독립 테크 블로그의 실측(공식 벤치마크 아님)에서는 Mac Studio 2대·1Gbps 환경에서 초당 약 10토큰이 나왔고, 네트워크 지연이 핵심 병목이라 LAN·메트로망에서는 동작하나 글로벌 WAN에서는 어렵다고 보고됐다([Developers Digest, 정성 인용]). 커뮤니티 반응(179포인트·41댓글)의 핵심 논쟁도 "네트워크 분산이 로컬 RAM/NVMe 대비 얼마나 느린가"였고, 공식 벤치마크 부재가 지적됐다([Hacker News, 정성 인용]).

다음은 Petals 대비 Parallax의 상대 성능이다. 검증된 학술 수치만 사용한다.

```
분산 추론 상대 성능 (Petals=1.0 기준, 평균)
- 처리량(throughput)  ▓▓▓▓▓▓▓▓░░ 1.58배
- 지연 개선(latency)  ▓▓▓▓▓▓▓▓░░ 1.66배
- 처리량(최대)        ▓▓▓▓▓▓▓▓▓▓ 3.60배

Bar는 상대 배수, 데이터: Parallax arXiv 2509.26182 (2025~2026)
```

**함의 (So what)**
- **[조직]** 에이전트 메시는 지금 PoC 가능하나 팀 크기를 3~4개로 제한하고, 모델 메시는 프로덕션 도입을 보류한 채 온프렘 실험만 허용한다.
- **[산업]** 은행·보험이 프로덕션 채택 47%로 앞서, 규제 산업이 오히려 조기 도입자로 등장했다.
- **[패러다임]** 대형 모델 실행이 "단일 GPU 서버 구매"에서 "여러 소형 노드의 협력"으로 이동하기 시작했다.

**지켜볼 것**: Mesh LLM 진영이 재현 가능한 공식 벤치마크와 공정성 보장을 내놓는지.

### 2-N. 좌우 비교 — 중앙집중과 메시는 무엇이 달라졌는가

| 차원 | 중앙집중 (그 전) | 메시 (현재) | Δ |
|------|-----------------|------------|---|
| 모델 실행 | 단일 대형 GPU 서버 | 여러 소형 노드 파이프라인 분산 | 수직 → 수평 |
| 에이전트 조정 | 단일 오케스트레이터에 하드코딩 | 표준 프로토콜로 동적 발견·위임 | 정적 → 동적 |
| 확장 방식 | 서버 사양 증설(수직) | 노드 추가(수평) | 자본집약 → 협력 |
| 벤더 종속 | 단일 스택 락인 | vendor flexibility 지향 | 락인 → 완화 |
| 거버넌스 | 중앙 통제 용이 | 분산되어 통제 난이도 상승 | 리스크 증가 |

**왜 진짜 중요한가**
두 층이 따로 움직였다면 각각 별개 실험으로 그쳤다. 같은 분산 토폴로지가 모델 층과 에이전트 층에서 동시에 나타났기 때문에, 조직은 "무엇을 중앙에 남기고 무엇을 메시로 풀 것인가"를 한 번에 결정해야 한다. 중앙집중이 준 유일한 이점이 통제였다는 점에서, 메시 전환은 거버넌스 재설계를 강제한다.

다음 섹션은 이 전환이 우리 조직·산업·기술 패러다임에 무엇을 의미하는지 본다.

---

## 3. 인사이트 — 메시는 아키텍처 선택이 아니라 거버넌스 결정이다

이 섹션은 "메시 전환이 조직 운영, 산업 구조, 기술 가정에 각각 무엇을 바꾸는가"에 답한다.

### 3-1. 조직 차원 — 작게 시작하고 통제 장치를 먼저 심어라

국내 산업 관점(KOITA 프레임)에서 보면, 메시는 대규모 인프라 투자보다 운영 규율의 문제로 다가온다. 실무 관찰에서 살아남은 멀티에이전트 시스템은 예외 없이 phase gate·공유 아티팩트·최종 슈퍼바이저를 갖췄고, 실전 팀 크기는 조정 오버헤드 탓에 보통 3~4개로 제한됐다. 거대 자율 메시를 처음부터 노리는 접근은 사고 위험이 크다.

- **[조직]** 3분기 안에 조정 메시 PoC를 착수하되, 에이전트 3~4개·phase gate·슈퍼바이저를 필수 조건으로 건다(책임자: AI 플랫폼 리드).
- **[조직]** 모델 분산 추론은 온프렘·홈랩 실험으로만 격리하고 프로덕션 트래픽을 태우지 않는다(책임자: 인프라 R&D).

### 3-2. 산업 차원 — 조정 레이어 표준을 놓고 표준 전쟁이 시작됐다

시장 구조는 조정 레이어 표준을 선점하려는 경쟁으로 재편된다. Google은 A2A로 벤더 중립 상호운용 표준을 밀고, Solo.io는 kagent로 쿠버네티스 네이티브 오픈소스 메시를 제시하며, Dataiku는 LLM Mesh를 엔터프라이즈 구축 패러다임으로 포지셔닝한다. 동시에 기존 BPM(Business Process Management)·RPA(Robotic Process Automation) 플랫폼은 비결정적·자율적 에이전트를 다루도록 진화하라는 압박을 받는다([Forrester](https://www.forrester.com/blogs/predictions-2026-ai-agents-changing-business-models-and-workplace-culture-impact-enterprise-software/)).

- **[산업]** A2A(Google)·kagent(Solo.io)·Dataiku가 조정 표준을 두고 경쟁하며, 승자가 에이전트 생태계의 관문을 쥔다.
- **[산업]** BPM·RPA 벤더(전통 자동화 플랫폼)가 자율 에이전트 대응으로 제품을 재설계하지 않으면 조정 레이어 신흥주자에 자리를 내준다.

### 3-3. 패러다임 차원 — 확장과 통제의 가정이 동시에 뒤집힌다

메시가 바꾸는 것은 도구가 아니라 두 가지 근본 가정이다. 하나는 "AI 확장은 더 큰 중앙 자원"이라는 스케일 가정이고, 다른 하나는 "통제는 중앙집중으로 확보한다"는 거버넌스 가정이다.

| 폐기된 가정 | 새 가정 |
|------------|---------|
| "AI 확장 = 더 큰 중앙 GPU 서버" | "AI 확장 = 노드가 협력하는 수평 메시" |
| "에이전트 조정 = 하나의 오케스트레이터에 고정" | "에이전트 조정 = 표준 프로토콜 위 동적 발견" |
| "통제는 중앙집중으로 확보한다" | "통제는 정책 범위 내 자율성(governed autonomy)으로 설계한다" |

- **[패러다임]** 스케일의 정의가 자본집약적 중앙 증설에서 노드 협력으로 이동하며, 소형 하드웨어의 전략적 가치가 오른다.

**왜 진짜 중요한가**
메시는 성능 최적화 기법으로 오해되기 쉽지만, 실제로는 통제권의 재배치다. 중앙 오케스트레이터를 없앤 대가로 조직은 관측성·ID·정책 집행을 분산 환경에서 다시 세워야 한다. Gartner가 2027년까지 거버넌스 공백 사고로 기업 40%가 자율 에이전트를 강등·폐기한다고 본 이유가 여기 있다([Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-05-26-gartner-says-applying-uniform-governance-across-ai-agents-will-lead-to-enterprise-ai-agent-failure)). 아키텍처를 메시로 바꾸는 순간, 승패는 기술이 아니라 거버넌스 설계에서 갈린다.

(권위 인용은 프론트매터에 명시한 사유로 생략하고, 위 McKinsey·Gartner·IEEE 기관 정의를 프레임으로 사용했다.)

다음 섹션은 이 판단을 시점별 전망과 행동 계획으로 옮긴다.

---

## 4. 향후 전망 — 조정 메시부터 잠그고, 모델 메시는 신호를 추적하라

이 섹션은 "어느 시점에 무엇이 펼쳐지고, 우리 조직이 어떻게 대응할지"에 답한다.

### 4-1. Three Horizons 전망 (Predictions Calibration)

| Horizon | 기간 | 전망 | 검증 시점·기각 조건 |
|---------|------|------|---------------------|
| **H1 (단기)** | ~6개월 | 국내 대기업의 조정 메시 PoC가 확산되고, A2A 채택 사례가 늘어난다. 모델 메시는 홈랩·커뮤니티 실험에 머문다 (가능성 높음, >60%) | 2026-12까지 A2A 기반 상용 사례 다수 공개 안 되면 기각 |
| **H2 (중기)** | 1~2년 | Gartner Stage3 도달로 협업 에이전트가 2027년 조직의 약 1/3에 자리한다. 동시에 거버넌스 사고로 40%가 자율 에이전트를 강등·폐기한다 (시나리오, <60%) | 2027년 프로덕션 사고 보고가 미미하면 기각 |
| **H3 (장기)** | 3~5년 | Gartner Stage5(2029)에서 지식근로자 50%가 에이전트를 직접 구축하고, 모델 메시가 엣지·온디바이스 협력과 결합한다 (시나리오, <60%) | 2029까지 지식근로자 에이전트 구축 비율 20% 미만이면 기각 |

### 4-2. 리스크와 대응

| 리스크 | 등급 | 대응 |
|--------|------|------|
| 거버넌스 공백으로 자율 에이전트 사고 | 높음 | ID·관측성·정책 집행을 PoC 착수 전에 설계, 슈퍼바이저 필수 |
| 모델 메시 네트워크 지연 병목 | 중간 | 프로덕션 배제, LAN·온프렘 실험으로만 제한 |
| 에이전트 조정 오버헤드 | 중간 | 팀 크기 3~4개 제한, phase gate 도입 |
| 조정 프로토콜 표준 파편화 | 중간 | 벤더 중립 A2A 우선 채택, 단일 스택 락인 회피 |

### 4-3. 행동 등급 (Now / Next / Later)

| 등급 | 액션 | 담당자 | 일정 | KPI / 기각 조건 |
|------|------|--------|------|-----------------|
| **Now (이번 분기)** | 에이전트 3~4개 규모 조정 메시 PoC 착수 (A2A 기반) | AI 플랫폼 리드 | ~3개월 | PoC 1건 가동 / 착수 실패 시 재검토 |
| **Now** | 분산 환경 거버넌스(ID·관측성·정책) 설계 선행 | 보안·플랫폼 | ~3개월 | 정책 프레임 문서화 |
| **Next (3~6개월)** | 모델 분산 추론 온프렘 벤치마크 재현 실험 | 인프라 R&D | 3~6개월 | 재현 벤치마크 확보 / 지연 병목 확인 시 보류 |
| **Later (6개월+)** | A2A·kagent·LLM Mesh 표준 경쟁 추적, 벤더 채택 결정 | 아키텍처 | 6개월+ | 표준 안정화 신호 모니터링 |

### 4-4. 행동 요청 (CTA)

- **의사결정 필요 사항**: 조정 메시 PoC 예산 승인 여부. 판단 기준은 규제 산업(은행·보험)의 프로덕션 채택 47% 선행 사례다.
- **다음 단계**: A2A 기반 3~4 에이전트 PoC 설계서 작성 | 책임자: AI 플랫폼 리드 | 일정: 3주 내.
- **후속 보고 시점**: 2026-10 분기 리포트에서 PoC 진행과 표준 동향 업데이트.

### 4-5. 지난 분기 예측 회고

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 회고 표를 추가한다.

---

## Appendix

### A. 생태계 핵심 플레이어

| 플레이어 | 층 | 역할 | 라이선스/거버넌스 |
|---------|-----|------|------------------|
| Google A2A | 에이전트 | 벤더 간 상호운용 프로토콜 | Apache-2.0, Linux Foundation |
| Solo.io kagent | 에이전트 | 쿠버네티스 네이티브 오픈소스 메시 | 오픈소스 |
| Dataiku LLM Mesh | 에이전트 | 엔터프라이즈 구축 패러다임 | 벤더 |
| iroh Mesh LLM | 모델 | P2P 분산 추론 도구 | MIT |
| Petals / Parallax | 모델 | 분산 추론 런타임·연구 | 오픈소스/연구 |

### B. 예상 Q&A

**Q1**: Mesh LLM을 지금 프로덕션에 쓸 수 있나?
**A1**: 권장하지 않는다. 네트워크 지연이 핵심 병목이라 LAN·온프렘 실험 수준이며, 공식 벤치마크와 공정성 보장이 아직 부재하다.

**Q2**: Agentic Mesh와 Mesh LLM 중 먼저 손대야 할 것은?
**A2**: 에이전트 조정 메시다. 프로덕션 채택 약 31%로 상용 진입했고, A2A 같은 표준이 이미 궤도에 올랐다.

**Q3**: 왜 은행·보험이 조기 도입자인가?
**A3**: 정형화된 프로세스와 강한 거버넌스 문화가 phase gate·슈퍼바이저 요구와 맞아, 통제 가능한 범위에서 에이전트 협업을 적용하기 쉽다.

## Glossary — 이 리포트에서 쓴 용어

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| LLM | Large Language Model | 대규모 언어 모델 |
| P2P | Peer-to-Peer | 중앙 서버 없이 노드끼리 직접 연결 |
| A2A | Agent2Agent | 벤더 간 에이전트 상호운용 프로토콜(Google) |
| PoC | Proof of Concept | 개념 검증 |
| SSOT | Single Source of Truth | 단일 진실원천 |
| QUIC | Quick UDP Internet Connections | UDP 기반 저지연 전송 프로토콜 |
| mTLS | mutual TLS | 상호 인증 암호화 연결 |
| BPM | Business Process Management | 비즈니스 프로세스 관리 플랫폼 |
| RPA | Robotic Process Automation | 로봇 프로세스 자동화 |

## 출처

1. [Announcing the Agent2Agent Protocol (A2A)](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/) — Google Developers Blog, 2025-04 (Tier 0)
2. [2026 Hype Cycle for Agentic AI](https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai) — Gartner, 2026 (Tier 0)
3. [Gartner Predicts 40% of Enterprise Apps Will Feature Task-Specific AI Agents by 2026](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025) — Gartner, 2025-08-26 (Tier 0)
4. [Gartner Says Applying Uniform Governance Across AI Agents Will Lead to Enterprise AI Agent Failure](https://www.gartner.com/en/newsroom/press-releases/2026-05-26-gartner-says-applying-uniform-governance-across-ai-agents-will-lead-to-enterprise-ai-agent-failure) — Gartner, 2026-05-26 (Tier 0)
5. [Rethinking enterprise architecture for the agentic era](https://www.mckinsey.com/capabilities/mckinsey-technology/our-insights/rethinking-enterprise-architecture-for-the-agentic-era) — McKinsey, 2026 (Tier 0)
6. [Reimagining tech infrastructure for agentic AI](https://www.mckinsey.com/capabilities/mckinsey-technology/our-insights/reimagining-tech-infrastructure-for-and-with-agentic-ai) — McKinsey, 2026 (Tier 0)
7. [Predictions 2026: AI Agents Impact Enterprise Software](https://www.forrester.com/blogs/predictions-2026-ai-agents-changing-business-models-and-workplace-culture-impact-enterprise-software/) — Forrester, 2026 (Tier 0)
8. [Enterprise AI agents & copilots: growth projections](https://www.cbinsights.com/research/enterprise-ai-agents-market-size/) — CB Insights, 2026 (Tier 0)
9. [a2aproject/A2A 공식 스펙 저장소](https://github.com/a2aproject/A2A) — GitHub / A2A Project, 2025-2026 (Tier 1)
10. [Agentic mesh: The future of enterprise agent ecosystems](https://www.infoworld.com/article/3978819/agentic-mesh-the-future-of-enterprise-agent-ecosystems.html) — InfoWorld, 2026 (Tier 1)
11. [AI Agentic Mesh: Building Enterprise Autonomy](https://www.computer.org/publications/tech-news/trends/ai-agentic-mesh) — IEEE Computer Society, 2026 (Tier 1)
12. [Mesh-LLM/mesh-llm ROADMAP.md](https://github.com/Mesh-LLM/mesh-llm/blob/main/ROADMAP.md) — GitHub / Mesh-LLM, 2026 (Tier 1)
13. [Build Agentic Apps With an LLM Mesh](https://pages.dataiku.com/oreilly-tech-guide-llm-mesh) — Dataiku / O'Reilly, 2026 (Tier 1)
14. [Mesh LLM: distributed AI computing on iroh](https://www.iroh.computer/blog/mesh-llm) — iroh.computer, 2026-07-11 (Tier 1)
15. [Parallax: Efficient LLM Inference Service over Decentralized Environment](https://arxiv.org/abs/2509.26182) — arXiv, 2025-2026 (Tier 2)
16. [Architecting Open Source and Enterprise AI Agent Meshes for 2026](https://kagent.dev/blog/inside-kagent-oss-ent-ai-meshes) — kagent.dev / Solo.io, 2026 (Tier 2)
17. [LLM-Based Multi-Agent Orchestration: A Survey](https://doi.org/10.3390/fi18060326) — Future Internet (MDPI, peer-reviewed), 2026 (Tier 2)
18. [Mesh LLM: distributed AI computing on iroh (토론)](https://news.ycombinator.com/item?id=48876505) — Hacker News, 2026-07 (Tier 3, 정성 인용)
19. [Mesh LLM: Run 235B Models Across Your Home Lab](https://www.developersdigest.tech/blog/mesh-llm-distributed-inference-iroh) — Developers Digest, 2026-07 (Tier 3, 정성 인용)
20. [Multi-Agent in Production in 2026: What Actually Survived](https://medium.com/@Micheal-Lanham/multi-agent-in-production-in-2026-what-actually-survived-f86de8bb1cd1) — Micheal Lanham (Medium), 2026-04 (Tier 3, 정성 인용)

*Tier 분포*: Tier 0 (1차) 8건 / 총 20건 = **40%**. Tier 1 6건. Tier 2 3건. Tier 3 3건 = 15% (≤20%).

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: trend-style-guide v3.1.0 (deep-research). 4개 H2 구조 + 이모지 0 + R1~R14 강제. field_methodology 서브프로파일.*
*생성: 2026-07-15*

<!-- nav-start -->
---

← [이전 2026-07-13](<20260713-AI-심층분석-orca-ade-agent-development-environment>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-07-17](<20260717-AI-심층분석-claude-cowork-모바일웹-확장>) →
<!-- nav-end -->
