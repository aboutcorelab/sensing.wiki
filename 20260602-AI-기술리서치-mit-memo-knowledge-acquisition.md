# MeMo는 LLM을 건드리지 않고 지식을 별도 모델에 담는다 — MIT CSAIL 모듈식 지식 습득 아키텍처 해부

*📅 2026-06-02*

---

## 1. Executive Summary

**MeMo는 LLM을 그대로 둔 채 지식을 별도 Memory 모델에 인코딩한다.** Memory 모델 재학습 없이 추론용 Executive 모델을 Qwen2.5-32B에서 Gemini-3-Flash로 교체하는 것만으로 세 벤치마크에서 +12.45%, +26.73%, +11.90% 향상을 보였다 [S-04]. 기존 RAG와 fine-tuning의 양자택일을 모듈 분리로 우회한 설계다 [S-01].

**상황**: MeMo는 NUS·MIT CSAIL·A*STAR·SMART 공동 연구로 arXiv에 공개되고 ICML 2026 Workshop CATS에 poster로 채택된 preprint다 [S-01][S-03].
**판단**: 지식 주입을 "frozen LLM + 교체 가능한 지식 모듈"로 재정의한 점이 핵심이며, RAG 파이프라인의 retrieval noise와 fine-tuning의 catastrophic forgetting을 동시에 회피한다 [S-04].
**액션**: 도메인 지식이 자주 갱신되고 폐쇄형 LLM(API)을 쓰는 팀은 MeMo의 Memory 모듈 분리 패턴을 PoC 후보로 검토하되, 공식 코드 미공개를 도입 리스크로 명시한다 [S-03].
**신뢰도**: 중간 — 1차 출처 5개, peer-reviewed(정식 학회 본회의) 0개(워크숍 poster 1개), 재현 코드 공개 0개 [S-01][S-03][S-08].

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (기준 대비) | IRL | 기준/출처 |
|------|------|--------------|-----|----------|
| NarrativeQA 정확도 (Gemini-3-Flash Exec) | 53.58% | +26.73 pp (Qwen Exec 대비 transfer) | 3 | 2026-05, [S-04] |
| MuSiQue 정확도 (Gemini-3-Flash Exec) | 60.20% | vs HippoRAG2 57.00% | 3 | 2026-05, [S-04] |
| BrowseComp-Plus 정확도 (Gemini-3-Flash Exec) | 66.67% | vs HippoRAG2 66.33% | 3 | 2026-05, [S-04] |
| 증분 갱신 compute 절감 (K=10, TIES merge) | 5.5× | 240 vs 1,320 GPU-hours | 2 | 2026-05, [S-02] |
| 추론 retrieval 비용 | corpus 크기 독립 | vs RAG(corpus 비례) | 3 | 2026-05, [S-01] |

약어: LLM (Large Language Model, 대형 언어 모델) · RAG (Retrieval-Augmented Generation, 검색 증강 생성) · SFT (Supervised Fine-Tuning, 지도 미세조정) · IRL (Implementation Readiness Level, 구현 성숙도 1~9) · pp (percentage point) · GPU-hours (GPU 시간).

**Top Findings**

- MeMo는 지식 저장 전담 Memory 모델과 추론 담당 Executive 모델을 분리한 모듈식 아키텍처다 [S-01][S-02].
- Executive는 질의를 sub-question으로 분해해 Memory에 다단계로 질의하는 3단계 추론을 쓴다 [S-02].
- Memory는 source document에 조건화하지 않는 SFT로 지식을 파라미터에 내재화한다 [S-02].
- Memory를 고정한 채 Executive만 교체해 성능을 끌어올리는 cross-LLM 전이가 핵심 차별점이다 [S-04].
- 공식 코드·체크포인트가 확인되지 않아 외부 재현이 불가하며, 이것이 현재 가장 큰 도입 제약이다 [S-03].

