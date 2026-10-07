# Loop Engineering — 에이전트가 완료까지 스스로 도는 자동 피드백 루프 설계

*📅 2026-06-09 · 🔖 loop-engineering, agent-loop, feedback-loop, agentic-coding, harness-engineering, spec-driven*

---

## 1. Executive Summary — 초점이 코드에서 루프 설계로 넘어갔다

**Loop Engineering은 에이전트를 프롬프트하는 사람을 시스템으로 대체한다.** 2026년 코딩 에이전트 분야의 화두는 "무엇을 짜느냐"가 아니라 "어떤 루프가 그것을 완료까지 돌리느냐"로 옮겨갔고, recursive goal을 정의하면 perceive·act·evaluate를 반복하는 자동 파이프라인이 그 일을 대신한다 [S-01][S-04].

**상황**: agent loop(perceive→reason→act→observe)는 OpenAI·Anthropic·Google·Microsoft·Meta가 동일 코어로 수렴한 자율 시스템의 표준 아키텍처다 [S-04][S-03][S-15].
**판단**: 경쟁력의 무게중심이 output(코드)에서 process(루프·검증·종료 조건 설계)로 이동했고, 인간 역할은 산출물 검사(in the loop)에서 harness 유지(on the loop)로 바뀐다 [S-01][S-02].
**액션**: 테스트·린트·CI·관측 신호를 루프에 연결해 에이전트가 스스로 검증하게 만들고, 종료 조건과 비용 circuit breaker를 먼저 설계하라 [S-08][S-06].
**신뢰도**: 중간 — 1차 출처 7개(Tier 0), peer-reviewed 0개·preprint 4개(arXiv), 재현 가능 자산 공개 7개. 메커니즘 자체의 표준 정량 벤치마크는 부재(프록시 지표로 보완).

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| SWE-bench Verified 리더 pass rate | 72.0% | 50% 첫 돌파(2025 초) 대비 +22pp | 7 | 2026-04, [S-11] |
| 코딩 에이전트 vs 인간 격차 | 약 18pp | 인간 ~90% 기준 | 6 | 2026-04, [S-11] |
| Honk LLM judge veto율 | 약 25% | 수천 세션 기준 | 5 | 2025-12, [S-07] |
| veto 후 에이전트 course-correct율 | 약 50% | 동일 기준 | 5 | 2025-12, [S-07] |
| Spec-Kit regen-from-scratch 사이클 | 약 1/10 (한 자릿수 차수↓) | ad-hoc 프롬프팅 대비 | 6 | 2026, [S-10] |

산업 채택 신호 표(블록 2)는 시장 신호(펀딩·valuation) 출처가 0건이라 생략한다. 기술 통합 신호는 §5에서 사례 중심으로 다룬다.

### Key Insights

- **[연구]** 루프 설계 품질을 직접 측정하는 표준 벤치마크는 아직 없다. SWE-bench는 에이전트 능력의 프록시일 뿐이다 [S-11].
- **[엔지니어링]** "hallucination"의 상당 부분은 visibility problem이다. 에이전트에 테스트·로그·assertion 실패를 보이게 하면 self-correct한다 [S-08].
- **[조직]** 의사결정자는 인력을 코드 리뷰어에서 harness 설계자로 재배치하고, 토큰 예산 상한을 정책으로 못 박아야 한다 [S-02][S-06].

**Top Findings**

1. agent loop는 perceive→reason→act→observe의 반복이며, 종료는 모델이 아니라 주변 소프트웨어가 정한다 [S-04][S-05].
2. feedback loop의 핵심은 환경에서 ground truth(테스트·실행 결과)를 받아 재시도하게 만드는 것이다 [S-03][S-08].
3. always-on long-running 에이전트는 상태를 디스크에 외부화해야 동작한다. 모델은 세션 간 망각한다 [S-06][S-01].
4. 프로덕션에서 강한 검증 루프(verifier + LLM judge)가 예측 가능성을 만든다 [S-07].
5. 토큰 폭주·comprehension debt가 일급 리스크이며, 종료 조건과 circuit breaker가 선결 과제다 [S-01][S-06].

**왜 진짜 중요한가**는 §1에서 위 Key Insights 블록이 대신한다. 다음 §2는 이 개념이 어디서 왔고 무엇이 가능하게 만들었는지 정의한다.

---

## 2. Background & Context — prompt에서 process로의 진화가 Loop Engineering을 낳았다

이 섹션은 "Loop Engineering이 정확히 무엇이고 왜 지금 등장했는가"에 답한다.

### 2-1. 정의 — recursive goal을 정의하면 에이전트가 완료까지 도는 시스템

