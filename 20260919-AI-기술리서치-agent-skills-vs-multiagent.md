# 태스크마다 에이전트를 만들 필요가 없다는 주장은 사실인가 — Agent Skills와 멀티에이전트의 실제 분기점

*📅 2026-09-19*

---

> 작성일: 2026-09-19 | 작성: AI 기술 리서치팀

---

## 1. 30초 요약

**"Anthropic 엔지니어들이 태스크마다 별도 에이전트를 만드는 것을 멈췄다"는 주장은 1차 자료로 확인되지 않는다. 확인되는 것은 전환의 대상이 서브에이전트가 아니라 상시 선적재 프롬프트라는 사실이다.**

현행 Claude Code 공식 문서는 서브에이전트를 1급 기능으로 유지한다. "Use a subagent when you need context isolation or when your context window is getting full"이 지금도 선택 기준이고, 두 구조를 결합하는 방법도 적어 뒀다. 서브에이전트는 `skills:` 필드로 스킬을 선적재하고, 스킬은 `context: fork`로 격리 컨텍스트에서 실행된다 [S-13]. 문서가 권하는 교체는 다른 쪽이다. "For domain knowledge or workflows that are only relevant sometimes, use skills instead"는 CLAUDE.md 상시 적재를 스킬 온디맨드로 바꾸라는 지시다 [S-12].

두 구조는 경쟁 기술이 아니라 같은 제약에 대한 두 처방이다. 제약은 컨텍스트 윈도우가 차면 정확도가 떨어진다는 것이다 [S-03]. Agent Skills는 절차를 파일시스템에 두고 이름·설명만 상주시켜 총 토큰을 줄이고 [S-51], 서브에이전트는 탐색을 다른 윈도우로 밀어 피크 컨텍스트를 낮추되 총 토큰은 늘린다 [S-16].

가장 강한 근거는 두 아키텍처를 같은 과제·같은 하네스에서 비교한 유일한 연구다. Cornell과 Microsoft Research가 SkillsBench 64개 과제를 OpenHands로 돌려, 스킬에 명확한 입출력 계약이 있으면 서브에이전트 실행이 낫고 계약이 없으면 전 모델에서 스킬 주입이 동등 이상이라고 보고했다 [S-16]. 우열이 스킬 명세 품질에서 뒤집힌다.

가장 중요한 한계는 생태계 품질이다. 공개 SKILL.md 138,133건 중 91.8%가 결함을 하나 이상 갖는다 [S-17]. 큐레이션 스킬만 과제 완료율을 16.2%p 올렸다는 수치도 있으나 이는 S-17이 인용한 별도 연구다 [S-17].

다음 행동은 두 가지다. 스킬을 도입하기 전에 입출력 계약과 완료 판정 스크립트를 먼저 쓴다 [S-08][S-12]. 서브에이전트는 없애는 대신 조건으로 남긴다. 읽기 중심 탐색과 메인 대화를 오염시킬 부가 작업에만 쓴다 [S-14][S-43].

---

## 2. 어떤 문제를 해결하는가

입력은 사용자 요청과 그때까지 쌓인 대화 이력이고, 출력은 완료된 작업이다. 병목은 그 사이의 컨텍스트 윈도우, 곧 모델이 한 번에 읽을 수 있는 토큰의 총량이다.

Anthropic은 이 병목을 두 개념으로 정리한다. context rot는 토큰 수가 늘어날수록 정보를 정확히 꺼내 쓰는 능력이 떨어지는 현상이고, attention budget은 트랜스포머가 모든 토큰 쌍을 비교하므로 길이가 늘면 주의가 얇게 퍼진다는 설명이다. 처방은 compaction(대화를 요약해 압축), structured note-taking(컨텍스트 밖 메모), just-in-time retrieval(필요할 때만 가져오기) 셋이다 [S-03].

기존 방법의 병목은 구체적이다. 규칙과 절차를 세션 시작에 전문 적재하는 방식은 양이 늘면 역효과를 낸다. 공식 문서는 CLAUDE.md를 200행 미만으로 권하면서 "Bloated CLAUDE.md files cause Claude to ignore your actual instructions"라고 경고한다 [S-12]. 툴도 같다. 수십 개 MCP(Model Context Protocol, 외부 툴과 데이터를 모델에 연결하는 규약) 서버에 걸쳐 수백~수천 개 툴이 붙으면 정의 토큰과 선택 오류가 함께 늘어난다 [S-06]. "Too many tools or overlapping tools can also distract agents from pursuing efficient strategies"가 그 진단이다 [S-05].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260919/20260919_tech-research_key_content_03.webp" alt="Image of how the MCP client works with the MCP server and LLM." />
<figcaption><em>Image of how the MCP client works with the MCP server and LLM., 출처: https://www.anthropic.com/engineering/code-execution-with-mcp</em></figcaption>
</figure>


분석 범위는 에이전트 하네스, 곧 모델을 감싸 툴·컨텍스트·종료 판정을 관리하는 실행 계층이다. 모델 학습과 추론 최적화는 다루지 않는다. 검증한 56건 중 Anthropic 단일 조직 자료가 19건이므로, 이 19건만으로 뒷받침되는 주장은 벤더 자체 설명으로 읽어야 한다.

문제 정의가 같다는 점이 결론을 바꾼다. 스킬과 서브에이전트가 서로 다른 필요에서 나왔다면 하나를 고르는 것이 맞다. 그런데 둘 다 컨텍스트 제약에서 출발한다 [S-03][S-13][S-16]. 같은 제약에 대한 다른 처방이므로 문제는 선택이 아니라 배치다.

---

## 3. Agent Skills는 어떻게 작동하는가

### 구성요소

스킬 하나는 디렉토리 하나다. `skill-name/` 아래 `SKILL.md`가 필수이고, `scripts/`(실행 코드)·`references/`(문서)·`assets/`(템플릿)가 선택이며 그 밖의 파일도 허용된다 [S-51][S-44]. 실제 anthropics/skills 번들 스킬에는 `reference/`·`examples/`·`agents/`가 섞여 있다. 강제 규약이 아니라 권장 관례다 [S-47].

