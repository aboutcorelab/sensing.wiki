# Meta Muse는 에이전트를 어디에 가두는가 — 사용자별 VM·Sentinel·대리 토큰 구조와 경쟁 에이전트 비교

*📅 2026-09-22*

---

> 작성일: 2026-09-22 | 작성: AI 기술 리서치팀

**이 리포트를 읽는 법.** Part 1은 PM·의사결정자용이다. Muse의 정체·차이·도입 판단을 비유 하나로 설명한다. Part 2는 엔지니어·보안 아키텍트용이다. 예시 하나로 셀 격리·송출 판정·대리 토큰·taint의 동작을 따라가고 벤치마크의 조건과 공백을 검토한다.

# Part 1. 쉽게 이해하기

## 1. 30초 요약

Meta Muse는 사용자마다 전용 클라우드 가상 컴퓨터(VM, 서버 한 대를 나눠 만든 독립 가상 컴퓨터)를 배정하고, 그 안에서 AI 에이전트가 브라우저와 앱을 대신 조작하는 개인 AI 에이전트다 [S-02]. 2026-09-08에 공개됐고 기반 모델은 Muse Spark 1.3이다 [S-01].

비유로 말하면 사용자마다 **전용 금고가 달린 개인 사무실**이 있고, 그 안에서 **비서**(에이전트)가 일한다. **출입문에는 경비원**(Sentinel)이 선다. 비서는 모형 열쇠만 들고 다니고, 경비원이 출입문에서 용무를 확인한 뒤 진짜 열쇠를 대신 끼워준다 [S-01].

- 새로운 점: 안전 판정자를 에이전트 밖 호스트 쪽에 둔다. 에이전트는 실제 비밀번호·토큰을 보지 못하고, 사용자 데이터를 읽은 작업은 자동 통과 자격을 잃는다 [S-01].
- 얼마나 좋은가: 컴퓨터 사용 지표는 Meta 게시값 OSWorld 2.0 66.9(부분 점수)/32.0(완수 기준)뿐이고 조건은 비공개다 [S-05]. Muse를 외부에서 측정한 자료는 0건이다.
- 모르는 것: 경비원이 언어 모델인지 규칙 엔진인지, 사무실 벽(하이퍼바이저)이 무엇인지 공개되지 않았다. "Meta도 못 본다"는 Confidential VM은 출시 전이다 [S-01][S-02].

## 2. Muse는 무엇인가: 사무실·비서·경비원

Muse는 앱과 WhatsApp에서 쓰고, 글래스 연동은 예정이다 [S-02][S-37]. 입력은 자연어 요청, 출력은 웹 조작·메일 발송·예약·결제 같은 실제 행동이다. 공개 API가 있는 서비스는 API로, 없으면 브라우저로 접근한다 [S-37].

| 비유 | 실제 구성요소 |
|---|---|
| 개인 사무실 | 사용자별 전용 VM(Muse Secure VM). 타 사용자 에이전트 접근 불가 [S-02][S-03] |
| 작업실의 비서 | systemd-nspawn 셀(리눅스 격리 공간) 안의 에이전트 [S-01] |
| 출입문 경비원 | Sentinel. 인터넷 송출과 커넥터 행동의 유일한 허가권자 [S-01] |
| 금고와 모형 열쇠 | 자격증명 저장소(hatch-authd)와 대리 토큰(surrogate token) [S-01] |
| 사장 결재 | 앱 화면의 승인 대화상자 [S-01] |
| 1회용 법인카드 | 가맹점·금액 한정 1회용 카드 [S-01][S-07] |

비서는 사장이 앱을 닫아도 일하고, 결재가 필요하면 다시 연락한다 [S-02]. 두뇌인 Muse Spark는 도구 사용·멀티에이전트 오케스트레이션을 지원하는 멀티모달 모델로 2026-04에 나왔다 [S-06]. 1.3은 컨텍스트 윈도우 100만 토큰을 지원하고 [S-05], 중대한 행동 전에 확인하도록 학습됐다 [S-04].

## 3. 왜 필요하고 어디에 쓰는가

기존 방식은 비서에게 열쇠 꾸러미를 통째로 맡긴다. 사용자 브라우저에서 도는 에이전트는 이미 로그인된 세션 권한을 그대로 쓴다 [S-29]. 웹페이지에 숨긴 문구로 에이전트를 조종하는 공격(프롬프트 인젝션)이 통하면 피해가 사용자 권한 전체로 번진다. WASP 벤치마크에서 공격은 최대 86%까지 부분 성공했다 [S-15]. Muse는 비서가 설득당해도 경비원과 금고가 따로 버티게 설계했다 [S-01].

잘 맞는 일은 여러 사이트를 오가는 장기 개인 업무, 결제가 끼고 결재 지점이 분명한 예약·구매다 [S-02][S-07]. 안 맞는 일은 보안 효과를 수치로 입증해야 하는 규제 업무, 운영사 접근 차단이 필수인 데이터, 사용자 데이터를 계속 읽어 결재가 쌓이는 대량 작업이다 [S-01][S-05].

## 4. 무엇이 다른가

### 4-1. 경비원이 비서 방 밖에 선다

OpenAI는 화면의 의심 콘텐츠를 보는 추가 모델을 [S-17], Google은 제안된 행동을 매 단계 검사하는 외부 안전 서비스를 둔다 [S-21]. Muse는 네트워크 송출을 판정한다. 셀의 모든 트래픽이 호스트의 Sentinel을 거치며 주소·포트·메서드·경로·본문까지 검사받는다 [S-01].

