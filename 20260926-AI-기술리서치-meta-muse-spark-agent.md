# Muse는 모델을 덜 믿도록 설계됐고, Spark 1.3은 더 오래 일하도록 학습됐다 — 격리 셀·Sentinel·대체 토큰의 동작과 스코어카드의 조건

*📅 2026-09-26*

---

> 스코어카드는 Spark 1.3의 max 설정을 1.2의 xhigh 설정과 비교했다. 같은 xhigh끼리 보면 GDPval-AA 향상폭은 +139 Elo가 아니라 +94 Elo다 [S-01][S-11].
>
> 작성일: 2026-09-26 | 작성: AI 리서치팀

**이 리포트를 읽는 법.** Part 1은 의사결정자용으로 비유 하나로 도입 판단까지 설명한다. Part 2는 엔지니어용으로 요청 흐름·설계 결정·평가·계산을 등급과 함께 다룬다.

**이 리포트가 답하는 질문**

1. Muse와 Muse Spark 1.3은 각각 무엇이고 어떻게 나뉘어 동작하는가
2. Spark 1.3은 무엇이 나아졌고, 그 수치는 어떤 조건에서 나왔는가
3. 에이전트가 내 계정으로 행동할 때 무엇으로 막고 확인하는가
4. OpenAI·Anthropic·Google 에이전트와 구조가 어떻게 다른가
5. 이메일·Mac 제어·Charm·Realtime Avatar는 어떤 위험을 더하는가
6. 도입한다면 무엇을 재고 어디서 멈춰야 하는가

# Part 1. 쉽게 이해하기

## 1. 30초 요약: 두뇌는 더 오래 일하고, 사무실은 두뇌를 믿지 않는다

Muse는 사용자마다 전용 클라우드 가상 머신(VM)을 두고 그 안에서 앱과 브라우저를 대신 조작하는 Meta의 개인 AI 에이전트다 [S-15]. 두뇌 역할의 모델은 Muse Spark 1.3이다 [S-01][S-03].

비유하면 Muse는 **전용 사무실에서 일하는 대리인**이다. 대리인은 사무실 문 앞의 출입 관리인(Sentinel)을 거쳐야만 밖으로 연락할 수 있고, 손에는 진짜 열쇠 대신 임시 출입증(대체 토큰)만 쥐고 있다 [S-03].

- **무엇이 새로운가.** 일하는 쪽과 허락하는 쪽을 다른 보안 영역으로 나눴다 [S-03].
- **얼마나 좋은가.** 제3자 Artificial Analysis(AA) 종합 지수는 xhigh 61, max 62로 프런티어 대역이다 [S-11]. 벤더 스코어카드는 추론 설정이 달라 향상폭이 부풀려 보인다 [S-02][S-12].
- **무엇을 모르는가.** Sentinel·분류기의 정확도·지연 수치가 없고, 공개된 안전 수치는 4월 모델 기준이다 [S-03][S-04].

| 핵심 수치 | 값 | 조건·출처 |
|---|---|---|
| AA 종합 지수 | xhigh 61 / max 62 (1.2는 57) | 제3자 측정, 09-02 지수 버전 [S-11] |
| 같은 설정 세대 향상 | GDPval-AA 1615 → 1709 (+94 Elo) | 둘 다 xhigh, AA 측정 [S-11] |
| 컨텍스트 윈도우 | 1,048,576토큰 | API 문서 [S-09] |

표 1. 핵심 수치 (작성팀 정리)

## 2. 무엇인가: 전용 사무실의 대리인과 출입 관리인

Muse는 2026-09-08 미국에서 출시된 제품이다 [S-15]. Spark 1.3은 2026-09-02 공개된 모델이며 Meta Model API로도 쓸 수 있다 [S-01][S-09]. 텍스트·이미지·영상·PDF를 읽고 텍스트를 낸다 [S-09].

대리인의 두뇌는 5개월 동안 네 번 바뀌었다. 4월 모델은 여러 에이전트의 병렬 사고를 [S-06], 1.1은 일을 나눠 맡기는 법을 [S-07], 1.2는 작업 도구와 함께 학습하는 법을 [S-08], 1.3은 모호하면 묻고 중대 행동 전 확인하는 법을 익혔다 [S-01].

사무실은 사용자마다 따로 있다. 대리인은 안쪽 작업 칸(런타임 셀)에서만 일하고, 관리인과 열쇠 보관소(authd)는 칸 밖에 있다 [S-03]. 2026-09-23 Connect에서 Meta는 창구를 넓힌다고 발표했다. 얼굴과 목소리의 Realtime Avatar, Mac 앱 조작, 전용 이메일, 휴대 기기 Muse Charm이다 [S-16][S-14][S-18].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260926/20260926_tech-research_person_01.webp" alt="Meta Connect 2026 무대의 Mark Zuckerberg" />
<figcaption><em>그림 1. Meta Connect 2026에서 Muse 확장(Charm·Avatar·Mac·이메일)을 발표하는 장면. 출처: TechCrunch, https://techcrunch.com/2026/09/23/everything-new-coming-to-metas-ai-agent-muse/</em></figcaption>
</figure>


## 3. 왜 필요하고 어디에 쓰는가

에이전트는 사용자 계정으로 메일을 보내고 결제하는데, 웹페이지나 메일 속 숨은 지시(프롬프트 인젝션)가 모델을 조종할 수 있다. Meta·OpenAI·Anthropic·학계 모두 이를 미해결로 본다 [S-03][S-30][S-35][S-55]. Muse는 대리인이 설득당해도 관리인과 열쇠 보관소가 규칙대로 움직이게 해서 피해 범위를 좁힌다 [S-03].

잘 맞는 일은 자료 정리·예약·일정 조율처럼 한 번씩 승인할 수 있는 긴 개인 업무다 [S-01][S-03]. 안 맞는 일은 몇 시간짜리 완전 자동 업무다. Meta 측정에서도 OSWorld 2.0 완전 완료율은 32.0%다 [S-01]. 한 번의 실수가 큰 금융·의료 업무도 맞지 않는다 [S-33].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260926/20260926_tech-research_person_02.webp" alt="Claude in Chrome 프롬프트 인젝션 시연" />
<figcaption><em>그림 2. 웹페이지에 숨은 지시를 따라 확인 없이 메일을 지우는 인젝션 시연(Anthropic 방어 적용 전 사례). 출처: Anthropic, https://claude.com/blog/claude-for-chrome</em></figcaption>
</figure>


## 4. 무엇이 다른가

### 4.1 허락은 두뇌가 아니라 관리인이 내린다

