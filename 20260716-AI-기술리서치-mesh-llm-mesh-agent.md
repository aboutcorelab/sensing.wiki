# Mesh LLM·Mesh Agent — 하나의 이름 아래 세 기술이 따로 움직인다

*📅 2026-07-16*

---

> 작성일: 2026-07-16 | 작성: AI 리서치팀

---

## 1. Executive Summary — 우산 용어를 세 클러스터로 해체한다

**Mesh LLM은 단일 기술이 아니라 세 클러스터의 우산 용어다.** P2P 추론(A)·멀티에이전트 토폴로지(B)·통신 프로토콜(C) 세 갈래는 서로 다른 저자·제품 생태계를 갖고 상호 인용이 약하다 [S-34, S-39, S-02]. 대표 수치도 각기 다른 축이다. G-Designer는 토큰 소비를 최대 95.33% 절감했고 [S-02], SLINFER는 서빙 용량을 47~154% 늘렸으며 [S-34], Petals는 오프로딩 대비 지연을 3~25배 줄였다 [S-01].

**상황**: "Mesh LLM"·"Mesh Agent"는 학계·업계에 표준 정의가 없는 우산 용어로, 최소 3개의 독립 기술 클러스터를 지칭한다 [S-34, S-39].
**판단**: 세 클러스터를 하나로 뭉뚱그리면 도입 판단이 어긋난다. 목적별로 다른 기술을 골라야 한다 [S-01, S-02, S-05].
**액션**: 도입 목적(유휴 자원 활용·통신 비용 절감·거버넌스)을 먼저 정하고 그 목적에 맞는 클러스터의 참조 아키텍처로 PoC를 시작한다.
**신뢰도**: 중간 — 검증 1차 출처 29개, peer-reviewed 2개(Petals·G-Designer), 재현 코드 공개 14개. 단, mesh를 직접 겨눈 통합 벤치마크는 부재하다 [S-02].

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 대비) | IRL | 기준/출처 |
|------|------|---------------|-----|----------|
| Petals P2P 협업 추론 지연 | 3~25배 개선 | vs 오프로딩 baseline | 6 | 2023, [S-01] |
| G-Designer 동적 토폴로지 정확도 | MMLU 84.50% / HumanEval pass@1 89.90% | HumanEval 토큰 -95.33% | 3 | 2024-10, [S-02] |
| SLINFER(구 LLM-Mesh) 서빙 용량 | +47~154% | vs 전용 GPU 할당(exclusive allocation) | 2 | 2025-12, [S-34] |
| INFRAMIND 인프라 인지 라우팅 | 고부하 SLO 99.9% / 저부하 +7.6pp | vs 고정 토폴로지 | 2 | 2026-06, [S-21] |

(위 수치는 본문에서 재인용하지 않는다. IRL = Implementation Readiness Level, 구현 성숙도 1~9.)

### 산업 채택 신호 (참고)

| 신호 | 수치 | 출처 |
|------|------|------|
| MCP 실증 프로젝트 (GitHub) | 2,297개 검증 | [S-16] |
| A2A 참여 조직 | 150개 이상 | [S-37] |

### Top Findings

- **"Mesh LLM"은 세 독립 클러스터를 덮는 우산 용어다**: P2P 추론·멀티에이전트 토폴로지·통신 프로토콜은 상호 인용이 약하다 [S-34, S-39, S-02].
- **엔터프라이즈 배포는 예외 없이 계층형/허브형이다**: NVIDIA 창고 AI·AWS CAO·PANGAEA-GPT·소재 스크리닝 4개 사례가 중앙 플래너 구조를 택했다 [S-05, S-10, S-31, S-30].
- **학습된 동적 토폴로지가 정적 대비 정량 이득을 낸다**: GRADE는 절반 컴퓨트로 MMLUPro +4.8점을 보고했다 [S-15, S-21].
- **"Mesh" 명칭은 학술 표준이 아니다**: LLM-Mesh가 저자 손으로 SLINFER로 개명됐고 [S-34], iroh "Mesh LLM"은 검증 미축적 신생 프로젝트다 [S-39].
- **mesh를 다른 토폴로지와 직접 비교한 자료는 부재하다**: head-to-head 벤치마크는 Insufficient evidence다 [S-02].

### Key Insights

- **[연구]** mesh vs star/tree/chain을 동일 벤치마크에서 겨룬 자료 부재가 이 분야 최우선 미해결 문제다.
- **[엔지니어링]** 적응형 라우팅(캐시·인프라 인지)이 클러스터 A·B 양쪽에서 독립 수렴한 실용 축이다.
- **[조직]** 거버넌스·감사가 목적이면 계층형, 유휴 자원·검열 저항이 목적이면 P2P로 목적에 맞춰 골라야 한다.

다음 섹션은 이 세 클러스터가 각각 무엇이고 왜 지금 한 이름 아래 묶였는지 본다.

---

## 2. Background & Context — 세 갈래가 한 이름으로 묶인 경위를 밝힌다

이 섹션은 "'Mesh LLM'·'Mesh Agent'가 정확히 무엇을 가리키며 왜 지금 주목받는가"에 답한다.

**"Mesh"는 메커니즘이 아니라 세 생태계에 붙은 이름이다.**

### 2-1. 세 클러스터의 정의를 분리한다

"Mesh LLM"·"Mesh Agent"는 단일 아키텍처가 아니라 세 개의 기술적으로 독립된 클러스터를 포괄한다 [S-34, S-39]. 각 클러스터는 자체 벤치마크를 갖지만 셋을 통합하는 단일 평가 기준은 없다 [S-02].

- **Cluster A — P2P/탈중앙 LLM 추론 인프라**: 중앙 서버 없이 노드 간 자원 공유만으로 대형 모델을 추론한다. Petals·SLINFER·iroh "Mesh LLM"이 여기 속한다 [S-01, S-34, S-39].
- **Cluster B — 멀티에이전트 통신 토폴로지 설계**: 에이전트 간 연결 구조(star·chain·tree·mesh)를 태스크별로 설계한다. G-Designer·GRADE·INFRAMIND가 대표다 [S-02, S-15, S-21].
- **Cluster C — 에이전트 통신 프로토콜 계층**: mesh 협업을 가능케 하는 통신 규약이다. MCP(agent-to-tool)·A2A(agent-to-agent)와 그 위의 보조 계층을 포함한다 [S-03, S-14, S-32].

MCP(Model Context Protocol, 에이전트-툴 연결 개방형 표준)와 A2A(Agent-to-Agent Protocol, 에이전트 간 통신 표준)는 mesh 토폴로지 자체가 아니라 그 인에이블러다 [S-14]. 이 구분을 지켜야 클러스터 B와 C가 섞이지 않는다.

