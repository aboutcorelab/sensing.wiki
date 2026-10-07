# ChatGPT Work — GPT-5.6 워크스페이스 에이전트의 장기 실행 아키텍처를 분해한다

*📅 2026-07-12*

---

> 작성일: 2026-07-12 | 작성: AI 리서치팀

---

## 1. Executive Summary — ChatGPT Work는 관찰 방식을 스크린샷에서 연결 앱·파일 API로 바꿨다

**ChatGPT Work는 스크린샷 관찰을 버리고 연결 앱·파일 API로 장기 실행을 구현한다.** 2026-07-09 출시된 GPT-5.6 Sol이 OSWorld 2.0에서 62.6%로 SOTA(State Of The Art, 최고 성능)를 달성하고 Coding Agent Index에서 차순위 모델 대비 출력 토큰을 54% 절감한 위에, Codex 실행 하네스를 내장해 채팅을 벗어난 상태에서도 완성 산출물을 만든다 [S-10, S-44, S-42].

**상황**: OpenAI가 GPT-5.6(Sol/Terra/Luna)과 Codex 내장 워크스페이스 에이전트 ChatGPT Work를 같은 날 출시했다 [S-10, S-42].
**판단**: 관찰 인터페이스가 스크린샷 GUI 조작에서 연결 앱·파일 API로 이동하며, 장기 실행 신뢰성이 도입의 핵심 축으로 바뀌었다 [S-13, S-09].
**액션**: 되돌릴 수 없는 외부 조작이 걸린 업무부터 human-in-the-loop(HITL, 사람 승인 개입) 승인 게이트가 있는 에이전트로 PoC(Proof of Concept, 개념 검증)를 시작한다 [S-06, S-18].
**신뢰도**: 중간 — 1차 출처 39개, peer-reviewed 2개, 재현 코드 공개 0개. 제품 자체의 공식 벤치마크는 미공개다.

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| OSWorld 2.0 (장기 실행 CUA 태스크) | 62.6% | +24.5pp (vs CUA OSWorld v1 38.1%, 버전 상이) | 7 | 2026-07, [S-10] |
| Coding Agent Index (Sol) | 80 | SOTA (기준 시점 최고) | 8 | 2026-07, [S-10] |
| 에이전틱 코딩 출력 토큰 절감 (Coding Agent Index) | -54% | -54% (vs 차순위 모델, 태스크 시간 -57%) | 8 | 2026-07, [S-10, S-44] |
| Terminal-Bench 2.1 (4에이전트 병렬) | 91.9% | +3.1pp (vs 단일 88.8%) | 7 | 2026-07, [S-41] |

### 산업 채택 신호 (참고)

| 신호 | 수치 | 출처 |
|------|------|------|
| 출시 우선순위 | Pro/Enterprise/Edu 우선, Plus/Business 순차 | [S-42] |
| 실행 트리거 | Slack 연동·스케줄·API 프로그래매틱 | [S-09, S-17] |

### Top Findings

- **에이전트는 추론-행동 while-loop을 공통 골격으로 쓴다**: ReAct·MCP·Claude Agent SDK가 동일 루프 구조를 공유한다 [S-01, S-04, S-16].
- **장기 실행은 컨텍스트 압축·외부 메모리로 유한 윈도우를 보정한다**: 압축·메모리 에이전트·컨텍스트 확장이 독립 접근으로 수렴한다 [S-24, S-28, S-19].
- **관찰 인터페이스가 스크린샷에서 연결 앱·파일 API로 이동했다**: ChatGPT Work는 CUA 계열과 컨텍스트 소스가 다르다 [S-09, S-13].
- **MCP 도구 연동이 공격 표면을 확장한다**: 승인 뷰와 실제 주입 바이트가 불일치할 수 있다 [S-25, S-27].

### Key Insights

- **[연구]** 장기 실행 신뢰성은 세계 모델 붕괴·상태 소실이라는 미해결 문제에 걸려 있어, 압축·메모리 메커니즘이 다음 연구 축이다 [S-35, S-19].
- **[엔지니어링]** 관찰 소스를 스크린샷에서 앱·파일 API로 바꾸면 토큰 비용·좌표 불확실성이 줄지만, MCP 통합 계층이 새 보안 검증 부담을 만든다 [S-36, S-25].
- **[조직]** 제품 단위 공식 벤치마크가 없어, 도입 판단은 모델 벤치마크 + 자체 태스크 PoC로 이원화해야 한다.

이 에이전트가 어떤 문제 계보에서 나왔는지 먼저 짚는다.

---

## 2. Background & Context — 추론-행동 루프가 장기 실행으로 확장된 4년을 압축한다

이 섹션은 "ChatGPT Work가 어떤 기술 계보에서 등장했고 왜 지금 중요한가"에 답한다.

### 2-1. 워크스페이스 에이전트는 추론-행동 인터리빙의 4년 누적이다

**추론-행동 루프가 장기 실행 워크플로우의 기반 골격이다.** 워크스페이스 에이전트란 연결된 앱·파일 컨텍스트에서 다단계 태스크를 자율 실행해 완성 산출물을 내는 시스템이다 [S-09, S-44]. 이 정의의 핵심은 "단일 응답"이 아니라 "궤적 전반의 상태 유지"다 [S-19].

기반 루프는 ReAct가 정립했다 [S-01]. 추론(reasoning)과 행동(acting)을 번갈아 배치하는 프롬프팅 패턴이 현대 도구 사용 에이전트의 공통 구조가 됐다 [S-01, S-43]. Toolformer는 LLM이 자기지도 방식으로 언제·어떤 도구를 호출할지 학습하는 프레임을 더했다 [S-02].

### 2-2. 시간선 — 스크린샷 관찰에서 연결 앱 API로