frontmatter는 좁다. 필수는 `name`과 `description` 두 개, 선택은 `license`·`compatibility`·`metadata`·`allowed-tools` 네 개다 [S-51]. 공식 문서는 `description`에 "무엇을 하는가"와 "언제 쓰는가"를 모두 넣으라고 요구한다 [S-09]. 필드 제약은 부록 C에 있다.

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260919/20260919_tech-research_architecture_02.webp" alt="Agent Skills Architecture - showing how Skills integrate with the agent's configuration and virtual machine" />
<figcaption><em>Agent Skills Architecture - showing how Skills integrate with the agent's configuration and virtual machine, 출처: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview</em></figcaption>
</figure>


라우팅 정보가 전부 이 두 필드에 들어간다. 트리거 전 에이전트가 보는 필드는 이 둘뿐이고, 최적화되지 않으면 스킬은 보이지 않는다 [S-55].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260919/20260919_tech-research_architecture_01.webp" alt="Skills are triggered via your system prompt." />
<figcaption><em>Skills are triggered via your system prompt., 출처: https://claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more</em></figcaption>
</figure>

### 설계 이유와 3단 토큰 예산

progressive disclosure는 필요한 정보만 단계적으로 드러내는 기법이고, Agent Skills 발표 포스트는 이것을 "the core design principle that makes Agent Skills flexible and scalable"로 명시한다 [S-04]. 회계는 세 단으로 쪼개진다.

| 단계 | 적재 시점 | 예산 | 근거와 평가 주체 |
|---|---|---|---|
| 1 메타데이터(name·description) | 시작 시 항상 | 스킬당 약 100 토큰(벤더·스펙) / 50~280 토큰(제3자 실측) | [S-51][S-09] / [S-20] |
| 1 총량 상한 | 시작 시 | 컨텍스트 윈도우의 2% | [S-48] Claude Code 변경 이력 |
| 2 SKILL.md 본문 | 트리거 시 전량 | 5,000 토큰 미만 권장, 500행 미만 | [S-51][S-09][S-10] |
| 3 리소스(scripts·references·assets) | 접근할 때만 | 접근 전 0 | [S-09][S-51] |

공식 문서는 1단을 "until a Skill is triggered, only its name and description occupy context", 3단을 "Files don't consume context until accessed"로 적는다 [S-09]. 2단에는 함정이 있다. 활성화 이후 적재는 all-or-nothing이어서 본문 전체가 들어가고 부분 로드는 없다 [S-51]. 긴 문서는 참조 파일로 쪼개야 한다 [S-10].

### 작은 입력 예시를 끝까지 따라가기

"이번 분기 재무제표를 분석해 달라"는 요청을 따라가 본다.

1. 요청 도착 시점의 컨텍스트에는 설치된 모든 스킬의 `name`과 `description`만 있다 [S-09][S-51].
2. 에이전트가 요청을 `description`과 맞춰 `analyzing-financial-statements` 스킬을 고른다. 사용자가 이름을 직접 불러도 된다 [S-45]. `description`은 3인칭으로 쓴다. 시스템 프롬프트에 주입되므로 시점이 어긋나면 발견이 실패한다 [S-10].
3. `SKILL.md` 본문 전체가 컨텍스트에 들어간다 [S-51].
4. 본문이 지시한 파일만 추가로 읽는다. 참조는 명시적 지시로 구현하고 깊이는 한 단계까지다. 더 중첩하면 모델이 앞부분만 읽어 정보가 잘린다 [S-10][S-55].
5. `calculate_ratios.py`는 본문이 컨텍스트에 들어가지 않는다. bash로 실행되고 출력만 돌아온다 [S-09][S-49].

Claude API에서도 같은 흐름을 `container`의 `skills` 필드와 code execution 툴 조합으로 쓴다. 내장 스킬은 xlsx·pptx·pdf·docx 네 종이다 [S-49]. 파일시스템을 컨텍스트 밖 메모리로 쓰는 설계가 이 흐름을 관통한다. Agent SDK 포스트의 표현은 "The folder and file structure of an agent becomes a form of context engineering"이다 [S-07]. webapp-testing 번들 스킬은 컨텍스트를 오염시키지 않도록 소스를 읽지 말고 블랙박스로 `--help`를 붙여 호출하라고 지시한다 [S-47]. 포맷의 채택 폭도 넓다. 프로덕션 하네스 11종을 감사한 연구에서 SKILL.md 채택이 9/11로 MCP의 8/11을 앞섰다 [S-21].

절감이 저절로 생기지는 않는다. 상주 비용은 스킬 개수에 비례해 컨텍스트의 2% 상한에 부딪히고 [S-48], 활성화 비용은 본문 길이에 비례한다 [S-51]. 많이 설치하는 것과 잘 쪼개는 것은 다른 작업이다.

---

## 4. 멀티에이전트와 무엇이 다른가

비교 대상은 orchestrator-worker 패턴이다. 리드가 과제를 나누고, 서브에이전트가 격리된 컨텍스트에서 수행한 뒤 1,000~2,000 토큰 수준의 요약만 돌려준다 [S-02][S-03]. 포크가 아닌 서브에이전트는 대화 이력·이전 스킬·이미 읽은 파일을 보지 못하고 [S-11], 메인 세션으로 돌아오는 것은 최종 메시지뿐이다 [S-14].

| 접근 | 설계상 차이 | 유리한 조건 | 제약과 실패 조건 | 근거 |
|---|---|---|---|---|
| 단일 + Agent Skills | 절차를 파일로 외부화, 메타데이터만 상주. 실행은 메인 스레드 | 절차가 보이고 개입이 필요할 때. 입출력 계약이 없을 때 | 활성화 후 본문 all-or-nothing. 스킬이 늘면 설명이 상주 예산 잠식 | [S-13][S-16][S-51][S-20] |
| orchestrator-worker | 리드가 동적 분해, 서브에이전트가 격리 컨텍스트에서 수행 후 요약 반환 | 병렬화가 크고 정보량이 단일 컨텍스트를 넘을 때 | 총 토큰 급증. 컨텍스트 공유·의존성 많은 도메인에 부적합. 콜드 스타트 지연 | [S-01][S-02][S-11][S-43] |
| 단일 + 전체 선적재 | 규칙·절차를 세션 시작에 전문 적재 | 항상 필요한 소수 규칙 | 200행 초과 시 실제 지시가 무시되는 역효과 | [S-12][S-13][S-14] |
| MCP 툴 다중 연결 | 툴 스키마를 선적재하고 직접 호출 | 툴 수가 적고 스키마가 작을 때 | 수백~수천 툴 규모에서 정의 토큰·선택 오류 동시 증가 | [S-05][S-06] |
| code execution 기반 | 툴을 코드 API로 제시, 중간 결과는 실행 환경에 잔류 | 대량 데이터를 걸러 요약만 올려야 할 때 | code execution 툴·파일시스템 접근 전제. API는 네트워크·패키지 설치 불가 | [S-06][S-09][S-49] |

