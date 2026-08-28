# Claude Managed Agents 멀티채널 메신저 연동 아키텍처 — 실행은 플랫폼이, 채널은 앱이 소유한다

> 작성일: 2026-08-28 | 작성: AI 리서치팀

---

## 1. Executive Summary — 어댑터 한 파일이 멀티채널 경계를 결정한다

**에이전트 실행과 채널 연결이 완전히 분리됐다.** Anthropic 공식 quickstart는 Vercel Chat SDK(Software Development Kit)가 채널을, Claude Managed Agents가 턴 루프와 세션을 맡는 참조 구현이다 [S-01]. 이 설계에서 첫 토큰 도달 시간(TTFT, Time-To-First-Token)은 p50 약 60%, p95 90% 이상 줄었다 [S-04].

**상황**: Managed Agents는 2026-04-08 공개 베타, Chat SDK 연동은 2026-08-28 공식화됐다 [S-03][S-15].
**판단**: 멀티채널 봇의 난이도가 모델이 아니라 어댑터 계층과 세션 소유권 설계로 옮겨갔다 [S-16][S-17].
**액션**: quickstart를 포크해 `src/bot.ts`만 교체하는 채널 확장 검증을 먼저 돌린다 [S-01].
**신뢰도**: 중간 — 1차 출처 21개, peer-reviewed 0개, 재현 코드 10개. 벤더 문서 비중이 높다.

### 기술 성숙도 지표

| 지표 | 수치 | Δ (기준 대비) | IRL | 출처 |
|---|---|---|---|---|
| TTFT p50 / p95 | -60% / -90% 이상 | 분리 설계 전 | 5 | 2026-04-08 [S-04] |
| 문서 명시 어댑터 채널 | 5~7개(문서 나열)~30개+(changelog) | n/a | 6 | 2026-03~08 [S-01][S-16][S-17][S-15] |
| 하네스 변경 개선폭 | +20~35pp | 기본 하네스 대비 | 3 | [S-26] |

### Top Findings

- **실행은 플랫폼에, 채널은 앱에 남는다**: 턴 루프·세션은 Anthropic이, 어댑터·런타임은 호출 측이 소유한다 [S-05][S-14][S-15].
- **어댑터 한 계층이 채널 차이를 흡수한다**: `@chat-adapter/*`로 여러 채널을 한 코드베이스로 다룬다 [S-16][S-17].
- **세션 저장이 컴플라이언스 비용이 된다**: 상태 저장형이라 ZDR·HIPAA BAA에서 빠진다 [S-05].
- **정량 평가 표준이 없다**: 세션 영속성·핸드오프 지연 측정 자료가 없다.

### Key Insights

- **[연구]** 통합 아키텍처를 교차 비교할 공개 평가 프로토콜이 비어 있다.
- **[엔지니어링]** 채널 확장 비용이 코드 복제에서 어댑터 모듈 교체로 내려갔다.
- **[조직]** 실행 위치 선택이 곧 규제 대응 선택이라 샌드박스 배치를 설계 단계에서 정해야 한다.

---

## 2. Background & Context — 두 제품이 5개월 간격으로 맞물렸다

**멀티채널 봇의 병목은 모델이 아니라 배선이었다.**

### 2-1. 세 층위로 정의해야 범위가 잡힌다

1차 분석 대상은 `anthropics/claude-quickstarts`의 `managed-agents/chat-sdk`다 [S-01]. Managed Agents는 Agent·Environment(샌드박스)·Session(이벤트 로그)·Events(SSE, Server-Sent Events)로, Chat SDK는 Chat·Adapters(웹훅 파싱·API 호출)·State(스레드 구독·분산 잠금)로 정의된다 [S-05][S-17].

### 2-2. 시간선이 통합 시점을 설명한다

| 시점 | 사건 | 출처 |
|---|---|---|
| 2025-12 | Bot Framework SDK 문서 갱신 + 지원 종료 고지 | [S-19] |
| 2026-03~04 | Chat SDK 어댑터 공개 → Managed Agents 베타 + brain/hands 분리 | [S-16][S-03][S-04] |
| 2026-05~08 | Cloudflare 자체 호스팅 튜토리얼 → Chat SDK 통합 공식화 | [S-14][S-15] |

어댑터 계층 자체는 새 발명이 아니다. Bot Framework도 추론을 맡는 Bot 클래스와 스키마를 번역하는 Adapter 클래스를 분리했다. Bot 클래스가 하던 추론까지 플랫폼 하네스로 넘어간 점이 다르다 [S-03][S-05][S-19].

**왜 진짜 중요한가**
채널 확장 비용과 에이전트 운영 비용은 한 덩어리였다. 두 제품이 각자 경계를 정의하면서 둘이 갈렸고 [S-05][S-17], "어떤 채널을 지원할까"와 "어디서 돌릴까"가 독립 결정이 됐다.

---

## 3. Technical Deep Dive [정성-기반] — 경계선은 bot.ts와 턴 루프 사이에 그어진다

표준 정량 프로토콜이 없어 구성요소 분해와 동작 흐름으로 다룬다.

**턴 루프가 앱을 떠나면 앱은 어댑터만 남는다.**

### 3-1. 참조 구현은 채널·API 코어·턴 루프를 파일 단위로 갈랐다