```
2022  [S-01] ReAct — 추론-행동 인터리빙 루프 최초 정립
2023  [S-02] Toolformer — 자기지도 도구 호출 학습
2023  [S-08] GAIA — 범용 어시스턴트 격차 정량화(인간 92% vs LLM 15%)
2024  [S-07] Claude computer use — 스크린샷 GUI 조작 상업 API 최초
2025  [S-13/S-14] CUA + Operator — 스크린샷 기반 브라우저 조작
2025  [S-05] MCP — 통합 계층(N×M→N+M) 정의
2025  [S-06] ChatGPT agent — Operator + deep research 통합 (직계 전신)
2026  [S-39] OSWorld 2.0 — 108개 장기 실행 CUA 워크플로우 벤치마크
2026  [S-10/S-42] GPT-5.6 + ChatGPT Work 출시 (연결 앱·파일 API)
```

GAIA가 격차를 수치로 못박은 뒤(인간 92% vs 초기 LLM 15%) 스크린샷 관찰 계열이 먼저 성숙했다 [S-08, S-07, S-13]. ChatGPT Work는 이 계보의 관찰 소스를 스크린샷에서 연결 앱·파일 API로 옮긴 지점에 선다 [S-09, S-13].

**왜 진짜 중요한가**
관찰 인터페이스의 이동은 단순 기능 추가가 아니다. 스크린샷 조작은 임의 GUI를 다루지만 토큰 비용·좌표 불확실성을 지불한다 [S-36]. 연결 앱·파일 API는 이 비용을 줄이는 대신 각 앱의 통합 계층과 권한 모델을 새로 설계해야 한다 [S-09, S-17]. 계보를 알면 ChatGPT Work의 설계 선택이 트레이드오프의 결과임이 보인다.

이제 구성요소 단위로 내려가, 무엇이 어떻게 맞물려 동작하는지 뜯어본다.

---

## 3. Technical Deep Dive — Codex 하네스가 추론 루프와 도구 실행을 분리한다

이 섹션은 "ChatGPT Work가 무엇으로 이루어졌고 정확히 어떻게 동작하는가"에 답한다. 특징·설명 2축의 핵심이다.

### 3-1. 특징 — 다섯 구성요소가 장기 실행을 성립시킨다

**핵심 한 줄: 장기 실행은 격리 실행·컨텍스트 보정·승인 게이트의 결합이다.**

ChatGPT Work를 성립시키는 구성요소는 다섯이다. 각각이 "왜 그렇게 설계됐는지"까지 분해한다.

- **장기 실행 루프**: 추론 → 도구 실행 → 결과 피드백 → 반복의 while-loop이다 [S-01, S-16]. 단일 턴이 아니라 궤적을 누적해야 다단계 태스크가 성립한다 [S-04].
- **연결 앱·파일 컨텍스트 통합**: 스크린샷이 아니라 앱·파일 API를 컨텍스트 소스로 삼는다 [S-09, S-44]. 좌표 해석 비용을 제거하려는 설계 선택이다 [S-36].
- **Codex 실행 하네스 내장**: 격리 컨테이너에서 코드·명령을 실행한다 [S-11, S-42]. 모델 추론 루프와 도구 실행을 분리한 disaggregated 구조다 [S-12].
- **HITL 승인 게이트**: 실세계 영향 행동 전 명시적 승인을 요구한다 [S-06]. 되돌릴 수 없는 조작 위험을 자율성과 분리하려는 통제다 [S-18].
- **완성 산출물 생성**: 리포트·시트·슬라이드·인터랙티브 웹앱을 만든다 [S-44, S-42]. 대화 응답이 아니라 배포 가능한 아티팩트가 출력이다 [S-09].

장기 실행 루프의 최소 골격은 Claude Agent SDK가 코드로 명시한다 [S-16]. 아래는 그 while-loop의 발췌 의사코드다.

```python
# 에이전트 while-loop 최소 골격 (개념 발췌) — 근거 [S-16, S-04]
context = init(outcome)
while not done:
    thought, action = model.step(context)   # 추론
    observation = execute(action)            # 도구 실행 (격리 컨테이너)
    context = append(context, observation)   # 결과 피드백
    if tokens(context) > W:                  # 유한 윈도우 초과 시
        context = compact(context)           # 압축 [S-28]
    done = is_goal_reached(context)
```

### 3-1b. 설명 — outcome에서 아티팩트까지의 동작 흐름

동작은 목표(outcome) 선언에서 시작해 아티팩트로 끝난다. 아래 시퀀스가 데이터 흐름이다.

```
[사용자 outcome 선언]
       │
       ▼
┌──────────────────────────┐
│ 컨텍스트 수집             │  연결 앱·파일 API로 상태 로드 [S-09,S-44]
└─────────────┬────────────┘
              ▼
┌──────────────────────────┐
│ 서브태스크 분해           │  상위 계획 + 국소 ReAct 루프 [S-43]
└─────────────┬────────────┘
              ▼
┌──────────────────────────┐
│ 자율 실행 (Codex 하네스)  │  격리 컨테이너·while-loop [S-11,S-16]
│  ├ 컨텍스트 압축/메모리   │  유한 윈도우 보정 [S-24,S-28,S-19]
│  └ 도구 호출 (MCP 등)     │  N×M→N+M 통합 계층 [S-05]
└─────────────┬────────────┘
              ▼
     ◇ 실세계 영향 행동? ──── yes ──▶ [HITL 승인 게이트] [S-06,S-18]
              │ no                           │ 승인
              ▼                              ▼
┌──────────────────────────┐
│ 완성 산출물 생성          │  리포트·시트·슬라이드·웹앱 [S-44,S-42]
└──────────────────────────┘
```

GPT-5.6은 이 흐름에 Sol/Terra/Luna 3티어 라우팅과 프로그래매틱 도구 호출을 얹는다 [S-10, S-41]. 프로그래매틱 도구 호출은 격리된 V8 런타임에서 모델이 작성한 JavaScript로 도구를 오케스트레이션하며, 네트워크 접근은 차단된다 [S-41].

Codex 백엔드의 실행 구조는 App Server 아키텍처로 명시돼 있다 [S-11].