**왜 진짜 중요한가**: MeMo는 "지식을 어디에 둘 것인가"를 LLM 가중치도 외부 벡터 DB도 아닌 별도의 작은 모델로 옮겼다. 이 선택이 모듈 교체·병합·전이라는 운영 자유도를 만든다 [S-01][S-04]. 다음 섹션은 이 설계가 어떤 배경에서 나왔는지 본다.

---

## 2. Background & Context — 지식 주입의 세 갈래가 모두 한계에 부딪혔다

**기존 지식 주입 3계열은 각각 치명적 약점을 안고 있다** [S-04].

이 섹션이 답하는 질문: MeMo는 어떤 기존 한계 위에서 등장했는가.

### 2-1. 정의 — MeMo는 "지식을 모델로 본다"

MeMo (Memory as a Model)는 신규 지식을 전담 Memory 모델의 파라미터에 인코딩하면서 주 LLM의 파라미터는 변경하지 않는 모듈식 프레임워크다 [S-01]. 사전학습 후 동결된 LLM에 도메인·시의성 지식을 효율적으로 주입하려는 동기에서 출발한다 [S-01].

NIST 스타일로 명세하면 입력은 신규 corpus, 출력은 그 지식을 답변에 반영하는 QA 능력이며, 제약은 "주 LLM 가중치·logit 비접근"이다 [S-01]. 이 비접근 제약이 폐쇄형 API 모델과의 호환을 가능케 한다 [S-04].

### 2-2. 등장 배경 — RAG·fine-tuning·latent memory의 3중 한계

세 계열의 약점은 다음과 같다 [S-04].

| 계열 | 대표 약점 | 출처 |
|------|----------|------|
| RAG (검색 증강) | retrieval noise 민감, multi-document 답변 취약 | [S-04] |
| Fine-tuning (파라미터 갱신) | catastrophic forgetting(기존 지식 손상) | [S-04] |
| Latent memory (soft token) | representation coupling으로 cross-LLM 전이 불가 | [S-04] |

직전 SOTA 격인 HippoRAG2는 knowledge graph와 Personalized PageRank로 RAG 메모리를 강화해 NV-Embed-v2 대비 multi-hop QA에서 평균 F1 +7을 냈다 [S-06][S-07]. MeMo는 이 HippoRAG2를 주 baseline으로 삼는다 [S-02].

**MeMo의 한 줄: 지식을 검색하지 말고 모델로 압축하라** [S-01].

**왜 진짜 중요한가**: 세 계열의 한계는 서로 trade-off 관계였다. RAG는 잊지 않지만 noise에 약하고, fine-tuning은 강하게 내재화하지만 잊는다 [S-04]. MeMo의 기여는 이 trade-off를 모듈 분리로 해체한 데 있다. 다음 섹션은 그 분리가 어떻게 동작하는지 본다.

---

## 3. Technical Deep Dive — Memory/Executive 분리가 지식과 추론을 떼어놓는다

**MeMo의 핵심은 지식 저장과 추론을 두 모델로 물리적으로 분리한 것이다** [S-01][S-02].

이 섹션이 답하는 질문: MeMo는 정확히 어떻게 동작하는가.

### 3-1. 아키텍처 — Memory 모델은 지식 oracle, Executive 모델은 추론자

Memory 모델 ℳφ는 지식을 저장하고, Executive 모델 ℳθ는 추론과 답변을 담당한다 [S-02]. Executive는 Memory를 "external knowledge oracle"로 취급해 자연어로 질의한다 [S-02]. 주 LLM(Executive)은 동결 상태로 유지된다 [S-04].

```
                  사용자 질의
                      │
                      ▼
        ┌──────────────────────────────┐
        │  Executive Model ℳθ (frozen)  │
        │  추론·sub-query 생성·답 합성    │
        └──────────────┬───────────────┘
            sub-questions │  ▲ retrieved facts
           (자연어 질의)   │  │ (자연어 응답)
                      ▼  │
        ┌──────────────────────────────┐
        │   Memory Model ℳφ             │
        │   (Qwen2.5-14B, SFT로 지식 내재) │
        │   external knowledge oracle   │
        └──────────────────────────────┘
                      │
                      ▼
                  최종 답변
```

