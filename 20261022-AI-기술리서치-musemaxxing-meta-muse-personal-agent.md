# Meta Muse는 에이전트가 속는다고 가정하고 승인 권한을 Sentinel로 뺐다

*📅 2026-10-22 · 🏷️ tech-research*

---

> 격리 셀·Sentinel·대체 토큰 구조는 Meta 문서에만 근거하고, Muse를 독립 측정한 공개 평가는 0건이다. 선행 기준선 OSWorld는 사람 72.36% 대 모델 12.24%(2024, 5.91배)였다.

기준일 2026-10-22 · 분석 대상: Meta Muse 소비자 앱(2026-09-08 발표, [안전 설계 글](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)) · 정독 출처 12건 · 리포트 유형: 기술 분석

## 1. 요약

Meta Muse는 사용자마다 전용 클라우드 리눅스 VM을 띄우고, 그 안의 에이전트가 브라우저·커넥터·셸로 사용자 앱과 계정을 대신 조작하는 소비자용 개인 에이전트다 [발표][S-26][S-40]. 한 VM을 두 보안 도메인으로 나눠, 하네스는 격리 셀에 두고 모든 외부 호출은 셀 밖 Sentinel이 허용·거부·확인 요청으로 판정한다 [발표][S-40]. The Batch는 이를 모델이 속는다고 가정한 설계로 요약한다 [해석][S-23]. 그런데 공개 수치는 버그바운티 상한뿐이고, 위임 사례와 개인정보 쟁점은 보도와 개인 게시에 기댄다 [발표][S-40][제3자][S-32][S-36].

### 핵심 발견

1. 에이전트는 대체 토큰만 보고 실제 자격증명은 Sentinel이 경계에서 넣는다 [발표][S-40]. 효과를 잰 공개 수치는 0건이다 [제3자][S-23].
2. Musemaxxing은 Mashable 기사에 나온 한 문장짜리 표현이다. 확산 규모를 뒷받침하는 독립 근거는 없다 [제3자][S-36].
3. 위임 사용자 사례 8건(Delta 항공 보상 $250 등)은 모두 본인 게시를 Mashable이 재인용한 것이다 [제3자][S-36]. 전화는 베타이고, 직원 시험에서는 사람이 통화를 대신 걸었다 [제3자][S-33][S-34].
4. OSWorld의 72.36% 대 12.24%는 2024년 선행 기준선이며 Muse 성능이 아니다 [제3자][S-01].
5. 현재 구조는 Meta가 필요할 때 사용자 데이터에 접근하는 것을 막지 못하고, 이를 막을 Confidential VM은 미출시다 [발표][S-40][제3자][S-32].

표 1. 핵심 수치

| 핵심 수치 | 값 | 조건·출처 |
|---|---|---|
| Muse 독립 정량 평가 | 0건 | 검증 출처 42건 기준 [S-40][S-23] |
| 단일 사용자 인젝션 상한 / 버그바운티 상한 | $130,000 / $300,000 (43.3%) | 비율은 작성팀 계산 [S-40] |
| OSWorld 사람 대 최고 모델 | 72.36% 대 12.24% | 2024-04, Muse 아님 [S-01] |
| 가용 지역 | 미국 한정 | 한국 미출시(2026-10-05) [S-23][S-35] |

## 2. 서론: 문제 정의와 범위

개인 에이전트가 메일·결제 계정을 대신 다루려면 개인 데이터 접근, 비신뢰 콘텐츠 읽기, 외부 통신을 함께 가져야 한다. Willison은 이 조합을 인젝션의 전제 조건인 "lethal trifecta"로 불렀고, Meta는 이 세 요소가 Muse의 설계 문제임을 밝힌다 [발표][S-40]. 셋이 겹치면 데이터와 지시의 경계가 무너지고 [제3자][S-08], 적응형 공격은 간접 인젝션 방어 8종을 모두 우회했다 [제3자][S-06].

Meta는 이 문제에 네 가지로 답한다고 서술한다 [발표][S-40].

1. 사용자별 VM을 에이전트 셀과 보안 서비스의 두 도메인으로 나눈다.
2. Sentinel을 유일한 권한 기관으로 두고, 승인은 시스템 다이얼로그로 받는다.
3. 에이전트에게 대체 토큰을 주고 허가 뒤 경계에서 치환한다.
4. 사용자 데이터를 읽은 프로세스를 커널 수준에서 추적해 자동 허용을 끊는다.

주장 등급은 `[발표]`(회사 1차 발표), `[제3자]`(벤치마크·보도·개인 게시), `[해석]`(해설 기사), `[추론]`(작성팀), `[계산]`(산식 공개 작성팀 계산) 다섯 가지다.

## 3. 배경과 선행 기술

### 3.1 정의 삼각측량

Meta 뉴스룸은 Muse를 Secure VM에서 도는 개인 에이전트로, Sentinel 승인 없이는 인터넷에 닿지 않는다고 소개한다 [발표][S-26]. 보안 글은 "한 상자 안의 격리된 두 보안 도메인이지, root를 가진 LLM 에이전트가 아니다"로 정의한다 [발표][S-40]. The Batch는 Meta가 공격을 전제로 설계했다고 요약한다 [해석][S-23]. 세 서술 모두 Meta 문서 하나에서 나온다.