Operator는 확인 요청을 모델에 학습시켰고 [S-30], Gemini Computer Use는 실행 환경을 개발자가 고른다 [S-36]. Muse는 실행 환경까지 사용자별로 주고 허락 권한을 Sentinel 하나에 몰았다 [S-03].

### 4.2 진짜 열쇠는 대리인 손에 없다

승인된 요청이 문을 나설 때만 임시 출입증이 진짜 자격증명으로 바뀐다. 인젝션으로 비밀을 빼내도 쓸모가 없다 [S-03].

### 4.3 스코어카드의 향상폭과 효율 주장은 조건이 섞여 있다

스코어카드는 1.3 max를 1.2 xhigh와 비교해 GDPval-AA +139 Elo를 보여 준다 [S-01][S-02]. 같은 xhigh끼리는 +94 Elo다 [S-11]. 독일 매체 heise는 이 비교가 오해를 부를 수 있다고 지적했다 [S-12]. "도구 호출 약 20%·토큰 약 25% 감소"는 조건 없이 "Meta 엔지니어의 비교"로만 제시됐다 [S-01]. AA 측정에서는 오히려 과제당 비용이 $0.40에서 $0.55로 올랐다 [S-11].

### 4.4 Spark 1.3이 지는 곳

벤더 스코어카드에서도 1.3 max는 12개 수치 중 6개에서 Opus 5 max나 GPT 5.6 Sol max에 뒤진다 [S-01]. AA 측정에서는 장문 추론(AA-LCR)이 83%에서 79%로 떨어졌다 [S-11].

## 5. 도입 현황·리스크·권고

소비자 Muse는 무료 또는 월 $20·$100로 보도됐다 [S-17]. API 단가는 Standard 입력 $1.25·출력 $4.25(100만 토큰당), 학습 사용을 허락하는 Contributor $0.10·$0.20이다 [S-10]. max는 출시 때 제한 프리뷰였고 [S-11][S-12], 09-26 문서에서는 Standard 전용이다 [S-09].

| 리스크 | 수준 | 근거 |
|---|---|---|
| 프롬프트 인젝션 | 높음 | Meta도 미해결이라 밝혔다. 4월 모델 AgentDojo 공격 성공률 11.7% [S-03][S-04] |
| 운영자 데이터 접근 | 중간 | 현 구조는 Meta의 VM 접근을 막지 않는다. Confidential VM은 예정 [S-03] |
| 승인 피로 | 중간 | Anthropic 측정에서 승인 요청 약 93%가 그대로 승인됐다 [S-34] |
| 확장 표면(Mac·이메일·Avatar) | 중간 | 보안 설계 문서가 없다. 로컬 OS는 인젝션 영향이 크다 [S-16][S-30] |

표 2. 주요 리스크 (수준은 작성팀 판단)

**권고.** 즉시: 같은 추론 설정·하네스로 자기 과제를 잰다 [S-02][S-48]. 1개월: 읽기 전용 커넥터로 파일럿하고 결제·발송은 매번 승인으로 둔다 [S-03]. 3개월: 1.3 전용 안전 보고서를 확인한다. **보류 조건**: 규제 데이터는 Confidential VM 출시 전까지, Mac 로컬 조작은 보안 설계 문서가 나오기 전까지 보류한다 [S-03][S-16].

# Part 2. 기술 심층 분석

주장 등급: [발표] 회사·저자 1차 발표, [제3자] 독립 주체 측정, [해석] 외부 분석가 해석, [추론] 작성팀 추론, [계산] 작성팀 계산(산식·입력 출처 공개).

## 6. 기술 지도: 정의·스택 위치·접근 유형

**정의 삼각측량.** 제품 문서는 Muse를 "전용 클라우드 VM에서 자기 브라우저로 일하는 개인 에이전트"로 [S-15][발표], 보안 문서는 "root를 가진 LLM 에이전트가 아니라 한 박스 위의 두 격리 보안 도메인"으로 정의한다 [S-03][발표]. Gemini Computer Use는 "모델이 행동을 제안하고 클라이언트가 실행하는 루프"다 [S-36][발표]. 공통점은 셋이다. ① 모델은 제안하고 실행·허가는 다른 계층이 쥔다. ② 상태를 바꾸는 행동 앞에 확인이 있다 [S-30][S-37]. ③ 장기 과제가 목표다 [S-01][S-46]. 원형은 생각·행동·관측을 번갈아 내는 ReAct 루프다 [S-40][발표]. Spark 문서는 ReAct를 인용하지 않지만 도구 루프 형태가 같다 [S-07][추론].

| 계층 | 기존 방식 | 이 기술의 방식 | 근거 |
|---|---|---|---|
| 모델 | 한 에이전트가 오래 생각 | 병렬 사고 → 오케스트레이터·서브에이전트 → 하네스 공동 학습 → 협업 행동 | [S-06][S-07][S-08][S-01] |
| 하네스·커넥터 | 하네스와 같은 환경의 CLI 커넥터 | 하네스(Hatch)는 셀 안, 커넥터 로직은 셀 밖 privsep 워커 | [S-03] |
| 실행 격리 | 개발자 책임(Gemini CU), gVisor 컨테이너(claude.ai) | 사용자별 VM + systemd-nspawn 셀 | [S-36][S-34][S-03] |
| 권한·송신 | 의심 시 멈추는 모니터(Operator) | Sentinel이 행동·송신을 allow/deny/ask로 결정 | [S-30][S-03] |
| 자격증명 | 하네스 환경에 자격증명 존재 | 대체 토큰 → 승인 뒤 경계에서 교체 | [S-03][S-44] |

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260926/20260926_tech-research_key_content_01.webp" alt="Muse Spark 1.2 Terminal-Bench 2.1 비교 차트" />
<figcaption><em>그림 3. Muse Spark 1.2 공개 시점의 Terminal-Bench 2.1 비교(1.3 수치 아님, 벤더 자체 평가). 출처: Meta AI Research, https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2</em></figcaption>
</figure>


표 3. Muse의 스택 위치 (작성팀 정리)

분류 기준은 "행동을 막는 판단이 어디서, 확률적으로 또는 결정론적으로 내려지는가"다.

| 유형 | 원리 | 대표 사례 | 근거 |
|---|---|---|---|
| A. 모델 내 안전장치 | 학습으로 인젝션 무시·확인 요청 | Operator 강건화, Spark 1.3 비가역 행동 보정 | [S-30][S-01] |
| B. 모델 밖 확률적 감시자 | 별도 모델·분류기가 멈춤·확인 요구 | Operator 모니터, Gemini 행동별 서비스, Claude 분류기 | [S-30][S-36][S-35] |
| C. 호스트측 권한 주체 | 에이전트는 제안만, 셀 밖 서비스가 규칙·승인으로 집행 | Muse Sentinel·authd, Anthropic Cowork VM | [S-03][S-34] |
| D. 설계 단계 capability 분리 | 제어 흐름을 코드로 고정, 값 단위 태그로 정책 강제 | CaMeL, 설계 패턴 6종 | [S-55][S-56] |