**Loop Engineering은 프롬프트가 아니라 루프를 설계하는 일이다.**

Loop Engineering은 "에이전트를 프롬프트하는 사람을 대체해, 그 일을 하는 시스템을 설계하는 것"으로 정의된다 [S-01]. 여기서 loop은 recursive goal, 즉 목적을 정의하면 AI가 완료까지 반복하는 단위다 [S-01]. 핵심 전환은 초점이 산출물(코드)에서 과정(루프·스펙·검증 구조)으로 이동했다는 점이다 [S-01].

NIST 스타일로 범위를 명세하면 다음과 같다. Loop Engineering의 대상은 (a) 작업을 발견·위임하는 자동화, (b) 산출을 검증하는 구조, (c) 다음 단계를 스스로 결정하는 제어 흐름이다 [S-01]. 단발 프롬프트나 단일 도구 호출은 이 범위에 들지 않는다.

agent loop (perceive→reason→act→observe, 에이전트가 환경을 인지하고 추론·행동·관찰을 반복하는 코어)는 chatbot과 다르다 [S-04][S-05]. chatbot은 perceive·decide 두 단계만 수행하고 한 번의 추론으로 멈춘다 [S-05]. 에이전트 루프는 1턴에 없던 정보를 후속 턴에서 읽어, 어떤 단일 도구도 반환하지 않는 정보를 합성한다 [S-05].

### 2-2. 등장 배경 — feedback loop 없는 에이전트는 코드를 못 짠다는 인식

**누구도 feedback 없이 소프트웨어를 만들지 못한다.**

엔지니어는 첫 시도에 동작하는 코드를 쓰지 않는다. 실수하고 실행해 그 피드백으로 self-correct한다 [S-08]. 에이전트도 같은 제약을 받지만, 다수의 도구가 실행 결과·테스트·로그를 에이전트에 보여주지 않아 self-correct하지 못했다 [S-08]. owainlewis는 이 실패를 "hallucination"이 아니라 visibility problem으로 재정의한다 [S-08].

진화 경로는 분명하다. prompt engineering(개별 턴 최적화)에서 context engineering(단일 세션 정보 페이로드 최적화)을 거쳐 [S-09], Loop Engineering(스케줄·검증·외부 상태가 결합된 자동 루프)으로 넘어간다 [S-01]. context engineering은 1400편 이상 논문을 종합한 정식 분야로 자리잡았고, 모델이 복잡한 컨텍스트 이해엔 능하나 정교한 long-form 생성엔 약하다는 비대칭을 드러냈다 [S-09]. Loop Engineering은 이 비대칭을 단발 생성이 아니라 반복 검증으로 우회한다 [S-01][S-08].

**왜 진짜 중요한가**: 이 진화는 단순한 용어 추가가 아니다. 경쟁력의 단위가 "좋은 프롬프트"에서 "좋은 루프"로 바뀌었다는 뜻이며, 잘 설계된 루프는 약한 단발 생성을 반복 검증으로 보정한다 [S-08][S-09]. 다음 §3은 그 루프가 내부에서 어떻게 동작하는지 분해한다.

---

## 3. Technical Deep Dive [정성-기반] — 루프의 종료는 모델이 아니라 소프트웨어가 정한다

이 섹션은 "agent loop과 feedback loop이 어떤 구성요소로 이루어지고 어떻게 동작하는가"에 답한다. 주제가 오케스트레이션·툴링이라 메커니즘에 표준 정량 벤치마크가 없어 제목에 [정성-기반]을 표기하며, 정량 면제는 수치 면제이지 깊이 면제가 아니다.

### 3-1. 핵심 메커니즘 — perceive·act·observe가 ground truth로 닫힌다

**ground truth 없는 루프는 추측을 반복할 뿐이다.**

특징(구성요소 분해). agent loop은 4~5개 단계로 구성된다 [S-04][S-05]. perceive는 그 턴에 모델이 볼 전체 입력(목표·시스템 프롬프트·도구 목록·메모리·이전 행동/관찰 이력)을 모은다 [S-05]. reason/decide는 한 번의 추론으로 다음 행동(도구 호출 또는 최종 답)을 산출한다 [S-05]. plan은 복잡한 목표를 하위 작업으로 분해한다(Oracle 5단계) [S-04]. act는 시스템이 도구를 실행한다 — 모델은 실행을 요청만 하고 직접 돌리지 않는데, 이는 의도된 설계다 [S-05]. observe는 행동 결과를 컨텍스트에 덧붙여 다음 perceive가 보게 한다 [S-05].