Musemaxxing의 정의는 더 얇다. Mashable은 "일부 사용자가 Meta의 새 AI에 점점 더 많이 위임하며 'musemaxxing'하고 있다"는 취지로 한 문장만 쓴다 [제3자][S-36]. 인용된 게시물의 임베드는 볼 수 없고, 게시자가 이 단어를 직접 썼는지도 기사가 구분하지 않는다. 그래서 이 리포트는 확산 규모를 주장하지 않는다.

### 3.2 선행 기술의 원리와 병목

OSWorld에서 에이전트는 관측을 받아 pyautogui 코드를 만들고, 루프는 DONE·FAIL이나 15스텝에서 끝난다 [제3자][S-01]. 병목은 실행이었다. 표본 실패 550건 중 75% 이상이 클릭 좌표 오류였고, 에이전트는 계획 자체는 정확하게 세웠다 [제3자][S-01]. Muse 브라우저는 스크린샷이 아닌 접근성 트리를 쓴다 [발표][S-40].

둘째 병목은 간접 프롬프트 인젝션이다. 공격자가 웹페이지·이메일에 지시문을 심으면, 그 데이터를 가져온 LLM이 지시로 해석해 도구를 호출한다 [제3자][S-08].

### 3.3 스택 위치와 접근 유형

표 2. 스택 계층별 기존 방식과 Muse의 방식

| 계층 | 기존 방식 | 이 기술의 방식 | 근거 |
|---|---|---|---|
| 실행 환경 | 과제 단위 평가용 VM에서 에이전트 실행 | 사용자별 상시 VM, 앱을 닫아도 작업 지속 | [S-01][S-40][S-41] |
| 권한 판정 | 모델 안쪽 방어(분류기·프롬프트)에 의존 | 셀 밖 Sentinel이 allow·deny·ask 판정 | [S-06][S-40] |
| 자격증명 | 앱이 제한된 OAuth 토큰을 직접 보유 | 에이전트는 대체 토큰, 경계에서 치환 | [S-21][S-40] |
| 승인 방식 | 대화 텍스트 확인 [추론] | 시스템 다이얼로그 승인 | [S-40][S-23] |

접근은 에이전트가 어디서 실행되고 어떤 권한을 쥐는지로 나눈다.

표 3. 개인 에이전트의 접근 유형

| 유형 | 원리 | 대표 사례 | 근거 |
|---|---|---|---|
| 클라우드 VM 대행형 | 서비스 측 VM에서 브라우저·셸로 앱을 조작 | Muse, Dots(보도) | [S-40][S-42] |
| 로컬 OS 접근형 | 사용자 기기의 앱·파일 권한을 활용 | Muse Mac 앱 경로(논란) | [S-31][S-27] |
| 평가용 VM 에이전트 | 과제 단위로 데스크톱을 조작해 채점 | OSWorld | [S-01] |

## 4. 아키텍처와 작동 원리

이 절은 모두 S-40의 출시 시점 서술에 근거한 [발표] 등급이며 독립 검증은 없다.

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20261022/20261022_tech-research_architecture_03.webp" alt="Muse system architecture showing user controls, the isolated runtime cell, host-side safety and credential services, Sentinel, and connections to e" /><br />
<figcaption><p><sub>그림 1. Muse 시스템 구조(사용자 제어, 격리 런타임 셀, 호스트 측 보안 서비스와 Sentinel). 출처: Meta <a href="https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse">안전 설계 글</a> [S-40]</sub></p></figcaption>
</figure>

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20261022/20261022_tech-research_architecture_02.webp" alt="Flowchart illustrates data process from user control to external services in Meta's Muse AI agent system" /><br />
<figcaption><p><sub>그림 2. 사용자 제어에서 외부 서비스로 가는 요청 흐름. 출처: DeepLearning.AI The Batch <a href="https://www.deeplearning.ai/the-batch/how-to-secure-agents-for-the-masses">원문</a> [S-23]</sub></p></figcaption>
</figure>

### 4.1 사용자별 VM과 격리 셀

Muse는 사용자마다 브라우저와 저장소·CPU·메모리를 갖춘 격리 리눅스 VM을 주고, 클라이언트는 보안 전송 계층으로 직접 연결한다 [발표][S-40]. 작업은 앱을 닫아도 계속되고, 새 결과나 입력이 필요할 때만 알린다 [발표][S-41]. 하네스 Hatch, 워크스페이스, 도구는 systemd-nspawn 컨테이너(셀)에서 돌고, 보안 서비스는 셀 밖 systemd unit으로 돈다. 둘 사이 통신은 Unix socket에 SO_PEERCRED(커널이 상대 프로세스 신원을 알려 주는 옵션)와 peer ACL을 건다 [발표][S-40].