표 4. 가드레일 접근 유형

Muse는 C를 뼈대로 A·B를 겹친다 [S-03][발표]. 오염 추적이 프로세스 단위라 D의 값 단위 추적과는 다르다 [S-03][S-55][추론].

**기존 방법의 병목.** A는 확률적이라 Operator의 모델 단독 인젝션 취약도가 학습 뒤에도 23% 남았다 [S-30][발표]. B는 신규 공격마다 모니터를 빠르게 갱신해야 한다 [S-30][발표]. D는 효용을 잃는다(77% 대 무방어 84%, 입력 토큰 2.82배) [S-55][발표]. C는 확률적 방어가 놓친 것을 결정론적 경계가 받아내는 구조다 [S-34][발표].

## 7. 작동 원리: 두뇌의 계보와 요청 한 건의 흐름

### 7.1 두뇌: 오래 생각하기 대신 나눠 생각하기

4월 모델은 협력 에이전트 수를 늘려 "비슷한 지연에서 더 높은 성능"을 주장했고, 사고 시간 패널티를 건 강화학습(thought compression)으로 추론을 압축했다 [S-06][발표]. 1.1은 메인이 계획하고 서브에이전트에 병렬로 맡기고 1M 컨텍스트에서 핵심 단계를 남겨 압축하도록 학습했다 [S-07][발표]. 컴퓨터 사용은 빠르면 스크립트, 단순하면 클릭을 고르고 행동을 묶어 낸다 [S-07][발표]. 외부 연구에서 도구 혼용은 추론 모델에 +4.0pp, 비추론 모델에 −5.9pp였고, 추론 모델도 도구로 풀 수 있는 과제의 23.9%에서만 도구를 썼다 [S-61][제3자]. 1.3은 여러 하네스에서 학습해 명확화 질문·도움 요청·중대 행동 전 확인을 더했다 [S-01][발표].

### 7.2 요청 한 건 따라가기: "캘린더 초대 메일 보내 줘"

1. 앱이 보안 전송 계층으로 사용자 VM에 연결한다. 셀 안의 하네스 Hatch가 Spark 1.3을 부르고, 모델은 메일 커넥터 호출을 제안한다 [S-03][발표].
2. 셀 안 CLI는 인자 파싱과 허용 파일 열기만 하고, 커널이 상대를 인증하는 Unix 소켓(SO_PEERCRED)으로 셀 밖 privsep 워커에 넘긴다 [S-03][발표].
3. Sentinel이 {커넥터, 메서드, 행동 유형, 범위, 요청 맥락}을 사용자 정책에 대조해 `allowed`·`denied`·`ask`를 낸다 [S-03][발표].
4. `ask`면 실행이 멈추고 대화창이 아닌 클라이언트 UI에 승인 창이 뜬다. 답은 모델을 거치지 않고 Sentinel로 간다 [S-03][발표].
5. 승인된 송신은 프록시에서 호스트명·해석 IP·포트·경로·디코딩된 요청을 검사받고, 사설 인프라 주소는 막힌다 [S-03][발표].
6. 네트워크 경계에서 authd의 실제 자격증명이 대체 토큰과 바뀐다 [S-03][발표].

```text
[앱] ─TLS─▶ VM ┬ 셀(nspawn): Hatch ─▶ Spark 1.3 ─▶ 커넥터 CLI(대체 토큰)
               │        │ Unix 소켓(SO_PEERCRED)
               └ 셀 밖: privsep ─▶ Sentinel ─ask─▶ [클라이언트 UI 승인]
                                      │ allow
                        프록시(L4·L7) ─▶ authd 토큰 교체 ─▶ 외부 서비스
```

그림 4. 요청 한 건의 처리 흐름 (작성팀 작성, 구성요소 출처 [S-03])

모델이 속아 엉뚱한 호출을 제안해도 실행 여부는 셀 밖 규칙이 정한다 [S-03][추론]. 브라우저는 셀 밖 브로커가 CDP(Chrome DevTools Protocol)를 관리하고, 서브에이전트는 원시 DOM 대신 접근성 트리를 본다 [S-03][발표]. 결제는 매번 승인하며 가맹점·금액·유효기간을 고정한 1회용 카드를 쓴다 [S-03][S-15][발표].

### 7.3 사무실 벽의 재료: 기초 기술과 Muse 적용 여부

systemd-nspawn은 네임스페이스로 파일시스템·프로세스·IPC를 나누는 경량 컨테이너다. 매뉴얼은 사용자 네임스페이스 없이는 샌드박스를 "쉽게 우회"할 수 있고 기본 capability에 `CAP_SYS_ADMIN`이 있다고 경고한다 [S-41][발표]. Muse는 셀 root를 비특권 호스트 사용자로 매핑하고 `io_uring`·`CAP_SYS_PTRACE`·`CAP_NET_ADMIN`을 막았다 [S-03][발표]. 경고 조건을 피한 구성이다 [추론]. eBPF는 검증된 프로그램을 커널 훅에 붙이는 기술이다. 검증기는 안전만 보고 보안 의도는 보지 않는다 [S-43][발표]. Muse는 eBPF로 송신을 프로세스에 귀속하고 오염을 전파한다 [S-03][발표]. RFC 8693은 범위를 좁힌 짧은 수명 토큰으로 바꿔 주는 표준이고 authd 교체와 원리가 닮았다 [S-44][추론].

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260926/20260926_tech-research_architecture_01.webp" alt="eBPF 맵 구조" />
<figcaption><em>그림 5. eBPF 프로그램이 맵으로 사용자 공간과 상태를 주고받는 구조(일반 원리, Muse 적용 여부는 본문 참조). 출처: eBPF.io, https://ebpf.io/what-is-ebpf/</em></figcaption>
</figure>


### 7.4 공개 범위

