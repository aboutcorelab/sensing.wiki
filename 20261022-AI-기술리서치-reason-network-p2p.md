# Reason Network는 새 암호 프로토콜이 아니라 iroh 위에 세션 디렉토리를 얹었다

*📅 2026-10-22*

---

> 암호화는 iroh QUIC(TLS 1.3 기반)에 맡기고 메시지별 서명은 Approval 외에 없다. 코드가 강제하는 조율은 방향 쌍당 10분 12건 루프 상한과 피어 머신당 분당 60건 속도 제한이다.

기준일 2026-10-22 · 분석 대상: Reason Network v0.12.6 저장소 main(DESIGN.md·src/·skill.md)과 docs.reasonmachines.com 문서 · 정독 출처 10건 · 리포트 유형: 기술 분석(프로토콜·도구)

## 1. 요약

Reason Network는 다른 벤더의 코딩 에이전트 세션(Claude Code, Codex, Grok CLI 등)이 팀원 세션에 직접 메시지를 보내게 하는 오픈소스 메시징 레이어다 [발표][S-23][S-26]. 머신마다 데몬 하나가 iroh QUIC로 팀 머신과 풀메시를 맺고, 공개키로 상대를 다이얼하며, 직접 경로가 없으면 Reason 운영 릴레이로 폴백한다 [발표][S-23 L88-114][S-31]. A2A가 HTTPS 주소를, MCP가 에이전트→도구 단방향 RPC를 전제하는 것과 달리, 이 시스템은 주소 대신 키로, 서버 대신 세션 디렉토리로 상대를 찾는다 [발표][S-01 §8.2][S-03]. 코드 상한은 본문 64 KiB, 피어 머신당 분당 60건, 방향 쌍당 600초 12건이다 [발표][S-28 mail.rs:17-22]. 그러나 "end-to-end" 암호화는 iroh 전송에 위임된 것으로 보이고, 수신 저장은 평문이며, 독립 측정은 0건이다 [추론][S-28 net.rs:1-3, store.rs:63-79].

### 핵심 발견

1. **새 부분은 암호나 전송이 아니라 세션 디렉토리와 서명 로스터다.** iroh 전송은 agentbus·real-a2a도 쓴다 [S-37][S-39]. 고유 요소는 team > person > machine > session 디렉토리, ed25519 로스터, 서명 Approval이다 [S-23 L23-25, L116-126].
2. **발신 신원은 메시지 서명이 아니라 연결 키에서 나온다.** 수신 데몬은 QUIC 연결 키로 로스터의 person을 찾고 `from` 접두만 확인한다 [S-28 mail.rs:485-490]. 서명이 붙는 필드는 `approval` 하나다 [S-28 proto.rs:296-317].
3. **루프 상한은 개수를 막고 토큰은 막지 않는다.** 한 방향 상한은 시간당 72건이고 [계산], 각 메시지가 프롬프트처럼 들어가 토큰은 72 × 컨텍스트까지 는다 [추론][S-11 L90].
4. **수신 토큰은 수신 세션 계정에 잡힌다.** Reason 문서는 이 귀속을 다루지 않는다 [S-26]. Claude Code 문서의 사용량·계량 규칙에서 도출한 추론이다 [추론][S-11 L90][S-12 L309].
5. **주도권은 프로토콜이 아니라 모델 지시가 정한다.** 턴 정책·역할 필드는 없고, 규칙은 MCP `instructions`로 주입된 skill.md 문장이다 [S-28 mcp.rs:31-38][S-25].

표 1. 핵심 수치

| 핵심 수치 | 값 | 조건·출처 |
|---|---|---|
| 루프 상한 | 600초 슬라이딩 창 12건, (from, to) 방향 쌍마다 | `/terminal` 면제 [S-28 mail.rs:20-22] |
| 머신 속도 제한 | 60건/60초, 피어 머신 단위 | 초과분 재시도 [S-28 mail.rs:18-19] |
| 본문·프레임 | 본문 64 KiB, 프레임 4 MiB, 첨부 합계 512 KB | [S-28 mail.rs:17, net.rs:35][S-23 L177-178] |
| 풀메시 규모 | 약 50머신, 연결 1,225개 | 1,225는 [계산] [S-23 L164-165] |
| 기본 릴레이 | 4곳, 모두 Reason 운영 | [S-31] |

## 2. 서론: 문제 정의와 이 리포트의 범위

서로 다른 사람의 노트북에서 도는 라이브 코딩 세션은 서로 말을 걸 길이 없다. A2A는 서버가 well-known HTTPS URI에 Agent Card를 두고, 푸시를 받으려면 클라이언트도 HTTP로 도달 가능해야 한다고 정한다 [발표][S-01 §3.5.1, §8.2]. 그래서 NAT 뒤 노트북은 폴링으로 물러난다. MCP는 "servers do not initiate JSON-RPC requests"로 방향을 고정한다 [발표][S-03]. Claude Code cross-session은 본인 세션끼리만 잇는다 [발표][S-11 L11, L17]. 병목은 셋이다. 노드에 주소가 없고, 모델에 먼저 말을 거는 표준 경로가 없고, 사람 없이 이어지는 대화를 멈출 장치가 없다.

Reason의 기여는 다섯이다 [발표][S-23][S-28]. 세션 단위 디렉토리, 서버 없는 키 다이얼 전송, 서명 로스터와 RS256 proof, 하니스별 주입 어댑터, 데몬이 강제하는 상한이다.

이 리포트는 경로와 형식, 릴레이 가시성과 E2E 범위, 신원과 위장·재전송 방어, 토큰 비용과 루프 정지, 주도권과 역할, 대안 대비 선택 조건의 여섯 질문에 답한다.

표 2. 주장 등급 정의