설명(동작·데이터 흐름). 피드백은 observation을 통해 작동한다 [S-05]. act가 오류(잘못된 인자·타임아웃·예상 못한 반환)를 내면, observation에 그 오류가 담기고 다음 decide가 그것에 반응한다 [S-05]. Anthropic은 실행 중 각 단계에서 환경으로부터 ground truth(도구 호출 결과·코드 실행)를 확보하는 것이 진행 평가에 결정적이라 명시한다 [S-03]. OpenAI Agents SDK도 동일하게, 응답에 function call이 있으면 결과를 모델에 재투입하고, 없으면 루프를 빠져나간다 [S-15].

종료 메커니즘은 셋이다 [S-05]. (1) 모델이 도구 호출 대신 최종 답을 낸다. (2) hard stop — step 한계·cost 한계·repeat 감지·time budget 소진·비가역 행동의 인간 승인 요구. (3) 복구 불가 오류. 핵심 원칙은 "스스로 멈출 때를 아는 것은 모델의 일이 아니며, 주변 소프트웨어가 루프를 경계 짓는다"이다 [S-05]. Anthropic도 max iterations 같은 stopping condition으로 통제를 유지하라 권고한다 [S-03].

```
recursive goal (목적 정의)
       │
       ▼
┌──────────── AGENT LOOP ────────────────┐
│                                        │
│  ┌────────┐   context+history          │
│  │ PERCEIVE│◄───────────────┐          │
│  └───┬────┘                 │          │
│      ▼                      │          │
│  ┌────────┐  tool call /    │          │
│  │ REASON │  final answer   │          │
│  └───┬────┘                 │          │
│      ▼                      │          │
│  ┌────────┐                 │          │
│  │  ACT   │ (system runs)   │          │
│  └───┬────┘                 │          │
│      ▼                      │          │
│  ┌────────┐  ground truth   │          │
│  │ OBSERVE│  (test/CI/log) ─┘          │
│  └───┬────┘                            │
│      │                                 │
│      ▼  stopping check                 │
│  [final answer? / step·cost·time 한계? │
│   / repeat? / unrecoverable error?]    │
└──────┬─────────────────────────────────┘
       │ yes → exit
       ▼
   Output / human inbox
```

feedback loop 설계의 실천은 visibility를 닫는 것이다 [S-08]. CLAUDE.md 같은 프로젝트 루트 파일에 "테스트를 내게 시키지 말고 네가 직접 돌려라. 실패하면 출력을 읽고 고쳐 재실행하라"를 명시하면, 피드백 폐쇄 책임이 인간에서 에이전트로 넘어간다 [S-08]. manual loop(Agent→Human→Terminal→복붙→Agent)에서 인간이 가장 느린 부품이며, closed loop(Agent↔Terminal)이 이 오버헤드를 제거한다 [S-08].

함의:
- **[연구]** 종료 조건 설계의 best practice를 정량 평가한 공개 연구는 제한적이다. stopping criteria 최적화는 다음 논문의 과제다 [S-05][S-06].
- **[엔지니어링]** 에이전트에 도구 실행·결과 읽기 권한을 주되 실행 자체는 시스템이 담당하게 분리한다. 검증은 셸 스크립트로 빼고 on-demand 커맨드로 트리거한다 [S-05][S-08].
- **[조직]** "동작한다"의 정의를 명시적으로 코드화하는 책임을 팀 표준으로 둔다 [S-08].

### 3-2. 분류 체계 — humans in / out / on the loop, why loop와 how loop

**on-the-loop만이 에이전트 throughput에 맞춰 확장된다.**

Fowler 사이트의 분류는 인간 위치를 셋으로 나눈다 [S-02]. humans in the loop는 개발자가 안쪽 루프에서 코드를 생성 즉시 검사·교정한다 — 에이전트가 인간 검사보다 빨리 코드를 만들어 병목이 된다 [S-02]. humans out of the loop(vibe coding)는 인간이 결과만 정의하고 에이전트가 구현한다 — 과한 프로세스를 피하지만 코드 청결도가 떨어지면 에이전트도 느려진다 [S-02]. humans on the loop는 산출물 대신 harness 자체를 설계한다 [S-02].

루프는 두 종류로 중첩된다 [S-02]. why loop는 아이디어와 동작하는 소프트웨어를 반복하는, 인간이 진짜 신경 쓰는 바깥 루프다 [S-02]. how loop는 코드·테스트·도구·인프라 같은 중간 산출물을 만드는 안쪽 루프이며, 여러 단계의 내부 루프를 품는다 [S-02]. harness는 how loop 안 여러 레벨을 제어하는 specifications·quality checks·workflow guidance의 집합으로 정의된다 [S-02].