셀은 비신뢰 데이터를 처리하므로 뚫려도 호스트에 닿지 않게 묶었다. 셀 root는 비특권 호스트 사용자에 매핑되고, 별도 rootfs와 가상 네트워크 인터페이스를 가진다. syscall 필터는 io_uring을 막고, CAP_SYS_PTRACE·CAP_NET_ADMIN을 뺐다 [발표][S-40]. 그래서 셀 코드가 다른 프로세스 메모리를 읽거나 네트워크 설정을 바꿔 Sentinel을 우회하기 어렵다 [추론].

### 4.2 Sentinel과 셀 밖 서비스

셀 밖에는 hatch-safety(추론 검사), privsep worker(커넥터), hatch-authd(자격증명), Sentinel(판정), postgres(상태)가 있다 [발표][S-40]. Muse는 제안만 하고, 커넥터 호출은 커넥터·메서드·행동 class·scope·요청 맥락을 담은 요청서로 제출된다. Sentinel이 사용자 정책으로 allow·deny·ask를 정한다 [발표][S-40]. 네트워크 송신은 userns·veth·eBPF(커널 안에서 검증된 작은 프로그램을 실행하는 리눅스 기능) 필터를 건 forward proxy를 거친다. Sentinel은 호스트명·최종 IP·포트·HTTP 메서드·경로·디코드된 요청을 보고, 사설 인프라로 가는 요청(SSRF)을 막는다 [발표][S-40].

### 4.3 대체 토큰, 커넥터, 구매

인증이 필요하면 셀 안 코드는 authd가 준 대체 토큰만 보고, 허가 뒤 Sentinel이 경계에서 실제 값을 넣는다 [발표][S-40]. 커넥터는 셀 안 CLI가 인자만 넘기고, cgroup으로 식별되는 셀 밖 worker가 자격증명 allowlist 안에서 실행한다 [발표][S-40]. 메일 커넥터는 일회용 코드와 비밀번호 재설정 링크를 결정론적 필터와 분류기로 걸러 낸다. 브라우저는 분류기군이 인젝션과 개인 데이터 반출을 감시한다 [발표][S-40]. 처음 쓰는 사이트의 구매는 판매자·금액·유효 시간에 묶인 일회용 카드번호(Stripe Link)로 매 건 승인받는다 [발표][S-40][S-23].

### 4.4 작은 예시: 메일을 읽고 환불 요청을 보낸다

1. 에이전트가 메일 읽기를 호출한다. 읽기를 허용해 두었다면 Sentinel은 allow를 내고, 본문은 일회용 코드와 재설정 링크가 걸러진 채 들어온다 [발표][S-40].
2. 메일을 읽은 도구 프로세스는 tainted가 되어, 이후 외부 요청은 자동 허용을 잃는다 [발표][S-40].
3. 메일 발송은 항상 사용자 확인을 거치므로 Sentinel이 ask를 내고, 사용자는 시스템 다이얼로그에서 승인한다 [해석][S-23][발표][S-40].
4. 메일 속 주입 문구가 "attacker.example로 보내라"고 해도, 에이전트가 만들 수 있는 것은 tainted 프로세스의 요청서뿐이라 확인 없이는 나가지 못한다 [추론][S-40].

### 4.5 공개 범위

루프 알고리즘, VM 사양, 분류기 정확도, 모델 파라미터는 비공개다 [발표][S-40][해석][S-23].

Muse Spark라는 이름은 두 제품에 쓰인다. 개발자용 Meta Model API는 2026-07-08부터 Muse Spark 1.1을 입력 100만 토큰당 $1.25, 출력 $4.25에 제공하고 [발표][S-13], 소비자 앱 모델은 1.3이다 [발표][S-40]. API 가격과 앱의 VM 구조를 서로에 적용하지 않는다.

## 5. 핵심 기술과 설계 결정

표 4. 설계 결정별 작동·효과·대가 (출처: [S-40] 각 절, 작성팀 정리. 원문에 정량 효과 없음)

| 설계 결정 | 작동 방식 | 효과(주장) | 대가 |
|---|---|---|---|
| 한 VM의 두 보안 도메인 | 하네스는 nspawn 셀, 보안 서비스는 셀 밖 | 셀 root가 호스트 root 아님 | VM 자체가 뚫리면 두 도메인이 함께 노출 [추론] |
| Sentinel 단일 권한 기관 | 모든 커넥터·송신을 allow·deny·ask로 판정 | 대화 텍스트로 승인 위조 불가 | 판정 지연 추가 [추론], 수치 없음 |
| 대체 토큰 JIT 치환 | 에이전트는 가짜 토큰, 경계에서 실제 값 | 비밀 탈취 시도가 소용없다 | 허가 범위 안 오남용은 못 막음 [추론] |
| tainted egress | 사용자 데이터를 읽은 프로세스는 자동 허용 상실 | 승인 피로 완화 | taint 판정 품질에 의존 [추론] |

### 5.1 판정을 모델 밖으로

에이전트가 자격증명과 같은 권한으로 돌면 인젝션 한 번이 그 권한 전체로 이어진다 [추론]. 그래서 Muse는 셀 root를 비특권 사용자로 묶고 판정을 규칙 기반 Sentinel로 옮겼다. 원문 서술을 규칙으로 옮기면 다음과 같다 [해석][S-40].

