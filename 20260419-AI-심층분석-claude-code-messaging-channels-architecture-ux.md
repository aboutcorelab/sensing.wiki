---
title: Claude Code를 Telegram, Discord, iMessage 채널로 사용하는 방식 — 기술적 아키텍처·컨셉·UX 비교 심층 분석
date: 2026-04-19
type: marketing-deep-analysis
topic_slug: claude-code-messaging-channels-architecture-ux
author: 어바웃코어랩 AI 마케팅 준비팀
sources_total: 13
credible_source_ratio: 84.6%
---

# Claude Code를 Telegram, Discord, iMessage 채널로 사용하는 방식
## 기술적 아키텍처·컨셉·UX 비교 심층 분석 (2026-04-19)

---

## Executive Summary

**목적 선언.** 본 리포트는 2026년 3월 20일 Anthropic이 research preview로 공식 발표한 [Claude Code Channels](https://code.claude.com/docs/en/channels) 기능을 Telegram·Discord·iMessage 세 채널에 걸쳐 기술 아키텍처, 컨셉, UX 관점에서 10가지 비교 축으로 해부한다. 개발자·PM·리서처·오너 등 페르소나별 채널 선택 가이드와 조합 전략까지 제시하여, "Claude Code를 어디에서 어떻게 불러서 쓸 것인가"에 대한 의사결정 근거를 제공한다.

![Use channels to push messages, alerts, and webhooks into your Claude Code session from an MCP server. Forward CI results, chat messages, and monito...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260419/20260419_item_01.webp)
*Use channels to push messages, alerts, and webhooks into your Claude Code session from an MCP server. Forward CI results, chat messages, and monito...*
*출처: [Push events into a running session with channels - Claude Code Docs](https://code.claude.com/docs/en/channels)*


**Situation.** Claude Code는 지난 1년간 터미널·IDE 중심의 에이전틱 코딩 도구에서, 외부 시스템과 양방향으로 연결되는 플랫폼형 제품으로 진화했다. 2026년 3월 Channels 기능이 도입되면서 터미널 앞에 앉아 있지 않아도 메시징 앱으로 세션을 "건드릴" 수 있는 구조가 공식화됐다. Telegram과 Discord가 먼저 출시됐고, 약 일주일 뒤 iMessage가 추가됐다.

**Complication.** 세 채널은 겉보기엔 "메시지로 Claude Code 조작하기"라는 동일한 결과를 내지만, 내부 구현(Bot API long polling, Gateway WebSocket, AppleScript+chat.db SQLite 폴링)과 보안 모델(BotFather 토큰 기반 allowlist vs macOS TCC + self-chat 화이트리스트), 첨부·히스토리 지원 여부가 크게 다르다. 여기에 Claude Code plugin 시스템이 research preview 상태라는 점, iMessage 채널에서 permission relay 관련 보안 취약점([Issue #1010](https://github.com/anthropics/claude-plugins-official/issues/1010))이 실제로 보고됐다는 점은 섣부른 선택 시 조직 보안 정책에 구멍을 낼 수 있음을 시사한다.

![Official, Anthropic-managed directory of high quality Claude Code Plugins. - anthropics/claude-plugins-official](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260419/20260419_item_03.webp)
*Official, Anthropic-managed directory of high quality Claude Code Plugins. - anthropics/claude-plugins-official*
*출처: [GitHub - anthropics/claude-plugins-official: Official, Anthropic-managed directory of high quality Claude Code Plugins.](https://github.com/anthropics/claude-plugins-official)*


![I was just setting this up and trying to self message but then I kept hearing the message sent sound from Mac OS a bunch of times and one of those ...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260419/20260419_item_02.webp)
*I was just setting this up and trying to self message but then I kept hearing the message sent sound from Mac OS a bunch of times and one of those ...*
*출처: [iMessage - Permission prompts sent to unrelated contacts via polluted SELF set · Issue #1010 · anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official/issues/1010)*


**Resolution.** 세 채널은 대체재가 아니라 "사용자의 디바이스·조직·워크플로우"에 따라 선택되어야 하는 보완재다. 본 리포트의 결론을 한 문장으로 요약하면 다음과 같다: **"단일 개발자 모바일 리모트 → Telegram, 팀 협업·온콜 → Discord, macOS 프라이버시·제로 설정 → iMessage, 커스텀 이벤트(CI/모니터링)는 직접 만든 webhook 채널."**

**주요 의사결정 포인트 3가지:**
1. **공식 릴리즈 타임라인**: Channels는 Claude Code v2.1.80+ 필수, permission relay는 v2.1.81+. Free 플랜 미지원, Pro/Max/Team/Enterprise 필요.
2. **조직 보안**: Team/Enterprise는 `channelsEnabled`와 `allowedChannelPlugins` 관리형 설정으로 채널 가용성을 명시 통제. 승인 없이 플러그인 사용 불가.
3. **기술 부채 회피**: 서드파티(OpenClaw, RichardAtCT/claude-code-telegram, ccgram) 대신 공식 [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) 사용이 장기 유지보수·보안 패치 측면에서 유리.

---

## 1. 주요 관심 이슈

### 1.1 "왜 지금 메시지로 Claude Code를 쓰는가"

Anthropic이 Channels를 출시하기 전까지 "원격으로 Claude Code에 지시한다"는 요구는 서드파티 도구([OpenClaw](https://github.com/clawdbot/clawdbot), [RichardAtCT/claude-code-telegram](https://github.com/RichardAtCT/claude-code-telegram), [jsayubi/ccgram](https://github.com/jsayubi/ccgram) 등)가 메우고 있었다. 서드파티 방식은 일반적으로 (1) 공개 웹훅 포트를 열거나 (2) 별도 서버를 두어 Bot API ↔ Claude Code CLI를 중계했으며, 이로 인해 **머신 외부 공격 표면 노출**과 **토큰·권한 관리 분산**이라는 두 가지 리스크를 안고 있었다.

[VentureBeat 보도](https://venturebeat.com/orchestration/anthropic-just-shipped-an-openclaw-killer-called-claude-code-channels)에 따르면 Anthropic은 Channels를 "OpenClaw killer"로 포지셔닝하며, (1) 머신 외부에 인바운드 포트를 열지 않는 로컬 폴링, (2) Anthropic-maintained allowlist 기반 플러그인, (3) 페어링 코드로 특정 사용자 ID에 잠금 — 이라는 세 가지 축으로 차별화했다.

### 1.2 실무 시사점

MacStories 에디터는 출시 당일 iPhone만으로 Telegram 채널을 통해 **iOS 빌드·배포·팟캐스트 처리**까지 수행한 경험을 공유했다 ("Accessing Mac-only tools from an iPhone felt like gaining capabilities that iOS simply doesn't have"). 이는 채널이 단순 "알림 수신기"가 아니라 **디바이스 간 역량 이식(capability portability)** 의 수단이 됐음을 방증한다.

### 1.3 리스크 시그널

반면 출시 한 달이 채 지나지 않아 [iMessage permission-relay SELF 오염 버그](https://github.com/anthropics/claude-plugins-official/issues/1010)와 [메타데이터 스푸핑을 통한 임의 도구 실행 취약점(Issue #5009)](https://github.com/anthropics/claude-code/issues/5009)이 보고되면서, **research preview 단계의 보안 성숙도가 프로덕션 기준에는 아직 미달**임이 드러났다. 이는 리포트 후반부에서 상세히 다룬다.

---

## 2. 배경 및 현황

### 2.1 Claude Code Channels란 무엇인가

Anthropic 공식 문서([code.claude.com/docs/en/channels](https://code.claude.com/docs/en/channels))는 Channel을 다음과 같이 정의한다.

> "A channel is an MCP server that pushes events into your running Claude Code session, so Claude can react to things that happen while you're not at the terminal."

핵심은 **"실행 중인 세션에 이벤트를 푸시한다"**이다. 전통적인 MCP 서버는 Claude가 필요할 때 pull하는 "on-demand query" 모델인 반면, Channel은 `claude/channel` capability를 선언하여 **외부 이벤트를 내부로 불러들이는 역방향 push** 모델을 구현한다 ([Channels reference](https://code.claude.com/docs/en/channels-reference)).

### 2.2 플러그인 마켓플레이스 구조

Channels는 Claude Code의 plugin 시스템 위에 동작한다. 공식 플러그인은 [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) 레포지토리의 `external_plugins/` 하위에 있으며, 현재 research preview에서는 다음 4개가 기본 허용 목록(allowlist)에 포함된다.

| 플러그인 | 위치 | 용도 |
|---------|------|------|
| `telegram@claude-plugins-official` | `external_plugins/telegram/` | Telegram Bot API 기반 양방향 채팅 |
| `discord@claude-plugins-official` | `external_plugins/discord/` | Discord Gateway WebSocket 양방향 |
| `imessage@claude-plugins-official` | `external_plugins/imessage/` | macOS chat.db + AppleScript |
| `fakechat@claude-plugins-official` | `external_plugins/fakechat/` | localhost 브라우저 UI 데모 |

사용자는 `/plugin marketplace add anthropics/claude-plugins-official` → `/plugin install <name>@claude-plugins-official` 순으로 설치하고, `claude --channels plugin:<name>@claude-plugins-official`로 세션 시작 시 활성화한다.

### 2.3 요구 환경

- **Claude Code 버전**: v2.1.80 이상(기본), v2.1.81 이상(permission relay).
- **인증**: `claude.ai` 로그인 필수 — Console/API key 인증은 미지원.
- **요금제**: Free 플랜 미지원. Pro/Max/Team/Enterprise에서 사용 가능.
- **조직 통제**: Team/Enterprise는 기본 off. 관리자가 `channelsEnabled: true` 설정 필요.
- **런타임**: 공식 플러그인 3종 모두 **[Bun](https://bun.sh)** 필수 (Node.js/Deno로 실행 시 예기치 못한 오류 가능).

---

## 3. 심층 분석 — 10가지 축 × 3개 채널

### 3.1 축 ①: 연결 메커니즘 (Bot API, Webhook, AppleScript, MCP 서버)

| 채널 | 프로토콜 | 세부 메커니즘 | 공식 API 문서 |
|------|----------|--------------|-------------|
| **Telegram** | Bot API (long polling) | MCP 서버가 `getUpdates`로 폴링, 웹훅 미사용(외부 포트 미노출) | [core.telegram.org/bots/api](https://core.telegram.org/bots/api) |
| **Discord** | Gateway (WebSocket) | 상시 연결 유지, Message Content Intent 활성화 필수 | [discord.com/developers](https://discord.com/developers/applications) |
| **iMessage** | chat.db SQLite 폴링 + osascript(AppleScript) | 1초 주기 `ROWID > watermark` 쿼리, 아웃바운드는 `tell application "Messages" to send` | [AppleScript Messages](https://developer.apple.com/library/archive/documentation/AppleScript/Conceptual/AppleScriptLangGuide/) |

**공통**: 세 채널 모두 최종적으로는 MCP 서버(stdio transport, `@modelcontextprotocol/sdk` 사용)이며, Claude Code가 subprocess로 spawn한다. `claude/channel` capability 선언을 통해 `notifications/claude/channel` 이벤트를 푸시한다.

**핵심 차이:** Telegram/Discord는 "외부 플랫폼 서버와 로컬 플러그인 간의 API 연결"이 필요하지만, iMessage는 **로컬 머신 내부에서 자기완결**한다. 이는 후술할 프라이버시·지연시간·의존성 축에서 결정적 차이를 만든다.

### 3.2 축 ②: 인바운드·아웃바운드 처리 방식

#### Telegram
- **인바운드**: Bot API long polling → MCP가 수신 → `<channel source="telegram" chat_id="...">` 태그로 세션에 주입.
- **아웃바운드 도구**: `reply(chat_id, text, reply_to, files)`, `react(message_id, emoji)`, `edit_message(message_id, text)` — 3종.
- **텍스트 자동 청킹**: Telegram의 4096자 메시지 제한을 자동 분할.
- **메시지 대기열 없음**: 세션 다운 시 수신 불가 — "the bot only sees messages as they arrive".

#### Discord
- **인바운드**: Gateway WebSocket 실시간 스트리밍 → Message Content Intent로 콘텐츠 접근.
- **아웃바운드 도구**: `reply`, `react`, `edit_message`에 더해 `fetch_messages(channel_id, limit≤100)`, `download_attachment(attachment_id)` — **5종** (Telegram보다 2개 많음).
- **길드/스레드 지원**: DM 외 서버 채널, 스레드 회신 모두 지원.
- **세션 재시작 복구**: `fetch_messages`로 최대 100개 히스토리 조회하여 누락분 파악 가능.

#### iMessage
- **인바운드**: chat.db 1초 폴링. 부팅 시점 `MAX(ROWID)`를 watermark로 설정하여 과거 메시지 재생 방지.
- **아웃바운드**: `osascript`로 AppleScript 명령 실행, 텍스트와 chat GUID를 argv로 전달하여 escaping 안전성 확보.
- **도구 제약**: AppleScript는 **tapback, edit, thread 회신 불가** (Apple 비공개 API). reply만 가능하며 react/edit_message 미지원.
- **히스토리 풍부**: chat.db에 모든 과거 메시지가 있어 전체 검색·조회 가능 (다른 두 채널 대비 강점).

### 3.3 축 ③: 첨부파일·미디어 처리

| 항목 | Telegram | Discord | iMessage |
|------|----------|---------|----------|
| 최대 파일 크기 | **50MB/파일** | 25MB/파일 | 사실상 macOS·Apple ID 한도 |
| 파일 수/메시지 | 제한 명시 없음(순차) | **최대 10개** | 1개/메시지(별도 전송) |
| 이미지 처리 | `.jpg/.png/.gif/.webp` 자동 포토 프리뷰 | 메타데이터만 표시, on-demand download | chat.db 내 절대 경로 접근, 첫 이미지 surface |
| 자동 다운로드 | **예** (수신 즉시 `~/.claude/channels/telegram/inbox/`) | **아니오** (opt-in, `download_attachment` 호출 필요) | chat.db 경로 그대로 읽음 |
| 이미지 압축 | Telegram 자동 압축(원본 원할 시 "Send as File" 길게 누르기) | 압축 없음 | 압축 없음 |

**실무 시사:**
- **대용량 원본 이미지 분석** → Telegram(50MB) 또는 iMessage(로컬 직접 접근) 유리.
- **다중 파일 일괄 업로드** → Discord(10개/메시지)가 가장 편리.
- **on-demand 다운로드 전략** → Discord가 메타데이터로 판단 후 내려받아 대역폭·디스크 효율적.

### 3.4 축 ④: 인증/접근 제어 모델 (pairing, allowlist, PAT)

| 단계 | Telegram | Discord | iMessage |
|------|----------|---------|----------|
| 1차 인증 | **BotFather 토큰** (`TELEGRAM_BOT_TOKEN`) | **Developer Portal 토큰** (`DISCORD_BOT_TOKEN`) | 없음 (macOS TCC Full Disk Access) |
| 토큰 저장 | `~/.claude/channels/telegram/.env` | `~/.claude/channels/discord/.env` | 해당 없음 |
| 2차 인증(페어링) | DM → 6자 페어링 코드 → `/telegram:access pair <code>` | DM → 페어링 코드 → `/discord:access pair <code>` | **self-chat 자동 통과**, 타 연락처는 `/imessage:access allow <handle>` |
| 접근 정책 | `/telegram:access policy allowlist` | `/discord:access policy allowlist` | 기본 allowlist, `IMESSAGE_ACCESS_MODE=static/dynamic` |
| SMS 취급 | 해당 없음 | 해당 없음 | `IMESSAGE_ALLOW_SMS=false` (기본, 스푸핑 방지) |
| 권한 릴레이 | v2.1.81+에서 `claude/channel/permission` capability 지원 | 동일 | 지원하나 **SELF 오염 버그로 취약점 발생** ([Issue #1010](https://github.com/anthropics/claude-plugins-official/issues/1010)) |

**핵심 원칙** (Anthropic 공식 지침):
- **발신자 ID로 게이팅**: `message.from.id` 기준, `message.chat.id`(방 ID)로 게이팅하면 그룹 채팅 멤버 전체가 세션 주입 가능해짐 — 이는 프롬프트 인젝션 벡터.
- **접근 제어 뮤테이션은 오직 터미널에서**: 수신 메시지로 allowlist 변경 불가 — 프롬프트 인젝션으로 자기 자신을 allowlist에 넣는 공격 차단.
- **페어링 코드 포맷**: permission relay의 request_id는 **l(소문자 엘) 제외 a-z 5자리**. 폰 키보드에서 1/I와 혼동 방지.

### 3.5 축 ⑤: 세션 지속성·컨텍스트 유지

**공통 제약**: 모든 Channels는 **실행 중인 Claude Code 세션에 이벤트를 전달**한다. 세션이 닫혀 있으면 메시지는 소실된다("no message queue, your computer must stay on").

- **Telegram**: Bot API에 쌓이는 메시지를 재조회할 방법이 없음 → 세션 다운 시점의 메시지는 영구 소실 가능.
- **Discord**: `fetch_messages`로 최대 100개 복구 가능 — 세션 재시작 후 "catching up" 워크플로우 가능.
- **iMessage**: chat.db가 계속 기록되므로 세션 재시작 후 `chat_messages` 도구로 full history 접근 — **세션 복구력이 가장 강함**.

**실무 베스트 프랙티스**: 24/7 가용성이 필요하면 `tmux new-session -d -s claude "claude --channels plugin:telegram@claude-plugins-official"` 같은 디태치 세션으로 상시 실행. macOS 재부팅 후 자동 복구는 launchd 데몬이나 `caffeinate` 조합이 권장된다.

### 3.6 축 ⑥: 지연시간·처리량

벤치마크 수치는 공식 문서·주요 테크 미디어에 명시된 바 없어 구조적 추론으로 접근한다.

| 채널 | 이론적 지연 | 병목 구간 | 처리량 한계 |
|------|-----------|---------|-----------|
| **Discord** | 가장 낮음 (~수백 ms) | Gateway WebSocket 홉 | Discord rate limit (50 req/sec per token) |
| **iMessage** | 중간 (~1s 폴링 + AppleScript) | chat.db 폴링 주기 | macOS Messages 자체 throttle (Apple이 간헐적으로 조절) |
| **Telegram** | 가장 높음 가능성 (long polling, 수초 가능) | Bot API 폴링 + 글로벌 네트워크 | Bot API 30 msg/sec, 동일 chat 1 msg/sec |

**체감 UX 관점에서**: Telegram의 "봇이 입력 중입니다" 인디케이터가 체감 지연을 완화한다. Discord도 자동 typing indicator가 활성화된다. iMessage는 Apple 정책상 typing indicator를 봇이 흉내낼 수 없다.

### 3.7 축 ⑦: 히스토리·검색 지원

| 기능 | Telegram | Discord | iMessage |
|------|----------|---------|----------|
| 과거 메시지 조회 | **불가** (Bot API 제약) | 가능 (`fetch_messages` 최대 100) | **가능** (chat.db 무제한) |
| 전문 검색 | 불가 | 제한적 (Discord UI 검색 별도) | **가능** (SQLite 쿼리) |
| 첨부 히스토리 | 불가 | 가능 | 가능 (파일 경로 보존) |

**페르소나 시사점**: 리서처·PM이 "지난주 Claude와 나눈 대화 전체를 요약해 달라"처럼 **회고·자료화** 용도로 쓸 때 iMessage > Discord >> Telegram 순으로 유리하다.

### 3.8 축 ⑧: 프라이버시·보안

**Telegram**
- Bot 메시지는 Telegram 서버 경유 (E2EE 아님 — Secret Chat은 봇 미지원).
- Bot 토큰 노출 시 임의 메시지 발송 가능 — 토큰 롤테이션 필수.
- 서버 리전: Telegram 글로벌(암호화는 MTProto, E2EE 아님).

**Discord**
- Discord 서버 중계, Message Content Intent 부여 시 메시지 본문 로그 가능.
- Discord 운영 정책상 자동화된 시스템 관리자 권한 봇은 리뷰 대상.
- 엔터프라이즈 채널 로그 컴플라이언스 이슈 가능.

**iMessage**
- Apple 기기 간 E2EE 유지, 메시지가 macOS 밖으로 나가지 않음.
- **로컬성 최대**: 외부 토큰·서버 없음, chat.db만 로컬 접근.
- Full Disk Access 필요 → 터미널이 전체 파일 접근권 획득(반대로 terminal 자체가 공격 대상 될 경우 피해 범위 큼).

**알려진 취약점 (research preview 단계):**
1. [Issue #1010](https://github.com/anthropics/claude-plugins-official/issues/1010): iMessage permission-relay의 SELF 핸들 인식 버그로 권한 요청 프롬프트(도구 이름, 입력 미리보기, 5자리 승인 코드 포함)가 **무관한 연락처에 SMS로 발송**되는 사례.
2. [Issue #5009](https://github.com/anthropics/claude-code/issues/5009): iMessage 메타데이터 스푸핑으로 특수 제작된 SMS를 통해 **임의 도구 실행**(예: Stripe API 호출로 쿠폰 생성)이 가능한 취약점.

**대응 방안**:
- `IMESSAGE_ALLOW_SMS=false` 기본값 유지.
- 민감한 작업은 `--dangerously-skip-permissions` 금지, permission relay 의존 최소화.
- research preview 단계에서는 **최소 권한 원칙**으로 tool allow-list 설정, Bash/Write 도구 접근을 프로젝트별로 명시 제한.

### 3.9 축 ⑨: 대표 사용 시나리오

#### Telegram
- **개인 개발자 모바일 원격**: iPhone/Android에서 퇴근 후 "빌드 실패 원인 분석해 줘", "이 PR 리뷰 코멘트 달아 줘" 지시.
- **간단한 봇 워크플로우**: 단일 사용자 DM 기반으로 빠르게 설정(5분), 소규모 자동화.
- **비개발자 가상 EA**: 기술 배경 낮은 사용자에게도 친숙한 인터페이스.

#### Discord
- **팀 온콜·인시던트 대응**: `#incident` 채널에 봇을 초대하여 온콜 엔지니어 전원이 같은 맥락에서 Claude와 상호작용.
- **오픈소스 커뮤니티 Q&A**: 컨트리뷰터가 DM으로 코드베이스 질문 → Claude가 로컬 리포 기반 답변.
- **비동기 코드 리뷰**: 스레드별 컨텍스트 유지로 여러 PR을 병렬 처리.
- **첨부 중심 워크플로우**: 로그 파일·스크린샷·CSV 다수 업로드 후 분석 요청.

#### iMessage
- **macOS 파워유저의 zero-config 개인 비서**: "텍스트한 번 → Claude 응답" 수준의 최소 마찰.
- **프라이버시 극대화 환경**: 법무·HR·금융 등 외부 서버 경유 금지 요구사항.
- **Apple 생태계 워크플로우**: Shortcuts, Siri와의 조합으로 음성 → iMessage → Claude 체인 구성.

#### 커스텀 채널(webhook receiver)
- **CI 실패 알림** → Claude가 이미 디버깅 맥락 로드된 세션에서 즉시 분석 착수.
- **모니터링·에러 트래커**: Sentry, Datadog POST → Claude가 원인 조사·이슈 문서화.
- **배포 파이프라인 후크**: 배포 성공/실패 이벤트 수신 후 자동 롤백·노트 작성.

### 3.10 축 ⑩: 장단점·적합 페르소나

| 채널 | 장점 | 단점 | 적합 페르소나 |
|------|------|------|-------------|
| **Telegram** | 설정 최단(~5분), 50MB 파일, 자동 이미지 프리뷰, 모바일 강력, Bot API 안정성 | 히스토리 미지원, 외부 서버 경유, 이모지 제한, 압축 이슈 | 개인 개발자·기술 문외 EA·모바일 우선 사용자 |
| **Discord** | 실시간 Gateway, 히스토리 100개, 10 파일/메시지, 팀 채널, 커스텀 이모지, 스레드 | 설정 복잡(~10분), Message Content Intent 필요, 25MB 제한 | 팀·온콜 엔지니어·커뮤니티 운영자·PM |
| **iMessage** | 완전 로컬, E2EE, 무토큰, 풍부한 히스토리, self-chat zero-config, macOS 통합 | macOS 전용, Full Disk Access 리스크, AppleScript 기능 제약, **보안 취약점 보고됨** | macOS 파워유저·프라이버시 민감 역할·오너 |

---

## 4. 심층 분석 — Plugin 시스템과 MCP/subprocess 접근 방식 차이

### 4.1 세 가지 배포 모델

| 모델 | 설치 방법 | 버전 관리 | 활성화 플래그 | Research preview 허용 여부 |
|------|---------|---------|-------------|--------------------------|
| **공식 플러그인** | `/plugin install <name>@claude-plugins-official` | 마켓플레이스 버전 | `--channels plugin:<name>@claude-plugins-official` | **기본 허용** |
| **조직 내부 플러그인** | 자체 마켓플레이스 등록 후 `/plugin install` | 자체 관리 | `--channels plugin:<name>@<org-marketplace>` | `allowedChannelPlugins`에 명시해야 허용 |
| **raw MCP 서버 (커스텀)** | `.mcp.json` 수동 등록 | 수동 | `--dangerously-load-development-channels server:<name>` | **허용 안 됨 — 개발 플래그 필요** |

### 4.2 plugin 방식의 실익

공식 plugin 방식은 다음 4가지 이점이 있다.
1. **슬래시 명령 자동 등록**: `/telegram:configure`, `/telegram:access pair`, `/telegram:access policy allowlist` 같은 관리 UI.
2. **상태 디렉토리 규약**: `~/.claude/channels/<name>/.env`, `~/.claude/channels/<name>/inbox/` 표준화.
3. **업데이트 경로**: `/plugin marketplace update`로 최신 버전 획득 — 보안 패치 적용 용이.
4. **보안 리뷰**: Anthropic이 기본 allowlist 추가 시 보안 리뷰를 수행.

### 4.3 subprocess MCP 서버 방식의 유연성

반면 커스텀 webhook receiver 등은 raw MCP 서버 방식이 적합하다. [Channels reference](https://code.claude.com/docs/en/channels-reference) 문서는 `@modelcontextprotocol/sdk`만 있으면 Node/Bun/Deno 어디서든 구현 가능하다고 명시한다. 핵심 구현 요소는 다음과 같다.

```typescript
// 최소 구현 스켈레톤 (출처: Channels reference)
const mcp = new Server(
  { name: 'webhook', version: '0.0.1' },
  {
    capabilities: {
      experimental: { 'claude/channel': {} },        // 필수: 채널 리스너 등록
      tools: {},                                      // 양방향일 때만
    },
    instructions: 'Messages arrive as <channel source="webhook" ...>',
  },
);
await mcp.connect(new StdioServerTransport());
// 이후 mcp.notification({ method: 'notifications/claude/channel', params: {...} })
```

**선택 기준**:
- **범용 플랫폼 연동(Slack, WhatsApp 등)** → 커뮤니티가 플러그인화 → 마켓플레이스 제출.
- **사내 시스템 전용 알림(Jira, Jenkins, PagerDuty 등)** → raw MCP + `allowedChannelPlugins` 조직 허용.

---

## 5. 전략적 인사이트 — Best Practice & 선택 가이드

### 5.1 채널 조합 전략

| 사용 상황 | 권장 조합 | 근거 |
|---------|---------|------|
| 1인 개발자·풀타임 재택 | **Telegram + fakechat(테스트용)** | 빠른 설정, 모바일 강력. 로컬 테스트는 fakechat. |
| 2~10인 소규모 팀 | **Discord (+ 선택적 Telegram)** | 길드 채널 = 팀 채널. Telegram은 온콜 로테이션용 개인 채널. |
| 50인 이상 엔터프라이즈 | **Discord 내부 서버 + 커스텀 webhook 채널** | CI/모니터링 통합 + 팀 가시성. `channelsEnabled`·`allowedChannelPlugins` 관리 필수. |
| macOS 전용·프라이버시 중시 | **iMessage (+ Discord backup)** | 로컬 E2EE 우선, 팀 공유는 Discord. |
| 크로스 디바이스 (iPhone+Android+Windows) | **Telegram 단일** | iMessage는 macOS 종속, Discord는 모바일 앱 UX 복잡. |

### 5.2 Best Practice 체크리스트

**보안**
- [ ] `--dangerously-skip-permissions`는 신뢰 환경에서만. 원격 세션에서는 금지.
- [ ] permission relay는 신뢰 가능한 발신자만 `claude/channel/permission` capability 접근.
- [ ] 토큰은 환경변수 또는 `~/.claude/channels/<name>/.env`에 저장, git 제외.
- [ ] `/imessage:access` 설정은 `IMESSAGE_ALLOW_SMS=false` 유지.
- [ ] research preview 단계에서는 Bash/Write 도구를 프로젝트 `.claude/settings.json`에서 명시 제한.

**운영**
- [ ] tmux/launchd/systemd로 상시 세션 유지.
- [ ] `/plugin marketplace update` 정기 실행으로 보안 패치 수신.
- [ ] `--channels`에 전달하는 플러그인 목록을 세션 시작 명령에 고정(자동화 스크립트).
- [ ] Team/Enterprise는 `channelsEnabled`를 명시적으로 관리.

**개발**
- [ ] 커스텀 채널은 발신자 ID(`message.from.id`) 기반 게이팅.
- [ ] 룸 ID(`chat.id`)가 아닌 사용자 ID로 allowlist 구성.
- [ ] instructions 필드에 `<channel>` 태그 처리 가이드 명확히 기술.
- [ ] request_id 5자 포맷 준수 (a-z, l 제외).

### 5.3 페르소나별 의사결정 매트릭스

| 페르소나 | 1순위 채널 | 2순위 | 핵심 이유 |
|---------|---------|------|---------|
| **Solo 개발자** | Telegram | fakechat | 모바일 리모트, 5분 설정 |
| **Startup CTO/PM** | Discord | Telegram | 팀 협업, 온콜, 스레드 |
| **시니어 Backend 엔지니어** | Discord + webhook(custom) | Telegram | CI/배포 통합 |
| **리서처/데이터 사이언티스트** | iMessage (macOS) | Discord | 히스토리 검색, 프라이버시 |
| **프로덕트 오너/Exec** | Telegram | iMessage | 간결함, 최소 마찰 |
| **컴플라이언스 중심 조직** | iMessage 또는 커스텀 on-prem webhook | — | 로컬성, 외부 노출 최소화 |
| **오픈소스 메인테이너** | Discord (공개 서버) + Telegram(개인) | — | 커뮤니티 Q&A + 개인 제어 |

---

## 6. 리스크 요인

### 6.1 기술·보안 리스크

1. **Research preview 불확정성**: `--channels` 플래그 문법과 protocol contract가 변경될 수 있음. 자동화 파이프라인은 버전 고정 필요.
2. **플러그인 취약점 이력**: iMessage 관련 2건의 심각한 취약점(Issue #1010, #5009)은 preview 단계의 완성도 한계를 보여줌.
3. **Bun 의존성**: 공식 플러그인 3종 모두 Bun 필수. CI/CD 환경에서 Bun 부재 시 동작 불가.
4. **세션 지속성 부재**: 컴퓨터 다운 시 메시지 소실 — 미션 크리티컬 워크플로우에 사용 지양.
5. **토큰 관리**: Telegram/Discord Bot 토큰 노출 시 임의 메시지 발송 — 유출 모니터링·롤테이션 체계 필요.

### 6.2 조직·거버넌스 리스크

1. **조직 정책 미설정**: Team/Enterprise가 `channelsEnabled` 미설정 시 사용자가 Bot 토큰은 설정했으나 메시지는 도착하지 않는 **silent failure** — 온보딩 혼란.
2. **감사 추적**: 채널을 통한 Claude Code 조작은 CLI 히스토리 + 메시지 앱 로그 두 곳에 분산 — 컴플라이언스 로깅 설계 필요.
3. **사용자 ID 관리**: 직원 퇴사 시 allowlist에서 수동 제거 필요 — 자동화 미비 시 오프보딩 누락 가능.

### 6.3 대응 방안

- 프로덕션 핵심 경로는 **Standard MCP + Remote Control** 조합으로 대체, Channels는 보조 채널로 배치.
- iMessage 채널은 **v2.1.81+ 보안 패치 후**에 조직 승인.
- 분기 1회 토큰 롤테이션, 반기 1회 allowlist 감사.
- `.claude/settings.json`의 tool allow-list를 프로젝트 단위로 최소화.

---

## 7. 전망

**단기 (3~6개월)**: research preview 탈출 예상. Slack·WhatsApp 공식 플러그인 출시 가능성. Anthropic이 [플러그인 마켓플레이스](https://code.claude.com/docs/en/plugin-marketplaces)에서 커뮤니티 채널을 보안 리뷰 후 승인하는 프로세스 정착.

**중기 (6~12개월)**: 엔터프라이즈용 audit log, 조직 정책 관리 UI 강화. 커뮤니티 채널이 10~20종으로 확대되어 Jira·ServiceNow·PagerDuty·Sentry 등 SaaS 통합이 Cambrian Explosion 양상.

**장기 (12~24개월)**: "채널" 개념이 Claude Code 외 다른 Anthropic 에이전트 제품(Agent SDK 기반)으로 확장. AI 에이전트의 "이벤트 소싱 아키텍처"가 표준이 될 가능성.

---

## 8. 종합 의견 및 CTA

### 결론 요약
Claude Code Channels는 **"터미널 고정성"이라는 에이전트 도구의 구조적 제약을 메시지 push 아키텍처로 해소**한 중요한 전환점이다. Telegram·Discord·iMessage 세 채널은 동일 MCP 기반이면서도 Bot API / Gateway / AppleScript라는 근본 다른 전달 계층 위에 올라가 있어, **UX·보안·기능의 트레이드오프가 명확히 구분**된다.

### 한 줄 추천
> **"모바일 원격은 Telegram, 팀 협업은 Discord, macOS 프라이버시는 iMessage, 커스텀 이벤트는 자체 webhook 채널."**

### Call To Action (팀별 다음 액션)

**엔지니어링 팀 (1주 내)**
1. [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) 레포를 fork하거나 star → 업데이트 알림 수신.
2. fakechat 플러그인으로 로컬 테스트 — 5분 내 감 잡기.
3. 1개 채널(권장: Telegram) 파일럿 세팅, 개인 계정에서 1주간 사용.

**프로덕트/전략 팀 (2주 내)**
1. 조직 Claude Code 요금제 확인 — Pro/Max/Team/Enterprise 여부.
2. Team/Enterprise면 Admin에게 `channelsEnabled` 정책 문의.
3. 사내 "원격 개발 가이드라인" 문서에 채널 사용 규칙 추가.

**보안/컴플라이언스 팀 (4주 내)**
1. iMessage 채널은 공식 보안 패치 릴리즈 노트 확인 후 허용 여부 결정.
2. `allowedChannelPlugins`를 명시적으로 설정하여 무단 채널 차단.
3. 토큰 관리 표준(롤테이션 주기, 저장 위치) 수립.

**리더십/C-Level (분기 내)**
1. "AI 에이전트를 어디서 어떻게 호출할 것인가"를 전사 정책 수준에서 정의.
2. 생산성 KPI에 "모바일 원격 개발 세션 수"·"온콜 대응 시간 단축" 지표 포함.
3. 원격·비동기 근무 정책과 채널 활용의 접점 검토.

---

## 참고 자료 (Sources)

### Tier 0 — AI 기업 공식
- [Anthropic — Push events into a running session with channels](https://code.claude.com/docs/en/channels)
- [Anthropic — Channels reference](https://code.claude.com/docs/en/channels-reference)
- [Anthropic — Connect Claude Code to tools via MCP](https://docs.anthropic.com/en/docs/claude-code/mcp)
- [GitHub — anthropics/claude-plugins-official (Telegram)](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/telegram)
- [GitHub — anthropics/claude-plugins-official (Discord)](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/discord)
- [GitHub — anthropics/claude-plugins-official (iMessage)](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/imessage)
- [GitHub — Issue #1010: iMessage permission-relay SELF pollution](https://github.com/anthropics/claude-plugins-official/issues/1010)
- [GitHub — Issue #5009: iMessage metadata spoofing tool execution](https://github.com/anthropics/claude-code/issues/5009)

### Tier 1 — 주요 테크 미디어
- [VentureBeat — Anthropic just shipped an OpenClaw killer called Claude Code Channels](https://venturebeat.com/orchestration/anthropic-just-shipped-an-openclaw-killer-called-claude-code-channels)
- [MacStories — First Look: Hands-On with Claude Code's New Telegram and Discord Integrations](https://www.macstories.net/stories/first-look-hands-on-with-claude-codes-new-telegram-and-discord-integrations/)
- [DEV Community — Claude Code Channels: How Anthropic Built a Two-Way Bridge Between Telegram and Your Terminal](https://dev.to/ji_ai/claude-code-channels-how-anthropic-built-a-two-way-bridge-between-telegram-and-your-terminal-2dpn)

### Tier 3 — AI 전문 미디어 / 커뮤니티
- [claudefa.st — Claude Code Channels: Telegram, Discord & iMessage (2026)](https://claudefa.st/blog/guide/development/claude-code-channels)
- [ShareUhack — Claude Code Channels: Control Your AI Coding Agent From Telegram](https://www.shareuhack.com/en/posts/claude-code-channels-telegram)
- [Claude Lab — Claude Code Channels: Telegram Discord Guide](https://claudelab.net/en/articles/claude-code/claude-code-channels-telegram-discord-guide)
- [MindStudio — Claude Code Channels vs Dispatch vs Remote Control](https://www.mindstudio.ai/blog/claude-code-channels-vs-dispatch-vs-remote-control-2)
- [Telegram Bot API (공식)](https://core.telegram.org/bots/api)

### 관련 서드파티 구현체
- [GitHub — RichardAtCT/claude-code-telegram](https://github.com/RichardAtCT/claude-code-telegram)
- [GitHub — jsayubi/ccgram](https://github.com/jsayubi/ccgram)
- [GitHub — areweai/tsgram-mcp](https://github.com/areweai/tsgram-mcp)

---

**Prepared by:** 어바웃코어랩 (@aboutcorelab) AI 마케팅 준비팀  
**Publication Date:** 2026-04-19  
**Sources:** 13건 (공식 Tier 0: 8건 / 테크 미디어 Tier 1: 3건 / AI 전문 미디어 Tier 3: 2건)  
**Credibility Score:** 84.6% (Tier 0~2 비율)