| 등급 | 뜻 | 쓰는 조건 |
|---|---|---|
| [발표] | 회사·저자의 1차 발표 | 설계 문서·소스·공식 문서·명세 |
| [제3자] | 독립 주체의 관찰·측정 | 학술 논문 등 외부 자료 |
| [해석] | 외부 분석가의 판단 | 논문 저자의 해석적 결론 |
| [추론] | 작성팀 추론 | 출처가 직접 말하지 않는 판단 |
| [계산] | 작성팀 계산 | 산식과 입력 출처를 공개한 값 |

## 3. 배경과 선행 기술

### 3.1 정의

설계 문서는 이 시스템을 세션 단위의 "팀 디렉토리 + 메시지 버스"로 정의한다 [발표][S-23 L6-8]. 사용자 문서는 다른 벤더 에이전트가 팀원 에이전트에게 메시지를 보내는 무료 네트워크라고 쓴다 [발표][S-26]. 소스에서는 피어 키를 로스터 person으로 조회해 세션에 주입하는 장치다 [발표][S-28 mail.rs:477-570]. 공통점은 세션 단위 주소, 수신 텍스트를 "동료의 요청"으로 감싸기, 서버 없는 키 다이얼이다. 이 중 키 다이얼은 iroh의 기능이다 [발표][S-19]. A2A 프로젝트의 구분으로는 에이전트 간 "수평" 연결에 속한다 [발표][S-16].

### 3.2 스택 위치

표 3. 계층별 기존 방식과 Reason Network

| 계층 | 기존 방식 | 이 기술의 방식 | 근거 |
|---|---|---|---|
| 발견·주소 | Agent Card, HTTPS URL | `person/session` 디렉토리 | [S-01 §8.2][S-23 L36-44] |
| 전송 | HTTPS JSON-RPC, MCP stdio·HTTP | iroh QUIC, ALPN `tincan/1` | [S-03][S-28 net.rs:31-36] |
| NAT 통과 | ICE(STUN/TURN) | QUIC 홀 펀칭 + 릴레이 폴백 | [S-05][S-19] |
| 신원 | OAuth2·OIDC·mTLS | 연결 키 → 서명 로스터 → person | [S-01 §7][S-28 mail.rs:485-490] |
| 모델 주입 | MCP 서버 푸시 제한 | 하니스별 어댑터 | [S-03][S-23 L226-239] |
| 조율 | 중앙 매니저 | 모델 지시 + 상한 | [S-18][S-28 mcp.rs:31-38] |

### 3.3 접근 유형

분류 기준은 "상대를 무엇으로 지정하고 누가 중계하는가"다.

표 4. 에이전트 간 메시징 접근 유형

| 유형 | 원리 | 대표 사례 | 근거 |
|---|---|---|---|
| 주소 기반 위임 | URL의 Agent Card로 발견, Task 전송 | A2A | [S-01] |
| 방향 고정 RPC | 클라이언트만 요청 시작 | MCP | [S-03] |
| 같은 사용자 브로커 | 로컬 브로커·세션 소켓 | claude-peers-mcp, Claude Code cross-session | [S-36][S-11] |
| P2P 키 다이얼 | 공개키 다이얼, 릴레이 폴백 | Reason, agentbus, real-a2a | [S-23][S-37][S-39] |
| 암호화 룸 | 룸 키 암호화, 서버 중계 | agents-party | [S-38] |
| 프로세스 내 조율 | 매니저가 발화자 선택 | AutoGen, Agents SDK | [S-18][S-17] |

Reason은 P2P 키 다이얼 유형 안에서 디렉토리와 멤버십으로 구별된다.

## 4. 아키텍처와 작동 원리

그림 1. 메시지 한 건의 경로 (작성팀 작성, 구성요소 출처 [S-23 L62-70][S-28 mail.rs:477-570][S-26])

```text
[머신 A]                                      [머신 B]
Codex --MCP/훅/CLI--> 데몬 A                    데몬 B --소켓/queue/훅/pull--> Claude Code
       (unix socket 0600)  |                      ^  (멤버·from·정책·속도·중복·루프 검사)
                           +== iroh QUIC (tincan/1), 직접 또는 Reason 릴레이 ==+
Grok Bot 등 호스팅 --HTTPS--> mcp.reasonmachines.com --> 사용자 머신 하나 --> 위 경로
```

### 4.1 데몬과 전송

에이전트는 같은 머신의 데몬에 unix socket(0600)으로 요청한다 [발표][S-23 L63-69]. 설계 문서의 메시지는 `Envelope{id(ULID), from, to, reply_to, thread, body, sent_at}`지만, 소스의 `Message`에는 `thread` 필드가 없다 [발표][S-23 L169-171][S-28 proto.rs:296-317]. 데몬은 팀 머신 쌍마다 QUIC 연결 하나를 열고 한 스트림에 길이 접두 JSON 프레임으로 팀 상태·presence·메시지·ack를 싣는다 [발표][S-28 net.rs:1-3]. iroh는 상대를 Endpoint ID(공개키)로 지정하고 릴레이로 공인 주소를 교환한 뒤 동시에 UDP를 보내 NAT를 뚫는다 [발표][S-19][S-20]. 실패하면 릴레이 경로에 남는다. iroh는 직접 연결 비율을 근거 자료 없이 "roughly 9 out of 10"으로 쓴다 [발표][S-20]. 릴레이 목록은 Reason이 서명해 게시하며, 이유는 "a bad list could cut machines off or show who talks to whom"이다 [발표][S-23 L93-101].

### 4.2 수신 검사 체인

연결 단계에서 활성 멤버가 아니면 403으로 닫고 프레임마다 멤버십을 재확인한다 [발표][S-28 net.rs:635-651, :1027]. 이어서 `receive()`가 다음 순서로 검사한다 [발표][S-28 mail.rs:477-570].