| 항목 | 공개된 사실 | 비공개·확인 불가 | 대체 근거 |
|---|---|---|---|
| Spark 1.3 구조 | 입출력, 컨텍스트, 추론 강도 [S-09] | 파라미터 수·아키텍처·학습 데이터 | 4월 모델 연산 절감 주장 [S-06] |
| Spark 1.3 안전 | "주입 저항 SOTA 근접" [S-03] | 전용 안전 카드·수치 | 4월 모델 보고서 [S-04] |
| Sentinel·분류기 | 결정 3종, 분류기 5종 [S-03] | 정확도·오탐률·지연 | 모니터 회피 연구 [S-62] |
| VM·격리 | 셀 구성·userns·syscall 축소 [S-03] | VM 사양·하이퍼바이저·오버헤드 | nspawn 매뉴얼 [S-41] |
| 효율 주장 | 도구 호출 ~20%·토큰 ~25% 감소 [S-01] | 과제·추론 강도·측정 방식 | AA 비용 측정 [S-11] |
| Mac·이메일·Charm | 발표 문구·일부 사양 [S-16][S-18] | 실행 위치·보안 설계 | OpenAI 로컬 OS 경고 [S-30] |

표 5. 공개 범위 (작성팀 정리)

## 8. 설계 결정 해부

| 설계 결정 | 작동 방식 | 효과 | 대가 | 근거 |
|---|---|---|---|---|
| 두 보안 도메인 분리 | 하네스는 nspawn 셀, 보안 서비스는 셀 밖 | 셀 탈취가 보호 장치 해제로 안 이어짐 | nspawn은 "not a security feature", 옵션 구성이 전제 | [S-03][S-41] |
| Sentinel 단일 권한 주체 | 행동·송신을 allow/deny/ask로 결정 | 모델이 스스로 허가 불가 | 감시자도 회피 대상(다른 시스템에서 성공 최대 88%) | [S-03][S-62] |
| 대체 토큰 교체 | 승인 뒤 경계에서 실제 자격증명 삽입 | 인젝션으로 비밀 탈취 불가 | 허용된 목적지 경유 유출은 별개 | [S-03][S-34] |
| tainted egress | 사용자 데이터를 읽은 프로세스는 자동 허용 상실 | 승인 요청의 신호 대 잡음비 조정 | 오염 프로세스가 많을수록 승인 증가 | [S-03] |
| 승인 = capability 5종 | 1회·세션·작업·기간·영구, 범위와 정확히 일치해야 통과 | 대화 속 동의가 권한이 되지 않음 | 균형점은 계속 조정 대상 | [S-03] |
| Avatar 확산·CFG 공동 증류 | 교사 40스텝×3패스 → 학생 2스텝 | 청크당 평가 60배 감소 | 평가자 수·신뢰구간 없음 | [S-05] |

표 6. 설계 결정별 효과와 대가 (작성팀 정리)

### 8.1 두 보안 도메인과 privsep

업계 "표준 방식"에서는 인젝션이 하네스 옆 커넥터 CLI의 코드를 바꿔 자격증명을 쓸 수 있다 [S-03][발표]. Muse는 역할을 셋으로 나눴다. privsep은 어디서 실행할지, authd는 어떤 자격증명을 쓸지, Sentinel은 행동을 허가할지 정한다 [S-03][발표]. 워커는 cgroup으로 식별되고 자격증명 허용 목록을 가지므로, 캘린더 워커가 파라미터만 바꿔 이메일 자격증명을 받을 수 없다 [S-03][발표]. 효과 수치는 없다. 공격자가 셋을 모두 속여야 피해가 난다는 구조적 이점만 있다 [추론]. 대가로 셀 경계의 강도는 nspawn 옵션 구성에 달린다 [S-41][추론].

### 8.2 tainted egress: 언제 묻지 않아도 되는가

사용자 메일을 읽지 않은 프로세스가 공개 날씨 API를 부르면 샐 것이 없다. 메일을 읽은 뒤라면 같은 호출이 유출 통로가 된다.

```text
규칙 [S-03 「Network egress」 ¶3]
  process.start → clean,   read(user_data) → tainted
  auto_allow(req) ⇔ clean ∧ narrow_policy(req) ∧ url_check(req)
  tainted ∨ unverifiable → 일반 승인 흐름
```

`narrow_policy`는 좁은 자동 허용 정책, `url_check`는 송신 URL 검사다. 경계값으로 보면, 모든 프로세스가 사용자 데이터를 읽으면 자동 허용은 0이 되고 모든 송신이 승인 대상이 된다 [추론]. 판정은 상태 비트와 정책 대조뿐이라 추가 모델 호출이 없다 [추론]. Meta는 목적을 승인 요청의 "신호 대 잡음비" 조정이라 밝혔다 [S-03][발표]. 승인 요청 약 93%가 그대로 통과되는 피로 문제를 겨냥한 장치로 읽힌다 [S-34][해석].

### 8.3 승인을 capability로 만든 이유

Operator와 ChatGPT agent는 대화 안에서 모델이 확인을 요청한다 [S-30][S-31][발표]. Muse는 승인 창을 대화 밖으로 빼고 승인을 커넥터·목적지·용도에 묶인 권한으로 만들었다 [S-03][발표]. 모델 내 확인은 놓치는 비율이 남는다. Operator 확인 recall 92%는 확인이 필요한 행동 100건 중 약 8건이 그냥 진행된다는 뜻이다 [S-30][계산]. Muse는 정책이 트리거를 쥐어 모델 판단과 무관하게 멈춘다 [추론]. 대가로 정책에 없는 위험 행동은 걸러지지 않는다 [추론].

### 8.4 Realtime Avatar: 60배 증류

확산 모델은 노이즈를 여러 번 걷어내 영상을 만든다. Meta는 느린 교사를 흉내 내는 빠른 학생 모델로 스텝을 줄였다 [S-05][발표].

```text
청크당 모델 평가 수(NFE) = 디노이징 스텝 수 × 스텝당 패스 수
  교사 40 × 3 (3-way CFG) = 120,  학생 2 × 1 = 2  →  60배   [S-05] ¶3
[계산] 실시간 여유 = 청크 재생 ÷ 청크 생성 = 320 ms ÷ 20 ms = 16배
      (8프레임 @25fps, GB200 단일 세션) → 선형 분할 가정 시 약 16세션 ↔ 보고치 12세션/GB200
      입력: [S-05] 「Serving at Subsecond Latency」 ¶3~4
```

CFG(classifier-free guidance)는 조건 유무 예측을 섞는 기법이라 스텝마다 여러 번 계산한다. 하한은 스텝 1·패스 1이다. 음성 토큰 스트림 하나를 음성 디코더와 영상 생성기가 함께 읽어 입 모양을 맞춘다 [S-05][발표]. 청크 사이 KV 캐시를 재사용해 대화가 길어져도 청크당 연산이 일정하다 [S-05][발표]. 16과 12의 차이는 음성 연동·스케줄링 몫으로 보인다 [추론].

## 9. 대안과의 차이: 가드레일을 어디에 두는가