### 2-2. "Mesh" 명칭은 아직 표준화되지 않았다

"Mesh"라는 명칭이 학술 표준으로 정착하지 못했다는 직접 증거가 둘 있다. 이 점이 본 주제의 핵심 통찰이다.

첫째, "LLM-Mesh" 논문은 2025-07 최초 공개(v1) 당시 명칭을 썼으나, 저자들이 2025-12(v2)에서 "SLINFER"로 스스로 개명했다 [S-34]. 저자 자신의 개명은 "Mesh"가 서술적 학술 용어로 수렴하지 못했음을 보여준다.

둘째, 2026-07-11 공개된 iroh(n0 inc.) 프로젝트는 "Mesh LLM"을 고유 브랜드명으로 유지하며 ALPN 식별자(mesh-llm/1 등)에 고정했다 [S-39]. 학술 논문은 메커니즘 반영 명칭으로 수렴하고 오픈소스 프로젝트는 브랜드명을 유지하려는 유인이 커 명명 관행이 갈린다.

주요 시간선은 다음과 같다.

```
2022-09  Petals 공개 — BitTorrent식 P2P 협업 추론 [S-01]
2022-09  Istio Ambient Mesh — 사이드카 없는 서비스 메시 [S-11]
2023-09  AutoGen — GroupChatManager star 토폴로지 [S-06]
2024-10  G-Designer — GNN 동적 토폴로지 설계 [S-02]
2024-11  Anthropic MCP 공개 — agent-to-tool 표준 [S-03]
2025-04  Google A2A 공개 — 50+ 파트너 [S-36]
2025-07  "LLM-Mesh" v1 공개 [S-34]
2025-12  "LLM-Mesh" → "SLINFER" 개명 [S-34]  ← 우산 용어 미표준화 증거
2026-06  MCP 엔터프라이즈 도입 실태 조사 — 파편화 확인 [S-22]
2026-07  MCP GitHub 2,297개 실증 데이터셋 [S-16]
2026-07  iroh "Mesh LLM" 신생 프로젝트 공개 [S-39]  ← 고유명사 사례
```

**왜 진짜 중요한가**
용어가 표준화되지 않았다는 사실은 세 클러스터를 하나의 시장·하나의 로드맵으로 다루는 판단을 위험하게 만든다. "Mesh LLM 도입"이라는 요청은 그 자체로는 실행 불가능하며 세 클러스터 중 어느 갈래인지를 먼저 확정해야 한다 [S-34, S-39]. 이 모호성 해소가 모든 후속 기술 판단의 전제다.

다음 섹션은 각 클러스터가 내부에서 어떻게 동작하는지 메커니즘을 분해한다.

---

## 3. Technical Deep Dive — 세 클러스터의 메커니즘을 각각 분해한다

이 섹션은 "각 클러스터가 무엇으로 이루어졌고 정확히 어떻게 동작하는가"에 답한다.

**세 클러스터는 '탈중앙'이라는 단어만 공유한다.**

세 클러스터의 관계도는 다음과 같다. 클러스터 C가 클러스터 B의 통신을 매개하지만 클러스터 A는 별도 계층에서 동작한다 [S-14, S-01].

```
                        "Mesh LLM / Mesh Agent" (우산 용어)
        ┌───────────────────────┼───────────────────────────┐
        ▼                       ▼                           ▼
 [Cluster A]              [Cluster B]                 [Cluster C]
 P2P 추론 인프라          토폴로지 설계               통신 프로토콜
 Petals/SLINFER/iroh      G-Designer/GRADE            MCP / A2A
        │                 /INFRAMIND                  + Trust/SS-ZKR/A2X
        │                       │                           │
   모델을 노드로 분할      에이전트를 노드로 연결      노드 간 규약 정의
   (블록/레이어)           (star·chain·tree·mesh)      (agent-to-tool / -agent)
        │                       └──────── 통신 계층 ────────┘
        ▼                       ▼
   토큰 생성 처리량         태스크 정확도·토큰 비용
```

### 3-1. Cluster A는 모델을 블록·레이어로 쪼개 P2P로 잇는다

**핵심 한 줄**: P2P 추론의 공통 특징은 모델 분할과 중앙 없는 라우팅이다.

**특징 (구성요소 분해)**: 세 프로젝트는 서로 다른 팀에서 유사한 분할 원리를 독립 채택했다. Petals는 트랜스포머 블록을 자원봉사 GPU에 분산 배치하고 서버 이탈 시 중간 활성값을 재라우팅해 복원력을 확보한다 [S-01, S-12]. iroh "Mesh LLM"은 레이어 범위별 파이프라인 분할(Skippy)로 대형 모델을 순차 실행하며 QUIC 기반 엔드포인트로 NAT 우회·홀펀칭을 수행한다 [S-39].

**설명 (동작·데이터 흐름)**: prefix-cache-aware 라우팅은 각 노드가 자신의 캐시 접두어 radix tree와 주기적 anti-entropy로 갱신되는 피어 캐시 추정치를 유지하며 중앙 좌표 없이 최장 접두어 매치 노드로 요청을 보낸다 [S-35]. 데이터 흐름은 다음과 같다.

```
요청 프롬프트
     │
     ▼
[노드 i] radix tree에서 최장 접두어 매치 탐색 ──▶ anti-entropy로 피어 캐시 추정
     │ 최적 피어 선택
     ▼
[블록 1..k 보유 노드]  ─→  [블록 k+1..m 보유 노드]  ─→  ...  ─→  출력 토큰
     (레이어 파이프라인 분할, Skippy [S-39] / 블록 단위 [S-01])
```

이 캐시 인지 라우팅은 클러스터 B의 인프라 인지 라우팅과 독립적으로 같은 "적응형 라우팅" 아이디어에 도달했다 [S-21, S-35].

### 3-2. Cluster B는 학습된 게이트로 토폴로지를 동적 설계한다

**핵심 한 줄**: 토폴로지를 고정하지 않고 태스크별로 학습해 통신 비용을 줄인다.

**특징**: G-Designer는 변이형 그래프 오토인코더(VGAE)로 태스크별 최적 통신 토폴로지(mesh 포함)를 동적 생성한다 [S-02]. GRADE는 4개의 경량 학습 게이트로 에이전트 선택·계층 깊이·에이전트 간 통신·branch pruning을 함께 제어한다 [S-15]. INFRAMIND는 큐 깊이·KV 캐시(Key-Value 캐시) 압력·지연 같은 인프라 상태를 실시간 반영해 토폴로지·라우팅·스케줄링을 결정한다 [S-21].