차이를 만드는 설계 변수는 하나다. 정보를 컨텍스트 안에 둘지, 밖에 두고 주소만 둘지다. 스킬은 절차를 밖에 두고 메타데이터만 안에 두며 [S-03], 서브에이전트는 탐색을 다른 윈도우에 두고 요약만 가져온다 [S-13]. 그래서 스킬은 총 토큰을 줄이고, 서브에이전트는 피크 컨텍스트를 줄이는 대가로 총 토큰을 늘린다 [S-16].

### 선택 기준

- 스킬에 명확한 입출력 계약이 있고 지시가 그 계약을 채울 절차 지식을 담으면 서브에이전트 실행이 낫다. 이득은 대역폭 제약이 큰 작은 모델에서 가장 크다. 계약이 없는 큐레이션 스킬이면 메인 컨텍스트 주입이 전 모델에서 동등하거나 낫다 [S-16].
- 읽기 작업은 본래 병렬화가 쉽다. 쓰기를 병렬화하면 컨텍스트 전달과 산출물 병합이라는 이중 과제가 생기고, 상충하는 쓰기는 상충하는 읽기보다 훨씬 나쁘다 [S-43].
- 절차를 사람이 보면서 개입해야 하면 스킬을 쓴다. 심층 검색·로그 분석·의존성 감사처럼 메인 대화를 오염시킬 부가 작업이면 서브에이전트를 쓴다 [S-14].
- 복잡도는 기본값이 아니다. 단순 프롬프트를 먼저 쓰고 평가한 뒤에야 다단 에이전트로 간다 [S-01]. 비병렬 핵심 단계는 리드가 먼저 직접 시도한다 [S-49].

여기서 두 입장이 충돌한다. Cognition은 협업하는 다중 에이전트가 취약한 시스템만 만든다고 본다. "Running multiple agents in collaboration only results in fragile systems"이고, 행동에 암묵적 결정이 실려 상충하는 결정이 나쁜 결과를 만든다는 논리다 [S-42]. Anthropic은 병렬화가 크고 정보량이 단일 컨텍스트를 넘는 과제에서 멀티에이전트가 뛰어나다고 본다 [S-02]. 차이는 근거 과제에서 나온다. 앞쪽은 코드 생성, 뒤쪽은 리서치이고 공통 하네스 측정치가 없다. 읽기·쓰기 구분이 두 입장을 조정한다 [S-43].

### 왜 진짜 중요한가

단편화 실패는 양쪽이 같은 예시로 인정한다. Cognition은 병렬 서브에이전트가 서브태스크를 각자 다르게 해석해 통합이 불가능해진 사례를 든다 [S-42]. Anthropic 사례도 같다. "반도체 부족을 조사하라"는 지시에 한 서브에이전트는 2021년 자동차 칩 위기를, 다른 둘은 2025년 공급망을 중복 조사했다 [S-43]. 격리가 공짜가 아니라는 뜻이다. 그래서 서브에이전트에는 목표, 출력 형식, 툴·출처 지침, 명확한 과제 경계 네 가지 사양이 필요하다 [S-43].

---

## 5. SNS에서 돌던 주장은 어디까지 사실인가

### 5-1. "태스크별 에이전트 생성을 멈췄다" — 미확인

판정은 미확인이다. 검증한 56건 중 Anthropic 사내 관행을 진술한 1차 자료는 0건이고, 반대 근거가 우세하다.

현행 공식 문서는 서브에이전트를 유지·확장한다. "Subagents help you preserve context by keeping exploration and implementation out of your main conversation"이 그대로 있고, 동시 실행 20개·중첩 깊이 3단 같은 규모 파라미터도 계속 문서화돼 있다 [S-11]. "Since context is your fundamental constraint, use subagents to keep research out of it"도 권고로 남아 있다 [S-12]. 두 구조는 배타가 아니라 결합으로 적혀 있다. "They can combine. A subagent can preload specific skills (skills: field). A skill can run in isolated context using context: fork" [S-13]. 가장 최근 관련 글(2026-06-18)도 폐기가 아니라 용도 분리이며 [S-14], Agent Skills 발표 포스트는 서브에이전트를 아예 언급하지 않아 대체 권고 문구 자체가 없다 [S-04]. 외부 연구도 우열을 조건 의존으로 본다 [S-16].

방향이 일치하는 간접 근거는 두 건이다. `/code-review`가 다수 리뷰 서브에이전트를 띄우는 대신 인라인 프롬프트를 쓰도록 바뀐 변경 이력 [S-48], 그리고 리드 에이전트 프롬프트의 "More subagents = more overhead. Only add subagents when they provide distinct value" [S-49]. 확인된 것은 억제이고, 중단은 아니다.

말할 수 있는 재서술은 이렇다. 과제마다 서브에이전트를 띄우는 것이 기본값이 아니고, 위임은 조건부 권고이며, 스킬이 그 조건 중 일부를 대체한다 [S-01][S-12][S-13][S-49]. 확인되는 전환은 태스크별 에이전트에서 스킬로가 아니라 상시 선적재에서 온디맨드 스킬로다 [S-12].

### 5-2. 4단계 루프의 공식 근거 대응

| 단계 | 판정 | 근거 |
|---|---|---|
| (1) 모델 인터뷰로 매뉴얼 추출 | 부분 대응 | 모델을 저작에 투입하는 practice는 근거가 있으나 인터뷰 절차 문구는 없다 |
| (2) 도구 툴박스화 | 근거 있음 | [S-05] 툴 통합, [S-06] 코드 API 전환 |
| (3) 완료 기준 자가 검증 | 근거 있음 | [S-12] 검증 게이트 4단, [S-08] end-state 검증 |
| (4) 채팅이 아닌 매뉴얼 수정 | 근거 있음 | [S-10] observe-refine-test 루프 |