실험에서 Memory 모델은 Qwen2.5-14B-Instruct로 초기화하고, Executive 모델은 Qwen2.5-32B-Instruct 또는 Gemini-3-Flash를 쓴다 [S-02][S-04]. 둘은 자연어 인터페이스로만 통신하므로 Executive의 가중치·logit 접근이 필요 없다 [S-01].

[연구] Memory 표현 용량이 성능 상한을 정한다는 저자 명시 한계가 남는다 [S-02]. 더 작은 Memory로 같은 지식을 담는 압축 연구가 후속 과제다.
[엔지니어링] Memory와 Executive를 별도 프로세스로 서빙하므로 두 모델의 동시 적재 메모리가 필요하다 [S-02].

### 3-2. 추론 메커니즘 — 3단계 sub-query 파이프라인

Executive는 질의를 한 번에 답하지 않고 3단계로 Memory를 탐문한다 [S-02].

| 단계 | 동작 | 출처 |
|------|------|------|
| Stage 1 Grounding | 질의를 atomic·clue-probing sub-question으로 분해, Memory가 독립 답변 | [S-02] |
| Stage 2 Entity Identification | follow-up sub-query로 후보 entity를 반복 축소 | [S-02] |
| Stage 3 Answer Seeking | 식별 entity의 supporting facts를 질의하고 최종 답 합성 | [S-02] |

이 다단계 구조가 cross-document 추론을 가능케 한다 [S-04]. 단일 검색 호출에 의존하는 RAG와 달리, MeMo는 점진적으로 단서를 좁혀 multi-hop 질의에 강하다 [S-04].

**MeMo는 검색을 한 번 하지 않고, 모델에게 여러 번 캐묻는다** [S-02].

### 3-3. 학습·구현 고려사항 — source 비조건 SFT가 핵심 트릭

Memory 모델은 합성 QA 데이터셋으로 SFT하되, loss를 question과 선행 answer 토큰에만 조건화하고 source document에는 절대 조건화하지 않는다 [S-02]. 이 설계가 retrieval-copy 대신 parametric internalization을 강제한다 [S-02].

| 항목 | 값 | 출처 |
|------|-----|------|
| Memory 초기화 | Qwen2.5-14B-Instruct | [S-02] |
| Optimizer | fused AdamW | [S-02] |
| Learning rate | 2×10⁻⁵ | [S-02] |
| Epochs | 3 | [S-02] |
| 분산 학습 | DeepSpeed | [S-02] |
| 데이터 합성 generator | Qwen2.5-32B-Instruct + YaRN RoPE (131K context) | [S-02] |
| 데이터 합성 복잡도 | O(k·C²·Q²) (C=chunk, Q=question) | [S-02] |

[엔지니어링] 데이터 합성이 chunk·question 수에 제곱으로 비례하므로 대형 corpus에서 전처리 비용이 급증한다 [S-02]. [조직] 이 선투입 학습 비용을 corpus 갱신 주기와 비교해 ROI를 판단해야 한다 [S-02].

**왜 진짜 중요한가**: source 비조건 SFT는 사소해 보이지만 MeMo가 "검색 시스템"이 아니라 "지식 모델"이 되게 하는 결정적 장치다 [S-02]. 이 덕분에 추론 시 검색 비용이 corpus 크기와 무관해진다 [S-01]. 다음 섹션은 이 설계가 실제 벤치마크에서 어떤 수치를 내는지 본다.

---

## 4. Benchmarks & Evaluation — 세 QA 벤치마크에서 RAG baseline을 대체로 상회한다

**MeMo는 NarrativeQA와 MuSiQue에서 두 Executive 모두 baseline을 일관 상회한다** [S-02].

