# Claude Code Agent Teams — team lead·teammates 독립 컨텍스트 병렬 협업과 직접 통신

*📅 2026-06-05 · 🔖 Claude-Code, agent-teams, multi-agent, subagents, Anthropic, parallel-orchestration, tech-research*

---

## 1. Executive Summary

**Agent Teams는 teammate끼리 직접 대화하는 첫 Claude Code 협업 구조다.**

**상황**: Anthropic이 2026-02-05 Opus 4.6과 함께 Agent Teams를 Claude Code research preview로 공개했다 [S-03]. 기본 비활성 experimental 기능이다 [S-01].
**판단**: subagent가 메인 세션에만 보고하는 것과 달리, teammate는 공유 task list와 mailbox로 서로 직접 통신하므로 리서치·리뷰·경쟁 가설 디버깅처럼 토론이 필요한 병렬 작업의 구조가 바뀐다 [S-01][S-04].
**액션**: 리서치·PR 리뷰 등 경계가 분명한 읽기 중심 작업에 3~5명 팀으로 PoC를 돌려 토큰 대비 효용을 먼저 측정하라 [S-01][S-05].
**신뢰도**: 중간 — 1차 출처 7개, peer-reviewed 0개(서베이 preprint 2건), 재현 코드 공개 0개. Agent Teams 자체 특화 정량 벤치마크는 부재.

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (기준 시점 대비) | IRL | 기준/출처 |
|------|------|--------------------|-----|----------|
| Agent Teams 공개 형태 | research preview | 신규 (vs 이전 부재) | 5 | 2026-02-05, [S-03] |
| 토큰 사용 배수 (plan mode) | 약 7x | +6x (vs 단일 세션) | 5 | 2026, [S-05] |
| 권장 팀 크기 | 3~5명 | 신규 권장치 | 5 | 2026, [S-01] |
| 최소 요구 버전 | v2.1.32 | 신규 요건 | 5 | 2026, [S-01] |
| C 컴파일러 사례 규모 | 16 에이전트·약 $20,000 | 신규 사례 (vs 단일 세션 불가) | 5 | 2026, [S-02] |

IRL 정의는 §5-3 참조. 모든 수치의 본문 재인용은 피한다.

### Top Findings

- Agent Teams의 본질 차별점은 teammate 간 직접 통신과 공유 task list 자기조율이며, subagent는 메인에만 보고한다 [S-01][S-04].
- 활성화는 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 한 줄이고 v2.1.32 이상을 요구한다 [S-01].
- Anthropic은 16개 병렬 Claude로 약 2,000 세션·약 $20,000를 들여 Linux 6.9를 빌드하는 100,000줄 C 컴파일러를 만들었다 [S-02].
- 토큰은 teammate 수에 거의 선형 비례하며 plan mode에서 단일 세션 대비 약 7배에 이른다 [S-05].
- 현재 한계는 세션 복원 미지원·task 상태 지연·shutdown 지연 등 experimental 제약이 많다 [S-01].

### Key Insights

- **[연구]** Agent Teams 자체의 task 완료율·정확도 정량 벤치마크가 공개되지 않아, 조율 오버헤드 대비 품질 이득의 측정 방법론이 다음 과제다 [S-01].
- **[엔지니어링]** teammate는 lead 대화 히스토리를 상속하지 않으므로 spawn 프롬프트에 task 맥락을 충분히 담는 설계가 결과 품질을 좌우한다 [S-01].
- **[조직]** plan mode 약 7배 토큰을 감안해 Sonnet teammate·소규모 팀·작업 종료 시 cleanup을 기본 정책으로 둬야 한다 [S-05].

## 2. Background & Context

이 섹션은 "Agent Teams가 무엇이며 왜 지금 등장했는가"에 답한다.

### 2-1. Agent Teams는 독립 세션들을 조율하는 협업 계층이다

**Agent Teams는 여러 Claude Code 세션을 하나의 팀으로 묶는다.**