### 3-3. 구현 고려사항 — 5개 building block과 디스크 외부 상태

**모델은 세션 간 망각하므로 메모리는 컨텍스트가 아니라 디스크에 있어야 한다.**

Loop Engineering의 구현은 5개 building block으로 정리된다 [S-01].

| 구성요소 | 역할 | 구현 예 (라이선스/도구) | 출처 |
|----------|------|------------------------|------|
| Automations | 스케줄 발견·triage 작업 자동 실행 | Codex Automations 탭, Claude Code `/loop`·cron·GitHub Actions | [S-01] |
| Worktrees | 병렬 에이전트 격리(파일 충돌 방지) | git worktree(격리 브랜치) | [S-01] |
| Skills | 재사용 프로젝트 지식 | `SKILL.md`, `$name` 호출 | [S-01] |
| Plugins/Connectors | 외부 도구 연결 | MCP(Model Context Protocol) 표준 | [S-01] |
| Sub-agents | 작성/검증 분리 | `.codex/agents` TOML, `.claude/agents` — 코드 작성자가 자기 채점 못하게 | [S-01] |

상태·메모리는 디스크에 외부화한다. 모델은 실행 간 모든 것을 잊으므로 메모리는 컨텍스트가 아니라 디스크(AGENTS.md·progress 파일·Linear 보드)에 있어야 한다 [S-01]. always-on long-running 에이전트(여러 세션·샌드박스에 걸쳐 며칠~몇 주 전진)는 이 외부 상태 없이는 동작하지 않는다 [S-06]. Ralph loop은 task 목록(prd.json)·progress 파일·ruleset을 디스크에 두고 에이전트는 망각 상태로 둔다 [S-06].

비용 고려는 선결 과제다. 24시간 frontier 모델 실행은 상당한 비용을 발생시키며, budget과 circuit breaker가 주간 API 예산을 몇 시간에 태우는 것을 막는다 [S-06]. 명시적 done 조건을 실행 전에 정의하는 것이 long run의 최고 레버리지다 [S-06].

**왜 진짜 중요한가**: 루프의 동작 원리(ground truth 폐쇄)와 구현(외부 상태·종료 조건)을 분리해 보면, Loop Engineering의 난이도가 모델이 아니라 harness에 있음이 드러난다 [S-02][S-06]. 다음 §4는 이 설계 품질을 어떤 프록시 지표로 평가하는지, 그리고 인접 접근과 무엇이 다른지 비교한다.

---

## 4. Benchmarks & Evaluation — 루프 설계 자체의 표준 벤치마크는 아직 없다

이 섹션은 "Loop Engineering의 효과를 무엇으로 측정하고, 대안 접근과 어떻게 다른가"에 답한다.

### 4-1. 평가 셋·프록시 지표 — SWE-bench는 능력의 프록시일 뿐

**SWE-bench Verified 72.0%, 인간은 여전히 약 90%다.**

루프 설계 품질을 직접 재는 표준 벤치마크는 없으므로 프록시 지표로 본다.

| 지표 | 값 | 기준 시점 | 측정 대상 | 출처 |
|------|-----|----------|----------|------|
| SWE-bench Verified 리더 pass rate | 72.0% | 2026-04 | 실제 GitHub 이슈 수정(iterative feedback·testing) | [S-11] |
| 상위 4개 시스템 | 60% 이상 | 2026-04 | 동일 | [S-11] |
| 첫 50% 돌파 시점 | 2025 초 | — | 동일 | [S-11] |
| 인간 엔지니어 기준 | 약 90% | — | 동일 task, 합리적 시간 | [S-11] |
| Honk LLM judge veto율 | 약 25% | 2025-12 | 수천 background 세션 | [S-07] |
| veto 후 course-correct율 | 약 50% | 2025-12 | 동일 | [S-07] |
| Spec-Kit regen 사이클 | 약 1/10 | 2026 | ad-hoc 프롬프팅 대비 | [S-10] |

SWE-bench Verified는 500개 human-reviewed task로 에이전트가 실제 오픈소스 이슈를 고치는지를 iterative feedback과 testing으로 측정한다 [S-11]. 미포화 상태이며, 이 격차 자체가 feedback loop 설계 여지가 남았음을 시사한다 [S-11].

### 4-2. 비교 매트릭스 — 수동 프롬프트부터 Loop Engineering까지

**Loop Engineering은 검증·스케줄·외부 상태를 한꺼번에 더한 접근이다.**

scope.comparison_targets의 5개 기술 접근을 핵심 축 5개로 비교한다.

