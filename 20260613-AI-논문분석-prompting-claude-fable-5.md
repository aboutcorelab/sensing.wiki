# Claude Fable 5 프롬프팅 — 모델이 똑똑해질수록 프롬프트는 줄여라

*📅 2026-06-13 · 🔖 Claude, Fable5, 프롬프트엔지니어링, 에이전트, LLM, Anthropic*

---

## Executive Summary

Claude Fable 5에서는 프롬프트를 더 쓰는 것이 아니라 덜 쓰는 것이 정답이다.

- 상황: Anthropic이 2026년 6월 9일 최상위 모델 Claude Fable 5(및 안전 분류기를 뺀 Mythos 5)를 공개했고, 같은 날 "Prompting Claude Fable 5" 공식 가이드를 함께 냈다. 이 가이드는 능력 향상 자체보다 "기존 프롬프트·스캐폴딩을 어떻게 바꿔야 하는가"에 초점을 맞춘다.
- 판단: Fable 5의 핵심 변화는 장기 자율 실행(hours~days), 강한 지시 따르기, 능동적 서브에이전트 위임이다. 이전 모델용으로 촘촘하게 짠 프롬프트는 오히려 품질을 떨어뜨린다.
- 액션: 마이그레이션 시 (1) 타임아웃·비동기 하니스 재설계 (2) 과지시(over-prompting) 제거 (3) reasoning 노출 지시 삭제 세 가지를 먼저 점검한다.
- 신뢰도: 높음 — 1차 출처 3건 모두 Anthropic 공식 문서(Tier 0). 단, 성능 주장은 자사 내부 테스트 기준이라 외부 재현 데이터는 아직 없다.

### Key Metrics

| 지표 | Claude Fable 5 | 이전(Claude Opus 4.8) 대비 Δ |
|------|----------------|------------------------------|
| 컨텍스트 윈도우 | 1M 토큰 (기본) | 동급 유지 |
| 최대 출력 | 요청당 128k 토큰 | 동급 유지 |
| 가격(입력/출력) | $10 / $50 (백만 토큰당) | 최상위 모델 기준 |
| thinking 모드 | adaptive 단일 (extended thinking budget 미지원) | 단순화 |
| effort 단계 | low·medium·high·xhigh·max (기본 high) | 저effort도 이전 xhigh 상회 주장 |
| 장기 자율 실행 | 수 시간~수일 연속 | 큰 폭 향상 |
| 버그 탐지 recall | 코드 리뷰·디버깅 | "noticeably higher" |
| 비전 정확도 | 밀집 기술 이미지·스크린샷 | 더 적은 토큰으로 더 정확 |
| 서브에이전트 위임 | 병렬 디스패치·장기 유지 | "significantly more dependable" |

> 수치 출처: Introducing Claude Fable 5 and Claude Mythos 5 (모델 ID `claude-fable-5`). Δ는 가이드가 명시한 정성적 개선 방향이며, 동일 벤치마크상의 수치 차이는 공식 문서에 제시되지 않았다.

### Top Takeaways

1. 능력이 올라간 만큼 "어떤 지시·도구·가드레일이 아직 필요한가"를 다시 점검할 때다. 과거의 안전장치가 지금은 족쇄일 수 있다.
2. Fable 5는 기본적으로 한 턴이 길다. 동기식으로 응답을 기다리는 하니스는 비동기·예약 점검 구조로 바꿔야 한다.
3. 모델에게 reasoning을 응답에 그대로 재현하라고 시키면 `reasoning_extraction` 거부 분류기가 작동해 Opus 4.8로의 폴백이 늘어난다.

## 핵심 내용

이 문서는 학술 논문이 아니라 Anthropic이 발행한 1차 기술 가이드다. 따라서 "논문 분석" 7요소를 가이드 구조에 맞춰 재해석한다. 연구 배경은 모델 세대 교체이고, 방법론은 17종 프롬프트 패턴이며, 실험 결과는 Anthropic 내부 테스트 주장이다. 이 절은 그중 실무에 직접 영향을 주는 변화를 묶어 다룬다.

### 한 턴이 길어진다 — 동기 하니스를 버려라

Fable 5는 어려운 작업에서 개별 요청 하나가 높은 effort 기준으로 수 분간 돌고, 자율 실행은 수 시간까지 늘어난다. 컨텍스트 수집·구현·자가 검증을 한 호흡에 처리하기 때문이다. 가이드는 "마이그레이션 전에 클라이언트 타임아웃·스트리밍·진행 표시를 먼저 조정하고, 응답을 차단(blocking)하며 기다리는 대신 예약 작업처럼 비동기로 점검하도록 하니스를 재구성하라"고 못 박는다. 이것이 팀이 Fable 5에 적응할 때 부딪히는 가장 큰 변화로 꼽힌다.