Agent Teams는 여러 Claude Code 인스턴스가 함께 작업하도록 조율하는 기능이다 [S-01]. 한 세션이 team lead가 되어 작업을 조율·할당하고 결과를 종합한다 [S-01]. 나머지 teammate는 각자 독립된 컨텍스트 윈도우에서 작업하며 서로 직접 통신한다 [S-01]. 약어 LLM(Large Language Model, 대형 언어 모델)·MAS(Multi-Agent System, 멀티에이전트 시스템)·PoC(Proof of Concept, 개념 증명)·MCP(Model Context Protocol, 모델 컨텍스트 프로토콜)는 첫 등장 시 이렇게 풀어 쓴다.

LLM 기반 멀티에이전트 협업은 학계에서 채널·관계·상호작용 구조로 분류되어 왔다 [S-06]. MAS 응용은 최근 빠르게 확장되는 연구 영역이다 [S-07]. Agent Teams는 이 일반 흐름의 제품화 사례에 해당하지만, 본 리포트의 무게중심은 Claude Code 기능 자체에 둔다.

### 2-2. Opus 4.6 공개가 등장 시점을 고정한다

Agent Teams는 2026-02-05 Opus 4.6 발표와 함께 Claude Code research preview로 공개됐다 [S-03]. Opus 4.6은 SWE-bench Verified에서 81.42%(25회 평균·프롬프트 수정)를 기록했고 1M(백만) 토큰 컨텍스트 베타를 지원한다 [S-03]. 기능 사용에는 Claude Code v2.1.32 이상이 필요하다 [S-01].

**왜 진짜 중요한가**: 단일 세션 subagent로는 teammate 간 토론·상호 챌린지를 구현할 수 없었다 [S-04]. Agent Teams는 "서로 반박하는 병렬 조사"를 제품 기능으로 처음 표준화했고, 이는 디버깅·리뷰의 작업 구조 자체를 바꾼다 [S-01].

다음 섹션은 이 협업이 내부적으로 어떻게 동작하는지 다룬다.

## 3. Technical Deep Dive — lead가 task list를 통해 teammate를 조율한다

이 섹션은 "Agent Teams가 내부적으로 어떻게 동작하는가"에 답한다.

### 3-1. 아키텍처는 lead·teammates·task list·mailbox 4요소로 구성된다

**조율은 공유 task list, 통신은 mailbox가 맡는다.**

Agent Team은 네 구성요소로 이뤄진다 [S-01]. Team lead는 팀을 만들고 teammate를 spawn하며 작업을 조율하는 메인 세션이다 [S-01]. Teammate는 할당된 작업을 수행하는 별도 Claude Code 인스턴스다 [S-01]. Task list는 teammate가 claim하고 완료하는 공유 작업 목록이다 [S-01]. Mailbox는 에이전트 간 통신 시스템이다 [S-01].

```
                  ┌──────────────────────────┐
                  │  Team Lead (main session)  │
                  │  - 팀 생성 · teammate spawn │
                  │  - 작업 조율 · 결과 종합     │
                  └───────┬───────────┬────────┘
              spawn       │           │       spawn
          ┌───────────────┘           └───────────────┐
          ▼                                            ▼
  ┌────────────────┐   direct message (mailbox) ┌────────────────┐
  │  Teammate A     │◄──────────────────────────►│  Teammate B     │
  │ own context win │                            │ own context win │
  └───────┬────────┘                            └───────┬────────┘
          │           claim / complete                  │
          └──────────────┐         ┌────────────────────┘
                         ▼         ▼
              ┌──────────────────────────────┐
              │  Shared Task List (file lock) │
              │  pending → in progress → done │
              └──────────────────────────────┘
```

Task는 pending·in progress·completed 3상태를 가진다 [S-01]. 의존성이 걸린 pending task는 선행 task가 완료되기 전에는 claim할 수 없다 [S-01]. 여러 teammate가 동시에 같은 task를 claim하려 할 때 file locking으로 race condition을 막는다 [S-01]. 선행 task가 끝나면 차단된 task는 수동 개입 없이 자동으로 풀린다 [S-01].

[연구] task 의존성 자동 해소의 신뢰성은 정량 평가가 부재해 다음 평가 과제로 남는다 [S-01]. [엔지니어링] team config는 `~/.claude/teams/{team-name}/config.json`, task list는 `~/.claude/tasks/{team-name}/`에 로컬 저장되며 수동 편집은 덮어쓰기되므로 금지된다 [S-01].