이 섹션이 답하는 질문: MeMo는 무엇을 얼마나 잘하는가, 그리고 재현 가능한가.

### 4-1. SOTA 비교 — Executive 설정별로 수치를 분리해 읽어야 한다

평가는 BrowseComp-Plus, NarrativeQA, MuSiQue 세 벤치마크로 수행했다 [S-02]. Executive 모델에 따라 수치가 다르므로 분리한다.

| 벤치마크 | MeMo (Qwen-32B Exec) | HippoRAG2 (Qwen-32B) | MeMo (Gemini-3-Flash Exec) | 기준 시점 | 출처 |
|----------|----------------------|----------------------|----------------------------|----------|------|
| NarrativeQA | 26.85±0.39% | 21.39% | 53.58% | 2026-05 | [S-02][S-04] |
| MuSiQue | 48.30±1.25% | 42.17% | 60.20% | 2026-05 | [S-02][S-04] |
| BrowseComp-Plus | 54.22±0.84% | 56.11% | 66.67% | 2026-05 | [S-02][S-04] |

Qwen-32B Executive 기준으로 MeMo는 NarrativeQA·MuSiQue에서 HippoRAG2를 상회하나, BrowseComp-Plus에서는 56.11%에 근소하게 뒤진다 [S-02]. Executive를 Gemini-3-Flash로 교체하면 Memory 재학습 없이 +12.45%, +26.73%, +11.90% 향상이 나타난다 [S-04].

비전공 보충: HippoRAG2는 검색에 지식 그래프를 결합한 강력한 RAG 변형으로, MeMo가 넘어야 할 가장 높은 비교 기준이다 [S-06][S-07].

### 4-2. 비교 매트릭스 — MeMo는 frozen·black-box·전이성을 동시에 만족한다

| 속성 | MeMo | RAG | Fine-tuning | Latent Memory |
|------|------|-----|-------------|---------------|
| 주 LLM 동결 | 충족 | 충족 | 미충족 | 충족 |
| 폐쇄형(black-box) 호환 | 충족 | 충족 | 미충족 | 미충족 |
| catastrophic forgetting 없음 | 충족 | 충족 | 미충족 | 충족 |
| 고정 크기 메모리(corpus 독립) | 충족 | 미충족 | 충족 | 미충족 |
| cross-LLM 전이 | 충족 | 충족 | 미충족 | 미충족 |

출처: [S-02]. MeMo는 다섯 속성을 모두 만족하는 유일한 열로 제시된다 [S-02].

노이즈 robustness 실험에서 distractor 문서 추가 시 NV-Embed-v2와 HippoRAG2가 각각 6.22% 하락한 반면, MeMo는 BrowseComp-Plus에서 0.55% 향상, MuSiQue에서 1.77% 하락에 그쳤다 [S-02].

**MeMo는 noise가 낀 검색에서도 거의 흔들리지 않는다** [S-02].

### 4-3. 재현성 평가 — 공식 코드가 확인되지 않는다

OpenReview에 code·dataset availability statement가 없고, GitHub 검색에서도 공식 저장소를 확인하지 못했다 [S-03]. 따라서 외부 재현은 현재 불가하며, 학습 레시피(optimizer·lr·epoch)는 본문에 명시되어 있으나 코드·체크포인트는 미공개다 [S-02][S-03]. 이는 "Insufficient evidence for reproducibility"로 기록한다.

[엔지니어링] 코드 미공개로 도입 팀은 3단계 추론 파이프라인을 명세만 보고 재구현해야 한다 [S-02][S-03].

**왜 진짜 중요한가**: 수치는 강하지만 재현 자산이 없다는 점이 성숙도를 가른다 [S-03]. 벤치마크 우위가 IRL을 4 이상으로 끌어올리지 못하는 이유가 여기에 있다. 다음 섹션은 학계·산업 채택 현황을 본다.

---

## 5. Adoption — 학계 발표 단계이며 산업 채택은 아직 없다