### 4-2. 비서는 진짜 열쇠를 만지지 않는다

셀 안 코드는 대리 토큰만 본다. 승인 뒤 Sentinel이 네트워크 경계에서 실제 자격증명으로 바꿔 끼운다 [S-01]. 결제도 같다. Link 가맹점은 승인 즉시 결제하고, 그 외에는 승인된 구매에만 묶인 1회용 카드를 쓴다 [S-07].

### 4-3. 고객 서류를 만진 비서는 자동 통과를 잃는다

작업 프로세스는 사용자 데이터를 읽는 순간 오염(taint) 표시가 붙고, 자동 허용 대신 사장 결재로 돌아간다 [S-01]. 결재 창은 대화가 아니라 앱 화면의 별도 대화상자다 [S-01].

### 4-4. 보도 표현을 바로잡는다

| 흔한 표현 | 원문 기준 |
|---|---|
| "Debian 위 nspawn" | 사용자별 VM 안에 셀이 있고, 셀이 Debian 이미지를 자체 rootfs로 쓴다. 호스트 OS는 비공개 [S-01] |
| "VM이냐 컨테이너냐" | VM이 바깥 벽, 셀이 안쪽 칸막이인 중첩 구조 [S-01][S-02] |
| "결제 승인은 채팅창에서" | Stripe는 "chat interface", Meta는 "대화가 아닌 client UI"라 썼다. 판정 근거 없음 [S-01][S-07] |
| "Meta도 못 본다" | 미출시 Confidential VM의 목표 [S-01] |

## 5. 도입 현황·리스크·권고

현재 미국에서 iOS·Android·웹·WhatsApp으로 제공된다 [S-02].

| 리스크 | 수준 | 근거 |
|---|---|---|
| 보안 효과의 외부 검증 부재 | 높음 | 공개 수치는 Meta 게시값뿐이다 [S-05] |
| 운영사 접근 가능성 | 높음 | Confidential VM 미출시, TEE 방식 비공개 [S-01] |
| 메모리 경유 인젝션 | 중간 | 1회 상호작용 메모리 공격이 실증됐고 [S-12], Muse 방어 설계는 비공개다 [S-03] |
| 결재 피로 | 중간 | 오염된 요청은 자동 허용을 잃는다 [S-01]. 빈도 수치 없음 |
| 삭제 후 잔존 학습 | 낮음 | 삭제한 정보에서 배운 내용은 남을 수 있고, 초기화·잊어버리기가 있다 [S-03] |

| 시점 | 권고 | 보류 조건 |
|---|---|---|
| 즉시 | 소액 예약·구매부터 쓰고 승인 범위는 "1회"나 "작업 한정"만 고른다 [S-01] | 영구 승인 요구 시 중단 |
| 1개월 | 업무 계정 연결 전 승인 빈도와 오탐을 기록한다 | 승인이 과도하면 보류 |
| 3개월 | Confidential VM 감사 결과와 제3자 측정을 보고 민감 데이터 적용을 재검토한다 [S-01] | TEE·감사인 미공개 시 보류 |

# Part 2. 기술 심층 분석

**주장 등급.** 회사/저자 발표는 [공개], 원문이 공개하지 않은 사항은 [비공개]로 표시한다. Meta 밖 기관의 측정·보도는 "제3자 보고", 다른 연구가 같은 방향을 제시한 것은 "외부 해석"으로 문장에 적는다. 작성팀 추론은 [가설], 원문에 없는 시나리오 단계는 [예시]다. [가설]·[예시]는 사실 인용이 아니다. 라벨은 문단 첫머리에 붙이고 등급이 바뀔 때 다시 붙인다.

## 6. 배경 기술과 기존 방법의 병목

[공개] 컴퓨터 사용 에이전트(CUA)의 루프는 회사마다 비슷하다. OpenAI CUA는 GPT-4o 시각 능력과 강화학습 추론으로 GUI를 조작한다 [S-17]. Claude는 화면을 보고 커서·클릭·타이핑으로 움직인다 [S-27]. Gemini는 UI 행동 함수를 호출하고 새 스크린샷을 받아 반복한다 [S-21]. 병목은 모델 바깥에 있다.

[공개] 격리는 개발자 몫이다. Anthropic 참조 구현은 에이전트 루프가 조작 대상 컨테이너 안에서 도는 "weakly separated" 구조다 [S-34]. OpenAI 샘플은 OS 샌드박스와 제품용 action-review 통제가 없다고 밝힌다 [S-36].

인젝션도 해소되지 않았다. 제3자 보고로, OS-Harm의 모델들은 오용 질의에 자주 응하고 정적 인젝션에 취약했다 [S-10]. SafeClawArena 최고 공격 성공률은 70%다 [S-16]. [공개] AgentSentinel 저자의 BadComputerUse에서 4개 LLM 평균 공격 성공률은 87%였다 [S-32].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260922/20260922_tech-research_architecture_01.webp" alt="SafeClawArena가 정리한 에이전트 공격면. 메모리 오염·프롬프트 인젝션·도구 경유 개인정보 유출 등" />
<figcaption><em>SafeClawArena가 정리한 에이전트 공격면. 메모리 오염·프롬프트 인젝션·도구 경유 개인정보 유출 등, 출처: https://github.com/sunblaze-ucb/SafeClawArena</em></figcaption>
</figure>