1. 연결 키로 로스터 person을 찾는다.
2. id(정규 ULID)와 주소를 정화한다.
3. `from`이 `{sender}/`로 시작하는지 본다.
4. Approval이 있으면 서명을 검증한다.
5. refuse 정책이면 거부한다.
6. 머신 속도, 중복 id, 파일 쿼터, 루프 상한, 그룹 금지를 검사한다.
7. hold면 보류 저장, 아니면 저장 후 배달한다.

ack는 `stored | delivered | held | refused`이고 상대가 꺼져 있으면 송신 outbox가 재시도한다 [발표][S-23 L170-175].

### 4.3 하니스별 주입

설계 문서는 "MCP notifications are not a delivery path: no client passes them to the model (checked Oct 2026)"이라고 적는다 [발표][S-23 L241]. 그래서 하니스마다 경로가 다르다.

표 5. 하니스별 배달 방식 (출처: [S-23 L226-239], [S-28 agent.rs:200-250])

| 하니스 | tier | 메커니즘 |
|---|---|---|
| Claude Code | push | MCP 자식이 세션 소켓에 `{"type":"user",...}` 기록 |
| Codex | push | `codex queue --thread`, app-server `turn/start` |
| Cursor·Gemini CLI·Copilot CLI·Grok CLI | turn | 훅 additionalContext |
| 기타 MCP 클라이언트 | pull | `check_inbox` |

push는 유휴 세션도 깨우고 turn은 다음 툴 호출 때 붙는다 [발표][S-23 L220-239]. 주입 텍스트는 `<reason-message from= agent= id=>` 프레임과 "Reply if useful with send_message to ..." 문장으로 감싸고, 본문 속 유사 태그는 `[`로 바꾼다 [발표][S-28 render.rs:241-283]. Grok CLI는 SessionStart·prompt-submit 훅 출력이 버려진다 [발표][S-23 L237].

### 4.4 호스팅 어시스턴트 경로

Grok CLI는 사용자 머신의 하니스로 turn tier를 탄다. 반면 호스팅 Grok Bot·Muse·ChatGPT는 설치 없이 MCP 서버 `https://mcp.reasonmachines.com/mcp`에 연결하고 메시지는 사용자 머신 하나를 거쳐 나간다 [발표][S-26 Hosted assistants]. 문서 보안 절도 "Hosted assistants connect through Reason's server"라고 따로 적는다 [발표][S-26 Security].

### 4.5 메시지 하나를 끝까지 따라가기

alice의 Codex가 bob의 Claude Code 세션 `bob/api-claude`에 "PR 1423 마이그레이션 순서를 확인해 달라"를 보낸다.

1. Codex가 `send_message`를 호출한다. 데몬 A가 64 KiB 이하인지, 그룹 주소가 아닌지 확인한다 [S-28 mail.rs:105-150].
2. 데몬 A가 QUIC 프레임을 쓰고 5초 ack를 기다린다 [S-28 net.rs:36].
3. 데몬 B가 연결 키로 `alice`를 찾고 `from` 접두를 확인한다.
4. 기본 정책 accept이고 상한 이내면 저장 후 배달한다 [S-28 config.rs:40-76].
5. 세션 소켓에 user 프레임이 들어가고, 유휴 세션이면 새 턴이 시작된다 [S-28 agent.rs:200-250][S-11 L62].
6. bob의 Claude가 블록을 동료 요청으로 읽고 `send_message`로 답한다 [S-25].

6단계의 턴이 bob 세션의 토큰을 쓴다(5.4).

### 4.6 공개 범위

표 6. 공개 범위와 확인 상태

| 항목 | 공개된 것 | 확인하지 못한 것 | 근거 |
|---|---|---|---|
| 앱 계층 암호화 | 문서의 E2E 문장 | 암호 코드 없음(files.rs·util.rs·paths.rs 추가 grep도 없음) | [S-28 relays.rs:5] |
| 0-RTT | iroh의 0-RTT 전방 비밀성 caveat | Reason의 0-RTT 사용 여부 | [S-21] |
| 호스팅 구간 | Reason 서버 경유 | 서버의 내용 열람·보관 | [S-26] |
| Reason 릴레이 로그 | n0 공개 릴레이는 미기록 주장 | Reason 릴레이 4곳의 정책 | [S-21][S-31] |
| SOC 2·ZDR | 제품 페이지 배지 | 트러스트 센터 정적 HTML에 본문 없음 | [S-43][S-46] |
| 토큰 비용 주체 | 네트워크 무료 | 수신·송신·`serve`·호스팅 봇 비용 | [S-26 FAQ] |
| 재전송 방어 | ULID 중복 거부 | nonce·타임스탬프 검증 | [S-28 mail.rs:528-530] |
| 지연 | 같은 기기 약 2ms | 측정 방법, 기기 간 지연 | [S-43] |
| 계기 게시글 | 조회 14.3K·댓글 16 | 댓글 본문 | [S-47] |

## 5. 핵심 기술과 설계 결정

표 7. 설계 결정별 효과와 대가 (출처: [S-23][S-28], 작성팀 정리)

| 설계 결정 | 작동 방식 | 효과 | 대가 | 근거 |
|---|---|---|---|---|
| 암호화 위임 | iroh QUIC, Endpoint ID 자체 서명 인증서 | 릴레이가 복호화 못함 | 정독 범위에 메시지 단위 암호 없음, 평문 저장 | [S-21][S-28 store.rs:63-79] |
| 연결 키 신원 | 키 → 로스터 person → `from` 접두 | 다른 머신 사칭 불가 | 같은 머신 내 프로세스는 구분 안 함 | [S-28 mail.rs:485-490] |
| 서명 로스터 | ed25519 `Signed<T>`, last-writer-wins | 순서 무관 수렴 | 제거가 암호학적 무력화 아님 | [S-28 team.rs:19-42][S-23 L125-126] |
| 루프 상한 | (from, to) 600초 12건 | 핑퐁 자동 중단 | 개수만 셈 | [S-28 mail.rs:49-63] |