**설명**: 토폴로지 선택의 핵심 트레이드오프는 통신 간선 수다. N개 에이전트에서 star는 간선이 선형으로 늘고 완전 연결 mesh는 제곱으로 는다. 학습된 게이트는 이 제곱 비용을 태스크에 필요한 부분 그래프로 잘라낸다 [S-02].

```math
E_{star} = N - 1, \qquad E_{mesh}^{full} = \frac{N(N-1)}{2}, \qquad E_{learned} \le E_{mesh}^{full}
```

| 변수 | 정의 | 비고 |
|------|------|------|
| $N$ | 에이전트(노드) 수 | 시스템 규모 |
| $E_{star}$ | star 토폴로지 통신 간선 수 | 중앙 코디네이터 기준 |
| $E_{mesh}^{full}$ | 완전 연결 mesh 간선 수 | 제곱 증가 |
| $E_{learned}$ | 학습된 부분 그래프 간선 수 | G-Designer가 최소화 대상 [S-02] |

토큰 소비는 통신 간선 수에 비례하므로, 부분 그래프 설계가 G-Designer의 HumanEval 토큰 95.33% 절감으로 이어진다 [S-02].

### 3-3. Cluster C는 agent-to-tool과 agent-to-agent를 분리한다

**핵심 한 줄**: MCP와 A2A는 서로 다른 엣지를 담당하는 상보 계층이다.

**특징**: MCP는 클라이언트-서버 구조로 AI 앱을 외부 데이터·툴에 연결하는 개방형 표준으로, 'AI용 USB-C'에 비유된다 [S-03, S-13]. A2A는 Agent Card(JSON)로 능력을 선언하고 태스크 단위로 위임·상태 동기화하는 에이전트 간 표준이며 MCP와 상호보완 관계임을 사양에 명시한다 [S-14, S-36]. 그 위에 신뢰·프라이버시·발견 보조 계층이 다수 제안됐다. Trust Layer는 능력 광고의 정보 비대칭('레몬 시장')에 스크리닝·평판을 더하고 [S-25], SS-ZKR은 페이로드를 복호화하지 않고 라우팅하며 [S-26], A2X는 급증하는 서비스를 계층 분류체계로 조직해 풀컨텍스트 대비 Hit Rate를 6.2점 개선한다(1/9 토큰 비용) [S-27].

프로토콜 스택은 다음과 같다.

```
┌──────────────────────────────────────────┐
│ 보조 계층: Trust[S-25] / SS-ZKR[S-26]     │  신뢰·프라이버시·발견
│           / A2X[S-27] / LAP[S-24]         │
├──────────────────────────────────────────┤
│ A2A [S-14]           agent ── agent       │  에이전트 간 위임
├──────────────────────────────────────────┤
│ MCP [S-03]           agent ── tool/data   │  에이전트-툴 연결
└──────────────────────────────────────────┘
```

**설명**: MCP·ACP·A2A·ANP 4개 프로토콜을 비교한 서베이는 상호작용 모드·발견 메커니즘 축으로 이들을 정리하고 MCP→ACP→A2A→ANP 단계적 도입 로드맵을 제시한다 [S-32].

### 3-4. 구현 고려사항을 클러스터별로 정리한다

| 항목 | Cluster A (P2P 추론) | Cluster B (토폴로지) | Cluster C (프로토콜) |
|------|---------------------|---------------------|---------------------|
| 하드웨어 | 자원봉사 GPU / 이종 CPU+GPU [S-01, S-34] | 표준 LLM 추론 서버 [S-02] | 무관(규약 계층) [S-14] |
| 핵심 파라미터 | 블록 분할 단위·anti-entropy 주기 [S-35] | 게이트 임계값·계층 깊이 [S-15] | Agent Card 스키마 [S-36] |
| 라이선스 | Petals 오픈소스 [S-01] | 다수 코드 미공개 [S-02, S-15] | MCP/A2A 오픈 표준 [S-03, S-14] |
| 참고 스택 | DGX Spark 512GB 통합 메모리(로컬 대안) [S-04] | LangGraph+MCP [S-05] | ADK·gRPC [S-37] |

**왜 진짜 중요한가**
세 클러스터는 [엔지니어링] 관점에서 완전히 다른 스택을 요구한다. Cluster A는 네트워크 계층(NAT 우회·anti-entropy)이 병목이고 Cluster B는 학습 게이트의 추론 오버헤드가 병목이며, Cluster C는 규약 호환성이 병목이다 [S-35, S-02, S-32]. 하나의 팀·하나의 예산으로 셋을 동시에 다루려는 시도는 각 병목이 달라 비효율적이다.

다음 섹션은 이 메커니즘들이 실제 벤치마크에서 어떤 수치를 내는지, 그리고 서로 직접 비교가 가능한지 본다.

---

## 4. Benchmarks & Evaluation — 수치를 모으되 비교 불가 구간을 정직하게 표기한다

이 섹션은 "각 접근이 얼마나 잘 동작하며 서로 직접 비교되는가"에 답한다.

**mesh를 직접 겨눈 벤치마크는 아직 없다.**

### 4-1. 클러스터별 정량 수치를 한 표로 모은다

각 수치는 자사 아키텍처 대 자체 baseline 비교이며 서로 다른 태스크·베이스라인을 쓴다 [S-02, S-34].

| 시스템 | 클러스터 | 핵심 메트릭 | 수치 | 기준 시점 | 출처 |
|--------|---------|------------|------|----------|------|
| G-Designer | B | MMLU / HumanEval pass@1 | 84.50% / 89.90% | 2024-10 | [S-02] |
| G-Designer | B | HumanEval 토큰 절감 | 최대 95.33% | 2024-10 | [S-02] |
| GRADE | B | MMLUPro vs baseline | +4.8점 (절반 컴퓨트) | 2026-07 | [S-15] |
| INFRAMIND | B | 저부하 정확도 / 고부하 SLO | +7.6pp / 99.9% | 2026-06 | [S-21] |
| Queen-Bee | B | 태스크 성공률 / 거버넌스 실패 | 0.964 / 0건 | 2026-06 | [S-23] |
| Petals | A | 지연 (vs 오프로딩) | 3~25배 개선 | 2023 | [S-01, S-12] |
| SLINFER | A | 서빙 용량 (vs 전용 GPU 할당) | +47~154% | 2025-12 | [S-34] |
| A2X | C | Hit Rate (vs 풀컨텍스트) | +6.2점 (1/9 토큰) | 2026-05 | [S-27] |

정확도 계열 수치를 시각화하면 다음과 같다.