| 접근 | 인간 개입(누가 루프를 닫나) | 검증 내장 | 상태 지속 | 자율 시간 범위 | 비용 통제 난이도 | 출처 |
|------|------|------|------|------|------|------|
| 수동 프롬프트 (humans in the loop) | 인간이 매 턴 검사·교정 | 없음(인간이 검사) | 세션 내 | 단발 대화 | 낮음(인간이 멈춤) | [S-02][S-08] |
| 단발 에이전트 호출 (single-shot) | 인간이 결과 검사 | 없음(perceive·decide만) | 없음 | 1턴 추론 | 낮음 | [S-05] |
| Context Engineering | 인간이 세션 컨텍스트 설계 | 부분(컨텍스트 품질) | 단일 세션 컨텍스트 | 세션 단위 | 중간(컨텍스트 비용) | [S-09][S-01] |
| Spec-Driven Development | 인간이 spec 작성, 에이전트가 spec로 검증 | spec를 source of truth로 grounding | executable spec(디스크) | 기능 단위 | 중간 | [S-10] |
| Loop Engineering | 인간이 harness 설계(on the loop) | 강함(테스트·CI·LLM judge) | 디스크 외부 상태(AGENTS.md) | 며칠~몇 주 | 높음(circuit breaker 필수) | [S-01][S-02][S-06][S-07] |

왜 다른가. 핵심 트레이드오프의 기술적 원인은 둘이다. 첫째, 자율 시간 범위가 길어질수록 모델의 세션 간 망각이 누적되어 상태를 디스크로 외부화해야 한다 — Loop Engineering이 AGENTS.md·prd.json을 두는 이유다 [S-01][S-06]. 둘째, 인간이 매 산출을 검사하지 않게 되면 검증을 기계(테스트·CI·LLM judge)로 옮겨야 하고, 그 대가로 비용 통제 난이도가 올라가 circuit breaker가 필수가 된다 [S-07][S-06]. Context Engineering은 단일 세션 컨텍스트를 최적화할 뿐 스케줄·외부 상태를 더하지 않으며, Spec-Driven Development는 검증 기준(spec)을 제공하지만 always-on 실행 제어는 Loop Engineering의 몫이다 [S-09][S-10].

선택 기준. 단발·저위험 작업은 수동 프롬프트나 single-shot으로 충분하다 [S-05]. 의도 drift를 막아야 하는 기능 개발은 Spec-Driven Development로 grounding한다 [S-10]. 며칠짜리 백그라운드 유지보수·대규모 마이그레이션은 Loop Engineering(검증 루프 + 외부 상태 + 종료 조건)이 적합하다 [S-06][S-07].

### 4-3. 재현성 평가 — 다수가 공개 코드·표준 위에 선다

**MCP와 git worktree 같은 공개 표준이 재현성의 기반이다.**

재현 가능 자산은 7개로 확인된다. Spec-Kit은 오픈소스 토킷이고 [S-10], context engineering 서베이는 공개 리포지토리를 동반하며 [S-09], building block은 MCP·git worktree 같은 공개 표준 위에 선다 [S-01]. OpenAI Agents SDK 개선 루프는 공개 쿡북으로 재현 절차를 제공한다 [S-15]. 다만 Honk[S-07]·long-running 사례[S-06]는 내부 시스템이라 코드 비공개다.

**왜 진짜 중요한가**: 비교 매트릭스가 보여주듯 Loop Engineering의 강점(긴 자율 시간·강한 검증)은 비용 통제라는 비용을 동반한다 [S-06][S-07]. 다음 §5는 이 접근이 학계·산업에서 실제로 어디까지 채택됐는지 본다.

---

## 5. Adoption — 학계와 산업

이 섹션은 "Loop Engineering이 실제로 어디까지, 어떻게 쓰이는가"에 답한다.

### 5-1. 학계·기술 채택 — agentic SE가 정식 연구 주제로

**agentic software engineering이 토대·로드맵을 갖춘 분야가 됐다.**

학계는 agentic software engineering의 토대와 연구 로드맵을 정식화했고 [S-12], 자기개선 에이전트(harness를 스스로 수정·진화)가 코딩 벤치마크를 향상시키는 사례가 보고됐다 [S-16]. 런타임 분기·selective re-execution으로 retry 비용을 줄이는 연구도 등장했다 [S-14]. context engineering 서베이는 1400편 이상을 종합해 RAG·메모리·도구통합·멀티에이전트로 분류했다 [S-09].

### 5-2. 산업 채택 — 프로덕션 background 에이전트 사례