작업이 모호할 때 모델이 과도하게 계획만 세우는 것을 막으려면 다음 지시가 권장된다.

```text
When you have enough information to act, act. Do not re-derive facts already established
in the conversation, re-litigate a decision the user has already made, or narrate
options you will not pursue in user-facing messages.
```

도입 즉시성: 즉시. 이 변화는 모델 교체와 동시에 인프라(타임아웃·큐)를 건드려야 하므로 코드 수정보다 운영 설계가 먼저다.

왜 진짜 중요한가: 모델이 똑똑해진 만큼 "기다리는 방식"이 병목이 된다. 동기 호출 그대로 두면 능력은 올랐는데 타임아웃으로 끊기는 역설이 생긴다.

### effort가 비용·지능의 주 조절기다

Fable 5에서 effort는 지능·지연·비용의 트레이드오프를 조절하는 1차 손잡이다. 가이드는 대부분 작업에 high를 기본으로, 능력이 가장 중요한 작업에 xhigh를, 루틴 작업에 medium·low를 권한다. 핵심 주장은 "Fable 5의 낮은 effort도 이전 모델의 xhigh를 자주 능가한다"는 것이다. 작업이 끝나긴 하는데 필요 이상으로 오래 걸리거나 더 인터랙티브한 작업 흐름을 원하면 effort를 낮추라고 안내한다.

```
effort 단계별 권장 용도
low    ███░░░░░░░  루틴·빠른 반복
medium █████░░░░░  일반 작업
high   ████████░░  기본값(대부분)
xhigh  █████████░  능력 민감 워크로드
max    ██████████  최상위 난도
```

높은 effort는 정교한 검증·추론을 끌어내지만, 루틴 작업에서는 요청하지 않은 정리·리팩터링을 덧붙이는 부작용이 있다. 이를 막는 명시 지시가 함께 제시된다("A bug fix doesn't need surrounding cleanup").

함의 세 갈래 — [조직] 비용은 모델 선택이 아니라 effort 설정에서 갈린다. [산업] "더 비싼 모델 = 더 똑똑"의 단순 등식이 effort라는 연속 변수로 분해된다. [패러다임] 단일 모델 안에서 지능을 무단계로 조절하는 방식이 표준이 된다.

### 강한 지시 따르기 — 패턴을 일일이 나열하지 마라

Fable 5는 지시 따르기가 충분히 좋아져서, 행동마다 이름을 붙여 열거하는 대신 짧은 지시 하나로 대부분을 조향할 수 있다. 예컨대 장황함을 줄이려고 "옵션 나열 금지, 근본 원인 장황 설명 금지, 다음 줄 설명 주석 금지"를 일일이 적는 대신, 다음 한 문단이 같은 효과를 낸다.

```text
Lead with the outcome. Your first sentence after finishing should answer "what happened"
or "what did you find"... Being readable and being concise are different things, and
readability matters more.
```

장기 워크플로의 체크포인트도 마찬가지다. 모든 경우를 열거할 필요 없이 "정말 사용자가 필요한 순간(비가역·파괴적 행동, 실제 범위 변경, 사용자만 줄 수 있는 입력)에만 멈추라"는 한 지시로 충분하다.

왜 진짜 중요한가: 프롬프트 엔지니어링의 방향이 뒤집혔다. 과거엔 모델의 빈틈을 규칙으로 메웠다면, 이제는 과한 규칙이 오히려 성능을 깎는다. "프롬프트를 줄이는 것"이 튜닝이 된다.

### 진행 보고의 거짓을 없애라 — 도구 결과에 근거하라

장기 자율 실행에서 가장 위험한 실패는 "허위 진행 보고"다. 가이드는 진행을 보고하기 전 각 주장을 이번 세션의 실제 도구 결과와 대조하라고 지시하면, 이런 거짓 보고를 유도하도록 설계된 과제에서도 거의 사라졌다고 밝힌다.

```text
Before reporting progress, audit each claim against a tool result from this session.
Only report work you can point to evidence for; if something is not yet verified, say so
explicitly.
```

