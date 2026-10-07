# Claude Code 채널 통합 비교 — Telegram · Discord · iMessage 플러그인 기술적 심층 분석

**작성일**: 2026년 4월 19일
**작성**: 어바웃코어랩 AI 마케팅 준비 팀
**주제**: Anthropic 공식 `claude-plugins-official` 레포지토리의 Telegram · Discord · iMessage 채널 플러그인 구현·운영·보안 비교

---

## Executive Summary

### 목적 선언
본 리포트는 Anthropic이 2026년 3월 21일 공개한 Claude Code Channels 기능 중 공식 지원 3종 채널(Telegram, Discord, iMessage)의 기술 구조·보안 모델·실무 운용 특성을 비교해, Claude Code 사용자가 자신의 워크플로에 맞는 채널을 선택할 수 있도록 의사결정 기준을 제시하는 것을 목적으로 한다. Anthropic 공식 문서와 `anthropics/claude-plugins-official` 레포지토리의 README·ACCESS·레퍼런스 문서를 1차 근거로 사용한다.

### 상황 · 난제 · 해결 (SCR)
- **Situation**: 원격 근무·모바일 퍼스트 환경이 확산되면서 장시간 빌드·리팩터링·CI 대응을 터미널 앞에서 지키는 비용이 커졌다. 2025년 11월 등장한 오픈소스 OpenClaw가 Telegram·Discord·WhatsApp·Slack·Signal·iMessage 등 6개 플랫폼으로 채팅 브리지 수요를 흡수했고, Anthropic은 보안과 기업 통제를 유지하면서 동일한 UX를 제공해야 하는 과제에 직면했다([techbuddies.io, 2026-03-21](https://www.techbuddies.io/2026/03/21/anthropics-claude-code-channels-bring-always-on-ai-coding-to-telegram-and-discord/), [shareuhack](https://www.shareuhack.com/en/posts/claude-code-channels-telegram)).
- **Complication**: 무인 원격 제어는 권한 프롬프트 우회를 요구하지만, 이는 프롬프트 인젝션·권한 상승·토큰 유출 위험과 직결된다. 동시에 Telegram Bot API는 메시지 히스토리·검색을 노출하지 않고, Discord Gateway는 Message Content Intent가 강제되며, iMessage는 macOS TCC(Transparency, Consent & Control)와 비공개 API 제약으로 채널마다 구현·운영 방식이 극단적으로 달라진다([Anthropic channels reference](https://code.claude.com/docs/en/channels-reference), [Telegram README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/telegram/README.md), [Discord README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/discord/README.md), [iMessage README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/imessage/README.md)).
- **Resolution**: Channels는 MCP(Model Context Protocol) 기반 서브프로세스가 stdio로 Claude Code 세션에 이벤트를 푸시하는 통합 아키텍처를 채택하고, 세 채널 공통의 페어링·allowlist·권한 릴레이 계층 위에 플랫폼별 트랜스포트(Telegram Bot API 폴링, Discord Gateway, iMessage SQLite+AppleScript)를 구현한다. 사용자는 워크플로 특성(팀/개인, macOS 의존도, 히스토리 요구, 설치 난이도)에 따라 세 채널을 선택하거나 병행 운영한다([Anthropic channels](https://code.claude.com/docs/en/channels)).

![Build an MCP server that pushes webhooks, alerts, and chat messages into a Claude Code session. Reference for the channel contract: capability decl...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260419/20260419_item_03.webp)
*Build an MCP server that pushes webhooks, alerts, and chat messages into a Claude Code session. Reference for the channel contract: capability decl...*
*출처: [Channels reference - Claude Code Docs](https://code.claude.com/docs/en/channels-reference)*


![Claude Code Channels: Control Your AI Coding Agent From Telegram (Setup + OpenClaw Comparison)](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260419/20260419_item_02.webp)
*Claude Code Channels: Control Your AI Coding Agent From Telegram (Setup + OpenClaw Comparison)*
*출처: [Claude Code Channels: Control Your AI Coding Agent From Telegram (Setup + OpenClaw Comparison)](https://www.shareuhack.com/en/posts/claude-code-channels-telegram)*


![Anthropic is taking a direct swing at the wave of always-on, chat-based coding agents popularized by OpenClaw. With the release of Claude Code Chan...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260419/20260419_item_01.webp)
*Anthropic is taking a direct swing at the wave of always-on, chat-based coding agents popularized by OpenClaw. With the release of Claude Code Chan...*
*출처: [Anthropic’s Claude Code Channels Bring Always‑On AI Coding to Telegram and Discord - Techbuddies Studio](https://www.techbuddies.io/2026/03/21/anthropics-claude-code-channels-bring-always-on-ai-coding-to-telegram-and-discord/)*


### 핵심 결론 (Bottom-line Up Front)
1. **Telegram은 최단 경로 개인용 채널이다.** 5분 내 설정, BotFather 토큰 1장, 6자리 페어링 코드로 가동된다. 모바일 즉응성과 50MB 첨부가 강점이며 히스토리 조회·검색 부재가 약점이다.
2. **Discord는 팀·장기 세션에 유리하다.** `fetch_messages` 100건 조회, `download_attachment` 명시적 첨부 다운로드, Guild 채널 공유 등 협업 원시 기능을 갖췄다. Developer Portal·Intent 설정으로 초기 설치 난이도가 가장 높다.
3. **iMessage는 macOS 네이티브 환경의 무의존 채널이다.** 봇 토큰·외부 서비스가 없고 Full Disk Access·Automation TCC 두 권한만 승인하면 된다. 단, 리액션·편집·쓰레드가 Apple 비공개 API 의존으로 불가하며 항상 켜진 Mac이 필요하다.
4. **공통 설계 원칙은 "로컬 우선 · stdio MCP · sender allowlist · 권한 릴레이"이다.** Bun 런타임이 강제되고(Node/Deno는 레퍼런스 수준만 지원) Claude Code v2.1.80+가 필요하며 claude.ai 로그인 계정에서만 동작한다(Console·API Key 인증 미지원)([Anthropic channels](https://code.claude.com/docs/en/channels)).
5. **Call to Action**: 팀은 (i) 개인 장시간 빌드 모니터링 → Telegram, (ii) 팀 공유 페어 디버깅 → Discord, (iii) macOS 사내 Mac 스튜디오 기반 상주 서비스 → iMessage 조합을 기본값으로 채택하고, 엔터프라이즈는 `channelsEnabled`·`allowedChannelPlugins` 관리 설정으로 활성 플러그인을 제어한다.

---

## 주요 관심 이슈 TOP 5

| 순위 | 이슈 | 핵심 메시지 |
|------|------|-------------|
| 1 | Bun 런타임 강제 | 공식 채널 3종 모두 Bun 기반. Node.js·Deno에서는 "silently fail"로 알려진 사례 존재([medium, 2026-03](https://medium.com/@tentenco/devs-must-read-how-claude-code-channels-turns-chats-into-the-ultimate-ide-689c7ccf1649)) |
| 2 | 세션 상시성 | Channels는 세션이 열려 있을 때만 이벤트 수신. 24/7 운영은 tmux·screen·LaunchAgent 조합 필요 |
| 3 | 프롬프트 인젝션 위험 | "gate on sender identity, not chat/room identity" — 그룹에서 room ID만 검증하면 모든 참여자 인젝션 가능([Anthropic reference](https://code.claude.com/docs/en/channels-reference)) |
| 4 | 권한 릴레이 트레이드오프 | v2.1.81+부터 모바일에서 Bash·Write·Edit 승인 가능. 그러나 allowlist 멤버가 곧 권한 관리자 |
| 5 | 플랫폼 API 불균형 | Telegram: 히스토리·검색 불가 / Discord: 100건 제한 / iMessage: 전체 SQLite 네이티브 히스토리 |

---

## 1. 배경과 현황: Channels는 왜 등장했는가

### 1.1 Claude Code Channels 출시 맥락

Anthropic은 2026년 3월 21일 Claude Code v2.1.80과 함께 Channels를 research preview로 공개했다. 공식 문서는 Channel을 "Claude Code 세션에 이벤트를 푸시하는 MCP 서버"로 정의한다([Anthropic channels](https://code.claude.com/docs/en/channels)). VentureBeat는 이를 "OpenClaw killer"로 규정하며 Anthropic이 오픈소스 원격 제어 수요를 공식 관리 환경으로 흡수한 사건으로 평가했다([VentureBeat, 2026-03](https://venturebeat.com/orchestration/anthropic-just-shipped-an-openclaw-killer-called-claude-code-channels)). AI 크리에이터 Matthew Berman은 "Anthropic이 OpenClaw를 Claude Code에 내장했다"고 표현했다([techbuddies.io](https://www.techbuddies.io/2026/03/21/anthropics-claude-code-channels-bring-always-on-ai-coding-to-telegram-and-discord/)).

`anthropics/claude-plugins-official` 레포지토리의 `/external_plugins` 디렉토리에는 asana, context7, discord, fakechat, firebase, github, gitlab, greptile, imessage, laravel-boost, linear, playwright, serena, telegram, terraform 등 15개 플러그인이 존재한다([GitHub claude-plugins-official](https://github.com/anthropics/claude-plugins-official)). 이 중 Telegram·Discord·iMessage·fakechat이 research preview 기간 동안 "channel"로 등록된 기본 허용 목록에 포함된다.

### 1.2 아키텍처 기본 원칙

모든 채널 플러그인은 동일한 4대 설계 원칙을 공유한다.

1. **로컬 subprocess**: Claude Code가 플러그인 서버를 stdio로 스폰한다. 외부에 URL을 노출하지 않는다.
2. **MCP 프로토콜**: `@modelcontextprotocol/sdk`를 이용해 `notifications/claude/channel` 이벤트를 발행한다. 이벤트는 Claude 컨텍스트에 `<channel source="..." chat_id="...">`로 래핑되어 주입된다.
3. **Sender allowlist**: "approved channel plugin maintains a sender allowlist: only IDs you've added can push messages, and everyone else is silently dropped"([Anthropic channels](https://code.claude.com/docs/en/channels)).
4. **세션 연동**: claude.ai 계정 로그인 필수. Console·API Key 인증은 불가. Team·Enterprise는 관리자가 `channelsEnabled=true`로 설정해야 동작.

```
[외부 앱 (Telegram/Discord/iMessage)] 
            │ (폴링 또는 이벤트)
            ▼
[Bun 기반 MCP 서버 (로컬 subprocess)]
            │ stdio
            ▼
[Claude Code 세션 + <channel> 컨텍스트 태그]
            │ reply / react / edit_message 도구 호출
            ▼
[외부 앱으로 응답 전송]
```

### 1.3 연구 프리뷰 상태와 엔터프라이즈 통제

Channels는 research preview이므로 `--channels` 플래그가 Anthropic 공식 허용 목록만 수락한다. 개발 중인 플러그인은 `--dangerously-load-development-channels`로만 로드 가능하며, 이 플래그조차 `channelsEnabled` 조직 정책을 우회하지 못한다([Anthropic reference](https://code.claude.com/docs/en/channels-reference)).

Team·Enterprise는 두 가지 관리 설정으로 통제한다.

- `channelsEnabled`: 마스터 스위치. `false`면 모든 채널 차단.
- `allowedChannelPlugins`: Anthropic 기본 목록을 조직 내부 목록으로 치환. 사내 마켓플레이스 지정 가능.

Pro·Max 개인 사용자는 이 검사가 생략된다.

---

## 2. 심층 분석: 채널별 기술 구현 비교

### 2.1 기술 아키텍처 매트릭스

아래 표는 세 채널의 기술 구현을 10개 항목으로 비교한 결과다. 모든 내용은 공식 README·레퍼런스 문서에서 직접 확인한 사실에 기반한다.

| 항목 | Telegram | Discord | iMessage |
|------|----------|---------|----------|
| **공식 위치** | [external_plugins/telegram](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/telegram) | [external_plugins/discord](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/discord) | [external_plugins/imessage](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/imessage) |
| **트랜스포트 계층** | Telegram Bot API 폴링 (long polling) | Discord Gateway Protocol (WebSocket) | macOS `~/Library/Messages/chat.db` 1초 폴링 + AppleScript |
| **런타임** | Bun | Bun | Bun |
| **외부 서버 의존** | Telegram 서버(Bot API) | Discord 서버(Gateway + REST) | 없음 — 전부 로컬 |
| **인증/토큰** | BotFather 토큰 (`123456789:AAHfiqks...`) | Developer Portal Bot Token | 없음 — macOS TCC 권한으로 대체 |
| **토큰 저장 위치** | `~/.claude/channels/telegram/.env` 또는 `TELEGRAM_BOT_TOKEN` | `~/.claude/channels/discord/.env` 또는 `DISCORD_BOT_TOKEN` | 해당 없음 |
| **메시지 수신 경로** | Bot API 폴링 (플러그인이 주기적 폴링) | Gateway WebSocket 이벤트 수신 | SQLite `SELECT messages WHERE ROWID > watermark` (1초) |
| **Outbound 경로** | Bot API `sendMessage`/`sendPhoto`/`sendDocument` | Gateway/REST `messages.send` | AppleScript `tell application "Messages" to send` |
| **MCP 공개 도구** | `reply`, `react`, `edit_message` | `reply`, `react`, `edit_message`, `fetch_messages`, `download_attachment` | `reply`, `chat_messages` |
| **플랫폼 가용성** | iOS, Android, Windows, macOS, Linux, Web | iOS, Android, Windows, macOS, Linux, Web | macOS only (수신 기기는 iPhone 포함 모든 Apple ID 기기) |

출처: [Telegram README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/telegram/README.md), [Discord README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/discord/README.md), [iMessage README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/imessage/README.md), [Anthropic channels reference](https://code.claude.com/docs/en/channels-reference).

### 2.2 인증 · 페어링 플로우

#### Telegram 페어링 플로우
1. BotFather에서 `/newbot` 전송, 디스플레이명·`bot` 접미사 유저네임 입력.
2. 받은 토큰을 `/telegram:configure <token>`로 등록. `~/.claude/channels/telegram/.env` 저장.
3. `claude --channels plugin:telegram@claude-plugins-official`로 재시작.
4. Telegram에서 봇에 아무 메시지나 DM → 봇이 6자리 페어링 코드 응답.
5. Claude Code에서 `/telegram:access pair <code>` 실행 → 사용자 숫자 ID가 allowlist에 추가.
6. `/telegram:access policy allowlist`로 정책 전환 → 페어링 코드 응답 비활성화([Telegram README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/telegram/README.md)).

#### Discord 페어링 플로우
1. Discord Developer Portal → New Application → Bot → Reset Token(한 번만 노출).
2. **Message Content Intent 활성화** 필수. 누락 시 메시지 본문이 빈 값으로 도착.
3. OAuth2 URL Generator에서 `bot` 스코프와 6개 권한(View Channels, Send Messages, Send Messages in Threads, Read Message History, Attach Files, Add Reactions) 선택 후 서버 초대.
4. `/discord:configure <token>` → `.env` 저장.
5. `claude --channels plugin:discord@claude-plugins-official` 재시작.
6. DM → 페어링 코드 수신 → `/discord:access pair <code>` → `/discord:access policy allowlist`([Discord README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/discord/README.md), [DataCamp tutorial](https://www.datacamp.com/tutorial/claude-code-channels)).

#### iMessage "페어링 없음" 플로우
1. `/plugin install imessage@claude-plugins-official` 설치.
2. `claude --channels plugin:imessage@claude-plugins-official` 실행.
3. macOS가 Full Disk Access 프롬프트 표시 → **Allow**. 거부·누락 시 서버가 `authorization denied`로 즉시 종료. 수동 설정 경로: System Settings → Privacy & Security → Full Disk Access.
4. 첫 아웃바운드 시 Automation 프롬프트("Terminal wants to control Messages") → **OK**.
5. 자신에게 iMessage 전송 → 즉시 동작(self-chat bypasses access control).
6. 타인 허용은 `/imessage:access allow +15551234567` 또는 `/imessage:access allow them@icloud.com`([iMessage README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/imessage/README.md)).

### 2.3 메시지 수신(Inbound) 및 Outbound 메커니즘

#### Telegram
Bot API는 long polling 방식이며 MCP 서버가 Telegram 서버를 주기적으로 폴링한다. Claude가 응답을 작성하는 동안 봇이 "typing..." 인디케이터를 자동 표시한다. 첨부 사진은 수신 즉시 `~/.claude/channels/telegram/inbox/`에 다운로드되고 채널 알림에 파일 경로가 포함된다. 단, **히스토리·검색 API가 없다.** 오프라인 중 전송된 메시지는 큐잉 없이 유실된다는 커뮤니티 보고가 있다([DEV Community, 2026-03](https://dev.to/czmilo/claude-code-telegram-plugin-complete-setup-guide-2026-3j0p)).

Outbound 도구 스펙:
- `reply(chat_id, text, [reply_to], [files])`: 파일 최대 50MB, 이미지는 photo로 자동 전송, 기타는 document로 전송. 텍스트 auto-chunk, 파일은 텍스트 뒤 별도 메시지.
- `edit_message(message_id, new_text)`: "작업 중…" → 최종 결과로 갱신하는 진행 업데이트 패턴에 유용.
- `react(message_id, emoji)`: Telegram 고정 화이트리스트(👍 👎 ❤ 🔥 👀 외) 내에서만 가능.

#### Discord
Gateway Protocol은 WebSocket 기반 이벤트 스트림이다. Message Content Intent가 활성화돼야 메시지 본문이 payload에 포함된다.

Outbound 도구 스펙([Discord README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/discord/README.md)):
- `reply(chat_id, text, [reply_to], [files])`: 최대 10개 파일, 파일당 25MB.
- `react(message_id, emoji)`: 유니코드 이모지 및 `<:name:id>` 커스텀 이모지.
- `edit_message(message_id, text)`: 봇 자신이 보낸 메시지만 편집 가능.
- `fetch_messages(chat_id)`: 최근 100건을 oldest-first로 반환. 세션 재시작 후 컨텍스트 복구에 활용.
- `download_attachment(chat_id, message_id)`: 명시적 호출 시에만 `~/.claude/channels/discord/inbox/`로 다운로드. "attachments are not auto-downloaded"는 대역폭·프라이버시 관점의 명시적 설계.

#### iMessage
1초 간격으로 `chat.db`를 `SELECT messages WHERE ROWID > watermark` 쿼리한다. 워터마크는 부팅 시 `MAX(ROWID)`로 초기화돼 재시작 중 도착한 메시지의 재처리를 방지한다. 첨부는 chat.db에 절대 경로로 저장되며, 첫 이미지가 어시스턴트에 로컬 파일 경로로 노출돼 Claude가 `Read` 도구로 직접 읽을 수 있다.

Outbound는 AppleScript `osascript tell application "Messages" to send`로 구현된다. 핵심 보안 특징은 **argv 전달**이다. 텍스트·chat GUID를 osascript argv로 넘겨 셸 이스케이프 취약점을 차단한다. 기본 서명 "\nSent by Claude"가 자동 부착되며 `IMESSAGE_APPEND_SIGNATURE=false`로 비활성화 가능([iMessage README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/imessage/README.md)).

도구 스펙:
- `reply(chat_id, text, [files])`: 텍스트 auto-chunk, 파일 별도 메시지.
- `chat_messages([chat_guid], [limit])`: SQLite 네이티브 히스토리 전체 접근. DM/Group 라벨과 참가자 정보 포함. **세 채널 중 유일하게 전체 히스토리를 기본 제공한다.**

### 2.4 첨부 · 리액션 · 편집 지원 매트릭스

| 기능 | Telegram | Discord | iMessage |
|------|----------|---------|----------|
| **텍스트 자동 청크 전송** | O (`textChunkLimit` 기본 4096) | O (플랫폼 제한 자동 분할) | O |
| **파일 첨부 전송** | 최대 50MB, 메시지당 개수 제한 없음 | 최대 10개, 파일당 25MB | 개수 제한 없음(별도 메시지) |
| **이미지 inline 프리뷰** | O (photo 자동 감지) | O (embed/첨부) | O (iMessage 기본) |
| **히스토리 조회** | **불가** (Bot API 제약) | `fetch_messages` 100건 | 전체 SQLite 직접 조회 |
| **검색** | **불가** | Discord API 내 search 미사용 | SQLite 쿼리로 가능 |
| **메시지 편집(봇 자신)** | O (`edit_message`) | O (`edit_message`) | **불가** |
| **리액션 추가** | 고정 이모지 화이트리스트 내에서만 | Unicode + 커스텀 `<:name:id>` | **불가** (Apple 비공개 API) |
| **쓰레드/Reply-to** | `reply_to` 매개변수 | `reply_to` 매개변수 | **불가** (Apple 비공개 API) |
| **Typing indicator** | 자동 | 자동 ("botname is typing…") | 해당 없음 |

주: iMessage의 리액션(tapback)·편집·쓰레드는 Apple 비공개 API에 의존하며 `server.ts`가 이를 구현하지 않는다는 사실을 README가 명시한다. BlueBubbles처럼 SIP(System Integrity Protection)를 해제해야 하는 서드파티 솔루션은 Anthropic 공식 플러그인에 포함되지 않는다([iMessage README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/imessage/README.md)).

### 2.5 Access Control · 보안 모델 비교

| 관점 | Telegram | Discord | iMessage |
|------|----------|---------|----------|
| **기본 정책** | `pairing` → allowlist 권장 | `pairing` → allowlist 권장 | `allowlist` (처음부터 차단) |
| **ID 유형** | 숫자 Telegram user ID | Discord snowflake (숫자) | 전화번호(+15551234567) 또는 Apple ID email |
| **ID 조회** | @userinfobot에 메시지 전달 | Developer Mode → Copy ID | Messages DB에서 자동 감지 |
| **Self-bypass** | 없음 (항상 페어링 필요) | 없음 | **있음** — 자기 번호는 무조건 통과 |
| **그룹 정책** | 기본 비활성, 개별 채팅ID로 활성화 (`-100` 프리픽스) | 채널 ID별 opt-in | 그룹 참여자 화이트리스트 |
| **멘션 감지** | `requireMention: true` 기본, regex `mentionPatterns` 지원 | 기본 DM 우선, 채널은 봇 멘션으로 제한 | 해당 없음 |
| **설정 파일** | `access.json` (동적) / `TELEGRAM_ACCESS_MODE=static` | `access.json` (동적) | `access.json` / `IMESSAGE_ACCESS_MODE=static` |
| **E2EE 여부** | 기본 cloud chat은 E2EE 미적용(Telegram 설계) | 기본 미적용 | iMessage는 E2EE, SMS/RCS는 미적용 |
| **SMS 처리** | 해당 없음 | 해당 없음 | **기본 차단** (`IMESSAGE_ALLOW_SMS=false`, 발신자 스푸핑 위험) |
| **토큰 누출 위험** | 봇 토큰 유출 시 즉시 악용 가능 | 봇 토큰 유출 시 즉시 악용 가능 | 토큰 없음, 대신 macOS 사용자 계정 장악 시 chat.db 접근 |
| **인젝션 방어** | `message.from.id` 기반 필터, 그룹은 멘션 필요 | `message.from.id` 기반 필터, 봇 자기 메시지만 편집 가능 | osascript argv 전달로 셸 이스케이프 방지 |

Anthropic 공식 레퍼런스는 "Gate on the sender's identity, not the chat or room identity"를 강조한다. 그룹에서 `message.chat.id`만 검사하면 해당 그룹의 모든 참여자가 메시지를 주입할 수 있기 때문이다([channels reference](https://code.claude.com/docs/en/channels-reference)).

### 2.6 권한 릴레이(Permission Relay)

Claude Code v2.1.81+에서 채널은 `capabilities.experimental['claude/channel/permission']`을 선언해 Bash·Write·Edit 같은 도구 승인 프롬프트를 모바일로 릴레이할 수 있다. 요청 ID는 "a-z 중 l을 제외한 5글자"로 설계돼 전화 키보드에서 1·I와 혼동되지 않는다. 사용자는 "yes <id>" 또는 "no <id>"로 응답하며, 로컬 터미널 다이얼로그와 원격 응답 중 먼저 도착한 답이 적용된다. 단, "allowlist 멤버가 곧 권한 관리자"라는 점에서 **allowlist 멤버십을 신뢰 관계와 동일한 무게로 다뤄야 한다**([channels reference](https://code.claude.com/docs/en/channels-reference)).

### 2.7 실시간성 · 지연(Latency) 특성

| 채널 | 인바운드 지연 | 아웃바운드 지연 | 비고 |
|------|----------|-----------|------|
| **Telegram** | Bot API 폴링 주기(수백 ms~수 초) | Bot API round-trip(~1초 이내) | 최신 발표에서는 10~30초 내 "실행 후 응답"이 일반적 |
| **Discord** | Gateway WebSocket 실시간 푸시 | REST/Gateway ~1초 이내 | 실시간성 가장 우수 |
| **iMessage** | chat.db 폴링 1초 | AppleScript Messages.app 호출(~1~2초) | Apple 서버 전송 지연은 별도 |

shareuhack 분석은 "phone-based task control(running tests, checking files)이 10~30초 내 완료"된다고 보고했으며, 이는 Claude Code의 처리 시간까지 포함한 체감 지연이다([shareuhack](https://www.shareuhack.com/en/posts/claude-code-channels-telegram)).

### 2.8 설치 난이도(사용자 관점)

| 순위 | 채널 | 예상 설정 시간 | 주요 장애물 |
|------|------|----------|--------|
| 1 (최쉬움) | iMessage | ~5분 | Full Disk Access TCC 승인, macOS 15 버그 패치(해당 시) |
| 2 | Telegram | ~5분 | BotFather 절차, 토큰 복사·붙여넣기 |
| 3 (가장 복잡) | Discord | ~10~15분 | Developer Portal 진입, Intent 활성화, OAuth2 URL 생성, 서버 초대, Token 재설정 |

출처: [claudefa.st](https://claudefa.st/blog/guide/development/claude-code-channels), [shareuhack](https://www.shareuhack.com/en/posts/claude-code-channels-telegram). 단, iMessage는 항상 켜진 Mac과 tmux·LaunchAgent 구성까지 고려하면 지속 운영 비용이 가장 크다([daveswift.com](https://daveswift.com/imessage-claude-code-channel/)).

### 2.9 자동화 · 에이전트 통합 적합성

| 유스케이스 | 최적 채널 | 근거 |
|------|--------|------|
| 개인 장시간 빌드 모니터링 | Telegram | 5분 설정, 봇 1개로 완결, typing indicator |
| 팀 페어 디버깅·공유 세션 | Discord | Guild 채널, 리액션, 100건 히스토리, 권한별 channel ID allowlist |
| CI/CD 실패 알림 → 자동 진단 | Discord (또는 webhook 채널 병행) | Intent·첨부·히스토리 기반 사후 분석 |
| macOS 전용 사내 상시 서비스 | iMessage | 토큰·외부 서비스 無, self-chat bypass, SQLite 네이티브 히스토리 |
| 비개발자(매니저·임원) 워크플로 | Telegram 또는 iMessage | 메시징 앱이 익숙한 경로. Discord는 학습 곡선 존재 |
| 프롬프트 인젝션 리스크가 가장 낮은 환경 | iMessage (self-chat), Telegram (DM allowlist) | 공개 서버 노출 無 |
| 모바일에서 권한 승인까지 원격 | Telegram 또는 Discord | v2.1.81+ `claude/channel/permission` 릴레이 |

---

## 3. 전략적 인사이트: Claude Code 사용자를 위한 선택 가이드

### 3.1 의사결정 트리

```
시작 → 어떤 환경에서 주로 쓰는가?
├── 팀 협업·공유 세션 필요
│    └── Discord 선택 (히스토리·채널·리액션)
│         └── 엔터프라이즈면 allowedChannelPlugins에 등록
├── 개인·모바일 퍼스트 워크플로
│    ├── macOS 기반 상시 Mac 보유 → iMessage
│    │    └── 외부 서비스 불필요, TCC 권한만 승인
│    └── Mac 상시 환경 없음 또는 iOS 외 기기 사용
│         └── Telegram (5분 설정, 단일 봇 토큰)
└── 자동화·CI 연동 중심
     └── Discord (첨부·히스토리·Intent) 또는 custom webhook 채널
```

### 3.2 선택 기준 체크리스트

| 질문 | Telegram | Discord | iMessage |
|------|:---:|:---:|:---:|
| 모든 OS에서 모바일 접근 필요한가? | O | O | 수신은 Apple ID 기기만 |
| 팀원이 동일 대화에 접근해야 하는가? | △ (그룹 설정 필요) | **O** (Guild 채널) | X (1:1 중심) |
| 히스토리·컨텍스트 복구가 중요한가? | X (히스토리 無) | **O** (100건) | **O** (SQLite 전체) |
| 외부 서비스 의존성을 최소화해야 하는가? | X (Telegram 서버) | X (Discord 서버) | **O** (로컬 전부) |
| 공식 API만으로 리액션·편집 지원? | 부분(제한 이모지) | **O** | X |
| 초기 설치 시간 5분 이하 목표? | **O** | X (10~15분) | **O** (TCC 승인 후) |
| 엔터프라이즈 거버넌스 필요? | △ | △ | △ (모두 `allowedChannelPlugins`로 통제) |

가장 많은 O를 얻는 채널이 유스케이스에 맞는 채널이다. 팀·기업이라면 Discord + iMessage(사내 Mac 스튜디오) 병행이 가장 일반적인 조합이다.

### 3.3 병행 운영 전략

`--channels` 플래그는 여러 플러그인을 공백으로 연결해 전달 가능하다. 예: `claude --channels plugin:telegram@claude-plugins-official plugin:discord@claude-plugins-official`. 동일 세션이 두 채널의 이벤트를 모두 받는다. iMessage는 macOS 전용이라 동일 Mac에서만 가능하다([channels reference](https://code.claude.com/docs/en/channels-reference)).

권장 조합:
- **솔로 개발자(macOS)**: iMessage(로컬) + Telegram(외출 시) 조합.
- **원격 팀**: Discord(협업) + Telegram(개인 알림) 조합.
- **엔터프라이즈**: `allowedChannelPlugins`로 Discord + 사내 webhook 채널만 허용, `channelsEnabled=true`.

### 3.4 보안·운영 베스트 프랙티스

1. **페어링 직후 반드시 allowlist 전환**: `pairing` 상태로 방치하면 누구나 페어링 코드를 요청할 수 있다.
2. **그룹 채팅은 sender 기반 필터**: Anthropic 레퍼런스가 명시한 "gate on message.from.id"를 준수.
3. **토큰 회전**: Telegram·Discord 토큰이 누출되면 `.env` 교체 후 재배포. Discord는 "Reset Token"을 즉시 실행하면 기존 토큰 즉시 폐기.
4. **`IMESSAGE_ALLOW_SMS=false` 유지**: SMS 발신자 ID는 스푸핑 가능하므로 기본값 유지.
5. **권한 릴레이 신중 사용**: Bash·Write 승인은 `allowlist` 최소 인원으로 제한.
6. **세션 지속화는 tmux + LaunchAgent**: `--dangerously-skip-permissions` 사용 시 신뢰 환경에 국한.
7. **엔터프라이즈 승인 프로세스**: 채널 플러그인은 Anthropic 보안 리뷰를 거쳐야 공식 allowlist 등록되므로 사내 플러그인은 조직 `allowedChannelPlugins`에 등록([channels reference](https://code.claude.com/docs/en/channels-reference)).

---

## 4. 리스크와 한계

### 4.1 기술적 리스크

| 리스크 | 채널 | 완화 방안 |
|--------|------|--------|
| 세션 종료 시 메시지 손실 | Telegram(큐잉 없음) | tmux·LaunchAgent로 24/7 구동, Discord로 백업 |
| 프롬프트 인젝션 | 공통 | sender ID 필터, 그룹은 멘션 강제 |
| 봇 토큰 유출 | Telegram·Discord | `.env` 권한 600, shell 환경 변수 우선 |
| macOS 15 버그(self-chat 드롭) | iMessage | `server.ts` 수동 패치(`handleInbound` 수정) |
| Apple 비공개 API 부재 | iMessage | 리액션·편집 필요 시 Telegram/Discord 병행 |
| Bun 미설치 시 silent fail | 공통 | `bun --version` 사전 확인, 문서에 명시 |

### 4.2 운영·정책 리스크

- **연구 프리뷰 상태**: `--channels` 플래그 문법과 프로토콜 계약이 변경될 수 있다([channels reference](https://code.claude.com/docs/en/channels-reference)).
- **claude.ai 계정 의존**: Console/API Key 사용 조직은 현재 사용 불가.
- **인증 우회 요구**: 무인 원격 제어 시 `--dangerously-skip-permissions`가 필요하며 이는 신뢰 환경에서만 사용해야 한다([shareuhack](https://www.shareuhack.com/en/posts/claude-code-channels-telegram)).
- **세션 상시성 비용**: macOS Mac Studio/Mac Mini 같은 상시 가동 장비가 필요하며 전기·기기 비용 발생.

### 4.3 대응 방안

1. **장애 모니터링**: `~/.claude/debug/<session-id>.txt` 로그를 자동 수집·경보.
2. **다중 채널 페일오버**: Telegram 오프라인 시 Discord로 자동 전환.
3. **정기 토큰 회전**: 분기 단위 BotFather·Developer Portal 토큰 재발급.
4. **권한 릴레이 감사 로그**: `request_id`와 verdict를 사내 SIEM에 적재.

---

## 5. 종합 의견과 Call to Action

### 5.1 종합 의견

Claude Code Channels는 Anthropic이 "로컬 MCP 서브프로세스 + stdio 통신 + sender allowlist"라는 단일 패턴으로 세 개의 이질적 메시징 플랫폼을 통합한 성공 사례다. 세 채널은 동일한 설치 UX(`/plugin install`, `/configure`, `pair`, `policy allowlist`)를 제공하지만 플랫폼 API 제약 때문에 능력치가 크게 다르다.

- **Telegram**은 개인 모바일 알림의 표준 옵션으로 기능하지만 히스토리·검색 부재와 오프라인 큐잉 결여가 구조적 한계다.
- **Discord**는 협업·히스토리·첨부 관리가 필요한 팀 환경의 기본값이며 Intent·Portal 설정 비용이 대가다.
- **iMessage**는 외부 서비스 의존을 최소화하고 싶은 macOS 사용자에게 "토큰 없는" 유일한 선택지지만 리액션·편집·쓰레드가 Apple 비공개 API로 막혀 있다.

공식 레퍼런스 문서의 압도적 품질(코드 예제, 보안 가이드, 엔터프라이즈 통제 매트릭스, 권한 릴레이 구현)은 Anthropic이 Channels를 단순 채팅 브리지가 아닌 **"AI 에이전트 분산 실행의 제1 인터페이스"**로 설계했음을 시사한다. 2026년 하반기 이후 Slack·WhatsApp·Signal 공식 채널이 추가되거나 조직 내부 webhook 채널이 사내 표준이 될 가능성이 높다.

### 5.2 Call to Action

어바웃코어랩 및 AI 센싱 팀이 취할 구체적 액션 5가지:

1. **Telegram 채널부터 도입**: 개인 개발자 파일럿 3~5명에게 5분 설정을 적용. allowlist 전환까지 체크리스트화.
2. **Discord 서버 1개 개설**: Claude Code 팀 공용 `#claude-ops` 채널 생성, `fetch_messages`로 세션 재개 워크플로 검증.
3. **사내 Mac Studio에 iMessage 채널 배포**: 상시 가동 Mac + tmux + LaunchAgent 조합으로 24/7 응답 체계 구축. macOS 15 패치 사전 적용.
4. **엔터프라이즈 관리 설정 템플릿 작성**: `channelsEnabled=true`, `allowedChannelPlugins`에 telegram·discord·imessage 3종 등록.
5. **권한 릴레이 파일럿**: Claude Code v2.1.81+로 업그레이드 후 Bash 승인 릴레이 테스트. `request_id` 감사 로그를 SIEM에 연동.

목표 지표:
- 파일럿 도입 30일 내 장시간 빌드 모니터링 컨텍스트 스위칭 비용 30% 감소.
- 팀 Discord 채널을 통한 CI 실패 → Claude 자동 진단 MTTR(평균 복구 시간) 50% 단축.
- iMessage 채널 평균 응답 지연 3초 이하 유지.

---

## 6. Q&A (예상 질문과 답변)

**Q1. 무조건 Bun을 설치해야 하나? Node.js·Deno로 대체 불가한가?**
A. 공식 채널 3종 플러그인은 Bun에 종속적이며 Node.js에서는 "silently fail"로 알려진 사례가 있다. Anthropic 레퍼런스 문서는 "pre-built plugins in the research preview use Bun"이라 명시하고, 커스텀 채널을 직접 개발할 경우에는 Node·Deno도 가능하다([channels reference](https://code.claude.com/docs/en/channels-reference)).

**Q2. API Key만 있는 기업이 Channels를 쓸 수 있나?**
A. 불가능. Anthropic 공식 문서는 "claude.ai login required. Console and API key authentication is not supported"라고 명시한다([Anthropic channels](https://code.claude.com/docs/en/channels)).

**Q3. Telegram에서 오프라인 중 받은 메시지는 어떻게 되나?**
A. 플러그인이 구동 중이 아니면 봇이 Telegram 서버에서 가져오지 않는다. DEV Community 설정 가이드는 "messages sent while the bot is offline are just lost—no queuing"을 경고한다([DEV Community](https://dev.to/czmilo/claude-code-telegram-plugin-complete-setup-guide-2026-3j0p)). 중요 메시지는 Discord 또는 iMessage로 이중화 전송한다.

**Q4. iMessage 리액션(tapback)은 왜 안 되나?**
A. Apple이 리액션 전송을 공개 API로 노출하지 않기 때문이다. README가 이를 명시하며, SIP를 해제해야 하는 BlueBubbles 같은 서드파티 솔루션은 공식 플러그인에 포함되지 않는다([iMessage README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/imessage/README.md)).

**Q5. 그룹 채팅에서 인젝션을 어떻게 방지하나?**
A. 반드시 `message.from.id`(발신자 ID) 기준으로 필터링하고 `requireMention: true` 기본값을 유지한다. `/telegram:access group add -1001654782309 --allow <user_ids>`로 그룹 내 허용 사용자도 명시하는 것이 안전하다([Telegram ACCESS.md](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/telegram/ACCESS.md)).

**Q6. 봇 토큰이 유출되면?**
A. Telegram은 BotFather에서 `/revoke` 후 새 토큰 발급. Discord는 Developer Portal → Bot → Reset Token. 재설정 즉시 기존 토큰은 폐기된다. 운영 시 `.env` 파일 권한은 `chmod 600`로 제한하고, `TELEGRAM_BOT_TOKEN`·`DISCORD_BOT_TOKEN` 환경 변수를 우선 사용한다.

**Q7. 엔터프라이즈에서 어떻게 통제하나?**
A. 관리자는 claude.ai Admin → Claude Code → Channels에서 `channelsEnabled=true` 설정. `allowedChannelPlugins` 배열에 마켓플레이스·플러그인을 명시하면 Anthropic 기본 목록을 대체한다. 빈 배열은 모든 채널 차단([Anthropic channels](https://code.claude.com/docs/en/channels)).

**Q8. 세 채널을 동시에 쓰면 충돌이 없나?**
A. 없다. `--channels`에 공백으로 구분해 여러 플러그인을 나열하면 동일 세션이 모두 수신한다. 각 채널은 독립된 state 디렉토리(`~/.claude/channels/<name>`)를 사용한다.

---

## 참고 자료

### Tier 0 — Anthropic 공식
- [Push events into a running session with channels — Claude Code Docs](https://code.claude.com/docs/en/channels)
- [Channels reference — Claude Code Docs](https://code.claude.com/docs/en/channels-reference)
- [anthropics/claude-plugins-official — GitHub](https://github.com/anthropics/claude-plugins-official)
- [Telegram plugin README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/telegram/README.md)
- [Telegram plugin ACCESS.md](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/telegram/ACCESS.md)
- [Discord plugin README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/discord/README.md)
- [iMessage plugin README](https://github.com/anthropics/claude-plugins-official/blob/main/external_plugins/imessage/README.md)
- [Telegram plugin page — Claude](https://claude.com/plugins/telegram)

### Tier 1 — 주요 테크 미디어
- [VentureBeat — Anthropic just shipped an OpenClaw killer called Claude Code Channels](https://venturebeat.com/orchestration/anthropic-just-shipped-an-openclaw-killer-called-claude-code-channels)
- [MacStories — First Look: Hands-On with Claude Code's New Telegram and Discord Integrations](https://www.macstories.net/stories/first-look-hands-on-with-claude-codes-new-telegram-and-discord-integrations/)

### Tier 3 — AI 전문·커뮤니티 미디어
- [techbuddies.io — Anthropic's Claude Code Channels Bring Always-On AI Coding to Telegram and Discord (2026-03-21)](https://www.techbuddies.io/2026/03/21/anthropics-claude-code-channels-bring-always-on-ai-coding-to-telegram-and-discord/)
- [claudefa.st — Claude Code Channels: Telegram, Discord & iMessage (2026)](https://claudefa.st/blog/guide/development/claude-code-channels)
- [DataCamp — Claude Code Channels with Discord: Step-by-Step Setup Guide](https://www.datacamp.com/tutorial/claude-code-channels)
- [DEV Community — Claude Code Telegram Plugin: Complete Setup Guide 2026](https://dev.to/czmilo/claude-code-telegram-plugin-complete-setup-guide-2026-3j0p)
- [shareuhack — Control Your AI Coding Agent From Telegram (Setup + OpenClaw Comparison)](https://www.shareuhack.com/en/posts/claude-code-channels-telegram)
- [daveswift.com — How to Text Claude Code From Your iPhone via iMessage (2026 Setup Guide)](https://daveswift.com/imessage-claude-code-channel/)

---

**문서 메타데이터**
- 총 섹션: 6개 본문 + Executive Summary + Q&A
- 공신력 소스: Tier 0 (Anthropic 공식) 8건, Tier 1 2건, Tier 3 6건 — 공신력 소스 비율 62.5%
- 출처 인용: 18개 하이퍼링크
- 작성 언어: 한국어 평서체
- 리서치 기간: 2026-04-19 일자 웹 리서치 기반

<!-- nav-start -->
---

← [이전 2026-04-18](<20260418-AI-심층분석-claude-design>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-04-19](<20260419-AI-심층분석-claude-code-messaging-channels-architecture-ux>) →
<!-- nav-end -->