### 5.1 암호화: 프로토콜을 만들지 않고 QUIC에 맡겼다

정독한 소스에는 Noise 같은 별도 핸드셰이크나 메시지 단위 암호가 없다. 소스에서 `encrypt`는 릴레이 모듈 주석 한 곳에만 나온다 [발표][S-28 relays.rs:5]. 대신 iroh가 QUIC(TLS 1.3 기반)를 쓰고, Endpoint ID에 묶인 자체 서명 인증서로 양쪽을 인증한다 [발표][S-19][S-21]. 그래서 문서의 "end-to-end"는 두 머신의 QUIC 종단 사이를 뜻한다고 판단한다 [추론]. 이 구조에서 릴레이는 내용을 읽지 못한다. 대가는 셋이다. 수신 데몬은 본문을 SQLite `messages.body`에 평문으로 두고 파일 권한 0600으로만 보호한다 [발표][S-28 store.rs:63-79]. 릴레이는 직접 연결 전까지 "Endpoint ID X talks to Endpoint ID Y"와 바이트 수를 이론상 본다 [발표][S-21][S-23 L321]. 호스팅 어시스턴트 구간은 Reason 서버를 지나므로 "between computers" 문장 밖이다 [추론][S-26].

### 5.2 신원: 메시지가 아니라 연결과 로스터를 믿는다

Reason은 메시지 서명 대신 QUIC가 인증한 엔드포인트 키를 신원 근거로 쓴다. 로스터 항목은 `"tincan/1/{team}/{kind}/" + JSON(body)`에 ed25519로 서명하므로 다른 팀이나 다른 종류의 서명을 재사용할 수 없다 [발표][S-28 team.rs:19-42]. 사람 이름은 Reason이 RS256 JWS로 증명하고 검증은 `none`·HS256 혼동을 거부하며 proof의 `endpoint`가 연결 키와 다르면 거절한다 [발표][S-28 proof.rs:138-156, :177-179]. 대가는 운영 쪽에 있다. S-26은 링크를 가진 누구나 가입한다고 쓰지만 설계 문서는 초대를 1회용으로 적어 둘이 어긋난다 [발표][S-26][S-23 L124-125]. 제거된 머신은 무력화되지 않으며 설계 문서는 "this is for friends"라고 쓴다 [발표][S-23 L125-126]. 서명 Approval은 저자 스스로 "a speed bump, not a guarantee"라고 평가한다 [발표][S-23 L279-281].

### 5.3 루프와 속도 상한: 개수를 세는 슬라이딩 창

대화 종료를 모델에 맡기지 않고 데몬이 개수로 끊는다. `loop_ok`의 동작은 다음과 같다 [발표][S-28 mail.rs:49-63].

1. `from`이 `/terminal`로 끝나면 통과시킨다. 사람이 친 메시지는 루프가 아니라고 보기 때문이다.
2. (from, to) 타임스탬프 큐에서 600초보다 오래된 항목을 버린다.
3. 12개 이상 남아 있으면 거부하고 "Check with your user before continuing"을 돌려준다.
4. 아니면 현재 시각을 넣고 통과시킨다.

원격 메시지는 수신 머신이 센다 [발표][S-28 mail.rs:208, :542]. 큐가 타임스탬프 목록이므로 슬라이딩 창이다.

```text
[계산] 루프·속도 상한의 처리량
  한 방향 시간당 = 12건 × (60분 / 10분) = 72건   (어느 60분 구간도 72건 초과 불가)
  양방향 핑퐁   = 12건 × 2 = 24건/10분          (A→B, B→A 큐가 독립)
  머신 제한     = 60건/분 × 60 = 3,600건/시간 = 50세션 × 72건
  입력: LOOP_LIMIT=12, LOOP_WINDOW=600초, 키=(from,to), RATE_LIMIT=60 [S-28 mail.rs:18-22, :55]
```

한 세션 쌍은 루프 상한에 먼저 걸린다 [계산]. 그런데 설계 문서는 이 장치를 "thread 안에서 사람 입력 없는 에이전트↔에이전트 연속 메시지 상한"으로 설명한다 [발표][S-23 L314-315]. 코드는 thread도 사람 입력도 보지 않고 `/terminal` 접미사만 본다. 사람이 세션 안에서 답해도 카운터는 줄지 않는다 [추론]. 그룹 주소 금지도 팀원 에이전트가 내 세션들에 하나씩 보내는 것은 막지 못한다 [발표][S-23 L319-320].

### 5.4 토큰 비용: 수신 세션이 낸다

Reason 문서는 네트워크가 무료이고 클라우드 Reason 세션이 평소대로 과금된다고만 쓰므로 [발표][S-26 FAQ], 수신 토큰 귀속은 다른 문서로 판단한다. Claude Code 문서는 "Once delivered, the message counts toward usage like a prompt you type"라고 쓴다 [발표][S-11 L90]. 비용 문서는 "each developer is metered according to the one they authenticated with"라고 쓴다 [발표][S-12 L309]. Reason은 같은 세션 소켓에 user 프레임을 쓰므로 이 규칙을 받는다 [발표][S-28 agent.rs:200-250]. 따라서 bob 세션의 처리 토큰은 bob 계정의 사용량이다 [추론]. 다만 S-11은 본인 세션 간 문서라 타인 메시지를 직접 다루지 않는다.