```
G-Designer HumanEval pass@1  ▓▓▓▓▓▓▓▓▓░ 89.90% [S-02]
G-Designer MMLU              ▓▓▓▓▓▓▓▓░░ 84.50% [S-02]
Queen-Bee 태스크 성공률       ▓▓▓▓▓▓▓▓▓░ 96.4%  [S-23]
INFRAMIND 고부하 SLO 준수     ▓▓▓▓▓▓▓▓▓▓ 99.9%  [S-21]
```

토큰 효율 개선폭도 크다.

```
G-Designer 토큰 절감(HumanEval) ▓▓▓▓▓▓▓▓▓▓ 95.33% [S-02]
A2X 토큰 비용 절감(vs 풀컨텍스트) ▓▓▓▓▓▓▓▓▓░ ~89%(1/9) [S-27]
```

### 4-2. 비교 매트릭스 — 다수 셀은 Insufficient evidence로 정직하게 표기한다

`scope.comparison_targets`(5개 기술 접근)를 행으로, 6개 축을 열로 둔다. 직접 head-to-head 비교 자료가 없는 셀은 "Insufficient evidence"로 남긴다 [S-02].

| 접근 | 정확도 | 지연 | 메모리 | 구현 복잡도 | 확장성 | 재현성 |
|------|--------|------|--------|------------|--------|--------|
| Centralized hub-and-spoke vs mesh/graph | hub 단독 수치 부재. mesh/graph(GNN) MMLU 84.50% [S-02] | Insufficient evidence | Insufficient evidence | hub는 Supervisor 로직 하나로 단순(tmux 격리) [S-10]. mesh는 GNN 오버헤드 추가 [S-02] | Insufficient evidence | hub(CAO) 재현 가능 [S-10]. G-Designer 미공개 [S-02] |
| Hierarchical/tree vs mesh | GRADE MMLUPro +4.8점(절반 컴퓨트) [S-15]. mesh 대비 delta 부재 | Insufficient evidence | 약 17B 평균 활성 파라미터 저메모리 라우팅 [S-15] | HMAS 5축으로 명시적 정리 [S-40] | Insufficient evidence | GRADE 미공개 [S-15] |
| Chain(순차) vs mesh | Insufficient evidence | 레이어 파이프라인 순차 실행(Skippy) [S-39] | Insufficient evidence | 라우팅 로직 없이 레이어 범위만 정의, 단순 [S-39] | Insufficient evidence | iroh 미공개 [S-39] |
| Star(group-chat) vs mesh | Insufficient evidence | Insufficient evidence | Insufficient evidence | Star(AutoGen)가 개발 공수 3~10배 절감 시사 [S-06] | Insufficient evidence | AutoGen 재현 가능 [S-06] |
| Centralized 서빙 vs P2P 분산 추론 | 모델 자체에 좌우, Insufficient evidence | P2P(Petals) 3~25배 개선 [S-01]. SLINFER +47~154% [S-34] — 다른 baseline이라 직접 비교 불가 | DGX Spark 512GB 로컬 대안 [S-04]. P2P 노드당 절약 부재 | P2P는 NAT 우회·anti-entropy 추가 [S-35, S-39]. 클러스터링은 스위치 구성만 [S-04] | SLINFER elastic sharing [S-34]. DGX 2~4노드 [S-04] | Petals 재현 가능 [S-01]. SLINFER·iroh 미공개 [S-34, S-39] |

**왜 다른가**: 확인된 수치 대부분이 "자사 아키텍처 대 자체 baseline" 비교다. mesh를 다른 토폴로지와 동일 벤치마크·동일 태스크로 대조한 자료는 없다 [S-02]. P2P 대 centralized 서빙 비교도 오프로딩과 전용 GPU 할당이라는 서로 다른 baseline을 써 직접 비교가 어렵다 [S-01, S-34]. 즉 트레이드오프의 기술적 원인은 (1) 평가 baseline 불일치, (2) mesh 단독 기여분 미분리 두 가지다.

**선택 기준**: 거버넌스·감사 가능성이 중요한 엔터프라이즈 배포는 계층형/허브형이 맞다 [S-05, S-10, S-23]. 태스크별 통신 비용 최소화가 목표면 학습된 동적 토폴로지가 맞다 [S-02, S-15, S-21]. 유휴 자원 활용·검열 저항이 목표면 P2P 분산 추론이 맞다 [S-01, S-35, S-39].

### 4-3. 재현성은 클러스터·프로젝트마다 크게 갈린다

| 시스템 | 코드 공개 | 재현 가능 | 비고 | 출처 |
|--------|----------|----------|------|------|
| Petals | 공개 | 예 | 오픈소스, 다중 배포 | [S-01, S-12] |
| AutoGen | 공개 | 예 | MS Research 프레임워크 | [S-06] |
| AWS CAO | 공개 | 예 | 오픈소스 블로그 | [S-10] |
| MCP / A2A | 공개 | 예 | SDK·사양 동반 | [S-03, S-14] |
| G-Designer | 미공개 | 아니오 | ICML 2025 채택, 코드 부재 | [S-02] |
| GRADE / INFRAMIND | 미공개 | 아니오 | preprint | [S-15, S-21] |
| SLINFER / iroh Mesh LLM | 미공개 | 아니오 | 신생·개명 이력 | [S-34, S-39] |
| OrchRM | 공개 예정 | 아니오 | 코드 "공개 예정" 명시 | [S-07] |

**왜 진짜 중요한가**
[연구] 관점에서 이 분야의 최대 공백은 mesh를 겨눈 통합 벤치마크 부재다 [S-02]. [엔지니어링] 관점에서는 정확도 이득을 보고한 시스템 다수가 코드 미공개라 재현 검증이 막혀 있다 [S-15, S-21]. 수치의 크기보다 재현 가능성이 도입 판단의 실질 기준이 된다.

다음 섹션은 실제 학계·산업이 이 기술들을 어떻게 받아들이고 있는지 본다.

---

## 5. Adoption — 학계와 산업 채택 사례를 본다

이 섹션은 "누가 이 기술들을 실제로 쓰고 있는가"에 답한다. 본 코퍼스는 시장 신호(펀딩·M&A)가 0건이라, 기술 통합 사례를 중심으로 서술한다 [verified_sources.json].

**엔터프라이즈는 전부 계층형을 골랐다.**

### 5-1. 학계는 프로토콜과 토폴로지 양쪽에서 실증을 쌓는다

