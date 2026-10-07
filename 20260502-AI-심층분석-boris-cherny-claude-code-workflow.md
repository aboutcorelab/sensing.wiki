# Boris Cherny가 X에 공유한 Claude Code 사용 노하우와 개인 설정 — 창시자의 7대 워크플로우 패턴 심층 분석

*📅 2026-05-02 · 🔖 Claude-Code, Boris-Cherny, Anthropic, AI-Coding, Developer-Productivity, CLAUDE.md, Slash-Commands, Subagents, Plan-Mode, MCP*

---

## Executive Summary

본 리포트는 Anthropic의 Claude Code 창시자이자 책임자인 Boris Cherny가 2026년 1월 X(Twitter)에 공개한 13개 트윗 스레드(누적 850만 뷰 이상)와 후속 Threads 게시물, Pragmatic Engineer·Lenny's Newsletter 인터뷰, GitHub 설정 저장소를 종합적으로 분석한 결과를 담는다([Boris Cherny on X — bcherny/status/2007179832300581177](https://x.com/bcherny/status/2007179832300581177); [Lenny's Newsletter](https://www.lennysnewsletter.com/p/head-of-claude-code-what-happens)). 핵심 메시지는 다음 한 문장으로 요약된다. "내 설정은 놀랍게도 vanilla(기본)에 가깝다(My setup might be surprisingly vanilla)." 그러나 본 분석이 밝혀낸 결론은 정반대다. Boris의 'vanilla' 설정은 사실 7대 시스템 패턴이 상호 강화하는 정교한 구조이며, 일반 사용자가 그대로 모방하기에는 여전히 고급 수준이다([XDA Developers — XDA가 직접 검증](https://www.xda-developers.com/set-up-claude-code-like-boris-cherny/)).

상황(Situation)·복잡성(Complication)·해결(Resolution) 구조로 정리하면 다음과 같다. 첫째, 상황은 명확하다. Claude Code는 출시 1년 만에 GitHub 공개 커밋의 약 4%(2026년 3월, 일일 13.5만 건 이상)를 차지하는 규모로 성장했으며([SemiAnalysis](https://newsletter.semianalysis.com/p/claude-code-is-the-inflection-point); [Dylan Patel on X](https://x.com/dylan522p/status/2019490550911766763)), run-rate 수익 $1B를 돌파한 뒤 현재 $2.5B로 상승했다([Lenny's Newsletter](https://www.lennysnewsletter.com/p/head-of-claude-code-what-happens); [thehansindia](https://www.thehansindia.com/tech/from-side-project-to-powerhouse-how-claude-code-fueled-anthropics-rise-1050551)). Anthropic 내부적으로는 엔지니어당 생산성이 약 70% 증가했고 인력은 동시에 3배로 늘었다([developing.dev](https://www.developing.dev/p/boris-cherny-creator-of-claude-code)). 둘째, 복잡성은 도구의 존재만으로는 이러한 성과가 자동 발생하지 않는다는 점이다. Boris는 일일 PR 10-30개를 생산하지만, 이는 단일 도구 사용이 아닌 5개 터미널 + 5-10개 웹 + 모바일 앱을 합쳐 10-15개 세션을 병렬로 운영하는 시스템의 결과다([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny); [SemiAnalysis](https://newsletter.semianalysis.com/p/claude-code-is-the-inflection-point)). 셋째, 해결은 본 리포트가 정리한 7대 패턴이다. 병렬 세션, 멘탈 모델 전환, Opus 모델 + Plan Mode, CLAUDE.md 영구 메모리, 자동화 4종 세트(Slash Commands·Subagents·Hooks·Permissions), MCP 통합, 검증 피드백 루프가 그것이다.

![[아키텍처] What It Is, How We Use It, Industry Repercussions, Microsoft's Dilemma, Why Anthropic Is Winning](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260502/20260502_marketing_architecture_02.webp)
*[아키텍처] What It Is, How We Use It, Industry Repercussions, Microsoft's Dilemma, Why Anthropic Is Winning*
*출처: [Claude Code is the Inflection Point](https://newsletter.semianalysis.com/p/claude-code-is-the-inflection-point)*


![[아키텍처] Promotions to Principal Eng (IC8), how to find side projects and top technical book recommendation](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260502/20260502_marketing_architecture_01.webp)
*[아키텍처] Promotions to Principal Eng (IC8), how to find side projects and top technical book recommendation*
*출처: [Boris Cherny (Creator of Claude Code) On How His Career Grew](https://www.developing.dev/p/boris-cherny-creator-of-claude-code)*


![[인물] Source: METR, SemiAnalysis Tokenomics Team](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260502/20260502_marketing_person_02.webp)
*[인물] Source: METR, SemiAnalysis Tokenomics Team*
*출처: [Claude Code is the Inflection Point](https://newsletter.semianalysis.com/p/claude-code-is-the-inflection-point)*


![[인물] Claude Code creator Boris Cherny on building AI-powered coding tools, parallel agents, and how the engineer's role is evolving in an AI-first world.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260502/20260502_marketing_person_01.webp)
*[인물] Claude Code creator Boris Cherny on building AI-powered coding tools, parallel agents, and how the engineer's role is evolving in an AI-first world.*
*출처: [Building Claude Code with Boris Cherny](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny)*


CEO·마케팅 리더 입장에서 본 리포트의 시사점은 세 가지로 압축된다. 첫째, '도구 자체'보다 '검증 루프'가 결과 품질의 2-3배 차이를 만든다는 Boris의 경험적 진술은 모든 AI 도입 의사결정에 직접 적용된다([howborisusesclaudecode.com](https://howborisusesclaudecode.com/)). 둘째, Anthropic은 PRD를 폐지하고 작동 프로토타입 다수 제작 방식으로 전환했으며, 'Technical Staff Member' 단일 직함 + 무제한 토큰 정책을 유지한다 — 이는 AI 시대 조직 모델의 한 답안이다([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny)). 셋째, Boris의 'CLAUDE.md를 잡으면 모든 미래 세션이 함께 학습한다'는 복리 효과는 엔지니어링을 넘어 마케팅 SOP에도 그대로 차용 가능하다.

## 주요 관심 이슈

본 주제의 관심 이슈는 다섯 가지로 정리된다.

첫째, **Claude Code 시장 점유율 급상승이다.** Menlo Ventures의 2025 State of GenAI 리포트에 따르면 Claude Code는 AI 코딩 시장의 50% 이상을 차지하며, Netflix·Uber·Spotify·Shopify·Ramp·Snowflake·Accenture·Salesforce 등 주요 기업이 이미 채택했다([Lenny's Newsletter](https://www.lennysnewsletter.com/p/head-of-claude-code-what-happens)). 이 추세는 단순한 도구 채택을 넘어 엔지니어링 조직 운영 방식 자체의 변화를 시사한다.

둘째, **'코딩이 해결되었다(coding is solved)'는 가설의 부상이다.** Boris는 "Spotify의 최고 개발자들이 12월 이후 코드를 직접 작성하지 않은 사례"를 직접 인용하며 AI가 소프트웨어 엔지니어링 역할을 근본적으로 변화시켰다고 진단한다([Lenny's Newsletter](https://www.lennysnewsletter.com/p/head-of-claude-code-what-happens)). 이 가설은 과잉 일반화 위험을 안고 있으나, 적어도 Anthropic 내부에서는 일부 팀이 90% 모델 생성 코드로 운영된다는 점이 보고된다([developing.dev](https://www.developing.dev/p/boris-cherny-creator-of-claude-code)).

셋째, **개인 워크플로우의 폭발적 콘텐츠화다.** Boris의 X 스레드는 850만 뷰 이상을 기록했고, 후속 Threads 게시물도 575K 뷰·6.4K 좋아요·219개 댓글을 모았다([Threads — boris_cherny/post/DUMZr4VElyb](https://www.threads.com/@boris_cherny/post/DUMZr4VElyb/im-boris-and-i-created-claude-code-i-wanted-to-quickly-share-a-few-tips-for)). 커뮤니티는 howborisusesclaudecode.com 같은 정리 사이트, GitHub `0xquinto/bcherny-claude` 설정 저장소, paddo.dev·mindwiredai.com 등 십여 개 분석 글을 양산했다.

넷째, **엔지니어 역할 변화다.** Boris는 엔지니어링이 "깊이 있는 집중 작업"에서 "다중 맥락 간 빠른 전환 능력"으로 이동하고 있다고 진단한다([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny)). 그 자신이 일일 PR 10-30개를 생산하며 이를 입증한다. 엔지니어 Daisy의 사례는 한 발 더 나아간다 — 그녀는 주말 동안 "20개 Claude를 동시 오케스트레이션"해 플러그인을 빌드했다([developing.dev](https://www.developing.dev/p/boris-cherny-creator-of-claude-code)).

다섯째, **'개인 도구'에서 '팀 시스템'으로의 전환이다.** Boris는 자신의 트윗에서 명시적으로 ".claude/settings.json은 팀과 공유된다", "CLAUDE.md는 팀 전체가 일주일에 여러 번 기여한다"고 강조한다([X — bcherny](https://x.com/bcherny/status/2007179832300581177)). 이는 Claude Code가 단순한 IDE 보조 도구가 아니라 팀 단위 인프라로 운영되어야 함을 의미한다.

## 배경 1 — Boris Cherny는 누구인가

Boris Cherny는 정통적 CS 학위 경로를 거치지 않은 인물이다. 그는 경제학을 전공하다 중퇴했고, "Programming is just such a practical skill"이라는 철학으로 실전을 통해 성장했다([developing.dev](https://www.developing.dev/p/boris-cherny-creator-of-claude-code)).

그의 Meta(Facebook) 5년은 IC6 → IC7 → IC8(Principal Engineer)로 이어지는 빠른 승진 경력이다. 주요 성과로는 Groups에서 'Chats in Groups' 기능 출시, 'Comet' 마이그레이션(facebook.com의 JavaScript 재작성) 주도, 그리고 도쿄 Instagram 사무소 합류 후 코드베이스의 Python → Hack 마이그레이션이 있다([developing.dev](https://www.developing.dev/p/boris-cherny-creator-of-claude-code)). 그는 또한 'Programming TypeScript'(O'Reilly, 2019) 책의 저자이기도 하다([Amazon — Programming TypeScript](https://www.amazon.com/Programming-TypeScript-Making-JavaScript-Applications/dp/1492037656); [LinkedIn — bcherny](https://www.linkedin.com/in/bcherny/)). 주목할 만한 점은 Boris 본인이 2025년 11월 이후 직접 코드를 작성하지 않고도 일일 10-30개 PR을 보낸다는 것이다([Fortune](https://fortune.com/2026/01/29/100-percent-of-code-at-anthropic-and-openai-is-now-ai-written-boris-cherny-roon/)).

Anthropic 합류는 2024년 9월이다. 매니저 Ben이 그에게 "6개월 후의 모델을 위해 빌드하라"고 조언했고, Boris는 Claude 3.6 모델로 다양한 프로토타입을 만들었다. 흥미롭게도 초기 Claude Code의 프로토타입은 "엔지니어가 듣는 음악을 표시하는 명령행 도구"였다 — 그러나 파일시스템 접근 권한을 부여한 순간 Anthropic 내부에서 들불처럼 확산됐다([developing.dev](https://www.developing.dev/p/boris-cherny-creator-of-claude-code)).

Boris는 한차례 Cursor로 옮겼다가 단 2주 만에 Anthropic으로 복귀했다([Lenny's Newsletter](https://www.lennysnewsletter.com/p/head-of-claude-code-what-happens)). 이는 그의 비전과 Anthropic의 방향성에 대한 강한 확신을 시사한다. 현재 그는 Claude Code 책임자(Head of Claude Code)이며, 본인이 "20-30개 PR을 매일 생성"한다는 점을 공개적으로 밝히고 있다([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny)).

## 심층 분석 1 — 7대 패턴 ①②③: 병렬 세션, 멘탈 모델, 모바일 시작점

### 패턴 1: 병렬 세션 운영

Boris는 자신의 X 스레드에서 가장 먼저 병렬 세션을 언급한다. 정확한 인용은 다음과 같다. "I usually have 5 Claudes running in parallel in my terminal. I number my tabs 1-5, and use system notifications to know when a Claude needs my input"([X — bcherny](https://x.com/bcherny/status/2007179832300581177)). 그는 여기에 더해 claude.ai/code(웹) 5-10개 세션과 iOS 앱까지 합쳐 총 10-15개의 동시 세션을 운영한다([XDA Developers](https://www.xda-developers.com/set-up-claude-code-like-boris-cherny/)).

핵심 운영 원칙은 충돌 방지다. Boris는 "각 로컬 세션이 자체 git checkout을 사용한다"고 명시한다 — 이는 PR 작성 시 충돌을 막고 병렬성의 이점을 극대화하는 방법이다([X — bcherny](https://x.com/bcherny/status/2007179832300581177)). InfoQ는 더 구체적인 한계도 보고한다. "약 10-20%의 원격 세션은 예상치 못한 상황으로 중단된다"는 점이다([InfoQ](https://www.infoq.com/news/2026/01/claude-code-creator-workflow/)). 따라서 중요한 작업은 로컬 우선이 권장된다.

세션 분할 전략은 명확하다. 로컬은 PR 작성, 원격(웹)은 빠른 변경과 짧은 작업, 모바일은 이동 중 트리거에 좋다. 이 분할은 단순한 편의가 아니라 도메인별 최적 환경에 일을 매칭하는 의식적 설계다.

### 패턴 2: 멘탈 모델 전환 — '스케줄링 가능한 용량'

DEV Community 분석은 Boris 워크플로우의 본질을 한 문장으로 포착한다. AI를 '단일 도구'가 아닌 '스케줄링 가능한 용량(schedulable capacity)'으로 취급하는 것이 핵심이다([DEV Community](https://dev.to/with_attitude/how-boris-cherny-builder-of-claude-code-uses-it-and-why-that-should-change-how-you-think-about-173g)). 이 모델에서 각 Claude 세션은 독립적인 작업자이며, 병목은 모델의 처리 속도가 아니라 인간의 '주의 배분(attention allocation)'이다.

이 멘탈 모델의 가장 극단적 사례는 엔지니어 Daisy의 일화다. 그녀는 주말에 "20개 Claude를 동시 오케스트레이션"해 플러그인을 빌드했다([developing.dev](https://www.developing.dev/p/boris-cherny-creator-of-claude-code)). 이는 "수동 코딩 → 에이전트 오케스트레이션"으로의 전환을 보여주는 상징적 사례다.

그러나 이 모델은 양날의 검이다. 10-15개 세션을 동시 운영하려면 컨텍스트 스위칭 비용을 감당할 수 있어야 한다. XDA Developers의 검증 사례에서 저자는 "3-4개 병렬 세션만 운영해도 생산성이 놀라운 수준으로 향상되었다"고 보고한다([XDA Developers](https://www.xda-developers.com/set-up-claude-code-like-boris-cherny/)). 따라서 점진적 확장이 현실적 권고다.

### 패턴 3: 모바일 시작점

Boris의 일과는 책상 앞이 아닌 모바일에서 시작된다. 그는 "9am-6pm 정도 일하고, 출근 전 모바일 앱으로 여러 에이전트를 시작한 뒤, 도착해서 상태 확인·머지·필요시 로컬 편집을 한다"고 공유한다([developing.dev](https://www.developing.dev/p/boris-cherny-creator-of-claude-code)). 이는 시간을 압축하는 의식적 설계다 — 30-60분의 출근 시간을 에이전트 작업 시간으로 변환한다.

## 심층 분석 2 — 7대 패턴 ④⑤: Opus 모델 선택과 Plan Mode 워크플로우

### 패턴 4: 모든 작업에 Opus 4.5 with thinking

Boris의 모델 선택 철학은 직관에 반한다. 정확한 인용은 다음과 같다. "I use Opus 4.5 with thinking for everything. It's the best coding model I've used, and even though it's bigger and slower than Sonnet, since you have to steer it less and it's better at tool use, it is almost always faster than using a smaller model in the end"([X — bcherny](https://x.com/bcherny/status/2007179832300581177)).

이 진술의 핵심은 '단일 출력 속도'가 아니라 '전체 반복 비용'을 최적화한다는 점이다. Substack의 Product with Attitude는 이를 "빠른 잘못된 답변보다 느린 정확한 답변이 전체 비용을 낮춘다"로 해석한다([Product with Attitude](https://karozieminski.substack.com/p/boris-cherny-claude-code-workflow)). DEV Community는 같은 철학을 "Optimize for total iteration cost, not single output speed"로 표현한다([DEV Community](https://dev.to/with_attitude/how-boris-cherny-builder-of-claude-code-uses-it-and-why-that-should-change-how-you-think-about-173g)).

Opus 4.7 출시와 함께 새로운 기능 3종이 추가됐다. Adaptive thinking(고정 할당이 아닌 필요시 사고), Calibrated responses(간단한 질문은 짧게·복잡한 분석은 길게), xhigh effort(새로운 기본 추론 수준)다([howborisusesclaudecode.com](https://howborisusesclaudecode.com/)).

### 패턴 5: Plan Mode → Auto-accept Edits 워크플로우

이 패턴은 Boris의 트윗 중 가장 자주 인용되는 부분이다. 정확한 인용은 다음과 같다. "Most sessions start in Plan mode (shift+tab twice). If my goal is to write a Pull Request, I will use Plan mode, and go back and forth with Claude until I like its plan. From there, I switch into auto-accept edits mode and Claude can usually 1-shot it. A good plan is really important!"([Threads — Boris on Plan mode](https://www.threads.com/@boris_cherny/post/DTBVppIEkdE/most-sessions-start-in-plan-mode-shift-tab-twice-if-my-goal-is-to-write-a-pull)).

키 입력 단축은 명료하다. Shift+Tab 한 번은 auto-accept 모드(권한 프롬프트 없이 파일 편집), Shift+Tab 두 번은 Plan mode(읽기 전용 계획 검토)다([Threads — Auto-accept](https://www.threads.com/@boris_cherny/post/DHeGaenP1zC/5-auto-accept-modeuse-shifttab-to-switch-on-this-mode-where-claude-makes-file-ed)). 이 두 모드를 의식적으로 전환하는 것이 Boris 워크플로우의 핵심 동작이다.

심화 패턴은 '이중 Claude 검토'다. 한 Claude가 계획 초안을 작성하고, 다른 Claude가 'senior engineer 시각으로 결함을 지적'하는 방식이다([Mindwired AI](https://mindwiredai.com/2026/04/14/claude-code-creator-workflow-boris-cherny/)). 이는 단일 LLM의 자기 비평 한계를 다중 세션으로 우회하는 영리한 패턴이다.

Plan Mode의 효과는 정량적으로 검증된다. DEV Community 분석은 Plan Mode가 "40개 의도하지 않은 변경"이라는 실패 시나리오를 예방하고, 명시적 의도와 제약을 강제한다고 평가한다([DEV Community](https://dev.to/with_attitude/how-boris-cherny-builder-of-claude-code-uses-it-and-why-that-should-change-how-you-think-about-173g)).

## 심층 분석 3 — 7대 패턴 ⑥: CLAUDE.md 영구 메모리와 팀 지식 축적

이 패턴이 본 리포트의 핵심이다. Boris의 정확한 인용은 다음과 같다. "The Claude Code team shares a single CLAUDE.md for our whole repo. It's checked into git, and the whole team contributes multiple times a week. The key practice is: Anytime we see Claude do something incorrectly we add it to the CLAUDE.md, so Claude knows not to do it next time"([X — bcherny](https://x.com/bcherny/status/2007179832300581177)).

이 패턴이 강력한 이유는 AI의 본질적 한계인 '망각성'을 외부 메모리(파일 시스템)로 우회하기 때문이다. 매 세션은 초기화되지만, CLAUDE.md는 영속한다. Mindwired AI는 이를 "매 세션마다 초기화되는 모델의 영구 메모리"로 정의한다([Mindwired AI](https://mindwiredai.com/2026/04/14/claude-code-creator-workflow-boris-cherny/)).

운영 메트릭도 구체적이다. InfoQ에 따르면 Boris의 실제 CLAUDE.md 크기는 약 2,500 토큰 수준이다([InfoQ](https://www.infoq.com/news/2026/01/claude-code-creator-workflow/)). 이는 토큰 예산 측면에서 균형 잡힌 운영을 시사한다 — 무한정 비대화시키지 않고, 핵심 규칙만 압축적으로 유지한다.

GitHub Action 통합은 또 다른 핵심이다. Boris는 "코드 리뷰 중 PR에서 @.claude를 태그해 Claude Code GitHub Action으로 학습 내용을 CLAUDE.md에 추가한다"고 공유한다([X — bcherny](https://x.com/bcherny/status/2007179832300581177)). 이는 코드 리뷰를 단순 버그 확인이 아닌 '프로세스 개선 메타 작업'으로 격상시킨다([DEV Community](https://dev.to/with_attitude/how-boris-cherny-builder-of-claude-code-uses-it-and-why-that-should-change-how-you-think-about-173g)).

장기 효과는 복리적이다. Mindwired AI는 "CLAUDE.md 축적으로 시간이 지날수록 시스템이 자동 개선되며, 6개월 후에는 초기 팀보다 오류율이 현저히 낮아진다"고 분석한다([Mindwired AI](https://mindwiredai.com/2026/04/14/claude-code-creator-workflow-boris-cherny/)). 이 자기개선 선순환이 Boris의 워크플로우가 단발성 팁이 아닌 시스템인 이유다.

신규 사용자를 위한 시작점은 명확하다. `/init` 명령으로 초기 CLAUDE.md를 자동 생성한 뒤, 첫 5개 규칙부터 시작하면 된다([XDA Developers](https://www.xda-developers.com/set-up-claude-code-like-boris-cherny/)).

## 심층 분석 4 — 7대 패턴 ⑦: 자동화 4종 세트(Slash Commands · Subagents · Hooks · Permissions)

이 섹션은 Boris의 워크플로우 중 가장 구체적이고 실행 가능한 부분이다. 4종 세트가 상호 보완하며 작동한다.

### Slash Commands

Boris의 인용은 다음과 같다. "I use slash commands for every 'inner loop' workflow that I do many times a day. Commands are checked into git and live in .claude/commands/. Claude and I use a /commit-push-pr slash command dozens of times every day. Include inline bash in commands to precompute context (e.g., git status) and reduce back-and-forth"([X — bcherny](https://x.com/bcherny/status/2007179832300581177)).

GitHub `0xquinto/bcherny-claude` 저장소에 정리된 Boris의 실제 슬래시 명령은 다음과 같다([GitHub — bcherny-claude](https://github.com/0xquinto/bcherny-claude)).

- `/commit-push-pr` — 커밋·푸시·PR 오픈 자동화 (가장 자주 사용)
- `/quick-commit` — 빠른 커밋
- `/test-and-fix` — 테스트 실행 및 오류 수정
- `/review-changes` — 코드 변경사항 검토
- `/worktree` — 병렬 Claude 세션용 git worktree 생성
- `/grill` — 대립적 코드 검토(adversarial review)
- `/techdebt` — 중복/미사용 코드 정리

커뮤니티는 더 고급 명령도 정리했다. `/simplify`(병렬 에이전트 코드 품질), `/batch`(수십 개 에이전트 대규모 마이그레이션), `/loop`(3일까지 반복 작업 스케줄링), `/go`(검증 → 단순화 → PR 자동화), `/focus`(최종 결과만 표시), `--worktree` 플래그가 그 예다([howborisusesclaudecode.com](https://howborisusesclaudecode.com/)).

### Subagents

Boris의 인용은 다음과 같다. "Similar to slash commands, I think of subagents as automating the most common workflows that I do for most PRs. I use a few subagents regularly: code-simplifier simplifies the code after Claude is done working, verify-app has detailed instructions for testing Claude Code end to end, and so on"([X — bcherny](https://x.com/bcherny/status/2007179832300581177)).

GitHub 저장소에 정리된 Boris의 서브에이전트는 6종이다([GitHub — bcherny-claude](https://github.com/0xquinto/bcherny-claude)).

- `code-simplifier` — Claude 작업 완료 후 코드 단순화
- `code-architect` — 아키텍처 설계 검토
- `verify-app` — 애플리케이션 엔드투엔드 테스트
- `build-validator` — 빌드 검증
- `oncall-guide` — 프로덕션 이슈 진단
- `staff-reviewer` — 회의론적 검토자(skeptical reviewer) 역할

DEV Community는 이를 "코딩 = 파이프라인(spec → draft → simplify → verify), 각 단계마다 다른 에이전트"로 정리한다([DEV Community](https://dev.to/with_attitude/how-boris-cherny-builder-of-claude-code-uses-it-and-why-that-should-change-how-you-think-about-173g)). 이는 단순 병렬화가 아니라 '전문화된 역할 분업'이다.

### Hooks (PostToolUse)

Boris의 인용은 다음과 같다. "I use a PostToolUse hook to format Claude's code. Claude usually generates well-formatted code out of the box, and the hook handles the last 10% to avoid formatting errors in CI later"([X — bcherny](https://x.com/bcherny/status/2007179832300581177)).

paddo.dev에 정리된 그의 실제 훅 명령은 단순하다. `bun run format || true`다([paddo.dev](https://paddo.dev/blog/how-boris-uses-claude-code/)). 매처는 `Write|Edit`로 설정되어 있어 파일 쓰기·편집 후 자동으로 포매터가 실행된다.

![[아키텍처] Boris Cherny shared his workflow for the tool he built. The setup is surprisingly vanilla. The philosophy is worth studying.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260502/20260502_marketing_architecture_03.webp)
*[아키텍처] Boris Cherny shared his workflow for the tool he built. The setup is surprisingly vanilla. The philosophy is worth studying.*
*출처: [How the Creator of Claude Code Uses Claude Code](https://paddo.dev/blog/how-boris-uses-claude-code/)*


### Permissions

Boris의 가장 명확한 입장은 권한 우회 거부다. 그의 인용은 다음과 같다. "I don't use --dangerously-skip-permissions. Instead, I use /permissions to pre-allow common bash commands that I know are safe in my environment, to avoid unnecessary permission prompts. Most of these are checked into .claude/settings.json and shared with the team"([X — bcherny](https://x.com/bcherny/status/2007179832300581177)).

이 입장은 보안 측면에서 중요한 함의를 갖는다. AI 에이전트의 자율성을 확장하면서도 명시적 안전 경계를 유지하는 모델이다. `.claude/settings.json`이 git에 체크인되어 팀과 공유된다는 점은 '팀 단위 보안 거버넌스'가 가능함을 의미한다.

### MCP 통합

자동화 4종 세트는 MCP(Model Context Protocol) 서버 통합으로 외부 도구와 연결된다. Boris의 인용은 다음과 같다. "Claude Code uses all my tools for me. It often searches and posts to Slack (via the MCP server), runs BigQuery queries to answer analytics questions (using bq CLI), grabs error logs from Sentry, etc."([X — bcherny](https://x.com/bcherny/status/2007179832300581177)).

paddo.dev는 이를 "Slack/BigQuery/Sentry를 .mcp.json에 구성해 팀 공유"로 정리한다([paddo.dev](https://paddo.dev/blog/how-boris-uses-claude-code/)). 즉, MCP 서버 정의도 git에 체크인되어 팀 전체가 동일한 통합을 자동으로 받는다. 이는 '환경 차이로 인한 설정 불일치' 문제를 근본적으로 해결한다.

## 심층 분석 5 — Boris의 가장 중요한 원칙: 검증 피드백 루프

본 리포트가 가장 강조하고 싶은 부분이다. Boris는 자신의 트윗 마지막에 가장 강한 진술을 남긴다. 정확한 인용은 다음과 같다. "The single most important thing for getting great results out of Claude Code: give Claude a way to verify its work. This looks different per domain. For code, this is tests and build commands. For web apps, this is browser testing (e.g. with the Claude Chrome extension). Giving Claude a feedback loop like this 2-3xs the quality of the final result"([X — bcherny](https://x.com/bcherny/status/2007179832300581177)).

이 진술의 핵심 키워드는 "2-3xs the quality"다. 검증 인프라가 없으면 AI 결과는 '그럴듯하지만 신뢰 불가'한 카테고리로 전락하고, 검증 인프라가 있으면 결과 품질이 2-3배 향상된다. 이는 정량적이고 검증 가능한 주장이다.

도메인별 검증 방법은 다음과 같이 정리된다([paddo.dev](https://paddo.dev/blog/how-boris-uses-claude-code/)).

| 도메인 | 검증 방법 |
|--------|-----------|
| 코드 | 테스트 스위트 + 빌드 명령 (npm test, cargo test 등) |
| 웹앱 | 브라우저 테스팅 (Claude Chrome 확장으로 UI 자동 테스트) |
| 모바일 | 휴대폰 시뮬레이터 |
| 데이터/분석 | BigQuery 쿼리 결과 검증 |

`verify-app` 서브에이전트의 핵심 동작은 '검증 통과 전까지 작업을 완료로 표시하지 않는' 패턴이다([Mindwired AI](https://mindwiredai.com/2026/04/14/claude-code-creator-workflow-boris-cherny/)). 이는 단순 자동화가 아니라 '책임 있는 자율성'을 구현하는 게이트키퍼다.

DEV Community는 이를 "AI 신뢰성의 기초 = 전문화 도구 + 외부 메모리 + 사전 계획 + 책임 있는 팀 통합 + 검증 루프"로 정리한다([DEV Community](https://dev.to/with_attitude/how-boris-cherny-builder-of-claude-code-uses-it-and-why-that-should-change-how-you-think-about-173g)). 다섯 요소 중 하나라도 빠지면 시스템이 허약해진다는 의미다.

## 심층 분석 6 — 일반 사용자가 따라할 수 있는 실용 팁

Boris의 워크플로우 전체가 압도적으로 보일 수 있다. 그러나 시작점은 단순하다. Mindwired AI가 정리한 '즉시 시작 3단계'는 다음과 같다([Mindwired AI](https://mindwiredai.com/2026/04/14/claude-code-creator-workflow-boris-cherny/)).

**Step 1 — CLAUDE.md 생성 (15분 투자)**: 프로젝트 루트에서 `/init` 명령으로 초기 파일을 생성한 뒤, 첫 5개 규칙부터 시작한다. 이후 Claude가 실수할 때마다 한 줄씩 추가한다.

**Step 2 — Plan Mode 습관화**: 매 세션 시작 시 Shift+Tab을 두 번 눌러 Plan mode로 진입한다. 계획에 동의한 후 Shift+Tab을 한 번 더 눌러 auto-accept edits로 전환한다.

**Step 3 — 첫 슬래시 명령 구현**: 일일 3회 이상 반복하는 작업을 `.claude/commands/`에 저장한다. Boris의 `/commit-push-pr`을 출발점으로 삼는 것이 좋다.

이후 점진적 확장이 권장된다.

**Step 4 — 병렬 세션 점진 확장**: 1개에서 시작해 익숙해진 뒤 3-5개로 확장한다. XDA Developers 검증 사례에서 저자는 "3-4개 병렬 세션만 운영해도 생산성이 놀라운 수준으로 향상되었다"고 보고한다([XDA Developers](https://www.xda-developers.com/set-up-claude-code-like-boris-cherny/)).

**Step 5 — 검증 루프 표준화**: 최소 1개의 자동 테스트 명령을 CLAUDE.md에 명시한다. 예: "PR 작성 후 반드시 `npm test` 실행 후 통과 확인".

**초보자 함정 회피**: `--dangerously-skip-permissions` 사용을 절대 피한다. `/permissions`로 안전한 명령을 사전 허용하는 방식이 표준이다.

**터미널 환경 최적화**: Boris와 팀이 권장하는 터미널은 Ghostty다 — 빠른 렌더링이 강점이다([Threads — 팀 팁](https://www.threads.com/@boris_cherny/post/DUMZr4VElyb/im-boris-and-i-created-claude-code-i-wanted-to-quickly-share-a-few-tips-for)). `/statusline` 명령으로 컨텍스트 사용량과 git 브랜치를 가시화하면 다중 세션 운영 시 인지 부하를 줄일 수 있다.

**고급 팁**: 음성 받아쓰기로 더 풍부한 프롬프트를 작성한다. 키보드보다 음성이 더 길고 자연스러운 컨텍스트 전달에 유리하다.

## 전략적 인사이트 — 마케팅·조직 관점의 시사점

Boris의 워크플로우는 엔지니어링을 넘어 마케팅·조직 운영에도 직접적인 시사점을 갖는다.

**인사이트 1 — '도구 마케팅' 모델의 변화**: Anthropic은 PRD를 폐지하고 '수십 개의 작동하는 프로토타입' 방식으로 제품을 검증한다([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny)). 이는 마케팅 캠페인에도 적용 가능하다 — 기획서보다 작동 가능한 프로토타입(랜딩 페이지·MVP 광고)이 의사결정을 가속한다.

**인사이트 2 — 무제한 토큰 정책의 역발상**: Anthropic은 팀을 저예산으로 운영하되, 엔지니어에게 무제한 토큰을 제공해 더 나은 AI 제품을 만든다([Lenny's Newsletter](https://www.lennysnewsletter.com/p/head-of-claude-code-what-happens)). 마케팅 적용: 인력 추가 채용 대신 AI 도구 무제한 사용을 제공하면 단위 인당 산출이 비약적으로 증가할 수 있다.

**인사이트 3 — 창시자가 직접 X에 사용 사례를 공유하는 마케팅 효과**: Boris의 X 스레드는 850만 뷰 + 무료 PR 효과를 만들었다. 이는 전통적 광고 캠페인 대비 압도적 ROI다. 시사점: CEO·창업자가 '내가 우리 제품을 어떻게 사용하는가'를 공개적으로 진솔하게 공유하는 것이 가장 강력한 마케팅 자산이 될 수 있다.

**인사이트 4 — 'agentic search'의 단순함의 미학**: Pragmatic Engineer 인터뷰에서 Boris는 충격적인 사실을 공개한다. Claude Code의 'agentic search'는 사실상 단순한 glob과 grep이며, 팀이 시도한 로컬 벡터 데이터베이스와 재귀형 모델 기반 인덱싱은 단순한 문자열 검색에 미치지 못했다([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny)). 시사점: AI 시대일수록 '단순한 도구가 효과적'일 수 있다는 역설.

**인사이트 5 — 'Technical Staff Member' 단일 직함 + PM/데이터사이언티스트도 코딩하는 문화**: Anthropic 모든 직원이 동일한 직함을 사용한다([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny)). 시사점: AI 시대 조직은 '전문화된 직군 분리'보다 '경계 없는 협업'이 성과를 낸다.

**인사이트 6 — 코드 리뷰 의견 → 린트 규칙 자동화 패턴**: Boris는 Meta에서 동일한 코드 리뷰 의견이 3-4회 반복되면 린트 규칙으로 자동화하는 패턴을 정착시켰다([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny); [developing.dev](https://www.developing.dev/p/boris-cherny-creator-of-claude-code)). 마케팅 적용: 동일한 캠페인 피드백이 3-4회 반복되면 SOP·체크리스트로 자동화한다.

**인사이트 7 — 'CLAUDE.md 패턴'의 마케팅 SOP 차용**: 모든 캠페인 회고를 가칭 `CAMPAIGN.md`에 누적하면 다음 캠페인이 자동으로 학습한다. 이는 Boris의 '6개월 후 오류율 현저 감소'를 마케팅 영역에 재현하는 방식이다.

## 리스크 — 과잉 의존, 보안, 정확성 한계

Boris 워크플로우의 강점은 분명하지만 리스크도 동반한다. 본 리포트는 6가지 리스크와 대응을 정리한다.

**리스크 1 — 과잉 병렬화의 인지 부담**: 10-15개 세션 동시 운영은 주의 분산 비용을 동반한다. 초보자에겐 권장되지 않는다. **대응**: 1개부터 시작해 점진 확장하고, 자기 한계를 파악한 뒤 정착시킨다.

**리스크 2 — 권한 우회 문화의 위험**: 일부 사용자는 `--dangerously-skip-permissions`로 시작한다. Boris는 명시적으로 이를 거부한다([X — bcherny](https://x.com/bcherny/status/2007179832300581177)). **대응**: `/permissions` + `.claude/settings.json` 팀 공유, sandboxing 활용으로 명시적 안전 경계를 유지한다.

**리스크 3 — CLAUDE.md 비대화로 인한 토큰 한도 압박**: Boris 본인은 약 2,500 토큰 수준으로 유지한다([InfoQ](https://www.infoq.com/news/2026/01/claude-code-creator-workflow/)). **대응**: 정기적 리팩토링, 핵심 규칙만 유지, 영역별 분리(`docs/CLAUDE.md`, `frontend/CLAUDE.md` 등).

**리스크 4 — 검증 부재 시 환각 위험**: '신뢰할 수 있는 자율성'은 검증 인프라가 전제다. **대응**: 도메인별 자동 검증 명령을 CLAUDE.md에 명시하고, `verify-app` 같은 서브에이전트를 표준화한다.

**리스크 5 — 원격 세션 10-20% 중단의 클라우드 의존성 한계**([InfoQ](https://www.infoq.com/news/2026/01/claude-code-creator-workflow/)). **대응**: 로컬과 원격 세션의 균형을 유지하고, 중요 작업은 로컬 우선으로 운영한다.

**리스크 6 — '코딩이 해결되었다'는 메시지의 과잉 일반화 위험**: Spotify 사례 한 건이 모든 도메인에 일반화될 수는 없다. **대응**: 도메인·복잡도·도메인 특수성별로 적용 범위를 신중히 평가하고, 특히 보안·금융·의료 등 규제 도메인은 검증 인프라를 강화한다.

## 결론 + Call-to-Action

본 리포트의 결론은 네 가지다.

**결론 1**: Boris의 'vanilla' 설정은 사실 시스템 사고의 결과다. '커스터마이징 적게'와 '시스템 정교함'은 모순되지 않는다 — 핵심 패턴 7개가 상호 강화하면 추가적인 커스터마이징이 불필요해진다.

**결론 2**: 7대 패턴(병렬·멘탈 모델·Opus + Plan Mode·CLAUDE.md·자동화 4종 세트·MCP·검증)은 분리되지 않는 단일 시스템이다. 한 패턴만 도입하면 효과가 제한적이며, 패턴 간 상호작용에서 복리 효과가 발생한다.

**결론 3**: 도구 자체보다 '검증 루프'가 결과 품질의 2-3배 차이를 만든다([X — bcherny](https://x.com/bcherny/status/2007179832300581177)). AI 도입의 핵심 KPI는 '도입률'이 아닌 '검증 인프라 성숙도'여야 한다.

**결론 4**: AI 시대 조직은 '단일 직함 + 작동 프로토타입 우선 + 무제한 토큰' 모델로 수렴한다. Anthropic의 사례는 한 가지 답안일 뿐이지만, 기존의 '직군 분리 + PRD 우선 + 비용 통제' 모델보다 압도적 산출을 만들어낸다.

### Call-to-Action

**개인 개발자**: 오늘 당장 `/init`으로 CLAUDE.md를 생성하고 Plan Mode를 습관화한다. 1주일 후 슬래시 명령 1개를 추가한다. 1개월 후 서브에이전트 1개와 PostToolUse 훅을 도입한다.

**엔지니어링 리더**: 팀 단위 CLAUDE.md, `.claude/settings.json`, `.mcp.json`을 git에 체크인해 공유한다. 분기 단위로 검증 루프를 표준화하고, OKR에 'CLAUDE.md 누적 규칙 수'와 'PostToolUse 훅 적용 비율'을 포함한다.

**CMO·마케팅 리더**: 'CLAUDE.md 패턴'을 마케팅 SOP에 차용한다. 모든 캠페인 회고를 `CAMPAIGN.md`에 누적해 다음 캠페인이 자동 학습하도록 설계한다. 또한 창업자가 직접 X에 사용 사례를 공유하는 마케팅 채널을 검토한다.

**CEO**: Anthropic의 'PRD 폐지 + 작동 프로토타입 + 무제한 토큰' 모델을 자사 제품 개발에 적용 가능한지 검토한다. 단, 보안·규제 도메인은 검증 인프라를 강화한 변형을 도입한다.

마지막 메시지는 Boris의 트윗 첫 문장이다. "There is no one correct way to use Claude Code: we intentionally build it in a way that you can use it, customize it, and hack it however you like"([X — bcherny](https://x.com/bcherny/status/2007179832300581177)). 자신만의 시스템을 실험·축적하는 것이 본질이다.

---

## 참고 자료

### 1차 소스 (Tier 0 — Boris 본인 발화)

- [Boris Cherny on X — bcherny/status/2007179832300581177](https://x.com/bcherny/status/2007179832300581177) — Claude Code 설정 13개 트윗 스레드 (850만 뷰)
- [Boris Cherny on Threads — Claude Code 팀 팁](https://www.threads.com/@boris_cherny/post/DUMZr4VElyb/im-boris-and-i-created-claude-code-i-wanted-to-quickly-share-a-few-tips-for) — 팀 소싱 팁 후속 게시
- [Boris Cherny on Threads — Auto-accept mode](https://www.threads.com/@boris_cherny/post/DHeGaenP1zC/5-auto-accept-modeuse-shifttab-to-switch-on-this-mode-where-claude-makes-file-ed) — Shift+Tab 모드 설명

### 1차 코드 자료 (Tier 2 — GitHub)

- [GitHub — 0xquinto/bcherny-claude](https://github.com/0xquinto/bcherny-claude) — Boris 설정 커뮤니티 정리(commands · agents · settings)

### 주요 인터뷰 (Tier 1)

- [Lenny's Newsletter — Head of Claude Code: What happens after coding is solved](https://www.lennysnewsletter.com/p/head-of-claude-code-what-happens)
- [Pragmatic Engineer — Building Claude Code with Boris Cherny](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny)
- [developing.dev — Boris Cherny On How His Career Grew](https://www.developing.dev/p/boris-cherny-creator-of-claude-code)
- [XDA Developers — I set up Claude Code the way its creator does](https://www.xda-developers.com/set-up-claude-code-like-boris-cherny/)

### 기술 분석 (Tier 2-3)

- [InfoQ — Inside the Development Workflow of Claude Code's Creator](https://www.infoq.com/news/2026/01/claude-code-creator-workflow/)
- [Mindwired AI — 7 Workflow Secrets](https://mindwiredai.com/2026/04/14/claude-code-creator-workflow-boris-cherny/)
- [paddo.dev — How the Creator of Claude Code Uses Claude Code](https://paddo.dev/blog/how-boris-uses-claude-code/)
- [DEV Community — How Boris Cherny Uses It](https://dev.to/with_attitude/how-boris-cherny-builder-of-claude-code-uses-it-and-why-that-should-change-how-you-think-about-173g)
- [Product with Attitude — How Boris Cherny Uses Claude Code](https://karozieminski.substack.com/p/boris-cherny-claude-code-workflow)
- [howborisusesclaudecode.com](https://howborisusesclaudecode.com/) — 87개 팁 커뮤니티 정리
- [Boris Cherny — LinkedIn](https://www.linkedin.com/in/bcherny/)

<!-- nav-start -->
---

← [이전 2026-04-23](<20260423-AI-심층분석-samsung-agent-identity>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-05-04](<20260504-AI-심층분석-claude-code-dev-team-agentic-product>) →
<!-- nav-end -->