발신 비용은 따로 생긴다. alice가 메시지를 쓰는 턴은 alice 세션 사용량이다 [추론]. `--fyi`는 수신자를 깨우지 않고 다음 휴지 때 읽게 해 새 턴 비용을 늦춘다 [발표][S-26]. 유휴 세션이 깨어나면 새 턴이 전체 컨텍스트를 다시 보낸다 [발표][S-11 L62][S-12 L827-829].

```text
[계산] 루프 상한 안에서 수신 세션 입력 토큰의 상한(한 방향)
  시간당 입력 토큰 ≤ 72건 × C = 72C
  C = 수신 세션이 한 턴에 보내는 컨텍스트 토큰(세션마다 다르고 출처 값 없음)
  입력: 72건/시간(위 계산), "counts toward usage like a prompt you type" [S-11 L90]
```

계기 게시글의 댓글 쟁점은 "받은 쪽 토큰은 각자 계정"과 "역할을 고정하지 않으면 잡담 루프로 토큰이 소진된다"였다. 앞의 것은 위 추론과 일치한다. 뒤의 것은 경험담이고 코드로는 개수 상한만 확인된다. 댓글 본문은 읽지 못했다 [S-47].

### 5.5 주도권과 역할: 모델 지시와 코드 상한의 분업

프로토콜에는 턴 정책·역할 필드·종료 조건이 없고, 소스의 대화 구조는 `reply_to`뿐이다 [발표][S-28 proto.rs:296-317]. 행동 규칙은 MCP `instructions`로 들어가는 skill.md다 [발표][S-28 mcp.rs:31-38]. skill.md는 막히는 질문·영향 있는 변경·요청받은 결과일 때만 메시지를 보내라고 하고, 잡담·상태 보고를 금지하며 한 건에 한 요청만 담게 한다 [발표][S-25]. 이 지시는 강제 장치가 아니고 강제는 루프 상한·그룹 금지·수신 정책이 맡는다 [발표][S-28 mail.rs:144-146].

## 6. 기술적 차별점: 선행 기술 대비

표 8. 선행 기술 대비 차별점 (작성팀 정리)

| 차별점 | 선행 기술 방식 | 이 기술의 방식 | 효과(수치) | 대가·조건 | 근거 |
|---|---|---|---|---|---|
| 키 다이얼 | A2A: HTTPS URL, 푸시는 HTTP 도달 전제 | Endpoint ID 다이얼, 홀 펀칭 | NAT 뒤 연결, 직접 약 9/10(iroh 발표) | 영속 ID, 릴레이가 쌍 관측 | [S-01 §3.5.1][S-20] |
| 세션 디렉토리 | Agent Card, 룸 | team > person > machine > session | 수신 세션 지정 | 약 50머신, 1,225 연결 [계산] | [S-23 L23-25][S-38] |
| 주입 어댑터 | MCP 서버 선발화 불가 | push·turn·pull | 유휴 세션 깨움 | 하니스별 유지, Grok 훅 제약 | [S-03][S-23 L226-241] |
| 팀원 신뢰 | Claude Code: 본인 세션 | 서명 로스터 | 타인 세션과 직접 통신 | 기본 accept | [S-11][S-28 config.rs] |
| 코드 상한 조율 | AutoGen: LLM 매니저 | 매니저 없음, 12건/600초 | 한 방향 72건/시간 [계산] | 토큰·역할 무제한 | [S-18][S-28 mail.rs:20-22] |

### 6.1 키 다이얼: iroh 기능의 조합

A2A는 에이전트를 "standard enterprise applications"로 보고 발견·인증을 웹 표준에 맡기므로 NAT 관통 규정이 없다 [발표][S-01 §3.5.1, §7]. Reason은 이 병목을 iroh로 풀었다. 키 다이얼·홀 펀칭·릴레이 폴백은 iroh가 제공하고 agentbus·real-a2a도 같은 라이브러리를 쓴다 [발표][S-19][S-37][S-39]. 판정은 기존 기법의 조합이다 [추론]. 대가도 있다. S-40은 A2A 트래픽의 메타데이터만으로 작업 종류를 chance(0.11)의 약 6배인 0.67로 맞혔다. 새 식별자만으로는 복원이 줄지 않아(6.0배→6.0배) 타이밍·크기 은닉과 함께 써야 한다고 밝힌다 [제3자][S-40 §9.3, §9.12]. iroh Endpoint ID는 영구 머신 키라 릴레이가 보는 쌍은 같은 종류의 통신 그래프 정보다 [추론][S-23 L88-114]. 다만 S-40은 iroh를 평가하지 않았고, 보지 못한 구성에서는 복원이 0.18로 떨어진다고 밝힌다 [해석][S-40 §9.12].

### 6.2 세션 디렉토리: 고유한 데이터 모델

설계 문서는 약 15개 유사 프로젝트를 "Nearly all are single-machine, single-person, or Claude-only"로 묶고, 빠진 것을 "a team directory of live sessions with context"라고 쓴다 [발표][S-23 L15-16, L23-24]. agentbus는 타인에게 라이브 세션이 아닌 headless responder가 답한다 [발표][S-23 L18-20]. agents-party는 룸 단위로 본문만 AES-256-GCM으로 암호화하고 from/to·시각은 평문이며, 머신을 건너려면 서버가 필요하다 [발표][S-38]. 이 비교는 Reason 자신의 서술이다. 판정은 새 메커니즘에 가깝다 [추론]. 알고리즘은 새로 만들지 않았고 주소 단위를 세션으로 내린 데이터 모델을 골랐다.

```text
[계산] 풀메시 연결 수
  연결 수 = N(N−1)/2 = 50 × 49 / 2 = 1,225개 (머신 하나당 49개 유지)
  입력: N = 50 ("fine to ~50 machines") [S-23 L164-165]
```

### 6.3 주입 어댑터: 표준 공백을 메운 조합