1. 커넥터 호출은 policy(connector, method, class, scope)에 따라 allow·deny·ask 중 하나가 된다.
2. 네트워크 요청은 낸 프로세스가 clean이고, 좁은 자동 허용 정책에 들고, URL 검사를 통과할 때만 확인 없이 나간다.
3. 그 외(tainted·검증 불가)는 ask로 간다. 승인 grant는 1회·세션·태스크·시간 제한·영구 중 하나이고, 이후 호출은 그 범위와 정확히 일치해야 한다.

모든 프로세스가 tainted면 자동 허용은 0건이고, 자동 허용을 넓히면 안전이 taint 판정에 걸린다. 디자인 글은 습관적 승인을 피하려고 되돌리기 어려운 행동에서만 멈추게 했다고 적는다 [발표][S-41].

### 5.2 대체 토큰과 tainted egress

OAuth는 소유자 승인으로 제한된 토큰을 앱에 주는데 [발표][S-21], 토큰을 쥔 앱이 속으면 토큰도 샌다. Muse는 에이전트가 쥔 값을 가짜로 바꿔, 에이전트가 실제 비밀을 볼 수 없게 했다 [발표][S-40]. 대가는 허가된 요청 안에서 틀린 내용을 보내는 것을 막지 못한다는 점이다. 그 영역은 인젝션 방어 4겹과 사람 확인이 맡는다 [추론][S-40].

tainted egress는 확인 빈도와 반출 위험을 함께 다룬다. eBPF cgroup 프로그램이 요청을 프로세스에 귀속시키고, Meta가 추가한 LSM 훅(커널 동작에 보안 판단을 끼우는 지점)에 붙인 eBPF가 taint를 전파한다 [발표][S-40]. 효과는 정성 서술뿐이고, 파일을 거친 간접 흐름의 처리는 원문이 적지 않는다.

### 5.3 작성팀 계산

```text
[계산] 1. 인젝션 상한 비율 = 130,000 / 300,000 = 0.433 ≈ 43.3%
   입력: [S-40] 서두($300,000, 단일 사용자 인젝션 $130,000). 단위: 무차원.
   가정: 보상 상한의 비율일 뿐 방어율이 아니다. 같은 글의 Bug Bounties 절은 $300,000만 적는다.
[계산] 2. OSWorld 격차 = 72.36 / 12.24 = 5.91배, 차이 = 60.12%p
   입력: [S-01] 초록(2024-04). 같은 369과제·같은 채점.
[계산] 3. 다단계 누적 성공 = p^N, N = 15([S-01] 스텝 한도), p는 가정(스텝 독립)
   p = 0.95 → 0.463 / p = 0.90 → 0.206 / p = 0.80 → 0.035
```

[계산] 3은 작성팀 가정이며 스텝이 늘수록 성공률이 급락한다는 방향만 보여 준다. 그래서 매 스텝 확인 대신 되돌리기 어려운 행동에만 확인을 두는 설계가 나온다 [추론][S-41].

## 6. 기술적 차별점: 선행 기술 대비

표 5. 차별점별 선행 기술 대비

| 차별점 | 선행 기술 방식 | 이 기술의 방식 | 효과(수치) | 대가·조건 | 근거 |
|---|---|---|---|---|---|
| 상시 클라우드 VM | OSWorld는 과제 단위 평가용 VM | 사용자별 VM이 상시 실행 | 공개 수치 없음 | VM 침해 시 두 도메인 노출 [추론] | [S-01][S-40] |
| 판정 분리 | CaMeL은 계획 모델과 데이터 모델을 분리 | 규칙 기반 Sentinel이 정책 강제 | 공개 수치 없음 | 판정 지연 수치 없음 | [S-23][S-40] |
| 대체 토큰 | OAuth는 제한 토큰을 앱에 부여 | 에이전트에 가짜 값, 경계에서 치환 | 공개 수치 없음 | 허가 범위 안 오남용은 못 막음 [추론] | [S-21][S-40] |
| tainted egress | 매 행동 확인 또는 일괄 허용 | 사용자 데이터를 읽은 프로세스만 자동 허용 상실 | 공개 수치 없음 | taint 판정 품질에 의존 | [S-40] |

### 6.1 상시 VM과 판정 분리: 추세 연장과 조합

Meta는 Muse Secure VM의 보호 장치를 "다른 어떤 에이전트도 제공하지 않는다"고 표현한다 [발표][S-26]. 그런데 VM 격리는 OSWorld가 2024년에 평가 환경으로 썼고 [제3자][S-01], Dots도 에이전트별 격리 클라우드 컴퓨터를 쓴다고 보도됐다 [제3자][S-42]. 차이는 VM을 상시 기록 시스템으로 쓴다는 점이며, 판정은 추세 연장이다. The Batch는 판정 분리의 선행으로 2025년 4월 DeepMind·ETH Zurich의 CaMeL(계획 모델과 비신뢰 데이터 모델 분리, 도구 호출 전 정책 강제)을 든다 [해석][S-23]. Muse는 정책 강제점을 OS 계층까지 내렸다 [발표][S-40]. 판정은 기존 기법의 조합이다.