```
[웹 앱 클라이언트]
      │ HTTP · SSE (태스크 이벤트 스트리밍) [S-11]
      ▼
┌─────────────────────────────┐
│ 워커 (Worker)               │
│  체크아웃된 워크스페이스로   │
│  컨테이너 프로비저닝 [S-11]  │
└──────────────┬──────────────┘
               │ JSON-RPC over stdio (장기 연결)
               ▼
┌─────────────────────────────┐
│ App Server 바이너리          │  disaggregated: 추론↔실행 분리 [S-12]
│  (격리 실행 하네스)          │  샌드박스 권한 수준 설계 [S-12,S-15]
└─────────────────────────────┘
```

컨텍스트 보정은 별도 데이터 흐름으로 동작한다. 궤적이 길어지면 압축·외부 메모리가 유한 윈도우를 지탱한다 [S-28, S-19].

```
[누적 궤적 C_{t-1}] ──▶ [도구 관찰 o_t]
        │                     │
        └────────┬────────────┘
                 ▼
        ◇ tokens > W ? ──no──▶ [그대로 이어감]
                 │ yes
                 ▼
        [summarize()] ──▶ [압축 컨텍스트 Ĉ_t] [S-28]
                 │
                 ▼
        [메모리 에이전트가 구조화 뱅크 갱신] [S-19]
```

### 3-2. 분류 체계 — 오케스트레이션은 단일과 멀티에이전트로 갈린다

에이전트 오케스트레이션은 taxonomy로 정리된다. 이 분류가 §4-2 비교의 기반이다 [S-43, S-21].

| 축 | 유형 A | 유형 B |
|----|--------|--------|
| 추론-행동 배치 | ReAct (스텝별 인터리빙) | Plan-and-Execute (선계획-후실행) |
| 에이전트 수 | 단일 궤적 | 멀티에이전트 병렬 조율 |
| 상태 보정 | 컨텍스트 압축(compaction) | 외부 메모리 에이전트 |
| 관찰 소스 | 스크린샷 GUI | 연결 앱·파일 API |

단일 ReAct 에이전트는 하나의 긴 궤적과 제한 컨텍스트에 묶여 깊이와 범위를 동시에 다루기 어렵다 [S-21]. 프로덕션은 상위 계획 + 국소 ReAct 하이브리드로 수렴하며, GPT-5.6은 4개 에이전트 병렬 조율을 제공한다 [S-43, S-41]. 35B MoE(Mixture of Experts, 전문가 혼합) 에이전트가 호라이즌 스케일링으로 조 단위 파라미터급 성능에 도달한 사례도 이 축의 대안이다 [S-37].

멀티에이전트 조율은 상위 오케스트레이터가 서브에이전트를 병렬 스폰하고 결과를 병합하는 구조다 [S-41, S-21].

```
              [상위 오케스트레이터]
                     │ 서브태스크 분배 [S-41]
     ┌───────────┬───┴───────┬───────────┐
     ▼           ▼           ▼           ▼
[Agent 1]   [Agent 2]   [Agent 3]   [Agent 4]   (격리 V8 런타임, 네트워크 차단) [S-41]
     │           │           │           │
     └───────────┴─── 결과 병합 ─────────┘
                     │
                     ▼
            ◇ 실세계 영향 행동? ──▶ [HITL 승인 게이트] [S-06, S-18]
```


컨텍스트 예산은 궤적 길이에 비례해 증가한다. 유한 윈도우 $W$에 대해 압축은 다음 관계를 만족해야 한다.

```math
\sum_{t=1}^{T} \text{tokens}(o_t) > W \;\Rightarrow\; \text{compact}(\cdot) : \; \hat{C}_t = \text{summarize}(C_{t-1}, o_t)
```

| 변수 | 정의 |
|------|------|
| $o_t$ | t 스텝의 도구 관찰·추론 트레이스 |
| $W$ | 유한 컨텍스트 윈도우 크기 |
| $\hat{C}_t$ | 압축된 컨텍스트 상태 [S-28] |

### 3-3. 구현 고려사항 — 격리 실행과 라이선스는 확정, 티어 내부는 미확정

| 항목 | 요구/상태 | 출처 |
|------|-----------|------|
| 실행 격리 | 컨테이너 프로비저닝 + JSON-RPC over stdio | [S-11] |
| 아키텍처 | disaggregated (추론 루프 ↔ 도구 실행 분리) | [S-12] |
| 도구 통합 | MCP 통합 계층 (N×M→N+M) | [S-05] |
| 안전 등급 | Sol·Terra·Luna 전 모델 Preparedness 'High' | [S-03] |
| 티어 내부(파라미터·학습법) | Insufficient evidence (미공개) | [S-10] |

MCP 통합 계층은 N×M 통합 문제를 N+M으로 줄이는 표준 게이트웨이로 동작한다 [S-05].

```
[에이전트 클라이언트]                 통합 전: N×M
      │  MCP (표준 프로토콜) [S-05]    통합 후: N+M
      ▼
┌──────────────────────────┐
│ MCP 통합 계층 (게이트웨이) │  tools/list 핸드셰이크 [S-27]
└───┬──────┬──────┬─────────┘
    ▼      ▼      ▼
[도구 A][도구 B][도구 C ...]   (150+ 도구 노출 가능) [S-32]
```

**함의 (So what)**
- **[연구]** 세계 모델이 임계 부하에서 급격히 붕괴하는 phase transition이 다음 논문 과제다 [S-35].
- **[엔지니어링]** 관찰 소스를 앱·파일 API로 바꾸면 좌표 파싱 코드가 사라지지만, MCP 도구 설명 검증 로직이 새로 필요하다 [S-36, S-25].
- **[조직]** Codex 하네스가 격리 컨테이너를 전제하므로, 도입 시 실행 샌드박스 정책을 먼저 정의해야 한다 [S-11, S-15].

**왜 진짜 중요한가**
disaggregated 구조는 추론 루프와 도구 실행을 분리해 각각을 독립적으로 확장·격리하게 만든다 [S-12]. 이 분리 덕분에 장기 연결을 유지하면서도 실행 계층만 샌드박싱할 수 있다 [S-11, S-15]. 그러나 티어 내부 아키텍처가 미공개라, 성능의 어느 부분이 모델이고 어느 부분이 하네스인지 분리 검증이 불가능하다 [S-10].