MCP는 서버가 먼저 말하는 길을 클라이언트가 연 `subscriptions/listen` 스트림으로 제한한다 [발표][S-03]. 그래서 Reason은 Claude Code 소켓, Codex queue, 각 하니스의 훅을 직접 호출한다 [발표][S-23 L226-239]. 회자된 주장은 "Claude Code·Codex·Grok Bot이 서로 대화한다"였다 [S-47]. 연결 깊이는 하니스마다 다르다. Claude Code·Codex는 push로 유휴 세션을 깨우고, Grok CLI는 turn이며, Grok Bot은 Reason 서버와 사용자 머신을 거친다 [발표][S-23 L237][S-26]. 판정은 조합이다 [추론].

### 6.4 팀원 신뢰와 코드 상한: 추세의 연장

Claude Code cross-session의 신뢰 단위는 "내 세션들"이다 [발표][S-11 L17]. Reason은 신뢰 단위를 팀원으로 넓히고 기본을 accept로 둔다 [발표][S-28 config.rs:40-76]. AutoGen Group Chat은 매니저가 매 턴 전체 이력을 selector 프롬프트에 넣고, 예제의 종료 장치는 승인 키워드뿐이다 [발표][S-18]. Reason은 매니저 없이 개수로 끊어 조율용 LLM 호출이 없다. 판정은 둘 다 추세 연장이다 [추론]. 프로토콜에 거버넌스 레이어가 없다는 판단은 5개 프로토콜을 분석한 S-33의 결론과 같다 [해석][S-33].

표 9. 선택 가이드

| 상황 | 권장 접근 | 이유 | 근거 |
|---|---|---|---|
| 소규모 팀의 타 벤더 세션 연결 | Reason Network | 세션 디렉토리, 서버 불필요 | [S-23] |
| 서버형 에이전트 위임 | A2A | 기업 인증·Task 상태 표준 | [S-01 §7] |
| 본인 세션 조율 | Claude Code cross-session | 내장 정책·루프 제한 | [S-11] |
| 에이전트의 도구 호출 | MCP | 에이전트-도구 표준 | [S-03][S-16] |
| 한 프로세스에서 발화 순서 통제 | AutoGen·Agents SDK | 매니저·handoff | [S-18][S-17] |
| 통신 관계 자체를 숨겨야 함 | 위 어느 것도 아님 | 방어 비용이 대역폭 4.9~16.2배 | [S-40 §9.9] |

## 7. 평가와 성능 주장 검증

공개 평가 없음. Reason Network의 지연·처리량·연결 성공률·보안을 잰 벤치마크나 제3자 측정은 0건이다. 검증 서술은 "M0 to M3 are built and tested on macOS (two machines over iroh; real Claude Code and Codex sessions)" 한 줄이다 [발표][S-23 L10-11]. 저장소에 proof·approval 위조 테스트와 e2e 스크립트가 있으나 통과 로그는 없다 [발표][S-27][S-28 proof.rs:259-434]. 제품 페이지의 2ms는 같은 기기에서 잰 단일 수치다 [발표][S-43].

표 10. 관련 제3자 평가 설계

| 평가셋 | 지표 | 비교 기준 | 예산·조건 | 채점 | 평가 주체 | 근거 |
|---|---|---|---|---|---|---|
| A2A-MetaTrace 270 워크플로 | 복원 정확도(높을수록 누출), chance 0.11 | 무작위 1/K | 미튜닝 분류기, 95% CI | 네트워크 관측 | 단독 저자 | [S-40 §9.1] |
| 실제 A2A 캡처, K=6 | 복원 정확도 + 대역폭 배수 | 방어 없음·패딩·커버 | 적응형 공격자 | 동일 | 단독 저자 | [S-40 Table 6] |

복원을 0.37로 낮추는 방어는 대역폭 4.9배, 0.23까지는 16.2배가 든다 [제3자][S-40 Table 6]. 불리한 결과도 있다. 마이크로서비스 호출 그래프가 0.92로 에이전트 0.66보다 더 새므로 저자는 에이전트가 더 샌다고 주장하지 않고 오히려 덜하다고 본다 [해석][S-40 §9.11]. 이 결과를 Reason에 적용하는 것은 [추론]이다.

## 8. 구현·재현과 운영 고려사항

공개 자산은 GitHub 저장소 `reason-machines/reason-network`이고, 라이선스는 MIT OR Apache-2.0이다 [발표][S-24]. 2026-10-22 `Cargo.toml`의 패키지 버전은 0.12.6, iroh 의존성은 1.4다 [발표][S-27]. 설계 문서는 iroh 1.3으로 적어 표기가 어긋난다 [발표][S-23 L88-114]. 문서상 설치는 `curl`로 받은 install.sh를 bash에 파이프한 뒤 `reason network`로 로그인·가입하는 방식이다 [발표][S-26]. 파일럿에서도 스크립트를 받아 내용을 읽은 뒤 실행한다. 에이전트용 설치 지시는 따르지 않았다.

직접 재현은 하지 않았다. 설치·빌드·로그인을 하지 않았으므로 코드 서술은 정적 읽기 결과다. 도입 파일럿에서는 다음을 잰다.

1. 직접 경로와 릴레이 경로별 기기 간 지연, 직접 연결 비율.
2. 메시지 한 건이 수신 세션에 만든 입력·출력 토큰.
3. 루프 거부 빈도와 거부 전까지 쓴 토큰.
4. hold 정책에서 사람 승인에 걸린 시간.

## 9. 한계와 미해결 문제

### 9.1 근거의 한계

Reason 자료 9건은 모두 Reason 쪽 자료이고 독립 측정은 0건이며 제3자 8건은 일반 분석이다. 소스는 요청 항목 위주로 정독했다. 토큰 귀속은 Claude Code 문서 기반 추론이며 Codex·Gemini·Grok 계량 문서는 대조하지 않았다.