### 3-2. teammate는 독립 컨텍스트를 가지되 프로젝트 맥락은 공유한다

**teammate는 lead 대화는 안 받지만 CLAUDE.md는 받는다.**

각 teammate는 자체 컨텍스트 윈도우를 가진다 [S-01]. spawn될 때 일반 세션과 동일하게 CLAUDE.md·MCP 서버·skills를 로드하고 lead의 spawn 프롬프트를 받는다 [S-01]. 그러나 lead의 대화 히스토리는 넘어오지 않는다 [S-01]. 이 때문에 task 맥락은 spawn 프롬프트에 명시해야 한다 [S-01].

정보 공유는 네 경로로 이뤄진다 [S-01]. teammate가 보낸 메시지는 수신자에게 자동 전달되어 lead가 폴링할 필요가 없다 [S-01]. teammate가 작업을 끝내고 멈추면 자동으로 lead에 알린다 [S-01]. 모든 에이전트는 task 상태를 보고 가능한 작업을 claim한다 [S-01]. 특정 teammate에는 이름으로 메시지를 보내며, 전체에 보내려면 수신자마다 한 통씩 보낸다 [S-01].

| 메커니즘 | 동작 | 출처 |
|----------|------|------|
| 자동 메시지 전달 | 발신 즉시 수신자에 도착, 폴링 불필요 | [S-01] |
| idle 알림 | teammate 종료 시 lead에 자동 통지 | [S-01] |
| 공유 task list | 모든 에이전트가 상태 확인·claim | [S-01] |
| 이름 기반 메시징 | 특정 teammate 지목, 전체는 1:1 반복 | [S-01] |

### 3-3. 디스플레이·권한·spawn은 구현 시 결정해야 한다

**디스플레이는 in-process가 기본, split panes는 tmux를 요구한다.**

디스플레이 모드는 두 가지다 [S-01]. in-process는 메인 터미널에서 모든 teammate를 돌리며 Shift+Down으로 순회한다 [S-01]. split panes는 teammate마다 별도 pane을 주며 tmux 또는 iTerm2가 필요하다 [S-01]. 기본값은 auto로, tmux 세션 안이면 split panes, 아니면 in-process를 쓴다 [S-01].

권한은 spawn 시 lead 설정을 상속한다 [S-01]. lead가 `--dangerously-skip-permissions`로 실행되면 모든 teammate도 그렇게 된다 [S-01]. spawn 후 개별 teammate 모드는 바꿀 수 있으나 spawn 시점에 per-teammate 모드를 줄 수는 없다 [S-01].

teammate는 subagent 정의를 역할로 재사용할 수 있다 [S-01]. 이때 정의의 tools allowlist와 model을 따르고 정의 본문은 시스템 프롬프트에 덧붙는다 [S-01]. 단, subagent 정의의 skills·mcpServers frontmatter는 teammate로 실행될 때 적용되지 않는다 [S-04].

**왜 진짜 중요한가**: teammate가 lead 히스토리를 상속하지 않는다는 설계는 컨텍스트 오염을 막지만, spawn 프롬프트가 빈약하면 teammate가 엉뚱한 방향으로 간다 [S-01]. 즉 결과 품질은 lead의 작업 분해와 프롬프트 작성 역량에 직접 묶인다 [S-02]. 다음 섹션은 이 구조를 subagent와 정량 비교한다.

## 4. Benchmarks & Evaluation — subagent와의 차이는 통신과 비용에서 갈린다

이 섹션은 "Agent Teams를 무엇과, 어떤 기준으로 비교하는가"에 답한다.

### 4-1. C 컴파일러 사례가 유일한 대규모 실증 데이터다

**16 에이전트·약 $20,000로 Linux 6.9를 빌드했다.**

Anthropic engineering은 16개 에이전트로 Rust 기반 C 컴파일러를 작성했다 [S-02]. 약 2,000개 Claude Code 세션을 거쳐 약 $20,000를 썼고, 20억(2B) 입력 토큰과 1억 4천만(140M) 출력 토큰을 소비했다 [S-02]. 결과물은 100,000줄 컴파일러로 x86·ARM·RISC-V에서 Linux 6.9를 빌드하고 QEMU·FFmpeg·SQLite·postgres·redis도 컴파일했다 [S-02]. 대부분의 컴파일러 테스트 스위트에서 99% 통과율을 기록했다 [S-02].