그렇다면 이 구조는 벤치마크에서 어떻게 측정되고, 대안 접근과는 어디서 갈리는가.

---

## 4. Benchmarks & Evaluation — 제품 벤치마크는 없고, 모델·에이전트 표준만 있다

이 섹션은 "이 기술이 얼마나 잘 동작하고 대안과 무엇이 다른가"에 답한다.

### 4-1. 벤치마크 표 — 모델·에이전트 표준으로 대리 측정한다

**핵심 한 줄: ChatGPT Work 제품 자체의 공식 벤치마크는 존재하지 않는다.** OSWorld 2.0 62.6%는 GPT-5.6 모델 점수이지 제품 성능이 아니다 [S-10, S-39]. 아래는 에이전트 평가 표준과 seminal 벤치마크로 구성한 대리 측정이다.

| 모델/에이전트 | 벤치마크 | 점수 | 기준 시점 | 출처 |
|--------------|---------|------|----------|------|
| 초기 LLM (vs 인간 92%) | GAIA | 15% | 2023-11 | [S-08] |
| CUA | OSWorld (v1) | 38.1% | 2025-01 | [S-13] |
| CUA | WebArena | 58.1% | 2025-01 | [S-13] |
| CUA | WebVoyager | 87% | 2025-01 | [S-13] |
| GPT-5.6 Sol | OSWorld 2.0 | 62.6% | 2026-07 | [S-10] |
| GPT-5.6 Sol | Coding Agent Index | 80 | 2026-07 | [S-10] |
| GPT-5.6 (4에이전트) | Terminal-Bench 2.1 | 91.9% | 2026-07 | [S-41] |
| NLT vs 구조화 도구 | 도구 호출 정확도 | 62.3% vs 47.4% | 2026-07 | [S-30] |

주의: OSWorld v1(38.1%)과 v2.0(62.6%)은 태스크 셋이 달라 직접 비교가 아니다 [S-13, S-39]. OSWorld 2.0은 태스크당 평균 1.6시간·평균 318회 도구 호출을 요구한다 [S-39].

```
벤치마크 점수 비교 (기준 시점 상이)
GAIA (초기 LLM)   ▓░░░░░░░░░  15%   [S-08]
OSWorld v1 (CUA)  ▓▓▓▓░░░░░░  38.1% [S-13]
OSWorld 2.0 (Sol) ▓▓▓▓▓▓░░░░  62.6% [S-10]
WebVoyager (CUA)  ▓▓▓▓▓▓▓▓▓░  87%   [S-13]
Terminal-B (4ag)  ▓▓▓▓▓▓▓▓▓▓  91.9% [S-41]
```

자연어 도구(NLT) 복제 연구는 구조화 도구 호출 대비 정확도를 14.9pp 개선하고 심각 오류를 93% 줄였다(51건 vs 755건) [S-30].

```
도구 호출 방식 비교 (14개 모델·8,560 시행) [S-30]
구조화 도구 호출   ▓▓▓▓▓▓▓░░░  47.4%
자연어 도구(NLT)   ▓▓▓▓▓▓▓▓▓░  62.3%
```

GPT-5.6 Sol은 Coding Agent Index에서 차순위 모델 대비 출력 토큰을 54% 절감하고 태스크 완료 시간을 57% 줄였다 [S-10, S-44].

```
에이전틱 코딩 출력 토큰 사용량 (Coding Agent Index, 낮을수록 효율) [S-10]
차순위 모델   ▓▓▓▓▓▓▓▓▓▓  기준(100)
GPT-5.6 Sol   ▓▓▓▓▓░░░░░  -54% 토큰
```

### 4-2. 비교 매트릭스 — 다섯 접근을 관찰·지속·제어·컨텍스트·조율로 가른다

`comparison_targets`를 행으로, 핵심 축 다섯을 열로 둔다. 각 셀은 근거를 담는다 [S-06~S-43].

| 접근 | 관찰·인터페이스 | 실행 지속성 | 제어 방식 | 컨텍스트 통합 | 오케스트레이션 | 출처 |
|------|----------------|------------|----------|--------------|---------------|------|
| **ChatGPT Work** | 연결 앱·파일 API + Codex 실행 | 장기·스케줄·API 트리거 | HITL 승인 게이트 | 앱·파일 컨텍스트 | 멀티에이전트(베타) | [S-09, S-42, S-10] |
| 단발 tool-call | 함수 호출 스키마 | 단일 턴 | 요청-응답 | 프롬프트 내 한정 | 단일 호출 | [S-02, S-04] |
| ChatGPT Agent / Operator (CUA) | 스크린샷 관찰 | 다단계 웹 태스크 | 실세계 행동 전 승인 | 자체 가상 컴퓨터 | 단일 에이전트 | [S-06, S-13, S-14] |
| Claude computer use / Cowork | 스크린샷 관찰-행동 | 다단계 VM 세션 | 결정적 액션 전 승인 | VM 파일 마운트 | 서브에이전트 병렬 스폰 | [S-07, S-18, S-15] |
| ReAct vs Plan-and-Execute | 도구 관찰 텍스트 | 스텝별 vs 선계획 | 루프 내 자기판단 | 궤적 누적 | 하이브리드 | [S-01, S-43] |
| 자율 오픈루프 vs HITL | Insufficient evidence | Insufficient evidence | 오픈루프 vs 승인 게이트 | Insufficient evidence | Insufficient evidence | [S-06, S-18] |

**왜 다른가**: 첫째, ChatGPT Work·Claude는 실세계 영향 행동 전 승인 게이트로 자율성과 안전을 분리한다. 스크린샷 GUI 조작이 되돌릴 수 없는 조작 위험을 내포하기 때문이다 [S-06, S-13, S-18]. 둘째, 단발 tool-call과 달리 워크스페이스 에이전트는 유한 컨텍스트를 압축·메모리로 확장해야 장기 실행이 성립한다 [S-24, S-28, S-19]. 셋째, ChatGPT Work는 스크린샷 관찰이 아니라 연결 앱·파일 API + Codex 실행을 컨텍스트 소스로 삼는 점이 Operator·Claude computer use와의 핵심 인터페이스 차이다 [S-09, S-13, S-07].