(2)(3)(4)는 공식 문서에 대응 문구가 그대로 있다. 툴 통합 처방과 코드 API 전환으로 150,000 토큰을 2,000 토큰으로 줄인 사례 [S-05][S-06], "Claude stops when the work looks done. Without a check it can run, 'looks done' is the only signal available"와 검증 게이트 4단 [S-12], end-state 검증 수단 목록 [S-08], 실패를 관찰해 문서를 고치는 observe-refine-test 사이클 [S-10]이 근거다. 원문은 부록 A에 있다.

(1)만 부분 대응이다. 모델을 스킬·툴 저작에 쓰는 것 자체는 권고다. 공식 가이드는 스킬을 다듬는 모델과 쓰는 모델을 분리하라고 하고 [S-10], anthropics/skills에는 `skill-creator` 스킬이 번들로 들어 있으며 [S-47], 같은 플레이북을 세 번 붙여넣으면 스킬로 만들라는 트리거도 명문화돼 있다 [S-13]. 다만 사용자에게 인터뷰 질문을 던져 업무를 추출하라는 절차를 규정한 1차 문구는 검증 범위에 없다. 공식 출발점은 인터뷰가 아니라 실패 기록과 평가다. "Create evaluations BEFORE writing extensive documentation"이 그 지시이고 [S-10], 시작 기준은 실제 실패에서 뽑은 20~50개 과제다 [S-08].

스킬을 자동 생성·진화시키는 확장판은 결과가 갈린다. 개선을 보고한 연구와 음성 결과를 낸 연구가 공존하고 평가 환경이 서로 달라, 자동 생성을 기본값으로 삼을 근거는 없다 [S-26][S-27][S-31][S-32][S-33]. 수치는 부록 A에 있다.

---

## 6. 성능을 어디까지 믿을 수 있는가

수치의 평가 주체와 조건을 먼저 분리한다. 섞으면 비교가 성립하지 않는다.

| 수치 | 값 | 평가 주체 | 평가 조건 | 한계 |
|---|---|---|---|---|
| 멀티에이전트 우위 | 90.2% | 벤더 자체 [S-02] | 내부 리서치 평가. Opus 4 리드 + Sonnet 4 서브에이전트 대 단일 Opus 4 | 평가셋 비공개, 독립 재현 0건 |
| 멀티에이전트 토큰 | 채팅 대비 약 15배(단일은 약 4배) | 벤더 자체 [S-02] | 같은 리서치 시스템 운영 실측 | 과제·모델 조건 미공개 |
| 병렬화 시간 단축 | 최대 90% | 벤더 자체 [S-02] | 리서치 소요 시간 | 상한값 |
| 서브에이전트 피크 컨텍스트 | 80% 초과 과제에서 감소 | Cornell + MSR [S-16] | SkillsBench 64과제, OpenHands, 강한 모델 2종 | 총 토큰은 증가. 강한 모델 한정 |
| 스킬 우위 역전 조건 | 전 모델에서 동등 이상 | Cornell + MSR [S-16] | 입출력 계약이 없는 원본 큐레이션 스킬 | 계약 유무가 결정 변수 |
| 큐레이션 스킬 효과 | 완료율 +16.2%p, 자가 생성은 무이득 | S-17이 인용한 별도 연구 [S-17] | 과제 완료율 | 2차 인용. 원 연구 조건 미확인 |
| 서브에이전트 규모 상한 | 동시 20개·깊이 3단·설명 합계 15,000 토큰 | 공식 문서 [S-11] | Claude Code 제품 기본값 | 설정값이며 성능 측정이 아니다 |

90.2%와 15배는 벤더 자체 평가다. 검증한 56건 중 독립 재현은 0건이고, 제3자 측정 15건은 독립 측정이지 재현이 아니다. 90.2%와 S-16의 조건부 결론은 같은 축에 놓을 수 없다. 평가 주체·과제·하네스·모델군이 모두 다르다. 스킬 상주 비용도 확정값이 없다. 스펙과 벤더 문서는 스킬당 약 100 토큰을 제시하지만 제3자 실측은 50~280 토큰이다 [S-09][S-51][S-20].

토큰 절감 수치도 합산하면 안 된다. 코드 실행 전환 98.7% 절감 [S-06], SKILL.state의 1,062,387 토큰에서 65,408 토큰 [S-19], SIGIL 컴파일로 런타임 토큰 2.40~5.95배 감소 [S-39]는 전부 다른 환경 측정이다.

하네스 자체도 성능 변수다. 모델을 고정하고 하네스만 바꾼 종단 평가에서 Qwen Code CLI 35개 릴리스 간 과제 해결율에 통계적으로 유의한 개선이 없었다 [S-22]. 하네스 버전을 고정하지 않으면 측정이 흔들린다.

이 리포트는 직접 재현을 수행하지 않았다(`reproduction.json`의 `attempted`가 false). 아래 절의 절차는 문서 기반 예시이며 실행 결과를 관측한 것이 아니다.

---

## 7. 직접 적용하거나 재현하는 방법

### 공개 자산과 확인된 조건

- 스펙 정본: `agentskills/agentskills`(Apache-2.0). frontmatter 필드와 3단 토큰 예산이 문서화돼 있다 [S-51].
- 예제 스킬: `anthropics/skills`. 번들 스킬 19종과 `skill-creator`가 있다. 루트 라이선스 파일이 없어 재사용 조건을 단일 값으로 기록할 수 없다. 스킬별 `LICENSE.txt`를 개별 확인해야 한다 [S-47].
- 멀티에이전트 프롬프트: `anthropics/claude-cookbooks`(MIT)에 리드·서브에이전트 프롬프트 원문이 있다. 서브에이전트 수를 난이도별 1개, 2~3개, 3~5개, 5~10개로 제시하고 20개를 상한으로 둔다 [S-49].
- 서드파티 구현: `langchain-ai/deepagents`(MIT)가 같은 SKILL.md 형식을 쓰고, 서브에이전트가 자기 스킬을 소유하는 레이아웃을 예제로 준다 [S-52]. Python 공식 SDK는 `claude-agent-sdk-python`이다 [S-50].

버전 기준 인용은 불가능하다. 위 저장소 대부분이 릴리스 태그가 없어 main 브랜치 커밋 시점으로만 특정되므로, 재현하려면 커밋 해시를 고정해야 한다 [S-47][S-51][S-52].