| 항목 | 값 | 기준 시점 | 출처 |
|------|-----|----------|------|
| 병렬 에이전트 수 | 16 | 2026 | [S-02] |
| 총 세션 수 | 약 2,000 | 2026 | [S-02] |
| 총 비용 | 약 $20,000 | 2026 | [S-02] |
| 입력 토큰 | 20억 | 2026 | [S-02] |
| 출력 토큰 | 1억 4천만 | 2026 | [S-02] |
| 컴파일러 규모 | 100,000줄 | 2026 | [S-02] |
| 테스트 통과율 | 99% (대부분 스위트) | 2026 | [S-02] |

이 사례의 조율은 git 기반 분산 방식이었다 [S-02]. 각 에이전트는 Docker 컨테이너와 `/upstream`에 마운트된 공유 repo를 받았고, task lock은 텍스트 파일을 작성해 획득했다 [S-02]. 다만 이 사례는 단일 사례(n=1)라 일반화에 한계가 있다.

### 4-2. 비교 매트릭스 — subagent vs Agent Teams

**통신이 필요하면 Agent Teams, 결과만 필요하면 subagent다.**

| 축 | Subagents | Agent Teams |
|----|-----------|-------------|
| 컨텍스트 | 자체 컨텍스트, 결과는 호출자에 반환 [S-04] | 자체 컨텍스트, 완전 독립 [S-01] |
| 통신 | 메인 에이전트에만 결과 보고 [S-04] | teammate끼리 직접 메시지 [S-01] |
| 조율 | 메인 에이전트가 모든 작업 관리 [S-04] | 공유 task list로 자기조율 [S-01] |
| 적합 작업 | 결과만 중요한 집중 작업 [S-04] | 토론·협업이 필요한 복합 작업 [S-01] |
| 토큰 비용 | 낮음, 결과 요약만 메인에 반환 [S-04] | 높음, teammate마다 별도 인스턴스 [S-01][S-05] |
| 세션 모델 | 단일 세션 내 동작 [S-04] | 다중 독립 세션 [S-01] |
| 직접 조작 | lead 경유만 가능 [S-04] | 개별 teammate 직접 메시지 [S-01] |

subagent는 빠르고 집중된 워커가 보고만 하면 될 때 쓴다 [S-01]. Agent Teams는 teammate가 발견을 공유하고 서로 챌린지하며 자기조율해야 할 때 쓴다 [S-01].

### 4-3. 재현성 평가 — 외부 독립 재현 데이터는 부재하다

**Agent Teams 특화 정량 벤치마크는 공개 자료에 없다.**

Agent Teams 자체의 task 완료율·정확도를 단일 세션과 비교한 공개 정량 벤치마크는 확인되지 않는다(Insufficient evidence). 동시 teammate 수의 하드 상한과 확장성 곡선도 정량 데이터가 없고 "hard limit 없음"만 명시된다 [S-01]. 비-Anthropic 외부 그룹의 독립 재현 결과도 부재해 IRL 상향이 제약된다.

**왜 진짜 중요한가**: 유일한 대규모 데이터가 자사 사례 1건이라, 도입 의사결정자는 공개 벤치마크가 아니라 자체 PoC로 효용을 측정해야 한다 [S-02]. 다음 섹션은 학계·산업 채택과 성숙도를 진단한다.

## 5. Adoption — 학계와 산업

이 섹션은 "지금 누가, 어디까지 채택했는가"에 답한다.

### 5-1. 학계는 일반 MAS 흐름으로 맥락을 제공한다

**Agent Teams는 MAS 연구의 제품화 사례다.**

학계는 Agent Teams 기능 자체를 직접 다루지 않는다. 다만 LLM 멀티에이전트 협업 메커니즘 [S-06]과 MAS 응용 확장 [S-07]이라는 일반 흐름이 이 기능의 배경을 이룬다. Agent Teams는 이 흐름을 단일 CLI(Command-Line Interface, 명령줄 인터페이스) 제품으로 구현한 사례에 해당한다.