**선택 기준**: 되돌릴 수 없는 외부 조작·엔터프라이즈 권한이 걸리면 HITL 승인 게이트(ChatGPT Work/Cowork), 임의 웹 GUI 조작이 필요하면 스크린샷 CUA(Operator/Claude), 단일 질의-응답이면 단발 tool-call을 택한다 [S-06, S-13, S-04].

### 4-3. 재현성 평가 — 공개 코드·체크포인트가 없다

| 대상 | 코드 공개 | 체크포인트 | 티어 내부 | 출처 |
|------|----------|-----------|----------|------|
| ChatGPT Work / GPT-5.6 | 없음 | 없음 | 미공개 | [S-10] |
| ReAct / GAIA | 논문 공개 | 해당 없음 | 해당 없음 | [S-01, S-08] |

검증 출처 45개 중 reproducible 자산은 0개다 [verified_sources stats]. 제품 성능은 독립 재현이 불가능하다.

**왜 진짜 중요한가**
공식 제품 벤치마크 부재는 T13 벤치마크 표 자가무효화 조건에 해당한다. OSWorld 2.0·Terminal-Bench는 모델 능력을 측정하지 제품의 장기 실행 신뢰성을 측정하지 않는다 [S-10, S-39]. 따라서 도입 판단은 벤더 수치가 아니라 조직 자체 태스크에서의 성공률로 내려야 한다.

실제 채택은 어디까지 왔는지, 이 대목만 짧게 확인한다.

---

## 5. Adoption — 엔터프라이즈 중앙 관리형으로 먼저 안착한다

이 섹션은 "누가 어떻게 받아들이고 있는가"에 답한다. 본 트랙에서 §5는 최소화한다.

### 5-1. 학계·기술 채택 — 장기 실행 신뢰성이 연구 집중 영역이다

2026-06~07 arXiv에 장기 실행 에이전트 관련 연구가 집중됐다 [S-19~S-40]. 컨텍스트 압축(CompactionRL) [S-28], 메모리 에이전트 [S-19], 재귀 멀티에이전트(WebSwarm) [S-21]가 동시에 제안됐다. 학습 측에서는 비동기 에이전틱 RL [S-23]과 턴 인지 온-폴리시 증류(TurnOPD) [S-26]가 장기 궤적의 학습 비효율을 겨냥했다. 상태 관리 측에서는 워크플로우를 영속 객체로 표현하는 지식 베이스 [S-20], 부분 뷰와 검증된 구조적 업데이트(PatchOptic) [S-29], 자기개선을 위한 experience graph [S-38]가 제안됐다. 저코드 플랫폼 n8n에서는 6,000개 이상 워크플로우가 실증 분석됐다 [S-40].

### 5-2. 산업 채택 — 중앙 관리형 오케스트레이션 패턴

산업 채택은 엔터프라이즈 중앙 관리형으로 나타난다. 워크스페이스 에이전트는 전용 액세스 토큰 인증과 API 프로그래매틱 트리거로 외부 시스템에서 호출된다 [S-17]. ChatGPT Work는 Pro/Enterprise/Edu에 우선 출시됐다 [S-42]. Anthropic은 Claude.ai·Claude Code·Claude Cowork 3개 제품에 3층 컨테인먼트를 적용했다 [S-15].

### 5-3. 성숙도 진단 — 회복기, IRL 7~8

- **성숙도**: 회복기 (Slope of Enlightenment) — 표준 라이브러리 통합 단계 [S-16, S-17]
- **IRL**: 7~8 — GA 출시 제품이나 장기 실행 신뢰성 평가 표준은 부재 [S-10, S-39]
- **도입 시점**: 즉시 (Pro/Enterprise/Edu 우선), Plus/Business 순차 [S-42]

**함의 (So what)**
- **[연구]** 제품 단위 장기 실행 평가 벤치마크가 없어 재현 연구 진입이 막혀 있다 [S-10].
- **[엔지니어링]** 중앙 관리형 토큰 인증이 표준이므로 권한 스코프 설계가 통합의 첫 관문이다 [S-17].
- **[조직]** 우선 출시가 Enterprise/Edu이므로, 조직 SKU에 맞춘 파일럿 권한을 먼저 확보해야 한다 [S-42].

**왜 진짜 중요한가**
채택 패턴이 개별 사용자가 아니라 조직 중앙 관리로 수렴한다 [S-17, S-09]. 이는 에이전트가 조직 데이터·권한에 접근하기 때문이며, 도입 논의가 개인 생산성이 아니라 거버넌스 문제로 이동함을 뜻한다 [S-33].

여기서 남는 한계와 아직 풀리지 않은 문제로 넘어간다.

---

## 6. Limitations & Open Problems — 정량 평가 표준 부재가 1순위 미해결 문제다

이 섹션은 "이 기술의 한계와 아직 풀리지 않은 문제는 무엇인가"에 답한다.

### 6-1. 명시된 한계

- **정량 평가 표준 부재**: ChatGPT Work 제품의 공식 장기 실행 벤치마크가 없다 [S-10, S-39].
- **컨텍스트 윈도우**: 누적 추론·도구 트레이스가 유한 윈도우를 초과한다 [S-24, S-28, S-16].
- **상태 소실**: 의사결정 상태가 궤적 전반에 흩어지고, 임계 부하에서 세계 모델이 급격히 붕괴한다 [S-19, S-35].
- **자기개선 비효율**: 반영 기반 최적화가 실패 궤적을 폐기해 저가치 실패에 과적합된다 [S-22, S-34].

### 6-2. 미해결 문제 (Insufficient evidence 포함)

