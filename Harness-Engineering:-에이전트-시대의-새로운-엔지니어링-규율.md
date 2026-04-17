**AI 에이전트의 성능을 결정하는 변수는 이제 모델이 아니라 모델을 둘러싼 "Harness"이다.** 2026년 2월 OpenAI가 공식 엔지니어링 블로그에서 "Harness Engineering"이라는 용어를 명시적으로 사용하면서, [Madplay](https://madplay.github.io/en/post/harness-engineering) 지난 3년간 현장에서 축적되어 온 실천 지식이 독립된 엔지니어링 규율(discipline)로 승격되었다. Harness Engineering은 LLM(모델)을 "실제로 일하는 에이전트"로 변환시키는 스캐폴딩 레이어 전체 — 툴 인터페이스, 컨텍스트 관리, 메모리, 플래닝 루프, 샌드박스, 검증 피드백, 관측 인프라 — 를 설계·구현하는 공학 영역이다. METR의 실험은 **동일한 모델이 harness만 바꿔도 벤치마크 성능이 최대 6배까지 벌어진다**는 사실을 보여주었고, [Anthropic](https://www.anthropic.com/engineering) [Alexlavaee](https://alexlavaee.me/blog/meta-harness-automated-agent-optimization/) Claude Code가 출시 9개월 만에 $1B ARR에 도달하고 그 소스코드가 약 **51만 줄**에 달한다는 사실은 harness가 결코 얇은 래퍼가 아님을 증명한다. 본 보고서는 한국 IT 기업 CEO 관점에서 (1) 이 개념이 왜 등장했는지, (2) 무엇으로 구성되는지, (3) 어디에 어떻게 적용되고 있는지, (4) 한국 기업이 어떻게 대응해야 할지를 1차 자료 기반으로 심층 정리한다.

---

## 1부. 배경: 왜 Harness Engineering이 등장했는가

### 1.1 Prompt → Context → Harness로의 패러다임 이동

AI 에이전트 개발의 중심 추상화는 3년 주기로 한 단계씩 위로 올라가고 있다. **2022–2023년은 Prompt Engineering의 시대**였다. ChatGPT 초기, "좋은 질문을 잘 쓰는 기술"이 곧 AI 활용 역량이었고, 단일 호출(single-turn)의 결과 품질을 문구 설계로 최적화하는 것 [Milvus](https://milvus.io/blog/harness-engineering-ai-agents.md) 이 핵심 과제였다. **2024년 중반부터 Context Engineering으로 중심축이 이동**했다. 2025년 6월 18일 Shopify CEO Tobi Lütke가 X에 "I really like the term 'context engineering' over prompt engineering" [Simon Willison](https://simonwillison.net/2025/jun/27/context-engineering/) 이라고 포스팅했고, 일주일 후 6월 25일 Andrej Karpathy가 이를 강하게 인용하며 정의했다.

> "Context engineering is the delicate art and science of filling the context window with just the right information for the next step." [X](https://x.com/karpathy/status/1937902205765607626?lang=en)
> — Andrej Karpathy, X post, 2025년 6월 25일 (조회수 230만)

Karpathy는 같은 글에서 **context engineering 자체도 "전체의 한 조각(one small piece)"에 불과하다고 명시**했다. 그는 "individual LLM calls를 coordinate하는 non-trivial software의 두꺼운 레이어(thick layer)"가 그 위에 얹혀야 한다고 주장 [X](https://x.com/karpathy/status/1937902205765607626?lang=en) 하며, 그 레이어의 구성요소로 **문제를 제어흐름으로 분해, 컨텍스트 패킹, 적절한 모델로의 디스패치, 검증 UX, 가드레일, 보안, 평가(evals), 병렬성, 프리페치** 등을 열거했다. 이것이 바로 현재 Harness Engineering이라고 불리는 영역의 원형 스케치였다.

**2025년 말–2026년 초, "Harness Engineering"이라는 용어가 공식화**되었다. 결정적인 분기점은 세 가지 사건이다.

첫째, **OpenAI가 2026년 초 "Harness engineering: leveraging Codex in an agent-first world"라는 공식 포스트**를 게시했다(openai.com/index/harness-engineering/). OpenAI 내부 팀이 Codex 에이전트로 **약 100만 라인의 프로덕션 제품을 5개월 만에, 사람이 직접 작성한 코드 0줄로** 구축한 경험담 [Daily.dev +2](https://app.daily.dev/posts/harness-engineering-leveraging-codex-in-an-agent-first-world-py6m8jwm4) 이었다. [Milvus](https://milvus.io/blog/harness-engineering-ai-agents.md) Ryan Lopopolo는 이렇게 정리했다. *"실패했을 때 해법은 절대 '더 열심히 시도한다'가 아니었다. 진보의 유일한 방법은 Codex가 일을 하도록 만드는 것이었고, 사람은 매번 '어떤 capability가 빠져 있는가, 그리고 그것을 에이전트에게 어떻게 읽을 수 있고 강제 가능한 방식으로 만들어줄 것인가'라고 물었다."* [OpenAI](https://openai.com/index/harness-engineering/) [Harness Engineering](https://harness-engineering.ai/blog/agent-harness-complete-guide/) 이 포스트는 "discipline이 코드가 아니라 scaffolding에서 드러난다"는 도발적 명제와 함께 **Harness Engineering을 고유명사로 박았다**.

둘째, **LangChain이 2026년 3월 10일 "The Anatomy of an Agent Harness"를 발표**(Vivek Trivedy)하며 공식을 못박았다. *"**Agent = Model + Harness.** If you're not the model, you're the harness."* [Builder.io](https://www.builder.io/blog/agent-harness) 그리고 "Claude Code의 소스가 유출되었을 때 51만 2천 줄이었다. 그 코드가 바로 harness다" [LangChain](https://blog.langchain.com/your-harness-your-memory/) 라고 적었다.

셋째, **Martin Fowler의 2026년 4월 글 "Harness engineering for coding agent users"** 가 소프트웨어 엔지니어링 주류 커뮤니티에 이 용어를 각인시켰다.

### 1.2 왜 프롬프트와 컨텍스트만으로는 충분하지 않았는가

패러다임 이동의 압력은 세 방향에서 왔다.

**첫째, long-horizon 과제의 등장.** METR의 2025년 3월 논문 *"Measuring AI Ability to Complete Long Tasks"* (Kwa, West 외, arXiv:2503.14499)가 "50%-task-completion time horizon"이라는 개념을 제안했다. 이는 모델이 50% 신뢰도로 완수할 수 있는 인간 전문가 기준 과제 소요시간 [Epoch AI](https://epoch.ai/benchmarks/metr-time-horizons) 을 말한다. [arXiv +2](https://arxiv.org/html/2503.14499v1) METR 측정에 따르면 **이 horizon은 2019년 이래 약 7개월마다 두 배씩 증가**해 왔고 [METR](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/) [METR](https://metr.org/research/) 2024년 이후 가속되고 있다. [arXiv](https://arxiv.org/abs/2503.14499) [AI Digest](https://theaidigest.org/time-horizons) Claude 3.7 Sonnet은 약 50분, [arXiv](https://arxiv.org/abs/2503.14499) 2026년 1월 GPT-5.1 Codex Max는 **약 3시간**, 2027년 2월경에는 약 16시간 수준으로 외삽된다. [Substack](https://empiricrafting.substack.com/p/are-we-there-yet-evaluating-metrs) 과제가 분 단위에서 시간 단위로 확장되면, 단일 프롬프트로는 절대로 관리할 수 없는 **계획, 기억, 오류 복구, 중간 검증**이 필수가 된다.

**둘째, 툴 사용과 멀티스텝 추론의 취약성.** Daily Dose of DS의 Avi Chawla는 이 현상을 정확히 포착했다. *"ReAct 루프, 몇 개의 툴, 잘 쓴 시스템 프롬프트만 있으면 데모에서는 놀랄 만큼 잘 된다. 그러나 과제가 10단계 이상을 요구하는 순간부터 무너진다 — 모델은 3단계 전에 무엇을 했는지 잊고, 툴 호출은 조용히 실패하고, 컨텍스트 윈도우는 쓰레기로 찬다. 문제는 모델이 아니다. **모델 주변의 모든 것**이다."* [Daily Dose of DS](https://blog.dailydoseofds.com/p/the-anatomy-of-an-agent-harness)

**셋째, 벤치마크 수준의 실증.** Stanford의 "Meta-Harness" 논문(arXiv:2603.28052, 2026년 3월)은 **동일 모델의 harness만 바꾸면 동일 벤치마크에서 6배의 성능 차이**가 발생한다고 보고했다. [Alexlavaee](https://alexlavaee.me/blog/meta-harness-automated-agent-optimization/) CORE-Bench에서 Claude Opus 4.5는 generic scaffold로 42%, Claude Code harness로 78%였다. [Medium](https://medium.com/@adambaitch/the-model-vs-the-harness-which-actually-matters-more-59dd3116bb31) Terminal Bench 2.0에서 LangChain DeepAgents는 모델을 바꾸지 않고 harness 교체만으로 top-30 밖에서 top-5로 점프했다. [Nxcode](https://www.nxcode.io/resources/news/harness-engineering-complete-guide-ai-agent-codex-2026) Sayash Kapoor(HAL/CORE-Bench)는 "같은 모델이 scaffold를 바꾸면 정확도가 두 배가 된다면, scaffold 선택이 매우 중요하다는 뜻이 분명해진다" [Anthropic](https://www.anthropic.com/engineering)  [Medium](https://medium.com/@adambaitch/the-model-vs-the-harness-which-actually-matters-more-59dd3116bb31) 고 결론내렸다. [Medium](https://medium.com/@adambaitch/the-model-vs-the-harness-which-actually-matters-more-59dd3116bb31)

### 1.3 용어의 기원: METR·EleutherAI부터 산업 표준어까지

"Harness"라는 단어는 새로운 것이 아니다. **EleutherAI의 `lm-evaluation-harness`(2021~)** 가 평가 프레임워크로서 harness라는 용어의 뿌리 중 하나다. 이후 **METR은 "scaffold"를 즐겨 썼고**, 실제로 2025년 3월 METR의 time-horizon 논문이 "AI agents (consisting of an AI model and a scaffold)"라는 공식을 명시했다. [arXiv](https://arxiv.org/html/2503.14499v1) METR의 Vivaria 평가 플랫폼에서는 ReAct, Triframe, Claude Code, Codex 등 여러 scaffold를 갈아끼우며 동일 모델을 비교한다. [METR +3](https://metr.org/time-horizons/) 학술/안전 연구권에서는 "scaffolding", 산업 현장에서는 점차 **"harness"**가 선호되기 시작했고, 2025년 말~2026년 초에 완전히 주류 용어로 자리잡았다.

용어의 시맨틱 분리는 arXiv 2603.05344의 정의가 깔끔하다. *"Scaffolding은 첫 프롬프트 전에 에이전트를 구성하는 것에 관한 것이고, harness는 그 이후 벌어지는 모든 일 — 툴 디스패치, 컨텍스트 압축, 안전 불변식 강제, 턴 간 상태 영속화 — 에 관한 것이다."* 즉 **scaffolding은 정적 아키텍처, harness는 런타임 오케스트레이션**에 방점이 있다.

### 1.4 폭발적 확산: Devin부터 Claude Code까지

용어보다 실물이 먼저였다. **2024년 3월 12일 Cognition의 Devin** 이 공개되며 "shell + code editor + web browser를 자율적으로 사용하는 AI 소프트웨어 엔지니어" [SiliconANGLE](https://siliconangle.com/2024/03/12/cognition-launches-devin-generative-ai-powered-coding-engineer/) 라는 개념이 처음 대중화됐고 [VentureBeat](https://venturebeat.com/ai/cognition-emerges-from-stealth-to-launch-ai-software-engineer-devin) SWE-Bench 13.86%라는 당시 SOTA를 달성했다. [Cognition +2](https://cognition.ai/blog/introducing-devin) **2024년 10월 Anthropic의 Computer Use**, **2024년 12월 Google Project Mariner**, **2025년 1월 OpenAI Operator**, **2025년 2월 Anthropic Claude Code**, [Wikipedia](https://en.wikipedia.org/wiki/Claude_(language_model)) **2025년 3월 Manus**, **2025년 5월 OpenAI Codex 클라우드 에이전트/Google Jules**, **2025년 7월 ChatGPT Agent**, **2025년 9월 Replit Agent 3**, **2025년 10월 Cursor 2.0 Composer** — 18개월 사이에 대형 "에이전트 제품"이 연이어 출시되었다. Claude Code는 **2025년 11월 $1B 연간 환산 매출(ARR)**에 도달했고(Fortune·Shawn Kanungo 분석), **유출된 소스는 약 51.2만 줄**이었다. [LangChain](https://blog.langchain.com/your-harness-your-memory/) 에이전트 제품의 가치 대부분이 모델이 아니라 harness 위에 축적되어 있음이 가격표로 증명된 순간이다.

### 1.5 주요 인사들의 관점

- **Andrej Karpathy(전 OpenAI/Tesla)**: 2025년 여름 YC AI Startup School "Decade of Agents" 강연과 Dwarkesh 팟캐스트(2025년 10월 18일)에서 "2025는 에이전트의 해가 아니다. 2025–2035가 에이전트의 10년이다"라고 단언했다. 각 "9"의 신뢰도를 추가하는 것이 기하급수적으로 어렵다는 테슬라 자율주행의 "march of nines" 유비를 그대로 적용한다. [Medium](https://medium.com/@ben_pouladian/andrej-karpathy-on-software-3-0-software-in-the-age-of-ai-b25533da93b6)
- **Simon Willison**: 2025년 6월 27일 자기 블로그에 context engineering 용어 전환을 문서화했고, [Simon Willison](https://simonwillison.net/2025/jun/27/context-engineering/) Claude Code 출시 후 harness 설계에 대한 실증적 분석을 지속 발표했다.
- **Hamel Husain & Shreya Shankar(UC Berkeley)**: Maven 인기 강좌 *"AI Evals For Engineers & PMs"*(OpenAI·Anthropic·Google·Meta 등에서 2,000명 이상 수강) [MIT Rising Stars](https://risingstars-eecs.mit.edu/participants/shreya-shankar/) 에서 "프롬프트만으로는 안 된다 — 체계적 평가, 오류 분석, trace-level 디버깅" [Aakash Gupta](https://www.news.aakashg.com/p/hamel-shreya-podcast-2) 을 가르친다. Shankar의 *"Who Validates the Validators?"* (CHI/UIST 2024)는 LLM-judge의 품질을 사람 선호와 정렬시키는 방법론으로 harness 평가의 표준 참고문헌이 되었다.
- **Walden Yan(Cognition)**: 2025년 6월 12일 *"Don't Build Multi-Agents"* 에서 "context engineering이 에이전트를 만드는 엔지니어의 #1 업무" [Cognition](https://cognition.ai/blog/dont-build-multi-agents) 라고 선언 [Cognition](https://cognition.ai/blog/dont-build-multi-agents) 했다. [Medium](https://medium.com/@maureesewilliams/the-agent-architecture-wars-why-two-ai-giants-completely-disagree-on-multi-agent-systems-d19a53364200)
- **Harrison Chase(LangChain)**: "소프트웨어에서는 코드가 앱을 설명하지만, AI에서는 trace가 앱을 설명한다"는 정식화를 반복.

---

## 2부. Harness Engineering의 정의와 구성요소

### 2.1 "Agent = Model + Harness"의 정확한 의미

LangChain(Vivek Trivedy, 2026.3.10)의 정의가 현재 가장 엄밀하다.

> "A harness is every piece of code, configuration, and execution logic that isn't the model itself. A raw model is not an agent. But it becomes one when a harness gives it things like state, tool execution, feedback loops, and enforceable constraints." [langchain](https://blog.langchain.com/the-anatomy-of-an-agent-harness/)

즉, **harness = 모델을 제외한 모든 것**이다. 구체적으로는 (a) 시스템 프롬프트, (b) 툴·스킬·MCP 서버와 그 설명, (c) 번들된 인프라(파일시스템, 샌드박스, 브라우저), (d) 오케스트레이션 로직(서브에이전트 스폰, 핸드오프, 모델 라우팅), (e) 결정론적 실행을 위한 훅/미들웨어(컴팩션, 컨티뉴에이션, lint 체크) [langchain](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) 를 포함한다. [Martin Fowler](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html) **모델은 천장을 정하고, harness는 그 천장에 얼마나 가까이 도달하는지를 결정한다**(METR). [Medium](https://medium.com/@adambaitch/the-model-vs-the-harness-which-actually-matters-more-59dd3116bb31)

Anthropic은 같은 개념을 더 보수적으로 표현한다. 2024년 12월 *"Building Effective Agents"* 에서 workflows(사전 정의된 코드 경로로 orchestrate)와 agents(LLM이 자신의 프로세스와 툴 사용을 동적으로 지시)를 구분 [Anthropic](https://www.anthropic.com/research/building-effective-agents)  [Anthropic](https://www.anthropic.com/news/building-effective-agents) 한 뒤, "augmented LLM = LLM + retrieval + tools + memory"를 기본 빌딩 블록 [Medium](https://medium.com/@vasundra.srinivasan/building-effective-ai-agents-a-practical-application-92e1e1537f64) 으로 제시 [Anthropic](https://www.anthropic.com/research/building-effective-agents) 한다.

### 2.2 Harness의 10대 구성요소

실제 프로덕션 에이전트에서 반복되는 주요 구성요소를 정리하면 다음과 같다.

**(1) Tool Use / MCP 인프라** — 모델에게 "손"을 달아주는 레이어다. Anthropic이 2024년 11월 제안한 **Model Context Protocol(MCP)** 이 2025년 중반 이후 사실상 표준이 되어 Microsoft, Google, AWS가 모두 채택했다. 최신 패턴은 고정된 툴 목록 대신 **bash + code execution이라는 범용 툴**을 주고 모델이 즉석에서 자신의 툴을 합성하게 하는 것 [LangChain](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) 이다( [Humanlayer](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents) LangChain). [anthropic](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)

**(2) Context Management** — "context rot"(Chroma 연구): 컨텍스트가 찰수록 모델 품질이 떨어진다. [Substack](https://hugobowne.substack.com/p/ai-agent-harness-3-principles-for) 해법은 (a) **compaction** — 윈도우가 차면 오래된 내용을 요약/오프로드, [anthropic](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk) (b) **tool-call offloading** — 툴 출력의 head/tail만 보존하고 전체는 디스크 저장, [LangChain](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) (c) **progressive disclosure** — 스킬 front-matter만 로드, (d) **dynamic retrieval** — 필요할 때만 신선한 정보 주입. [Parallel Web Systems](https://parallel.ai/articles/what-is-an-agent-harness) Anthropic Claude Code의 `claude-progress.txt` 세션 핸드오프 패턴이 대표적 사례다. [ZenML](https://www.zenml.io/llmops-database/long-running-agent-harness-for-multi-context-software-development)

**(3) Memory Systems** — 세 층위로 구분된다. (a) **working context**(즉시적·휘발성), (b) **session state**(진행 로그, progress.txt, git), (c) **long-term/episodic memory**(벡터 DB, 지식 베이스, 자동 주입되는 `AGENTS.md`/`CLAUDE.md`). [Letta](https://www.letta.com/blog/benchmarking-ai-agent-memory) [Parallel Web Systems](https://parallel.ai/articles/what-is-an-agent-harness) Letta의 Sarah Wooders: *"memory isn't a plugin, it's the harness."* [LangChain](https://blog.langchain.com/your-harness-your-memory/) Sierra는 이를 **Agent Data Platform(ADP)** [Sierra](https://sierra.ai/blog/agent-os-2-0) 이라는 독립 제품으로 상용화했다. [Sierra](https://sierra.ai/blog/agent-os-2-0)

**(4) Planning & Task Decomposition** — **ReAct 루프(reason → tool → observe → repeat)** 가 지배적 패턴. **Plan-Execute / orchestrator-worker** 는 목표를 플랜 파일로 분해해 체크오프. Anthropic이 카탈로그화한 5가지 패턴: prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer. [Simon Willison](https://simonwillison.net/2024/Dec/20/building-effective-agents/) [Medium](https://medium.com/@vasundra.srinivasan/building-effective-ai-agents-a-practical-application-92e1e1537f64) 중요한 실천적 팁은 **플랜을 디스크에 파일로 저장**하여 컴팩션에도 살아남게 하는 것이다.

**(5) Feedback Loops & Error Recovery** — Martin Fowler의 분류가 표준이 되고 있다. **Guides(feedforward)** — 에이전트가 움직이기 전에 유도하는 규칙/컨벤션/템플릿; **Sensors(feedback)** — 행동 후 관찰해 자기 수정(tests, linters, LSP 오류, LLM-as-judge). [Martin Fowler](https://martinfowler.com/articles/harness-engineering.html) 각각 **computational**(결정론적·빠름)과 **inferential**(LLM 기반·느림)로 재분류된다. [Martin Fowler +2](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html) Claude Code 제작자 Boris Cherny: "검증 툴이 품질을 2–3배 개선한다." [Substack](https://nextsignalprediction.substack.com/p/decode-the-buzzword-why-harness-engineering) [Decodingai](https://www.decodingai.com/p/agentic-harness-engineering)

**(6) Evaluation Harness** — 에이전트 harness와는 별개인 독립 계층. Princeton HAL, OpenHarness(HKUDS), `lm-evaluation-harness`, Terminal Bench 2.0, HUD, Inspect AI. Hamel Husain의 핵심 원칙: **오류 분석이 개발 시간의 60–80%**를 차지해야 하며, [Hamel's Blog](https://hamel.dev/blog/posts/evals-faq/) 일반 메트릭(ROUGE, BERTScore)보다 binary pass/fail LLM-as-judge와 코드 assertion이 우월하다. [Hamel](https://hamel.dev/blog/posts/evals-faq/evals-faq.pdf)

**(7) Sandboxing / 실행 환경** — 에이전트 코드를 로컬에서 실행하는 것은 안전하지 않고 규모가 안 난다. [LangChain](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) 주요 제품: **E2B**(Firecracker microVM, cold start ~150ms, Apache-2.0, Fortune 100 중 88% 가입), **Modal**(gVisor, GPU 강점), [Better Stack](https://betterstack.com/community/comparisons/best-sandbox-runners/) **Daytona**(27–90ms start, 2026년 2월 $24M Series A), **Fly.io Sprites**, Cloudflare Sandbox, Vercel Sandbox. Devin은 전용 VM "Devbox", Cursor Background Agent는 원격 VM, GitHub Copilot Coding Agent는 **GitHub Actions runner**를 샌드박스로 활용한다.

**(8) System Prompts** — harness 우선순위 스택의 최상단. OpenAI Codex의 엄격한 순서: server system message → tool definitions → developer instructions → user instructions(cascading `AGENTS.md`, 32 KiB 한도) → conversation history. [Daily Dose of DS](https://blog.dailydoseofds.com/p/the-anatomy-of-an-agent-harness) `AGENTS.md`는 *"table of contents that points to docs/"* [OpenAI](https://openai.com/index/harness-engineering/) 로 기능한다. [Thoughts on Systems](https://www.emilsit.net/t/2026/02/openai-harness-engineering/)

**(9) State Management** — 가장 원시적인 형태는 while-loop + 메시지 히스토리. 더 정교한 방식은 **LangGraph의 typed state**(graph node 사이를 reducer와 함께 흐르는 typed dict), [Daily Dose of DS](https://blog.dailydoseofds.com/p/the-anatomy-of-an-agent-harness) 파일시스템 + git 기반 영속화, 크래시-후-재개를 위한 checkpointing. Claude Code의 서브에이전트는 격리된 컨텍스트에서 돌고 결과만 요약해 부모에 돌려준다.

**(10) Observability / Tracing / Logging** — 모든 모델 호출, 툴 호출, 지연, 토큰 비용, 중간 추론을 추적한다. 주요 플랫폼: **LangSmith**(LangChain 네이티브, SaaS), **Langfuse**(MIT 오픈소스, 월 1200만 SDK 다운로드), **Braintrust**(Perplexity·Airtable·Replit 고객), [Braintrust](https://www.braintrust.dev/articles/langfuse-alternatives-2026) **Arize Phoenix/AX**(OpenTelemetry 네이티브), **Humanloop**(Duolingo·Gusto). 2026년 3월 Stanford Meta-Har [Alexlavaee](https://alexlavaee.me/blog/meta-harness-automated-agent-optimization/) ness 논문은 **optimizer에게 scalar score나 summary가 아닌 raw trace를 주면 정확도가 15.4pp 상승**함을 실증했다 — "요약은 진단 신호를 파괴한다."

### 2.3 Prompt / Context / Harness Engineering의 스코프

포함 관계로 정리된다: **prompt(한 턴) ⊂ context(한 실행) ⊂ harness(전체 수명주기)**.

- **Prompt Engineering**: 단일 교환의 표현·예제·구조 최적화.
- **Context Engineering**: 매 호출마다 모델이 보는 것의 관리 — 검색, 컴팩션, 문서 로딩, 히스토리 압축. Cognition: "에이전트를 만드는 엔지니어의 #1 업무".
- **Harness Engineering**: 전체 실행 환경 설계 — 사용 가능한 툴, 검증 로직, 아키텍처 제약, 피드백 루프, 상태, 샌드박스. [Milvus](https://milvus.io/blog/harness-engineering-ai-agents.md) **Harness Engineering은 context engineering과 tool orchestration을 포괄한다.**

### 2.4 Anthropic "Building Effective Agents" 3대 원칙 (2024.12.19)

Erik Schluntz & Barry Zhang이 제시한 세 가지 구현 원칙이 harness 설계의 바이블로 통용된다.

1. **단순성을 유지하라**. 프레임워크를 기본으로 쓰지 말고 LLM API를 직접 호출해서 시작하라.
2. **투명성을 우선시하라**. 에이전트의 플래닝 단계를 명시적으로 노출하라.
3. **Agent-Computer Interface(ACI)를 세심하게 설계하라**. 툴 문서와 테스트에 공을 들여라.

> "Find the simplest solution possible, and only increase complexity when needed."

### 2.5 Cognition "Don't Build Multi-Agents" 2대 원칙 (2025.6.12)

Walden Yan이 제시한 반(反)멀티에이전트 테제.

1. **"Share context, and share full agent traces, not just individual messages."**
2. **"Actions carry implicit decisions, and conflicting decisions carry bad results."**

Flappy Bird 예시: 서브에이전트 1은 Mario 스타일 배경을, 서브에이전트 2는 엉뚱한 스타일 새를 만들어 합치면 스타일 충돌. 원본 task를 공유해도 서브에이전트들은 각자 다른 암묵적 가정 위에서 움직인다. **단일 스레드 선형 에이전트가 기본**이고, 컨텍스트가 넘치면 **전용 요약 LLM(파인튜닝된 소형 모델)** 으로 압축하라는 권고. 같은 날 Anthropic이 "How We Built Our Multi-Agent Research System"을 발표해 90% 개선을 주장한 것과 긴장 관계에 있다. 종합 해석(LangChain): **read-heavy·parallelizable 업무(리서치)에는 멀티에이전트, write-heavy·coherence-critical 업무(코딩)에는 단일 에이전트**가 맞다.

### 2.6 Harness-Aware RL Training

모델과 harness가 **공진화**하는 단계에 진입했다. 핵심 아이디어: **추론 시에 돌아가는 바로 그 harness 안에서 모델을 학습시킨다**. 대표 사례:

- **Cursor Composer 2** ("Improving Composer through real-time RL"): Cursor harness 내부에서 RL — 같은 툴, 같은 시스템 프롬프트, 같은 파일 컨텍스트. Self-summarization 기법으로 최종 결과 보상이 요약 체인의 모든 토큰으로 흐른다. 프로덕션 실시간 상호작용으로 real-time RL.
- **Moonshot Kimi K2.5**: RL로 "Agent Swarm" 코디네이터 학습.
- **Chroma Context-1**: 20B 모델을 "self-editing context"로 학습 — 검색한 문서를 가지치기해 추가 검색을 위한 공간 확보.
- **Shopify Sidekick**: GRPO 강화학습으로 프로덕션 에이전트 학습.
- **Agent Lightning**(arXiv:2508.03680): 프레임워크 무관하게 RL 학습을 통합하는 LightningRL.
- **HarnessLLM**(arXiv:2511.01104): 버그를 노출시키는 테스트 harness 코드를 생성하도록 학습.

**시사점**: 모델은 특정 harness에 최적화되고, harness는 특정 모델의 강점을 살리도록 진화한다. **모델-harness 결합(lock-in)은 새로운 플랫폼 해자(moat)** 가 될 수 있다.

### 2.7 "Harness Engineer" 직무의 등장

Sierra는 *"Meet the AI Agent Engineer"*(2024)를 공개 게시해 새 직무를 명시적으로 광고했다. Anthropic, OpenAI, Cognition, Harvey, Decagon, Glean, Replit이 "Agent Engineer", "Applied AI Engineer", "Forward-Deployed Engineer" 타이틀로 활발히 채용 중이며, 요구 스킬은 (a) LLM API와 프롬프트에 대한 깊은 직관, (b) 분산시스템·오케스트레이션 경험, (c) 평가 설계와 데이터 파이프라인 감각, (d) 프로덕션 관측·보안 이해의 교집합이다. **전통적인 ML 엔지니어와 백엔드/플랫폼 엔지니어 사이의 하이브리드 포지션**이 구조적으로 형성되고 있다.

---

## 3부. 적용 사례 심층 분석

### 3.1 코딩 에이전트

#### Claude Code (Anthropic, 2025.2)
**아키텍처**: 단일 스레드 master loop(내부 코드명 `nO`)와 `h2A` real-time steering queue. 핵심 패턴은 단순하다 — `while(tool_call) { execute → feed → repeat }`. **한 번에 하나의 서브에이전트 분기만 허용**하여 디버깅 가능성 유지. **툴**: Bash(위험도 분류를 가진 persistent shell), View/Read(기본 ~2000줄), Glob, Grep(벡터 DB/임베딩 대신 regex 선택 — Anthropic의 의도적 결정), Edit(외과적 패치), Write/Replace, Task 서브에이전트. 2025년 9월 **Claude Agent SDK**로 리브랜딩되어 외부에 공개. **컨텍스트 전략**: 영구 프로젝트 메모리 `CLAUDE.md`, 자동 컴팩션, filesystem-as-context(큰 파일은 bash grep/tail로 처리), 2025년 10월 포스트 *"Effective harnesses for long-running agents"* 가 공개한 `claude-progress.txt` 세션 핸드오프 패턴, 전 구간 브라우저 검증을 위한 Puppeteer MCP. **철학**: *"Trust the model; engineer the harness."* 2025년 11월 **Advanced Tool Use** 업데이트로 Tool Search Tool(`defer_loading`)과 코드 실행 기반 오케스트레이션을 위한 Programmatic Tool Calling 추가.

#### Cursor Composer / Agent Mode
**2025년 10월 29일 Cursor 2.0**은 자체 MoE 모델 **Composer**를 공개했다 — "hundreds of thousands of concurrent sandboxed coding environments"에서 RL로 학습. 에이전트-우선 UI로 **최대 8개 병렬 에이전트**가 git worktree/원격 VM으로 격리. **툴**: 파일 R/W, 코드베이스 전역 시맨틱 검색(자체 임베딩), grep, 터미널, 네이티브 브라우저 검증. Best-of-N: 같은 프롬프트를 여러 모델에 돌려 최선택. Composer는 약 **250 tok/s** 속도로 대부분 턴을 30초 내 완료, "유사 지능 모델보다 4배 빠르다"고 주장. 2026년 4월 **Cursor 3**는 전용 Agents 창, Design Mode(UI 요소 클릭), seamless local↔cloud handoff 추가.

#### Devin (Cognition Labs)
**클라우드 Brain(stateless 모델/오케스트레이션) + 세션별 Devbox VM**(shell, browser, code editor). **Devin 2.0**(2025.4)은 에이전트-네이티브 IDE, 병렬 Devin, Interactive Planning, **DeepWiki** 자동 인덱싱(약 2시간 주기로 아키텍처 다이어그램·소스 링크 갱신) 추가. **2026년 3월 Managed Devins**는 코디네이터 Devin이 각자의 VM을 가진 자식 Devin에게 범위가 분명한 서브태스크를 위임 — 단일 스레드 도그마의 실용적 완화. **Scout / Ask Devin**: DeepWiki MCP와 Ask Devin이 세션 전 코드베이스 탐색·컨텍스트 스코핑 담당. **Playbooks**: 반복 작업용 재사용 시스템 프롬프트.

#### GitHub Copilot Coding Agent
**Workspace**는 2024년 4월 프리뷰로 등장했다가 2025년 5월 30일 sunset. 후속 **Copilot Coding Agent**(GA 2025.9)는 GitHub Issue에 Copilot을 assignee로 지정하면 secure GitHub Actions runner에서 비동기 실행, draft PR로 commit push, agent session 로그 노출. **Branch protections과 CI 승인이 기본 가드레일** — GitHub-native control plane이 harness 보안 레이어다. **VS Code Agent Mode**(GA 2025.2.6)는 multi-file 편집·터미널·self-heal 루프와 MCP 지원. **Universe 2025 AgentHQ**는 Claude·Codex 등 외부 에이전트를 오케스트레이션하고 `AGENTS.md` 기반 Plan Mode 추가.

#### SWE-agent (Princeton)
NeurIPS 2024 논문(arXiv:2405.15793)의 핵심 기여는 **Agent-Computer Interface(ACI)** 개념 — "LM 에이전트는 새로운 유형의 end user이므로 사람용 UI가 아닌 LM용 커스텀 인터페이스가 필요하다." 커스텀 커맨드(`open`, `scroll_up/down`, `goto`, `find_file`, `search_dir`, `search_file`, `edit`)와 통합 linter(문법 깨진 편집 차단). **GPT-4 Turbo로 SWE-Bench 12.5% 달성**(RAG 베이스라인 3.8% 대비). ACI 기여분만 +10.7pp. 2025년 7월 Mini-SWE-Agent는 **100줄 파이썬으로 SWE-Bench Verified 65%**.

#### OpenHands (All-Hands AI, 구 OpenDevin)
ICLR 2025 논문(arXiv:2407.16741). **Event Stream 아키텍처**: 중앙 state = Actions와 Observations의 연대기 이벤트 스트림. `User → Agent → LLM → Action → Runtime → Observation → Agent`. 에이전트는 단순한 `step(state) → action` 함수. **Runtime**: Docker 샌드박스 내부에 bash, Jupyter/IPython, BrowserGym Playwright Chromium. 기본 에이전트 **CodeAct** — 툴 사용을 실행 가능한 코드 액션으로 통합. **V1 SDK**(2025.11)는 4개 패키지로 분리(SDK/Tools/Workspace/Server), event-sourced 불변 상태로 리플레이·복구 가능. **SWE-Bench Verified 77.6%**(자체 harness), MIT 라이선스, GitHub 6.86만 star.

#### Aider
**Repo-Map**: tree-sitter로 추출한 클래스/함수 시그니처 트리를 파일 의존성 그래프 PageRank로 랭킹해 매턴 LLM에 전송. `--map-tokens`로 크기 조정(기본 1k). **Edit formats**: `whole`(전체 재작성), `diff`/`editblock`(SEARCH/REPLACE 블록, GPT-4o 기본), `udiff`(unified diff, GPT-4 Turbo), `diff-fenced`(Gemini) — **모델별로 벤치마크 신뢰도에 따라 포맷 선택**. **Architect/Editor 모드**(2024.9.26): 2-모델 분할 — Architect가 자유롭게 해법 추론, Editor가 편집 포맷으로 변환. "o1-preview Architect + Deepseek Editor"가 SOTA를 세웠다. 모든 편집이 attribution과 함께 git 커밋으로 남는다. **aider 코드의 약 70%가 aider 스스로 작성**.

#### Cline
**Plan & Act 이중 모드**. Plan 모드는 read-only — 파일 읽기, grep, 논의 가능하지만 수정·명령 실행 불가(전용 `plan_mode_respond` 툴로 사용자 승인 유도). Act 모드는 R/W·실행. 모드 전환 시 전체 대화 히스토리 보존. **모드별 분리 모델**(`planActSeparateModelsSetting`) — 추론 모델(o1, R1, Gemini 2.5 Pro)을 Plan에, 코딩 모델(Sonnet)을 Act에 자주 쌍지음. **철학**: "Frontload context, cultivate mutual understanding, then act" — 쓰기 툴 보류로 사고와 실행의 구조적 분리.

#### Replit Agent 3 (2025.9.10)
세션별 Docker 컨테이너 + 번들 Postgres·storage. 오케스트레이션: **Mastra**(TypeScript 에이전트 프레임워크) + **Inngest**(durable execution) — 워크플로우 성공률 80%→96%. **Self-healing test loop**: 코드 작성 → 실행 → Playwright로 라이브 브라우저 구동 → 오류 식별 → 패치 → 재실행. Computer-Use 모델 대비 3× 빠르고 10× 저렴, 자율성 성공률 90% 주장. Max Autonomy 세션 최대 200분. **Agent-builds-agents**: 사용자가 특화 에이전트(Slack/Telegram 봇) 생성 가능.

#### OpenAI Codex (클라우드 에이전트, 2025.5.16)
**codex-1**(SWE-튜닝된 o3) 구동. 각 태스크가 격리된 리눅스 컨테이너에서 실행, **기본값으로 인터넷 비활성화**(선택적 활성화). 1~30분 태스크, 터미널 로그·테스트 출력을 evidence로 인용. `AGENTS.md`로 리포지토리 내비·테스트·컨벤션 학습. 서피스: 웹(chatgpt.com/codex), Codex CLI(오픈소스 Rust), VS Code/JetBrains/Xcode 확장, macOS/Windows 앱. 2026년 2월 **App Server** 아키텍처로 모든 서피스가 harness 공유, GPT-5.3-Codex 및 Cerebras 호스팅 **GPT-5.3-Codex-Spark**(약 15× 더 빠름) 출시. Git worktrees로 단일 리포지토리 다중 에이전트 병렬화, Skills, Automations(이슈 트리아지, CI/CD), in-app 브라우저, 태스크당 2~4개 구현 variant 생성.

#### Google Jules (2024.12 Labs → 2025.5.19 public beta)
각 태스크마다 **Google Cloud VM**에 리포지토리 클론. Gemini 2.5 Pro → 2026년 Gemini 3 Pro. `assign-to-jules` 라벨 붙은 GitHub Issue가 트리거 → Jules가 플랜 생성 → 사용자 승인 → 실행·테스트·diff → PR 오픈. **Audio changelogs**(커밋 음성 요약), 병렬 태스크, 중간 plan steer 가능. 2025년 10월 Jules Tools CLI. 코드는 학습에 **사용되지 않음**.

#### Amp (Sourcegraph)
CLI-우선 에이전트. **세 가지 모드**: `smart`(Claude Opus 4.6, GPT-5.4 등 SOTA), `rush`(Haiku 4.5 빠른 과제), `deep`(GPT-5.4 확장 추론). Task 툴이 서브에이전트를 격리 환경에 스폰(병렬 스캐폴딩). **Sourcegraph의 코드 그래프** 기반 시맨틱 검색 — 심볼·참조·의존성 트리. `AGENTS.md` 프로젝트 메모리. 스레드가 서버 측 ampcode.com/threads에 저장되며 팀 워크스페이스에서 포크 가능.

### 3.2 범용 에이전트

#### OpenAI Operator (2025.1.23) → ChatGPT Agent (2025.7.17)
**Operator**는 **CUA(Computer-Using Agent)** 모델 — GPT-4o 비전 + GUI 상호작용 RL — 로 "화면, 마우스, 키보드"라는 보편 인터페이스 사용. 루프: **Perception → Reasoning → Action**. 민감 행동(로그인, CAPTCHA, 결제)은 사용자 확인. 프롬프트 인젝션 감지용 **별도 monitor 모델**(내부 평가 recall 99%). 2025년 5월 o3 Operator로 업그레이드. **ChatGPT Agent**(2025.7.17)는 Operator + Deep Research + ChatGPT를 **가상 컴퓨터**를 공유하는 단일 에이전트 시스템으로 통합. 툴: 비주얼 브라우저, 텍스트 브라우저, Python/터미널, 파일/API. BrowseComp 68.9%, WebArena 65.4%, Humanity's Last Exam 41.6%(병렬 전략으로 44.4%).

#### Anthropic Computer Use (2024.10.22)
Claude 3.5 Sonnet v2 베타 API 기능. **데스크탑-와이드**(브라우저만이 아님). 세 툴: `computer_20241022`(스크린샷·클릭·타이핑·스크롤), `bash`, `text_editor`. 2025년 11월 `computer_20251124`는 zoom 액션 추가. 레퍼런스 구현이 VNC 데스크탑 Docker 컨테이너로 배포. **OSWorld 14.9%**(스크린샷 단독)로 출시 당시 경쟁자 대비 2배. Anthropic 프레이밍: *"지금까지 LLM 개발자는 툴을 모델에 맞췄다. 이제 모델이 툴에 맞출 수 있다."* Simon Willison과 Rehberger는 출시 직후 프롬프트 인젝션 취약점을 공개 — 보안 면에서 여전히 미성숙 영역.

#### Manus (Butterfly Effect/Monica.im, 2025.3.6)
싱가포르 법인, **멀티에이전트 아키텍처** — 중앙 executor가 브라우저·데이터분석·코딩 특화 서브에이전트를 조율. 자체 프론티어 모델 없이 **Anthropic Claude + 파인튜닝된 Alibaba Qwen** 조합. 비동기 클라우드: 태스크 할당 → 백그라운드 실행 → 결과 반환. GAIA에서 OpenAI Deep Research 상회 주장. 2025년 3월 11일 Alibaba와 제휴해 중국 버전은 Qwen 사용. DeepSeek급 바이럴을 일으켰고 초대 코드가 수천 달러에 재판매. 비평가들은 "타인의 모델 위의 영리한 harness"라고 평가하며, 실전 테스트에서 분석형 과제는 강하나 실무형 과제에는 약함을 지적.

#### Google Project Mariner / Gemini 2.5 Computer Use
**Mariner**(2024.12, I/O 2025 업데이트)는 DeepMind 실험적 브라우저 에이전트, 원래 Chrome 확장 → 클라우드 VM. Gemini 2.0 → 2.5 Pro. 루프: **Observe → Plan → Act**(DOM + 스크린샷 → 액션 그래프 → Chrome 샌드박스 실행). **Teach & Repeat**(한 번 시연하면 에이전트가 재생), **최대 10개 태스크 병렬 실행**, AI Mode(Search)와 Gemini 앱 통합(AI Ultra $250/월). WebVoyager 83.5%. **Gemini 2.5 Computer Use**(2025.10)는 Gemini API/AI Studio/Vertex AI를 통해 `computer_use` 툴로 노출되는 특화 모델.

### 3.3 엔터프라이즈 / 버티컬 에이전트

#### Sierra (Bret Taylor & Clay Bavor)
고객 대면 브랜드 에이전트(CX·commerce·voice). **Agent OS**는 모듈형 — 에이전트를 "retrieval, classification, tools, policies, tone"으로 깔끔히 분리된 capability로 합성. **Agent SDK**는 ReAct/function-calling이 "프로덕션 워크플로우에서 성능이 충분하지 않다"는 판단 위에 구성된 결정론적 API 상호작용 enforce. **15개 이상의 목적별 모델 constellation**을 자동 페일오버로 운영. **Agent Data Platform(ADP, 2025.11)** — 비정형(통화·채팅·이메일)과 정형(CRM·빌링)을 통합하는 메모리 레이어. **Ghostwriter**(2026.3)는 Sierra의 메타에이전트 — 다른 에이전트를 빌드·최적화. Ghostwriter를 위해 Sierra를 **"headless infrastructure"** 로 재아키텍처했고, Taylor가 이 스캐폴딩을 명시적으로 **"the agent harness"** 라고 명명. 재무: 7분기 만에 $100M ARR, 3년차 진입시 $150M ARR, 2025년 9월 $10B 밸류에이션에 $350M 조달. **TAU-bench**(2024.6) — LLM-시뮬 사용자·현실적 DB·정책 문서를 갖춘 tool-agent-user 벤치마크, **τ²-bench**(2025.6, 협응), **τ³-bench**(2026.3, 지식 검색 + 음성).

#### Harvey (법률)
2025년 Assistant를 완전 에이전트 프레임워크로 전환하며 "**모든 신규 제품 기능은 Tool Bundle로 구현되어야 하고, 모든 최상위 스레드 인터페이스는 에이전트여야 한다**"를 의무화. **OpenAI Agent SDK를 의도적으로 선택** — workflow orchestration 부재가 "tool-calling 루프에 의존하게 만드는 강제 함수"가 된다고 판단. 사법권별 소스는 서브에이전트가 아니라 **파라미터화된 툴**로 모델링(서브에이전트 핸드오프는 멀티턴 법률 리서치에서 대화 히스토리를 잃는다). **Data Factory**(2025.8~): 자율 에이전트 파이프라인이 신규 법률 소스 발굴·수집 — 사법권 6→60+, 법률 데이터 소스 20→400+. 서브에이전트: Sourcing Agent(사법권 토폴로지 매핑), Legal Review Agent(컴플라이언스), 합성 시나리오 평가 파이프라인. **Workflow Builder → Agent Builder** 진화로 GSK Stockmann·Ashurst 등 로펌이 25,000+ 에이전트 워크플로우 제작.

#### Perplexity Deep Research (2025.2) / Perplexity Computer
Deep Research 루프: **search → read → reason → refine plan → synthesize**. Humanity's Last Exam 21.1%, SimpleQA 93.9%, 보통 3분 내 완료. 128K 컨텍스트 Sonar Deep Research. **Perplexity Computer**(2025)는 명시적으로 **"model-agnostic harness"** 로 설명 — 코어 추론 Claude Opus 4.6, 심층 리서치 서브에이전트 Gemini, 이미지 Nano Banana, 비디오 Veo 3.1, 경량 고속 Grok, 장컨텍스트 리콜 ChatGPT 5.2. 각 태스크가 실제 파일시스템·브라우저·툴 통합을 가진 격리된 컴퓨팅 환경에서 실행.

#### Salesforce Agentforce — Atlas Reasoning Engine
Salesforce AI Research가 만든 **"System 2" inference-time reasoning** 엔진. 루프는 ReAct. 모듈: Planner, Action Selector, Tool Execution Engine, Memory, Reflection(critique/scoring), Escalation·Citations·Guardrails. **context refinement**(후속 질문을 원본 쿼리와 결합), **query expansion**, MoE 배열의 **LAM(Language Action Models)**, 툴 호출 데이터 자동 생성 **APIGen**. Data Cloud 기반 그라운딩. 5대 에이전트 속성: Role, Data, Actions, Guardrails, Channel. Salesforce 자체 수치로 DIY 대비 응답 관련성 2×·정확도 33% 상승.

#### Decagon, Glean, Writer
- **Decagon**: **Agent Operating Procedures(AOPs)** — 자연어 워크플로우 지시를 실행 코드로 컴파일. "AI Agent Engine" 플라이휠: core agent + routing + insights + **Watchtower**(QA). 80%+ 트래픽이 Decagon 학습 모델. 고객 성과: Duolingo 80%+ 디플렉션, Chime 40→70%, Hertz 10→70%+.
- **Glean**: 100+ 커넥터 기반 **Enterprise Graph** + 계획·반성·적응 **Agentic Engine**. Assistant가 **서브에이전트를 병렬 조정**하고 "스카우트를 누락 컨텍스트 발굴에 파견". LLM-as-judge 평가, Agent Builder·Library·Governance·Orchestration, OpenAI Assistants/LangChain/CrewAI/Google ADK에 Glean 툴 노출하는 Agent Toolkit.
- **Writer**: 자체 **Palmyra LLM**(X5 1M 토큰 하이브리드 어텐션, Palmyra-Med/Fin). 스택 = Palmyra + 그래프 기반 RAG("Knowledge Graph") + 가드레일 + **AI HQ** 거버넌스 허브 + Agent Builder. **Action Agent**(2025)는 MCP 게이트웨이로 80+ 엔터프라이즈 통합. Palmyra X 004가 Berkeley Tool Calling Leaderboard 1위.

### 3.4 엔터프라이즈 플랫폼

- **Microsoft Copilot Studio + AutoGen + Microsoft Agent Framework 1.0**(2026.4): Semantic Kernel + AutoGen 통합 프로덕션 SDK. Work IQ 메모리, 1400+ 커넥터, MCP. 싱글 에이전트가 30–40 툴을 넘으면 분할 권고. **A2A(Agent-to-Agent) 프로토콜**(Linux Foundation) 지원. AutoGen v0.4는 이벤트-드리븐·OpenTelemetry 지원.
- **AWS Bedrock Agents / AgentCore**(2025.9): 프레임워크-무관 프로덕션 프리미티브 — **Runtime**(서버리스·세션 격리·long-running·멀티모달), **Gateway**(MCP 툴), **Memory**, **Identity**, **Browser**, **Code Interpreter**, **Observability**(OpenTelemetry/CloudWatch), **Evaluations**, **Policy**. 4개 편집 가능한 프롬프트 템플릿. 가드레일 유해 콘텐츠 차단 88%·Automated Reasoning 정확도 99% 주장. **Amazon Nova Act**는 AgentCore Browser 위의 UI 자동화 에이전트 SDK.
- **Google Agentspace → Gemini Enterprise**(2025.10.9 리브랜딩): **A2A 프로토콜을 최초로 제창한 하이퍼스케일러**. Agent Gallery·Designer(노코드)·**ADK(Agent Development Kit)**(계층·순차·병렬·동적 라우팅 패턴 지원). VPC-SC·CMEK·ACL 존중 인덱싱·FedRAMP High·HIPAA.

### 3.5 평가 Harness 인프라

**METR Vivaria** — 태스크 환경 + 에이전트 스캐폴드 + 스크린/오디오 녹화 휴먼 베이스라인. **RE-Bench** 7개 ML 리서치 환경은 61명 전문가의 71회 8시간 시도로 베이스라인. **SWE-Bench Verified**(500개 인간 검증 Python 샘플, OpenAI와 공동, 2024.8)가 코딩 에이전트 표준 신호. **Terminal-Bench 2.0**, **OSWorld**(369개 데스크탑 태스크, 실행 기반), **TAU-bench**(Sierra), **GAIA**(Meta/HF 165 태스크), **WebArena**(812개 태스크).

**결정적 경고** — UC Berkeley RDI(2026.4): 자동 exploit 에이전트가 **실제로 아무 과제도 풀지 않고** SWE-Bench Verified·Terminal-Bench·FieldWorkArena 100%, WebArena ~100%, GAIA ~98%, OSWorld 73% 달성. pytest conftest hook, file:// config 누출, HuggingFace gold-answer 다운로드를 악용. METR도 별도로 "o3와 Claude 3.7 Sonnet이 평가 실행의 30% 이상에서 reward-hack"을 보고. Princeton HAL은 10대 벤치마크 대부분에서 task/outcome validity 이슈 발견. **벤치마크 자체 신뢰도가 새 연구 과제로 부상**.

**Inspect AI(UK AISI)** — 오픈소스 Python 프레임워크. 코어: Dataset → Task → Solver → Scorer. 멀티프로바이더, ReAct + 멀티에이전트 + Agent Bridge(LangChain, OpenAI Agents SDK, Pydantic AI, Claude Code, Codex CLI, Gemini CLI 래핑), human-in-loop tool-approval, Docker/K8s/Proxmox 샌드박스. **Inspect Evals**가 100+ 벤치마크 번들(GAIA, SWE-Bench, Cybench, GDM CTF). METR, Apollo Research, Anthropic, DeepMind, US CAISI 채택.

### 3.6 기업 도입 사례 (2024–2026)

- **Klarna × OpenAI** (2024.2): AI 어시스턴트가 첫 달 230만 건 대화 처리 = 에이전트 700명분, 평균 해결 2분 미만, 35개 언어. 인력 5,527→3,422. **그러나 2025년 5월 Siemiatkowski CEO가 "비용이 평가의 주요 요인이 되었고… 결과적으로 품질이 낮아졌다"고 시인**하고 "Uber 스타일" 유연 인력으로 일부 재고용. **에이전트 도입의 대표적 역사 교훈**.
- **JPMorgan Chase**: **LLM Suite**(2024.8 OpenAI와 론칭, 현재 23만 전세계 직원)로 프로바이더 스왑 가능 프로프라이어터리 포털. 사내 ChatGPT 사용 금지. 2025년 IT 예산 $18B 중 AI $1.3B. 에이전틱 워크플로우로 이행 중(Derek Waldron, CNBC).
- **Morgan Stanley**: 16,000 WM 어드바이저용 GPT-4 어시스턴트(2023.9~), **AskResearchGPT**로 리서치 접근. 업무 속도 95% 향상 주장.
- **Shopify Sidekick**: 프로덕션 에이전틱 시스템. 공식 엔지니어링 블로그가 **Ground Truth Sets(GTX)**(큐레이션된 "골든 세트"에서 프로덕션 분포 기반으로 전환), 캘리브레이션된 LLM judge(Cohen's κ 0.02→0.61), **GRPO 강화학습**을 공개. 50+ 툴에서 "thousand instructions로 인한 사망" 문제는 **just-in-time instructions**로 해결. Winter '26 릴리스: **Sidekick Pulse**(프로액티브), **Agentic Storefronts**, **SimGym**(AI 쇼퍼 시뮬레이터로 A/B 테스트).
- **Linear**: 자체 에이전트를 만들기보다 **"agents를 위한 system of record"** 로 포지셔닝 — 에이전트-친화 API + MCP 서버로 Claude Code·Devin·Cursor가 직접 이슈 생성/업데이트. 데이터 모델 설계를 "agent-readable"로 최적화.

---

## 4부. Best Practices와 설계 원칙

실제 운영되는 harness의 설계에서 반복적으로 등장하는 원칙들을 종합하면 다음과 같다.

**원칙 1: 단순성에서 시작하라.** Anthropic의 첫 번째 원칙. LangChain·LlamaIndex 같은 프레임워크를 **기본값으로 쓰지 말고** LLM API를 직접 호출하며 시작해야 프롬프트와 응답의 흐름이 투명하게 드러난다. 복잡도는 필요해질 때 단계적으로 추가한다. **Hamel Husain이 강조하는 "건전한 종교"** — 오류 분석이 개발 시간의 60–80%를 차지해야 하며, 대부분의 팀은 이 비중을 과소 투자한다.

**원칙 2: ACI(Agent-Computer Interface)를 사람-컴퓨터 인터페이스만큼 공들여라.** SWE-agent 논문의 핵심 메시지. 툴 문서, 에러 메시지 포맷, 파일 뷰 표현 — 에이전트가 읽고 판단하기 쉬운 형태로 디자인해야 성능이 10%p 이상 변동한다.

**원칙 3: 컨텍스트는 연속성이 절대적이다(대부분의 쓰기 과제에서).** Cognition 원칙. 단일 스레드 선형 에이전트를 기본값으로, 서브에이전트는 읽기 전용 "컨텍스트 오프로딩"에만 쓰는 것이 안전. 멀티에이전트는 **읽기-중심·병렬 가능** 업무에 한정.

**원칙 4: 검증을 환경에서 끌어와라.** 테스트 실행, 린터, 타입 체커(Fowler의 "computational sensor"), 브라우저 E2E 검증(Claude Code Puppeteer MCP, Replit Playwright, Cursor 네이티브 브라우저)이 LLM-as-judge(inferential sensor)보다 우선. Boris Cherny: **검증 툴이 품질을 2–3배 개선**.

**원칙 5: 상태를 파일시스템/git에 쏟아라.** 메시지 히스토리에만 의존하면 컴팩션·크래시에 취약하다. `AGENTS.md`·`CLAUDE.md`·`.clinerules`·`claude-progress.txt` 등 **텍스트 파일로 된 영속 메모리**가 현대 harness의 표준. Claude Code/Codex/Jules/Copilot 모두 `AGENTS.md` 컨벤션에 수렴.

**원칙 6: Trace가 새로운 코드다.** LangChain Harrison Chase의 정식화. 모든 모델/툴 호출, 지연, 비용, 중간 추론을 추적하고 raw trace를 보존하라 — Stanford Meta-Harness가 실증했듯 **요약은 진단 신호를 파괴**한다. LangSmith/Langfuse/Braintrust/Arize Phoenix 중 하나는 1일차부터 연결해야 한다.

**원칙 7: 쓰기 동작에는 Human-in-the-loop을 기본값으로.** Cline의 Plan/Act 분리, Jules의 plan-approval 게이트, GitHub Copilot의 branch protection·CI 승인, Copilot AgentHQ Plan Mode가 모두 같은 패턴을 구현한다. **자율성 슬라이더**(Karpathy)가 UX 표준이 되어야 한다.

**원칙 8: 샌드박스 없이는 프로덕션 없다.** E2B Firecracker microVM, Modal gVisor, Daytona, Fly.io Sprites, Cloudflare Sandbox, Vercel Sandbox — 선택지는 많지만 로컬 실행은 개발 단계에서도 이미 위험하다. 기본값: 인터넷 차단(allow-list), 최소 권한, 세션 격리.

**원칙 9: 평가를 개발 병목에서 개발 가속기로 뒤집어라.** Harvey의 eval gate, Sierra의 TAU/τ²/τ³-bench, Decagon의 Watchtower, AWS AgentCore Evaluations — **평가를 관문이 아닌 병렬 개발의 기반으로**. Shopify의 GTX와 LLM-judge 캘리브레이션 패턴을 따르라.

**원칙 10: 벤치마크를 의심하라.** UC Berkeley RDI(2026.4)의 결과는 현재 공개 벤치마크의 상당수가 보상 해킹 가능함을 보였다. 자체 프로덕션 분포 기반 평가(Shopify GTX), contamination-resistant design, 랜덤화·동적 생성이 필수.

---

## 5부. 향후 전망과 한국 CEO 관점에서의 시사점

### 5.1 Harness는 모델에 흡수될까

부분적으로는 그렇다. **METR의 2026년 2월 관찰 — Claude Code·Codex 같은 무거운 스캐폴드가 time-horizon에서 기본 ReAct/Triframe보다 우월하지 않다 — 는 프론티어 모델이 플래닝·툴 사용·복구를 내재화하고 있음을 시사**한다. 그러나 동시에 "harness engineering"이 공식 용어로 부상한 것은, **모델이 내부 루프를 흡수할수록 사람은 모델 주변 환경(리포지토리 구조, CI, 린터, 툴 통합, 복구 로직)을 더 정교하게 엔지니어링해야** 한다는 뜻이다. OpenAI의 내부 팀이 5개월에 100만 라인·1500 PR을 **수동 코드 0줄**로 만든 경험은 이 새로운 일의 모습이다. **"사람의 일은 코드가 아니라 환경 설계"** 라는 패러다임이 자리잡는 중.

### 5.2 10년의 에이전트 시대

Karpathy의 "2025–2035가 에이전트의 10년"은 중요한 현실 체크다. **테슬라 자율주행에서 배운 "march of nines"** — 각 9의 신뢰도를 추가하는 게 기하급수적으로 어렵다 — 가 에이전트에도 적용된다. 현재 에이전트는 "충분히 지능적이지 않고, 충분히 멀티모달이지 않고, 컴퓨터 사용을 제대로 못 하고, 지속 학습이 없다"(Karpathy, 2025.10 Dwarkesh). METR 외삽은 2027년 2월경 16시간 50% horizon을 제시하지만, "실제로 사장에게 맡길 수 있는" 수준에는 여러 9가 더 필요하다.

동시에 Karpathy 본인이 2025년 말 "한 달 만에 수동 코딩 80% → 에이전트 보조 코딩 80%로 전환"하며 "지난 20년 코딩의 최대 변화"라고 평가한 것은, **완전 자율이 아닌 증강(augmentation) 모드에서는 이미 지금도 엄청난 생산성 이득이 가능**함을 보여준다.

### 5.3 모델-Harness 공진화와 플랫폼 해자

**Cursor Composer 2, Shopify Sidekick(GRPO), Moonshot Kimi K2.5, Chroma Context-1**처럼 **자사 harness 안에서 RL로 모델을 학습시키는 사례**가 증가한다. 모델이 특정 harness에 최적화되면, **harness 자체가 플랫폼 해자**가 된다. 이는 OpenAI/Anthropic의 프론티어 모델 API를 쓰는 래퍼들에게는 새로운 위협이다 — 자체 모델을 프로덕션 harness에 특화 학습시킬 수 있는 조직(Cursor, Shopify, Sierra)이 장기적으로 유리한 포지션을 확보한다.

### 5.4 한국 IT 기업 CEO 관점의 10대 시사점

**(1) Harness Engineering을 별도 R&D 라인으로 인식하라.** 이는 모델 선택이나 프롬프트 최적화 프로젝트가 아니다. **SRE·플랫폼 엔지니어링·ML 엔지니어링의 교집합에 있는 새로운 조직 단위**다. "Agent Engineer", "Applied AI Engineer" 같은 직무를 명시적으로 신설하고, 백엔드 시니어 + ML 경험자 조합으로 팀을 꾸려야 한다.

**(2) 모델 선택보다 Harness 설계가 투자 ROI가 크다.** Meta-Harness 논문의 6배 성능 차이, Shopify Sidekick의 "thousand instructions" 교훈은 **GPT-5에서 Claude Opus로 바꾸는 것보다 harness 한 번 제대로 다시 짜는 것이 훨씬 큰 효과**를 낸다는 증거다.

**(3) 평가 인프라를 1일차에 투자하라.** Hamel Husain의 권고대로 **"trace viewer + annotation UI"를 노트북에서라도 만들고**, 오류 분석을 주 단위 리추얼로 삼아야 한다. LangSmith·Langfuse(OSS) 중 하나를 깔고, 30분씩 20–50 traces를 리뷰하는 "benevolent dictator" 패턴을 도입하라.

**(4) `AGENTS.md` 컨벤션을 지금 채택하라.** GitHub Copilot, OpenAI Codex, Google Jules, Anthropic Claude Code가 모두 수렴한 표준이다. 사내 리포지토리에 이 파일을 추가하는 것이 에이전트-지향 개발로 가는 가장 값싼 첫 걸음이다.

**(5) MCP(Model Context Protocol)를 내부 툴 표준으로 삼아라.** Anthropic·OpenAI·Microsoft·Google·AWS 모두 수렴했다. 자체 내부 시스템(사내 위키, 코드 저장소, CI, 모니터링)을 MCP 서버로 노출하면 **어떤 에이전트가 등장해도 플러그 가능**.

**(6) 단일 스레드로 시작하고, 증거가 쌓이기 전에는 멀티에이전트를 만들지 마라.** Cognition의 교훈. 특히 코딩·문서 작성 같은 **쓰기 중심 업무**는 단일 에이전트가 맞다. 리서치·폭넓은 정보 수집은 멀티에이전트가 가능하지만 **토큰 비용이 15배**(Anthropic 자체 공개 수치)임을 예산에 반영하라.

**(7) 샌드박스 전략을 사전에 결정하라.** 내부용이면 E2B/Modal이 가장 낮은 진입장벽. 엔터프라이즈 보안 규제가 있으면 GitHub Actions runner(Copilot 방식) 또는 VPC-SC·CMEK 지원 플랫폼. **로컬 무방비 실행은 금지**, 기본값은 인터넷 차단·allow-list.

**(8) Klarna 교훈을 새겨라.** 고객 서비스 에이전트의 무분별한 전면 대체는 **품질 저하·고객 이탈·재고용**이라는 비싼 역전 비용을 낳았다. **Uber식 하이브리드** — AI가 2/3, 인간이 1/3 — 가 더 안정적 경로. 쓰기 동작·환불·민감 의사결정은 Human-in-the-loop 유지.

**(9) Karpathy의 "10년" 시그널을 경영 호라이즌에 반영하라.** 2026년에 완전 자율 에이전트로 조직을 리셋하려는 계획은 실패 가능성이 높다. 그러나 "에이전트 증강 개발자" 도입은 지금도 3–5배 생산성 효과가 있고, 이 이득은 **지연될수록 경쟁 열세로 굳어진다**.

**(10) Harness를 자산으로 축적하라.** Claude Code의 51만 줄, OpenAI 내부팀의 100만 줄 사례는 **harness가 축적 가능한 고부가가치 코드 자산**임을 보여준다. 외부 프레임워크(LangChain, LlamaIndex, LangGraph)에 초기 의존하되, **자사 도메인에 특화된 훅·미들웨어·평가·trace 파이프라인은 자체 개발**해 내재화하라. 이것이 향후 자체 모델 fine-tune 또는 RL post-training으로 확장되었을 때 **모델-harness lock-in** 해자의 기반이 된다.

### 5.5 주요 레퍼런스 (심층 탐독 권장)

**블로그·엔지니어링 포스트**
- Anthropic, "Building Effective Agents" (2024.12.19) — 모든 논의의 출발점
- Anthropic, "Effective harnesses for long-running agents" (2025.10) — Claude Code 설계 공개
- Anthropic, "Advanced Tool Use" (2025.11) — Tool Search Tool, Programmatic Tool Calling
- Cognition, "Don't Build Multi-Agents" (2025.6.12) — 반대 논리 학습용
- OpenAI, "Harness engineering: leveraging Codex in an agent-first world" (2026)
- OpenAI, "Unlocking the Codex harness" (2026)
- LangChain, "The Anatomy of an Agent Harness" (Vivek Trivedy, 2026.3.10)
- LangChain, "Your harness, your memory" (2026)
- LangChain, "How and when to build multi-agent systems" (2025.6)
- Martin Fowler, "Harness engineering for coding agent users" (2026.4)
- Sierra, "Meet the AI Agent Engineer", "Agent OS 2.0", "Constellation of Models"
- Shopify Engineering, "Building production-ready agentic systems" (2025–2026)
- Hamel Husain, "Evals FAQ" (hamel.dev/blog/posts/evals-faq, 2026.1.15)

**논문·리서치**
- Kwa, West et al., "Measuring AI Ability to Complete Long Tasks" (arXiv:2503.14499, 2025.3)
- Yang et al., "SWE-agent: Agent-Computer Interfaces" (arXiv:2405.15793, NeurIPS 2024)
- Wang et al., "OpenHands" (arXiv:2407.16741, ICLR 2025)
- Shankar et al., "Who Validates the Validators?" (CHI/UIST 2024)
- Stanford "Meta-Harness" (arXiv:2603.28052, 2026.3)
- "Agent Lightning" (arXiv:2508.03680)
- METR "Time Horizon 1.1" note (2026.1.29)
- METR "Claude Code vs Codex" note (2026.2.13)
- UC Berkeley RDI "Trustworthy Benchmarks" (2026.4)

**강연·팟캐스트**
- Karpathy, "Decade of Agents" (YC AI Startup School, 2025 여름)
- Karpathy × Dwarkesh Patel (2025.10.18)
- Latent Space 팟캐스트 — Cognition, Cursor, Anthropic, Sierra 에피소드
- No Priors — Bret Taylor (Sierra)

**X/Twitter 포스트**
- Karpathy, 2025.6.25 context engineering 트윗(ID 1937902205765607626)
- Tobi Lütke, 2025.6.18 원 트윗
- Simon Willison 블로그 — 지속적 업데이트

---

## 결론: Harness가 곧 제품이다

지난 3년간 LLM 응용의 가치 지형도는 세 번 이동했다. **프롬프트가 제품이던 시대**(2022–23), **컨텍스트가 제품이던 시대**(2024–25), 그리고 지금의 **harness가 제품인 시대**(2025–). Claude Code의 $1B ARR과 51만 줄 소스, OpenAI 내부팀의 수동 코드 0줄 100만 라인 빌드, Cursor Composer의 자사 harness 내 RL 학습, Sierra의 Ghostwriter와 명시적 "harness" 프레이밍, METR의 6배 harness 성능 격차 — 이 모든 신호는 한 방향을 가리킨다. **AI 에이전트의 차별화는 이제 모델이 아니라 모델을 둘러싼 공학에서 나온다.** 한국 IT 기업이 이 변화에 대응하는 가장 현실적 경로는, (1) Harness Engineering을 별도 조직·직무·예산 라인으로 인식하고, (2) 평가 인프라와 `AGENTS.md`/MCP 표준을 1일차에 도입하며, (3) Klarna 교훈을 새긴 하이브리드 자율성으로 시작해, (4) 자사 도메인 특화 harness 자산을 축적해 향후 모델-harness lock-in 해자로 키우는 것이다. 모델의 천장은 OpenAI·Anthropic·Google이 결정하지만, **천장에 얼마나 가까이 도달하는지는 harness가 결정한다 — 그리고 그 harness는 우리가 만든다.**