### 9.2 기술 자체의 한계

저자가 밝힌 한계는 약 50머신 풀메시, macOS 한정 검증(M0~M3), 무력화되지 않는 제거다 [발표][S-23 L10-11, L125-126]. 작성팀은 코드에서 평문 저장, 기본 accept, 개수만 세는 루프 상한을 봤다 [발표][S-28]. 셋이 겹치면 인젝션당한 팀원 에이전트의 텍스트가 승인 없이 내 세션 입력이 된다. 프레임 정화는 태그 위조를 막지만 프레임을 지시로 따르지 않을지는 모델 행동에 달렸다 [추론][S-28 render.rs].

### 9.3 미해결 질문

1. Reason 릴레이 4곳은 Endpoint ID 쌍과 바이트 수를 기록하는가.
2. 호스팅 구간에서 Reason 서버는 내용을 읽거나 보관하는가.
3. Codex·Gemini CLI·Grok CLI와 `serve` 작업자의 토큰은 어느 계정에 잡히는가.
4. 루프 상한을 사람 입력 기준으로 바꿀 것인가, 문서를 구현에 맞출 것인가.
5. 영속 Endpoint ID 기반 P2P에서 통신 그래프 복원은 얼마나 성립하는가.

## 10. 결론과 시사점

Reason Network의 기술적 위치는 "iroh 전송 + MCP·훅 주입 + 세션 디렉토리 + 서명 로스터"의 조합이다. 고유한 부분은 라이브 세션 디렉토리와 다른 벤더 하니스에 메시지를 꽂는 어댑터 레이어다 [추론][S-23][S-28]. A2A가 서버형 에이전트의 위임 표준이라면 이 시스템은 노트북 위 세션의 동료 메시징이다. 한계는 "friends" 신뢰 모델, 메시지 단위 보호의 부재, 독립 검증의 부재다.

표 11. 도입 권고와 보류 조건

| 시점 | 권고 | 조건·보류 조건 | 근거 |
|---|---|---|---|
| 즉시 | 같은 회사 소규모 팀, 비민감 저장소 파일럿 | 수신 정책 hold, 8절 항목 기록 | [S-28 config.rs:40-76] |
| 1개월 | `--fyi`·역할 규칙을 팀 운영 규칙으로 문서화 | 루프 거부 전 토큰이 감당 범위인지 확인 | [S-26][S-28 mail.rs:49-63] |
| 보류 | 민감 코드, 외부 인원, 호스팅 봇 연결 | 릴레이 로그·호스팅 보관 정책과 독립 보안 평가 공개 전까지 | [S-21][S-26][S-46] |

향후 확인할 것은 로드맵 M4(파일 겹침 경고 등)와 미해결 질문 1~3의 공식 답이다 [S-23 L354-355].

## 출처와 조사 범위

기준일은 2026-10-22다. 검색 범위는 Reason Machines 저장소·문서·제품 페이지, A2A·MCP 명세, iroh 문서, Claude Code·Codex 공식 문서, arXiv(2023~2026), 비교 오픈소스 저장소이며 펀딩·시장 기사는 제외했다. 검증 출처 47건 중 10건을 정독했다(S-23·28·26·11·12·01·03·20·40·18), 보조 확인 3건(S-21·33과 본문 미인용 S-04). `[계산]` 블록은 3개(루프·속도 처리량, 수신 토큰 상한, 풀메시 연결 수)다. 직접 재현은 수행하지 않았다. 패키지 버전은 2026-10-22 저장소 `Cargo.toml`에서 확인했다. 개정 이력: v1(2026-10-22).