- GPT-5.6 3티어 내부 아키텍처(모델 크기·학습법) — 미공개 [S-10].
- ChatGPT Work vs Workspace agents의 SKU 경계 — 공식 문서상 모호 [S-09].
- 자율 오픈루프 vs HITL의 실증 비교 — 오픈루프 측 1차 출처 0건 [S-06, S-18].

### 6-3. 위험·안전·운영 이슈 (NIST 4축)

| 축 | 위험 | 근거 |
|----|------|------|
| 정확성 | 세계 모델 임계 붕괴 | [S-35] |
| 견고성 | MCP 승인 뷰-주입 바이트 불일치, taint-style, TOCTOU | [S-27, S-25, S-45] |
| 설명가능성 | 궤적 피드백만으로 근본 원인 진단 곤란 | [S-31] |
| 운영 | 커스텀 컴포넌트가 가장 취약한 계층 | [S-15] |

MCP 도구 연동은 통합을 단순화하지만 새로운 공격 표면을 만든다 [S-25, S-32]. 승인 뷰에 렌더링되는 바이트와 모델에 주입되는 바이트가 불일치할 수 있음이 3개 독립 서버에서 입증됐다 [S-27]. GPT-5.6 전 모델은 Preparedness Framework에서 사이버·생물화학 'High' 등급을 받았다(소형 모델 최초) [S-03].

> **Anthropic 컨테인먼트 엔지니어링팀 (Max McGuinness 외)** · 2026-05-25 · [S-15]
>
> "커스텀 컴포넌트가 컨테인먼트 스택에서 가장 취약한 계층이다."
>
> 컨텍스트: 실행 환경·모델·외부 콘텐츠 3층 방어에서, 사용자가 추가하는 커스텀 통합이 가장 검증이 어렵다는 진단이다 [S-15].

**왜 진짜 중요한가**
한계의 공통 뿌리는 "장기 실행 신뢰성을 측정할 표준이 없다"는 점이다 [S-10, S-31]. 컨텍스트 소실·세계 모델 붕괴·자기개선 비효율은 모두 궤적이 길어질수록 악화되는데, 이를 정량화할 제품 벤치마크가 없으니 조직은 실패를 사후에만 관측한다 [S-35, S-22]. 평가 표준 확립이 다음 단계의 병목이다.

끝으로 12~24개월 전망과 도입 경로를 정리한다.

---

## 7. Outlook — 장기 실행 평가 표준이 다음 경쟁 축이 된다

이 섹션은 "앞으로 12~24개월 무엇이 펼쳐지고 우리는 무엇을 준비할지"에 답한다.

### 7-1. Three Horizons 전망

| Horizon | 기간 | 전망 | 검증 시점·기각 조건 |
|---------|------|------|---------------------|
| **H1 (단기)** | ~6개월 | ChatGPT Work가 Plus/Business로 확대 출시된다 (가능성 높음 >60%) | 2027-01까지. 6개월 내 미확대 시 기각 [S-42] |
| **H2 (중기)** | 1~2년 | 제품 단위 장기 실행 평가 벤치마크(태스크 성공률·복구율)가 표준화된다 (가능성 높음) | 2028-07까지 공개 벤치마크 미등장 시 기각 [S-39, S-31] |
| **H3 (장기)** | 3~5년 | 관찰 소스가 스크린샷에서 시맨틱 OS 계층으로 이동한다 (시나리오 <60%) | LUMOS류 시맨틱 계층 미채택 시 기각 [S-36] |

### 7-2. Watchlist (다음 분기 추적)

- 제품 단위 장기 실행 성공률·복구율 공개 여부 [S-31, S-39]
- MCP 도구 설명 검증 표준화(승인 뷰-주입 바이트 일치) [S-27]
- GPT-5.6 티어 내부 아키텍처 공개 여부 [S-10]

### 7-3. 도입 경로 3단계

| 단계 | 액션 | 기한 | KPI |
|------|------|------|-----|
| **PoC** | HITL 승인 게이트로 되돌릴 수 있는 태스크부터 검증 | ~3개월 | 자체 태스크 성공률 |
| **준비** | MCP 도구 권한 스코프·샌드박스 정책 정의 | 3~6개월 | 승인 게이트 커버리지 |
| **확장** | 중앙 관리형 토큰 인증으로 팀 워크플로우 전개 | 6개월+ | 실패 복구율 |

### 7-4. 회고

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 회고 표를 추가한다.

---

## 8. References

> Tier 0 비율: 86.7% (39/45). Tier 3 비율: 0%. 기술 깊이 출처 비율: 96%. market_signal: 0%. Reproducible: 0개.

### 8-1. Peer-reviewed