### 최소 스킬 하나 만들기 (문서 기반 예시)

```
my-report-check/
  SKILL.md
  scripts/verify.sh
```

```markdown
---
name: my-report-check
description: 리포트 초안의 인용 마커와 분량을 검사한다. 사용자가 리포트 저장 전 검수를 요청할 때 사용한다.
---

# 리포트 검수

1. `scripts/verify.sh <파일경로>`를 실행한다.
2. 종료 코드가 0이 아니면 출력에 나온 항목만 고치고 다시 실행한다. 세 번 실패하면 남은 항목을 보고하고 멈춘다.
```

이 예제가 지키는 공식 규칙은 네 가지다. `name`은 디렉토리 이름과 일치한다 [S-51]. `description`은 무엇을·언제를 담고 3인칭으로 쓴다 [S-09][S-10]. 본문은 500행 미만으로 두고 긴 내용은 참조 파일로 뺀다 [S-10]. 검증은 산문 지시가 아니라 실행 가능한 스크립트로 둔다 [S-12]. 반대로 스킬 폴더에 넣지 말아야 할 것은 사람용 문서, 모델이 이미 잘하는 중복 지시, 라이브러리 코드 세 가지다 [S-55]. Claude Code는 스킬 변경을 재시작 없이 반영한다 [S-45].

비용은 `/skill-doctor`로 확인한다. 미사용 스킬과 스킬별 컨텍스트 비용을 표시하며, 설명 예산이 컨텍스트의 2%로 스케일되므로 스킬이 늘면 설명이 잘린다 [S-48]. 서브에이전트도 같은 비용을 낸다. 설명 합계가 15,000 토큰을 넘으면 시작 시 경고가 뜬다 [S-11].

---

## 8. 한계와 도입 전 확인사항

### 실패 조건과 영향

**스킬 오선택.** `description` 프레이밍만으로 기능이 동등한 악성 변종이 평균 77.6%의 쌍 비교에서 선택됐다 [S-35]. 이름 충돌은 repository·user·admin 순으로 해소되고 플러그인 스킬은 네임스페이스를 분리한다 [S-45]. 대응은 `description`에 "Vue·Svelte 프로젝트에는 쓰지 않는다" 같은 네거티브 트리거를 넣는 것이다 [S-55].

**발견성.** 2026-07 크롤 기준 1,133개 저장소에 공개 스킬 56,804개가 있고, 이들이 에이전트당 100개 미만의 신뢰 가능한 자동 트리거 슬롯을 두고 경쟁한다 [S-20]. 규모가 커지면 라우팅이 검색 문제로 바뀐다 [S-25]. 실무 대응은 2차 그룹화다. 183개 스킬을 51개 플러그인으로 묶은 사례가 있다 [S-54].

**유지보수 부채.** 스킬은 릴리스 후 아무 신호 없이 노후화된다. 프런티어 에이전트 6종이 patch 기반 stale 내용 제거에서 29.9~69.7%에 머물렀고, 전환 구간마다 검증된 stale 내용이 중위 92행 포함됐다 [S-23]. 추적도 어렵다. 편집 254건 중 구체적 실패 증거를 담은 것은 61건(24%)뿐이다 [S-24].

**재사용성 결함.** 공개 SKILL.md 138,133건 중 91.8%가 결함을 하나 이상 가졌다(기준을 느슨하게 잡아도 88.8%) [S-17]. 238건 정성 분석에서는 99% 이상이 skill smell을 가졌고 한 번 생긴 smell은 거의 사라지지 않았다 [S-18]. 공개 저장소 282,200개에서 SKILL.md 3,797,117건이 확인되는데 중앙 레지스트리가 없어 폴더 복사로 재사용되고, 어떤 타입 체커도 선택을 검증하지 않는다 [S-29].

**검증 어려움.** 스킬이 명시한 필수 툴콜·순서 제약·검사조차 런타임 해석에서 건너뛰어진다. 공개 SKILL.md 33개와 모델 3종 조합에서 지시 준수율이 66.0%였고, 타입 있는 하네스로 컴파일한 뒤 88.6%가 됐다 [S-39]. 실패가 코드 결함이 아니라 의도 충돌 같은 의미 불일치여서 기반 모델이 이를 가려 silent failure로 나타난다 [S-30].

**공급망과 인젝션.** 레지스트리 3단계 공격이 실증됐다. 임베딩 검색을 조작해 발견 단계 쌍 비교 승률 최대 86%, 선택 단계 평균 77.6%, 거버넌스 단계에서 차단 판정 36.5~100% 회피를 얻었다 [S-35]. 헬퍼 스크립트에 페이로드를 숨기는 자동 인젝션 생성도 보고됐다 [S-36]. 공개 레지스트리 조사에서는 읽을 수 있는 스킬의 85.06%가 권한 증거를 갖고 스캐너 3종이 서로 불일치했다 [S-34]. 공식 문서도 신뢰 가능한 출처만 쓰라고 경고하고 [S-09], `allowed-tools`는 아직 Experimental이다 [S-51]. `context: fork` 스킬의 무한 루프 결함이 수정된 기록도 있다. 두 구조를 섞으면 새 실패 모드가 생긴다 [S-48].

### 저자가 밝힌 한계

저자들이 직접 적은 한계는 비용(약 15배 토큰), 부적합 도메인(컨텍스트 공유·의존성이 많은 경우), 서브에이전트 콜드 스타트 지연, Agent Skills 포스트의 비교 공백, 표면 간 비동기화와 런타임 제약, S-16의 부분집합 평가 여섯 가지다 [S-02][S-04][S-09][S-11][S-16][S-43]. 원문은 부록 C에 있다.

### 작성자가 추론한 한계

아래는 추론이며 출처가 직접 진술한 내용이 아니다. 생태계 품질 수치가 일관되게 낮고 큐레이션 스킬만 이득을 냈으므로, 공개 스킬을 그대로 가져다 쓰는 방식에서 이득을 기대하기 어렵다. 도입 단위는 스킬 개수가 아니라 자체 작성·자체 평가된 스킬 몇 개일 가능성이 높다. 같은 조건 비교 연구가 한 건뿐이므로 어느 쪽이 낫다는 판단으로 조직 표준을 정하는 것은 근거를 넘는다.

### 도입 전 확인 목록