**MeMo는 워크숍 발표·기술 매체 보도 단계에 있고, 검증된 프로덕션 사례는 확인되지 않는다** [S-03][S-05].

이 섹션이 답하는 질문: 누가 이미 쓰고 있고, 얼마나 성숙했는가.

### 5-1. 학계 채택 — ICML 2026 워크숍 poster

MeMo는 ICML 2026 Workshop CATS에 poster(submission 91)로 채택됐다 [S-03]. 정식 본회의 채택이 아니라 워크숍 단계이며, 외부 그룹의 재현 보고는 확인되지 않는다 [S-03].

### 5-2. 산업 채택 — 매체 보도는 있으나 도입 사례는 미확인

VentureBeat와 MarkTechPost가 MeMo를 "재학습 없이 LLM을 교체"하는 기업 친화 기법으로 보도했다 [S-04][S-05]. VentureBeat 헤드라인 "performance jumps 26%"는 Gemini-3-Flash 교체 시 향상폭(+26.73%)에 대응한다 [S-05]. 다만 실제 기업 도입·운영 사례는 본 리서치 범위에서 확인되지 않았다(Insufficient evidence) [S-05].

[조직] 폐쇄형 LLM API를 쓰며 지식 갱신이 잦은 팀에게 매력적이나, 코드 부재로 즉시 도입은 어렵다 [S-03][S-04].

### 5-3. 성숙도 진단 — IRL 3 (태동기)

성숙도는 태동기(Innovation Trigger)다. preprint·워크숍 poster 단계로 학술 reproducibility가 외부 검증되지 않았고 코드도 미공개다 [S-01][S-03].

| 신호 | 상태 | IRL 함의 |
|------|------|---------|
| arXiv preprint | 있음 (v2) | IRL ≥1 [S-01] |
| 정량 벤치마크 | 3종 보고 | IRL 2 신호 [S-02] |
| 외부 재현 | 미확인 | IRL 3 미달 [S-03] |
| 오픈소스 구현 | 미확인 | IRL 4 차단 [S-03] |

종합 IRL은 3(학술 reproducibility 경계)으로 보되, 코드 부재로 4로 올라가지 못한다 [S-03].

**MeMo는 수치는 SOTA급이지만 성숙도는 아직 논문 단계다** [S-03].

**왜 진짜 중요한가**: 강한 벤치마크와 낮은 IRL의 간극이 MeMo의 현주소다 [S-02][S-03]. 의사결정자는 "성능 잠재력"과 "도입 준비도"를 분리해 평가해야 한다. 다음 섹션은 저자가 직접 밝힌 한계를 본다.

---

## 6. Limitations & Open Problems — 선투입 학습 비용과 표현 용량 상한이 본질적 제약이다

**MeMo의 한계는 corpus마다의 학습 비용, Memory 표현 용량 상한, quadratic 데이터 합성 비용이다** [S-02].

이 섹션이 답하는 질문: 무엇이 MeMo를 막는가.

### 6-1. 저자 명시 한계

- corpus마다 upfront 학습 비용이 든다 [S-02].
- 성능이 Memory 모델의 표현 용량(representational capacity)에 본질적으로 묶인다 [S-02].
- cross-document 데이터 합성이 O(k·C²·Q²)로 quadratic scaling한다 [S-02].
- 성능이 도메인에 따라 달라질 수 있어 일반화가 보장되지 않는다 [S-02].

### 6-2. 미해결 문제 (NIST 4축)

| 축 | 이슈 | 출처 |
|----|------|------|
| 정확성 | BrowseComp-Plus에서 HippoRAG2(Qwen Exec)에 근소 열위 | [S-02] |
| 견고성 | noise robustness는 우수하나 도메인 외 일반화 미검증 | [S-02] |
| 설명가능성 | 3단계 sub-query 경로는 추적 가능하나 Memory 내부 지식 검증은 불투명 | [S-02] |
| 운영 | 공식 코드·체크포인트 미공개로 재현·배포 경로 부재 | [S-03] |