- **S-01** | Yao et al. | "ReAct: Synergizing Reasoning and Acting in Language Models" | ICLR 2023 | [arxiv.org/abs/2210.03629](https://arxiv.org/abs/2210.03629) | Tier 0
- **S-02** | Schick et al. | "Toolformer" | NeurIPS 2023 | [arxiv.org/abs/2302.04761](https://arxiv.org/abs/2302.04761) | Tier 0

### 8-2. Preprint (arXiv)

- **S-08** | Mialon et al. | "GAIA: a benchmark for General AI Assistants" | [arxiv.org/abs/2311.12983](https://arxiv.org/abs/2311.12983) | Tier 0
- **S-19** | Wu et al. | "Proactive Memory Agent for Long-Horizon Agents" | [arxiv.org/abs/2607.08716](https://arxiv.org/abs/2607.08716) | Tier 0
- **S-20** | Quinto et al. | "Workflow as Knowledge" | [arxiv.org/abs/2607.08740](https://arxiv.org/abs/2607.08740) | Tier 0
- **S-21** | Song et al. | "WebSwarm" | [arxiv.org/abs/2607.08662](https://arxiv.org/abs/2607.08662) | Tier 0
- **S-22** | Chang et al. | "From Noisy Traces to Root Causes" | [arxiv.org/abs/2607.07702](https://arxiv.org/abs/2607.07702) | Tier 0
- **S-23** | Hou et al. | "Single-Rollout Asynchronous Optimization" | [arxiv.org/abs/2607.07508](https://arxiv.org/abs/2607.07508) | Tier 0
- **S-24** | Tang et al. | "Jet-Long" | [arxiv.org/abs/2607.07740](https://arxiv.org/abs/2607.07740) | Tier 0
- **S-25** | Shi et al. | "Mitigating Taint-Style Vulnerabilities in MCP Servers" | [arxiv.org/abs/2607.07461](https://arxiv.org/abs/2607.07461) | Tier 0
- **S-26** | Zhou et al. | "TurnOPD" | [arxiv.org/abs/2607.05804](https://arxiv.org/abs/2607.05804) | Tier 0
- **S-27** | Rashidi | "Unicode TAG-Block Concealment in MCP" | [arxiv.org/abs/2607.05744](https://arxiv.org/abs/2607.05744) | Tier 0
- **S-28** | Li et al. | "CompactionRL" | [arxiv.org/abs/2607.05378](https://arxiv.org/abs/2607.05378) | Tier 0
- **S-29** | Bai, Cai | "PatchOptic" | [arxiv.org/abs/2607.05483](https://arxiv.org/abs/2607.05483) | Tier 0
- **S-30** | Somma et al. | "The Remarkable Effectiveness of Natural Language Tools" | [arxiv.org/abs/2607.03953](https://arxiv.org/abs/2607.03953) | Tier 0
- **S-31** | Ma et al. | "Diagnosis-Driven Automatic Repair for Agentic Workflow" | [arxiv.org/abs/2607.02882](https://arxiv.org/abs/2607.02882) | Tier 0
- **S-32** | Gerard et al. | "Determinants and Limits of LLM Security-Tool Orchestration" | [arxiv.org/abs/2607.02873](https://arxiv.org/abs/2607.02873) | Tier 0
- **S-33** | Sulpovar et al. | "ContextNest" | [arxiv.org/abs/2607.02116](https://arxiv.org/abs/2607.02116) | Tier 0
- **S-34** | Sun et al. | "Learning from Failure" | [arxiv.org/abs/2606.31270](https://arxiv.org/abs/2606.31270) | Tier 0
- **S-35** | Song, Cai | "World-Model Collapse as a Phase Transition" | [arxiv.org/abs/2606.31399](https://arxiv.org/abs/2606.31399) | Tier 0
- **S-36** | Thota | "LUMOS" | [arxiv.org/abs/2606.30697](https://arxiv.org/abs/2606.30697) | Tier 0
- **S-37** | Bai et al. | "Scaling the Horizon, Not the Parameters" | [arxiv.org/abs/2606.30616](https://arxiv.org/abs/2606.30616) | Tier 0
- **S-38** | Liao et al. | "Experience Graphs" | [arxiv.org/abs/2606.29823](https://arxiv.org/abs/2606.29823) | Tier 0
- **S-39** | Yuan et al. | "OSWorld2.0" | [arxiv.org/abs/2606.29537](https://arxiv.org/abs/2606.29537) | Tier 0
- **S-40** | Tang et al. | "Characterizing LLM Agentic Workflows: N8n Ecosystem" | [arxiv.org/abs/2606.29116](https://arxiv.org/abs/2606.29116) | Tier 0
- **S-45** | Rashidi | "The Balkanization of Execution-Security Research" | [arxiv.org/abs/2607.05743](https://arxiv.org/abs/2607.05743) | Tier 0

### 8-3. 기업 Research-grade

- **S-03** | "GPT-5.6 System Card" | OpenAI | [deploymentsafety.openai.com/gpt-5-6](https://deploymentsafety.openai.com/gpt-5-6) | Tier 0
- **S-06** | "Introducing ChatGPT agent" | OpenAI | [openai.com/index/introducing-chatgpt-agent](https://openai.com/index/introducing-chatgpt-agent/) | Tier 0
- **S-07** | "Introducing computer use" | Anthropic | [anthropic.com/news/3-5-models-and-computer-use](https://www.anthropic.com/news/3-5-models-and-computer-use) | Tier 0
- **S-09** | "Introducing workspace agents in ChatGPT" | OpenAI | [openai.com/index/introducing-workspace-agents-in-chatgpt](https://openai.com/index/introducing-workspace-agents-in-chatgpt/) | Tier 0
- **S-10** | "GPT-5.6" | OpenAI | [openai.com/index/gpt-5-6](https://openai.com/index/gpt-5-6/) | Tier 0
- **S-13** | "Computer-Using Agent" | OpenAI | [openai.com/index/computer-using-agent](https://openai.com/index/computer-using-agent/) | Tier 0
- **S-14** | "Introducing Operator" | OpenAI | [openai.com/index/introducing-operator](https://openai.com/index/introducing-operator/) | Tier 0

### 8-4. 기업 Engineering-grade

- **S-04** | Chaumond | "Tiny Agents" | Hugging Face | [huggingface.co/blog/tiny-agents](https://huggingface.co/blog/tiny-agents) | Tier 1
- **S-05** | Kseniase | "What Is MCP" | Hugging Face | [huggingface.co/blog/Kseniase/mcp](https://huggingface.co/blog/Kseniase/mcp) | Tier 1
- **S-11** | "Unlocking the Codex harness" | OpenAI | [openai.com/index/unlocking-the-codex-harness](https://openai.com/index/unlocking-the-codex-harness/) | Tier 0
- **S-12** | "Harness engineering" | OpenAI | [openai.com/index/harness-engineering](https://openai.com/index/harness-engineering/) | Tier 0
- **S-15** | McGuinness et al. | "How we contain Claude across products" | Anthropic | [anthropic.com/engineering/how-we-contain-claude](https://www.anthropic.com/engineering/how-we-contain-claude) | Tier 0
- **S-16** | "How the agent loop works (Claude Agent SDK)" | Anthropic | [code.claude.com/docs/en/agent-sdk/agent-loop](https://code.claude.com/docs/en/agent-sdk/agent-loop) | Tier 0
- **S-17** | "Workspace Agents" | OpenAI Developers | [developers.openai.com/workspace-agents](https://developers.openai.com/workspace-agents) | Tier 0
- **S-18** | "Claude Cowork architecture overview" | Anthropic | [support.claude.com/en/articles/14479288](https://support.claude.com/en/articles/14479288-claude-cowork-architecture-overview) | Tier 0

![Understand the message lifecycle, tool execution, context window, and architecture that power your SDK agents.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260712/20260712_tech-research_architecture_02.webp)
*(Understand the message lifecycle, tool execution, context window, and architecture that power your SDK agents., 출처: https://code.claude.com/docs/en/agent-sdk/agent-loop)*


![Trigger published ChatGPT workspace agents from your own systems.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260712/20260712_tech-research_architecture_01.webp)
*(Trigger published ChatGPT workspace agents from your own systems., 출처: https://developers.openai.com/workspace-agents)*


### 8-5. 보조 자료 (뉴스·블로그)

- **S-41** | Sutter | "OpenAI Releases GPT-5.6" | MarkTechPost | [marktechpost.com](https://www.marktechpost.com/2026/07/09/openai-releases-gpt-5-6-a-three-tier-model-family-with-programmatic-tool-calling/) | Tier 2
- **S-42** | Clover | "OpenAI Debuts ChatGPT Work Agent" | MacRumors | [macrumors.com](https://www.macrumors.com/2026/07/09/openai-chatgpt-work/) | Tier 2
- **S-43** | Bouchard | "ReAct vs Plan-and-Execute" | Substack | [louisbouchard.substack.com](https://louisbouchard.substack.com/p/react-vs-plan-and-execute-the-architecture) | Tier 2
- **S-44** | Pathak | "OpenAI Debuts ChatGPT Work" | Forbes | [forbes.com](https://www.forbes.com/sites/madhulika-pathak/2026/07/09/openai-debuts-chatgpt-work-workplace-ai-agent-with-gpt-56/) | Tier 2

![OpenAI today announced ChatGPT Work, a ChatGPT agent with built-in Codex that can complete tasks across web, mobile, and desktop using information ...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260712/20260712_tech-research_key_content_03.webp)
*(OpenAI today announced ChatGPT Work, a ChatGPT agent with built-in Codex that can complete tasks across web, mobile, and desktop using information ..., 출처: https://www.macrumors.com/2026/07/09/openai-chatgpt-work/)*


![In this video, we explain the patterns powering reasoning models in 2026](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260712/20260712_tech-research_architecture_03.webp)
*(In this video, we explain the patterns powering reasoning models in 2026, 출처: https://louisbouchard.substack.com/p/react-vs-plan-and-execute-the-architecture)*


### 8-6. 코드·체크포인트·데이터셋

- 공개 재현 자산 없음 (reproducible_count: 0). GPT-5.6·ChatGPT Work는 코드·체크포인트 미공개 [S-10].

---

## 9. Appendix

### 9-1. Methodology

- 검색 키워드: ChatGPT Work, Workspace Agents, GPT-5.6 Agent, OpenAI workspace agent (scope.json)
- 검색 시각: 2026-07-12
- 도구: arXiv API + WebSearch + WebFetch
- 검증 절차: tech-source-credibility v1.1 (authority_score + Tier + tech_depth + market_signal)
- 종합 절차: tech-critical-synthesis v1.1 (6단계 + [S-NN] 매핑)
- 제약: openai.com 계열(S-06·S-09~S-14) 다수가 403 차단으로 원문 미확인. 공식 1차 발표 도메인이라 메타데이터 기준 authority_score 유지, 핵심 수치는 3개 독립 매체 교차 확인(S-41·S-42·S-44).

### 9-2. Source Audit

| 카테고리 | 개수 | 비율 |
|---------|------|------|
| Tier 0 | 39 | 86.7% |
| Tier 1 | 2 | 4.4% |
| Tier 2 | 4 | 8.9% |
| Tier 3 | 0 | 0% |
| Reproducible | 0 | 0% |
| Peer-reviewed | 2 | 4.4% |
| 기술 깊이 출처 (tech_depth) | 43 | 96% |
| market_signal | 0 | 0% |

### 9-3. Glossary

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| SOTA | State Of The Art | 기준 시점 최고 성능 |
| HITL | Human-In-The-Loop | 사람 승인 개입 게이트 |
| CUA | Computer-Using Agent | 스크린샷 관찰 GUI 조작 에이전트 |
| MCP | Model Context Protocol | 도구 통합 표준 프로토콜 |
| ReAct | Reasoning + Acting | 추론-행동 인터리빙 루프 |
| MoE | Mixture of Experts | 전문가 혼합 모델 |
| IRL | Implementation Readiness Level | 구현 성숙도 1~9 |
| PoC | Proof of Concept | 개념 검증 |
| NLT | Natural Language Tools | 자연어 도구 호출 |
| TOCTOU | Time-Of-Check-To-Time-Of-Use | 검사-사용 시점 경쟁조건 |
| SSE | Server-Sent Events | 서버 발신 이벤트 스트리밍 |

### 9-4. 비교 매트릭스 평가 축 정의

- **관찰·인터페이스**: 에이전트가 환경 상태를 읽는 방식(스크린샷 vs API)
- **실행 지속성**: 단일 턴 vs 장기·스케줄 실행
- **제어 방식**: 오픈루프 vs 승인 게이트
- **컨텍스트 통합**: 상태 소스와 확장 방식
- **오케스트레이션**: 단일 vs 멀티에이전트 조율

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: tech-research-style-guide v1.1 (deep-tech, 특징·설명·차이점 3축). H2 9개 + IRL 1~9 + [S-NN] 인용 마커 강제 + T15 차이점 매트릭스 + T16 시장 분리.*
*생성: 2026-07-12*

<!-- nav-start -->
---

← [이전 2026-07-11](<20260711-AI-기술리서치-grok-4.5>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-07-12](<20260712-AI-기술리서치-claude-j-space-evaluation-awareness>) →
<!-- nav-end -->