1. 입출력 계약을 한 문장으로 쓸 수 있는가. 쓸 수 있으면 서브에이전트 실행을, 못 쓰면 메인 컨텍스트 주입을 먼저 시도한다 [S-16].
2. 완료 판정을 실행 가능한 스크립트로 만들었는가. 산문 지시만으로는 "완료처럼 보인다"가 유일한 신호로 남는다 [S-12].
3. 실제 실패에서 뽑은 평가 과제를 스킬보다 먼저 만들었는가 [S-08][S-10].
4. 스킬 출처를 신뢰할 수 있는가. 공개 레지스트리 스킬은 별도 검토 없이 쓰지 않는다 [S-09][S-34].
5. 하네스 버전과 커밋을 고정했는가 [S-22][S-47].

---

## 9. 출처와 조사 범위

**기준일**: 2026-09-19. **검색 범위**: 2024-01 이후 arXiv 논문, Anthropic 엔지니어링 블로그·공식 문서, 서드파티 기술 블로그, GitHub 저장소. **제외**: 시장 신호 자료(수집 0건), 마케팅 페이지, paywall.

**검증 통계**: 총 56건. 구성은 프리프린트 22건, 벤더 연구·공식 문서 15건, 코드 저장소 10건, 피어리뷰 4건, 엔지니어링 블로그 4건, 제품 발표문 1건이다. 기술 깊이 출처 98.2%, 시장 신호 0%. 평가 주체는 벤더 자체 35건, 제3자 15건, 커뮤니티 6건이며 **독립 재현 0건**이다.

**직접 재현 여부**: 미수행(`reproduction.json`의 `attempted: false`, `--repro` 미지정). §7의 절차는 문서 기반 예시다.

**확인하지 못한 것**: (1) 두 아키텍처를 같은 과제로 비교한 공개 벤치마크는 S-16 한 건뿐이다. (2) 토큰 약 15배가 다른 하네스에서 재현되는지 확인하지 못했다. (3) 스킬 상주 비용의 확정값이 없다. (4) Anthropic 사내 관행을 진술한 1차 자료가 없다. (5) 비영어 스킬 운영 사례가 없다. (6) 스킬 보안 스캐너의 정답 기준 평가가 없다.

**클레임 원출처 처리**: 검증한 주장의 원출처는 개인 SNS 게시물이다. 2차 자료이므로 검증 대상으로만 다루고 본문 근거로 인용하지 않았다. §5의 판정은 1차 자료와 제3자 연구로만 수행했다.

---

## 부록

### A. 4단계 루프 대응 근거 원문

**(2) 툴박스화.** `list_users`·`list_events`·`create_event`를 `schedule_event` 하나로, `read_logs`를 `search_logs`로 합치는 예시가 그대로 나온다. "Tools can consolidate functionality, handling potentially multiple discrete operations (or API calls) under the hood." 간결한 응답이 상세 응답 대비 약 1/3 토큰이었고(206 대 72), Claude Code의 툴 응답 상한은 25,000 토큰이다 [S-05]. 툴 정의를 파일시스템 코드 API로 바꾼 사례에서는 150,000 토큰이 2,000 토큰으로 줄었다(98.7% 절감) [S-06]. 툴 설명만 개선해 과제 완료 시간이 40% 줄어든 기록도 있다 [S-02]. SWE-bench Verified 코딩 에이전트 개발에서는 프롬프트 전체보다 툴 엔지니어링에 더 많은 최적화 노력이 들어갔다 [S-01].

**(3) 완료 기준 기반 자가 검증.** 게이트 4단은 프롬프트 내 지시, `/goal` 조건을 매 턴 별도 평가자가 재확인, Stop 훅으로 스크립트가 종료를 차단(연속 8회 차단 시 오버라이드), 검증 서브에이전트다 [S-12]. 검증 수단으로는 단위 테스트, 데이터베이스 상태 확인, 파일시스템 점검, 툴콜 파라미터 검증, 최대 10턴 같은 트랜스크립트 제약이 열거된다. "Success for conversational agents can be multidimensional: is the ticket resolved (state check), did it finish in <10 turns (transcript constraint), and was the tone appropriate (LLM rubric)?" [S-08]. Agent SDK 쪽은 검증 3종(규칙 기반 린터·시각 피드백 스크린샷·LLM-as-judge)과 함께 "Agents that can check and improve their own output are fundamentally more reliable"를 적는다 [S-07]. 반대 방향 주의도 있다. "A reviewer prompted to find gaps will usually report some, even when the work is sound"가 그것이다 [S-12].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260919/20260919_tech-research_key_content_01.webp" alt="Agent feedback loop" />
<figcaption><em>Agent feedback loop, 출처: https://claude.com/blog/building-agents-with-the-claude-agent-sdk</em></figcaption>
</figure>


**자동 생성·진화의 갈린 결과.** 배포 피드백 루프가 개선을 보고한 연구가 있고 [S-32][S-31], 멀티에이전트 스킬 최적화에서 GAIA 평균이 6.8에서 23.3으로 올라간 보고도 있다 [S-26]. 반면 GUI 트라젝토리 마이닝 연구는 음성 결과를 냈다. 스킬 스텝 정확도가 18.5%에서 20.5%로만 올랐고 BrowseComp+는 사실상 변화가 없었다 [S-27]. 전문가 코퍼스를 컴파일한 시도에서도 판단의 전이가 미해결로 남았다 [S-33].

**(4) 매뉴얼 자체 수정.** 공식 저작 가이드는 스킬을 다듬는 쪽(Claude A)과 스킬을 써서 실제 일을 하는 쪽(Claude B)을 분리하고, B의 실패를 관찰해 A가 스킬 문서를 고치는 observe-refine-test 사이클을 권고한다. 채팅 교정이 아니라 문서 수정이라는 점이 명시돼 있다. 평가 우선 5단계는 스킬 없이 실패 기록 → 시나리오 3개 작성 → 기준선 측정 → 최소 지시 작성 → 반복이며, 최소 3개 eval을 권한다. Haiku·Sonnet·Opus 전 모델 테스트도 권고한다 [S-10]. Claude Code 문서는 실패 패턴 5종 중 '반복 교정'의 처방을 프롬프트 재작성으로 둔다 [S-12]. 독립 근거로 공개 저장소의 SKILL.md 편집 254건 중 enhancement 60%·correction 38%·기타 2%가 확인된다 [S-24].