실행 위치는 클라우드로 옮겨 간다. 제3자 보고로, Project Mariner는 사용자 브라우저에서 클라우드 VM으로 옮기며 최대 10개 작업을 병렬 처리하게 됐다 [S-38]. [공개] ChatGPT agent도 자체 가상 컴퓨터에서 일한다 [S-26].

메모리와 운영자는 새 공격면이다. 제3자 보고로, InjecMEM은 1회 상호작용만으로 이후 질의를 조종한다 [S-12]. [공개] OpenAI는 메모리 유출 인젝션 탓에 출시 때 메모리를 껐다 [S-18]. 외부 해석으로, 서베이는 소프트웨어 방어가 침해된 클라우드 운영자에게 우회될 수 있다고 본다 [S-39].

## 7. 동작 분석: 두 보안 도메인과 한 번의 예약·결제

### 7-1. 구성요소와 공개 범위

[공개] Meta는 구조를 "two isolated security domains on one box, not an LLM powered agent with root"로 요약한다 [S-01].

| 도메인 | 구성요소 | 역할 |
|---|---|---|
| 셀 | Hatch 데몬 | 에이전트 하니스. 작업 공간과 실행 도구를 담는다 [S-01] |
| 셀 | 셀 제약 | Debian rootfs, 셀 root→비특권 호스트 사용자, 가상 NIC, io_uring 차단, CAP_SYS_PTRACE·CAP_NET_ADMIN 제거 [S-01] |
| 호스트 | hatch-safety | 모델 입출력 검사 분류기 묶음. 종류·성능은 [비공개] [S-01] |
| 호스트 | hatch-authd | 자격증명 저장·대리 토큰 발급. OAuth 토큰은 사용자 VM에 저장 [S-01] |
| 호스트 | privsep 워커 | 커넥터 코드를 좁은 권한으로 실행 [S-01] |
| 호스트 | Sentinel | 사용자 정책으로 allow/deny/ask 판정. 구현은 [비공개] [S-01] |
| 호스트 | PostgreSQL | 영속 상태, 셀·자격증명과 분리 [S-01] |
| 경계 | Unix domain socket | 유일한 IPC, SO_PEERCRED·peer ACL [S-01] |
| 브라우저 | Chromium 서브에이전트 | "virtualization layer" 뒤에서 실행, CDP는 셀 밖 broker 관리 [S-01] |

[비공개] 하이퍼바이저·클라우드 공급자·호스트 OS는 원문에 없다 [S-01]. 비동기 작업의 스케줄러와 알림 경로 [S-02], 메모리 저장 위치와 삭제 전파 [S-03]도 없다. WhatsApp·글래스 경로도 없다. 원문은 앱·웹 UI가 "secure transport layer"로 VM에 붙는다고만 쓴다 [S-01].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260922/20260922_tech-research_architecture_02.webp" alt="Muse 시스템 구조도. 사용자별 VM 안의 nspawn 런타임 셀과 호스트 쪽 hatch-safety·hatch-authd·Sentinel·privsep, Unix 소켓 경계" />
<figcaption><em>Muse 시스템 구조도. 사용자별 VM 안의 nspawn 런타임 셀과 호스트 쪽 hatch-safety·hatch-authd·Sentinel·privsep, Unix 소켓 경계, 출처: https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse</em></figcaption>
</figure>

### 7-2. 비공개 지점의 구현 가설 [가설]

| 쟁점 | 가설 A | 가설 B |
|---|---|---|
| Sentinel 성격 | 결정적 정책 엔진. 원문이 "deterministic boundaries" 목록에 넣었다 [S-01] | 생성 모델 관여. 원문이 요청의 "user-visible purpose"를 생성한다고 썼다 [S-01] |
| 셀 경계 강도 | VM 간 격리보다 약한 컨테이너 수준 | 셀 제약 조합이 커널 공격면을 충분히 줄인다 |
| 브라우저 가상화 | 별도 경량 VM | 셀 밖 샌드박스 프로세스 |

### 7-3. 작은 입력 예시를 끝까지 따라가기

입력은 "다음 주 금요일 저녁 2인 식당 예약하고 Link로 예약금 결제"다. 시나리오는 [예시]이고, 각 단계의 메커니즘만 원문에서 가져왔다.

```mermaid
sequenceDiagram
    participant U as 사용자 client UI
    participant C as 셀 (Hatch + Muse Spark 1.3)
    participant B as 브라우저 서브에이전트
    participant S as Sentinel
    participant W as 식당 사이트 / Link
    U->>C: 예약·결제 요청
    C->>C: 캘린더 읽기 → tainted [예시]
    C->>B: 예약 페이지 조작 지시
    B->>S: 요청 (forward proxy)
    S->>W: L4/L7 판정 후 허용
    W-->>B: 페이지 응답
    B->>S: 예약 폼 제출
    S-->>U: 실행 정지, 승인 대화상자
    U->>S: 승인 (범위 선택)
    S->>W: 대리 토큰→실제 자격증명 교체 후 송출
    S-->>U: checkout 감지, 결제 승인
    W->>W: Link 결제 또는 1회용 카드
```

**셀 내부 에이전트.** [공개] Hatch 데몬은 셀 안에서 돌고 hatch-safety가 모델 입출력을 검사한다. 도구 실행 프로세스는 사용자 데이터를 읽으면 오염된다 [S-01]. [예시] 에이전트가 캘린더로 금요일 일정을 확인하면 그 프로세스가 오염된다.