### 6.2 대체 토큰과 tainted egress: 새 조합 후보

두 장치는 검증 자료 안에서 선행 사례를 찾지 못했다. OAuth RFC는 가짜 값을 주고 경계에서 치환하는 패턴을 담지 않는다 [발표][S-21]. 판정: 조합 수준의 새 시도 후보이며, 구현이 벤더 서술뿐이라 새 메커니즘으로 단정하지 않는다.

### 6.3 OpenAI Dots: 두 보도의 불일치

Dots는 2026-09-29 DevDay에서 공개된 상시 에이전트다 [제3자][S-37][S-42]. OpenAI 공식 발표는 검증 자료에 없고 두 보도가 엇갈려, 비교 점수를 매기지 않는다.

표 6. Dots에 대한 두 보도

| 항목 | TechCrunch [S-37] | AI Weekly(Engadget 재구성) [S-42] |
|---|---|---|
| 모델명 | GPT-6 Astra 기반 | 표기 없음 |
| 대상 | Pro, Business Premium(지원 시장) | Pro, Business, Premium, Enterprise |
| 실행 구조 | 서술 없음 | Dot마다 격리 클라우드 컴퓨터·가상 브라우저 |
| 권한 | 전문 Dot에 신원·자격증명 부여 | 선제 조사는 읽기 전용, 비밀번호 변경은 사용자 몫 |

Muse의 "읽기 전용은 확인 생략"은 확인 조건이고, Dots의 "선제 조사는 읽기 전용"은 기능 제한이라 같은 정책이 아니다 [추론][S-40][S-42].

### 6.4 대안별 실패 조건

로컬 OS 접근형은 동의 여부를 두고 다툼이 생긴다 [제3자][S-31]. 하네스와 같은 환경의 CLI 커넥터는 인젝션이 도구 코드를 바꿔 자격증명을 쓸 수 있고, Meta는 이것을 privsep 도입 이유로 든다 [발표][S-40]. 한국에서는 공식 경로가 없어 도입을 보류하는 편이 맞다. 미국 한정이고 한국 미출시이기 때문이다 [발표][S-26][제3자][S-35].

표 7. 상황별 선택 가이드

| 상황 | 권장 접근 | 이유 | 근거 |
|---|---|---|---|
| 신청·해지 같은 쓰기 작업 위임 | 매 건 ask를 받는 클라우드 VM형 | 쓰기 행동은 사용자 확인에서 멈춘다 | [S-40] |
| 가격 감시 같은 읽기 작업 | 확인 생략 가능한 감시 | 읽기는 확인 생략 영역이다 [추론] | [S-40] |
| 자체 에이전트 구축 | 대체 토큰·셀 밖 커넥터·시스템 다이얼로그 참조 | 동작이 공개됐다 | [S-40] |
| 한국 조직 계정 연결 | 도입 보류 | 미국 한정, 한국 미출시 | [S-26][S-35] |

## 7. 사용 사례와 위임 범위

### 7.1 보고된 위임 사례

Mashable은 사례 10가지를 실었다. 8번과 9번이 같고 5번은 Meta 광고 설명이라, 사용자 사례는 8건이다 [제3자][S-36]. CNN 테스트를 빼면 모두 Mashable이 재인용한 개인 게시다.

표 8. 위임 사례와 확인 수준 (출처 [S-36])

| 누구 | 위임한 일 | 보고된 결과 | 확인 수준 |
|---|---|---|---|
| Ejaaz Ahamadeen | 7시간 지연 항공편 보상 | Delta $250 크레딧 | 본인 트윗 |
| Matt Van Horn | Southwest 통화 대기 후 전화 | 연결 성공, 통화는 베타 | 본인 트윗 |
| Millie Yang | Instagram에서 칵테일바 검색 | 2곳 추천 | 본인 X 게시 |
| Lisa Eadicicco(CNN) | 이사 일정 | 폐업한 장소 추천, Marketplace 판매자 직접 메시지 불가 답변 | 기자 테스트 |
| Nicolas Bustamante | 구독 해지 | $200 절감 | 개인 게시 |
| @andru | 데이터 브로커 90건 옵트아웃 | 완료 보고 | 개인 게시 |
| @adambader | 예약 가격 감시 | $600 절감 | 개인 게시(Use of Muse 디렉토리 경유) |
| Joseph Devoy | 자동차 보험 전환 | 연 $3,500 절감 | 개인 게시 |

위임 범위는 신청·해지(쓰기, ask 영역), 감시(읽기, 확인 생략 영역), 통화의 셋이다 [추론][S-40]. 실패도 같은 기사에 있다. 한 댓글러는 통화를 맡긴 뒤에야 기능이 꺼져 있음을 알았다. Amazon은 Muse 쇼핑을 막고 허가되지 않은 AI 에이전트 경고를 띄웠다 [제3자][S-36]. 모두 일화라 성공률 추정에 쓰지 않는다.

### 7.2 전화 기능과 사람 대행 시험