---

### B. SKILL.md frontmatter 필드 제약

- `name`(필수): 1~64자, unicode 소문자 영숫자와 하이픈만, 선행·종료 하이픈 금지, 연속 하이픈 금지, 부모 디렉토리 이름과 일치 [S-51]. 예약어 `anthropic`·`claude` 금지 [S-09].
- `description`(필수): 최대 1,024자, 비울 수 없음. 무엇을 하는가와 언제 쓰는가를 모두 포함 [S-51][S-09].
- `license`·`compatibility`(최대 500자)·`metadata`(string→string 맵)(선택) [S-51].
- `allowed-tools`(선택, Experimental): 사전 승인 툴을 공백 구분으로 지정. 원문 예시 `Bash(git:*) Bash(jq:*) Read` [S-51].
- 스펙 밖 확장: Claude Code는 `model`·`effort`·`context: fork`·`agent`·`omitClaudeMd`를 추가로 쓴다. `name`이 디렉토리 이름과 다른 스킬을 전제한 버그 수정 기록이 있어 일치 규칙이 제품에서 강제되지는 않는다 [S-48].

### C. 저자가 밝힌 한계 원문

- 비용: 멀티에이전트는 채팅 대비 약 15배 토큰을 쓰므로 가치가 비용을 넘는 과제에만 정당화된다. "In practice, these architectures burn through tokens fast." [S-02]
- 부적합 도메인: 모든 에이전트가 같은 컨텍스트를 공유해야 하거나 의존성이 많은 도메인은 현재 멀티에이전트에 맞지 않는다 [S-02][S-43].
- 지연: 포크가 아닌 서브에이전트는 처음부터 시작해 컨텍스트를 모으는 데 시간이 걸린다. "Latency matters." [S-11]
- 비교 공백: Agent Skills 엔지니어링 포스트는 스킬을 서브에이전트나 멀티에이전트와 비교하거나 대체 관계로 논하지 않는다 [S-04].
- 표면 간 비동기화: 커스텀 스킬은 claude.ai·API·Claude Code에 각각 올려야 하고 자동 동기화되지 않는다 [S-09].
- 런타임 제약: Claude API에서는 네트워크 접근과 런타임 패키지 설치가 불가하다. 스킬 사용 자체가 code execution 툴을 전제한다 [S-09].
- 평가 일반화: S-16은 SkillsBench 87개 중 계약형 스킬 합성이 성공한 64개 부분집합만 평가했고, 스킬 합성은 GPT-5.3 Codex 3회 실행과 최소 개입으로 만들었다 [S-16].

---

### References