### 6-3. 병합의 정확도 비용

증분 갱신용 TIES merging은 compute를 절감하나 정확도 손실을 동반한다 [S-02]. K=2에서 full retraining 대비 Qwen Executive 기준 11.04% gap, Gemini-3-Flash 기준 19.11% gap이 보고됐다 [S-04]. 다만 병합 모델도 모든 retrieval baseline은 여전히 상회한다 [S-04].

**병합은 공짜가 아니다 — compute를 아끼는 대신 정확도를 일부 내준다** [S-04].

**왜 진짜 중요한가**: 한계들은 모두 "지식을 모델에 담는다"는 선택의 비용이다 [S-02]. 검색은 즉시 갱신되지만 모델은 학습해야 갱신된다. 이 본질적 trade-off가 다음 섹션의 전망을 좌우한다.

---

## 7. Outlook — 코드 공개 여부가 향후 12개월 채택을 가른다

**MeMo의 실용화는 공식 코드 공개와 도메인 외 검증에 달려 있다** [S-03].

이 섹션이 답하는 질문: 앞으로 무엇을 지켜봐야 하는가.

### 7-1. Three Horizons

| Horizon | 기간 | 전망 |
|---------|------|------|
| H1 (단기) | ~6개월 | 코드 공개 시 외부 재현 시도 등장, IRL 3→4 이동 가능 [S-03] |
| H2 (중기) | 1~2년 | QA 외 도메인(코드·에이전트 메모리)으로 Memory 모듈 확장 시도 [S-02] |
| H3 (장기) | 3~5년 | "frozen LLM + 교체형 지식 모듈"이 RAG 대안 패턴으로 정착할지 검증 [S-04] |

### 7-2. 예측 (시점·임계값·기각 조건)

- 예측 1 (시나리오, <60%): 2026-12까지 MeMo 공식 코드가 공개되면 외부 재현 보고가 1건 이상 등장한다. 기각 조건: 코드가 공개되지 않거나 공개돼도 재현 보고 0건 [S-03].
- 예측 2 (가능성 높음, >60%): 2027 상반기까지 Memory/Executive 분리 패턴을 차용한 후속 논문이 등장한다. 기각 조건: 동일 패턴 후속 연구가 전무 [S-01][S-04].

### 7-3. Watchlist

- 공식 GitHub·HuggingFace 저장소 공개 여부 [S-03].
- QA 외 도메인 벤치마크 확장 결과 [S-02].
- 추론 latency·달러 비용의 정량 공개(현재 미보고) [S-02].

### 7-4. 도입 경로 3단계

1. PoC: 명세 기반 3단계 추론 파이프라인을 소규모 corpus로 재구현 [S-02].
2. 준비: TIES merging 정확도 손실을 자사 도메인에서 측정 [S-04].
3. 확장: 코드 공개·외부 재현 확인 후 운영 적용 판단 [S-03].

**왜 진짜 중요한가**: MeMo의 미래는 성능이 아니라 공개·검증에 달렸다 [S-03]. 아이디어는 충분히 강하므로, 재현 자산이 갖춰지는 순간 채택 곡선이 빠르게 움직일 수 있다.

---

## 8. References

### 8-2. Preprint (arXiv)

- [S-01] MeMo: Memory as a Model. arXiv:2605.15156 (v1 2026-05-14, v2 2026-05-20). NUS·MIT CSAIL·A*STAR·SMART. cs.CL/cs.AI/cs.LG. https://arxiv.org/abs/2605.15156
- [S-02] MeMo: Memory as a Model (full HTML v2). https://arxiv.org/html/2605.15156v2
- [S-08] MeMo: Memory as a Model (PDF, 저자 affiliation 각주). https://arxiv.org/pdf/2605.15156
- [S-06] From RAG to Memory: Non-Parametric Continual Learning for LLMs (HippoRAG 2). arXiv:2502.14802. https://arxiv.org/abs/2502.14802