**Spotify Honk는 수천 컴포넌트를 background 에이전트로 유지보수한다.**

산업 통합 사례는 기술 중심으로 셋이 확인된다. Spotify Honk는 수천 컴포넌트의 대규모 유지보수를 background 에이전트로 자동화하며, 독립 verifier(pom.xml 감지 시 Maven verifier 자동 트리거)와 LLM judge를 결합한다 [S-07]. OpenAI는 내부적으로 일일 이슈 triage·CI 실패 요약·commit 브리핑·버그 헌팅에 자동화를 쓴다 [S-01]. GitHub Spec-Kit은 Copilot·Claude Code·Gemini CLI 같은 에이전트를 spec로 grounding하는 오픈소스 토킷으로 확산됐다 [S-10].

자율 실행 범위도 늘었다. 며칠에 걸친 장시간 실행으로 11,000줄 규모 앱을 만든 자율 코딩 사례, 30시간 이상 자율 코딩 테스트가 보고됐다 [S-06].

### 5-3. 성숙도 진단 — 과열기, IRL 6~7

**Loop Engineering은 과열기에 진입했고 프로덕션 사례는 늘지만 표준은 미정이다.**

성숙도는 과열기(Peak)로 본다. 개념이 빠르게 대중화되고 다수 도구가 SDD 변형을 출시했으나 [S-10], 루프 설계의 표준·평가는 아직 정립되지 않았다 [S-05]. IRL 종합은 6~7이다 — building block이 표준 라이브러리·프레임워크(MCP·Agents SDK)에 통합됐고(IRL 7) [S-15][S-01], 다중 프로덕션 사례와 운영 문서가 있으나(IRL 6) [S-07], 산업 표준 default(IRL 8)에는 이르지 않았다.

**왜 진짜 중요한가**: 채택은 빠르지만 표준 부재가 따라붙는다. 프로덕션 사례가 늘수록 "어떤 루프가 좋은 루프인가"를 측정할 공통 기준의 부재가 더 크게 드러난다 [S-05][S-07]. 다음 §6은 이 한계를 정면으로 다룬다.

---

## 6. Limitations & Open Problems — 정량 평가 표준 부재가 1순위 미해결 문제다

이 섹션은 "Loop Engineering이 아직 풀지 못한 문제는 무엇인가"에 답한다.

### 6-1. 명시된 한계 — 검증은 여전히 수동이고 자기개선은 자주 빗나간다

**가장 위험한 실패는 CI를 통과하지만 기능적으로 틀린 코드다.**

저자들이 직접 기술한 한계는 다음과 같다. 검증은 여전히 수동이며 인간 코드 리뷰가 필수다 [S-01]. comprehension debt — 빨리 출하할수록 코드 존재와 엔지니어 이해 사이 간극이 벌어진다 [S-01]. cognitive surrender — 편안한 자동화가 위험한 수동성을 부른다 [S-01]. 프로덕션에서 가장 심각한 실패는 CI를 통과하지만 기능적으로 틀린 PR로, 신뢰를 침식한다 [S-07]. 그래서 LLM judge가 약 1/4 세션을 veto하지만 에이전트는 절반만 course-correct한다 [S-07].

### 6-2. 미해결 문제 — 루프 설계 품질의 표준 측정이 없다

**정량 평가 표준 부재가 미해결 1순위다.**

미해결 1순위는 정량 평가 표준 부재다 [정성-기반 escape]. SWE-bench는 에이전트 능력의 프록시일 뿐 루프 설계 품질을 직접 측정하지 않는다 [S-11]. 종료 조건 설계의 best practice를 정량 평가한 공개 연구도 제한적이다 [S-05][S-06]. runaway loop 비용의 구체 분포·실측 데이터는 정성 기술에 그쳐 공개 수치가 부족하다 — 이 부분은 Insufficient evidence로 둔다 [S-06]. 모델은 task 완료를 잘못 선언하고 9턴 전 고친 버그를 재도입하는데, 이를 자동 감지할 신뢰 방법도 미정이다 [S-06].

### 6-3. 위험·운영 이슈 — NIST 4축

**무한 루프와 토큰 폭주가 운영 리스크의 핵심이다.**

NIST 위험 4축으로 정리한다. 정확성 — 모델이 long-form 생성에서 약하고 잘못된 완료를 선언한다 [S-09][S-06]. 견고성 — CI를 통과하나 기능적으로 틀린 산출이 발생한다 [S-07]. 설명가능성 — 긴 자율 실행의 실패 진단이 어려워 모니터링 방법론이 별도 연구 주제다 [S-12]. 운영 — 토큰 폭주·무한 루프가 일급 리스크이며 budget·circuit breaker·명시적 done 조건이 필수다 [S-01][S-06].