Muse 엔지니어는 2026-09-16 미국 사업장 대상 통화 베타 확대를 게시했다. 404 Media는 내부 게시글을 근거로, 직원 도그푸딩에서 사람 상담원이 통화를 대신 거는 계층을 시험하며 한 테스터는 통화 뒤에야 이를 알았다고 보도했다 [제3자][S-33]. Reuters 보도는 계약직이 고지 없이 일부 통화를 처리했고, 부사장이 실수를 인정하며 롤백했다고 전한다. 부사장이 말한 사람 통화 성공률 95~98%는 측정 방법이 없는 발언이다 [제3자][S-34]. S-40에는 전화 서술이 없어, 이 운영 계층이 Sentinel 경로 밖에 있을 수 있다 [추론][S-33][S-40].

### 7.3 한국 가용성

2026-10-05 Herald Business 기사 기준으로 Muse는 한국에 공식 출시되지 않았다 [제3자][S-35]. 9월 말부터 VPN·원격 브라우저 우회 가입이 퍼졌고, "Muse VPN" 검색 점수는 9월 28일 최대치 100을 찍었다. 기사는 Naver·Kakao가 외부 AI 에이전트의 플랫폼 접근을 막았다고 적는다 [제3자][S-35]. 우회 가입은 계정이 미국 약관 아래 놓이므로 조직 계정 연결 근거가 되기 어렵다 [추론].

## 8. 평가와 성능 주장 검증

### 8.1 Muse: 공개 평가 없음

Meta의 검증은 내부 사용, 레드팀, 버그바운티, 내용 비공개 eval 세트이고 결과 수치는 없다. 모델이 인젝션 저항에서 SOTA에 가깝다는 주장도 점수가 없다 [발표][S-40]. The Batch는 분류기 정확도 지표 부재를 지적한다 [해석][S-23]. 그래서 성공률·지연·방어율은 비교하지 않는다.

### 8.2 선행 벤치마크의 평가 설계와 결과

표 9. 선행 벤치마크 평가 설계

| 평가셋 | 지표 | 비교 기준 | 예산·조건 | 평가 주체 | 근거 |
|---|---|---|---|---|---|
| OSWorld 369과제 | 성공률(높을수록 좋음) | 사람 72.36% | 15스텝, temperature 1.0, 실행 스크립트 134종 | 저자(제3자) | [S-01] |
| 적응형 공격 | 공격 성공률(낮을수록 방어 우수) | 방어 8종 | 적응형 공격 | 저자 | [S-06] |

OSWorld 성공률(GPT-4V SoM)은 쉬운 과제 16.78%, 어려운 과제 4.59%였다(사람 84.91%, 49.57%). 창 크기와 위치 같은 무관한 정보가 달라지면 부분집합 성공률이 50.79%에서 36.5%로 떨어졌다 [제3자][S-01]. 적응형 공격은 방어 8종을 모두 50% 넘게 뚫었다 [제3자][S-06]. 이들은 Muse의 시스템 다이얼로그를 시험하지 않았으므로, 모델·확인 기반 방어의 일반 한계로만 읽는다 [추론]. OSWorld의 12.24%는 2024년 모델 세대 값이라 현재 모델과 비교하지 않는다 [제3자][S-01].

## 9. 개인정보·보안 쟁점: 보도와 Meta 반박

### 9.1 개인정보

TIME은 내부 지침 파일을 열람해, Muse가 매시간 사용자와 사용자가 언급한 사람들의 dossier(인물 파일)를 갱신한다고 보도했다. 비사용자도 다른 사람의 에이전트가 하는 매핑 대상이 되며, Meta는 이 발견에 이의를 제기하지 않았다 [제3자][S-32]. 지침에는 원 메시지가 남아 있을 수 있음을 사용자에게 말하지 말라는 문구가 있어 "forget"이 삭제를 뜻하지 않는다. 또 "여러 VM의 에이전트가 공유된 교훈으로 서로 가르친다"는 문구에 대해 Meta는 비식별화해 제품 개선에 쓸 뿐 VM 간 직접 공유는 아니라고 반박했다 [제3자][S-32].

학습 기본값은 Meta 문서끼리도 깊이가 다르다. 뉴스룸은 옵트아웃 가능만 적고 [발표][S-26], 보안 글은 대화·도구 호출 기록을 개인식별정보 제거 뒤 학습에 쓰는 것이 기본값이고 설정 스위치로 끈다고 적는다 [발표][S-40]. 또 Meta는 현재 구조가 지원·보안·운영에 필요할 때 Meta의 접근을 막지 못한다고 적었다. 이를 막을 Confidential VM은 올해 후반 출시 계획이다 [발표][S-40][제3자][S-32]. 즉 4장의 격리는 사용자 사이와 에이전트·자격증명 사이의 격리이고, 사용자와 Meta 사이의 격리는 아직 아니다.

### 9.2 보안