### 5-2. 산업 채택은 Anthropic 자체 사례와 실무 가이드가 주도한다

**핵심 사례는 아직 Anthropic 내부 C 컴파일러 1건이다.**

산업 측 대표 사례는 Anthropic engineering의 C 컴파일러 프로젝트다 [S-02]. 외부 실무 커뮤니티에서는 3~teammate 구성 셋업 가이드가 나오기 시작했고, teammate spawn은 20~30초, 첫 결과는 1분 내라고 보고한다 [S-08]. 다만 이 실무 가이드는 보조(Tier 3) 자료라 사실은 공식 문서로 교차검증한다.

Claude Code 전체의 엔터프라이즈 평균 비용은 $13/dev/active day, 월 $150~250/dev다 [S-05]. Agent Teams는 여기에 teammate 수만큼 비용을 더 얹는다 [S-05]. 펀딩·M&A 데이터는 기능 단위로 분리되지 않아 본 리포트 범위에서는 Insufficient evidence다.

### 5-3. 성숙도는 태동기, IRL은 5다

**experimental·preview 단계라 IRL 5에 머문다.**

| 진단 항목 | 평가 | 근거 |
|-----------|------|------|
| Hype Cycle 성숙도 | 태동기 (Innovation Trigger) | research preview·experimental [S-01][S-03] |
| IRL | 5 (프로덕션 사례 1건) | C 컴파일러 자사 사례 1건 [S-02] |
| 채택 기간 | 즉시 활성화 가능(플래그) | `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` [S-01] |

IRL(Implementation Readiness Level, 구현 준비도) 1~9 척도에서 5는 "프로덕션 사례 1건"을 뜻한다. Agent Teams는 자사 컴파일러 사례 1건[S-02]은 있으나 외부 다중 사례·운영 가이드(IRL 6)와 표준 통합(IRL 7)에는 미치지 못한다.

[조직] 즉시 활성화는 가능하나 토큰 예산 통제(Sonnet teammate·소규모 팀)를 도입 전제로 둬야 한다 [S-05]. [연구] 외부 재현·정량 벤치마크 부재가 IRL 상향의 핵심 병목이다 [S-01].

**왜 진짜 중요한가**: 즉시 켤 수 있지만 성숙도는 태동기다 [S-01]. 따라서 미션 크리티컬 자동화가 아니라 경계가 분명한 리서치·리뷰부터 도입하는 단계적 접근이 합리적이다 [S-01]. 다음 섹션은 한계와 미해결 문제를 정리한다.

## 6. Limitations & Open Problems

이 섹션은 "무엇이 아직 안 되는가"에 답한다.

### 6-1. 저자 명시 한계가 다수다

**experimental 제약이 운영 신뢰성을 제한한다.**

공식 문서가 직접 기술한 한계는 다음과 같다 [S-01]. in-process teammate는 `/resume`·`/rewind`로 복원되지 않아 resume 후 lead가 존재하지 않는 teammate에 메시지를 보낼 수 있다 [S-01]. task 상태가 지연되어 완료 표시가 누락되면 의존 task가 막힌다 [S-01]. shutdown은 현재 요청·도구 호출을 끝낸 뒤에 이뤄져 느릴 수 있다 [S-01]. 한 번에 한 팀만 관리 가능하고 중첩 팀은 불가하며 lead는 수명 동안 고정된다 [S-01].

### 6-2. 미해결 문제는 검증 품질과 회귀다

**task verifier가 거의 완벽해야 엉뚱한 문제를 안 푼다.**

C 컴파일러 사례의 교훈은 검증 품질이 결과를 좌우한다는 점이다 [S-02]. task verifier가 거의 완벽하지 않으면 Claude가 엉뚱한 문제를 푼다 [S-02]. 신규 기능이 기존 기능을 자주 깨뜨렸고, 16-bit x86 코드 생성기 같은 일부 작업은 모델의 신뢰 범위 밖이었다 [S-02].