**왜 진짜 중요한가**: 이 한계들은 Loop Engineering을 포기할 이유가 아니라 설계 우선순위를 정하는 지도다. 표준 부재와 검증 신뢰도 한계는 종료 조건·검증 게이트 설계가 왜 모델 선택보다 중요한지 설명한다 [S-05][S-07]. 다음 §7은 12~24개월 전망으로 이어진다.

---

## 7. Outlook — 검증 자동화가 다음 12~24개월의 분기점이다

이 섹션은 "Loop Engineering이 어디로 가고, 무엇을 추적해야 하는가"에 답한다.

### 7-1. Three Horizons

| Horizon | 기간 | 전망 |
|---------|------|------|
| H1 (단기) | ~6개월 | 검증 루프(테스트·CI·LLM judge)가 background 에이전트의 기본 구성으로 정착 [S-07][S-08] |
| H2 (중기) | 1~2년 | spec-driven + loop engineering 결합이 기능 단위 표준 워크플로우로 확산 [S-10] |
| H3 (장기) | 3~5년 | 에이전트가 harness 자체를 개선하는 agentic flywheel이 부분 자동화 [S-02][S-16] |

### 7-2. 예측 — 시점·임계값·기각 조건

- 2027-Q2까지 SWE-bench Verified 리더가 80%를 넘는다(가능성 높음, >60%). 기각 조건: 2027-Q2 시점 리더가 75% 미만이면 틀린 것 [S-11].
- 2027년 내 주요 코딩 에이전트 도구 다수가 종료 조건·비용 circuit breaker를 기본 내장한다(가능성 높음). 기각 조건: 주요 도구 절반 이상이 명시적 stopping config를 제공하지 않으면 틀린 것 [S-03][S-06].
- 루프 설계 품질의 표준 벤치마크가 2027년 내 등장할지는 시나리오(<60%)다. 현재 표준화 신호가 약하다 [S-05][S-11].

### 7-3. Watchlist — 다음 분기 추적 지표

- LLM judge veto율과 course-correct율의 프로덕션 공개 수치 추이 [S-07].
- 종료 조건·circuit breaker가 표준 라이브러리(Agents SDK 등)에 기본 통합되는지 [S-15].
- 루프 설계 품질을 직접 재는 벤치마크의 등장 여부 [S-11].

### 7-4. 도입 경로 3단계

PoC — 단일 작업에 closed loop(테스트 자동 실행 + CLAUDE.md 검증 지시)를 붙여 self-correct를 확인한다 [S-08]. 준비 — 외부 상태(AGENTS.md)·종료 조건·토큰 budget을 표준화하고 sub-agent로 작성/검증을 분리한다 [S-01][S-06]. 확장 — background 자동화에 독립 verifier와 LLM judge를 결합하고 모니터링을 붙여 다중 작업으로 확장한다 [S-07][S-12].

**왜 진짜 중요한가**: 전망의 공통 분모는 검증 자동화다. 모델 능력이 올라가도 루프를 닫는 검증·종료 설계가 따라오지 않으면 비용과 신뢰 문제가 그대로 남는다 [S-07][S-06].

---

## 8. References

### 8-1. Peer-reviewed (학회·저널)

- 해당 없음 (본 주제는 2024~2026 신생 분야로, 확인된 출처는 preprint·기업 자료에 집중).

### 8-2. Preprint (arXiv)

- [S-09] Lingrui Mei et al., A Survey of Context Engineering for Large Language Models, arXiv:2507.13334 (2025). https://arxiv.org/abs/2507.13334
- [S-12] Agentic Software Engineering: Foundational Pillars and a Research Roadmap, arXiv:2509.06216 (2025). https://arxiv.org/abs/2509.06216
- [S-14] Shubhi Asthana, Bing Zhang, Runtime-Structured Task Decomposition for Agentic Coding Systems, arXiv:2605.15425 (2026). https://arxiv.org/abs/2605.15425
- [S-16] Jenny Zhang et al., Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents, arXiv:2505.22954 (2025). https://arxiv.org/abs/2505.22954

### 8-3. 기업 Research-grade

- [S-03] Erik Schluntz, Barry Zhang (Anthropic), Building Effective Agents (2024-12). https://www.anthropic.com/research/building-effective-agents
- [S-15] OpenAI Cookbook, Build an Agent Improvement Loop with Traces, Evals, and Codex (2026). https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop

### 8-4. 기업 Engineering-grade