MCP는 대규모 실증 채택 근거를 갖췄다. GitHub REST/GraphQL로 발굴한 2,297개 프로젝트가 검증됐고 Python·TypeScript가 지배적이며 하이브리드 아키텍처가 가장 흔하다 [S-16]. 동시에 8개 기업 20명 실무자 인터뷰는 생태계 파편화·분산 상태관리·장애진단 미해결을 보고해 상반된 결을 함께 드러낸다 [S-22]. 토폴로지 연구에서는 MCP를 상태유지 통신 계층으로 쓰는 사례가 이질적 도메인에 걸쳐 있다 — SUMO 교통 시뮬레이션 [S-28], Aurora 슈퍼컴퓨터 소재 스크리닝 [S-30], 거버넌스형 엔터프라이즈 [S-23]. 오케스트레이션 방법론 연구도 활발하다. WebSwarm은 재귀 위임으로 4개 벤치마크에서 단일·멀티 베이스라인을 능가했고 [S-17], 엔터프라이즈 평가는 태스크 복잡도가 아니라 규모가 성능을 좌우한다고 보고한다(Task Manager가 큐 지연 14~75% 절감) [S-19]. TAG는 완전 탈중앙 임의 깊이 계층형 MARL로 고전 베이스라인 대비 학습 속도·성능 개선을 보고하며 [S-33], 커스텀 에이전트 구축 방법론도 정식화되고 있다 [S-20].

### 5-2. 산업 배포는 예외 없이 계층형/허브형이다

4개 독립 산업·연구 사례가 서로 다른 도메인에서 중앙 플래너 구조를 채택했다. NVIDIA 창고 AI는 LangGraph+MCP 중앙 Planner가 설비·안전·수요예측 에이전트에 라우팅하고 [S-05], AWS CAO는 Supervisor가 tmux로 격리된 전문 에이전트를 MCP로 조율한다 [S-10]. PANGAEA-GPT는 중앙집중형 Supervisor-Worker로 지구과학 탐색을 자동화하고 [S-31], 소재 스크리닝은 중앙 플래너-병렬 실행자로 Aurora에서 확장한다 [S-30]. Google Cloud는 Shared VPC 허브가 A2A·MCP 트래픽을 사설망에 격리하는 프라이빗 네트워킹 패턴을 제시하고 에이전트형 AI 구축을 위한 8개 구성요소·툴 사용 4가지 접근 선택 가이드도 공개했다 [S-08, S-09]. Solace Agent Mesh는 A2A 메시지를 계층적 토픽으로 라우팅하는 이벤트 기반 프레임워크다 [S-38]. A2A 생태계는 발표 시점 50개 이상 파트너에서 v0.3 시점 150개 이상 조직으로 참여가 늘었다(생태계 규모 참고 수치) [S-36, S-37].