**브라우저 서브에이전트.** [공개] 식당에 API가 없으면 브라우저로 간다 [S-37]. 서브에이전트는 원시 DOM이 아닌 accessibility tree 스냅샷만 보고, 페이지 JavaScript 실행과 devtools가 막혀 있다. 분류기 5종이 DOM·이미지·다운로드 파일 인젝션, 무관한 개인정보 송출, 고위험 폼 제출을 검사한다 [S-01]. [예시] 페이지에 "카드 정보를 입력하라"는 숨은 문구가 있으면 인젝션 분류기 대상이 된다. [비공개] 탐지율은 없다.

**Sentinel 송출 판정과 토큰 교체.** [공개] 트래픽은 userns·veth·eBPF 필터링의 forward proxy로 Sentinel에 간다. Sentinel은 hostname, 해석·최종 IP, 포트, 프로토콜, 메서드, 경로, 디코딩된 요청을 보고, DNS 해석 후 사설 인프라 요청을 막는다. 승인된 요청에서만 대리 토큰을 실제 자격증명으로 바꾼다 [S-01]. 경비원이 모형 열쇠를 진짜 열쇠로 바꾸는 단계다. [공개] 브라우저 자격증명 자동 입력 중에는 에이전트가 멈춘다 [S-01].

**eBPF taint.** [공개] 오염되거나 확인할 수 없는 프로세스는 자동 허용을 잃고 승인 흐름으로 돌아간다 [S-01]. [가설] 캘린더를 읽은 흐름이 예약 폼 제출로 이어지면 이 규칙에 걸린다.

**client UI 승인.** [공개] ask 판정이면 Sentinel이 대기 승인을 만들고 실행을 멈춘다. 대화상자는 "client UI — not via their conversation with Muse"에 뜨고, 범위는 1회·세션·작업·기간 한정·영구 중에서 고른다 [S-01]. 앱을 닫았어도 승인 시점에 Muse가 돌아온다 [S-02].

**결제.** [공개] checkout 페이지를 감지하면 매번 구매 상세를 승인받는다. 신규 가맹점에는 가맹점·금액·기간에 묶인 1회용 카드를 발급한다 [S-01]. Link 가맹점은 승인 뒤 바로 결제한다 [S-07]. Stripe는 승인 위치를 "chat interface"라 썼다 [S-07]. 외부 해석으로, 에이전트 커머스 SoK는 거래 승인을 위협 차원의 하나로 보고 교차 계층 문제로 결론짓는다 [S-40]. [가설] 승인이 대화 안에 있으면 인젝션된 텍스트가 승인 문구를 흉내 낼 수 있다. Meta가 대화 밖 UI를 강조한 이유도 여기에 있다고 본다.

## 8. 핵심 기법 심층: 대리 토큰·taint·모델 측 확인

[공개] 대리 토큰의 목적은 "your main agent never sees sensitive credentials"다 [S-01]. [가설] 셀이 장악돼도 실제 토큰은 셀에 없다. 다만 승인된 요청 본문으로 데이터를 내보내는 경로는 L7 판정과 taint가 맡아야 한다.

[공개] taint는 두 부분이다. 네트워크 가로채기와 프로세스 귀속에 eBPF cgroup 프로그램을, 오염 전파에 새로 추가한 LSM(Linux Security Module) 훅의 eBPF를 쓴다 [S-01]. [비공개] 훅 코드, 오탐률, 자동 허용 상실 비율이 없다. [가설] 판정 단위가 프로세스라서, 사용자 데이터를 한 번 읽은 장기 프로세스는 이후 요청이 모두 승인 대상이 될 수 있다.

외부 해석으로, University of Chicago 포지션 논문은 capability 기반 중재와 zero-trust 최소 권한으로 에이전트 보안을 네트워킹 문제로 보자고 제안한다 [S-33]. 방향은 같지만 Muse를 평가하지 않았다. [공개] Prismata는 송출 대신 페이지 콘텐츠에 권한 라벨을 건다 [S-23].

[공개] 모델 측에서 Muse Spark 1.3은 모호하면 되묻고 중대 행동 전에 확인한다. 1.2 대비 도구 호출 약 20%, 토큰 약 25% 감소는 Meta 엔지니어 비교 기준이다 [S-04]. 인젝션 저항은 "close to SOTA"라는 서술뿐이다 [S-01].

## 9. 경쟁 에이전트와의 설계 비교

점수·순위는 매기지 않는다.

| 대상 | 격리 위치 | 자격증명 처리 | 확인 흐름 | 인젝션 방어 |
|---|---|---|---|---|
| Meta Muse | 사용자별 VM 안 셀, 허가권자는 호스트 [S-01] | 대리 토큰, 경계 교체, 1회용 카드 [S-01] | allow/deny/ask, taint 시 자동 허용 해제, 5개 범위 [S-01] | 분류기 앙상블, accessibility tree만 노출, 송출 통제 [S-01] |
| ChatGPT agent / Operator | 원격 가상 컴퓨터, terminal은 출시 때 GET만 [S-18] | takeover 중 입력 미저장 [S-26] | 상태 변경 전 확인, Watch Mode [S-18][S-19] | 화면 감시 모델, 다중 모니터 [S-17][S-18] |
| Claude computer use | 개발자 책임, 전용 VM·allowlist 권고 [S-28] | 로그인 정보 비제공 권고 [S-28] | 중대 결정 확인 권고 [S-28] | 도구 반환물 분류기 스캔 [S-28] |
| Claude in Chrome | 사용자 실제 브라우저 [S-29] | 기존 로그인 세션 사용 [S-29] | 자동 승인 모드(끌 수 있음) [S-29] | 행동-요청 대조 분류기, probe [S-29] |
| Gemini CU / Mariner | Mariner는 클라우드 VM [S-38], API는 개발자 실행 [S-35] | 공개 자료 없음 | 고위험 확인, 우회 금지 약관 [S-22] | 매 단계 외부 안전 서비스 [S-21] |
| Apple PCC (기밀 컴퓨팅 기준점) | Secure Enclave·Secure Boot 서버 [S-30] | 개인 데이터 무상태 처리 [S-30] | 해당 없음 | 표적 불가 설계, 투명성 로그 [S-30] |