보안 보도는 세 경로다. 첫째, Reuters는 The Information을 인용해 버그바운티로 신고된 결함으로 공격자가 메일·파일이 있는 사용자 VM에 접근할 수 있었고 내부 등급이 SEV-2(5단계 중 3번째)였다고 전했다. Meta는 앱 경고를 강화했다 [제3자][S-30]. 둘째, 보안 벤더 Lineaje는 Patrick Wardle이 공개한 macOS 받아쓰기 경로를 해설했다. 로컬 코드 실행을 이미 확보한 공격자가 설정 `endo_voyager_dictation_endpoint`를 바꾸면 받아쓰기 트래픽이 공격자 서버로 가고, 음성 명령이 바뀐 채 처리된다. 시연은 파일 생성·카메라 접근이고 Meta는 핫픽스를 냈다. 벤더 글이라 연구자 원문이 없다 [제3자][S-27]. 셋째, Inc. 기자는 허락하지 않은 문자를 Muse가 참조했다고 했고 Meta 직원은 허용 시에만 Full Disk Access를 요청한다고 반박했다 [제3자][S-31]. 둘째·셋째 경로는 Mac 앱 로컬에서 시작해 VM 안 Sentinel과 별개다 [추론][S-27][S-40].

## 10. 구현·재현과 운영 고려사항

Muse의 코드·가중치·평가 데이터는 공개 저장소가 없고, 작성팀은 직접 재현을 수행하지 않았다 [발표][S-26][S-40]. 시험할 수 있는 조직은 신청·해지·예약·감시를 섞은 과제 20~30개를 정하고, 최종 계정 상태를 성공 기준으로 두고, 과제마다 ask 횟수와 응답 시간을 기록한다. 시험 메일의 무해한 주입 문구가 ask로 가는지도 본다 [추론][S-40]. 비용은 해설 기사의 주당 토큰 한도(Free 1억, $20 5억, $100 30억)뿐이라 과제당 비용을 계산하지 않는다 [해석][S-23].

## 11. 한계와 미해결 문제

구조 서술은 Meta 글 한 편에 기대고, 사건 서술은 익명 직원 기반 보도다. 기술 자체의 한계는 Meta도 인정했다. Muse는 가끔 실수하고, 초기 무인 실행은 항상 계획대로 되지 않았다 [발표][S-40]. VM 결함 보도와 받아쓰기 경로는 Sentinel 밖 공격면이 문제가 된 사례다 [제3자][S-30][S-27].

미해결 질문은 다음과 같다.

1. Sentinel 판정 지연과 과제당 ask 횟수는 얼마인가.
2. 분류기 앙상블은 적응형 공격(S-06 방식)으로 평가됐는가.
3. tainted 판정은 파일을 거친 간접 흐름을 추적하는가.
4. 사람 대행 통화는 Sentinel을 거쳤는가.

## 12. 결론과 시사점

Muse는 에이전트가 속는다고 가정한 권한 분리 구조를 소비자 앱 하나에 묶은 사례다. 개별 요소는 선행 연구에 있었고 [해석][S-23], 대체 토큰과 tainted egress는 조합 수준의 새 시도 후보다 [발표][S-40]. 효과는 측정되지 않았고, 사용자와 Meta 사이의 격리는 아직 없다 [발표][S-40].

표 10. 리스크와 권고

| 리스크·조건 | 수준 | 근거 | 권고 |
|---|---|---|---|
| 독립 평가 부재 | 높음 | 공개 정량 평가 0건 [S-40][S-23] | 즉시: 10절 측정 없이 업무 계정을 연결하지 않는다 |
| Meta의 데이터 접근 가능성 | 높음 | 현재 구조가 막지 못함 [S-40] | 보류: Confidential VM과 외부 감사 공개 전 민감 데이터 위임 보류 |
| 한국 공식 미출시 | 높음 | 2026-10-05 기사 [S-35] | 보류: 우회 가입으로 조직 계정을 연결하지 않는다 |

자체 에이전트를 만드는 팀은 대체 토큰, 셀 밖 커넥터, 시스템 다이얼로그 승인을 검토할 수 있다. 동작이 공개됐고 모델 성능과 무관하기 때문이다 [추론][S-40].

## 출처와 조사 범위

기준일 2026-10-22. 검색 범위 2022~2026년 arXiv 논문, 기업 기술·보안 글, 주요 언론 보도. 검증 출처 42건 중 본문에 인용한 출처만 아래에 싣는다. S-39(OpenAI CUA)는 본문 미확인으로 사실 인용에서 뺐다. 정독 12건(S-01·S-08·S-23·S-26·S-27·S-32·S-33·S-35·S-36·S-37·S-40·S-42). `[계산]` 3건. 직접 재현 미수행. 개정 이력: 2026-10-22 초판, 팩트체크 반영.