### 8-3. 준1차 (OpenReview)

- [S-03] MeMo: Memory as a Model — OpenReview (ICML 2026 Workshop CATS, poster). https://openreview.net/forum?id=SsOPyPR8iW

### 8-5. 보조 자료 (기술 매체)

- [S-04] MEMO: A Modular Framework for Training a Dedicated Memory Model on New Knowledge Without Modifying LLM Parameters. MarkTechPost (2026-05-26). https://www.marktechpost.com/2026/05/26/memo-a-modular-framework-for-training-a-dedicated-memory-model-on-new-knowledge-without-modifying-llm-parameters/
- [S-05] MeMo's memory model lets teams upgrade their LLM without retraining — performance jumps 26%. VentureBeat (2026-05). https://venturebeat.com/orchestration/memo-memory-model-teams-upgrade-llm-without-retraining
- [S-07] HippoRAG 2: Advancing Long-Term Memory and Contextual Retrieval in LLMs. MarkTechPost (2025-03-03). https://www.marktechpost.com/2025/03/03/hipporag-2-advancing-long-term-memory-and-contextual-retrieval-in-large-language-models/

### 8-6. 코드·체크포인트

- MeMo 공식 코드: 미확인 (Insufficient evidence) [S-03].
- HippoRAG2 (baseline) 코드: https://github.com/OSU-NLP-Group/HippoRAG [S-06]

---

## 9. Appendix

### 9-1. Methodology

2026-06-02 WebSearch·WebFetch로 arXiv(abs/html/pdf)·OpenReview·MarkTechPost·VentureBeat를 수집했다. 키워드는 "MeMo Memory as a Model", "modular knowledge acquisition LLM", "memory model executive model"을 사용했다. 동명 프로젝트 4종(arXiv:2502.12851, 2407.01567, 2001.10913, MEMO multi-agent)은 주제 불일치로 배제했다.

### 9-2. Source Audit

- 총 출처 8개. Tier 0 = 5개(62.5%, 기준 ≥40%·절대 ≥5 충족). Tier 1 = 1개. Tier 2 = 2개. Tier 3 = 0개(기준 ≤10% 충족).
- peer-reviewed 정식 본회의 = 0개(워크숍 poster 1개). 재현 코드 = MeMo 0개(HippoRAG2 baseline만 공개).
- bias_flags: S-01/S-02 single_study(단일 연구팀·3 벤치마크). S-05 selection_bias(매체 헤드라인 수치 선택).
- 충돌: S-02와 S-04의 HippoRAG2 baseline 수치 차이는 Executive 모델 설정 차이(Qwen vs Gemini)로 해소됨.
- 한계: VentureBeat(S-05) 본문 일부가 rate-limit(429)으로 미수집. 핵심 수치는 S-01·S-04로 교차 검증.

### 9-3. Glossary

- LLM: Large Language Model, 대형 언어 모델.
- RAG: Retrieval-Augmented Generation, 외부 문서를 검색해 생성에 결합하는 기법.
- SFT: Supervised Fine-Tuning, 지도 미세조정.
- catastrophic forgetting: 새 학습이 기존 지식을 훼손하는 현상.
- latent memory: soft token 등 잠재 표현에 지식을 담는 메모리 기법.
- TIES merging: task vector 기반 모델 병합 기법.
- task vector: τ = φ - φ₀, 학습 전후 파라미터 차이 벡터.
- IRL: Implementation Readiness Level, 구현 성숙도 1~9.
- multi-hop QA: 여러 문서를 연결해야 답할 수 있는 질의응답.
- HippoRAG2: 지식 그래프와 Personalized PageRank를 결합한 RAG 변형, MeMo의 주 baseline.

<!-- nav-start -->
---

← [이전 2026-05-27](<20260527-AI-기술리서치-distributed-orchestration-multi-agent>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-04](<20260604-AI-기술리서치-distributed-ai-agent-orchestration>) →
<!-- nav-end -->