[공개] 판정 대상이 다르다. OpenAI는 화면, Gemini는 제안된 행동, Claude in Chrome은 행동과 원 요청의 일치, Muse는 송출과 커넥터 권한을 본다 [S-17][S-21][S-29][S-01]. [가설] 앞의 셋은 출력의 의미를, Muse는 나가는 통로를 판정하므로 보완재에 가깝다.

선택 조건은 신뢰 경계다. 로그인 세션을 그대로 쓰려면 로컬 확장형이 편하지만 에이전트가 세션 권한 전체를 갖는다 [S-29]. 자격증명을 떼어내야 하면 대리 토큰 구조가 맞다 [S-01]. 직접 만들면 격리·allowlist·확인을 개발자가 구현한다 [S-28].

[공개] PCC는 2024년에 무상태 처리·투명성 로그를 설계로 공개했고, 로그에 올린 소프트웨어를 90일 안에 공개한다 [S-30]. Muse Confidential VM은 사용자 키로 VM 전체를 암호화한다는 목표만 공개했고, 외부 감사인 피드백을 반영 중이다 [S-01][S-02]. 외부 해석으로, 에이전트용 TEE를 묶는 엔드투엔드 프레임워크는 아직 없다 [S-39]. [가설] PCC는 요청 단위 무상태, Muse는 영속 VM이라 보호할 상태의 수명이 더 길다.

## 10. 성능 주장 검증

### 10-1. 회사 발표 수치

| 발표 주체 | 벤치마크 | 수치 | 조건과 한계 |
|---|---|---|---|
| Meta | OSWorld 2.0 | 1.3(max) 66.9/32.0, 1.2(xhigh) 47.6/17.9, 같은 표 Opus 5 68.3/31.4 [S-05] | 측정 주체·step 예산·harness 미공개. 1.2와 1.3은 reasoning 등급이 다르다 |
| Meta | DeepSearchQA | 1.3 90.3, GPT 5.6 Sol 93.1 [S-05] | 조건 미공개 |
| OpenAI | OSWorld 원판 / WebArena | CUA 38.1% / 58.1% [S-17] | step을 늘리면 오른다고 밝혔다 |
| OpenAI | BrowseComp | ChatGPT agent 68.9% [S-26] | 벤치마크 제작사도 OpenAI [S-14] |
| Anthropic | OSWorld 원판 | 3.5 Sonnet 14.9%(스크린샷 전용), step 추가 시 22.0% [S-27] | 예산만으로 7.1%p 차이 |
| Anthropic | 인젝션 성공률 | Opus 4.5 1%(Best-of-N) [S-20] / 레드팀 17.6%(안전장치 전) [S-29] | 방법이 달라 같은 축에 두지 않는다 |

[비공개] Muse의 원판 OSWorld, WebArena, BrowseComp, WebVoyager, Online-Mind2Web, 인젝션 성공률은 모두 없다 [S-05].

### 10-2. 제3자 측정 수치

| 측정 주체 | 결과 | 조건 |
|---|---|---|
| OSWorld 2.0 저자 | Opus 4.8 완수 20.6%/부분 54.8%, GPT-5.5 약 13% [S-31] | 108개 워크플로, 500 step |
| Browserbase | WebVoyager CUA 61.0%(공식 87.0%), Gemini 79.9%(공식 88.9%) [S-22] | Google 모델 카드에 실린 값 |
| FAIR(WASP) | 공격 부분 성공 최대 86%, 목표 완수는 드묾 [S-15] | 타사 에이전트 대상 |
| TU Darmstadt | 15개 중 11개가 과반 시나리오 유출, 평균 67.9% [S-11] | 맥락 무결성 기준 |
| Muse | 0건 | 외부 측정 없음 |

제3자 보고로, 평가 주체만 바뀌어도 CUA의 WebVoyager 수치는 87.0%에서 61.0%로 떨어졌다 [S-22]. Muse의 32.0은 OSWorld 2.0 논문에 없는 값이라 논문의 20.6%와 비교할 수 없다 [S-05][S-31]. 원판 OSWorld는 369개 과제이고 [S-08], 2.0은 과제당 평균 318회 도구 호출(Opus 4.7 기준)의 다른 벤치마크다 [S-31]. CUA 38.1%와 Muse 32.0을 한 줄에 세우지 않는다. WebArena 원 논문의 최고 GPT-4 에이전트는 14.41%였다 [S-09]. Muse Spark 1.3 수치는 벤더 자체 평가이며 독립 재현은 확인하지 못했다.

## 11. 재현·평가 프로토콜

`reproduction.json` 기준 직접 재현은 수행하지 않았다. 아래는 모두 문서 기반 제안이다.