- [S-04] Oracle Developers, What Is the AI Agent Loop? (2026). https://blogs.oracle.com/developers/what-is-the-ai-agent-loop-the-core-architecture-behind-autonomous-ai-systems
- [S-07] Spotify Engineering, Background Coding Agents: Predictable Results Through Strong Feedback Loops (Honk, Part 3) (2025-12). https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3
- [S-10] GitHub Blog, Spec-driven development with AI: Spec-Kit (2026). https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/

### 8-5. 보조 자료 (블로그·뉴스레터)

- [S-01] Addy Osmani, Loop Engineering (2026). https://addyosmani.com/blog/loop-engineering/
- [S-02] Birgitta Boeckeler-Morris (martinfowler.com), Humans and Agents in Software Engineering Loops (2026). https://martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html
- [S-05] Building Agentic AI, The Agent Loop, Explained: Perceive, Decide, Act, Observe (2026). https://buildingagenticai.com/blog/agent-loop-explained/
- [S-06] O'Reilly Radar + Addy Osmani, Long-Running Agents (2026). https://oreillyradar.substack.com/p/long-running-agents
- [S-08] Owain Lewis, The 10x Skill for AI Engineers in 2026: Agent Feedback Loops (2026). https://newsletter.owainlewis.com/p/the-10x-skill-for-ai-engineers-in
- [S-11] Awesome Agents, SWE-Bench Coding Agent Leaderboard 2026 (2026-04). https://awesomeagents.ai/leaderboards/swe-bench-coding-agent-leaderboard/
- [S-13] Addy Osmani, Self-Improving Coding Agents (2026). https://addyosmani.com/blog/self-improving-agents/

### 8-6. 코드·체크포인트·데이터셋 링크

- Spec-Kit (오픈소스): https://github.com/github/spec-kit [S-10]
- Awesome Context Engineering: https://github.com/Meirtz/Awesome-Context-Engineering [S-09]
- OpenAI Agents SDK 개선 루프 쿡북: https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop [S-15]

---

## 9. Appendix

### 9-1. Methodology

키워드: loop engineering · agent loop · agent feedback loop · long-running agents · harness engineering(primary), context engineering · spec-driven development · evaluator-optimizer(adjacent). 시점: 2024~2026. 소스: 기업 research/engineering 블로그 + arXiv preprint + 공식 쿡북. 시장 신호 어휘(펀딩·M&A·valuation)는 수집·작성 전 구간에서 제외했다. 수집 16건 검증 16건.

### 9-2. Source Audit

| Tier | 수 | 비율 |
|------|-----|------|
| Tier 0 (1차) | 7 | 43.75% |
| Tier 1 (준1차) | 2 | 12.5% |
| Tier 2 (2차) | 6 | 37.5% |
| Tier 3 (보조) | 1 | 6.25% |

Tier 0 절대 수 7개·비율 43.75%로 ≥40% 및 ≥5 게이트 충족. Tier 3 6.25%로 ≤10% 충족. tech_depth 출처 100%·market_signal 0%로 기술 깊이 게이트 충족. bias_flags: single_author 5건(개인 블로그), vendor_pitch 3건(Anthropic·OpenAI·GitHub 자사 도구), selection_bias 1건(리더보드). peer-reviewed 0건은 분야 신생성에 따른 구조적 공백으로, preprint 4건과 기업 1차 자료로 보완했다. 메커니즘 표준 정량 벤치마크 부재로 §3에 [정성-기반] 적용.

### 9-3. Glossary

- agent loop: 에이전트가 perceive·reason·act·observe를 반복하는 코어 사이클.
- recursive goal: 목적을 정의하면 완료까지 반복되는 루프 단위.
- harness: how loop 안 여러 레벨을 제어하는 specifications·quality checks·workflow guidance의 집합.
- ground truth: 환경(테스트·코드 실행·도구 결과)에서 얻는 실측 신호.
- stopping condition: 루프를 멈추는 규칙(max iterations·cost·time·repeat·최종 답).
- circuit breaker: 비용·시간 폭주를 차단하는 안전장치.
- IRL (Implementation Readiness Level): 도입 성숙도 1~9 라벨.
- MCP (Model Context Protocol, 에이전트-외부도구 연결 표준).
- SDD (Spec-Driven Development, executable spec를 source of truth로 두는 개발 방식).
- LLM judge: 산출물(diff·prompt)을 평가해 통과/veto하는 LLM 검증 계층.

<!-- nav-start -->
---

← [이전 2026-06-08](<20260608-AI-기술리서치-microsoft-scout-mxc>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-10](<20260610-AI-기술리서치-claude-fable-5>) →
<!-- nav-end -->
