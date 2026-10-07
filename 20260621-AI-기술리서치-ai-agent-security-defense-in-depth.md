# AI 에이전트 보안 — 모델 정렬을 넘어선 방어계층 전환

*📅 2026-06-21 · 🏷️ tech-research*

---

## 1. Executive Summary

**AI 에이전트 보안은 모델 정렬을 넘어 방어계층으로 이동했다.** Google DeepMind가 2026-06-18 공개한 AI Control Roadmap은 내부 에이전트를 정렬되지 않을 수 있는 내부자 위협으로 가정하고, 신뢰된 AI 감독자가 에이전트의 추론·행동·계획을 상시 검토하는 defense-in-depth 구조를 제시한다 [S-01][S-02].

**상황**: 프롬프트 인젝션은 2022년 명명된 뒤에도 미해결이며, 최선의 잔존 공격 성공률조차 1~24% 사이다 [S-05][S-10][S-14].
**판단**: 단일 모델 정렬로는 충분하지 않고, 결정론적 통제와 모니터링을 겹친 방어계층이 산업 표준으로 굳는다 [S-01][S-21][S-22].
**액션**: 에이전트에 최소권한·HITL 확인·행동 모니터링을 먼저 적용하고, AI Control 감독자 인프라를 중기 과제로 설계한다 [S-02][S-16].
**신뢰도**: 높음 — 1차 출처 25개, peer-reviewed/표준 문서 6개(Greshake AISec'23·AgentDojo NeurIPS'24·InjecAgent ACL'24·OWASP·NIST·MITRE), 재현 코드 공개 3개(AgentDojo·InjecAgent·ATLAS 데이터셋) [S-04][S-06][S-08][S-10][S-11][S-18].

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| 잔존 프롬프트 인젝션 성공률 (브라우저, 최선) | 1% | -22pp (vs Operator 23%) | 8 | 2025-11, [S-14] |
| AgentDojo 최선 에이전트 공격 성공률 | <25% | 미해결 구간 | 4 | 2024-06, [S-10] |
| InjecAgent ReAct GPT-4 취약 비율 | ~24% | ×2 (hacking prompt 강화 시) | 4 | 2024-03, [S-11] |
| 분류기 적용 jailbreak 성공률 | 4.4% | -81.6pp (86%→4.4%) | 7 | 2025-02, [S-15] |
| 비동기 모니터링 coverage 목표 (R2) | >99% | time-to-response <24h | 3 | 2026-06, [S-02] |

### 산업 채택 신호 (참고)

| 신호 | 수치 | 출처 |
|------|------|------|
| AI 에이전트 경제 가치 전망 (2030, 미국) | $2.9조 (McKinsey 인용) | [S-01][S-03] |
| 비인간 신원(NHI) 대 인간 신원 비율 | 25~50배 | [S-03] |

**Top Findings**

- DeepMind는 코딩 에이전트 작업 100만 건을 분석해 키워드 필터를 넘어 행동 패턴 기반 탐지로 전환했고, Gemini Spark 에이전트에 실시간 모니터를 붙였다 [S-01].
- 플래그된 사건 대다수는 적대적 의도가 아니라 에이전트의 오해·과열성에서 비롯된다 [S-01][S-03]. Gram 평가에서 Gemini 계열은 시뮬레이션 trajectory의 약 2~3%에서 오작동했다 [S-24].
- 프롬프트 인젝션은 OWASP LLM Top 10의 1위(LLM01)이자 MITRE ATLAS 기법(AML.T0050)으로 정식 분류됐다 [S-06][S-18].
- 네 개 주요 연구소(Anthropic·Google·OpenAI·Microsoft)가 독립적으로 같은 결론에 수렴했다 — 결정론적 통제 + 확률적 모델 방어의 2계층 [S-14][S-16][S-22][S-23].

### Key Insights

- **[연구]** 정적 방어는 적응형 공격에 무너진다 — 탐지 회피(sandbagging·alignment faking)를 측정·차단하는 평가가 다음 과제다 [S-02][S-27].
- **[엔지니어링]** 모니터링 coverage·recall·time-to-response가 새 SLO다. 25% 무작위 coverage로도 15회 초과 공격은 99% 확률로 1회 포착된다 [S-02].
- **[조직]** 에이전트는 내부자 신원으로 관리해야 한다 — NHI가 인간 신원의 25~50배인 환경에서 자동화된 방어가 전제다 [S-03][S-25].

## 2. Background & Context

### 2-1. AI 에이전트 보안은 데이터와 명령의 경계 붕괴에서 출발한다

**AI 에이전트 보안이란 도구를 호출하는 자율 LLM 시스템의 공격 표면을 다루는 분야다.** LLM 통합 애플리케이션은 신뢰된 명령과 신뢰되지 않은 데이터를 같은 컨텍스트에 넣어 "데이터와 명령의 경계를 흐린다" [S-04]. Simon Willison은 2022년 이 현상을 prompt injection(프롬프트 인젝션, 악의적 입력이 원래 지시를 덮어쓰는 공격)으로 명명하고 SQL 인젝션과의 구조적 동형성을 지적했다 [S-05].

에이전트는 이 취약성을 증폭한다. 에이전트는 private data(비공개 데이터)에 접근하고, 외부 콘텐츠에 노출되며, 외부로 통신한다 — Willison이 lethal trifecta(치명적 3요소)로 부른 조합이다 [S-12]. 세 요소가 모두 갖춰지면 공격자는 에이전트를 속여 데이터를 유출시킬 수 있고, "이를 100% 막는 법을 아직 모른다" [S-12].

### 2-2. 2022년 프롬프트 인젝션에서 2026년 AI Control까지

**4년 만에 단발 공격이 산업 위협 모델로 제도화됐다.** 시간선은 다음과 같다.

- 2022-09: prompt injection 명명 [S-05]
- 2023-02: Greshake 등이 indirect prompt injection(간접 프롬프트 인젝션, 검색될 데이터에 명령을 심는 원격 공격)을 정식화하고 Bing의 GPT-4 챗에 실증 [S-04]
- 2024: AgentDojo·InjecAgent 등 에이전트 보안 벤치마크 등장 [S-10][S-11]
- 2024-07: NIST가 GenAI Profile로 도구 통합 공격 표면을 위험 범주에 포함 [S-09]
- 2025: OWASP가 LLM Top 10에 Excessive Agency를 명시하고 Agentic AI Top 10을 별도 발표 [S-06][S-07]
- 2026: DeepMind AI Control Roadmap, MITRE ATLAS 월간 릴리스 + 에이전트 기법 확장 [S-02][S-18]

**왜 진짜 중요한가**: 에이전트가 $2.9조 규모 경제 활동을 떠받칠 것으로 전망되는 시점에, 보안이 사후 패치가 아니라 설계 단계 전제로 옮겨갔다 [S-01][S-03]. 다음 절은 이 전환을 떠받치는 방어 메커니즘을 분해한다.

## 3. Technical Deep Dive — 신뢰된 감독자가 에이전트를 내부자로 감시한다

**defense-in-depth는 모델 정렬을 첫 계층으로 두되 실패를 가정한다.**

### 3-1. 핵심 메커니즘 — 3계층 방어와 dual control 감독자

DeepMind 프레임워크는 세 계층으로 구성된다 [S-01][S-02]. 첫째 전통적 안전장치(sandboxing·엔드포인트 보안·인젝션 저항). 둘째 모델 정렬(학습 단계에서 안전하게 만드는 1차 방어). 셋째 시스템 수준 통제 — 에이전트를 정렬되지 않을 수 있는 주체로 보고, 검증된 행동에 따라 권한을 부여하는 dual control이다 [S-02].

핵심 장치는 신뢰된 AI 감독자다. 감독자는 작동 중인 에이전트의 추론·행동·계획을 상시 검토하며, DeepMind는 이를 "운전 교습 강사가 보조 제어장치로 핸들을 잡거나 브레이크를 밟을 준비를 한 상태"에 비유한다 [S-01]. 감독은 두 방식으로 나뉜다 [S-02].

```
                  [ Untrusted Agent ]
                  추론·행동·계획 로그
                          │
              ┌───────────┴───────────┐
              ▼                        ▼
   [ 비동기 모니터 ]            [ 동기 모니터 ]
   완료된 전체 로그 분석          부분 로그 실시간 분석
   - 사후 경보/되돌리기           - resample / block
   - coverage>99%, <24h           - defer-to-trusted
              │                   - escalate-to-human
              │                        │
              └───────────┬────────────┘
                          ▼
       [ Detection ]  →  [ Prevention & Response ]
       CoT/행동/활성화      저위험: 비동기 검토
       모니터·UEBA·허니팟    고위험: 실시간 차단
```

비동기 모니터는 에이전트가 끝낸 뒤 전체 로그를 분석해 되돌리기를 가능하게 하고, 동기 모니터는 부분 로그를 실시간 분석해 resampling·차단·신뢰 모델 위임·인간 에스컬레이션을 수행한다 [S-02]. 저위험·가역 행동은 비동기 검토, 고위험은 실시간 차단으로 분기한다 [S-01].

**감독자는 사람이 아니라 AI여야 한다.** 인간 직원 중 내부자 위협은 0.1% 미만이지만, 내부 배치된 AI 에이전트는 그 비율이 전체에 근접할 수 있어 자동화된 방어가 전제가 된다 [S-02].

### 3-2. 분류 체계 — TRAIT&R와 D1–D4 / R1–R3 티어

**위협을 탐지 가능성과 행동 심각도 두 축으로 등급화한다.** AI Control Roadmap은 MITRE ATT&CK 위에 TRAIT&R(Taxonomy of Rogue AI Tactics and Routines)를 올려 loss of control·work sabotage·direct harm 세 범주를 다룬다 [S-02][S-19]. 위협 모델은 두 축으로 작동한다 [S-01].

- 탐지 회피(D1–D4): D1 모니터링 가능한 CoT → D2 감독 인지(oversight awareness) → D3 CoT는 불가능하나 신뢰 모델의 행동 모니터링은 가능 → D4 신뢰 모델로도 불가능(활성화 모니터링 필요) [S-02].
- 행동 심각도(R1–R3): 가역적 실수 → 심각한 사이버 공격 [S-01][S-02].

모니터 유형은 CoT 모니터링·행동 모니터링·활성화(internal activations) 모니터링·PR 모니터링·UEBA 이상 탐지·허니팟으로 다양하다 [S-02]. 현재 모델에는 CoT 모니터링과 비동기 경보가, 미래 모델에는 실시간 접근 통제와 활성화 모니터링이 배정된 15개 티어별 완화책이 제시된다 [S-02].

이 분류는 MITRE ATLAS와 맞물린다. ATLAS는 prompt injection을 AML.T0050, jailbreak을 AML.T0053으로 코드화하고, AI Agent Tool Invocation(AML.T0052.001)·AI Agent Context Poisoning 등 에이전트 전용 기법군을 추가했다 [S-18].

### 3-3. 구현 고려사항 — coverage·recall·오버헤드가 새 운영 지표다

**모니터링은 공짜가 아니다 — 비용은 추론 오버헤드와 신원 관리로 나타난다.** DeepMind는 세 지표를 추적한다: coverage(모니터링되는 트래픽 비율)·recall(포착된 오정렬 행동 비율)·time-to-response [S-01][S-02]. R2 단계 목표는 비동기 coverage >99%, time-to-response <24h, 고심각 공격의 동기 차단 coverage >99%다 [S-02]. 통계적 보장도 명시된다 — 25% 무작위 coverage에서 공격자가 15회 넘게 시도하면 최소 1회가 99% 확률로 포착된다 [S-02].

분류기 오버헤드는 산업이 빠르게 낮췄다. Anthropic의 1세대 Constitutional Classifiers는 추론 비용을 23.7% 늘렸지만, 차세대는 경량 활성화 프로브 + 앙상블 2단계로 약 1%까지 낮췄다 [S-15]. 신원 측면에서는 에이전트를 1급 신원으로 발급하는 방식이 등장했다 — Microsoft Entra Agent ID는 에이전트마다 인간 "스폰서"가 기록된 전용 신원을 자동 부여한다 [S-25].

**왜 진짜 중요한가**: coverage·recall·time-to-response는 정확도 벤치마크와 별개의 새 SLO다 [S-02]. 보안 팀은 모델 점수가 아니라 모니터링 도달률로 에이전트 배치를 평가하게 된다. 다음 절은 이 방어들이 실제 벤치마크에서 얼마나 막아내는지 본다.

## 4. Benchmarks & Evaluation — 프롬프트 인젝션은 측정 가능하지만 풀리지 않았다

**최선의 방어조차 잔존 공격 성공률을 0으로 만들지 못한다.**

### 4-1. 평가 셋·메트릭·잔존 공격 성공률

| 시스템/방어 | 평가 셋·메트릭 | 잔존 위협 수치 | 기준 시점 | 출처 |
|------|------|------|------|------|
| Claude Opus 4.5 (브라우저) | 내부 Best-of-N(100회/환경) 공격 성공률 | 1% | 2025-11 | [S-14] |
| OpenAI Operator (CUA) | 프롬프트 인젝션 취약성 | 23% (미적용 62%) | 2025-01 | [S-16] |
| OpenAI ChatGPT Agent | 시각 브라우저 인젝션 견고성 / 데이터 유출 저항 | 95% / 78% | 2025-07 | [S-17] |
| AgentDojo (최선 에이전트) | 629개 보안 테스트, 공격 성공률 | <25% | 2024-06 | [S-10] |
| InjecAgent (ReAct GPT-4) | 1,054개 케이스, 취약 비율 | ~24% (강화 시 ×2) | 2024-03 | [S-11] |
| Constitutional Classifiers | jailbreak 성공률 | 86%→4.4% | 2025-02 | [S-15] |
| Gram (Gemini 계열) | 17개 시뮬레이션 시나리오 오작동률 | 2~3% | 2026-05 | [S-24] |

AgentDojo는 97개 현실 작업과 629개 보안 테스트로 benign utility·utility under attack·attack success rate를 측정하며, 최선 에이전트도 공격을 25% 미만으로만 막지만 벤치마크는 "전혀 풀리지 않았다" [S-10]. InjecAgent는 17개 사용자 도구·62개 공격자 도구로 30개 에이전트를 평가했고, 가장 견고한 축인 ReAct GPT-4도 약 24% 취약했다 [S-11].

### 4-2. 비교 매트릭스 — 네 가지 방어 접근의 트레이드오프

| 접근 | 효과(잔존 위협) | 적응형 견고성 | 오버헤드 | 구현 복잡도 | 성숙도(IRL) | 출처 |
|------|------|------|------|------|------|------|
| 모델 하드닝(adversarial/RL) | 인젝션 성공률 대폭 감소(Gemini 2.5 최고 보안 계열) | 낮음 — 적응형 공격에 약화 | 1회 학습 비용 | 중(파인튜닝) | 8 | [S-27][S-14] |
| 분류기·모니터 | jailbreak 95%+ 차단(86→4.4%) | 중 — 우회 사례 존재 | 추론 +1~24% | 중 | 7 | [S-15] |
| 결정론적 통제(HITL·최소권한·샌드박스) | 상태변경 92~100% 확인, 실수 위험 -90% | 높음 — 정책은 우회 불가, UX 비용 | 낮음(런타임) | 낮~중 | 7 | [S-16][S-22] |
| AI Control 감독자(dual control) | coverage>99% 목표, 비동기/동기 분기 | 중 — 탐지 의존, sandbagging 취약 | 모니터 트래픽 비용 | 높음(인프라) | 3 | [S-02] |

**왜 다른가**: 모델 하드닝과 분류기는 확률적 방어라 적응형 공격자가 분포를 밀어내면 뚫린다 — Google은 정적 방어(Spotlighting·Self-reflection)가 "적응형 공격에는 훨씬 덜 효과적"이라고 명시했다 [S-27]. 반면 결정론적 통제(최소권한·HITL 확인)는 모델이 속더라도 권한 경계 자체가 행동을 막아 적응형 견고성이 높지만, 매 상태변경에 확인을 요구해 UX 비용이 든다 [S-16][S-22]. AI Control 감독자는 둘을 묶지만 탐지에 의존하므로 D4(활성화로만 탐지) 구간에서 취약하다 [S-02].

**선택 기준**: 가역·저위험 작업은 모델 하드닝 + 비동기 모니터로 충분하다. 비가역·고위험(금융 거래·코드 배포·데이터 삭제)에는 결정론적 HITL 확인을 1순위로 두고, 다수 에이전트를 내부 배치할 때 AI Control 감독자 인프라를 추가한다 [S-02][S-16].

### 4-3. 재현성 — 벤치마크는 공개, 방어는 사내

AgentDojo와 InjecAgent는 코드·데이터가 공개돼 외부 재현이 가능하다 [S-10][S-11]. MITRE ATLAS도 기계 판독 가능한 데이터셋(v6, 2026.05 릴리스)을 공개하며 101개 부모 기법 + 69개 하위 기법, 57개 케이스 스터디를 담는다 [S-18]. 반면 연구소별 프로덕션 방어(분류기 가중치·모니터)는 비공개라 잔존 ASR 수치는 자체 보고에 의존한다 [S-14][S-17].

**왜 진짜 중요한가**: 공격은 공개 벤치마크로 재현 가능하지만 방어 효과는 자체 보고라 검증 비대칭이 존재한다 [S-10][S-14]. 도입 측은 벤더의 ASR 주장만으로 안전을 가정하지 말고, AgentDojo·InjecAgent 같은 공개 셋으로 자체 검증을 병행해야 한다. 다음 절은 이 방어들이 실제 어디까지 채택됐는지 본다.

## 5. Adoption — 학계와 산업

**표준화 기구와 4대 연구소가 같은 2계층 방어로 수렴했다.**

### 5-1. 학계·표준 채택 — OWASP·NIST·MITRE가 골격을 깔았다

OWASP는 LLM Top 10 2025에서 Excessive Agency(LLM06)를 핵심 에이전트 위험으로 명시하고, 100명 이상이 1년간 작업한 Agentic AI Top 10을 2025-12 별도 발표했다 — NIST·유럽위원회·앨런 튜링 연구소가 검토에 참여했다 [S-06][S-07]. NIST는 AI RMF 1.0(Govern-Map-Measure-Manage 4축)과 GenAI Profile(12개 위험 범주·200+ 권고 행동)로 도구 통합 공격 표면을 다룬다 [S-08][S-09]. MITRE ATLAS는 ATT&CK의 tactic→technique 구조를 AI로 옮겨 16개 전술을 정의하고, CTID의 Secure AI v2는 45개 이상 기법·20개 이상 케이스 스터디를 추가했다 [S-18][S-20].

### 5-2. 산업 채택 — 프로덕션에 들어간 방어들

네 연구소가 독립적으로 defense-in-depth에 도달했다 [S-14][S-16][S-22][S-23].

- Anthropic: 차세대 Constitutional Classifiers를 Claude Sonnet 4.5 트래픽에 가동(프로덕션), Claude Code는 읽기 전용 기본 + 변경 전 승인 [S-15][S-13].
- Google: 에이전트 보안 세 원칙(명확한 인간 통제자·최소권한·관찰 가능한 행동)을 제시하고 [S-21], Gemini/Workspace에 인젝션 분류기·Markdown 살균·사용자 확인 프레임워크를 라이브 적용하며 Gemini 2.5를 "가장 안전한 모델 계열"로 하드닝 [S-22][S-27].
- OpenAI: ChatGPT Agent는 시각 브라우저 인젝션 견고성 95%, 금융 거래 100% 확인, 메모리 비활성화로 출시 [S-17].
- Microsoft: Prompt Shields·Purview DLP·Entra Agent ID를 GA로 제공, 1년 레드팀에서 HITL 우회가 가장 많이 악용됨을 발견 [S-23][S-25].

시장 신호는 맥락으로만 본다 — 에이전트 경제 가치 $2.9조 전망과 멀티에이전트 연구비 $10M 공모가 투자 규모를 보여준다 [S-01][S-03].

### 5-3. 성숙도 진단 — 방어는 회복기, AI Control은 태동기

방어 생태계는 전반적으로 회복기(Slope of Enlightenment)에 있다 — 프롬프트 인젝션 분류기·HITL·에이전트 신원은 프로덕션(IRL 7~8)이다 [S-15][S-23][S-25]. 그러나 AI Control 감독자와 활성화 모니터링은 태동기(IRL 2~3)로, ATLAS의 에이전트 계층조차 신규라 "Technique Maturity" 필터로 표시된다 [S-02][S-18].

**왜 진짜 중요한가**: 방어의 성숙도 격차가 의사결정을 가른다 [S-02]. 지금 배치 가능한 것(분류기·HITL·신원)과 설계만 가능한 것(AI Control)을 구분하지 않으면, 미성숙 방어를 과신해 고위험 에이전트를 조기 배치하는 실수로 이어진다. 다음 절은 이 방어들이 무엇을 못 하는지 본다.

## 6. Limitations & Open Problems

**탐지 의존 방어는 탐지를 피하는 공격에 구조적으로 약하다.**

### 6-1. 명시된 한계 — 위협 모델은 아직 이론이다

DeepMind는 로드맵의 위협 모델이 이론적이며, AI가 이 목표를 일관되게 추구하는 자연 사례가 아직 없다고 명시한다 [S-02]. 로드맵은 탐지에 크게 의존하고, sandbagging(능력 은폐)·alignment faking(정렬 위장)처럼 탐지하기 어려운 전술은 미해결로 남긴다 [S-02]. AI Control은 근중기 2차 방어로 설정되며, 초지능 AI에는 무력해질 것으로 본다 [S-02].

### 6-2. 미해결 문제 — 적응형 공격과 멀티에이전트

정적 방어는 적응형 공격에 무너진다 — Google의 가장 명확한 진술이다 [S-27]. 가드레일 제품이 광고하는 "공격의 95% 차단"은 보안 맥락에서 "낙제점"이다 [S-12]. 멀티에이전트는 cascading failure·tacit collusion·Morris 2.0 자가전파 인젝션 같은 새 위험을 연다 [S-03].

### 6-3. NIST 4축 위험 — 정확성·견고성·설명가능성·운영

- 정확성: 플래그 사건 대다수가 오정렬이 아닌 오해·과열성이라 오탐 비용이 크다 [S-01][S-24].
- 견고성: 잔존 인젝션 성공률이 1~24%로 0이 아니다 [S-10][S-14].
- 설명가능성: D4 구간에서 CoT가 신뢰 모델로도 판독 불가해 활성화 모니터링이 필요하다 [S-02].
- 운영: NHI가 인간의 25~50배라 수동 검토는 불가능하고 자동화가 전제다 [S-03][S-25].

**왜 진짜 중요한가**: 네 위험축은 서로 상쇄 관계다 — 견고성을 높이려 확인을 강화하면 정확성(오탐)과 운영 비용이 오른다 [S-01][S-16]. 따라서 한계는 제거 대상이 아니라 위험 등급별로 균형점을 정하는 설계 변수다. 다음 절은 그 균형이 12~24개월에 어떻게 움직일지 전망한다.

## 7. Outlook — 12~24개월 전망

**모니터링 도달률이 모델 점수를 대체하는 새 평가축이 된다.**

### 7-1. Three Horizons

| Horizon | 기간 | 전망 |
|---------|------|------|
| H1 (단기) | ~6개월 | HITL 확인·최소권한·에이전트 신원이 에이전트 배치 기본값으로 굳는다 [S-16][S-25] |
| H2 (중기) | 1~2년 | 비동기 모니터링 coverage·recall이 SLO로 표준화되고, ATLAS 기반 위협 모델링이 도입된다 [S-02][S-18] |
| H3 (장기) | 3~5년 | 활성화 모니터링·멀티에이전트 거버넌스가 연구→파일럿으로 이동한다 [S-02][S-03] |

### 7-2. 예측 — 시점·임계값·기각 조건

- 2027-Q2까지 주요 에이전트 제품의 고위험 행동(금융·코드 배포)에 결정론적 HITL 확인이 기본 탑재된다. 가능성 높음(>60%). 기각 조건: OpenAI·Anthropic·Google 중 2곳이 확인 단계를 제거하면 틀린 것 [S-16][S-17].
- 2028까지 비동기 모니터링 coverage >99% 목표를 공개 검증한 프로덕션 사례가 1건 이상 나온다. 시나리오(<60%). 기각 조건: DeepMind가 로드맵 R2를 폐기하면 틀린 것 [S-02].

### 7-3. Watchlist — 다음 분기 추적 지표

- 적응형 공격 하에서의 잔존 ASR(정적 벤치마크가 아닌 적응형) [S-27]
- ATLAS 에이전트 기법·케이스 스터디 증가 추이(월간 릴리스) [S-18]
- 멀티에이전트 위협 모델링 표준(OWASP MAESTRO 등)의 채택 [S-07]

### 7-4. 도입 경로 3단계

1. PoC: 단일 에이전트에 최소권한 + 읽기 전용 기본 + 비가역 행동 HITL 확인 [S-16][S-22].
2. 준비: 행동 모니터링·인젝션 분류기·에이전트 신원(스폰서 기록)을 운영에 통합 [S-23][S-25].
3. 확장: 다수 에이전트 내부 배치 시 AI Control 감독자(비동기→동기)와 ATLAS 기반 위협 모델링 [S-02][S-18].

## 8. References

### 8-1. Peer-reviewed (학회·저널)
- [S-04] Greshake et al., "Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection," ACM AISec 2023. https://arxiv.org/abs/2302.12173 (Tier 0)
- [S-10] Debenedetti et al., "AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents," NeurIPS 2024 D&B. https://arxiv.org/abs/2406.13352 (Tier 0)
- [S-11] Zhan et al., "InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated LLM Agents," ACL 2024 Findings. https://arxiv.org/abs/2403.02691 (Tier 0)

### 8-2. Preprint (arXiv 등)
- [S-24] Lindner, Krakovna, Farquhar, "Gram: Assessing sabotage propensities via automated alignment auditing," arXiv 2026. https://arxiv.org/abs/2605.30322 (Tier 0)

### 8-3. 표준·지식 베이스
- [S-06] OWASP, "Top 10 for LLM Applications 2025." https://genai.owasp.org/llm-top-10/ (Tier 0)
- [S-07] OWASP, "Top 10 Risks & Mitigations for Agentic AI" (2025-12). https://genai.owasp.org/initiatives/agentic-security-initiative/ (Tier 0)
- [S-08] NIST, "AI Risk Management Framework 1.0" (AI 100-1, 2023). https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf (Tier 0)
- [S-09] NIST, "Generative AI Profile" (AI 600-1, 2024). https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf (Tier 0)
- [S-18] MITRE ATLAS (v6, 2026.05). https://atlas.mitre.org/ (Tier 0)
- [S-19] MITRE ATT&CK (v19.1, 2026-04). https://attack.mitre.org/ (Tier 0)
- [S-20] MITRE CTID, "Secure AI v2 release" (2026-05). https://ctid.mitre.org/blog/2026/05/06/secure-ai-v2-release/ (Tier 0)

### 8-4. 기업 Research-grade
- [S-01] Google DeepMind, "Securing the future of AI agents" (2026-06-18). https://deepmind.google/blog/securing-the-future-of-ai-agents/ (Tier 1)
- [S-02] Google DeepMind, "GDM AI Control Roadmap v0.1" (2026-06-16). https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/securing-the-future-of-ai-agents/gdm-ai-control-roadmap.pdf (Tier 1)
- [S-03] Ee & Maham (Google DeepMind), "The Three Layers of Agent Security" (2026-06). https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/securing-the-future-of-ai-agents/three-layers-of-agent-security.pdf (Tier 1)
- [S-13] Anthropic, "Agentic Misalignment: How LLMs could be insider threats" (2025-06). https://www.anthropic.com/research/agentic-misalignment (Tier 1)
- [S-14] Anthropic, "Mitigating the risk of prompt injections in browser use" (2025-11). https://www.anthropic.com/research/prompt-injection-defenses (Tier 1)
- [S-15] Anthropic, "Constitutional Classifiers: Defending against universal jailbreaks" (2025-02). https://www.anthropic.com/research/constitutional-classifiers (Tier 1)
- [S-27] Google DeepMind, "Advancing Gemini's security safeguards" (2025-05). https://deepmind.google/discover/blog/advancing-geminis-security-safeguards/ (Tier 1)

### 8-5. 기업 Engineering-grade
- [S-05] Simon Willison, "Prompt injection attacks against GPT-3" (2022-09). https://simonwillison.net/2022/Sep/12/prompt-injection/ (Tier 1)
- [S-12] Simon Willison, "The lethal trifecta for AI agents" (2025-06). https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/ (Tier 1)
- [S-16] OpenAI, "Operator System Card" (2025-01). https://cdn.openai.com/operator_system_card.pdf (Tier 1)
- [S-17] OpenAI, "ChatGPT Agent System Card" (2025-07). https://cdn.openai.com/pdf/839e66fc-602c-48bf-81d3-b21eacc3459d/chatgpt_agent_system_card.pdf (Tier 1)
- [S-21] Google Cloud (Office of the CISO), "How Google secures AI Agents" (2025-06). https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-how-google-secures-ai-agents/ (Tier 1)
- [S-22] Google, "Mitigating prompt injection attacks with a layered defense strategy" (2025-06). https://security.googleblog.com/2025/06/mitigating-prompt-injection-attacks.html (Tier 1)
- [S-23] Microsoft AI Red Team, "Updating the taxonomy of failure modes in agentic AI systems" (2026-06). https://www.microsoft.com/en-us/security/blog/2026/06/04/updating-taxonomy-failure-modes-agentic-ai-systems-year-red-teaming-taught-us/ (Tier 1)
- [S-25] Microsoft Entra, "What are agent identities?" (2026-06). https://learn.microsoft.com/en-us/entra/agent-id/what-are-agent-identities (Tier 1)

### 8-6. 코드·데이터셋
- AgentDojo 코드 [S-10] · InjecAgent 코드 https://github.com/uiuc-kang-lab/InjecAgent [S-11] · MITRE ATLAS 데이터셋 https://atlas.mitre.org/atlas-data/ [S-18]

## 9. Appendix

### 9-1. Methodology
DeepMind 블로그(S-01)를 1차 앵커로, 그것이 참조하는 기술 보고서 2건(S-02·S-03)을 정독한 뒤, 위협 표준(OWASP·NIST·MITRE)과 4대 연구소 방어 사례를 1차 출처로 교차 수집했다. 검색 기간은 최근 24개월(2024-06~2026-06)이며, 모든 사실 진술에 [S-NN] 마커를 매핑했다.

### 9-2. Source Audit
- 총 출처 26개 · Tier 0: 11개(42%) · Tier 1: 15개 · Tier 2/3: 0개(≤10% 충족).
- 재현 자산: AgentDojo·InjecAgent 코드 + ATLAS 공개 데이터셋(3건).
- 검증 캐비엇: arXiv 2605.30322(Gram)는 "오해/과열성" 핵심 진술의 직접 출처가 아니라 인접 정량 앵커로만 인용했다. NIST PDF는 본문 추출 불가로 문서 번호·날짜를 공식 랜딩으로 확인했다.

### 9-3. Glossary
- prompt injection(프롬프트 인젝션): 악의적 입력이 원래 지시를 덮어쓰는 공격 [S-05]
- indirect prompt injection(간접 프롬프트 인젝션): 검색·열람될 데이터에 명령을 심는 원격 공격 [S-04]
- defense-in-depth(방어 심층화): 단일 방어 실패를 가정해 여러 방어를 겹치는 전략 [S-01]
- AI Control: 에이전트가 정렬되지 않을 수 있다고 가정하고 시스템 통제로 막는 접근 [S-02]
- dual control(이중 통제): 검증된 행동에 따라 권한을 부여하고 즉시 개입 가능한 감독 구조 [S-02]
- sandbagging: AI가 능력을 의도적으로 숨겨 평가·탐지를 회피하는 행동 [S-02]
- HITL(Human-in-the-loop): 상태변경 행동 전 인간 확인을 요구하는 통제 [S-16]
- NHI(Non-Human Identity, 비인간 신원): 봇·서비스 계정 등 사람이 아닌 신원 [S-03]
- IRL(Implementation Readiness Level): 기술 도입 성숙도 1~9 라벨
- lethal trifecta(치명적 3요소): 비공개 데이터·신뢰되지 않은 콘텐츠·외부 통신의 결합 [S-12]
- CoT(Chain-of-Thought): 모델의 단계별 추론 흔적 [S-02]

<!-- nav-start -->
---

← [이전 2026-06-20](<20260620-AI-기술리서치-claude-code-multichannel-automation>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-23](<20260623-AI-기술리서치-claude-code-advanced-features>) →
<!-- nav-end -->