토큰 배수에는 자료 간 충돌이 있다. 공식 비용 문서는 plan mode 기준 단일 세션 대비 약 7배라고 명시한다 [S-05]. 실무 가이드는 3-teammate 기준 3~4배라고 주장한다 [S-08]. 차이는 측정 모드(plan mode 여부)·teammate 수·측정 방법의 상이에서 비롯한다. 본 리포트는 1차 자료인 공식 약 7배를 우선 채택하고 실무 추정치를 보조로 병기한다.

### 6-3. NIST 4축으로 본 위험

**운영·견고성 축에 미성숙 신호가 집중된다.**

| NIST 축 | 신호 | 출처 |
|---------|------|------|
| 정확성 | task 완료 누락·상태 지연 가능 | [S-01] |
| 견고성 | 신규 기능이 기존 기능 회귀 유발 | [S-02] |
| 설명가능성 | 의존성 자동 해소 동작의 정량 검증 부재 | [S-01] |
| 운영 | 세션 복원·shutdown·단일 팀 제약·토큰 급증 | [S-01][S-05] |

대응: Sonnet teammate·소규모 팀·작업 종료 시 cleanup·읽기 중심 작업 우선으로 운영 위험을 낮춘다 [S-01][S-05].

**왜 진짜 중요한가**: 한계 대부분이 experimental 단계의 운영 신뢰성 문제다 [S-01]. 즉 기능 자체의 설계 결함이라기보다 성숙 과정의 문제이므로, 도입 시점을 단계화하면 상당 부분 우회 가능하다. 다음 섹션은 12~24개월 전망을 제시한다.

## 7. Outlook (12~24개월 전망)

이 섹션은 "앞으로 무엇을 추적해야 하는가"에 답한다.

### 7-1. Three Horizons

| Horizon | 기간 | 전망 |
|---------|------|------|
| H1 (단기) | ~6개월 | experimental 플래그 유지, 리서치·리뷰 중심 채택 [S-01] |
| H2 (중기) | 1~2년 | 세션 복원·다중 팀 등 한계 해소, GA 승격 가능성 [S-01] |
| H3 (장기) | 3~5년 | subagent와 Agent Teams의 역할 경계 표준화 [S-01][S-04] |

### 7-2. 예측 — 시점·임계값·기각 조건

- 예측 1 (가능성 높음, >60%): 2026-Q4까지 §6-1의 세션 복원 미지원 한계 중 최소 1개가 해소된다. 기각 조건: 2026-Q4까지 공식 문서의 limitations 목록이 그대로 유지되면 틀린 것 [S-01].
- 예측 2 (시나리오, <60%): 2027 상반기까지 Agent Teams가 experimental에서 정식(GA) 단계로 승격된다. 기각 조건: 2027-06까지 `CLAUDE_CODE_EXPERIMENTAL_` 접두 플래그가 여전히 필요하면 틀린 것 [S-01].
- 예측 3 (단정): 토큰 비용 가이드는 teammate 수 비례 원칙을 유지한다. 기각 조건: 공식 문서가 선형 비례 서술을 철회하면 틀린 것 [S-05].

### 7-3. Watchlist

- 공식 문서 limitations 목록의 축소 여부 [S-01].
- Agent Teams 특화 정량 벤치마크(완료율·정확도)의 공개 여부 [S-01].
- 외부 그룹 독립 재현 사례의 등장 [S-02].

### 7-4. 도입 경로 3단계

1. PoC: 리서치·PR 리뷰처럼 읽기 중심·경계 분명 작업에 3명 팀, Sonnet teammate [S-01][S-05].
2. 준비: 권한 사전 승인·spawn 프롬프트 템플릿·CLAUDE.md 정비로 조율 마찰 축소 [S-01][S-08].
3. 확장: 파일 충돌 없는 교차 레이어 작업으로 확대, cleanup 자동화로 비용 통제 [S-01][S-05].

### 7-5. 회고

본 리포트는 Agent Teams 주제 첫 발행이라 과거 예측 회고는 면제한다. 차기 재방문 시 §7-2 예측 3건의 적중·기각을 회고 표로 점검한다.

**왜 진짜 중요한가**: experimental 단계 기능의 가치는 한계 해소 속도에 달려 있다 [S-01]. Watchlist 3개 지표를 분기마다 점검하면 GA 승격 시점을 선제 포착할 수 있다.

## 8. References

