# 월드 모델은 LLM을 대체하지 않는다 — 역할을 나눠 가진다

*📅 2026-06-01*

---

> 작성일: 2026-06-01 | 작성: AI 리서치팀

---

## 1. Executive Summary — 대체가 아니라 분업이 정답이다

**월드 모델은 LLM을 대체하지 않고 역할을 나눠 가진다.** 2026년 들어 AMI Labs·World Labs가 각각 10억 달러 규모 라운드를 닫으며 자본이 월드 모델로 빠르게 몰렸다. 그런데도 같은 기간 엔터프라이즈의 81%는 LLM 계열 모델을 3종 이상 쓰고 있다. 돈은 새 패러다임으로 흐르지만, 일은 여전히 언어 모델이 한다.

월드 모델(World Model, 물리·공간·시간의 작동 방식을 내부에 학습해 다음 상태를 예측·시뮬레이션하는 AI)과 LLM(Large Language Model, 대규모 언어 모델·다음 토큰 예측 기반)은 잘하는 일이 다르다. 한쪽은 "다음에 무슨 일이 벌어지는가"를, 다른 쪽은 "다음에 무슨 말을 하는가"를 예측한다.

**상황**: Meta·DeepMind·World Labs가 1년 사이 월드 모델 3종을 공개했고, LLM 회의론자 Yann LeCun이 10억 달러를 들고 독립했다.
**판단**: 우리 조직 입장에서 이것은 "LLM을 버려라"가 아니라 "물리·공간 작업에 새 도구 축이 생겼다"로 읽어야 한다.
**액션**: LLM 기반 워크플로는 유지하되, 로보틱스·시뮬레이션·3D 자산이 닿는 영역에서만 월드 모델 PoC를 분리해 시작한다.
**신뢰도**: 중간 — 확인한 핵심 출처 16개, 1차 출처(Tier 0) 6개(Meta·DeepMind·Gartner·a16z·arXiv 포함). 단, 상용 성숙도 수치는 대부분 데모 기준이라 보수적으로 해석.

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (전기 대비) | 기준/출처 |
|------|------|---------------|----------|
| AMI Labs 시드 라운드 | 10.3억 달러 | n/a (신규, 유럽 최대 시드) | 2026-03, [TechCrunch](https://techcrunch.com/2026/03/09/yann-lecuns-ami-labs-raises-1-03-billion-to-build-world-models/) |
| V-JEPA 2 로봇 pick-and-place 성공률 | 65~80% | n/a (신규, 미지 환경) | 2025-06, [Meta](https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks/) |
| 물리 추론(IntPhys 2) 인간 vs 모델 | 85~95% vs 우연 수준 | n/a (신규 벤치) | 2025-06, [Meta](https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks/) |
| 엔터프라이즈 다중 모델(LLM) 사용 | 81% | +13%p (1년 내) | 2026, [a16z](https://a16z.com/where-enterprises-are-actually-adopting-ai/) |
| Genie 3 실시간 생성 | 720p · 24fps · 1분 메모리 | n/a (신규) | 2025-08, [DeepMind](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/) |

![“My prediction is that ‘world models’ will be the next buzzword,” AMI Labs CEO Alexandre LeBrun told TechCrunch. “In six months, every company will...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260601/20260601_marketing_person_01.webp)
*(“My prediction is that ‘world models’ will be the next buzzword,” AMI Labs CEO Alexandre LeBrun told TechCrunch. “In six months, every company will..., 출처: https://techcrunch.com/2026/03/09/yann-lecuns-ami-labs-raises-1-03-billion-to-build-world-models/)*


(이 표 수치는 본문에서 재인용하지 않는다.)

### Top Takeaways

- **월드 모델은 물리, LLM은 언어를 맡는다**: 두 패러다임은 예측 대상 자체가 다르다. V-JEPA 2는 토큰이 아니라 추상 상태 변화를 예측한다([Meta](https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks/)).
- **데모는 화려하지만 프로덕션은 좁다**: Genie 3는 인상적이지만 지속 시간이 수 분, 액션 공간이 제한적이라고 DeepMind가 직접 명시했다([DeepMind](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/)).
- **LLM도 내부 세계를 일부 갖는다**: Othello-GPT 연구는 LLM이 보드 상태를 인과적으로 인코딩함을 보였다. "LLM은 세계를 전혀 모른다"는 단정은 과장이다([Mitchell](https://aiguide.substack.com/p/llms-and-world-models-part-2)).
- **현장 흐름은 결합이다**: 임바디드 에이전트 연구는 LLM의 추론과 월드 모델의 물리 시뮬레이션을 결합하는 하이브리드를 표준으로 본다([arXiv](https://arxiv.org/pdf/2506.22355)).

![Evidence For (and Against) Emergent World Models in LLMs](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260601/20260601_marketing_architecture_01.webp)
*(Evidence For (and Against) Emergent World Models in LLMs, 출처: https://aiguide.substack.com/p/llms-and-world-models-part-2)*


**왜 진짜 중요한가**
"대체냐 공존이냐"는 기술 토론처럼 보이지만 실제로는 예산 배분 질문이다. 대체론을 믿고 LLM 투자를 줄이면 지금 돌아가는 매출 워크플로가 무너지고, 공존을 무시하고 월드 모델을 외면하면 로보틱스·시뮬레이션 시장의 진입 시점을 놓친다. 두 축을 분리해 관리하는 조직만 다음 2년을 손해 없이 통과한다.

다음 섹션은 두 패러다임이 정확히 무엇이 다르고, 각자 어디까지 검증됐는지를 본다.

---

## 2. 핵심 내용 — 같은 단어로 다른 일을 한다

이 섹션은 "월드 모델과 LLM은 무엇이 다르고, 대체론은 어디까지 근거가 있는가"에 답한다.

### 2-1. 두 패러다임은 예측하는 대상이 다르다

**핵심 한 줄**: LLM은 다음 단어를, 월드 모델은 다음 상태를 예측한다.

LLM은 텍스트 토큰의 다음 항목을 확률로 예측한다. 인터넷 텍스트를 압축해 언어·지식·추론 패턴을 담는다. 월드 모델은 다르다. 영상·센서·이미지 같은 관측을 받아, 행동을 가했을 때 세계가 어떻게 변하는지를 예측한다.

Meta의 V-JEPA 2(Video Joint Embedding Predictive Architecture, 영상 기반 결합 임베딩 예측 구조)는 이 차이를 구조로 보여준다. 픽셀이나 토큰을 직접 생성하지 않고, 추상 표현 공간에서 상태 변화를 예측한다. 100만 시간 이상의 영상을 자기지도학습(SSL, Self-Supervised Learning·정답 라벨 없이 데이터 자체에서 학습)으로 흡수했고, 로봇 동작 데이터는 단 62시간만 더했다([Meta](https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks/)).

LeCun의 비유가 이 구분을 압축한다. 그는 LLM이 "투영 공간(projection space)"이 없다고 본다. 세계의 내부 표현 없이 언어 통계만 다룬다는 뜻이다([Medium](https://medium.com/state-of-the-art-technology/world-models-vs-word-models-why-lecun-believes-llms-will-be-obsolete-23795e729cfa)).

| 차원 | LLM (언어 모델) | 월드 모델 |
|------|-----------------|-----------|
| 예측 대상 | 다음 텍스트 토큰 | 다음 세계 상태·시뮬레이션 |
| 입력 | 주로 텍스트 | 영상·센서·공간·3D |
| 강점 | 언어·지식·코딩·추론 | 물리·공간·인과·계획 |
| 대표 모델 | GPT·Claude·Gemini | V-JEPA 2·Genie 3·Marble |
| 성숙도 | 상용 대규모 | 데모~초기 상용 |

**함의 (So what)**
- **[조직]** AI 도입 검토자는 작업을 "언어 작업"과 "물리·공간 작업"으로 먼저 분류한다. 분류 책임자는 PM, 시점은 즉시.
- **[패러다임]** "하나의 거대 모델이 모든 지능을 담는다"는 가정이 "지능은 모달리티별로 분업한다"는 가정으로 옮겨간다.

**지켜볼 것**: V-JEPA 계열이 언어 reasoning 벤치마크에 진입하는지 여부.

### 2-2. 대체론은 로보틱스에서 가장 강하고, 일반 업무에서 가장 약하다 — 태동기·1년+·중요

**핵심 한 줄**: 월드 모델의 대체 근거는 로봇 앞에서만 강하다.

대체론의 정점에는 LeCun이 있다. 그는 2025년 11월 Meta를 떠나 AMI Labs를 세웠고, 2026년 3월 10억 3천만 달러를 시드로 모았다. 유럽 스타트업 역사상 최대 시드다([TechCrunch](https://techcrunch.com/2026/03/09/yann-lecuns-ami-labs-raises-1-03-billion-to-build-world-models/)). 그는 "LLM은 3~5년 내 구식이 된다"고 단언했다([Newsweek](https://www.newsweek.com/nw-ai/ai-impact-interview-yann-lecun-artificial-intelligence-2054237)).

근거가 가장 단단한 곳은 로보틱스다. V-JEPA 2를 얹은 로봇은 한 번도 본 적 없는 물체를 새 환경에서 집어 옮기는 데 65~80% 성공했고, 재학습이 필요 없었다. NVIDIA Cosmos 대비 최대 30배 빠른 zero-shot 플래닝을 보였다([VentureBeat](https://venturebeat.com/ai/metas-new-world-model-lets-robots-manipulate-objects-in-environments-theyve-never-encountered-before)). LLM은 이런 물리 조작을 직접 수행하지 못한다.

그러나 같은 V-JEPA 2가 물리 추론 벤치마크 IntPhys 2에서는 우연 수준에 머문다. 인간은 85~95%를 맞춘다([Meta](https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks/)). 즉 좁은 조작은 잘하지만, 일반적 물리 상식 추론은 아직 인간 발끝에도 못 미친다. 코딩·문서·고객 응대 같은 언어 중심 업무에서 월드 모델이 LLM을 대체한다는 근거는 사실상 없다.

```
물리 추론(IntPhys 2) 정확도 — 인간 vs 현재 월드 모델
- 인간            ▓▓▓▓▓▓▓▓▓░ 85~95%
- 월드 모델(V-JEPA2) ▓▓▓▓▓░░░░░ ~50% (우연 수준)

데이터: Meta V-JEPA 2 벤치마크, 2025-06. Bar는 정확도 근사.
```

**함의 (So what)**
- **[산업]** 로보틱스·자율주행 벤더(Meta·NVIDIA·Wayve)는 월드 모델로 이동하지만, SaaS·검색·문서 벤더(OpenAI·Anthropic·Google 검색)는 LLM 중심을 유지한다.
- **[패러다임]** "범용 지능 한 방"에서 "작업 영역별 최적 패러다임"으로 시장이 갈라진다.

**지켜볼 것**: AMI Labs가 3~5년 안에 언어 작업에서 LLM을 따라잡는 첫 증거를 내는지.

### 2-3. 데모는 강력하지만 프로덕션 경계가 좁다

**핵심 한 줄**: 화려한 영상과 쓸 수 있는 제품 사이 갭이 크다.

DeepMind의 Genie 3는 텍스트만으로 720p·24fps의 탐색 가능한 3D 세계를 실시간 생성한다([DeepMind](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/)). World Labs의 Marble은 이미지 한 장을 편집 가능한 3D 환경으로 바꾼다([TechCrunch](https://techcrunch.com/2025/11/12/fei-fei-lis-world-labs-speeds-up-the-world-model-race-with-marble-its-first-commercial-product/)). 데모만 보면 대체 서사가 설득력 있어 보인다.

![Marble’s input to output pipeline Image Credits: World Labs](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260601/20260601_marketing_architecture_03.webp)
*(Marble’s input to output pipeline Image Credits: World Labs, 출처: https://techcrunch.com/2025/11/12/fei-fei-lis-world-labs-speeds-up-the-world-model-race-with-marble-its-first-commercial-product/)*


문제는 경계다. DeepMind는 Genie 3의 한계를 직접 5가지로 명시했다. 액션 공간이 제한적이고, 멀티에이전트 상호작용이 약하며, 지리 정확도가 떨어지고, 텍스트 렌더링에 문제가 있고, 지속 시간이 수 분에 그친다. 일관성 유지도 1분 메모리가 한계다.

2026년 들어 평가 기준 자체가 바뀌었다. "비디오가 얼마나 리얼한가"에서 "닫힌 루프에서 실제로 쓸모 있는가, 제어 가능한가"로 이동했다. 현재 월드 모델이 실제로 유용한 영역은 오프라인 정책 평가, 합성 시나리오 생성, 좁은 도메인의 행동 리허설로 한정된다([Medium](https://medium.com/@graison/beyond-the-video-hype-why-world-models-feel-different-in-2026-88486a295fe3)).

**함의 (So what)**
- **[조직]** 데모 영상을 근거로 도입을 결정하지 말고, 닫힌 루프 PoC 성공률을 KPI로 잡는다. 책임자는 기술 검토 리드, 시점은 PoC 단계부터.
- **[산업]** 콘텐츠·게임 업계가 먼저 채택하지만, "AI 슬롭" 양산 우려가 함께 붙는다.

**지켜볼 것**: Genie 3 지속 시간이 수 분에서 수십 분으로 늘어나는 시점.

### 2-4. "LLM은 세계를 모른다"는 비판에는 반론이 있다

**핵심 한 줄**: LLM도 작은 세계 모델을 내부에 갖고 있다.

대체론의 핵심 전제는 "LLM은 세계를 전혀 이해 못 한다"이다. 이 전제 자체가 학계에서 흔들린다. Othello-GPT 연구가 대표적이다. 보드 게임 합법 수만 예측하도록 훈련한 작은 트랜스포머가, 내부에 보드 전체 상태를 표현하고 있었다. Neel Nanda는 선형 probe로 99.5% 정확도로 보드 상태를 디코딩했고, 그 표현이 인과적임을 보였다([Nanda](https://www.neelnanda.io/mechanistic-interpretability/othello)).

다만 반론의 반론도 있다. 2024년 후속 연구는 Othello-GPT가 깔끔한 알고리즘이 아니라 "휴리스틱 뭉치(bag of heuristics)"로 작동한다고 봤다. Melanie Mitchell은 균형 잡힌 결론을 낸다. LLM에 인과적·관련 있는 내부 표현이 있다는 증거는 분명하지만, 인간 같은 추상적 세계 모델이 창발한다는 주장은 아직 강한 근거가 없다는 것이다([Mitchell](https://aiguide.substack.com/p/llms-and-world-models-part-2)).

| 주장 | 근거 강도 | 핵심 출처 |
|------|----------|----------|
| "LLM은 세계를 전혀 모른다" | 약함 (반증 존재) | Othello-GPT 인과적 표현 |
| "LLM은 완전한 세계 모델을 갖는다" | 약함 (휴리스틱 뭉치) | bag of heuristics 연구 |
| "LLM은 부분적·불완전한 내부 표현을 갖는다" | 중간~강함 | Mitchell 종합 |

**왜 진짜 중요한가**
대체 서사의 토대가 흔들린다는 점이 중요하다. "LLM은 세계를 모른다"가 약한 전제라면, "월드 모델이 LLM을 갈아치운다"도 약한 결론이 된다. 실제 데이터는 한쪽의 완승이 아니라 두 패러다임의 부분적 강점을 가리킨다.

다음 섹션은 이 차이가 조직·산업·기술 패러다임에 무엇을 의미하는지 본다.

---

## 3. 인사이트 — 결합이 이긴다, 단 영역별로 속도가 다르다

이 섹션은 "이 변화가 우리 조직·산업·기술 패러다임에 무엇을 의미하는가"에 답한다.

### 3-1. 조직 차원 — 작업을 모달리티로 쪼개야 도구 선택이 풀린다

비전공 실무자에게 가장 실용적인 프레임은 "대체 여부"가 아니라 "작업 분류"다. 문서 작성·코드·요약·고객 응대는 LLM이 압도적으로 우위다. 로봇 제어·3D 시뮬레이션·공간 설계는 월드 모델이 새 선택지를 연다. 두 영역이 겹치는 자율 에이전트에서는 결합이 답이다.

Gartner는 2026년 말 엔터프라이즈 앱의 40%가 task-specific AI 에이전트를 탑재한다고 본다(2025년 5% 미만에서 급증). 더 중요한 신호는 2029년까지 물리 환경에서 나오는 trajectory 데이터가 모든 디지털 AI 데이터 합의 10배가 된다는 전망이다([Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025)). 물리 데이터가 폭증하면 그 데이터를 다룰 월드 모델 수요도 따라온다.

- **[조직]** 즉시: PM이 자사 핵심 워크플로를 "언어 vs 물리·공간"으로 태깅하는 1페이지 매트릭스를 만든다.
- **[조직]** 3~6개월: 물리·공간 작업이 있는 팀만 월드 모델 PoC 예산을 분리 배정한다. 책임자는 해당 도메인 리드.

### 3-2. 산업 차원 — 자본은 갈라지고 모델은 다원화된다

산업 구조는 이미 두 갈래로 갈라졌다. 한쪽은 LeCun의 AMI Labs(10.3억 달러 시드, [TechCrunch](https://techcrunch.com/2026/03/09/yann-lecuns-ami-labs-raises-1-03-billion-to-build-world-models/)), Fei-Fei Li의 World Labs(약 10억 달러, [TechCrunch](https://techcrunch.com/2025/11/12/fei-fei-lis-world-labs-speeds-up-the-world-model-race-with-marble-its-first-commercial-product/))처럼 월드 모델에 베팅한다. NVIDIA Cosmos 채택도 빠르게 늘고 있다([Introl](https://introl.com/blog/world-models-race-agi-2026)). 다른 한쪽은 OpenAI·Anthropic·Google처럼 LLM을 핵심으로 유지하며 월드 모델을 곁에 붙인다.

![Disaggregated Computing for AI: Composable Infrastructure Architecture](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260601/20260601_marketing_architecture_02.webp)
*(Disaggregated Computing for AI: Composable Infrastructure Architecture, 출처: https://introl.com/blog/world-models-race-agi-2026)*


![Yann LeCun raises €500M for AMI Labs while DeepMind's Genie 3 simulates real-time 3D worlds.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260601/20260601_marketing_person_02.webp)
*(Yann LeCun raises €500M for AMI Labs while DeepMind's Genie 3 simulates real-time 3D worlds., 출처: https://introl.com/blog/world-models-race-agi-2026)*


엔터프라이즈 현장의 신호는 분명하다. 81%가 이미 3개 이상 모델 패밀리를 동시에 쓴다([a16z](https://a16z.com/where-enterprises-are-actually-adopting-ai/)). "하나의 모델로 통일"이 아니라 "작업별 최적 모델 조합"이 운영 표준이 됐다. 월드 모델은 이 조합에 새로 합류하는 한 축이지, 기존 축을 밀어내는 대체재가 아니다.

- **[산업]** Meta·NVIDIA·Wayve는 로보틱스·자율주행용 월드 모델로, OpenAI·Anthropic·Google은 LLM으로 각자 해자를 판다.
- **[산업]** Autodesk·게임 엔진 업체가 3D 자산 생성에서 World Labs·DeepMind와 먼저 결합한다.

### 3-3. 패러다임 차원 — "하나의 지능"에서 "분업하는 지능"으로

가장 깊은 변화는 가정 자체에 있다. 2023~2024년 지배 가정은 "충분히 큰 LLM 하나가 모든 지능으로 수렴한다"였다. 2026년의 가정은 다르다. 지능은 모달리티별로 분업하며, 언어·물리·공간이 서로 다른 구조를 요구한다.

LeCun 본인도 완전 대체를 말하지 않는다. 그는 미래 AI의 핵심을 월드 모델·추론·계획으로 보면서, LLM에는 "추상적 사고를 언어로 변환하는 작은 역할"을 남긴다([Newsweek](https://www.newsweek.com/nw-ai/ai-impact-interview-yann-lecun-artificial-intelligence-2054237)). 가장 강한 대체론자조차 LLM을 0으로 만들지 않는다. 이것이 핵심이다.

| 폐기된 가정 | 새 가정 |
|------------|---------|
| "큰 LLM 하나가 모든 지능으로 수렴한다" | "지능은 모달리티별로 분업한다" |
| "LLM은 세계를 전혀 모른다" | "LLM은 부분적·불완전한 내부 표현을 갖는다" |
| "대체가 일어난다" | "역할 재분배와 결합이 일어난다" |

- **[패러다임]** "범용 모델 단일 경쟁"에서 "패러다임 포트폴리오 경쟁"으로 게임의 규칙이 바뀐다.

### 3-4. 권위 인용 (Founder Quote)

> **Yann LeCun** (AMI Labs 창업자·튜링상 수상자) · 2025 · [Newsweek](https://www.newsweek.com/nw-ai/ai-impact-interview-yann-lecun-artificial-intelligence-2054237)
>
> "You could memorize every cookbook ever written and still have no idea what food tastes like."
>
> *요리책을 모두 외워도 음식 맛이 어떤지는 전혀 알 수 없다.*
>
> 컨텍스트: LLM이 텍스트 통계만으로는 물리 세계를 grounding하지 못한다는 그의 핵심 논거. 다만 같은 인터뷰에서 그는 LLM을 "언어 변환 보조 역할"로 남겨, 완전 대체가 아닌 역할 축소를 주장한다.

**왜 진짜 중요한가**
세 계층을 종합하면 결론은 하나로 모인다. 조직은 작업을 쪼개고, 산업은 자본을 나누며, 패러다임은 분업으로 이동한다. "대체 vs 공존" 논쟁의 실제 답은 "조건부 분업"이다. 언어는 LLM, 물리는 월드 모델, 자율 에이전트는 둘의 결합이다.

다음 섹션은 이 분업이 어느 시점에 어디까지 펼쳐질지, 우리 조직이 무엇을 준비할지를 본다.

---

## 4. 향후 전망 — 결합 에이전트가 다음 전장이다

이 섹션은 "어느 시점에 무엇이 펼쳐지고, 우리 조직이 어떻게 대응할지"에 답한다.

### 4-1. Three Horizons 전망 (Predictions Calibration)

| Horizon | 기간 | 전망 | 검증 시점·기각 조건 |
|---------|------|------|---------------------|
| **H1 (단기)** | ~6개월 | LLM이 일반 업무의 중심을 유지한다 (단정). 월드 모델은 로보틱스·3D 생성 등 좁은 도메인 상용에 머문다 | 2026-Q4 / 기각: 월드 모델이 언어 reasoning 벤치마크에서 상위권 진입 시 |
| **H2 (중기)** | 1~2년 | LLM과 월드 모델을 결합한 하이브리드 에이전트가 자율 시스템의 표준 아키텍처가 된다 (가능성 높음, >60%) | 2027-2028 / 기각: 한 패러다임이 양쪽 작업 모두 단독 석권 시 |
| **H3 (장기)** | 3~5년 | LeCun 주장대로 월드 모델이 추론·계획의 핵심이 되고 LLM은 언어 인터페이스로 축소될 수 있다 (시나리오, <60%) | 2029-2031 / 기각: LLM이 물리 추론까지 흡수 시 |

### 4-2. 리스크와 대응

| 리스크 | 등급 | 대응 |
|--------|------|------|
| 대체 서사 과신 → LLM 투자 조기 축소 | 높음 | LLM 워크플로는 H1 동안 그대로 유지. 월드 모델은 신규 예산으로만 |
| 데모-프로덕션 갭 무시 → PoC 실패 | 높음 | 데모가 아닌 닫힌 루프 성공률을 도입 KPI로 강제 |
| 월드 모델 외면 → 물리 시장 진입 지연 | 중간 | 로보틱스·시뮬레이션 인접 팀은 모니터링 트랙 가동 |
| 콘텐츠 생성 "AI 슬롭" 양산 | 중간 | 3D 생성물에 품질·출처 검수 게이트 부착 |

### 4-3. 행동 등급 (Now / Next / Later)

| 등급 | 액션 | 담당자 | 일정 | KPI / 기각 조건 |
|------|------|--------|------|-----------------|
| **Now (이번 분기)** | 핵심 워크플로 "언어 vs 물리·공간" 태깅 매트릭스 작성 | PM | 30일 | 매트릭스 1페이지 완성 |
| **Now (이번 분기)** | 월드 모델 데모-프로덕션 갭 내부 브리핑 | 기술 검토 리드 | 30일 | 의사결정자 공유 완료 |
| **Next (3~6개월)** | 물리·공간 작업 보유 팀만 월드 모델 PoC 분리 시작 | 도메인 리드 | Q3 | 닫힌 루프 성공률 ≥60% |
| **Later (6개월+)** | 하이브리드(LLM+월드 모델) 에이전트 아키텍처 추적 | AI 전략 | 6개월+ | 표준화 신호 모니터링 |

### 4-4. 행동 요청 (CTA)

- **의사결정 필요 사항**: "월드 모델을 신규 도구 축으로 별도 관리할지" 결정. 판단 기준은 자사 업무 중 물리·공간 작업 비중.
- **다음 단계**: 작업 분류 매트릭스 작성 | 책임자: PM | 일정: 30일 내.
- **후속 보고 시점**: 2026-Q4 — H1 전망 검증 + PoC 중간 결과.

### 4-5. 지난 분기 예측 회고

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 H1 전망(LLM 중심 유지) 검증 표를 추가한다.

**왜 진짜 중요한가**
H1·H2·H3를 관통하는 메시지는 일관된다. 시간이 갈수록 월드 모델의 역할은 커지지만, 그 경로는 "대체"가 아니라 "결합 후 무게중심 이동"이다. 지금 LLM을 버리는 조직은 H1에서 손해 보고, 월드 모델을 외면하는 조직은 H2에서 뒤처진다.

---

## Appendix

### 주요 월드 모델 비교 (2025~2026)

| 모델 | 주체 | 공개 | 특징 | 성숙도 |
|------|------|------|------|--------|
| V-JEPA 2 | Meta | 2025-06 | 영상 SSL·로봇 조작·오픈소스 | 초기 상용 |
| Genie 3 | Google DeepMind | 2025-08 발표 / 2026-01 제한 공개 | 실시간 3D 환경 생성 | 연구 프리뷰 |
| Marble | World Labs | 2025-11 | 이미지·텍스트→편집 3D | 상용(freemium) |
| Cosmos | NVIDIA | 2025 | 로보틱스·자율주행 합성 데이터 | 상용 |

### 예상 Q&A

**Q1**: 그래서 우리 회사도 지금 월드 모델을 도입해야 하나?
**A1**: 로봇·3D 시뮬레이션·공간 설계 작업이 없다면 H1(향후 6개월) 동안은 LLM에 집중해도 된다. 물리·공간 작업이 있다면 신규 예산으로 PoC만 분리해 시작한다.

**Q2**: LeCun 말대로 LLM이 5년 안에 정말 구식이 되나?
**A2**: 그의 가장 강한 주장조차 LLM을 "언어 변환 보조 역할"로 남긴다. 완전 소멸이 아니라 무게중심 이동으로 읽는 것이 안전하다.

**Q3**: 월드 모델 데모 영상은 이미 완성된 기술 아닌가?
**A3**: DeepMind 본인이 지속 시간 수 분, 액션 공간 제한 등 5가지 한계를 명시했다. 데모와 프로덕션 사이 갭이 크다.

## Glossary — 이 리포트에서 쓴 용어

| 약어/용어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| LLM | Large Language Model | 대규모 언어 모델. 다음 토큰 예측 기반 |
| 월드 모델 | World Model | 물리·공간·시간의 작동을 학습해 다음 상태를 예측·시뮬레이션하는 모델 |
| JEPA | Joint Embedding Predictive Architecture | 토큰·픽셀이 아니라 추상 표현을 예측하는 구조 |
| SSL | Self-Supervised Learning | 정답 라벨 없이 데이터 자체에서 학습하는 방식 |
| zero-shot | — | 사전 재학습 없이 새 상황을 바로 처리 |
| trajectory 데이터 | — | 물리 환경에서 발생하는 행동·이동 궤적 데이터 |

## 출처

1. [Meta — V-JEPA 2 world model and benchmarks](https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks/) — 2025-06 (Tier 0)
2. [CNBC — Meta launches AI world model](https://www.cnbc.com/2025/06/11/meta-launches-ai-world-model-to-advance-robotics-self-driving-cars.html) — 2025-06-11 (Tier 1)
3. [Google DeepMind — Genie 3](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/) — 2025-08 (Tier 0)
4. [blog.google — Project Genie](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/project-genie/) — 2026-01 (Tier 0)
5. [TechCrunch — World Labs Marble](https://techcrunch.com/2025/11/12/fei-fei-lis-world-labs-speeds-up-the-world-model-race-with-marble-its-first-commercial-product/) — 2025-11-12 (Tier 1)
6. [TechCrunch — AMI Labs raises $1.03B](https://techcrunch.com/2026/03/09/yann-lecuns-ami-labs-raises-1-03-billion-to-build-world-models/) — 2026-03-09 (Tier 1)
7. [Medium — World Models vs Word Models (LeCun)](https://medium.com/state-of-the-art-technology/world-models-vs-word-models-why-lecun-believes-llms-will-be-obsolete-23795e729cfa) — 2025 (Tier 2)
8. [Newsweek — LeCun thinks LLMs are nearly obsolete](https://www.newsweek.com/nw-ai/ai-impact-interview-yann-lecun-artificial-intelligence-2054237) — 2025-10 (Tier 1)
9. [Melanie Mitchell — LLMs and World Models, Part 2](https://aiguide.substack.com/p/llms-and-world-models-part-2) — 2026 (Tier 1)
10. [Neel Nanda — Othello-GPT linear emergent world representation](https://www.neelnanda.io/mechanistic-interpretability/othello) — (Tier 2)
11. [Introl — World Models Race 2026](https://introl.com/blog/world-models-race-agi-2026) — 2026 (Tier 2)
12. [Medium — Beyond the Video Hype (2026)](https://medium.com/@graison/beyond-the-video-hype-why-world-models-feel-different-in-2026-88486a295fe3) — 2026 (Tier 2)
13. [Gartner — 40% of enterprise apps with AI agents by 2026](https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025) — 2025-08-26 (Tier 0)
14. [a16z — Where Enterprises are Actually Adopting AI](https://a16z.com/where-enterprises-are-actually-adopting-ai/) — 2026 (Tier 0)
15. [VentureBeat — Meta world model robots manipulate unseen objects](https://venturebeat.com/ai/metas-new-world-model-lets-robots-manipulate-objects-in-environments-theyve-never-encountered-before) — 2025-06 (Tier 1)
16. [arXiv — Embodied AI Agents: Modeling the World (2506.22355)](https://arxiv.org/pdf/2506.22355) — 2025-07 (Tier 0)

*Tier 분포*: Tier 0 (1차) 6건 / 총 16건 = **37.5%**. Tier 1 6건. Tier 2 4건. Tier 3 0건.

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: trend-style-guide v3.1.0 (deep-research). 4개 H2 구조 + 이모지 0 + R1~R14 강제.*
*생성: 2026-06-01*

<!-- nav-start -->
---

← [이전 2026-05-31](<20260531-AI-심층분석-claude-opus-4-8-fast-ultracode>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-06-02](<20260602-AI-심층분석-chatgpt-vs-ai-agent>) →
<!-- nav-end -->