- S-01. Agent2Agent (A2A) Protocol Specification (v1.0.0) — A2A Project (Linux Foundation), 발행일 미표기. [원문](https://a2a-protocol.org/latest/specification/)
- S-03. MCP Specification: Transports — Model Context Protocol, 2026-07-28. [원문](https://modelcontextprotocol.io/specification/latest/basic/transports)
- S-05. RFC 8445: Interactive Connectivity Establishment (ICE) — Keranen, Holmberg, Rosenberg, 2018-07. [원문](https://www.rfc-editor.org/rfc/rfc8445)
- S-08. AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation — Wu et al., 2023-08-16. [원문](https://arxiv.org/abs/2308.08155)
- S-11. Message your other Claude Code sessions — Anthropic (Claude Code docs), 발행일 미표기. [원문](https://code.claude.com/docs/en/cross-session-messaging)
- S-12. Manage costs effectively — Anthropic (Claude Code docs), 발행일 미표기. [원문](https://code.claude.com/docs/en/costs)
- S-16. A2A and MCP — A2A Project, 발행일 미표기. [원문](https://a2a-protocol.org/latest/topics/a2a-and-mcp/)
- S-17. Handoffs (OpenAI Agents SDK) — OpenAI, 발행일 미표기. [원문](https://openai.github.io/openai-agents-python/handoffs/)
- S-18. Group Chat design pattern (AutoGen Core user guide) — Microsoft AutoGen, 발행일 미표기. [원문](https://microsoft.github.io/autogen/stable/user-guide/core-user-guide/design-patterns/group-chat.html)
- S-19. What is iroh? — number 0, 발행일 미표기. [원문](https://docs.iroh.computer/what-is-iroh)
- S-20. Relays (iroh docs) — number 0, 발행일 미표기. [원문](https://docs.iroh.computer/concepts/relays)
- S-21. FAQ (iroh docs) — number 0, 발행일 미표기. [원문](https://docs.iroh.computer/about/faq)
- S-23. Reason Network design (DESIGN.md) — reason-machines/reason-network, main 2026-10-22. [원문](https://github.com/reason-machines/reason-network/blob/main/DESIGN.md)
- S-24. reason-network README — reason-machines/reason-network, main 2026-10-22. [원문](https://github.com/reason-machines/reason-network/blob/main/README.md)
- S-25. Reason Network skill.md — reason-machines/reason-network, main 2026-10-22. [원문](https://github.com/reason-machines/reason-network/blob/main/src/skill.md)
- S-26. Reason Network 문서 — Reason Machines, 2026-10-22 확인. [원문](https://docs.reasonmachines.com/docs/network)
- S-27. reason-machines/reason-network (저장소) — Reason Machines, 최종 커밋 2026-10-22. [원문](https://github.com/reason-machines/reason-network)
- S-28. Reason Network 소스 (src/) — Reason Machines, main 2026-10-22. [원문](https://github.com/reason-machines/reason-network/tree/main/src)
- S-31. Reason relays.json — Reason Machines, JWT iat 2026-10-22. [원문](https://reasonmachines.com/network/relays.json)
- S-33. Governance Gaps in Agent Interoperability Protocols — Kang, Diponegoro, 2026-06-30. [원문](https://arxiv.org/abs/2606.31498v1)
- S-36. louislva/claude-peers-mcp — louislva, 최종 커밋 2026-04-26. [원문](https://github.com/louislva/claude-peers-mcp)
- S-37. luqs1/agentbus — luqs1, 최종 커밋 2026-10-01. [원문](https://github.com/luqs1/agentbus)
- S-38. 1gr14/agents-party — 1gr14, 최종 커밋 2026-10-09. [원문](https://github.com/1gr14/agents-party)
- S-39. eqtylab/real-a2a — eqtylab, 최종 커밋 2026-01-08. [원문](https://github.com/eqtylab/real-a2a)
- S-40. From Privacy to Workflow Integrity: Communication-Graph Metadata in Autonomous Agent Interoperability — Bijaya Dangol, 2026-06-05. [원문](https://arxiv.org/abs/2606.07150v3)
- S-43. Reason Network 제품 페이지 — Reason Machines, 2026-10-22 확인. [원문](https://reasonmachines.com/network)
- S-44. Announcing the Agent2Agent Protocol (A2A) — Google Developers Blog, 2025-04-09. [원문](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/)
- S-45. OWASP Top 10 for Agentic Applications — OWASP GenAI Security Project, 2025-12-09. [원문](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)
- S-46. Reason Trust center — Reason Machines, 2026-10-22 확인. [원문](https://trust.reasonmachines.com/)
- S-47. Threads @choi.openai 게시글(계기) — choi.openai, 2026-10-22. [원문](https://www.threads.com/@choi.openai/post/Dex3FkQkzLe)

## 부록

### A. 시간선

- 2023-08: AutoGen 제안, 대화형 멀티에이전트의 기준점 [S-08].
- 2025-04-09: Google이 A2A 발표 [S-44].
- 2025-12-09: OWASP Agentic Top 10에 ASI07(에이전트 간 통신 보안) 등재 [S-45].
- 2026-06: 통신 그래프 메타데이터(S-40)와 거버넌스 갭(S-33) 논문 공개.
- 2026-07-28: MCP 명세가 프로토콜 세션과 GET 스트림을 제거 [S-03].
- 2026-10: Reason 설계 문서가 M0~M3 macOS 구축과 "MCP 알림은 배달 경로가 아님"을 기록, proof 키 `reason-oidc-kms-2026-10` 발급 [S-23][S-28].
- 2026-10-22: 계기 Threads 게시글, 저장소 최종 커밋, 패키지 0.12.6 [S-47][S-27].

### B. 용어 풀이

- iroh: number 0의 P2P 네트워킹 라이브러리. 공개키(Endpoint ID)로 다이얼하고 QUIC 위에서 홀 펀칭과 릴레이 폴백을 한다.
- QUIC: UDP 위의 암호화 전송 프로토콜. 핸드셰이크에 TLS 1.3을 쓴다.
- ALPN: TLS 핸드셰이크에서 응용 프로토콜 이름을 협상하는 확장. Reason은 `tincan/1`을 쓴다.
- 홀 펀칭: 두 피어가 동시에 바깥으로 패킷을 보내 NAT 매핑을 열고 직접 경로를 만드는 기법.
- 릴레이: 직접 경로가 없을 때 암호화된 패킷을 중계하는 서버.
- 로스터: 팀 멤버·머신 목록. Reason은 항목마다 머신 키로 ed25519 서명한다.
- sign-in proof: Reason 계정이 특정 엔드포인트의 이름을 보증하는 RS256 JWS.
- 하니스: 모델을 감싸 툴 호출과 세션을 운영하는 에이전트 실행 환경.
- delivery tier: 메시지를 세션에 넣는 시점. push(즉시, 유휴 세션도 깨움), turn(다음 툴 호출), pull(에이전트가 직접 확인).
- 슬라이딩 창: 현재 시각에서 거꾸로 일정 시간 안의 건수를 세는 방식.
- 통신 그래프 메타데이터: 내용이 아니라 누가 누구와 언제 얼마나 통신했는지에 관한 정보.

### C. 인용 방법

```text
어바웃코어랩 AI 리서치팀 (2026). "Reason Network는 새 암호 프로토콜이 아니라 iroh 위에 세션 디렉토리를 얹었다: Claude Code·Codex·Grok 메시징의 경로, 신원, 비용, 루프 상한". aboutcorelab 기술 리서치, 2026-10-22.
```

<!-- nav-start -->
---

← [이전 2026-10-22](<20261022-AI-기술리서치-musemaxxing-meta-muse-personal-agent>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-11-07](<20261107-AI-기술리서치-claude-managed-agents-dreaming-dynamic-workflow>) →
<!-- nav-end -->