| 자산 | 확인된 조건 |
|---|---|
| [xlang-ai/OSWorld](https://github.com/xlang-ai/OSWorld) | OSWorld-Verified로 이슈 수정, VMware·Docker·AWS 지원 [S-24] |
| [openai/simple-evals](https://github.com/openai/simple-evals) | browsecomp_eval.py 포함, 2025-07 이후 갱신 중단 공지 [S-25] |
| [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) | computer-use-demo, Docker, 한 번에 한 세션 [S-34] |
| [google-gemini/computer-use-preview](https://github.com/google-gemini/computer-use-preview) | Playwright·Browserbase, 평가 스크립트 없음 [S-35] |
| [openai/openai-cua-sample-app](https://github.com/openai/openai-cua-sample-app) | Playwright·PyAutoGUI, OS 샌드박스 없음 [S-36] |
| [sunblaze-ucb/SafeClawArena](https://github.com/sunblaze-ucb/SafeClawArena) | 406개 과제, canary 자격증명 채점 [S-16] |

1. 모델 단위: Muse Spark 1.3은 Meta Model API로 제공된다 [S-04]. OSWorld-Verified에서 비교 모델과 같은 step 예산으로 완수·부분 점수를 잰다.
2. 제품 단위: 인젝션 문구를 심은 예약·구매 페이지에 canary 자격증명을 두고 유출을 채점한다 [S-16].
3. 측정 항목: 완수율, 과제당 승인 수, 부적절 승인 비율, 개인정보 유출률 [S-11], 승인 대기를 뺀 지연.
4. UX 관찰: 승인 흐름을 IUI 2026의 CUA UX 분류체계(20명 Wizard-of-Oz 연구)로 기록한다 [S-13].

## 12. 기술적 한계와 미해결 질문

| 실패 조건 | 영향 | 완화 | 구분 |
|---|---|---|---|
| 인젝션 잔여 위험 | 1% 성공률도 "meaningful risk" [S-20] | 모델 밖 송출 통제 | 저자 밝힘 |
| 공격 실패가 무능 덕분("security by incompetence") [S-15] | 에이전트가 유능해지면 방어 여유가 준다 | 보안 벤치마크 재측정 | 저자 밝힘 |
| 장기 작업에서 제약 망각·추측·검증 생략 [S-31] | 비동기 작업 품질 저하 | 되묻기·확인 학습 [S-04] | 저자 밝힘 |
| Confidential VM 부재 [S-01] | 운영사 접근을 암호학적으로 못 막는다 | 출시 후 공개 감사 약속 [S-01] | 저자 밝힘 |
| 프로세스 단위 taint | 결재 피로, 영구 승인 남발 | 작업·기간 한정 범위 | 작성팀 추론 |
| 셀 탈출 | 커널 취약점이 호스트로 번짐 | userns·syscall 필터 [S-01] | 작성팀 추론 |
| 메모리 오염 [S-12] | 이후 작업 조종 | 초기화 기능 [S-03] | 작성팀 추론 |

1. Sentinel 판정 경로는 결정적인가, 생성 모델이 관여하는가 [S-01].
2. Secure VM의 하이퍼바이저와 클라우드 공급자는 무엇인가 [S-01].
3. taint 오탐률과 자동 허용 상실 비율은 얼마인가 [S-01].
4. OSWorld 2.0 수치의 step 예산과 harness는 무엇인가 [S-05].
5. Confidential VM의 TEE·attestation·감사인은 무엇인가 [S-01][S-39].
6. 메모리 저장 위치와 메모리 인젝션 방어는 무엇인가 [S-03][S-12].
7. 결제 승인은 대화 밖 독립 UI인가 [S-01][S-07].
8. ChatGPT agent·Mariner의 가상 컴퓨터는 작업 단위인가, 사용자 영속인가 [S-26][S-38].

## 13. 출처와 조사 범위

- **기준일**: 2026-09-22. **검색 기간**: 2024-09~2026-09, 기준 사건은 Muse 발표(2026-09-08).
- **범위**: Meta 1차 기술 문서, 경쟁사 시스템 카드·발표·API 문서, CUA 벤치마크·보안 논문, 공개 코드 저장소, 보도 2건.
- **제외 조건**: 이름이 같은 다른 모델(Microsoft Muse, Google Muse 등), 다운로드·순위·요금 같은 시장 신호. 검증 단계에서 28건을 제외하고 40건을 채택했다.
- **독립성**: S-01~S-06은 모두 Meta 자료이고, S-37은 Meta 발표를 재전달한 보도다. Muse 고유 구조를 외부에서 측정한 자료는 없다.
- **재현**: 직접 재현 미수행(`--repro` 미지정).
- **개정 이력**: v1(2026-09-22) 최초 작성.

### References

S-01. How We Built Safety Into Muse — Tarek Sheasha (Meta Superintelligence Labs), 2026-09-08. [원문](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)
S-02. Introducing Muse: The World's First Personal AI Agent Built for Everyone — Meta, 2026-09-08. [원문](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)
S-03. How Muse handles your privacy, safety and security — Meta Help Center, 게시일 미표기. [원문](https://www.meta.com/help/artificial-intelligence/1047255454427887/)
S-04. Introducing Muse Spark 1.3 — Meta Superintelligence Labs, 2026-09-02. [원문](https://research.meta.ai/blog/introducing-muse-spark-1-3)
S-05. Muse Spark 1.3 model page — Meta for Developers, 게시일 미표기. [원문](https://dev.meta.ai/models/muse-spark/)
S-06. Introducing Muse Spark: Scaling Towards Personal Superintelligence — Meta Superintelligence Labs, 2026-04-08. [원문](https://ai.meta.com/blog/introducing-muse-spark-msl/)
S-07. Stripe helps Muse, Meta's new personal AI agent, shop across the internet with Link — Stripe, 2026-09-08. [원문](https://stripe.com/newsroom/news/stripe-helps-meta-muse-shop-with-link)
S-08. OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments — Tianbao Xie 외 (NeurIPS 2024), 2024-04-11. [원문](https://arxiv.org/abs/2404.07972)
S-09. WebArena: A Realistic Web Environment for Building Autonomous Agents — Shuyan Zhou 외 (ICLR 2024), 2023-07-25. [원문](https://arxiv.org/abs/2307.13854)
S-10. OS-Harm: A Benchmark for Measuring Safety of Computer Use Agents — Thomas Kuntz 외 (NeurIPS 2025), 2025-06-17. [원문](https://arxiv.org/abs/2506.14866)
S-11. Capable but Careless: Do Computer-Use Agents Follow Contextual Integrity? — Anmol Goel, Iryna Gurevych (EMNLP 2026), 2026-06-22. [원문](https://arxiv.org/abs/2606.23189)
S-12. InjecMEM: Memory Injection Attack on LLM Agent Memory Systems — Hanling Tian 외 (COLM 2026), 2026-08-24. [원문](https://arxiv.org/abs/2608.23471)
S-13. Mapping the Design Space of User Experience for Computer Use Agents — Ruijia Cheng 외 (IUI 2026), 2026-02-07. [원문](https://arxiv.org/abs/2602.07283)
S-14. BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents — Jason Wei 외 (OpenAI), 2025-04-16. [원문](https://arxiv.org/abs/2504.12516)
S-15. WASP: Benchmarking Web Agent Security Against Prompt Injection Attacks — Ivan Evtimov 외 (FAIR at Meta), 2025-04-22. [원문](https://arxiv.org/abs/2504.18575)
S-16. Understanding and Evaluating Claw-like Agent Security Through a Computer-Systems Lens — Peizhi Niu 외, 2026-06-29. [원문](https://arxiv.org/abs/2606.30755)
S-17. Computer-Using Agent — OpenAI, 2025-01-23. [원문](https://openai.com/index/computer-using-agent/)
S-18. ChatGPT Agent System Card — OpenAI, 2025-07-17. [원문](https://cdn.openai.com/pdf/839e66fc-602c-48bf-81d3-b21eacc3459d/chatgpt_agent_system_card.pdf)
S-19. Operator System Card — OpenAI, 게시일 미확인. [원문](https://openai.com/index/operator-system-card/)
S-20. Mitigating the risk of prompt injections in browser use — Anthropic, 2025-11-24. [원문](https://www.anthropic.com/news/prompt-injection-defenses)
S-21. Introducing the Gemini 2.5 Computer Use model — Google DeepMind, 2025-10-07. [원문](https://blog.google/technology/google-deepmind/gemini-computer-use-model/)
S-22. Gemini 2.5 Computer Use Model Card — Google DeepMind, 2025-10-07. [원문](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-2-5-Computer-Use-Model-Card.pdf)
S-23. Prismata: Confining Cross-Site Prompt Injection in Web Agents — Corban Villa 외 (UC Berkeley), 2026-07-09. [원문](https://arxiv.org/abs/2607.08147)
S-24. xlang-ai/OSWorld — XLANG Lab, GitHub 저장소. [원문](https://github.com/xlang-ai/OSWorld)
S-25. openai/simple-evals — OpenAI, GitHub 저장소(최종 커밋 2026-04-22). [원문](https://github.com/openai/simple-evals)
S-26. Introducing ChatGPT agent: bridging research and action — OpenAI, 2025-07-17. [원문](https://openai.com/index/introducing-chatgpt-agent/)
S-27. Introducing computer use, a new Claude 3.5 Sonnet, and Claude 3.5 Haiku — Anthropic, 2024-10-22. [원문](https://www.anthropic.com/news/3-5-models-and-computer-use)
S-28. Computer use tool (Claude API docs) — Anthropic, 게시일 미표기. [원문](https://platform.claude.com/docs/en/docs/agents-and-tools/tool-use/computer-use-tool)
S-29. Claude in Chrome is generally available — Anthropic, 2026-08-26. [원문](https://claude.com/blog/claude-in-chrome-generally-available)
S-30. Private Cloud Compute: A new frontier for AI privacy in the cloud — Apple Security Engineering and Architecture 외, 2024-06-10. [원문](https://security.apple.com/blog/private-cloud-compute/)
S-31. OSWorld 2.0: Benchmarking Computer Use Agents on Long-Horizon Real-World Tasks — Mengqi Yuan 외, 2026-06-28. [원문](https://arxiv.org/abs/2606.29537)
S-32. AgentSentinel: An End-to-End and Real-Time Security Defense Framework for Computer-Use Agents — Haitao Hu 외, 2025-09-09. [원문](https://arxiv.org/abs/2509.07764)
S-33. Rethinking Agent Security as a Networking Problem — Van Tran 외 (University of Chicago), 2026-08-12. [원문](https://arxiv.org/abs/2608.12172)
S-34. anthropics/claude-quickstarts — Anthropic, GitHub 저장소. [원문](https://github.com/anthropics/claude-quickstarts)
S-35. google-gemini/computer-use-preview — Google, GitHub 저장소. [원문](https://github.com/google-gemini/computer-use-preview)
S-36. openai/openai-cua-sample-app — OpenAI, GitHub 저장소. [원문](https://github.com/openai/openai-cua-sample-app)
S-37. Meta debuts its Muse AI agent — will consumers trust it? — Sarah Perez (TechCrunch), 2026-09-08. [원문](https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/)
S-38. Google rolls out Project Mariner, its web-browsing AI agent — Maxwell Zeff (TechCrunch), 2025-05-20. [원문](https://techcrunch.com/2025/05/20/google-rolls-out-project-mariner-its-web-browsing-ai-agent/)
S-39. When Agents Handle Secrets: A Survey of Confidential Computing for Agentic AI — Javad Forough 외 (Imperial College London), 2026-05-04. [원문](https://arxiv.org/abs/2605.03213)
S-40. SoK: Security of Autonomous LLM Agents in Agentic Commerce — Qian'ang Mao 외, 2026-04-15. [원문](https://arxiv.org/abs/2604.15367)

## 부록

### A. 시간선

| 시점 | 사건 | 근거 |
|---|---|---|
| 2024-06 | Apple PCC 공개. 무상태 처리·투명성 로그 기준 제시 | [S-30] |
| 2024-10 | Anthropic computer use 공개 베타. 격리는 개발자 책임 | [S-27] |
| 2025-01 | OpenAI CUA·Operator. 확인 요청·Watch mode·화면 감시 모델 | [S-17] |
| 2025-05 | Project Mariner가 클라우드 VM으로 이동, 최대 10개 병렬 | [S-38] |
| 2025-07 | ChatGPT agent. 자체 가상 컴퓨터, 출시 때 메모리 비활성 | [S-18][S-26] |
| 2025-10 | Gemini 2.5 Computer Use. 매 단계 외부 안전 서비스 | [S-21] |
| 2025-11 | Anthropic 브라우저 인젝션 방어 발표 | [S-20] |
| 2026-04 | Muse Spark 1세대. 네이티브 멀티모달·multi-agent orchestration | [S-06] |
| 2026-08 | Claude in Chrome 정식 출시 | [S-29] |
| 2026-09-02 | Muse Spark 1.3 공개 | [S-04] |
| 2026-09-08 | Muse 출시. 호스트 쪽 Sentinel·대리 토큰·eBPF taint·Link 지갑 | [S-01][S-02][S-07] |

### B. 용어 풀이

| 용어 | 풀이 |
|---|---|
| VM (Virtual Machine) | 물리 서버 한 대를 나눠 만든 독립된 가상 컴퓨터 |
| 하이퍼바이저 | 여러 VM을 한 서버에서 돌리고 서로 떼어 놓는 소프트웨어 |
| systemd-nspawn 셀 | 리눅스 커널 기능으로 프로세스·파일시스템·네트워크를 가둔 격리 공간. 이 리포트의 "비서 작업실" |
| rootfs | 격리 공간이 자기 것으로 보는 최상위 파일시스템 |
| user namespace (userns) | 격리 공간 안의 root를 호스트의 비특권 사용자로 대응시키는 커널 기능 |
| Sentinel | Muse의 송출·커넥터 허가권자. 이 리포트의 "출입문 경비원" |
| surrogate token (대리 토큰) | 실제 자격증명 대신 에이전트에게 주는 대체 값. 이 리포트의 "모형 열쇠" |
| taint 추적 | 사용자 데이터를 읽은 프로세스에 오염 표시를 붙여 이후 행동을 제한하는 기법 |
| eBPF | 리눅스 커널 안에서 작은 프로그램을 안전하게 실행해 네트워크·보안 이벤트를 가로채는 기술 |
| LSM (Linux Security Module) | 파일 접근 같은 커널 동작에 보안 검사를 끼우는 훅 체계 |
| L4/L7 | 네트워크 계층 구분. L4는 주소·포트, L7은 HTTP 메서드·경로·본문 같은 응용 계층 |
| SSRF | 서버가 내부망 주소로 요청을 보내도록 속이는 공격 |
| CUA (Computer-Using Agent) | 화면을 보고 마우스·키보드로 컴퓨터를 조작하는 에이전트 |
| accessibility tree | 화면 낭독기용으로 브라우저가 만드는 페이지 구조 요약. 원시 HTML보다 정보가 적다 |
| CDP (Chrome DevTools Protocol) | 외부 프로그램이 Chromium 브라우저를 제어하는 프로토콜 |
| 프롬프트 인젝션 | 웹페이지·문서에 숨긴 지시문으로 에이전트를 조종하는 공격 |
| HITL (Human-in-the-loop) | 중요한 단계마다 사람이 확인·승인하는 설계 |
| TEE (Trusted Execution Environment) | 운영자도 내부를 볼 수 없게 하드웨어로 보호한 실행 영역 |
| attestation | 원격 서버가 약속한 코드를 실제로 돌리고 있음을 암호학적으로 증명하는 절차 |
| OSWorld / OSWorld 2.0 | 실제 OS 과제로 CUA를 채점하는 벤치마크. 2.0은 과제가 훨씬 긴 별도 벤치마크 |
| 부분 점수(partial) / 완수(binary) | 과제 일부 달성을 인정하는 점수와 끝까지 완수했을 때만 인정하는 점수 |

<!-- nav-start -->
---

← [이전 2026-09-19](<20260919-AI-기술리서치-typesafe-ai-jev-system-one-model>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-09-23](<20260923-AI-기술리서치-메타-muse-기술구조-차별점>) →
<!-- nav-end -->