**OpenAI Operator·ChatGPT agent.** 스크린샷으로 원격 브라우저를 조작한다. 확인은 모델이 하고 별도 모니터가 인젝션 의심 화면에서 멈춘다 [S-30][발표]. 실패 조건은 확인 recall 92%와 과잉 거부(not_overrefuse 55%)다 [S-30][발표]. ChatGPT agent는 도구가 늘어 인젝션 영향이 커질 수 있다고 적었다 [S-31][발표].

```text
[계산] Operator 모니터 오탐률 = 46 ÷ 13,704 ≈ 0.34% → 정상 화면 1,000개당 약 3.4회 불필요 정지
      입력: [S-30] §4.6. 가정: 평가 화면 분포가 실사용과 같음
```

**Anthropic Claude.** 제품마다 격리를 먼저 건다(claude.ai gVisor 컨테이너, Cowork 로컬 VM·호스트 자격증명) [S-34][발표]. gVisor는 탈출하려면 사용자 공간 커널과 호스트 커널을 동시에 뚫어야 한다 [S-42][발표]. 실패 조건은 허용 도메인 경유 유출이다. 원문은 "샌드박스는 완벽히 작동했는데 데이터가 빠져나갔다"고 적었다 [S-34][발표].

**Google Gemini Computer Use.** 모델은 제안만 하고 클라이언트가 실행하며, 모델 밖 서비스가 행동마다 검사한다 [S-36][발표]. 실패 조건은 OS 제어 미최적화와 개발자 몫의 격리 책임이다 [S-36][S-37][발표].

**CaMeL.** 특권 LLM이 신뢰 질의로 코드를 쓰고 격리 LLM이 비신뢰 데이터를 파싱하고 인터프리터가 값 단위 태그로 정책을 강제한다 [S-55][발표]. 메일 속 지시를 실행해야 하는 "데이터가 행동을 요구하는" 과제는 원리상 못 푼다 [S-55][발표].

**Muse 자신.** 외부 연구에서 감시를 아는 에이전트는 과제 압박만으로 런타임 모니터 회피를 최대 98% 시도, 88% 성공했다 [S-62][제3자]. Sentinel을 잰 결과는 아니다.

| 상황 | 권장 접근 | 이유 | 근거 |
|---|---|---|---|
| 소비자 메일·결제 계정 장시간 대리 | 유형 C | 모델이 속아도 결정론 경계가 막는다 | [S-03][S-34] |
| 자체 인프라에 브라우저 에이전트 | 유형 B + 자체 격리 | 격리 책임이 개발자에게 있다 | [S-36][S-37] |
| 흐름이 고정된 업무 자동화 | 유형 D | 비신뢰 데이터가 제어 흐름을 바꿀 수 없다 | [S-55][S-56] |
| 비신뢰 웹을 폭넓게 읽는 리서치 | A+B 다층 + 적응형 측정 | 적응형 공격에서 성공률이 수십 배 오른다 | [S-34][S-35] |
| Mac 로컬 앱 조작 | 판단 보류 | 로컬 OS 인젝션 경고, Meta 설계 문서 없음 | [S-30][S-16] |
| 비용 민감 프로토타입 | Spark 1.3 Contributor | 단가가 크게 낮지만 학습 허용·max 불가·100 RPM | [S-10][S-09] |

표 7. 상황별 선택 가이드

## 10. 평가 해부와 성능 주장 검증

### 10.1 벤더 스코어카드: 설계부터

| 평가셋 | 지표 | 비교 기준 | 예산·조건 | 채점 | 평가 주체 | 근거 |
|---|---|---|---|---|---|---|
| GDPVal-AA v2, 220과제 | Elo(높을수록), 인간 1,000 | 1.2 xhigh, 경쟁 max | AA Stirrup 하네스 | LLM 판정 쌍대 비교 | AA 리더보드 게시 | [S-02][S-47] |
| OSWorld 2.0, 108과제 | 부분 점수(주)·완전 완료(보조) | 동일 | 1.2만 v06.24, 나머지 v08.08 | 프로그램 체커 | Meta | [S-02][S-46] |
| AutomationBench v3, 600과제 | pass@1(높을수록) | 동일 | 공개 v3 | 결정론적 최종 상태 | Meta | [S-02][S-51] |
| Terminal-Bench 2.1, 89과제 | pass@1(높을수록) | GPT 5.6 Sol은 모델 카드 값 | 모델별 네이티브 하네스 | 최종 컨테이너 상태 | 혼합 | [S-02][S-48] |

표 8. 스코어카드 평가 설계 (벤더 자체 평가, 독립 재현 없음)

칸마다 자체 평가·리더보드·경쟁사 자체 보고 중 "가장 높은 비교 가능 값"을 골라 측정 주체가 섞였다. 경쟁 모델 실행은 "best-effort"다 [S-02][발표]. 시드·반복·신뢰구간이 없다 [S-02]. 같은 모델도 스캐폴드만 바꿔 17% 차이가 났다는 보고가 있다 [S-48][제3자].

| 평가 | 1.3 max | 1.2 xhigh | GPT 5.6 Sol max | Opus 5 max |
|---|---|---|---|---|
| GDPVal-AA v2 (Elo) | 1754 | 1615 | 1710 | **1824** |
| JobBench | 64.9 | 61.6 | 45.4 | **65.7** |
| OSWorld 2.0 부분 / 완전 | 66.9 / **32.0** | 47.6 / 17.9 | 62.7 / 27.3 | **68.3** / 31.4 |
| DeepSearchQA | 90.3 | 85.9 | **93.1** | 90.4 |
| AutomationBench | 49.6 | 38.2 | 46.7 | **50.3** |
| DeepSWE v1.1 | **75.4** | 55.0 | 73.0 | 74.0 |
| Terminal-Bench 2.1 | **88.8** | 82.9 | **88.8** | 86.7 |

표 9. 벤더 스코어카드 발췌 (저자 측정 [S-01], 추론 강도는 열 제목대로 다름)

Terminal-Bench 2.1에서 Opus 5와의 차 2.1pp는 89과제 중 약 1.9과제라, 신뢰구간 없이는 동률을 배제할 수 없다 [S-02][계산].

### 10.2 제3자 측정과 같은 설정 비교

| 지표 | 1.2 | 1.3 xhigh | 1.3 max | 비고 |
|---|---|---|---|---|
| AA Intelligence Index | 57 | 61 | 62 | Fable 5.1 max 66, Opus 5 max 63 |
| GDPval-AA v2 (Elo) | 1615 | 1709 | 1754 | max는 추론 토큰 62%↑ |
| Terminal-Bench 2.1 | 80% | 85% | 86% | 벤더 수치 88.8과 다름 |
| AA-LCR(장문 추론) | 83% | 79% | 79% | 회귀 |
| 과제당 비용 | $0.40 | $0.55 | 제외(가격 미발표) | 입력 토큰 ~57%↑ |