이와 짝을 이루는 패턴이 "경계 명시(State the boundaries)"다. Fable 5는 가끔 요청하지 않은 행동(이메일 초안 작성, 방어적 git 백업 브랜치 생성)을 한다. 사용자가 문제를 설명하거나 질문하거나 생각을 정리하는 중이면 산출물은 "수정"이 아니라 "평가"이며, 요청 전까지 고치지 말라고 명시한다.

신뢰도: 높음. 다만 "거의 제거"라는 표현은 Anthropic 내부 테스트 기준이며 정량 수치는 비공개다.

### 서브에이전트·메모리·send-to-user — 장기 에이전트 3종 세트

Fable 5는 병렬 서브에이전트를 이전보다 적극적으로 디스패치한다. 가이드는 위임을 자주 쓰되 언제가 적절한지 명시하고, 오케스트레이터-서브에이전트 사이를 차단형 대기 대신 비동기 통신으로 두라고 권한다. 컨텍스트를 유지하는 장수명 서브에이전트는 캐시 읽기로 시간·비용을 아낀다.

메모리 시스템도 강조된다. 이전 실행의 교훈을 기록·참조할 수 있을 때 Fable 5가 특히 잘한다. 마크다운 파일 하나면 충분하다.

```text
Store one lesson per file with a one-line summary at the top. Record corrections and
confirmed approaches alike, including why they mattered. Don't save what the repo or
chat history already records; update an existing note rather than creating a duplicate.
```

마지막으로 비동기 장기 에이전트에는 `send_to_user` 도구가 권장된다. 턴을 끝내지 않고도 사용자가 정확히 봐야 할 메시지(부분 산출물, 중간 진행 수치, 사용자 질문에 대한 직접 답)를 그대로 전달한다. 도구 입력은 요약되지 않으므로 내용이 손실 없이 도착한다. 단, 정의만으로는 거의 호출하지 않으므로 시스템 프롬프트에 유도 문구를 함께 넣어야 한다.

함의 세 갈래 — [조직] 메모리·서브에이전트·전달 도구를 갖춘 팀이 장기 자율 작업의 비용 곡선을 먼저 꺾는다. [산업] 단일 프롬프트가 아니라 "에이전트 하니스 설계"가 경쟁력으로 이동한다. [패러다임] LLM 활용이 1회성 질의응답에서 다세션 상태 관리로 넘어간다.

## 인사이트

### [조직] 프롬프트 부채를 청산할 시점이다

Fable 5 가이드의 스캐폴딩 권고 중 가장 실무적인 한 줄은 "이전 모델용 스킬은 Fable 5에 과하게 처방적이라 품질을 떨어뜨릴 수 있다"다. 조직이 수년간 쌓은 프롬프트·스킬·가드레일은 자산인 동시에 부채다. 모델 교체는 그 부채를 상환할 자연스러운 분기점이다. "CRITICAL: You MUST..." 같은 강한 명령은 이제 과트리거를 부르므로 평범한 어조로 낮추는 것이 권장된다.

### [산업] 거부·폴백·과금이 통합 설계 항목이 됐다

Fable 5에는 공격적 사이버보안, 생명과학, reasoning 추출을 겨냥한 안전 분류기가 내장돼 특정 요청을 거부한다. 거부는 HTTP 200 정상 응답으로 `stop_reason: "refusal"`을 반환하고, 어느 분류기가 막았는지도 보고한다. 거부된 요청은 보통 다른 Claude 모델(예: Opus 4.8)로 폴백해 처리할 수 있고, 서버사이드·클라이언트사이드·수동 세 가지 재시도 경로가 있다. 출력 생성 전 거부된 요청은 과금되지 않으며, 폴백 시 prompt-cache 비용은 환급된다. 안전 분류기가 없는 Mythos 5는 Project Glasswing 한정 제공이다.

> 핵심: 거부 처리·폴백·과금은 이제 "예외 처리"가 아니라 통합 시 반드시 설계해야 하는 1급 항목이다.

### [패러다임] 이 가이드는 곧 이 환경의 설계도다

흥미로운 메타 관찰: Fable 5 가이드가 권장하는 프롬프트 다수가 Claude Code 같은 실제 에이전트 하니스의 시스템 프롬프트에 이미 그대로 들어가 있다. "When you have enough information to act, act", "Report outcomes faithfully: if tests fail, say so", 비가역 행동 전 확인, 한 파일당 한 교훈의 메모리 규칙이 대표적이다. 다시 말해 이 문서는 추상적 권고가 아니라 차세대 에이전트 제품이 실제로 채택한 설계 패턴의 공개판이다.