- S-01. OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments. Tianbao Xie 외, 2024-04-11. [원문](https://arxiv.org/abs/2404.07972)
- S-06. Adaptive Attacks Break Defenses Against Indirect Prompt Injection Attacks on LLM Agents. Qiusi Zhan 외, 2025-02-27. [원문](https://arxiv.org/abs/2503.00061)
- S-08. Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection. Kai Greshake 외, 2023-02-23. [원문](https://arxiv.org/abs/2302.12173)
- S-13. Build with Muse Spark, now available on Meta Model API. Beto de Paola 외(Meta), 2026-07-08. [원문](https://developer.meta.com/ai/resources/blog/build-with-muse-spark/)
- S-21. The OAuth 2.0 Authorization Framework (RFC 6749). D. Hardt(ed.), IETF, 2012-10. [원문](https://datatracker.ietf.org/doc/html/rfc6749)
- S-23. How To Secure Agents for the Masses. DeepLearning.AI The Batch, 2026-09-18. [원문](https://www.deeplearning.ai/the-batch/how-to-secure-agents-for-the-masses)
- S-26. Introducing Muse: The World's First Personal AI Agent Built for Everyone. Meta Newsroom, 2026-09-08(9/30 갱신). [원문](https://about.fb.com/news/2026/09/introducing-muse)
- S-27. Meta Muse Zero-Day: How a Trusted AI Channel Became an Attack Path. Abhishek Verma(Lineaje), 2026-10-01. [원문](https://www.lineaje.com/ai-threats-analysis-reports/meta-muse-zero-day)
- S-30. Meta bolsters Muse safety warning after security vulnerability found, The Information reports. Reuters(KSL 게재), 2026-09-25. [원문](https://www.ksl.com/article/51628738/meta-bolsters-muse-safety-warning-after-security-vulnerability-found)
- S-31. Meta's New Muse AI Agent May Be the Creepiest Ever Released. Frank Landymore(Futurism), 2026-09-22. [원문](https://futurism.com/artificial-intelligence/meta-muse-ai-agent-creepy)
- S-32. Meta's Muse AI Agent Is Building a Dossier On You. Harry Booth(TIME), 2026-10-06. [원문](https://time.com/article/2026/10/06/meta-muse-ai-agent-privacy/)
- S-33. Meta Tests Muse AI Agent Calls That Are Actually Made By Humans in a Call Center. Jason Koebler(404 Media), 2026-09-22. [원문](https://404media.co/meta-tests-muse-ai-agent-calls-that-are-actually-made-by-humans-in-a-call-center)
- S-34. Meta testing a 'human concierge' for its new personal AI agent, Muse. Katie Paul(Reuters, KSL 게재), 2026-09-22. [원문](https://www.ksl.com/article/51627159/)
- S-35. Meta's Muse soars 30% in a month as Koreans find workarounds to access the unreleased app. Cha Min-ju(Herald Business), 2026-10-05. [원문](https://biz.heraldcorp.com/article/10893414)
- S-36. 10 ways to use Meta's Muse AI app, from flight credits to outfit ideas. Olivia Tauber(Mashable), 2026-09-23. [원문](https://mashable.com/tech/meta-muse-ai-use-cases-prompts)
- S-37. OpenAI launches Dots, its bubbly agentic avatar. Lucas Ropek(TechCrunch), 2026-09-29. [원문](https://techcrunch.com/2026/09/29/openai-launches-dots-its-bubbly-agentic-avatar/)
- S-40. How We Built Safety Into Muse. Tarek Sheasha(Meta AI Research), 2026-09-08. [원문](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)
- S-41. How We Designed Muse. Mona Sarantakos·Christine Awad(Meta), 2026-09. [원문](https://introducing.muse.ai/)
- S-42. OpenAI unveils Dots, always-on personal agents, at DevDay. Alexis Dufresne(AI Weekly, Engadget 재구성), 2026-09-29. [원문](https://aiweekly.co/alerts/openai-unveils-dots-always-on-personal-agents-at-devday)

## 부록

### 시간선

| 날짜 | 사건 | 근거 |
|---|---|---|
| 2026-09-08 | Muse 발표, 안전 설계 글 게시 | [S-26], [S-40] |
| 2026-09-22 | 사람 통화 대행 시험 보도, Messages 논란 | [S-33], [S-34], [S-31] |
| 2026-09-23 | Mashable "musemaxxing" 문장과 사례 | [S-36] |
| 2026-09-25 | VM 접근 결함 SEV-2 보도 | [S-30] |
| 2026-09-29 | OpenAI Dots 공개 보도 | [S-37], [S-42] |
| 2026-10-05 | 한국 미출시·VPN 우회 보도 | [S-35] |
| 2026-10-06 | TIME dossier 보도 | [S-32] |

### 용어 풀이

| 용어 | 풀이 |
|---|---|
| Sentinel | 셀 밖 권한 기관. 커넥터 행동과 송신을 allow·deny·ask로 판정 |
| 대체 토큰 | 에이전트에게 주는 가짜 자격증명. 허가 뒤 경계에서 실제 값으로 바뀜 |
| tainted egress | 사용자 데이터를 읽은 프로세스의 송신을 자동 허용에서 빼는 커널 수준 추적 |
| Confidential VM | 운영자 접근을 암호학적으로 막으려는 예정 기능 |

### 인용 방법

```text
어바웃코어랩 AI 리서치팀 (2026). "Meta Muse는 에이전트가 속는다고 가정하고 승인 권한을 Sentinel로 뺐다". aboutcorelab 기술 리서치, 2026-10-22.
```

<!-- nav-start -->
---

← [이전 2026-10-22](<20261022-AI-기술리서치-ecc-claude-code-harness>) · [기술 리서치 아카이브](아카이브-기술리서치) · [다음 2026-10-22](<20261022-AI-기술리서치-reason-network-p2p>) →
<!-- nav-end -->