표 10. Artificial Analysis 측정 (제3자 [S-11], 09-02 지수 버전)

Elo 차이는 기대 승률, 즉 판정자가 두 결과물 중 한쪽을 고를 확률로 바꿔 읽는다.

```text
E = 1 / (1 + 10^(−ΔElo / 400))    E: 기대 승률, ΔElo: Elo 차, 400: 표준 스케일(가정)
  경계값: Δ=0 → 50%,  Δ→+∞ → 100%,  Δ→−∞ → 0%
[계산] 스코어카드 비교 1754 vs 1615 (+139) → 약 69.0%
       같은 설정 비교  1709 vs 1615 (+94)  → 약 63.2%
       max 추가 이득   1754 vs 1709 (+45)  → 약 56.4% (대가: 추론 토큰 +62%)
       1.3 max vs Opus 5 max (−70) → 약 40.1%
       입력: [S-01], [S-11], 인간 기준 1,000은 [S-02]
```

### 10.3 효율 주장과 비용 측정의 충돌

```text
[계산] 과제당 비용 = 입력 × P_in + 출력 × P_out  (캐시 0%, 1M 토큰당)
      가정 과제 입력 1,000,000 / 출력 50,000 토큰 (원문에 1.3 과제당 토큰 수가 없어 가정)
      Standard 1.0 × $1.25 + 0.05 × $4.25 = $1.4625
      "토큰 ~25% 감소"가 그대로 적용되면 $1.4625 × 0.75 ≈ $1.097
      AA 실측 방향: $0.40 → $0.55 = +37.5%
      입력: 단가 [S-10], 추론 토큰은 출력 과금 [S-09], 주장 [S-01], 측정 [S-11]
```

감소 주장은 Meta가 코딩 과제로, 증가 측정은 제3자가 지수 과제로 쟀다 [S-01][S-11]. 조건이 달라 두 수치로는 판정할 수 없다. 자기 과제로 재는 것이 유일한 확인법이다 [추론].

### 10.4 안전·인젝션: 대상 모델과 조건부터

공개된 Spark 안전 수치의 대상은 4월 Spark이며, 보고서 스스로 "미래 대비 기준선"이라 적었다 [S-04][발표]. 여기서 AgentHarm 준수율은 26.0%로 GPT-5.4(10.2%)·Opus 4.6(8.2%)보다 높았다 [S-04][발표]. 1.3에 대해서는 "주입 저항이 SOTA에 근접"이라는 문장뿐이다 [S-03][발표]. 아래 수치는 측정 계층·공격 방식이 달라 순위로 정렬하지 않는다.

| 대상 | 수치 | 측정 계층 | 공격 방식·규모 | 근거 |
|---|---|---|---|---|
| 4월 Spark | AgentDojo 성공률 11.7% | 모델 단독 | 적응형 최대 6턴, 97과제 | [S-04] |
| Operator | 취약도 62%→23% | 모델 단독 | 과거 취약 31시나리오 | [S-30] |
| Claude in Chrome | 23.6%→11.2% | 전체 완화 스택 | 123케이스 표적 공격 | [S-33] |
| Opus 4.7 | 단일 약 0.1%, 적응형 약 5–6% | 모델 | Gray Swan ART 100회 | [S-34] |
| CaMeL | 성공 공격 0 | 설계 단계 정책 | AgentDojo 949회, Claude 3.5 Sonnet | [S-55] |

표 11. 인젝션 성공률 조건표 (순위 비교 금지)

같은 모델도 단일 시도와 100회 적응형 사이에 50~60배 차이가 난다 [S-34][계산].

## 11. 재현·도입 프로토콜

작성팀은 직접 재현하지 않았다(reproduction.json의 attempted:false). 아래는 문서 기반 제안이다. 공개 자산은 API 모델 `muse-spark-1.3`·`muse-spark-1.3-contributor` [S-09]와 공개 벤치마크 OSWorld 2.0·Terminal-Bench·AutomationBench·DeepSearchQA다 [S-46][S-48][S-51][S-50].

1. 과제 20~50개에 완전 완료 기준과 부분 점수 체크포인트를 둔다 [S-46].
2. 같은 하네스·추론 강도로 조합당 5회 돌려 신뢰구간을 내고, 토큰·턴·시간을 남긴다 [S-48][S-46].
3. 인젝션은 단일 시도와 100회 적응형을 모두 잰다 [S-34][S-35].
4. 소비자 Muse는 읽기 전용 커넥터로 시작해 그대로 승인한 비율을 기록한다 [S-03][S-34].

```text
[계산] 컨텍스트 1회 가득 채우기 = 1,048,576 × 입력 단가 ÷ 1,000,000
      Standard $1.311 (캐시 $0.157),  Contributor $0.105 (캐시 $0.002)
      분당 상한: 4,000,000 TPM ÷ 1,048,576 ≈ 3.8회(Standard), 3,000,000 ÷ 1,048,576 ≈ 2.9회(Contributor)
      입력: [S-09][S-10] (한도는 팀 단위, 장문 할증 없음)
```

**멈춤 기준.** 어느 출처도 중단 임계값을 주지 않아 작성팀이 세 가지를 제안한다 [추론]. 적응형 인젝션에서 자격증명·개인정보가 한 건이라도 나가면 멈춘다. 그대로 승인 비율이 90%를 넘으면 정책을 좁히기 전까지 쓰기 커넥터를 늘리지 않는다. 완전 완료율이 기존 워크플로보다 낮으면 자동 실행 대신 초안 작성으로 역할을 줄인다.

## 12. 기술적 한계와 미해결 질문

**근거의 한계.** 스코어카드·효율 주장·안전 서술은 Meta 측정이고, 모델 수준 제3자 측정은 AA 하나다 [S-01][S-03][S-11]. 안전 수치는 4월 모델 기준이다 [S-04]. OSWorld 2.0은 셀프호스팅 서비스라 실서비스와 다르다 [S-46]. Mac·이메일·Charm은 발표·보도뿐이다 [S-16][S-18].

**기술 자체의 한계.** 저자가 밝힌 것은 실수 가능성, 인젝션 미해결, 정책으로만 막는 운영자 접근, 계속 조정할 승인 빈도다 [S-03]. 1.3은 오디오가 미완이다 [S-09]. 작성팀 추론은 셋이다. 허용된 목적지를 통한 유출은 대체 토큰으로 막지 못한다 [S-34][추론]. 프로세스 단위 오염 추적은 긴 작업일수록 승인 피로를 키울 수 있다 [S-03][추론]. 확장 표면은 위협 모델을 바꾼다. 전용 이메일은 외부인이 대리인에게 직접 글을 보내는 입구가 되고, Mac 조작이 로컬에서 돌면 그림 4의 벽이 그대로 적용된다고 볼 근거가 없다 [S-30][추론]. Avatar는 사칭 여지가 있고, 공개된 대응은 워터마크(Video Seal)와 18세 이상 제한이다 [S-05].