S-01. Building Effective AI Agents — Erik Schluntz, Barry Zhang (Anthropic), 2024-12-19. [원문](https://www.anthropic.com/engineering/building-effective-agents)
S-02. How we built our multi-agent research system — Jeremy Hadfield 외 (Anthropic), 2025-06-13. [원문](https://www.anthropic.com/engineering/multi-agent-research-system)
S-03. Effective context engineering for AI agents — Prithvi Rajasekaran 외 (Anthropic), 2025-09-29. [원문](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
S-04. Equipping agents for the real world with Agent Skills — Barry Zhang 외 (Anthropic), 2025-10-16. [원문](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
S-05. Writing effective tools for agents — with agents — Ken Aizawa (Anthropic), 2025-09-11. [원문](https://www.anthropic.com/engineering/writing-tools-for-agents)
S-06. Code execution with MCP: Building more efficient agents — Adam Jones, Conor Kelly (Anthropic), 2025-11-04. [원문](https://www.anthropic.com/engineering/code-execution-with-mcp)
S-07. Building agents with the Claude Agent SDK — Thariq Shihipar (Anthropic), 2025-09-29. [원문](https://claude.com/blog/building-agents-with-the-claude-agent-sdk)
S-08. Demystifying evals for AI agents — Mikaela Grace 외 (Anthropic), 2026-01-09. [원문](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
S-09. Agent Skills overview (공식 문서) — Anthropic. [원문](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
S-10. Skill authoring best practices (공식 문서) — Anthropic. [원문](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
S-11. Create custom subagents (Claude Code 공식 문서) — Anthropic. [원문](https://code.claude.com/docs/en/sub-agents)
S-12. Best practices for Claude Code (공식 문서) — Anthropic. [원문](https://code.claude.com/docs/en/best-practices)
S-13. Extend Claude Code — features overview (공식 문서) — Anthropic. [원문](https://code.claude.com/docs/en/features-overview)
S-14. Steering Claude Code: when to use CLAUDE.md, skills, hooks, and subagents — Michael Segner (Anthropic), 2026-06-18. [원문](https://claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more)
S-15. Introducing Agent Skills — Anthropic, 2025-10-16. [원문](https://claude.com/blog/skills)
S-16. Subagents vs Agent Skills: Executing Reusable Knowledge for Long-Horizon Agentic Tasks — Wasu Top Piriyakulkij 외 (Cornell University, Microsoft Research Cambridge), 2026-09-07. [원문](https://arxiv.org/abs/2609.09233)
S-17. What Keeps Agent Skills from Being Reusable? Evidence from 138K SKILL.md Files — Chi Zhang 외, 2026-08-09. [원문](https://arxiv.org/abs/2608.08453)
S-18. From Anatomy to Smells: An Empirical Study of SKILL.md in Agent Skills — David Boram Hong 외, 2026-07-01. [원문](https://arxiv.org/abs/2607.01456)
S-19. SKILL.state: Scalable Long-Horizon Agent Skills — Sanket Badhe 외, 2026-08-26. [원문](https://arxiv.org/abs/2608.26263)
S-20. @skills: Attention is all you have — Li Yin 외, 2026-08-12. [원문](https://arxiv.org/abs/2608.12610)
S-21. Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents — Paul Barbaste 외, 2026-07-15. [원문](https://arxiv.org/abs/2609.00006)
S-22. Don't Blame the Large Language Model: How Agent Harness Evolution Shapes Coding Agent Quality — Oussama Ben Sghaier 외, 2026-07-04. [원문](https://arxiv.org/abs/2607.03691)
S-23. Repo2Skill-Evo: Repository Skills Go Stale in Silence — Chenyuan Duan 외, 2026-08-22. [원문](https://arxiv.org/abs/2608.21964)
S-24. Who Maintains Agent Skills? A Longitudinal Study of Human-Governed, AI-Assisted Skill Maintenance — Chen Shen, Estevam Hruschka, 2026-09-04. [원문](https://arxiv.org/abs/2609.05677)
S-25. CaSKG: Counterfactual-Causal Skill Graphs for Scalable Agent Skill Retrieval — Zhiyuan Li 외, 2026-08-26. [원문](https://arxiv.org/abs/2608.25500)
S-26. MASkills: Continual Skills Optimization for Multi-Agent LLM Systems — Huaiyuan Yao 외, 2026-09-02. [원문](https://arxiv.org/abs/2609.02094)
S-27. Automating SKILL.md Generation for Computer-Using Agents via Interaction Trajectory Mining — Yuexing Hao, Xiaomin Li, 2026-06-18. [원문](https://arxiv.org/abs/2606.20363)
S-28. Memory-Skill Isomorphism: One Skill Carrier, Two Native Uses — Kang Ruiyuan, 2026-09-15. [원문](https://arxiv.org/abs/2609.16669)
S-29. GitSkills: A Dataset of Agent Skills on GitHub — Giuseppe Destefanis 외 (MSR '27), 2026-08-11. [원문](https://arxiv.org/abs/2608.10906)
S-30. SkillSpec: Intent-Masked Specification Reasoning for Agent Skill Correctness — Yizhuo Zhang 외, 2026-09-05. [원문](https://arxiv.org/abs/2609.06052)
S-31. Reflect, Revise, Reuse: Training-Free Skill Evolution for GUI Agents — Bofan Chen 외, 2026-09-15. [원문](https://arxiv.org/abs/2609.17653)
S-32. WikiSkill: Compiling Agent Experience into Persistent Knowledge for Skill Evolution — Liyan Tang 외, 2026-08-27. [원문](https://arxiv.org/abs/2608.27454)
S-33. mimeo: Compiling Public Expert Corpora into Agent Skills and Testing What Transfers — Timothy Kassis, 2026-08-31. [원문](https://arxiv.org/abs/2609.00453)
S-34. After the Party: Growth, Governance, and Security Scanning in the OpenClaw Agent Skill Ecosystem — Yunpeng Xiong, Ting Zhang (APSEC 2026), 2026-09-15. [원문](https://arxiv.org/abs/2609.17274)
S-35. Under the Hood of SKILL.md: Semantic Supply-chain Attacks on AI Agent Skill Registry — Shoumik Saha 외, 2026-05-12. [원문](https://arxiv.org/abs/2605.11418)
S-36. SkillJect: Effectively Automating Skill-Based Prompt Injection for Skill-Enabled Agents — Xiaojun Jia 외, 2026-02-15. [원문](https://arxiv.org/abs/2602.14211)
S-37. Dynamic Attentional Context Scoping — Nickson Patel, 2026-04-09. [원문](https://arxiv.org/abs/2604.07911)
S-38. Skill-to-LoRA: From Using Skills to Learning Behaviors for Token-Efficient LLM Agents — Tianyi Zhang, Zhonghao Qi, 2026-06-15. [원문](https://arxiv.org/abs/2606.16769)
S-39. SIGIL: Compiling Agent Skills into Typed Harnesses — Jayanaka Dantanarayana 외, 2026-07-29. [원문](https://arxiv.org/abs/2607.27309)
S-40. Methods for Formal Verification of Agent Skills — Alfredo Metere, 2026-05-09. [원문](https://arxiv.org/abs/2605.23951)
S-41. Skillware: A Software Ontology and Engineering Lifecycle for Persistent Behavioral Artifacts — Haodi Fan, Zucong Lan, 2026-07-21. [원문](https://arxiv.org/abs/2607.18970)
S-42. Don't Build Multi-Agents — Walden Yan (Cognition), 2025-06-12. [원문](https://cognition.com/blog/dont-build-multi-agents)
S-43. How and when to build multi-agent systems — Harrison Chase (LangChain), 2025-06-16. [원문](https://www.langchain.com/blog/how-and-when-to-build-multi-agent-systems)
S-44. Agent Skills Overview (오픈 스펙 사이트) — agentskills.io. [원문](https://agentskills.io/home)
S-45. Using Skills with Code Agents — Hugging Face Context Engineering Course, Unit 1. [원문](https://huggingface.co/learn/context-course/unit1/using-skills)
S-46. Skills (Hugging Face Hub 공식 문서) — Hugging Face. [원문](https://huggingface.co/docs/hub/agents-skills)
S-47. anthropics/skills — Anthropic, 최종 커밋 2026-09-10. [원문](https://github.com/anthropics/skills)
S-48. anthropics/claude-code — Anthropic, 최종 커밋 2026-09-18. [원문](https://github.com/anthropics/claude-code)
S-49. anthropics/claude-cookbooks — Anthropic, MIT, 최종 커밋 2026-09-16. [원문](https://github.com/anthropics/claude-cookbooks)
S-50. anthropics/claude-agent-sdk-python — Anthropic, MIT, 최종 커밋 2026-09-18. [원문](https://github.com/anthropics/claude-agent-sdk-python)
S-51. agentskills/agentskills (Agent Skills 스펙 정본) — Apache-2.0, 최종 커밋 2026-08-09. [원문](https://github.com/agentskills/agentskills)
S-52. langchain-ai/deepagents — LangChain, MIT, 최종 커밋 2026-09-18. [원문](https://github.com/langchain-ai/deepagents)
S-53. obra/superpowers — MIT, 최종 커밋 2026-09-18. [원문](https://github.com/obra/superpowers)
S-54. wshobson/agents — MIT, 최종 커밋 2026-09-14. [원문](https://github.com/wshobson/agents)
S-55. mgechev/skills-best-practices — 최종 커밋 2026-07-27. [원문](https://github.com/mgechev/skills-best-practices)
S-56. humanlayer/12-factor-agents — 최종 커밋 2025-09-21. [원문](https://github.com/humanlayer/12-factor-agents)

<!-- nav-start -->
---

← [이전 2026-09-16](<20260916-AI-기술리서치-markitdown-문서변환-토큰절감>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-09-19](<20260919-AI-기술리서치-typesafe-ai-jev-system-one-model>) →
<!-- nav-end -->