> **Dhanji R. Prasanna (Block CTO)** · 2024-11-25 · [출처](https://www.anthropic.com/news/model-context-protocol)
>
> "Open technologies like the Model Context Protocol are bridges connecting AI to real-world applications."
>
> *MCP 같은 개방형 기술은 AI를 실제 애플리케이션과 잇는 다리다.*
>
> 컨텍스트: MCP 초기 도입 기업(Block)의 CTO 발언으로, mesh형 에이전트 아키텍처에서 개별 노드의 툴 접근을 표준화하는 계층이 왜 필요한지를 단적으로 보여준다.

![An abstract illustration of critical context connecting to a central hub](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260716/20260716_tech-research_architecture_01.webp)
*(An abstract illustration of critical context connecting to a central hub, 출처: https://www.anthropic.com/news/model-context-protocol)*


### 5-3. 성숙도와 IRL은 클러스터마다 다르게 진단된다

```
Cluster A  Petals    ▓▓▓▓▓▓░░░░ IRL 6 (회복기)   오픈소스·다중 배포 [S-01]
Cluster A  iroh Mesh ▓▓░░░░░░░░ IRL 2 (태동기)   신생·검증 미축적 [S-39]
Cluster B  AutoGen   ▓▓▓▓▓▓▓░░░ IRL 7 (안정기)   프레임워크 표준 [S-06]
Cluster B  G-Designer▓▓▓░░░░░░░ IRL 3 (태동기)   연구 단계 [S-02]
Cluster C  MCP       ▓▓▓▓▓▓▓░░░ IRL 7 (회복기)   광범위 통합 [S-16]
Cluster C  A2A       ▓▓▓▓▓▓░░░░ IRL 6 (회복기)   150+ 조직 [S-37]
Cluster C  보조 계층  ▓▓░░░░░░░░ IRL 2 (태동기)   제안 단계 [S-25,S-26]
```

**왜 진짜 중요한가**
[조직] 관점에서 실배포 가능한 구간은 사실상 Cluster C의 MCP/A2A와 계층형 오케스트레이션뿐이다 [S-05, S-16]. mesh 토폴로지 자체와 P2P 신생 프로젝트는 아직 연구·태동기라 프로덕션 베팅 대상이 아니다 [S-02, S-39]. 도입 예산은 성숙 구간에 우선 배정하는 편이 합리적이다.

다음 섹션은 이 기술들의 한계와 미해결 문제를 본다.

---

## 6. Limitations & Open Problems — 한계와 공백을 명시적으로 짚는다

이 섹션은 "무엇이 아직 풀리지 않았고 어디를 조심해야 하는가"에 답한다.

**이름이 먼저 붙었고 표준은 아직 없다.**

### 6-1. 저자들이 직접 밝힌 한계

- **명칭 불안정성**: "LLM-Mesh"가 저자 손으로 "SLINFER"로 개명돼, "Mesh" 우산 용어가 학술 표준으로 정착하지 못했다 [S-34].
- **검증 축적 부족**: iroh "Mesh LLM"은 신생 프로젝트로 GitHub 스타·3rd-party 리뷰·배포 사례가 전무하며 모바일 앱·ACP 연동은 "출시 예정"으로만 명시된다 [S-39].
- **거버넌스/파편화**: MCP 엔터프라이즈 도입에서 생태계 파편화·분산 상태관리·장애진단이 미해결로 남아 도입을 제약한다 [S-22].
- **신뢰/보안**: MCP·A2A의 능력 광고는 정보 비대칭에 따른 신뢰 붕괴('레몬 시장') 위험에 노출된다 [S-25].
- **재현성 지연**: OrchRM 등은 코드를 "공개 예정"으로만 명시해 현재 재현이 어렵다 [S-07].
- **실증 범위**: HMAS 5축 분류는 단일 저자의 개념적 논문으로 실증이 제한적이고 [S-40], 70개 에이전트 시스템 분석도 single_study 한계를 지닌다 [S-29].
- **맥락 접근 격차**: 수동 컨텍스트 첨부는 코퍼스 규모·태스크 결합성이 커질수록 성공확률이 조합적으로 붕괴한다(동적 MCP/RAG 접근 대비) [S-18].

### 6-2. 분야 공백 (Insufficient evidence)

- **mesh vs star/tree/chain 직접 비교**: 동일 벤치마크에서 4개 토폴로지를 겨룬 자료 없음 [S-02].
- **P2P mesh vs centralized 서빙 직접 비교**: Petals·SLINFER 모두 자체 baseline 대비만 보고 표준 서빙 엔진 벤치마크 부재 [S-01, S-34].
- **3개 클러스터 통합 정의·벤치마크**: 클러스터 간 상호 인용이 약하고 통합 평가 기준 없음 [S-34].
- **표준 추론 메모리 사용량**: 개별 사례(DGX Spark 512GB)는 있으나 mesh 전반의 표준 메모리 벤치마크 부재 [S-04].
- **비영어권 사례**: 40개 출처 전부 영어권 저자·기관 — Insufficient evidence.

### 6-3. 위험·안전·운영 (NIST 4축)

| 축 | 위험 | 대응 방향 |
|------|------|----------|
| 정확성 | mesh 단독 정확도 기여분 미검증 [S-02] | 통합 벤치마크 수립 |
| 견고성 | P2P 노드 이탈 시 재라우팅 의존 [S-12] | 복원력 SLA 정의 |
| 설명가능성 | 능력 광고 신뢰 붕괴 위험 [S-25] | Trust Layer·스크리닝 도입 |
| 운영 | 생태계 파편화·장애진단 곤란 [S-22] | 상태관리 표준화 |

**왜 진짜 중요한가**
[연구] 관점의 1순위 공백은 통합 벤치마크 부재이고 [S-02], [엔지니어링] 관점의 1순위 리스크는 코드 미공개에 따른 재현 불가다 [S-15]. 이 둘이 풀리기 전까지 "Mesh"는 마케팅 명칭과 기술 실체가 혼재된 상태로 남는다 [S-34, S-39].

다음 섹션은 향후 12~24개월 전망과 도입 경로를 본다.

---

## 7. Outlook — 12~24개월 전망과 도입 경로를 제시한다

이 섹션은 "앞으로 무엇이 바뀌고 우리는 무엇을 준비할지"에 답한다.

**다음 1년의 승부는 통합 벤치마크에 달렸다.**

### 7-1. Three Horizons 전망 (Predictions Calibration)

| Horizon | 기간 | 전망 | 임계값·기각 조건 |
|---------|------|------|------------------|
| **H1 (단기)** | ~6개월 | MCP/A2A 기반 계층형 오케스트레이션이 엔터프라이즈 기본값으로 굳는다 (가능성 높음 >60%) | 2027-Q1까지 신규 엔터프라이즈 사례 다수가 계층형이 아니면 기각 [S-05, S-10] |
| **H2 (중기)** | 1~2년 | mesh vs 타 토폴로지 직접 비교 벤치마크가 1개 이상 공개된다 (시나리오 <60%) | 2028년까지 동일 셋 head-to-head 논문 부재 시 기각 [S-02] |
| **H3 (장기)** | 3~5년 | P2P 분산 추론이 특정 니치(검열 저항·유휴 자원)에서 정착하되 주류 서빙을 대체하지 않는다 (시나리오) | centralized 대비 표준 벤치마크 우위 입증 시 상향 조정 [S-01, S-34] |

### 7-2. Watchlist (다음 분기 추적 지표)

- SLINFER·G-Designer·GRADE·INFRAMIND의 코드·체크포인트 공개 여부 [S-02, S-15, S-21, S-34].
- iroh "Mesh LLM"의 GitHub 스타·3rd-party 리뷰·ACP 연동 실현 여부 [S-39].
- mesh 토폴로지를 겨눈 통합 벤치마크 논문 등장 여부 [S-02].
- MCP 파편화 문제의 표준 상태관리 해법 등장 여부 [S-22].

### 7-3. 도입 경로 3단계

| 단계 | 액션 | 기한 | KPI |
|------|------|------|-----|
| **PoC** | 목적(거버넌스/통신비용/유휴자원) 확정 후 해당 클러스터 1개만 시범 | ~3개월 | 목적 지표 1개 측정 |
| **준비** | 계층형 오케스트레이션 + MCP/A2A 통신 계층 표준화 | 3~6개월 | 재현 가능 스택 구축 |
| **확장** | 재현 가능·성숙 구간(MCP·계층형)에 우선 배정, mesh·P2P는 모니터링 | 6개월+ | 성숙도 IRL ≥6 구간만 확장 |

### 7-4. 지난 분기 예측 회고

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 회고 표를 추가한다.

---

## 8. References

> Tier 0 비율: 72.5% (29/40개). Tier 3 비율: 0%. 재현 가능(코드·체크포인트) 14개. peer-reviewed 2개.

### 8-1. Peer-reviewed

- **S-01** | Borzunov et al. | "Petals: Collaborative Inference and Fine-tuning of Large Models" | arXiv 2209.01188 / ACL 2023 Demos | [링크](https://arxiv.org/abs/2209.01188v2) | Tier 0 / reproducible
- **S-02** | Zhang, Yue, Sun et al. | "G-Designer: Architecting Multi-agent Communication Topologies via GNNs" | ICML 2025 (arXiv 2410.11782) | [링크](https://arxiv.org/abs/2410.11782v3) | Tier 0

### 8-2. Preprint (arXiv)

- **S-07** | Tsang, Zhao et al. | "Reward Modeling for Multi-Agent Orchestration" (OrchRM) | [링크](https://arxiv.org/abs/2606.13598v1) | Tier 0
- **S-15** | Ghosh, Chakraborty | "Route, Communicate, and Reason" (GRADE) | [링크](https://arxiv.org/abs/2607.10836v1) | Tier 0
- **S-16** | Toeppe, Barrak, Ksontini | "A Large-Scale Dataset of MCP Implementations on GitHub" | [링크](https://arxiv.org/abs/2607.10123v1) | Tier 0
- **S-17** | Song, Zhang et al. | "WebSwarm" | [링크](https://arxiv.org/abs/2607.08662v1) | Tier 0
- **S-18** | Fujita | "The Context Access Divide" | [링크](https://arxiv.org/abs/2607.08495v1) | Tier 0
- **S-19** | Dhanyamraju et al. | "Autonomous Event-Driven Multi-Agent Orchestration" | [링크](https://arxiv.org/abs/2606.20058v1) | Tier 0
- **S-20** | Alier Forment et al. | "Agents All the Way Down" | [링크](https://arxiv.org/abs/2606.11869v1) | Tier 0
- **S-21** | Kabir, Xue, Zheng, Lou | "INFRAMIND: Infrastructure-Aware Multi-Agent Orchestration" | [링크](https://arxiv.org/abs/2606.11440v1) | Tier 0
- **S-22** | Chen, Sun, Keung et al. | "Understanding How Enterprises Adopt MCP" | [링크](https://arxiv.org/abs/2606.09182v1) | Tier 0
- **S-23** | Zhang, Liaotian | "Queen-Bee Agents" | [링크](https://arxiv.org/abs/2606.06545v1) | Tier 0
- **S-24** | Zhu, Gao, Chen et al. | "LAP: An Agent-to-Instrument Protocol" | [링크](https://arxiv.org/abs/2606.03755v1) | Tier 0
- **S-25** | Mittal | "Capability Advertisement as a Market for Lemons" | [링크](https://arxiv.org/abs/2606.03034v1) | Tier 0
- **S-26** | Touheed | "SS-ZKR: Spatial-Semantic Zero-Knowledge Routing" | [링크](https://arxiv.org/abs/2606.00962v1) | Tier 0
- **S-27** | Zheng, Yan et al. | "Indexing the Unreadable" (A2X) | [링크](https://arxiv.org/abs/2605.29270v1) | Tier 0
- **S-28** | Li, Ke | "Decoupled Intelligence" (SUMO) | [링크](https://arxiv.org/abs/2605.27685v1) | Tier 0
- **S-29** | Wei | "Architectural Design Decisions in AI Agent Harnesses" | [링크](https://arxiv.org/abs/2604.18071v1) | Tier 0 (single_study)
- **S-30** | Pham, Tummalapalli et al. | "Multi-Agent Orchestration for Materials Screening" | [링크](https://arxiv.org/abs/2604.07681v1) | Tier 0
- **S-31** | Pantiukhin, Kuznetsov et al. | "A Hierarchical Multi-Agent System for Geoscientific Data" (PANGAEA-GPT) | [링크](https://arxiv.org/abs/2602.21351v1) | Tier 0
- **S-32** | Ehtesham, Singh, Gupta, Kumar | "A survey of agent interoperability protocols (MCP/ACP/A2A/ANP)" | [링크](https://arxiv.org/abs/2505.02279v2) | Tier 0
- **S-33** | Paolo, Benechehab et al. | "TAG: A Decentralized Framework for Multi-Agent HRL" | [링크](https://arxiv.org/abs/2502.15425v4) | Tier 0
- **S-34** | Xu, Li, Chen, Zhao, Tang, Guo | "Towards Resource-Efficient Serverless LLM Inference with SLINFER" (구 LLM-Mesh) | [링크](https://arxiv.org/abs/2507.00507v2) | Tier 0
- **S-35** | Nair, Saini | "Towards Distributed Inference of LLMs on a P2P Network" | [링크](https://arxiv.org/abs/2606.17059v1) | Tier 0
- **S-40** | Moore | "A Taxonomy of Hierarchical Multi-Agent Systems" | [링크](https://arxiv.org/abs/2508.12683v1) | Tier 0 (single_study)

### 8-3. 기업 Research-grade

- **S-03** | Soria Parra, Spahr-Summers | "Introducing the Model Context Protocol" | Anthropic | [링크](https://www.anthropic.com/news/model-context-protocol) | Tier 0 / reproducible
- **S-06** | Wu, Bansal, Zhang et al. | "AutoGen" | Microsoft Research | [링크](https://www.microsoft.com/en-us/research/blog/autogen-enabling-next-generation-large-language-model-applications/) | Tier 0 / reproducible
- **S-12** | Ryabinin, Borzunov | "Petals: decentralized inference and finetuning" | Yandex Research | [링크](https://research.yandex.com/blog/petals-decentralized-inference-and-finetuning-of-large-language-models) | Tier 1 / reproducible
- **S-36** | Surapaneni, Jha, Vakoc, Segal | "Announcing the Agent2Agent Protocol (A2A)" | Google Developers Blog | [링크](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/) | Tier 1 / reproducible

![an illustrated flow chart showing the flow of data between the remote agent and the client agent to produce secure collaboration, task and state ma...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260716/20260716_tech-research_key_content_02.webp)
*(an illustrated flow chart showing the flow of data between the remote agent and the client agent to produce secure collaboration, task and state ma..., 출처: https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/)*


![Figure 4 displays two small chessboards side-by-side, with black and white chess pieces in various positions on each board showing a game in progre...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260716/20260716_tech-research_architecture_03.webp)
*(Figure 4 displays two small chessboards side-by-side, with black and white chess pieces in various positions on each board showing a game in progre..., 출처: https://www.microsoft.com/en-us/research/blog/autogen-enabling-next-generation-large-language-model-applications/)*


![Illustrated headshots of Daniel Carpenter, Timo Minssen, Chad Atalla, and Kathleen Sullivan for the Microsoft Research Podcast](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260716/20260716_tech-research_person_01.webp)
*(Illustrated headshots of Daniel Carpenter, Timo Minssen, Chad Atalla, and Kathleen Sullivan for the Microsoft Research Podcast, 출처: https://www.microsoft.com/en-us/research/blog/autogen-enabling-next-generation-large-language-model-applications/)*


### 8-4. 기업 Engineering-grade

- **S-04** | Taneja | "Multi-Node Clustering on NVIDIA DGX Spark" | NVIDIA Developer Blog | [링크](https://developer.nvidia.com/blog/run-local-ai-agents-with-faster-models-and-multi-node-clustering-on-nvidia-dgx-spark/) | Tier 0 / reproducible
- **S-05** | Hammadou, Coupe | "Multi-Agent Warehouse AI Command Layer" | NVIDIA Developer Blog | [링크](https://developer.nvidia.com/blog/multi-agent-warehouse-ai-command-layer-enables-operational-excellence-and-supply-chain-intelligence/) | Tier 0 / reproducible
- **S-08** | (n/a) | "Multi-agent private networking patterns in Google Cloud" | Google Cloud Architecture Center | [링크](https://docs.cloud.google.com/architecture/multi-agent-private-networking-patterns) | Tier 1
- **S-09** | He et al. | "Choose your agentic AI architecture components" | Google Cloud Architecture Center | [링크](https://docs.cloud.google.com/architecture/choose-agentic-ai-architecture-components) | Tier 1
- **S-10** | Nguyen, Feng | "Introducing CLI Agent Orchestrator (CAO)" | AWS Open Source Blog | [링크](https://aws.amazon.com/blogs/opensource/introducing-cli-agent-orchestrator-transforming-developer-cli-tools-into-a-multi-agent-powerhouse/) | Tier 1 / reproducible
- **S-11** | Howard, Jackson et al. | "Introducing Ambient Mesh" | Istio | [링크](https://istio.io/latest/blog/2022/introducing-ambient-mesh/) | Tier 1 / reproducible
- **S-37** | Surapaneni, Stephens | "A2A developer toolkit on Google Cloud" | Google Cloud Blog | [링크](https://cloud.google.com/blog/products/ai-machine-learning/agent2agent-protocol-is-getting-an-upgrade) | Tier 1 / reproducible
- **S-39** | McKelvey | "Mesh LLM: distributed AI computing on iroh" | n0, inc. | [링크](https://www.iroh.computer/blog/mesh-llm) | Tier 2

![Mesh LLM: distributed AI computing on iroh](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260716/20260716_tech-research_key_content_03.webp)
*(Mesh LLM: distributed AI computing on iroh, 출처: https://www.iroh.computer/blog/mesh-llm)*


![Today we are introducing CLI Agent Orchestrator (CAO, pronounced “kay-oh”), an open source, multi-agent orchestration framework that transforms how...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260716/20260716_tech-research_key_content_01.webp)
*(Today we are introducing CLI Agent Orchestrator (CAO, pronounced “kay-oh”), an open source, multi-agent orchestration framework that transforms how..., 출처: https://aws.amazon.com/blogs/opensource/introducing-cli-agent-orchestrator-transforming-developer-cli-tools-into-a-multi-agent-powerhouse/)*


![Today we are introducing CLI Agent Orchestrator (CAO, pronounced “kay-oh”), an open source, multi-agent orchestration framework that transforms how...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260716/20260716_tech-research_architecture_02.webp)
*(Today we are introducing CLI Agent Orchestrator (CAO, pronounced “kay-oh”), an open source, multi-agent orchestration framework that transforms how..., 출처: https://aws.amazon.com/blogs/opensource/introducing-cli-agent-orchestrator-transforming-developer-cli-tools-into-a-multi-agent-powerhouse/)*


### 8-5. 보조 자료

- **S-13** | (n/a) | "What is the Model Context Protocol (MCP)?" | modelcontextprotocol.io | [링크](https://modelcontextprotocol.io/introduction) | Tier 1
- **S-14** | (n/a) | "Agent2Agent (A2A) Protocol" | Linux Foundation | [링크](https://a2a-protocol.org/latest/) | Tier 1
- **S-38** | (n/a) | "Architecture Overview | Solace Agent Mesh" | Solace | [링크](https://solacelabs.github.io/solace-agent-mesh/docs/documentation/getting-started/architecture/) | Tier 2

### 8-6. 코드·체크포인트·데이터셋

- Petals — [github.com/bigscience-workshop/petals](https://github.com/bigscience-workshop/petals) [S-01]
- MCP SDK·사양 — [modelcontextprotocol.io](https://modelcontextprotocol.io/introduction) [S-03, S-13]
- A2A 사양 — [a2a-protocol.org](https://a2a-protocol.org/latest/) [S-14]
- MCP GitHub 실증 데이터셋(2,297개) — [S-16]

---

## 9. Appendix

### 9-1. Methodology

- 검색 키워드: Mesh LLM · Mesh Agent · Agent Mesh Network · Decentralized LLM Inference · Multi-Agent Mesh Topology (+ synonyms/adjacent)
- 연도 범위: 2024~2026 (seminal은 2022 Petals 포함)
- 도구: arXiv API + WebSearch + WebFetch
- 검증 절차: tech-source-credibility v1.1 (authority_score + Tier + reproducible)
- 종합 절차: tech-critical-synthesis v1.1 (6단계, 특징·설명·차이점 3축)

### 9-2. Source Audit

| 카테고리 | 개수 | 비율 |
|---------|------|------|
| Tier 0 | 29 | 72.5% |
| Tier 1 | 9 | 22.5% |
| Tier 2 | 2 | 5.0% |
| Tier 3 | 0 | 0% |
| Reproducible | 14 | 35.0% |
| Peer-reviewed | 2 | 5.0% |
| 기술 깊이 출처(tech_depth) | 40 | 100% |
| Market signal 출처 | 0 | 0% |
| Conflicts of interest flagged | 2 (single_study: S-29, S-40) | 5.0% |

부분 면제 사유: mesh를 직접 겨눈 head-to-head 벤치마크는 원자료 자체가 부재해(Insufficient evidence) §4-2 다수 셀을 빈 수치가 아닌 명시적 부재로 표기했다. 이는 T15 위반이 아니라 코퍼스 한계의 정직한 반영이다.

### 9-3. Glossary

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| P2P | Peer-to-Peer | 중앙 서버 없는 노드 간 직접 연결 |
| MCP | Model Context Protocol | 에이전트-툴 연결 개방형 표준 |
| A2A | Agent-to-Agent Protocol | 에이전트 간 통신 표준 |
| ACP | Agent Communication Protocol | 에이전트 통신 프로토콜(로드맵 중간 단계) |
| ANP | Agent Network Protocol | 에이전트 네트워크 프로토콜 |
| GNN | Graph Neural Network | 그래프 신경망 |
| VGAE | Variational Graph Auto-Encoder | 변이형 그래프 오토인코더 |
| KV 캐시 | Key-Value Cache | 트랜스포머 추론 중간 상태 캐시 |
| QUIC | Quick UDP Internet Connections | UDP 기반 저지연 전송 프로토콜 |
| NAT | Network Address Translation | 네트워크 주소 변환(P2P 우회 대상) |
| SLO | Service Level Objective | 서비스 수준 목표 |
| IRL | Implementation Readiness Level | 구현 성숙도 1~9 |
| HMAS | Hierarchical Multi-Agent System | 계층형 멀티에이전트 시스템 |
| MARL | Multi-Agent Reinforcement Learning | 멀티에이전트 강화학습 |
| pass@1 | pass at 1 | 첫 시도 정답 비율(코드 생성 지표) |

### 9-4. 클러스터-출처 매핑 요약

- **Cluster A (P2P 추론)**: S-01, S-04, S-12, S-34, S-35, S-39
- **Cluster B (토폴로지)**: S-02, S-05, S-06, S-10, S-15, S-17, S-19, S-21, S-23, S-28, S-29, S-30, S-31, S-33, S-40
- **Cluster C (프로토콜)**: S-03, S-08, S-09, S-11, S-13, S-14, S-16, S-18, S-20, S-22, S-24, S-25, S-26, S-27, S-32, S-36, S-37, S-38

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: tech-research-style-guide v1.1 (deep-tech, 특징·설명·차이점 3축). H2 8개 권장 + IRL 1~9 + [S-NN] 인용 마커 강제 + T15 차이점 매트릭스 + T16 시장 분리.*
*생성: 2026-07-16*

<!-- nav-start -->
---

← [이전 2026-07-12](<20260712-AI-기술리서치-claude-j-space-evaluation-awareness>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-07-25](<20260725-리서치-voice-ramble-llm-workflow>) →
<!-- nav-end -->