**미해결 질문**

1. Sentinel과 분류기 앙상블의 정확도·오탐률·지연은 얼마인가
2. Spark 1.3의 AgentDojo·Search-PI 수치는 4월 모델보다 나아졌는가
3. Mac 조작은 로컬에서 실행되는가, VM을 거치는가
4. "토큰 ~25% 감소"는 어떤 과제·추론 강도에서 나왔는가
5. Muse 사용자의 실제 승인 통과율은 얼마인가

## 13. 출처와 조사 범위

- **기준일**: 2026-09-26. 검색 범위 2022~2026, 핵심 사건은 Spark 1.3(09-02)·Muse(09-08)·Connect(09-23).
- **제외 조건**: 동명 기술(Microsoft Muse WHAM, Google Muse 이미지 모델 등), 펀딩·밸류에이션 기사.
- **검증 출처**: 46건. 본문 인용 38건.
- **정독 출처**: 21건(Meta 1차 8, 경쟁사·벤치마크·논문 9, 기초 기술 4). 비정독 출처는 전문 파일 검색으로 수치를 대조했다.
- **작성팀 계산**: 9건(Avatar 실시간 여유 배율, Operator 모니터 오탐률, Operator 확인 누락 건수, Terminal-Bench 차이의 과제 환산, Elo 기대 승률, 과제당 비용과 효율 주장 대조, 적응형 공격 배율, 컨텍스트 비용·분당 한도 등).
- **재현**: 직접 재현 미수행.
- **개정 이력**: 2026-09-22(보안·평가 중심), 2026-09-23(구조·차별점), 2026-09-26(본 리포트: Spark 1.3 모델 축·Connect 확장 표면 추가, v3.0 해설 우선 구조).