**특징 (구성요소 분해)**. `src/`의 모듈은 경계 하나씩만 맡는다 — `bot.ts`(채널 어댑터 + `getUser` 인증), `app.ts`(Hono 코어), `managed-agents.ts`(턴 루프), `sessions.ts`, `activity.ts`, `card.tsx`(JSX 렌더링) [S-01]. 인증 경계가 어댑터와 같은 파일이라 채널별 식별이 코어로 흘러들지 않고, `bot.ts` 수정만으로 채널을 옮긴다 [S-01].

**설명 (동작 흐름)**. 어댑터가 웹훅을 정규화하고, 턴 루프가 세션을 조회한 뒤 도구를 실행하며, 결과 토큰이 SSE로 역스트리밍된다 [S-01][S-05][S-15].

```
[채널] Slack·Teams·Discord·Telegram·WhatsApp·Web → 웹훅
[호출 측 앱] bot.ts 어댑터+인증 · app.ts 코어 · card.tsx · activity.ts
   ↓ managed-agents.ts 턴 루프 호출
[플랫폼] Agent 가드레일 · Session 이벤트 로그 · Events SSE
   ↓ execute(name, input)
[Environment] 관리 클라우드 또는 자체 호스팅 · Bash · MCP
```
출처: [S-01][S-05][S-06][S-16]

플랫폼 인터페이스는 네 원소다 — `execute(name, input)`, `getSession(id)`, `emitEvent(id, event)`, `wake(sessionId)` [S-04]. 이벤트 로그를 컨텍스트 윈도우 밖에 두는 설계가 핵심이다. 로그가 분리되므로 하네스가 죽어도 상태를 되살린다 [S-04][S-05]. 파일 트리와 턴 시퀀스는 §9-5에 있다.

**함의 (So what)**
- **[엔지니어링]** 대화 저장용 데이터베이스를 앱에서 뺄 수 있다 [S-15].
- **[연구]** 로그가 커질 때의 요약·절단 방식이 없다 — Insufficient evidence [S-04].
- **[조직]** 데이터가 플랫폼으로 옮겨가므로 보존 정책을 먼저 정해야 한다 [S-05].

### 3-2. 다섯 접근은 "실행 소유권" 한 축으로 정렬된다

실행 로직 위치를 축으로 다섯 갈래가 나뉜다 — 개별 봇(호출 측 중복) [S-19], 어댑터 레이어(단일 코드베이스) [S-16][S-17], 자체 호스팅 루프 [S-02], 호스티드 실행(플랫폼 하네스) [S-03][S-05], 규칙·플로우(자체 스택) [S-18][S-20][S-21]. 분류 표는 §9-8이며, 이 축이 §4-2 매트릭스의 기반이다.

Chat SDK는 스키마 번역 위에 `onNewMention()` 라우팅과 JSX(JavaScript XML)의 채널 네이티브 렌더링을 더했다 [S-01][S-17]. 철학이 상반된 3개 오픈 하네스도 5가지 요소로 수렴했고 [S-27], 기업 적용에서는 인가 로직을 하네스 밖으로 빼는 안이 나왔다 [S-13].