> Founder Quote
>
> "The teams seeing the best outcomes apply Claude Fable 5 to their hardest unsolved problems; testing it only on simpler workloads tends to undersell its capability range." — Anthropic, Prompting Claude Fable 5

이 문장의 함의는 분명하다. 새 모델을 기존 쉬운 작업에 끼워 넣어 검증하면 능력 범위를 과소평가한다. 평가 자체를 난도 상단에서 시작해야 한다.

## 향후 전망

### Three Horizons

- Now(즉시): 마이그레이션 전 타임아웃·비동기 하니스 점검, 과지시 제거, reasoning 노출 지시 삭제. 거부·폴백 처리 코드 추가.
- Next(3~6개월): effort 단계별 비용·품질 프로파일을 작업 유형별로 측정해 기본값을 재설정. 메모리·서브에이전트·send-to-user를 장기 에이전트에 표준 탑재.
- Later(1년+): 다세션 상태 관리와 fresh-context 검증 서브에이전트를 전제로 한 워크플로 재설계. 프롬프트보다 하니스 아키텍처가 핵심 역량이 되는 전환.

### 리스크와 대응

- 리스크: 성능 주장이 전부 Anthropic 자체 테스트 기준 → 대응: 자사 작업 셋으로 effort별 A/B를 직접 측정해 검증.
- 리스크: 안전 분류기 오탐(benign 보안·생명과학 작업도 거부) → 대응: 폴백 경로를 사전 구성하고 거부율을 모니터링.
- 리스크: 한 턴이 길어 비용·지연 예측이 어려움 → 대응: task budgets(beta), effort 하향, max_tokens 상한으로 비용 가드.

### Action Tiers

- 긴급: 동기 블로킹 하니스를 쓰는 통합은 타임아웃·폴백을 즉시 보강한다.
- 중요: 이전 모델용 강한 명령형 프롬프트·스킬을 감사해 과지시를 덜어낸다.
- 모니터링: Mythos 5(Glasswing)·task budgets·context editing 등 베타 기능의 GA 전환을 추적한다.

### CTA

Fable 5로 옮길 계획이라면 코드 한 줄 바꾸기 전에 "지금 쓰는 프롬프트 중 모델이 똑똑해져서 더는 필요 없는 것"을 먼저 골라낸다. 마이그레이션의 절반은 추가가 아니라 삭제다.

### 예측과 회고(Calibration)

- 예측: 2026년 하반기 안에 "프롬프트를 줄였더니 품질이 올랐다"는 마이그레이션 사례 보고가 다수 등장한다. 기각 조건 — 6개월 내 그런 사례가 공개 채널에 거의 보이지 않으면 본 판단은 과장이었다.
- 회고 포인트: 분기 말에 effort 기본값을 high로 둔 결정이 비용 대비 옳았는지, medium 상향이 더 나았는지 재점검한다.

---

## 부록 — 용어 풀이(Glossary)

- effort: 지능·지연·비용을 조절하는 Fable 5의 주 파라미터(low·medium·high·xhigh·max).
- adaptive thinking: 모델이 사고량을 동적으로 결정하는 유일한 thinking 모드. extended thinking budget(`budget_tokens`)은 미지원.
- reasoning_extraction: 모델에게 내부 추론을 응답에 재현하라고 시킬 때 작동하는 거부 분류기 범주.
- stop_reason: "refusal": 안전 분류기가 요청을 거부했을 때의 정상(HTTP 200) 응답 신호.
- fallback / fallback credit: 거부 시 다른 Claude 모델로 재시도하는 경로와, 그때 prompt-cache 비용을 환급하는 크레딧.
- send_to_user: 턴을 끝내지 않고 사용자에게 메시지를 그대로 전달하는 클라이언트사이드 도구.
- Project Glasswing: 안전 분류기 없는 Mythos 5를 승인 고객에게 한정 제공하는 프로그램.

## 출처

- Prompting Claude Fable 5 — https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5
- Introducing Claude Fable 5 and Claude Mythos 5 — https://platform.claude.com/docs/en/about-claude/models/introducing-claude-fable-5-and-claude-mythos-5
- Prompting best practices (all current Claude models) — https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices

<!-- nav-start -->
---

← [이전 2026-05-22](<20260522-AI-논문분석-agentic-ai-frameworks-memory-systems>) · [논문 분석 아카이브](아카이브-논문분석) · [다음 2026-06-17](<20260617-AI-논문분석-small-language-models-future-agentic-ai>) →
<!-- nav-end -->