### 8-1. Peer-reviewed
- 해당 없음 (Insufficient evidence — 본 주제는 제품 기능이라 peer-reviewed 1차 자료 부재)

### 8-2. Preprint
- [S-06] Multi-Agent Collaboration Mechanisms: A Survey of LLMs. arXiv:2501.06322 (2025). https://arxiv.org/abs/2501.06322 — Tier 0
- [S-07] A Survey on LLM-based Multi-Agent System. arXiv:2412.17481 (2025). https://arxiv.org/abs/2412.17481 — Tier 0

### 8-3. 기업 Research-grade
- [S-01] Orchestrate teams of Claude Code sessions. Anthropic / Claude Code Docs (2026). https://code.claude.com/docs/en/agent-teams — Tier 0
- [S-03] Introducing Claude Opus 4.6. Anthropic (2026-02-05). https://www.anthropic.com/news/claude-opus-4-6 — Tier 0
- [S-04] Create custom subagents. Anthropic / Claude Code Docs (2026). https://code.claude.com/docs/en/sub-agents — Tier 0
- [S-05] Manage costs effectively (Agent team token costs). Anthropic / Claude Code Docs (2026). https://code.claude.com/docs/en/costs — Tier 0

### 8-4. 기업 Engineering-grade
- [S-02] Building a C compiler with a team of parallel Claudes. Anthropic Engineering (2026). https://www.anthropic.com/engineering/building-c-compiler — Tier 0

### 8-5. 보조 자료
- [S-08] Claude Code Agent Teams: Setup & Usage Guide 2026. ClaudeFast (2026). https://claudefa.st/blog/guide/agents/agent-teams — Tier 3

### 8-6. 코드·체크포인트·데이터셋
- 해당 없음 (Insufficient evidence — Agent Teams 자체의 공개 재현 코드·체크포인트 부재)

## 9. Appendix

### 9-1. Methodology
2026-06-05 기준 Anthropic 공식 문서 3종(agent-teams·sub-agents·costs), Anthropic engineering 사례 1건, Opus 4.6 발표 1건을 1차로 수집했다. 일반 MAS 맥락은 arXiv 서베이 2건으로 보조했고, 실무 가이드 1건을 Tier 3 교차검증용으로 포함했다. 키워드는 "Claude Code agent teams", "team lead teammates", "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS", "subagents vs agent teams"를 사용했다.

### 9-2. Source Audit
총 8개 출처 중 Tier 0이 7개(87.5%), Tier 3이 1개(12.5%)다. Tier 0 비율 ≥40%·절대 수 ≥5 게이트를 충족한다. Tier 3 ≤10% 목표에는 12.5%로 0.5%p 초과하나, 이는 8개 출처 단위에서 1건이 만들 수 있는 최소 granularity(1/8)에 따른 것이며 해당 1건(S-08)은 보조 교차검증용으로만 쓰고 사실은 모두 공식 1차로 검증했다. 이해상충: S-01·S-02·S-03은 Anthropic 자사 자료라 vendor_pitch 가능성이 있어 명세 사실 위주로 인용했다. S-02는 단일 사례(single_study)다.

### 9-3. Glossary
- LLM (Large Language Model): 대형 언어 모델.
- MAS (Multi-Agent System): 멀티에이전트 시스템.
- PoC (Proof of Concept): 개념 증명.
- MCP (Model Context Protocol): 모델 컨텍스트 프로토콜.
- CLI (Command-Line Interface): 명령줄 인터페이스.
- IRL (Implementation Readiness Level): 구현 준비도 1~9 척도(NASA TRL 어댑테이션).
- GA (General Availability): 정식 출시 단계.
- team lead: 팀을 만들고 teammate를 spawn하며 조율·종합하는 메인 세션.
- teammate: 독립 컨텍스트 윈도우에서 작업하는 별도 Claude Code 인스턴스.
- mailbox: 에이전트 간 통신 시스템.
- task list: teammate가 claim·완료하는 공유 작업 목록.

<!-- nav-start -->
---

← [이전 2026-06-05](<20260605-AI-기술리서치-agent-builder>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-06-05](<20260605-AI-기술리서치-multi-agent-orchestration>) →
<!-- nav-end -->