> **Lance Martin · Gabe Cemaj · Michael Cohen (Anthropic Engineering)** · 2026-04-08 · [출처](https://www.anthropic.com/engineering/managed-agents)
>
> "Decoupling the brain from the hands"
>
> *브레인(모델과 하네스)과 핸즈(샌드박스와 도구)를 분리한다*
>
> 컨텍스트: 실패가 전체로 전파되지 않게 실행 경계를 나눈 원칙이다 [S-04].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260828/20260828_tech-research_key_content_03.webp" alt="Anthropic is an AI safety and research company that's working to build reliable, interpretable, and steerable AI systems." />
<figcaption><em>Anthropic is an AI safety and research company that's working to build reliable, interpretable, and steerable AI systems., 출처: https://www.anthropic.com/engineering/managed-agents</em></figcaption>
</figure>


<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260828/20260828_tech-research_key_content_02.webp" alt="Anthropic is an AI safety and research company that's working to build reliable, interpretable, and steerable AI systems." />
<figcaption><em>Anthropic is an AI safety and research company that's working to build reliable, interpretable, and steerable AI systems., 출처: https://www.anthropic.com/engineering/managed-agents</em></figcaption>
</figure>


<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260828/20260828_tech-research_key_content_01.webp" alt="Anthropic logo" />
<figcaption><em>Anthropic logo, 출처: https://www.anthropic.com/engineering/managed-agents</em></figcaption>
</figure>


### 3-3. 구현 요구는 호스티드와 자체 호스팅에서 갈린다

호스티드 경로는 베타 헤더로 접근하고 세션을 서버 측 로그에 두지만 상태 저장형이라 ZDR·HIPAA BAA에서 빠진다 [S-05][S-06]. 자체 호스팅은 Environment Worker와 MicroVM(유료 플랜)이 필요한 대신 데이터가 조직 경계에 남고, 세션은 JSONL과 스토어 어댑터로 저장한다 [S-02][S-04][S-06][S-14].

자체 호스팅에서도 오케스트레이션은 Anthropic이 유지하고 도구 실행만 내려온다. Worker가 작업 큐를 폴링(Always-on 또는 Webhook-triggered)해 스킬을 받고 결과를 반환한다 [S-06][S-14]. 동시 세션 수는 호스트 메모리가 정하며, 경로 비교 표와 공식은 §9-7에 있다 [S-02].

**함의 (So what)**
- **[엔지니어링]** `query()`마다 서브프로세스를 띄우므로 확장 단위가 컨테이너가 아니라 메모리다 [S-02].
- **[조직]** 규제 요건이 있으면 자체 호스팅 샌드박스가 유일한 경로다 [S-05][S-06].

### 3-4. 채널 수 주장은 5~7개·15개+·30개+ 세 갈래로 갈린다

Position A는 문서가 나열하는 어댑터를 Slack·Teams·Google Chat·Discord·Telegram에 GitHub·Linear를 더해 5~7개로 센다 [S-16][S-17]. Position B는 quickstart 저장소 README 자신이 쓴 수치로 "one type-safe handler, 15+ adapters"라고 명시한다 [S-01]. Position C는 Vercel changelog가 웹훅 연결 범위를 상한으로 잡아 30개 이상이라 쓴다 [S-15]. 세 수치 모두 같은 제품(Chat SDK)을 가리키며, 차이는 사양이 아니라 문서 작성 시점(2026-03 vs 2026-08)과 산정 기준(공식 소개 나열 vs 전체 어댑터 카탈로그 vs 웹훅 상한)이다.

**왜 진짜 중요한가**
핵심 자산은 모델이 아니라 경계선의 위치다. 인증·정규화는 어댑터 파일에, 상태는 플랫폼 로그에, 부수효과는 샌드박스에 고정된다 [S-01][S-04][S-06]. 그래서 채널 추가가 복제가 아니라 모듈 교체다. 다만 채널 수 같은 사양조차 출처마다(공식 저장소 포함) 다르므로 판단은 문서 목록으로 한다 [S-01][S-15][S-17].

---

## 4. Benchmarks & Evaluation [정성-기반] — 플랫폼 표준은 없고 하네스 측정만 있다

**표준 벤치마크가 없다는 사실 자체가 첫 번째 결과다.**

### 4-1. 측정 가능한 것은 통합 아키텍처가 아니라 하네스 설계다

통합 아키텍처를 겨냥한 공개 평가 셋은 없다. 아래는 하네스 설계 변경 효과이며 플랫폼 비교 근거가 아니다.

| 대상 하네스·기법 | 평가 셋 | 메트릭 | 점수 | 비교 기준 | 출처 |
|---|---|---|---|---|---|
| FAEA (무수정 Agent SDK) | LIBERO / ManiSkill3 / MetaWorld | 성공률 | 84.9 / 85.7 / 96.0% | 데모 없음 | [S-07] |
| HarnessLens | 3 하네스 · 4 벤치마크 | 성능 개선 | +7.6~13.6% | 기본 하네스 | [S-09] |
| Recuris | tau-bench (Opus 5) | 성공률 | 87.9% (+15.6점) | 메모리 미적용 | [S-10] |
| StarHarness | ITBench SRE 외 2 | 성능 개선 | +20~35pp | 기본 하네스 | [S-26] |
| ClawSentry | SkillInject | 공격 성공률 | 39.55%→2.61% | 방어 미적용 | [S-12] |

```
하네스 설계 변경이 만든 성능 개선폭 (기본 하네스 대비)
StarHarness  ▓▓▓▓▓▓▓▓▓▓  +20~35pp    [S-26]
Recuris      ▓▓▓▓▓▓▓░░░  +15.6점     [S-10]
HarnessLens  ▓▓▓▓░░░░░░  +7.6~13.6%  [S-09]
```

모델 가중치를 고정한 채 하네스 구조만 바꿔도 두 자릿수 개선이 나온다 [S-09][S-10][S-26]. 하네스가 성능 변수라면 하네스 위임은 그 변수를 벤더에게 넘기는 결정이다 [S-03][S-05].

### 4-2. 다섯 접근은 실행 소유권·상태 위치·격리 경계에서 갈린다

| 접근 | 구현 복잡도 | 운영 부담 | 세션·상태 | 보안·격리 |
|---|---|---|---|---|
| **채널별 개별 봇** | 채널 수 비례 코드 중복 [S-19] | 채널별 배포·모니터링 [S-19] | 채널마다 저장소 구현 [S-19] | 직접 설계 — 근거 없음 |
| **어댑터 레이어 (Chat SDK)** | 단일 코드베이스 [S-16] | 별도 DB 불필요 [S-15] | State가 구독·분산 잠금 [S-17] | 자료 없음 |
| **자체 호스팅 (Agent SDK)** | `query()`마다 서브프로세스 [S-02] | 메모리 공식으로 용량 산정 | SessionStore S3·Redis·Postgres | `settingSources` 직접 구성 [S-02] |
| **호스티드 (Managed Agents)** | 작업·가드레일만 정의 [S-03] | TTFT p50 60% 감소, `wake()` [S-04] | 로그가 컨텍스트 밖 서버 측 | 클라우드/자체 선택 [S-05][S-06] |
| **규칙·플로우 프레임워크** | Studio 또는 ADK [S-18][S-20] | tracker·브로커 운영 [S-21] | Activity·Turn 관리 [S-19] | 자체 통제 — 근거 없음 |

*근거 없음 = Insufficient evidence. 다섯 번째 축 이관 리스크는 개별 봇이 가장 크고 [S-16], 어댑터는 세션이 플랫폼에 묶이며 [S-01][S-15], 자체 호스팅은 코드가 자산이다 [S-02][S-05][S-19].*

**왜 다른가**: 갈림길은 실행 로직의 위치다. 개별 봇과 규칙 프레임워크는 실행과 상태를 호출 측이 전부 소유하고 [S-19][S-21], Managed Agents는 실행·세션·샌드박스를 플랫폼으로 옮겨 어댑터와 UI만 남긴다 [S-03][S-04][S-05]. 자체 호스팅은 중간이다 [S-02]. 두 번째 축은 상태의 위치로, 플랫폼에 두면 DB가 사라지지만 보존 정책 선택지도 사라진다 [S-05][S-15].

**선택 기준**: 다채널 UI면 어댑터 레이어 [S-16][S-17], 실행을 조직 경계 안에 둬야 하면 자체 호스팅 [S-02][S-06][S-14], 정형 로직 강제면 규칙·플로우 [S-20], 주입 차단이면 Plan-then-Execute다 [S-23].

### 4-3. 재현 가능한 자산은 10건, 벤더 문서는 재현 불가다

재현 자산 10건은 preprint 7건 [S-07]~[S-13], 참조 구현 2건 [S-01][S-02], 파트너 템플릿 1건 [S-14]이다. 벤더 문서 8건은 재현 불가다 [S-03]~[S-06][S-15]~[S-17].

**왜 진짜 중요한가**
하네스 설계가 두 자릿수 성능 차이를 만든다는 것은 독립 연구가 확인했다 [S-09][S-10][S-26]. 그런데 지연 감소·세션 복구 같은 핵심 주장은 벤더 문서뿐이라 플랫폼 선택을 비교할 지표가 없다 [S-04][S-15]. 비교는 수치가 아니라 구조 축으로 한다.

---

## 5. Adoption — 학계와 산업 (최소화)

검증 29건 중 시장 신호는 0건이라 기술 통합 사례만 다룬다.

**채택 신호는 논문 쪽이 제품 쪽보다 두껍다.**

### 5-1. 학계는 SDK를 실험 기반으로 이미 쓰고 있다

Claude Agent SDK는 연구 코드에서 무수정 재사용된다. 로봇 조작 제어에서 세 벤치마크 84.9~96% [S-07], 소프트웨어 시각화에서 UML 구문 유효성 91.5%를 얻었다 [S-22]. 하네스를 다루는 연구도 2026년에 몰렸다 — 즉석 합성 [S-25], 환경별 진화 [S-26], 보증 서베이 [S-29], 스캐폴드·모델 공동 최적화 [S-08].

### 5-2. 산업 채택은 런타임 파트너 통합으로 나타난다

Cloudflare는 루프는 Anthropic이 돌고 런타임만 자사가 대는 구조를 튜토리얼로 명시했고 [S-14], Vercel은 changelog로 통합을 공식화했다 [S-15]. 둘 다 실행 위임 구조를 그대로 수용했다.

### 5-3. 성숙도는 태동기, IRL은 5~7 구간이다

Managed Agents는 공개 베타이고 다중 에이전트 조율은 연구 미리보기다. 성숙도 태동기, 도입 3~6개월, 중요도 중요다 [S-01][S-03][S-05][S-16].

IRL(Implementation Readiness Level)은 규칙·플로우 7 [S-18][S-19][S-21], 자체 호스팅 6 [S-02], 어댑터 레이어 6 [S-16][S-17], 호스티드 5 [S-03][S-05]다. 그래프는 §9-10에 있다.

**함의 (So what)**
- **[연구]** 하네스 진화 연구가 프로덕션 런타임과 이어지지 않았다 [S-25][S-26].
- **[엔지니어링]** 파트너 런타임이 늘면 자체 호스팅 난이도가 낮아진다 [S-14].
- **[조직]** 베타 제품에 세션 데이터를 맡기면 되돌리기 비용이 크다 [S-05].

**왜 진짜 중요한가**
채택 신호가 벤더 두 곳과 논문군에 몰려 독립 3자 검증이 없고, 표준화 전망은 근거가 얇다 [S-03][S-15][S-16]. 반대로 하네스가 성능 변수라는 연구 컨센서스는 두껍다 [S-09][S-26][S-27]. 이 비대칭이 지금 리스크의 성격을 정의한다.

---

## 6. Limitations & Open Problems — 정량 표준 부재가 첫 번째 한계다

**측정할 수 없으면 비교도 조달도 어렵다.**

### 6-1. 자료가 직접 명시한 한계

- **정량 평가 표준 부재 (1순위)**: 통합 패턴이라 표준 벤치마크가 없다 — Insufficient evidence.
- **성숙도**: 베타 헤더가 필요하고 다중 에이전트 조율은 GA(General Availability)가 아니다 [S-03][S-05].
- **컴플라이언스**: 상태 저장형이라 ZDR(Zero Data Retention)·HIPAA BAA(Business Associate Agreement)에서 빠진다 [S-05].
- **배포·확장**: 자체 호스팅은 유료 플랜이 필요하고 [S-14], 서브프로세스 모델이라 호스트 메모리가 동시 세션 상한을 정한다 [S-02].
- **레거시화**: Bot Framework SDK와 Emulator는 2025-12-31 종료됐다 [S-19].

### 6-2. 미해결 문제

- 사용자가 Slack과 WhatsApp을 오갈 때의 세션 식별·병합 방식 — Insufficient evidence.
- 이벤트 로그가 커질 때의 컨텍스트 재주입(요약·절단) 방식이 없다 [S-04].
- 채널 간 기능 격차 정량화, 비용 모델, 채널별 OAuth 스코프가 공개되지 않았다 [S-05][S-14][S-16].
- 정확성·보안·운영 신뢰성을 분리 평가하는 방법론은 서베이 단계다 [S-29].

### 6-3. 위험·안전·운영 이슈 (NIST 4축)

| 축 | 위험 | 대응 |
|---|---|---|
| 정확성 | 실패한 도구 호출이 남아 재실패를 부른다 [S-11] | 실패 콜을 생성 설명으로 대체, 역전 효과 76% 제거 [S-11] |
| 견고성 | 하네스 크래시로 진행 중 세션이 소실된다 [S-04] | 로그 분리 저장 + `wake(sessionId)` 복구 [S-04] |
| 설명가능성 | 실행이 플랫폼 측이라 판단 근거 접근이 제한된다 [S-05] | 활동 피드로 도구 호출·모델 요청 노출 [S-15] |
| 운영 | 명령 계층 방어를 우회하는 권한 격상 [S-24] | 3계층 진행형 게이트웨이, 잔존 위험 유지 [S-12] |

채널이 늘면 저권한 입력 경로가 늘어난다. RCE(Remote Code Execution)를 포함한 13개 공격 목표가 6개 하네스에서 전부 달성됐으므로 [S-24], 어댑터 확장은 보안 결정이다. 방어 체인은 §9-9에 있다 [S-05][S-06][S-12].

**왜 진짜 중요한가**
베타 헤더나 플랜 요구는 시간이 해결하지만 [S-05][S-14], 정량 표준 부재와 잔존 공격 성공률 2.61%는 방법론이 해결한다 [S-12]. 조달의 실제 제약은 후자다.

---

## 7. Outlook — 베타 해제와 어댑터 확장이 다음 분기점이다

**다음 12개월의 관전 포인트는 헤더 한 줄이다.**

### 7-1. Three Horizons 전망

| Horizon | 기간 | 전망 | 검증·기각 조건 |
|---|---|---|---|
| **H1** | ~6개월 | 베타 헤더 해제, 정식 공급 전환 (높음 >60%) [S-05] | 2027-02-28 문서 / 헤더 유지 시 기각 |
| **H2** | 1~2년 | 어댑터 채널 10개 초과 (높음 >60%) [S-16][S-17] | 2028-08-31 카운트 / 10개 미만 기각 |
| **H3** | 3~5년 | 어댑터 인터페이스가 벤더 중립 규격으로 수렴 (<60%) [S-19][S-27] | 2031-12-31 규격 존재 / 부재 시 기각 |

베타가 길어지면 자체 호스팅 샌드박스로 컴플라이언스를 먼저 충족한다 [S-06].

### 7-2. Watchlist (다음 분기 추적 기술 지표)

- 이벤트 로그의 컨텍스트 재주입 방식 문서화 [S-04]
- SkillInject 공격 성공률 2.61%의 추가 하락 [S-12]
- ZDR·BAA 제외 해제와 어댑터 채널 목록 갱신 [S-05][S-15][S-17]
- 하네스 진화 결과의 재현 코드 공개 [S-09][S-25][S-26][S-28]

### 7-3. 도입 경로 3단계

| 단계 | 액션 | 기한 | 지표 |
|---|---|---|---|
| **PoC** | quickstart 포크 후 `src/bot.ts`를 사내 채널 1종으로 교체 [S-01] | ~3개월 | 왕복 턴·복구 확인 |
| **준비** | 도구 실행을 자체 호스팅 샌드박스로 이전 [S-06][S-14] | 3~6개월 | 송신 제어, 평가 셋 20건 |
| **확장** | 채널 2~3종 추가 + 3계층 게이트웨이 [S-12][S-16] | 6개월+ | 교체 시간, 공격 통과율 |

### 7-4. 회고

첫 발행이라 회고 대상이 없다. 다음 분기부터 §7-1 검증 표를 추가한다.

---

## 8. References

> 총 29건 · Tier 0 21건(72.4%) · T1 7건 · T2 1건 · T3 0% · 재현 10건 · peer-reviewed 0건(2026년 신규 패턴). 저자·URL·점수는 §9-6, 통계는 §9-2에 있다.

| 구분 | 건수 | ID |
|---|---|---|
| 공식 저장소 (T0·재현) | 2 | S-01, S-02 |
| 기업 research-grade (T0) | 2 | S-03, S-04 |
| 기업 engineering-grade (T0~2) | 10 | S-05, S-06, S-14~S-21 |
| Preprint·재현 코드 (T0) | 7 | S-07~S-13 |
| Preprint (T0) | 8 | S-22~S-29 |

발단이 된 개인 SNS 포스트 1건은 미검증으로 제외했다(context-only).

---

## 9. Appendix

### 9-1. Methodology

- 검색 키워드: Claude Managed Agents, Vercel Chat SDK, Claude Agent SDK, Multi-channel Chat Bot Architecture (+ 동의어·인접어 20종)
- 연도 범위: 2024~2026 / 수집: arXiv API + 기업 기술 자료 + WebSearch·WebFetch
- 검증: tech-source-credibility (authority_score · Tier · reproducible · tech_depth)
- 종합: tech-critical-synthesis 6단계 (Common → Preliminary → Conflicts → Gaps → Timeline → Limitations)
- 독립성 판정: Anthropic 자체 문서 간 일치는 약 독립으로 보고 Preliminary로 격하했다
- 분량 관리: 본문(§1~§8)을 스타일 가이드 권장 상한 12,000자 안으로 맞추려고 파일 트리·시퀀스/폴링 다이어그램·분류 표·방어 체인·IRL 그래프·평가 축 정의·서지 상세를 Appendix로 이관했다. 본문 자수는 UTF-8 문자 기준(11,996자)이며, `LANG=""` 로케일의 `wc -m`은 문자가 아니라 바이트(20,7xx)를 반환하므로 검증 시 `LC_ALL=en_US.UTF-8`을 지정한다

### 9-2. Source Audit

| 카테고리 | 개수 | 비율 |
|---------|------|------|
| Tier 0 | 21 | 72.4% |
| Tier 1 | 7 | 24.1% |
| Tier 2 | 1 | 3.4% |
| Tier 3 | 0 | 0% |
| Reproducible | 10 | 34.5% |
| Peer-reviewed | 0 | 0% |
| 기술 깊이 출처 | 28 | 96.6% |
| 시장 신호 출처 | 0 | 0% |
| 이해충돌 플래그 | 0 | 0% |

```
출처 Tier 분포 (n=29)
Tier 0 (1차)   ▓▓▓▓▓▓▓░░░  21건  72.4%
Tier 1 (준1차) ▓▓░░░░░░░░   7건  24.1%
Tier 2 (2차)   ▓░░░░░░░░░   1건   3.4%
Tier 3 (보조)  ░░░░░░░░░░   0건   0.0%
```

벤더 편향 주의: 핵심 아키텍처 주장은 Anthropic 6건·Vercel 3건에 집중돼 있다. Cloudflare·Microsoft·Rasa·Botpress 자료와 arXiv 15건으로 교차 검증했으나, 성능 주장([S-04][S-15])은 독립 검증이 없다.

### 9-3. Glossary

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| SDK | Software Development Kit | 소프트웨어 개발 키트 |
| API | Application Programming Interface | 응용 프로그램 인터페이스 |
| SSE | Server-Sent Events | 서버가 클라이언트로 단방향 스트리밍하는 방식 |
| MCP | Model Context Protocol | 모델과 외부 도구를 연결하는 프로토콜 |
| TTFT | Time-To-First-Token | 첫 토큰 도달 시간 |
| IRL | Implementation Readiness Level | 구현 성숙도 1~9 |
| LLM | Large Language Model | 대규모 언어 모델 |
| JSX | JavaScript XML | 자바스크립트 안에 UI 구조를 쓰는 문법 |
| RAM | Random Access Memory | 주기억장치 |
| RCE | Remote Code Execution | 원격 코드 실행 |
| UML | Unified Modeling Language | 통합 모델링 언어 |
| ZDR | Zero Data Retention | 데이터 미보존 정책 |
| BAA | Business Associate Agreement | 의료정보 취급 사업 제휴 계약 |
| GA | General Availability | 정식 공급 |
| PoC | Proof of Concept | 개념 증명 |
| ADK | Agent Development Kit | 에이전트 개발 키트 |
| CALM | Conversational AI with Language Models | Rasa의 하이브리드 대화 아키텍처 |
| NIST | National Institute of Standards and Technology | 미국 국립표준기술연구소 |
| pp | percentage point | 퍼센트 포인트 |
| 하네스 | agent harness | 모델을 둘러싸고 도구·프롬프트·루프를 관리하는 실행 계층 |

### 9-4. 평가 축 정의 (§4-2 매트릭스)

| 축 | 정의 |
|----|------|
| 구현 복잡도 | 채널 1종을 추가할 때 새로 작성·수정해야 하는 코드 경계의 크기 |
| 운영 부담 | 배포 후 직접 소유해야 하는 인프라·저장소·용량 산정의 범위 |
| 세션·상태 관리 | 대화 상태의 저장 위치와 복구 메커니즘의 소유 주체 |
| 보안·격리 경계 | 도구 실행과 부수효과가 격리되는 경계의 위치와 구성 주체 |
| 이관 리스크 | 다른 스택으로 옮길 때 재작성해야 하는 자산의 범위 |

### 9-5. 상세 구조 다이어그램

참조 구현 디렉토리 (본문 §3-1 보충, 출처 [S-01]. GitHub API 실측 기준 — 루트 설정 파일 6종은 생략):

```
managed-agents/chat-sdk/
├── setup/
│   ├── agent-config.ts     모델·시스템 프롬프트·도구·가드레일 정의
│   ├── create-agent.ts     최초 1회 프로비저닝(에이전트+환경 생성)
│   └── update-agent.ts     기존 에이전트에 새 버전 반영
├── src/
│   ├── app.ts               Hono 기반 API 코어(4개 /api 라우트)
│   ├── main.ts               로컬 Node 호스트(페이지+API 동시 서빙)
│   ├── bot.ts                채널 어댑터 + getUser 인증 경계
│   ├── managed-agents.ts     턴 루프 호출 브리지
│   ├── sessions.ts           세션 식별·연결(Sessions API)
│   ├── activity.ts           실시간 활동 피드
│   ├── brief.ts               카드·트레이스 공통 포맷
│   └── card.tsx               JSX 카드 렌더링
└── web/                      React + useChat 채팅 페이지(esbuild 번들)
```

턴 단위 시퀀스 (본문 §3-1 보충, 출처 [S-04][S-05][S-15][S-16]):

```
사용자        어댑터(bot.ts)   턴 루프         Session/Events   샌드박스
  │ 메시지        │               │                 │             │
  ├──웹훅────────>│               │                 │             │
  │               ├─정규화·인증──>│                 │             │
  │               │               ├─세션 조회──────>│             │
  │               │               │<─이벤트 히스토리┤             │
  │               │               ├─도구 호출───────────────────>│
  │               │               │<─결과 문자열────────────────┤
  │               │<─SSE 토큰 스트림────────────────┤             │
  │<─채널 네이티브 렌더링─────────┤                 │             │
```

자체 호스팅 Environment Worker 폴링 구조 (본문 §3-3 보충, 출처 [S-06][S-14]):

```
Anthropic 플랫폼               조직 경계(VPC) 내부
┌──────────────┐              ┌────────────────────────────┐
│ 오케스트레이션│   작업 큐    │ Environment Worker         │
│  턴 루프      ├──폴링───────>│  스킬 다운로드             │
│  세션 로그    │<─결과 반환───┤  도구 실행(Bash·파일)      │
└──────────────┘              │  네트워크 송신 제어        │
                              └────────────────────────────┘
   폴링 패턴 2종: Always-on / Webhook-triggered
```

### 9-6. 출처 전체 목록 (서지 상세)

| ID | 저자·제목 | 링크 | 점수 / Tier / 재현 |
|----|----------|------|-------------------|
| S-01 | Anthropic, claude-quickstarts / managed-agents / chat-sdk | https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/chat-sdk | 0.95 / T0 / 재현 |
| S-02 | Anthropic, Hosting the Agent SDK | https://code.claude.com/docs/en/agent-sdk/hosting | 0.95 / T0 / 재현 |
| S-03 | Anthropic, Claude Managed Agents (2026-04-08) | https://claude.com/blog/claude-managed-agents | 0.85 / T0 |
| S-04 | Martin·Cemaj·Cohen, Decoupling the brain from the hands (2026-04-08) | https://www.anthropic.com/engineering/managed-agents | 0.85 / T0 |
| S-05 | Anthropic, Claude Managed Agents overview | https://platform.claude.com/docs/en/managed-agents/overview | 0.85 / T0 |
| S-06 | Anthropic, Self-hosted Sandboxes | https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes | 0.85 / T0 |
| S-07 | Tsui 외, Demonstration-Free Robotic Control (FAEA) | https://arxiv.org/abs/2601.20334v2 | 0.75 / T0 / 재현 |
| S-08 | Li 외, AgencyBench | https://arxiv.org/abs/2601.11044v4 | 0.75 / T0 / 재현 |
| S-09 | Xu 외, Verify Smarter, Evolve Further (HarnessLens) | https://arxiv.org/abs/2608.27311v1 | 0.75 / T0 / 재현 |
| S-10 | Yu 외, Recursive Experiential-Working Memory Evolution (Recuris) | https://arxiv.org/abs/2608.24876v1 | 0.75 / T0 / 재현 |
| S-11 | Gumaan, Feedback That Backfires | https://arxiv.org/abs/2608.23651v1 | 0.75 / T0 / 재현 |
| S-12 | Wang 외, ClawSentry | https://arxiv.org/abs/2608.21101v1 | 0.75 / T0 / 재현 |
| S-13 | Salapa, Applying Anthropic Primitives at Large Enterprises | https://arxiv.org/abs/2608.20622v1 | 0.75 / T0 / 재현 |
| S-14 | Cloudflare, Set up Claude Managed Agents (2026-05-19) | https://developers.cloudflare.com/sandbox/tutorials/claude-managed-agents/ | 0.75 / T2 / 재현 |
| S-15 | Sabic, Run Claude Managed Agents with Chat SDK (2026-08-28) | https://vercel.com/changelog/claude-managed-agents-with-chat-sdk | 0.70 / T1 |
| S-16 | Fein·Dodds, Chat SDK brings agents to your users (2026-03-19) | https://vercel.com/blog/chat-sdk-brings-agents-to-your-users | 0.70 / T1 |
| S-17 | Vercel, Chat SDK Documentation — Introduction | https://chat-sdk.dev/docs | 0.70 / T1 |
| S-18 | Botpress, Documentation (Studio, ADK, Integrations) | https://botpress.com/docs/ | 0.70 / T1 |
| S-19 | Microsoft, Basics of the Microsoft Bot Framework (2025-12-16) | https://learn.microsoft.com/en-us/azure/bot-service/bot-builder-basics | 0.70 / T1 |
| S-20 | Rasa, Conversational AI with Language Models (CALM) | https://rasa.com/docs/learn/concepts/calm/ | 0.70 / T1 |
| S-21 | Rasa, Rasa Pro Architecture | https://rasa.com/docs/reference/architecture/rasa-pro/ | 0.70 / T1 |
| S-22 | Văduva 외, Code2UML | https://arxiv.org/abs/2605.24453v1 | 0.65 / T0 |
| S-23 | Del Rosario 외, Architecting Resilient LLM Agents | https://arxiv.org/abs/2509.08646v1 | 0.65 / T0 |
| S-24 | He 외, When Context Gets Root | https://arxiv.org/abs/2608.27299v1 | 0.65 / T0 |
| S-25 | Zhang 외, JIT-Agent | https://arxiv.org/abs/2608.25593v1 | 0.65 / T0 |
| S-26 | Esakkiraja 외, StarHarness | https://arxiv.org/abs/2608.24804v1 | 0.65 / T0 |
| S-27 | Dai, The Empire, Long Divided, Must Unite | https://arxiv.org/abs/2608.23953v1 | 0.55 / T0 |
| S-28 | Wang, Beyond Executable Models (Pufibara) | https://arxiv.org/abs/2608.23653v1 | 0.55 / T0 |
| S-29 | Lin 외, LLMs at the Intersection of SE and Software Security | https://arxiv.org/abs/2608.21107v1 | 0.50 / T0 |

코드·체크포인트·저장소:

- https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/chat-sdk [S-01]
- https://github.com/anthropics/claude-cookbooks [S-02]
- https://github.com/robiemusketeer/faea-sim [S-07]
- https://github.com/GAIR-NLP/AgencyBench [S-08]
- https://github.com/jhxu5214/HarnessLens [S-09]
- https://github.com/Gen-Verse/Recuris [S-10]
- https://pypi.org/project/micro-cc [S-13]

### 9-7. 실행 경로 비교와 용량 산정 (본문 §3-3 보충)

| 항목 | 호스티드 | 자체 호스팅 | 출처 |
|------|---------|------------|------|
| 접근 조건 | `managed-agents-2026-04-01` 베타 헤더 | 별도 인프라 | [S-05][S-06] |
| 실행 환경 | 관리 클라우드 샌드박스 | Environment Worker + MicroVM, 유료 플랜 | [S-05][S-06][S-14] |
| 세션 저장 | 서버 측 이벤트 로그 | JSONL 트랜스크립트 + 스토어 어댑터 | [S-02][S-04] |
| 컴플라이언스 | ZDR·HIPAA BAA 제외 | 데이터가 조직 경계 내 잔류 | [S-05][S-06] |

자체 호스팅 루프의 호스트당 동시 에이전트 수는 다음 식으로 산정한다 [S-02].

```math
A_{host} = \frac{R_{host} - R_{overhead}}{R_{session}}
```

| 변수 | 정의 | 단위 |
|------|------|------|
| $A_{host}$ | 호스트당 동시 실행 에이전트 수 | 개 |
| $R_{host}$ | 호스트 전체 RAM(Random Access Memory) | GB |
| $R_{overhead}$ | 시스템 오버헤드 | GB |
| $R_{session}$ | 세션당 RAM 상한 | GB |

출처: [S-02]

### 9-8. 접근 분류 표 (본문 §3-2 보충)

| 분류 | 실행 로직 위치 | 채널 결합 | 근거 |
|------|---------------|----------|------|
| 채널별 개별 봇 | 호출 측, 채널마다 중복 | 고유 스키마 직접 처리 | [S-19] |
| 통합 어댑터 레이어 | 호출 측, 단일 코드베이스 | `@chat-adapter/*` | [S-16][S-17] |
| 자체 호스팅 루프 | 호출 측 인프라, 서브프로세스 | 직접 구현 | [S-02] |
| 호스티드 실행 | 플랫폼 측 하네스 | 어댑터만 소유 | [S-03][S-05] |
| 규칙·플로우 프레임워크 | 자체 운영 스택 | 내장 커넥터 | [S-18][S-20][S-21] |

### 9-9. 방어 계층 체인 (본문 §6-3 보충)

```
저권한 입력(채널 메시지·외부 콘텐츠) → 컨텍스트 구성 중 권한 격상
  [명령 계층 방어] 우회 성공: 6개 하네스 / 13개 공격 목표 전부 [S-24]
  [L1 결정적 · L2 규칙 · L3 읽기 전용] 3계층 게이트웨이 [S-12]
  → 공격 성공률 39.55% → 2.61% (0% 아님)
  [샌드박스 경계] 클라우드 또는 자체 호스팅 [S-05][S-06]
```

### 9-10. 접근별 IRL (본문 §5-3 보충)

```
접근별 IRL (Implementation Readiness Level, 1~9)
규칙·플로우 프레임워크  ▓▓▓▓▓▓▓░░  7  [S-18][S-19][S-21]
자체 호스팅 루프        ▓▓▓▓▓▓░░░  6  [S-02]
어댑터 레이어           ▓▓▓▓▓▓░░░  6  [S-16][S-17]
호스티드 실행           ▓▓▓▓▓░░░░  5  [S-03][S-05]
```

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: tech-research-style-guide v1.1 (deep-tech, 특징·설명·차이점 3축). H2 8개 권장 + IRL 1~9 + [S-NN] 인용 마커 강제 + T15 차이점 매트릭스 + T16 시장 분리.*
*생성: 2026-08-28*
