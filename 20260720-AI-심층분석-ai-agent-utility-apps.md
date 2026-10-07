# 에이전트를 감싸는 유틸 앱이 몰려온다 — 메뉴바에 열린 새 앱 레이어와 사업 기회 가설

*📅 2026-07-20*

---

> 작성일: 2026-07-20 | 작성: AI 리서치팀

---

## 1. Executive Summary

**에이전트를 감싸는 유틸 앱이 새 레이어를 연다.**

Claude Code(Anthropic의 터미널 코딩 에이전트)가 공개 6개월 만에 런레이트 매출 10억 달러를 넘겼다. 그 위에서 세션을 감시하고 토큰을 세는 유틸 앱 30여 종이 반년 새 쏟아졌다.

**상황**: Claude Code와 OpenAI Codex(CLI·클라우드 코딩 에이전트)가 주류가 되자, 이를 감싸는 macOS 메뉴바 유틸 앱이 여섯 카테고리로 갈라졌다.
**판단**: 지형은 이미 과열 구역과 미개척 구역으로 뚜렷이 나뉘며, 사업 기회는 통합 오케스트레이션 쪽에 있다.
**액션**: 과열된 사용량 추적은 피하고, 크로스 에이전트 오케스트레이션과 자리 비움 제어의 PoC(Proof of Concept, 개념 검증)를 이번 분기에 착수한다.
**신뢰도**: 높음 — 확인한 핵심 출처 24개, 그중 1차 출처(Tier 0) 6개(Anthropic·OpenAI·a16z 공식 포함), 실측 제품 32종 URL 검증 완료.

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (전기 대비) | 기준/출처 |
|------|------|---------------|----------|
| Claude Code 런레이트 매출 | 25억 달러 초과 | +2배 초과 (2026-01 대비) | 2026-02, [Anthropic](https://www.anthropic.com/news/anthropic-raises-30-billion-series-g-funding-380-billion-post-money-valuation) |
| Claude Code·Codex npm 월 다운로드 합 | 약 9,480만 | n/a (신규 추적) | 2026-07-19, [npm](https://www.npmjs.com/package/@openai/codex) |
| 전세계 GitHub 공개 커밋 중 Claude Code 작성 비중 | 약 4% | n/a (신규 추적) | 2026-02, [Anthropic](https://www.anthropic.com/news/anthropic-raises-30-billion-series-g-funding-380-billion-post-money-valuation) |
| 개발자 1인당 Claude Code 주간 사용 시간 | 약 20시간 | n/a (신규 추적) | 2025-10~2026-04, [Anthropic](https://www.anthropic.com/research/claude-code-expertise) |
| awesome-claude-code 큐레이션 스타 | 50,472 | n/a (2025-04 생성) | 2026-07-20, [GitHub](https://github.com/hesreallyhim/awesome-claude-code) |

(이 표의 수치는 본문에서 재인용하지 않는다.)

### Top Takeaways

- **반년 새 유틸 앱 30여 종이 등장했다**: 6개 카테고리에서 실측·URL 검증된 제품 32종을 확인했다.
- **비용·사용량 추적이 가장 과열됐다**: 이 구역에만 ccusage(17.3k 스타)·CodexBar(18.7k 스타)를 포함해 7종이 몰렸다.
- **오케스트레이션이 가장 값나가는 구역이다**: Vibe Kanban 27.5k 스타, opcode 22.2k 스타로 생태계 최상위 스타를 차지했다.
- **1차 제공자가 재미·모니터링을 흡수하기 시작했다**: Anthropic이 터미널 펫 Claude Buddy와 내장 대시보드 Agent View를 기본 기능으로 넣었다.

### Key Insights

- **[조직]** 우리가 이 시장에 들어간다면 과열된 사용량 추적이 아니라 크로스 에이전트 오케스트레이션과 자리 비움 제어에 베팅한다.
- **[산업]** 무료 오픈소스가 하단을 장악해 단순 래퍼의 해자가 사라지고, 차별화 축이 워크플로 소유로 이동한다.
- **[패러다임]** 개발 도구가 IDE(Integrated Development Environment, 통합 개발 환경) 안에서 IDE 밖 메뉴바·노치·CLI의 '에이전트 컴패니언 레이어'로 옮겨간다.

다음 섹션은 이 여섯 카테고리에 실제로 무엇이 있고, 어디가 붐비고 어디가 비었는지를 지형으로 펼친다.

---

## 2. 핵심 내용 — 유틸 앱은 여섯 갈래로 갈렸고 비용 추적에 가장 몰렸다

이 섹션은 "에이전트 유틸 앱이 어떤 카테고리로 갈렸고, 각 구역에 실제로 무엇이 있는가"에 답한다.

배경부터 정리한다. Claude Code는 2025년 2월 리서치 프리뷰로 나와 5월 일반 공개됐고, 공개 약 6개월 만에 런레이트 매출 10억 달러에 도달했다([Anthropic](https://www.anthropic.com/news/anthropic-acquires-bun-as-claude-code-reaches-usd1b-milestone)). OpenAI Codex는 2025년 5월 클라우드 코딩 에이전트로 출시됐다([TechCrunch](https://techcrunch.com/2025/05/16/openai-launches-codex-an-ai-coding-agent-in-chatgpt/)). 두 도구가 터미널 표준이 되자, 이들을 감싸는 유틸 앱이 2025년 말부터 2026년 상반기에 집중적으로 나왔다.

### 2-1. 지형 개관 — 여섯 카테고리에 실측 32종이 흩어졌다

**핵심 한 줄**: 여섯 구역 중 둘은 붐비고 둘은 비었다.

수집 결과 유틸 앱은 아래 여섯 갈래로 갈린다. 각 카테고리의 대표 제품과 밀집도는 다음과 같다. 전체 32종 목록은 Appendix에 둔다.

| 카테고리 | 밀집도 | 대표 제품 (스타/유형) | 한 줄 |
|----------|--------|----------------------|-------|
| ① 상시실행·전원관리 | 중 | agents-sleep-preventer, Hold My Lid, Amphetamine | 뚜껑 닫힌 맥을 에이전트 작업 끝까지 깨워둔다 |
| ② 세션 모니터·알림 | 높음 | so-agentbar, Claude Status(53), AgentBell | 세션 상태·주의 필요 시점을 메뉴바로 알린다 |
| ③ 사용량·비용 추적 | 과열 | ccusage(17.3k), CodexBar(18.7k), ClaudeBar(1.3k) | 토큰·quota·비용을 실시간 집계한다 |
| ④ 입력장치·UI 활용 | 중 | CodeIsland(2.1k), Vibe Island, KeyGhost | 노치·CapsLock을 에이전트 제어 표면으로 쓴다 |
| ⑤ 대시보드·오케스트레이션 | 높음(고가치) | Vibe Kanban(27.5k), opcode(22.2k), Claude Squad(8.1k) | 병렬 에이전트 여러 개를 한 화면에서 굴린다 |
| ⑥ 재미·펫·게이미피케이션 | 중 | Agent Cat, Tamamon, Tokcat | 에이전트 상태·토큰을 펫과 그래프로 표현한다 |

**함의 (So what)**
- **[조직]** 신규 진입 시 ③ 과열 구역을 피하고 ⑤ 고가치 구역이나 미개척 각을 겨눈다.
- **[산업]** ccusage·CodexBar 같은 무료 오픈소스가 ③을 선점해, 후발 유료 제품의 가격 결정력이 사라졌다.

**지켜볼 것**: ⑤ 오케스트레이션 구역에서 유료 전환에 성공하는 첫 사례가 나오는지.

### 2-2. 사용량·비용 추적 — 무료 오픈소스가 바닥을 깔아 과열됐다

**핵심 한 줄**: 이 구역은 이미 무료가 표준이다.

가장 붐비는 구역이다. ccusage(ryoppippi, 17.3k 스타, MIT)가 로컬 JSONL 로그를 분석하는 레퍼런스 CLI로 자리 잡았고([GitHub](https://github.com/ryoppippi/ccusage)), CodexBar(steipete, 18.7k 스타, MIT)는 50개 이상 provider의 quota·크레딧을 메뉴바에 표시한다([GitHub](https://github.com/steipete/codexbar)). Claude-Code-Usage-Monitor(Maciek-roboblog, 8.5k 스타)는 burn-rate 예측까지 붙였다([GitHub](https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor)). 시드로 확인한 ClaudeBar(tddworks, 1.3k 스타)도 Claude·Codex·Gemini 등의 quota를 한 메뉴바에 모은다([GitHub](https://github.com/tddworks/ClaudeBar)).

대표 제품 GitHub 스타 분포는 다음과 같다.

- Vibe Kanban (⑤)   ▓▓▓▓▓▓▓▓▓▓ 27.5k
- opcode (⑤)        ▓▓▓▓▓▓▓▓░░ 22.2k
- CodexBar (③)      ▓▓▓▓▓▓▓░░░ 18.7k
- ccusage (③)       ▓▓▓▓▓▓░░░░ 17.3k
- Claude Squad (⑤)  ▓▓▓░░░░░░░ 8.1k
- ClaudeBar (③)     ▓░░░░░░░░░ 1.3k

*Bar 1칸 ≈ 2.75k 스타, 2026-07-20 GitHub 기준*

**함의 (So what)**
- **[산업]** 유료 SessionWatcher($6.99 일회성)가 존재하나, 무료 CodexBar·ClaudeBar가 같은 기능을 덮어 유료화 여지가 좁다.
- **[패러다임]** "개발 도구는 유료로 판다"는 가정이 이 구역에선 "무료 오픈소스가 표준, 수익은 다른 층에서"로 바뀌었다.

**지켜볼 것**: ccusage·CodexBar가 팀·조직 과금 기능으로 상단 확장을 시도하는지.

### 2-3. 오케스트레이션과 노치 활용 — 값나가는 구역과 영리한 하드웨어 해킹이 만난다

**핵심 한 줄**: 병렬 에이전트를 굴릴수록 대시보드가 값나간다.

⑤ 대시보드·오케스트레이션이 스타 상위를 독식한다. Vibe Kanban(BloopAI, 27.5k 스타)은 코딩 에이전트를 칸반으로 굴리며 카드마다 git worktree와 브랜치를 붙인다([GitHub](https://github.com/BloopAI/vibe-kanban)). opcode(옛 Claudia, 22.2k 스타)는 Claude Code용 GUI(Graphical User Interface, 그래픽 사용자 인터페이스) 커맨드 센터다([GitHub](https://github.com/getAsterisk/claudia)). Claude Squad(smtg-ai, 8.1k 스타)는 tmux와 worktree로 다중 에이전트를 격리해 굴리는 TUI(Terminal User Interface, 터미널 UI)다([GitHub](https://github.com/smtg-ai/claude-squad)). Conductor(Mac 앱)는 병렬 Claude Code·Codex·Cursor를 worktree로 격리한다([conductor.build](https://conductor.build)).

④ 입력장치 활용은 하드웨어를 영리하게 재해석한다. CodeIsland(wxtsky, 2.1k 스타)는 맥북 노치를 13개 코딩 툴 대시보드로 바꾸고([GitHub](https://github.com/wxtsky/CodeIsland)), Vibe Island($19.99 일회성)는 Dynamic Island 노치에서 26개 에이전트의 권한 승인·질문 응답을 처리한다([vibeisland.app](https://vibeisland.app)). KeyGhost는 CapsLock을 앱 런처로 되살린다([keyghost.dev](https://keyghost.dev)).

**함의 (So what)**
- **[조직]** 병렬 에이전트를 2~5개 이상 굴리는 팀이라면 ⑤ 도구 도입을 이번 분기에 검토한다.
- **[산업]** Vibe Kanban은 sunsetting 배너, Crystal은 Nimbalyst로 승계, opcode는 리네임을 거쳤다. 개인 프로젝트의 지속성 리스크가 크다.
- **[패러다임]** "개발 도구는 IDE 안에 산다"는 가정이 "메뉴바·노치·CLI로 흩어진다"로 바뀌었다.

**지켜볼 것**: 노치·Dynamic Island를 제어 표면으로 쓰는 유료 앱의 결제 전환율.

### 2-4. 모니터·펫·상시실행 — 알림과 재미가 컴패니언 레이어를 만든다

**핵심 한 줄**: 유틸 앱은 이미 companion으로 진화 중이다.

② 세션 모니터는 "에이전트가 나를 필요로 하는 순간"을 잡아준다. 시드로 확인한 so-agentbar(sotthang)는 Claude Code·Codex 세션을 픽셀 캐릭터로 표시하며 완료·승인요청·에러를 알린다([GitHub](https://github.com/sotthang/so-agentbar)). AgentBell은 훅과 MCP(Model Context Protocol, 모델 컨텍스트 프로토콜)로 주의 필요 시점을 알리고, 유휴 시에는 RSS 헤드라인을 소리 내어 읽어주는 companion 기능을 붙였다([agentbell.dev](https://agentbell.dev)).

① 상시실행은 "뚜껑 닫힌 맥"을 겨눈다. 시드로 확인한 agents-sleep-preventer(CharlonTank, MIT)는 에이전트 작업 중 sleep을 막고 끝나면 복귀시킨다([GitHub](https://github.com/CharlonTank/agents-sleep-preventer)). Hold My Lid는 뚜껑을 닫고 가방에 넣어도 작업이 끝날 때까지 깨워둔다([holdmylid.app](https://holdmylid.app)).

⑥ 재미 구역은 상태를 감정으로 번역한다. 시드로 확인한 Agent Cat(Trappist, 서울)은 에이전트가 돌면 고양이가 걷거나 뛴다([agentcat.app](https://agentcat.app/en)). Tokcat(handlecusion, MIT)은 토큰 사용량을 GitHub식 컨트리뷰션 그래프와 고양이로 시각화한다([GitHub](https://github.com/handlecusion/tokcat)).

이 흐름이 왜 하나의 그림인지 짚는다. 유틸 앱은 폰이 아닌 새 맥락을 겨눈다. 바로 자리를 비운 사이에도 도는 에이전트다. 알림과 전원, 재미와 오케스트레이션이 합쳐지면 개별 앱을 넘어선다. 그것이 에이전트를 감시하고 조율하고 동반하는 '컴패니언 레이어'다. 이 레이어가 이 리포트가 주목하는 사업 기회의 근원이다.

### 2-5. 지난 세대와의 대조 — 앱 레이어 자체가 이동했다

**핵심 한 줄**: 도구의 거주지가 IDE 밖으로 나왔다.

| 차원 | 2024 이전 | 2026 현재 | Δ |
|------|-----------|-----------|-----|
| 개발 도구 위치 | IDE 확장·플러그인 | 터미널 에이전트 + 메뉴바 유틸 | 레이어 이동 |
| 모니터링 대상 | 빌드·테스트 상태 | 에이전트 세션·토큰·quota | 신규 |
| 동시 실행 단위 | IDE 세션 1개 | 병렬 에이전트 2~수천 개 | 급증 |
| 개발자 개입 지점 | 코드 타이핑 | 승인·리뷰·오케스트레이션 | 역할 이동 |
| 유틸 앱 시장 | 사실상 부재 | 반년 새 30여 종 | 신규 |

병렬 실행 규모의 폭증은 개인 증언으로도 확인된다. Boris Cherny(Head of Claude Code, Anthropic)는 하루에 수천에서 수만 개 에이전트를 관리하는 날이 있다고 말했다([Fortune](https://fortune.com/2026/06/08/anthropics-boris-cherny-creator-of-claude-code-says-there-are-days-he-manages-tens-of-thousands-of-ai-agents-at-once/)). 감시·전환·비용 관리의 부담이 커질수록 유틸 앱 수요도 커진다.

**왜 진짜 중요한가**
개별 앱을 하나씩 보면 "귀여운 메뉴바 장난감"으로 보인다. 그러나 여섯 카테고리를 겹쳐 보면, 개발 도구의 거주지가 IDE 안에서 IDE 밖으로 이동한 구조 변화가 드러난다. 이 이동은 새 앱 레이어를 열었고, 레이어가 열릴 때가 진입 타이밍이다.

다음 섹션은 이 지형에서 "우리가 사업을 해본다면" 어디가 비었고 무엇으로 차별화하는지를 세 계층으로 판단한다.

---

## 3. 인사이트 — 해자는 래퍼가 아니라 크로스 에이전트 오케스트레이션에 있다

이 섹션은 "우리가 이런 유틸 앱 사업을 해본다면, 어디가 비었고 어디가 과열됐으며 무엇으로 차별화하고 방어하는가"에 답한다.

### 3-1. 조직 차원 — 과열을 피하고 미개척 각에 베팅한다

**핵심 한 줄**: 빈칸은 통합·중립·자리 비움에 있다.

지형을 사업 관점으로 다시 읽으면 세 개의 빈칸이 보인다.

- **[조직]** 크로스 에이전트 통합 대시보드가 비었다. 지금은 ccusage(사용량)·so-agentbar(세션)·CodeIsland(노치)가 각각 한 조각만 본다. 이 조각들을 하나로 묶는 통합 제품을 프로토타입한다. 담당은 제품팀, 이번 분기 착수, KPI는 주간 활성 세션 수.
- **[조직]** 자리 비움 제어도 주인이 없다. Cherny의 증언처럼 에이전트는 사람이 자리를 비운 사이에도 돈다. 알림에서 모바일 승인까지 잇는 원격 제어는 아직 비었다. Next 단계로 설계한다.
- **[조직]** 재미와 실용의 결합은 더 드물다. Agent Cat·Tokcat은 재미에, ccusage는 실용에 치우쳤다. 상태를 감정으로 보여주면서 실제 오케스트레이션까지 처리하는 결합형은 거의 없다.

과열 구역(③ 사용량 추적)에는 들어가지 않는다. 무료 오픈소스가 바닥을 깔았기 때문이다.

### 3-2. 산업 차원 — 무료가 하단을 장악해 차별화 축이 이동한다

**핵심 한 줄**: 단순 래퍼는 모델 릴리스 한 번에 지워진다.

- **[산업]** 시장 구조가 양극화됐다. 하단은 ccusage·CodexBar·ClaudeBar 같은 무료 오픈소스가 장악해 가격이 0으로 수렴한다. 상단은 Vibe Kanban·opcode·Conductor 같은 오케스트레이션이 스타와 관심을 독식한다. 중간의 단순 래퍼는 설 자리가 없다.
- **[산업]** 이 구조에서 방어 가능한 각은 얇은 래퍼가 아니라 워크플로 소유다. a16z는 이 시대를 "소프트웨어 개발 역사상 가장 큰 혁명의 초기"로 규정하며, Plan-Code-Review 스택 위에 별도의 'Agent Tooling Layer'를 명시했다([a16z](https://a16z.com/the-trillion-dollar-ai-software-development-stack/)). 유틸 앱은 바로 이 툴링 레이어에 속한다.
- **[산업]** 확장 표면은 이미 열려 있다. Anthropic은 훅(PreToolUse·PostToolUse 등), MCP, 스킬, 플러그인, Agent SDK를 공개했고([Claude Code Docs](https://code.claude.com/docs/en/mcp)), awesome-claude-code에는 앱·플러그인을 포함한 생태계 항목이 5만 스타 규모로 쌓였다([GitHub](https://github.com/hesreallyhim/awesome-claude-code)).

> # **약 9,480만**
>
> Claude Code와 Codex의 월 npm 다운로드 합(2026-07-19). 유틸 앱이 올라탈 설치 기반이 이미 이 규모다. 흥미롭게도 Codex(5,120만)가 Claude Code(4,360만)보다 다운로드가 많다.

### 3-3. 패러다임 차원 — 도구의 거주지 가정이 바뀐다

**핵심 한 줄**: 화면 앞 생산성이 자리 비움 오케스트레이션으로 바뀐다.

| 폐기된 가정 | 새 가정 |
|-------------|---------|
| "개발 도구는 IDE 안에 산다" | "에이전트 시대 도구는 IDE 밖 메뉴바·노치·CLI에 산다" |
| "생산성 앱은 화면 앞에서 쓴다" | "에이전트는 자리를 비운 사이 돌고, 제어는 알림·모바일로 옮겨간다" |
| "개발자는 코드를 친다" | "개발자는 여러 에이전트를 감독하고, 도구는 감독을 돕는다" |

- **[패러다임]** 이 세 가정 전환이 컴패니언 레이어의 근거다. 폰이 아닌 새 맥락, 즉 백그라운드에서 자율로 도는 에이전트를 감시·조율하는 레이어가 열렸다.
- **[패러다임]** 이 레이어는 코딩에만 머물지 않는다. 같은 감시·알림·오케스트레이션 패턴은 범용 에이전트로 확장될 여지를 가진다.

### 3-4. 권위 인용 — 관리 규모의 폭증이 수요를 증명한다

> **Boris Cherny** · Head of Claude Code, Anthropic · 2026-06-08 · [Fortune](https://fortune.com/2026/06/08/anthropics-boris-cherny-creator-of-claude-code-says-there-are-days-he-manages-tens-of-thousands-of-ai-agents-at-once/)
>
> "Some days it's in the thousands, or tens of thousands."
>
> *어떤 날은 수천, 수만 개의 에이전트를 동시에 관리한다.*
>
> 컨텍스트: 한 사람이 관리하는 에이전트 수가 폭증했다는 증언. 감시·전환·비용을 대신 처리하는 유틸 앱 수요의 직접 근거다.

**왜 진짜 중요한가**
사업 판단의 핵심은 "무엇을 만드느냐"가 아니라 "무엇을 만들지 않느냐"다. 과열된 사용량 추적에 들어가면 무료 오픈소스와 가격 전쟁을 벌인다. 반면 크로스 에이전트 오케스트레이션과 자리 비움 제어는 아직 주인이 없고, 워크플로 소유로 방어된다. 지형이 알려주는 답은 "래퍼를 얇게 만들지 말고, 조율 레이어를 두껍게 소유하라"다.

다음 섹션은 이 판단을 시간 축으로 옮겨, 언제 무엇을 걸고 어떤 리스크에 대비하는지를 정리한다.

---

## 4. 향후 전망 — 1차 제공자의 흡수 전에 크로스 벤더 계층을 선점한다

이 섹션은 "이 물결이 어디로 가고, 우리는 언제 무엇을 걸어야 하는가"에 답한다.

### 4-1. Three Horizons — 통폐합에서 컴패니언 레이어 확장으로

**핵심 한 줄**: 유료화 성공은 오케스트레이션 구역에서 먼저 난다.

| Horizon | 기간 | 전망 |
|---------|------|------|
| H1 (단기) | ~6개월 | ③ 사용량·② 모니터 구역 통폐합. 무료 오픈소스가 표준을 굳힌다 |
| H2 (중기) | 1~2년 | ⑤ 크로스 에이전트 오케스트레이션이 유료 전환 성공 구역이 된다. 팀 계층 제품 등장 |
| H3 (장기) | 3~5년 | 컴패니언 레이어가 비코딩 범용 에이전트로 확장. 모바일 원격 제어가 표준화 |

Predictions Calibration을 붙인다.

- **[전망]** 2027-Q1까지 1차 제공자(Anthropic·OpenAI)가 세션 모니터·펫·사용량 표시 중 최소 2종을 기본 기능으로 추가 흡수한다. 확률: 가능성 높음(60% 초과). 기각 조건: 2027-Q1까지 Claude Buddy·Agent View 외 신규 내장 유틸이 나오지 않으면 이 전망은 틀린 것. 검증 시점: 2027-Q1.
- **[전망]** 2027-Q2까지 ⑤ 오케스트레이션 구역에서 유료 팀 요금제로 연 매출 100만 달러를 넘기는 개인·소규모 제품이 최소 1곳 나온다. 확률: 시나리오(60% 미만). 검증 시점: 2027-Q2.

### 4-2. 리스크와 대응 — 플랫폼 종속과 1차 흡수가 최대 위협이다

**핵심 한 줄**: 해자는 크로스 벤더 중립성이다.

- **플랫폼 종속 (리스크 높음)**: Anthropic·OpenAI가 API·훅 스펙을 바꾸면 유틸 앱이 무력화된다. 대응: 단일 벤더에 묶지 않고 다중 provider를 추상화한다. CodexBar가 50개 이상 provider를 덮는 방식이 참고 사례다.
- **커모디티화 (리스크 높음)**: 단순 래퍼는 무료화 압력에 지워진다. 대응: 리뷰·오케스트레이션 같은 워크플로를 제품 안으로 소유해 전환 비용을 만든다.
- **1차 흡수 (리스크 중간)**: Anthropic은 이미 Claude Buddy와 Agent View를 내장했다. 1차 제공자는 자사 도구만 감싼다. 대응: 크로스 벤더 중립성(Claude·Codex·Gemini 통합)으로 1차가 못 가는 자리를 지킨다.

### 4-3. 행동 등급 — Now / Next / Later

| 등급 | 시점 | 내용 |
|------|------|------|
| Now | 이번 분기 | 크로스 에이전트 세션 통합 대시보드 PoC. 담당 제품팀, KPI 주간 활성 세션 수 |
| Next | 3~6개월 | 자리 비움 모바일 제어(알림→원격 승인) 프로토타입. 담당 제품·모바일 |
| Later | 6개월+ | 비코딩 범용 에이전트로 모니터링 확장 검토. 담당 전략 |

### 4-4. 행동 요청 — 지형의 빈칸을 이번 분기에 검증한다

과열 구역을 피하고, 통합·중립·자리 비움이라는 세 빈칸 중 하나로 이번 분기 PoC를 착수한다. 검증 질문은 하나다. "무료 오픈소스가 못 주는 통합 가치에 팀이 돈을 내는가."

### 4-5. 지난 분기 예측 회고

이 주제는 첫 발행이므로 지난 분기 예측 회고를 면제한다. 다음 분기부터 위 4-1 예측 2건을 검증 시점에 회고한다.

---

## Appendix — 실측 제품 카탈로그 (32종, URL 검증 완료)

수집·검증한 전체 제품이다. 스타·라이선스는 2026-07-20 기준이며, 사이트 403 등으로 세부가 미확정인 항목은 "미확정"으로 표기한다.

### ① 상시실행·전원관리
| 제품 | URL | 유형·팩트 |
|------|-----|-----------|
| agents-sleep-preventer | github.com/CharlonTank/agents-sleep-preventer | macOS 메뉴바+CLI, MIT, ~9 스타 |
| Hold My Lid | holdmylid.app | macOS 메뉴바, 가격·저자 미확정 |
| caffeinate | ss64.com/mac/caffeinate.html | macOS 내장 CLI (기준선) |
| Amphetamine | apps.apple.com/app/id937984704 | macOS, 무료 |
| KeepingYouAwake | github.com/newmarcel/KeepingYouAwake | macOS, MIT, 6.8k 스타 |

### ② 세션 모니터·알림
| 제품 | URL | 유형·팩트 |
|------|-----|-----------|
| so-agentbar | github.com/sotthang/so-agentbar | macOS 메뉴바, MIT, ~13 스타 |
| Claude Status | github.com/gmr/claude-status | macOS, BSD-3, 53 스타 |
| AgentBell | agentbell.dev | macOS 메뉴바+컴패니언, 유료 옵션, 세부 미확정 |
| AI Done Now | aidonenow.com/codex-cli-notifications | macOS, Codex 알림 |
| CodexMonitor | github.com/Dimillian/CodexMonitor | 크로스플랫폼, MIT, 4.2k 스타 (⑤ 교차) |

### ③ 사용량·비용 추적
| 제품 | URL | 유형·팩트 |
|------|-----|-----------|
| ccusage | github.com/ryoppippi/ccusage | CLI, MIT, 17.3k 스타 |
| CodexBar | github.com/steipete/codexbar | macOS 메뉴바+CLI, MIT, 18.7k 스타 |
| Claude-Code-Usage-Monitor | github.com/Maciek-roboblog/Claude-Code-Usage-Monitor | 크로스플랫폼, MIT, 8.5k 스타 |
| ClaudeBar | github.com/tddworks/ClaudeBar | macOS 메뉴바, MIT, 1.3k 스타 |
| AI Token Monitor | github.com/soulduse/ai-token-monitor | 크로스플랫폼, MIT, 282 스타 |
| SessionWatcher | sessionwatcher.com | macOS, $6.99 일회성 |
| Tokcat | github.com/handlecusion/tokcat | macOS 메뉴바, MIT, ~23 스타 (⑥ 교차) |

### ④ 입력장치·UI 활용
| 제품 | URL | 유형·팩트 |
|------|-----|-----------|
| CodeIsland | github.com/wxtsky/CodeIsland | macOS 노치, MIT, 2.1k 스타 |
| Vibe Island | vibeisland.app | macOS 노치, $19.99 일회성 |
| Pookify | github.com/eyadhammouda/pookify | macOS 노치, MIT, 36 스타 |
| KeyGhost | keyghost.dev | macOS, CapsLock 런처, MIT |
| HyperCaps | producthunt.com/products/hypercaps-for-macos | macOS, CapsLock 리매핑 |

### ⑤ 대시보드·오케스트레이션
| 제품 | URL | 유형·팩트 |
|------|-----|-----------|
| Vibe Kanban | github.com/BloopAI/vibe-kanban | Apache-2.0, 27.5k 스타 (sunsetting 배너) |
| opcode (옛 Claudia) | github.com/getAsterisk/claudia | 데스크톱 GUI, AGPL-3.0, 22.2k 스타 |
| Claude Squad | github.com/smtg-ai/claude-squad | TUI, AGPL-3.0, 8.1k 스타 |
| Conductor | conductor.build | macOS, 병렬 worktree |
| Crystal → Nimbalyst | github.com/stravu/crystal | 데스크톱, MIT, 3.1k 스타 (deprecated) |
| CCManager | github.com/kbwo/ccmanager | CLI, MIT, 1.2k 스타 |

### ⑥ 재미·펫·게이미피케이션
| 제품 | URL | 유형·팩트 |
|------|-----|-----------|
| Agent Cat | agentcat.app | 크로스플랫폼, 프리미엄($6.99/월), 부분 오픈소스 |
| Claude Buddy (/buddy) | claudefa.st/blog/guide/mechanics/claude-buddy | Anthropic 1차 내장 (구분 대상) |
| Tamamon | producthunt.com/products/tamamon-a-tiny-desktop-pet-that-grows | macOS, 무료 베타 |
| claude-code-tamagotchi | github.com/Ido-Levi/claude-code-tamagotchi | statusline 펫, MIT, 431 스타 |

주의점 세 가지. 첫째, Claude Buddy와 Agent View(2026-05-11 출시)는 Anthropic 1차 기능이므로 인디 생태계와 구분한다. 둘째, Hold My Lid는 동명의 무관한 .com 사이트가 별개로 존재한다. 셋째, ClaudeBar는 tddworks와 kiminmonaco 두 동명 repo가 있으며 본 리포트는 tddworks 쪽을 가리킨다. 확인 불가로 남긴 항목(Macchiato 등)은 URL 미확정으로 카탈로그에서 제외했다.

---

## Glossary — 이 리포트에서 쓴 용어

| 약어·용어 | 풀어 쓰기 | 한국어 설명 |
|-----------|-----------|-------------|
| ARR / 런레이트 매출 | Annual Recurring Revenue / run-rate | 현재 월 매출을 연 단위로 환산한 반복 매출 |
| CLI | Command Line Interface | 명령줄 인터페이스 |
| GUI | Graphical User Interface | 그래픽 사용자 인터페이스 |
| TUI | Terminal User Interface | 터미널 안에서 도는 텍스트 UI |
| IDE | Integrated Development Environment | 통합 개발 환경 |
| MCP | Model Context Protocol | 에이전트-도구 연결 개방 표준 |
| SDK | Software Development Kit | 개발 도구 모음 |
| PoC | Proof of Concept | 개념 검증 |
| npm | Node Package Manager | Node.js 패키지 배포·설치 도구 |
| worktree | git worktree | 한 저장소를 여러 작업 폴더로 분리하는 git 기능 |
| 컴패니언 레이어 | companion layer | 에이전트를 감시·조율·동반하는 유틸 앱 층 |

---

## 출처

### Tier 0 (1차 — 기관·기업 공식)
- Anthropic — [Claude Code $1B 마일스톤·Bun 인수](https://www.anthropic.com/news/anthropic-acquires-bun-as-claude-code-reaches-usd1b-milestone)
- Anthropic — [Series G, 런레이트 25억 달러·GitHub 커밋 4%](https://www.anthropic.com/news/anthropic-raises-30-billion-series-g-funding-380-billion-post-money-valuation)
- Anthropic — [Claude Code 사용 패턴 연구(주 20시간)](https://www.anthropic.com/research/claude-code-expertise)
- Anthropic — [Model Context Protocol 발표](https://www.anthropic.com/news/model-context-protocol)
- Anthropic — [Claude Code 확장 표면 문서(훅·MCP)](https://code.claude.com/docs/en/mcp)
- OpenAI / TechCrunch — [Codex 출시(2025-05-16)](https://techcrunch.com/2025/05/16/openai-launches-codex-an-ai-coding-agent-in-chatgpt/)
- a16z — [The Trillion Dollar AI Software Development Stack](https://a16z.com/the-trillion-dollar-ai-software-development-stack/)

### Tier 1 (준1차 — 전문 매체·레지스트리)
- Fortune — [Boris Cherny "수만 개 에이전트 관리"](https://fortune.com/2026/06/08/anthropics-boris-cherny-creator-of-claude-code-says-there-are-days-he-manages-tens-of-thousands-of-ai-agents-at-once/)
- npm — [@openai/codex 다운로드](https://www.npmjs.com/package/@openai/codex)
- npm — [@anthropic-ai/claude-code 다운로드](https://www.npmjs.com/package/@anthropic-ai/claude-code)

### 제품 출처 (GitHub·공식 사이트, URL 검증)
- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) · [ccusage](https://github.com/ryoppippi/ccusage) · [CodexBar](https://github.com/steipete/codexbar) · [Claude-Code-Usage-Monitor](https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor) · [ClaudeBar](https://github.com/tddworks/ClaudeBar) · [AI Token Monitor](https://github.com/soulduse/ai-token-monitor)
- [Vibe Kanban](https://github.com/BloopAI/vibe-kanban) · [opcode/Claudia](https://github.com/getAsterisk/claudia) · [Claude Squad](https://github.com/smtg-ai/claude-squad) · [Conductor](https://conductor.build) · [Crystal](https://github.com/stravu/crystal) · [CCManager](https://github.com/kbwo/ccmanager) · [CodexMonitor](https://github.com/Dimillian/CodexMonitor)
- [so-agentbar](https://github.com/sotthang/so-agentbar) · [Claude Status](https://github.com/gmr/claude-status) · [AgentBell](https://agentbell.dev) · [AI Done Now](https://www.aidonenow.com/codex-cli-notifications)
- [agents-sleep-preventer](https://github.com/CharlonTank/agents-sleep-preventer) · [Hold My Lid](https://holdmylid.app) · [KeepingYouAwake](https://github.com/newmarcel/KeepingYouAwake) · [Amphetamine](https://apps.apple.com/us/app/amphetamine/id937984704)
- [CodeIsland](https://github.com/wxtsky/CodeIsland) · [Vibe Island](https://vibeisland.app) · [Pookify](https://github.com/eyadhammouda/pookify) · [KeyGhost](https://keyghost.dev)
- [Agent Cat](https://agentcat.app/en) · [Tokcat](https://github.com/handlecusion/tokcat) · [Tamamon](https://www.producthunt.com/products/tamamon-a-tiny-desktop-pet-that-grows) · [claude-code-tamagotchi](https://github.com/Ido-Levi/claude-code-tamagotchi)

<!-- nav-start -->
---

← [이전 2026-07-18](<20260718-AI-심층분석-claude-모바일-앱의-cowork-기능동작활용법>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-07-24](<20260724-AI-마케팅-apple-personal-context>) →
<!-- nav-end -->
