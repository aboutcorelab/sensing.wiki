# Perplexity 하이브리드 로컬-클라우드 추론 오케스트레이터 — 모델이 아니라 '어디서'를 결정한다

*📅 2026-06-04 · 🔖 hybrid-inference, on-device-llm, edge-cloud, speculative-decoding, llm-routing, perplexity, intel-core-ultra*

---

> 작성일: 2026-06-04 | 작성: AI 리서치팀

---

## 1. Executive Summary — 추론 라우팅 축이 '어떤 모델'에서 '어디서'로 옮겨갔다

**하이브리드 오케스트레이터는 작업 도중 실시간으로 추론 위치를 자동 결정한다.** Perplexity가 Computex 2026(2026-06-02)에서 공개한 로컬-서버 오케스트레이터는 어떤 모델을 쓸지가 아니라 각 작업 조각을 로컬 기기와 클라우드 프런티어 모델 중 어디서 실행할지를 사용자 설정 없이 스스로 판단한다 [S-15, S-12]. 민감 데이터는 Intel Core Ultra Series 3에서 로컬 처리하고, 무거운 추론은 클라우드로 보낸다 [S-14].

**상황**: 클라우드 단독 배치도 엣지 압축 단독도 지연·프라이버시·비용·개인화 문제로 불충분해졌다 [S-07].
**판단**: 위치 결정을 추론 시스템에 위임하는 방식은 speculative decoding·LLM cascade라는 검증된 메커니즘 위에 선다 [S-01, S-03].
**액션**: 온디바이스 SLM과 클라우드 LLM의 협업 경로를 PoC로 설계하고, 민감도 기반 라우팅 정책을 먼저 정의한다.
**신뢰도**: 중간 — 1차 출처 12개(Tier 0), peer-reviewed 1개, 재현 코드 공개 5개. 제품 자체의 정량 벤치마크는 미공개.

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| speculative decoding 가속 | 2~3.6배 | +0.6~1.6배 (T5-XXL 2~3배 → H200 3.61배) | 8 | 2024-12 [S-01](https://arxiv.org/abs/2211.17192), [S-11](https://developer.nvidia.com/blog/tensorrt-llm-speculative-decoding-boosts-inference-throughput-by-up-to-3-6x/) |
| LLM cascade 비용 절감 | 최대 98% | GPT-4 성능 동률 기준 | 5 | 2023-05 [S-03](https://arxiv.org/abs/2305.05176) |
| edge 연산 오프로드 | 84.53% | 클라우드→엣지 이전 | 4 | 2024-11 [S-09](https://arxiv.org/abs/2411.02829) |
| 온디바이스 KV 메모리 절감 | 37.5% | KV 캐시 공유 적용 | 7 | 2025-07 [S-04](https://machinelearning.apple.com/research/apple-foundation-models-2025-updates) |
| Perplexity 기업가치 | $20B | $200M 라운드(2025-09) | — | 2025-09 [S-16](https://techcrunch.com/2025/09/10/perplexity-reportedly-raised-200m-at-20b-valuation/) |

![A bar chart shows the difference in throughput performance when using the Llama 3.1 405B target model with different-sized draft models compared to...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260604/20260604_tech-research_key_content_03.webp)
*(A bar chart shows the difference in throughput performance when using the Llama 3.1 405B target model with different-sized draft models compared to..., 출처: https://developer.nvidia.com/blog/tensorrt-llm-speculative-decoding-boosts-inference-throughput-by-up-to-3-6x/)*


![A panel discussion on a stage featuring four seated speakers holding microphones. A woman moderator in a dark suit sits on the left, listening as a...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260604/20260604_tech-research_key_content_02.webp)
*(A panel discussion on a stage featuring four seated speakers holding microphones. A woman moderator in a dark suit sits on the left, listening as a..., 출처: https://techcrunch.com/2025/09/10/perplexity-reportedly-raised-200m-at-20b-valuation/)*


![Figure 2 provides an overview of the PT-MoE architecture.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260604/20260604_tech-research_architecture_02.webp)
*(Figure 2 provides an overview of the PT-MoE architecture., 출처: https://machinelearning.apple.com/research/apple-foundation-models-2025-updates)*


![Updates to Appleâs On-Device and Server Foundation Language Models](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260604/20260604_tech-research_person_01.webp)
*(Updates to Appleâs On-Device and Server Foundation Language Models, 출처: https://machinelearning.apple.com/research/apple-foundation-models-2025-updates)*


### Top Findings

- **위치 결정이 새 라우팅 축이다**: 오케스트레이터가 작업 도중 로컬/클라우드를 자율 결정한다 [S-15, S-12].
- **메커니즘은 이미 검증됐다**: speculative decoding이 출력 분포를 바꾸지 않고 2~3.6배 가속한다 [S-01, S-02, S-11].
- **비용 절감은 라우팅에서 온다**: 쿼리 난이도 캐스케이딩이 GPT-4 성능을 최대 98% 비용 절감으로 매칭한다 [S-03].
- **프라이버시가 로컬 처리의 핵심 동기다**: 재무·의료 데이터는 로컬에 유지된다 [S-14, S-08].

**왜 진짜 중요한가**
이 발표의 무게는 새 모델이 아니라 추론 토폴로지의 재배치에 있다. 지난 3년의 학술 연구(speculative decoding·cascade·edge-cloud 협업)가 소비자용 단일 제품으로 패키징되는 첫 사례다 [S-01, S-03, S-07]. 추론 비용이 사업 지속성을 좌우하는 국면에서, 위치를 자동 분배하는 계층은 서버 원가와 프라이버시를 동시에 건드린다 [S-12].

다음 섹션은 이 기술이 어떤 문제에서 등장했고 왜 지금 중요해졌는지 본다.

---

## 2. Background & Context — 클라우드 단독도 엣지 단독도 답이 아니게 됐다

이 섹션은 "하이브리드 로컬-클라우드 추론이 어떤 문제에서 등장했고 왜 지금 중요한가"에 답한다.

**핵심 한 줄**: 추론 배치는 양자택일이 아니라 실시간 분배 문제가 됐다.

### 2-1. 정의와 범위 (NIST 스타일 명세)

하이브리드 로컬-클라우드 추론 오케스트레이션은 단일 작업의 부분들을 추론 시점에 온디바이스(로컬 NPU/CPU)와 클라우드 LLM에 자동 분배하는 제어 계층을 뜻한다 [S-15, S-07]. 핵심은 두 가지 결정을 분리한다는 점이다. 첫째는 어떤 모델(model selection), 둘째는 어디서(placement) 실행하느냐다 [S-15].

여기서 SLM(Small Language Model, 소형 언어 모델)은 기기에 상주하는 경량 모델을, LLM(Large Language Model, 대형 언어 모델)은 클라우드 프런티어 모델을 가리킨다 [S-07]. NPU(Neural Processing Unit, 신경망 처리 장치)는 온디바이스 추론을 담당하는 저전력 가속기다 [S-12].

엣지 SLM-클라우드 LLM 협업은 세 갈래로 분류된다 [S-07].

| 협업 유형 | 정의 | 결정 단위 |
|----------|------|----------|
| task assignment | 작업 전체를 한쪽에 배정 | task |
| task division | 작업을 분할해 양쪽에 분배 | task / token |
| mixture | 두 모델 출력을 혼합 | token |

본 리서치는 추론 분배를 다루며, 학습 분산(federated learning)·이미지 생성 온디바이스·블록체인 탈중앙 추론은 범위 밖이다.

**구분 주의**: Perplexity의 TransferEngine은 본 주제와 다른 트랙이다. TransferEngine은 클라우드 내부(intra-cloud) GPU 간 RDMA 통신 최적화로, 단일 ConnectX-7에서 400Gbps를 내고 1조 파라미터 모델 가중치를 1.3초에 전송한다 [S-06, S-13]. 이는 데이터센터 내부 통신이며, 기기-클라우드 분배인 하이브리드 오케스트레이터와 계층이 다르다 [S-06].

### 2-2. 등장 배경과 시간선

클라우드 단독 배치나 엣지 압축 단독은 지연·프라이버시·비용·개인화 측면에서 불충분해졌다 [S-07]. agentic 워크로드는 단일턴 추론 대비 최대 1000배 많은 토큰을 소비해 추론 원가 압박을 키웠다 [S-12].

```
하이브리드 추론 메커니즘 계보 (verified sources 기반)

2022-11  speculative decoding 제안 (작은 초안 + 큰 검증)        [S-01]
   │
2023-02  DeepMind 독립 검증 (Chinchilla 70B 2~2.5배)           [S-02]
   │
2023-05  FrugalGPT — LLM cascade 비용 최대 98% 절감             [S-03]
   │
2024-11  CE-CoLLM — cloud-edge early-exit 협업                  [S-09]
   │
2024-12  NVIDIA TensorRT-LLM speculative 3.61배                 [S-11]
   │
2025-07  Apple 온디바이스 3B 2비트 / Edge SLM-Cloud LLM 서베이  [S-04, S-07]
   │
2026-02  동적 라우팅·캐스케이딩 서베이                          [S-10]
   │
2026-06  Perplexity 하이브리드 로컬-클라우드 오케스트레이터     [S-12, S-15]
```

**왜 진짜 중요한가**
시간선이 보여주는 것은 단절이 아니라 누적이다. 2022~2025년 학술·엔지니어링 자료가 "작은 모델로 어디까지 처리하고 언제 큰 모델로 escalate할지"를 반복해 풀어왔고 [S-01, S-03, S-09], 제품 계층은 그 위에 민감도 기반 위치 결정을 얹었다 [S-14]. 누적된 메커니즘이 있기에 제품화가 가능했다.

다음 섹션은 이 기술이 정확히 어떻게 동작하는지 본다.

---

## 3. Technical Deep Dive — 작은 초안과 큰 검증, 그리고 위치 라우터가 결합한다

이 섹션은 "하이브리드 로컬-클라우드 추론이 정확히 어떻게 동작하는가"에 답한다.

### 3-1. 핵심 메커니즘 — speculative decoding이 위치 분리의 토대를 깔았다

**핵심 한 줄**: 작은 초안이 토큰을 미리 쓰고 큰 모델이 병렬 검증한다.

speculative decoding은 작은 초안 모델이 미래 토큰 여러 개를 생성하고, 큰 target 모델이 그 토큰들을 병렬로 검증해 몇 개를 받아들일지 결정한다 [S-01, S-11]. 핵심 통찰은 어려운 언어 모델링 작업도 더 효율적인 모델로 근사 가능한 쉬운 하위 작업을 포함한다는 것이다 [S-01]. 이 방식은 출력 분포를 바꾸지 않아 품질 손실이 없다 [S-01, S-02].

```
하이브리드 로컬-클라우드 추론 라우팅 흐름 (개념도)

          사용자 작업 (agentic task)
                  │
                  ▼
        ┌───────────────────────┐
        │  로컬 라우터 / SLM      │  ← 민감도·난이도 판별 (traffic cop)
        │  (Intel Core Ultra)    │     [S-14]
        └──────────┬────────────┘
        민감/쉬움   │   복잡/대규모 검색
         ┌─────────┼──────────────┐
         ▼                        ▼
  ┌──────────────┐        ┌──────────────────┐
  │ 로컬 온디바이스 │        │ 클라우드 프런티어  │
  │ 추론 (NPU/CPU) │        │ LLM 추론          │
  │ 재무·의료 유지  │        │ 복잡 추론·검색    │
  │ [S-14]        │        │ [S-15]            │
  └──────┬───────┘        └────────┬─────────┘
         │                         │
         └──────── 결과 통합 ───────┘
                     │
                     ▼
                  최종 응답
```

초안-검증 분리는 위치 분리로 일반화된다. 토큰 단위 협업에서 작은 모델은 로컬, 큰 모델은 클라우드에 둘 수 있다 [S-07]. Perplexity는 컴팩트 로컬 모델을 'traffic cop'으로 써서 무엇을 기기에서, 무엇을 클라우드 에이전트로 보낼지 자동 라우팅한다 [S-14].

speculative decoding의 기대 가속은 초안 모델의 수용률과 모델 간 비용비로 표현된다.

```math
E[\text{speedup}] \approx \frac{1 - \alpha^{\gamma+1}}{(1-\alpha)(\gamma c + 1)}
```

| 변수 | 정의 | 도메인 |
|------|------|--------|
| $\alpha$ | 초안 토큰 수용률 (acceptance rate) | $[0, 1]$ |
| $\gamma$ | 한 번에 초안 생성하는 토큰 수 | 양의 정수 |
| $c$ | 초안/검증 모델 단위 추론 비용비 | $[0, 1)$ |

수용률 $\alpha$가 높을수록(초안이 정확할수록) 가속이 커진다 [S-01]. 이 관계가 "쉬운 부분은 작은 모델"이라는 라우팅 직관의 정량적 근거다 [S-01, S-03].

### 3-2. 주요 변형 / 분류 체계 (taxonomy)

라우팅·캐스케이딩 시스템은 when(언제 결정)·what(무슨 정보로)·how(어떻게 계산) 3차원으로 분류된다 [S-10].

| 변형 | 결정 방식 | 대표 근거 |
|------|----------|----------|
| speculative decoding | 토큰 단위 초안-검증 | [S-01, S-02, S-11] |
| LLM cascade | 품질 추정 후 escalate | [S-03] |
| query routing | 난이도 기반 모델 선택 | [S-08, S-10] |
| edge-cloud early-exit | 엣지 조기 종료 + 클라우드 fallback | [S-09] |
| placement routing | 민감도 기반 위치 결정 | [S-14, S-15] |

Perplexity 오케스트레이터가 내부적으로 위 중 어느 메커니즘을 쓰는지는 공개되지 않았다 — Insufficient evidence [S-14].

### 3-3. 구현 고려사항

온디바이스 추론은 메모리·양자화 제약 아래 동작한다 [S-04, S-05].

| 항목 | 요구 | 출처 |
|------|------|------|
| 온디바이스 모델 규모 | ~3B 파라미터 | [S-05] |
| 양자화 | 2비트(bpw) QAT | [S-04] |
| 메모리 최적화 | KV 캐시 공유(37.5% 절감) | [S-04] |
| 로컬 가속기 | Intel Core Ultra Series 3 (CPU+GPU+NPU, Intel 18A) | [S-12] |
| 디코딩 데몬 | constrained + speculative decoding | [S-04] |

**함의 (So what)** — 3계층
- **[연구]** placement 결정의 정확도·민감 데이터 누출률을 측정할 표준 벤치마크가 없다 [S-08].
- **[엔지니어링]** 온디바이스는 2비트·KV 공유로도 3B급이 상한이라, 프런티어 추론은 클라우드 의존이 불가피하다 [S-04, S-05].
- **[조직]** 어떤 데이터 등급을 로컬 고정할지 정책을 먼저 정의해야 라우터 설계가 가능하다 [S-14].

**왜 진짜 중요한가**
메커니즘은 새롭지 않지만 조합이 새롭다. speculative decoding(토큰)·cascade(쿼리)·early-exit(레이어)가 각자 비용을 깎아왔고 [S-01, S-03, S-09], 제품 계층은 여기에 민감도라는 비기능 요구를 라우팅 변수로 추가했다 [S-14]. 프라이버시가 성능 지표와 같은 테이블에 올라온 것이 전환점이다.

다음 섹션은 이 메커니즘들이 얼마나 잘 동작하는지 측정값으로 본다.

---

## 4. Benchmarks & Evaluation — 메커니즘별 측정값은 있으나 제품 벤치마크는 비었다

이 섹션은 "이 기술이 얼마나 잘 동작하고 어떻게 측정했는가"에 답한다.

**핵심 한 줄**: 구성 메커니즘은 측정됐지만 통합 제품은 미측정이다.

### 4-1. 메커니즘별 성능 표

| 메커니즘 | 메트릭 | 수치 | 기준 환경 | 기준 시점 | 출처 |
|---------|--------|------|----------|----------|------|
| speculative decoding | 가속 | 2~3배 | T5-XXL | 2022-11 | [S-01] |
| speculative sampling | 가속 | 2~2.5배 | Chinchilla 70B | 2023-02 | [S-02] |
| TensorRT-LLM spec. | throughput | 3.61배 | Llama 3.1 405B, 4×H200 | 2024-12 | [S-11] |
| FrugalGPT cascade | 비용 절감 | 최대 98% | GPT-4 성능 동률 | 2023-05 | [S-03] |
| CE-CoLLM | 지연 절감 | 13.81% | edge-cloud 협업 | 2024-11 | [S-09] |
| CE-CoLLM | 오프로드 | 84.53% | 클라우드→엣지 | 2024-11 | [S-09] |
| 온디바이스 3B | KV 메모리 절감 | 37.5% | KV 캐시 공유 | 2025-07 | [S-04] |

### 4-2. 비교 매트릭스 — 로컬-only vs 클라우드-only vs 하이브리드

| 접근법 | 프라이버시 | 지연 | 추론 품질 | 서버 비용 | 평가 기준 |
|--------|----------|------|----------|----------|----------|
| 로컬-only | 높음 (데이터 비유출) | 낮음(근거리) | 제한적(~3B 상한) | 없음 | [S-04, S-05] |
| 클라우드-only | 낮음 (전송 노출) | 높음(왕복) | 높음(프런티어) | 높음 | [S-07, S-12] |
| 하이브리드 오케스트레이션 | 선택적(민감만 로컬) | 작업별 가변 | 작업별 가변 | 절감(라우팅) | [S-14, S-15, S-09] |

하이브리드는 단일 축에서 최고가 아니라 작업별로 축을 거래한다 [S-07, S-14]. 민감 작업은 프라이버시·지연을, 복잡 작업은 품질을 우선한다 [S-14].

### 4-3. 재현성 평가

| 자료 | 코드 공개 | 체크포인트 | 학습/구현 레시피 | 출처 |
|------|----------|------------|------------------|------|
| speculative decoding | 일부 | — | 알고리즘 명세 | [S-01] |
| TensorRT-LLM | 공개(OSS) | — | 라이브러리 통합 | [S-11] |
| TransferEngine | 공개(GitHub) | — | Python 바인딩·벤치 | [S-06, S-13] |
| Perplexity 오케스트레이터 | 미공개 | 미공개 | 미공개 | [S-14, S-15] |

**왜 진짜 중요한가**
표가 드러내는 비대칭이 핵심이다. 학술·엔지니어링 메커니즘은 정량 검증과 오픈소스가 풍부하지만 [S-01, S-11], 통합 제품은 발표 단계라 측정값이 비어 있다 [S-14, S-15]. 도입 검토자는 제품 약속이 아니라 구성 메커니즘의 검증된 수치를 근거로 기대치를 잡아야 한다.

다음 섹션은 학계와 산업이 이 기술을 어떻게 받아들이고 있는지 본다.

---

## 5. Adoption — 학계와 산업 — 메커니즘은 성숙, 제품 통합은 막 시작

이 섹션은 "누가 어떻게 받아들이고 있는가"에 답한다.

**핵심 한 줄**: 구성 기술은 표준, 위치 자동 분배 제품은 태동기다.

### 5-1. 학계 채택

speculative decoding은 2022년 제안 후 DeepMind의 독립 검증을 거쳐 추론 가속의 기본기로 자리잡았다 [S-01, S-02]. 2025~2026년에는 edge SLM-cloud LLM 협업과 동적 라우팅을 정리하는 서베이가 잇따라 나왔다 [S-07, S-08, S-10]. 서베이의 등장은 분야가 개별 기법에서 체계화 단계로 넘어갔음을 가리킨다 [S-07].

### 5-2. 산업 채택

산업 채택 사례는 세 갈래로 확인된다.

- **추론 라이브러리**: NVIDIA TensorRT-LLM이 speculative decoding을 네이티브 지원, Llama 3.1 405B에서 3.61배를 냈다 [S-11].
- **온디바이스 OS 통합**: Apple이 ~3B 온디바이스 모델과 서버 모델을 분담시키고 OS 데몬에 speculative decoding을 넣었다 [S-04, S-05].
- **하이브리드 제품**: Perplexity가 Intel과 함께 로컬-클라우드 오케스트레이터를 공개, 7월 Perplexity Computer 탑재 예정이다 [S-14]. Intel은 Core Ultra Series 3를 325개+ 설계에 넣었다 [S-12].

펀딩 측면에서 Perplexity는 2025-09 $200M 라운드로 $20B 기업가치에 도달했고 [S-16], Srinivas는 매출이 $100M에서 $500M로 늘었다고 밝혔다 [S-14].

### 5-3. 성숙도(Hype Cycle) + IRL 종합 진단

- **성숙도**: 구성 메커니즘은 안정기, 위치 자동 분배 제품은 태동기 (Innovation Trigger) [S-01, S-14].
- **IRL**: speculative decoding은 7~8(TensorRT-LLM·OS 데몬 통합) [S-11, S-04], Perplexity 오케스트레이터는 5(프로덕션 사례 발표·미출시) [S-14].
- **도입 시점**: 메커니즘은 즉시(오픈소스), 제품은 3~6개월(7월 출시) [S-11, S-14].

**함의 (So what)** — 3계층
- **[연구]** 민감도 기반 placement의 정확도 평가 프로토콜이 비어 있다 [S-08].
- **[엔지니어링]** speculative decoding·라우팅은 vLLM·TensorRT-LLM에 이미 있어 즉시 채택 가능하다 [S-11].
- **[조직]** 제품 출시 전이므로, 자체 SLM-LLM 협업 PoC로 기대치를 먼저 검증하는 편이 안전하다 [S-14].

**왜 진짜 중요한가**
채택 곡선이 둘로 갈린다. 토큰·쿼리 단위 비용 절감 메커니즘은 이미 라이브러리 기본값이라 검증된 수단이다 [S-11]. 반면 민감도 기반 위치 자동 분배는 소비자 제품화의 첫 사례라, 검증보다 관찰 대상이다 [S-14]. 의사결정자는 전자를 도입하고 후자를 모니터링하는 이중 트랙이 합리적이다.

다음 섹션은 이 기술의 명시된 한계와 미해결 문제를 본다.

---

## 6. Limitations & Open Problems — 프라이버시 보증의 측정값이 비어 있다

이 섹션은 "이 기술의 한계와 아직 풀리지 않은 문제는 무엇인가"에 답한다.

**핵심 한 줄**: 위치 결정의 정확도가 검증되지 않았다.

### 6-1. 명시된 한계 (Author-stated)

- **프라이버시 보증**: 민감 데이터 로컬 유지는 컴팩트 모델 판별에 의존하나 판별 정확도·실패율은 미보고다 [S-14].
- **메모리**: 온디바이스는 2비트·KV 공유로도 3B급이 상한이라 프런티어 추론은 클라우드 필요다 [S-04, S-05].
- **재현성**: Perplexity 오케스트레이터는 코드·벤치마크 미공개의 발표 단계다 [S-14, S-15].
- **벤치마크 부재**: edge-cloud 협업의 표준 평가 셋이 없어 각 연구가 자체 셋을 쓴다 [S-07, S-08].
- **단일 연구 의존**: CE-CoLLM 수치(13.81%·84.53%)는 단일 연구 측정이다 [S-09].

### 6-2. 미해결 문제 (Open Problems)

- placement 결정의 latency·오분배율 벤치마크 — Insufficient evidence [S-14].
- 민감 데이터 false-negative율(클라우드 누출 비율) — Insufficient evidence.
- 하이브리드 분배의 실제 서버비용·전력 절감률 — Insufficient evidence (정성 언급만) [S-14].
- 비영어 온디바이스 추론 벤치마크 — Insufficient evidence.

### 6-3. 위험·안전·운영 이슈 (NIST 4축)

| 축 | 위험 | 대응 |
|------|------|------|
| 정확성 | 라우터 오분배 시 품질 저하 | 난이도 추정 + cascade fallback [S-03, S-09] |
| 견고성 | 민감도 판별 실패 시 데이터 누출 | 데이터 등급 정책 + 로컬 강제 규칙 [S-14] |
| 설명가능성 | 위치 결정 근거 불투명 | 라우팅 로그·감사 추적 (자료 미확인) |
| 운영 | 기기-클라우드 일관성·버전 관리 | OS 데몬 통합 사례 참조 [S-04] |

**왜 진짜 중요한가**
한계의 공통분모는 측정 부재다. 메커니즘 수치는 풍부하나 [S-01, S-11], 통합 제품의 프라이버시·비용 절감은 정성 주장에 머문다 [S-14]. 프라이버시를 셀링 포인트로 내세운 만큼, 판별 실패율이 공개되지 않은 점은 도입 전 반드시 따져야 할 공백이다.

다음 섹션은 12~24개월 전망과 도입 경로를 본다.

---

## 7. Outlook — 위치 라우팅이 추론 스택의 표준 계층이 된다

이 섹션은 "앞으로 12~24개월 어떻게 진화하고 무엇을 준비할지"에 답한다.

**핵심 한 줄**: 다음 경쟁은 모델이 아니라 분배 정책에서 난다.

### 7-1. Three Horizons 전망 (Predictions Calibration)

| Horizon | 기간 | 전망 | 임계값·기각 조건 |
|---------|------|------|------------------|
| **H1 (단기)** | ~6개월 | Perplexity Computer가 7월 하이브리드 오케스트레이터를 출시한다 (확률: 높음>60%) | 7월 내 미출시 시 기각 [S-14] |
| **H2 (중기)** | 1~2년 | placement 라우팅이 추론 프레임워크(vLLM·TensorRT-LLM류)에 옵션으로 편입된다 (확률: 높음>60%) | 2027-06까지 주요 프레임워크 미지원 시 기각 [S-11] |
| **H3 (장기)** | 3~5년 | 민감도 기반 위치 분배가 규제 산업(금융·의료) 기본 배포 패턴이 된다 (시나리오<60%) | 표준 프라이버시 벤치마크 부재 지속 시 보류 [S-08] |

### 7-2. Watchlist (다음 분기 추적)

- Perplexity 오케스트레이터의 placement 정확도·민감도 판별 실패율 공개 여부 [S-14].
- 온디바이스 모델 규모 상한(3B→7B+) 돌파 여부 [S-05].
- edge-cloud 협업 표준 벤치마크 제정 동향 [S-07, S-08].

### 7-3. 도입 경로 3단계

| 단계 | 액션 | 기한 | KPI |
|------|------|------|-----|
| **PoC** | SLM 라우터 + 클라우드 LLM cascade 시범 | ~3개월 | 비용 절감률, 품질 동률 유지 |
| **준비** | 데이터 민감도 등급·로컬 고정 정책 정의 | 3~6개월 | 누출 0건, 라우팅 정확도 |
| **확장** | 온디바이스 가속기 표준화·운영 통합 | 6개월+ | 단위 추론 원가, 지연 SLA |

### 7-4. 회고 (첫 발행 면제)

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 placement 정확도·출시 여부 회고 표를 추가한다.

**왜 진짜 중요한가**
전망의 핵심은 계층의 표준화다. speculative decoding이 5년 만에 라이브러리 기본값이 됐듯 [S-11], 위치 라우팅도 프레임워크 옵션으로 흡수될 공산이 크다 [S-07]. 그렇다면 경쟁 우위는 라우터 자체가 아니라 분배 정책의 정교함과 프라이버시 보증의 측정 가능성에서 갈린다 [S-14].

---

## 8. References

> Tier 0 비율: 75% (절대 수 12개). Tier 3 비율: 0% (≤10% 목표 충족). Reproducible(코드·체크포인트 공개) 5개. Peer-reviewed 1개.

### 8-1. Peer-reviewed

- **S-01** | Leviathan, Kalman, Matias | "Fast Inference from Transformers via Speculative Decoding" | ICML 2023 | [arxiv.org/abs/2211.17192](https://arxiv.org/abs/2211.17192) | 0.95 / Tier 0 / reproducible

### 8-2. Preprint

- **S-02** | Chen, Borgeaud, Irving, Lespiau, Sifre, Jumper | "Accelerating Large Language Model Decoding with Speculative Sampling" | arXiv 2023 (DeepMind) | [arxiv.org/abs/2302.01318](https://arxiv.org/abs/2302.01318) | 0.80 / Tier 0
- **S-03** | Chen, Zaharia, Zou | "FrugalGPT: How to Use LLMs While Reducing Cost and Improving Performance" | arXiv 2023 (Stanford) | [arxiv.org/abs/2305.05176](https://arxiv.org/abs/2305.05176) | 0.80 / Tier 0 / reproducible
- **S-07** | Li et al. | "Collaborative Inference and Learning between Edge SLMs and Cloud LLMs: A Survey" | arXiv 2025 | [arxiv.org/abs/2507.16731](https://arxiv.org/abs/2507.16731) | 0.60 / Tier 0
- **S-08** | Wang et al. | "A Survey on Collaborating Small and Large Language Models..." | arXiv 2025 | [arxiv.org/abs/2510.13890](https://arxiv.org/abs/2510.13890) | 0.58 / Tier 0
- **S-09** | Jin, Wu | "CE-CoLLM: Efficient and Adaptive LLMs Through Cloud-Edge Collaboration" | arXiv 2024 | [arxiv.org/abs/2411.02829](https://arxiv.org/abs/2411.02829) | 0.55 / Tier 0
- **S-10** | Moslem, Kelleher | "Dynamic Model Routing and Cascading for Efficient LLM Inference: A Survey" | arXiv 2026 | [arxiv.org/abs/2603.04445](https://arxiv.org/abs/2603.04445) | 0.58 / Tier 0

### 8-3. 기업 Research-grade

- **S-04** | Apple ML Research | "Updates to Apple's On-Device and Server Foundation Language Models" | 2025 | [machinelearning.apple.com](https://machinelearning.apple.com/research/apple-foundation-models-2025-updates) | 0.75 / Tier 0
- **S-05** | Apple | "Apple Intelligence Foundation Language Models: Tech Report 2025" | arXiv 2025 | [arxiv.org/abs/2507.13575](https://arxiv.org/abs/2507.13575) | 0.75 / Tier 0
- **S-06** | Perplexity Research | "RDMA Point-to-Point Communication for LLM Systems (TransferEngine)" | 2025 | [research.perplexity.ai](https://research.perplexity.ai/articles/rdma-point-to-point-communication-for-llm-systems) | 0.70 / Tier 0 / reproducible
- **S-12** | Intel Newsroom | "Computex 2026: An Intelligent World Built on Silicon" | 2026 | [newsroom.intel.com](https://newsroom.intel.com/artificial-intelligence/computex-2026-an-intelligent-world-built-on-silicon) | 0.55 / Tier 0

![newsroom.intel.com](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260604/20260604_tech-research_key_content_01.webp)
*(newsroom.intel.com, 출처: https://newsroom.intel.com/artificial-intelligence/computex-2026-an-intelligent-world-built-on-silicon)*


![Elegant tool to address emerging LLM communication patterns](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260604/20260604_tech-research_architecture_03.webp)
*(Elegant tool to address emerging LLM communication patterns, 출처: https://research.perplexity.ai/articles/rdma-point-to-point-communication-for-llm-systems)*


### 8-4. 기업 Engineering-grade

- **S-11** | Putterman, Vaidya, Shah, Chetlur, Tewari | "TensorRT-LLM Speculative Decoding Boosts Inference Throughput by up to 3.6x" | NVIDIA 2024 | [developer.nvidia.com](https://developer.nvidia.com/blog/tensorrt-llm-speculative-decoding-boosts-inference-throughput-by-up-to-3-6x/) | 0.60 / Tier 0 / reproducible

### 8-5. 보조 자료

- **S-13** | InfoWorld | "Perplexity's open-source tool to run trillion-parameter models without costly upgrades" | 2025 | [infoworld.com](https://www.infoworld.com/article/4085830/perplexitys-open-source-tool-to-run-trillion-parameter-models-without-costly-upgrades-2.html) | 0.50 / Tier 2
- **S-14** | Decrypt | "Perplexity Wants Your Laptop to Do Part of the AI Work" | 2026 | [decrypt.co](https://decrypt.co/369941/perplexity-hybrid-ai-local-cloud-mode) | 0.45 / Tier 2
- **S-15** | VentureBeat | "Perplexity AI unveils hybrid local-cloud inference system at Computex 2026" | 2026 | [venturebeat.com](https://venturebeat.com/technology/perplexity-ai-unveils-hybrid-local-cloud-inference-system-at-computex-2026) | 0.42 / Tier 2
- **S-16** | TechCrunch | "Perplexity reportedly raised $200M at $20B valuation" | 2025 | [techcrunch.com](https://techcrunch.com/2025/09/10/perplexity-reportedly-raised-200m-at-20b-valuation/) | 0.50 / Tier 2

![INTERNET google OpenAI microsoft artificial intelligence AI Perplexity local AI](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260604/20260604_tech-research_architecture_01.webp)
*(INTERNET google OpenAI microsoft artificial intelligence AI Perplexity local AI, 출처: https://decrypt.co/369941/perplexity-hybrid-ai-local-cloud-mode)*


### 8-6. 코드·체크포인트·데이터셋

- TransferEngine (Perplexity, GitHub OSS) — [S-06, S-13]
- NVIDIA TensorRT-LLM (GitHub OSS) — [S-11]

---

## 9. Appendix

### 9-1. Methodology

- 검색 키워드: on-device LLM inference, edge-cloud collaborative inference, speculative decoding, LLM routing, privacy-preserving on-device inference, split inference, model cascade, hybrid inference orchestration (scope.json keywords.primary)
- 검색 시각: 2026-06-04
- 도구: arXiv abs 페이지 + WebSearch + WebFetch (arXiv API 429로 abs 페이지·검색 대체)
- 검증 절차: tech-source-credibility v1.0 프레임워크
- 종합 절차: tech-critical-synthesis v1.0 6단계

### 9-2. Source Audit

| 카테고리 | 개수 | 비율 |
|---------|------|------|
| Tier 0 | 12 | 75% |
| Tier 1 | 0 | 0% |
| Tier 2 | 4 | 25% |
| Tier 3 | 0 | 0% |
| **Reproducible** | 5 | 31% |
| **Peer-reviewed** | 1 | 6% |
| **Conflicts of interest flagged** | 5 | 31% |

bias_flags 부여 5건: S-06·S-12(funded_by_subject), S-12·S-14·S-15(vendor_pitch), S-09(single_study). 제품 발표 출처(S-12·S-14·S-15)는 vendor 편향을 명시하고 정량 주장은 메커니즘 1차 자료(S-01·S-03·S-09·S-11)로 보강했다.

### 9-3. Glossary

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| SLM | Small Language Model | 기기 상주 소형 언어 모델 |
| LLM | Large Language Model | 클라우드 대형 언어 모델 |
| NPU | Neural Processing Unit | 온디바이스 저전력 신경망 가속기 |
| KV 캐시 | Key-Value Cache | 어텐션 키·값 재사용 캐시 |
| QAT | Quantization-Aware Training | 양자화 인지 학습 |
| RDMA | Remote Direct Memory Access | CPU 우회 직접 메모리 전송 |
| IRL | Implementation Readiness Level | 구현 성숙도 1~9 |
| MoE | Mixture of Experts | 전문가 혼합 모델 |
| TTFT | Time To First Token | 첫 토큰 응답 지연 |

### 9-4. 비교: 하이브리드 오케스트레이터 vs TransferEngine (혼동 방지)

| 구분 | 하이브리드 오케스트레이터 | TransferEngine |
|------|--------------------------|----------------|
| 계층 | 기기-클라우드(device-cloud) 분배 | 클라우드 내부(intra-cloud) GPU 통신 |
| 목적 | 프라이버시·비용·지연 균형 | GPU 간 가중치·KV 전송 가속 |
| 핵심 수치 | 미공개(발표 단계) | 400Gbps, 가중치 1.3초 |
| 출처 | [S-14, S-15] | [S-06, S-13] |

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: tech-research-style-guide v1.0 (deep-tech). H2 8개 권장 + IRL 1~9 + [S-NN] 인용 마커 강제.*
*생성: 2026-06-04*

<!-- nav-start -->
---

← [이전 2026-06-04](<20260604-AI-기술리서치-distributed-ai-agent-orchestration>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-05](<20260605-AI-기술리서치-agent-builder>) →
<!-- nav-end -->