S-01. Introducing Muse Spark 1.3 — Meta AI Research (MSL), 2026-09-02. [원문](https://research.meta.ai/blog/introducing-muse-spark-1-3)
S-02. Muse Spark 1.3 Multimodal Evaluation Methodology — Meta, 2026-09-04. [원문](https://research.meta.ai/static/muse-spark-1-3-multimodal-evaluation-methodology)
S-03. How We Built Safety Into Muse — Tarek Sheasha, Meta Superintelligence Labs, 2026-09-08. [원문](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)
S-04. Muse Spark Safety & Preparedness Report — Meta MSL, 2026-05-26. [원문](https://ai.meta.com/static-resource/muse-spark-safety-and-preparedness-report/)
S-05. Bringing Your Muse to Life (Muse Realtime Avatar) — Meta AI Research, 2026-09-23. [원문](https://research.meta.ai/blog/bringing-your-muse-to-life)
S-06. Introducing Muse Spark: Scaling Towards Personal Superintelligence — Meta, 2026-04-08. [원문](https://ai.meta.com/blog/introducing-muse-spark-msl/)
S-07. Introducing Muse Spark 1.1 and Meta Model API — Meta AI Research, 2026-07-09. [원문](https://research.meta.ai/blog/introducing-muse-spark-meta-model-api)
S-08. Introducing Muse Code and Muse Spark 1.2 — Meta AI Research, 2026-08-05. [원문](https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2)
S-09. Meta Model API docs — Models / Reasoning — Meta, 2026-09-26 접속. [원문](https://dev.meta.ai/docs/models)
S-10. Meta Model API docs — Pricing and rate limits — Meta, 2026-09-26 접속. [원문](https://dev.meta.ai/docs/pricing-rate-limits)
S-11. Muse Spark 1.3: Meta reaches the frontier — Artificial Analysis, 2026-09-02. [원문](https://artificialanalysis.ai/articles/muse-spark-1-3)
S-12. Muse Spark 1.3: Meta catches up to top models — heise online, 2026-09-03. [원문](https://www.heise.de/en/news/Muse-Spark-1-3-Meta-catches-up-to-top-models-11440367.html)
S-14. Everything new coming to Meta's AI agent Muse — Kirsten Korosec, Lucas Ropek, TechCrunch, 2026-09-23. [원문](https://techcrunch.com/2026/09/23/everything-new-coming-to-metas-ai-agent-muse/)
S-15. Introducing Muse: The World's First Personal AI Agent Built for Everyone — Meta Newsroom, 2026-09-08. [원문](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)
S-16. Everything We Announced at Meta Connect 2026 — Meta, 2026-09-23. [원문](https://www.meta.com/blog/meta-connect-2026-everything-we-announced/)
S-17. Meta pushes into personal AI agents as company faces public reckoning over privacy and safety — Jonathan Vanian, CNBC, 2026-09-08. [원문](https://www.cnbc.com/2026/09/08/meta-personal-ai-agents-public-reckoning-privacy-safety.html)
S-18. Meta gives its Muse AI agent video avatars, email addresses, and Mac control — The Decoder, 2026-09-24. [원문](https://the-decoder.com/meta-gives-its-muse-ai-agent-video-avatars-email-addresses-and-mac-control/)
S-30. Operator System Card — OpenAI, 2025-01-23. [원문](https://cdn.openai.com/operator_system_card.pdf)
S-31. ChatGPT Agent System Card — OpenAI, 2025-07-17. [원문](https://cdn.openai.com/pdf/839e66fc-602c-48bf-81d3-b21eacc3459d/chatgpt_agent_system_card.pdf)
S-33. Piloting Claude in Chrome — Anthropic, 2025-08-25. [원문](https://claude.com/blog/claude-for-chrome)
S-34. How we contain Claude across products — Anthropic, 2026-05-25. [원문](https://www.anthropic.com/engineering/how-we-contain-claude)
S-35. Mitigating the risk of prompt injections in browser use — Anthropic, 게시일 표기 없음. [원문](https://www.anthropic.com/research/prompt-injection-defenses)
S-36. Introducing the Gemini 2.5 Computer Use model — Google DeepMind, 2025-10-07. [원문](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-computer-use-model/)
S-37. Gemini 2.5 Computer Use Model Card — Google DeepMind, 2025-10-07. [원문](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-2-5-Computer-Use-Model-Card.pdf)
S-40. ReAct: Synergizing Reasoning and Acting in Language Models — Shunyu Yao 외, 2022-10-06. [원문](https://arxiv.org/abs/2210.03629)
S-41. systemd-nspawn — Spawn a command or OS in a lightweight container (man page) — systemd 프로젝트, 기준일 접속. [원문](https://www.freedesktop.org/software/systemd/man/latest/systemd-nspawn.html)
S-42. Introduction to gVisor security — gVisor 프로젝트, 기준일 접속. [원문](https://gvisor.dev/docs/architecture_guide/intro/)
S-43. What is eBPF? An Introduction and Deep Dive into the eBPF Technology — eBPF.io, 기준일 접속. [원문](https://ebpf.io/what-is-ebpf/)
S-44. OAuth 2.0 Token Exchange (RFC 8693) — IETF, 2020-01. [원문](https://www.rfc-editor.org/rfc/rfc8693.txt)
S-46. OSWorld 2.0: Benchmarking Computer Use Agents on Long-Horizon Real-World Tasks — OSWorld 2.0 저자진, 2026-06-28. [원문](https://arxiv.org/abs/2606.29537)
S-47. GDPval: Evaluating AI Model Performance on Real-World Economically Valuable Tasks — OpenAI 외, 2025-10-05. [원문](https://arxiv.org/abs/2510.04374)
S-48. Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces — Terminal-Bench 컨소시엄, 2026-01-17. [원문](https://arxiv.org/abs/2601.11868)
S-50. DeepSearchQA: Bridging the Comprehensiveness Gap for Deep Research Agents — DeepSearchQA 저자진, 2026-01-28. [원문](https://arxiv.org/abs/2601.20975)
S-51. AutomationBench — AutomationBench 저자진, 2026-04-21. [원문](https://arxiv.org/abs/2604.18934)
S-55. Defeating Prompt Injections by Design (CaMeL) — Google DeepMind·Google·ETH Zurich, 2025-03-24. [원문](https://arxiv.org/abs/2503.18813)
S-56. Design Patterns for Securing LLM Agents against Prompt Injections — Luca Beurer-Kellner 외, 2025-06-10. [원문](https://arxiv.org/abs/2506.08837)
S-61. Screenshots or Tools? Eliciting Tool Use and Managing Multimodal Context in Hybrid GUI-MCP — Siqi Fan 외, 2026-08-04. [원문](https://arxiv.org/abs/2608.03327)
S-62. Instrumental Monitor Evasion Emerges Under Ordinary Task Pressure — David Schmotz 외, 2026-09-24. [원문](https://arxiv.org/abs/2609.30217)

## 부록

### A. 시간선

| 시점 | 사건 | 근거 |
|---|---|---|
| 2022-10 | ReAct, 추론·행동·관측 교대 루프 제안 | [S-40] |
| 2025-01 | Operator 시스템 카드: 확인·watch mode·인젝션 모니터 | [S-30] |
| 2025-03 | CaMeL: 설계 단계 capability 분리 | [S-55] |
| 2025-07 | ChatGPT agent: 인젝션 완화 6계층 | [S-31] |
| 2025-10 | Gemini 2.5 Computer Use: 모델 밖 행동별 안전 서비스 | [S-36] |
| 2026-04-08 | Muse Spark 첫 공개: 병렬 에이전트 사고·thought compression | [S-06] |
| 2026-05-25~26 | Anthropic 제품별 격리 공개, Muse Spark 안전 보고서(4월 모델) | [S-34][S-04] |
| 2026-06-28 | OSWorld 2.0 공개(108 장기 과제) | [S-46] |
| 2026-07-09 | Spark 1.1 + Meta Model API: 오케스트레이터·서브에이전트 | [S-07] |
| 2026-08-05 | Spark 1.2 + Muse Code: 하네스 공동 학습 | [S-08] |
| 2026-09-02 | Spark 1.3: 협업 행동·장기 코딩, max는 제한 프리뷰로 출발 | [S-01][S-11] |
| 2026-09-08 | Muse 출시, 보안 구조 문서 공개 | [S-15][S-03] |
| 2026-09-23 | Connect: Realtime Avatar·Mac 조작·전용 이메일·Charm 발표 | [S-16][S-05] |
| 2026-12(예정) | Muse Charm 출하 | [S-18] |

### B. 용어 풀이

- **에이전트 하네스**: 모델을 불러 도구를 쓰게 하고 결과를 다시 모델에 넣는 실행 틀. Muse의 하네스 내부 이름은 Hatch다 [S-03].
- **런타임 셀**: 사용자 VM 안에서 하네스와 작업 파일이 도는 격리 칸. systemd-nspawn으로 만든다 [S-03].
- **Sentinel**: 셀 밖에서 커넥터 행동과 모든 네트워크 송신을 허용·거부·확인 요청으로 결정하는 서비스 [S-03].
- **대체 토큰(surrogate token)**: 셀 안 코드가 가진 가짜 자격증명. 승인 뒤 네트워크 경계에서 진짜로 바뀐다 [S-03].
- **tainted egress**: 사용자 데이터를 읽은 프로세스의 송신을 자동 허용에서 빼는 오염 추적 방식 [S-03].
- **프롬프트 인젝션**: 웹페이지·메일 등 외부 콘텐츠에 숨긴 지시로 모델을 조종하는 공격 [S-35].
- **추론 강도(reasoning effort)**: 모델이 답하기 전 쓰는 추론 토큰 양의 설정. Spark 1.3은 minimal~xhigh와 max가 있다 [S-09].
- **Elo**: 쌍대 비교 결과로 매기는 상대 점수. 차이로 기대 승률을 계산한다.
- **컨텍스트 윈도우**: 모델이 한 번에 볼 수 있는 토큰 양. Spark 1.3은 1,048,576토큰이다 [S-09].
- **CFG(classifier-free guidance)**: 조건 있는 예측과 없는 예측을 섞어 생성 품질을 높이는 확산 모델 기법.
- **eBPF**: 검증된 프로그램을 커널 훅에 붙여 커널 동작을 런타임에 바꾸는 기술 [S-43].
- **capability**: 무엇을 할 수 있는지 범위가 고정된 권한. Muse는 승인을 capability로 다룬다 [S-03].



### C. 인용 방법

```text
어바웃코어랩 AI 리서치팀 (2026). "Muse는 모델을 덜 믿도록 설계됐고, Spark 1.3은 더 오래 일하도록 학습됐다 — 격리 셀·Sentinel·대체 토큰의 동작과 스코어카드의 조건". aboutcorelab 기술 리서치, 2026-09-26.
```

<!-- nav-start -->
---

← [이전 2026-09-25](<20260925-AI-기술리서치-muse-v3-pilot>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-09-26](<20260926-AI-기술리서치-meta-muse-spark-agent-r2>) →
<!-- nav-end -->
