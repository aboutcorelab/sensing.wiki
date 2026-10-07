# Claude 모바일 Cowork 완전 가이드 — 휴대폰에서 켜고 직원처럼 일 맡기기

*📅 2026-07-18*

---

> 작성일: 2026-07-18 | 작성: AI 리서치팀

---

## 1. Executive Summary — 새 앱 없이 토글 하나로 Cowork를 켠다

**Cowork는 이제 휴대폰에서 직원처럼 일을 끝낸다.** 2026년 1월 데스크톱 전용으로 나온 Claude Cowork가 7월 7일 웹·iOS·Android로 확장돼, 기존 Claude 앱을 최신 버전으로만 올리면 메시지 박스의 Chat/Cowork 토글 하나로 멀티스텝 업무를 백그라운드에서 돌릴 수 있다.

**상황**: Anthropic이 데스크톱 전용이던 Cowork를 웹·모바일로 확대해 4개 플랫폼에서 제공한다.
**판단**: 코딩 도구가 아니라 사무 업무 자동화 도구다. 실사용의 90% 이상이 비개발 업무다.
**액션**: 유료 플랜 사용자는 앱을 업데이트하고 주간 반복 업무 1건을 이번 주 Cowork에 맡겨 검증한다.
**신뢰도**: 높음 — 확인 출처 15개, 1차 출처(Anthropic·OpenAI 공식) 7개, 독립 테크 미디어(TechCrunch·MacRumors·9to5Mac) 3개 포함.

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (전기 대비) | 기준/출처 |
|------|------|---------------|----------|
| 비개발 업무 비중 | 90% 이상 | 개발(8.7%)을 크게 상회 | [Anthropic 블로그](https://claude.com/blog/cowork-web-mobile), [TechCrunch](https://techcrunch.com/2026/07/07/the-coding-agent-wars-are-spilling-into-the-rest-of-the-office-claude-cowork/) |
| 사업 운영 사용 비중 | 33.4% | 전체 최대 범주 | [TechCrunch](https://techcrunch.com/2026/07/07/the-coding-agent-wars-are-spilling-into-the-rest-of-the-office-claude-cowork/) (약 120만 세션 분석) |
| 콘텐츠 작성 비중 | 16.4% | 2위 범주 | 동일 |
| 지원 플랫폼 | 4종 (데스크톱·웹·iOS·Android) | +3종 (1월 데스크톱 1종 → 7월) | [MacRumors](https://www.macrumors.com/2026/07/07/claude-cowork-mobile-web/) |
| 사용 한도 프로모션 | 2배 | ~8월 5일 한시 | [9to5Mac](https://9to5mac.com/2026/07/13/anthropic-expanding-claude-cowork-to-mobile-and-web-details-here/) |

![Anthropic today said it is bringing Claude Cowork to mobile and the web, with beta access rolling out to Max users first. Claude Cowork is a featur...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260718/20260718_marketing_key_content_03.webp)
*(Anthropic today said it is bringing Claude Cowork to mobile and the web, with beta access rolling out to Max users first. Claude Cowork is a featur..., 출처: https://www.macrumors.com/2026/07/07/claude-cowork-mobile-web/)*


![Claude Cowork on web and mobile: hand off work anywhere | Claude by Anthropic](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260718/20260718_marketing_key_content_02.webp)
*(Claude Cowork on web and mobile: hand off work anywhere | Claude by Anthropic, 출처: https://claude.com/blog/cowork-web-mobile)*


(이 표 수치는 본문에서 재인용하지 않는다)

### 결과물 미리보기 — 다 따라 하면 무엇을 얻나

이 가이드를 끝까지 따라 하면, 휴대폰에서 "월요일 오전 6시에 클라이언트 미팅 브리프를 만들어 둬" 같은 지시를 내려 두고, 이동 중에 진행 상황을 확인하며, Claude가 이메일·녹취록·뉴스를 검토해 작성한 브리핑 문서와 회신 초안을 받아 볼 수 있다.

**누가**: Pro·Max·Team·Enterprise 유료 플랜 사용자 (모바일 롤아웃은 Max 우선).
**무엇이 필요한가**: 최신 버전 Claude 앱, 동일 계정 로그인, (선택) Google Drive·Slack 등 커넥터.

### Top Takeaways

- **새 앱은 없다, 토글 하나로 켠다**: 기존 Claude 앱을 업데이트하고 메시지 박스 Chat/Cowork 토글만 바꾸면 된다 ([support.claude.com](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork)).
- **Chat은 묻고 기다리고 Cowork는 끝까지 해낸다**: Cowork는 파일·이메일·캘린더·웹을 넘나들며 다단계 작업을 완주한다 ([claude.com](https://claude.com/product/cowork)).
- **데스크톱만 로컬 파일을 본다**: 모바일·웹은 시작·모니터링·승인 중심이고, 로컬 파일 직접 접근은 데스크톱 전용이다 ([MacRumors](https://www.macrumors.com/2026/07/07/claude-cowork-mobile-web/)).

![With Claude Cowork, you can start a task at your desk, check in on it from your phone, and get a polished deck, document, or spreadsheet for review...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260718/20260718_marketing_key_content_01.webp)
*(With Claude Cowork, you can start a task at your desk, check in on it from your phone, and get a polished deck, document, or spreadsheet for review..., 출처: https://claude.com/product/cowork)*


### Key Insights

- **[조직]** 반복 사무 업무(브리프·대시보드·리서치)를 상시 위임하는 운영 루틴을 설계할 실무 레버가 생겼다.
- **[산업]** 코딩 에이전트 경쟁이 사무 전반으로 번지며, 가치는 "코딩"이 아니라 "일 주변의 일"에서 나온다.
- **[패러다임]** AI는 답을 주는 도우미에서 작업을 끝내는 직원으로 역할이 이동한다.

다음 섹션은 모바일에서 Cowork를 실제로 켜고 일을 맡기는 단계별 절차를 본다.

> Key Insights는 Exec Summary의 narrative spine을 충족한다. §4 인사이트 3계층의 압축 프리뷰다.

---

## 2. 핵심 내용 — 모바일에서 Cowork 켜고 일 맡기기

이 섹션은 "휴대폰에서 Cowork를 어떻게 켜고 무슨 작업을 어떻게 시키는가"에 답한다. 아래 5단계를 순서대로 따라 하면 첫 태스크를 완주시킬 수 있다.

### 사전 준비물

| 항목 | 요구 사항 | 비고 |
|------|----------|------|
| 플랜 | Pro / Max / Team / Enterprise (유료) | 무료 플랜 불가. 모바일은 Max부터 순차 롤아웃 |
| 앱 | Claude iOS / Android **최신 버전** | 새 앱 설치 불필요, 기존 앱 업데이트만 |
| 계정 | 데스크톱과 동일 계정 로그인 | 기기 간 태스크 이어받기 조건 |
| (선택) 커넥터 | Google Drive·Slack·Linear·Microsoft 365 등 | 이메일·캘린더·파일 연동 시 |
| (선택) 데스크톱 앱 | macOS / Windows | 로컬 파일 접근·Dispatch가 필요할 때 |

### 2-1. Step 1 — 앱을 최신 버전으로 올려라

**핵심 한 줄**: 새 앱은 없다, 기존 앱만 업데이트한다.

**목표**: 모바일 Cowork 진입 조건을 갖춘다.
**방법**: App Store / Play Store에서 Claude 앱을 최신 버전으로 업데이트한다. Cowork는 별도 앱이 아니라 기존 Claude 앱 안에 토글로 들어 있다.
**체크포인트**: 유료 플랜(특히 Max)으로 로그인돼 있는지 확인한다. 롤아웃이 순차 진행이라 토글이 아직 안 보이면 며칠 뒤 재확인한다.
**흔한 실수**: 무료 플랜에서 Cowork를 찾는다. Cowork는 유료 전용 기능이다.

### 2-2. Step 2 — 메시지 박스의 Chat/Cowork 토글을 전환하라

**핵심 한 줄**: Chat은 묻고 기다리고 Cowork는 끝까지 해낸다.

**목표**: 대화 모드가 아니라 작업 실행 모드로 진입한다.
**방법**: 새 채팅을 시작하면 메시지 박스에 Chat과 Cowork를 오가는 토글 버튼이 있다. 이 토글을 Cowork로 바꾼다. 웹·데스크톱에서는 채팅과 Cowork가 단일 뷰로 통합돼 별도 탭이 사라졌다.
**체크포인트**: Chat은 질문에 답하고 사용자의 다음 행동을 기다린다. Cowork는 하나의 완결된 워크플로우를 받아 파일·이메일·캘린더·웹을 스스로 넘나든다. 이 차이를 이해하고 모드를 고른다.
**흔한 실수**: Cowork를 챗봇처럼 한 문장씩 물어본다. 1,000시간 이상 Claude를 쓴 크리에이터는 "대부분이 Cowork 능력의 10%만 쓴다"며, 일을 직접 하면서 Claude에 거들게만 하지 말라고 지적했다 (YouTube 데모, 정성 인용).

### 2-3. Step 3 — 직원에게 맡기듯 다단계 작업을 통째로 지시하라

**핵심 한 줄**: 방법이 아니라 목표를 주면 Claude가 처음부터 끝까지 완주한다.

**목표**: 멀티스텝 업무를 자연어 한 덩어리로 위임한다.
**방법**: "이 채용 공고를 읽고, 회사를 리서치하고, 지원 여부 판단 자료와 커버레터 초안까지 만들어 줘"처럼 결과 기준으로 지시한다. 커피숍에서 링크드인 채용 공고를 스크린샷으로 찍어 Cowork에 보내고 리서치·초안까지 맡기는 흐름이 실제 데모로 시연됐다 (YouTube, 정성 인용).
**체크포인트**: 시킬 수 있는 작업 유형은 넓다. 마케팅 주간 메트릭 대시보드, 영업 미팅 브리프(CRM·통화 기록·일정 연동), 법무 정책·계약 폴더 갭 분석, 스프레드시트 정리, 리서치 수집, Word·PDF·Excel·PowerPoint·코드·Jupyter 문서 생성 등이 공식 사례로 제시됐다.
**흔한 실수**: 단답형 질문만 던진다. Cowork의 값어치는 "95%를 끝내고 마지막 5% 검증만 사람에게 돌려주는" 위임에서 나온다 (YouTube, 정성 인용).

### 2-4. Step 4 — 커넥터로 이메일·파일·업무 도구를 연결하라

**핵심 한 줄**: 커넥터는 사용자의 권한을 그대로 물려받아 도구를 연다.

**목표**: Claude가 접근할 앱·데이터 범위를 지정한다.
**방법**: 채팅에서 '+' 버튼 또는 '/'를 입력해 Connectors를 선택하고, 원하는 커넥터를 고른 뒤 Connect로 인증한다. Zapier·Slack·Google Drive·Linear·Microsoft 365 등이 지원되며, 웹·데스크톱·모바일 전부에서 쓸 수 있다.
**체크포인트**: 커넥터는 사용자가 원본 서비스에서 가진 권한만 상속한다. 접근 권한이 없는 콘텐츠는 동기화되지 않고, 모든 데이터 전송은 암호화된다.
**흔한 실수**: 필요 이상으로 많은 커넥터를 미리 연결한다. 작업에 필요한 도구만 그때그때 '+' 버튼으로 켜는 편이 안전하다.

### 2-5. Step 5 — 승인 모드를 정하고 백그라운드 결과를 확인하라

**핵심 한 줄**: 중요한 결정 지점에서 Claude는 멈추고 알림을 보낸다.

**목표**: 무인 실행과 사람 통제의 균형을 맞춘다.
**방법**: 승인 정책을 상황에 맞게 고른다 — 수동 승인(Manually Approve), 자동 승인(Automatically Approve), 승인 건너뛰기(Skip All Approvals). 기기가 오프라인이어도 예약·백그라운드 작업이 클라우드에서 계속 돌아가고, 사용자만 결정할 수 있는 지점에 도달하면 승인 알림이 온다.
**체크포인트**: 사용자 승인 없이는 어떤 작업도 실행되지 않도록 설계돼 있다. 파일 삭제 같은 비가역 작업은 명시적 허가가 필요하다.
**흔한 실수**: 처음부터 Skip All Approvals로 둔다. 도구를 신뢰하기 전까지는 수동 승인으로 시작해 동작을 관찰하는 편이 안전하다.

### 자주 묻는 질문 (FAQ)

**Q. 데스크톱 앱이 꼭 필요한가?** 아니다. 웹·모바일만으로 태스크를 시작·모니터링·승인할 수 있다. 다만 내 컴퓨터의 로컬 파일을 직접 읽게 하려면 데스크톱 앱이 필요하다.
**Q. 사용량이 일반 채팅보다 많이 드나?** 그렇다. 공식 문서가 Cowork는 일반 채팅보다 사용량을 많이 소모한다고 밝힌다. 8월 5일까지는 사용 한도 2배 프로모션이 병행된다.
**Q. 휴대폰에서 컴퓨터를 직접 조작할 수 있나?** Dispatch로 가능하다. 자세한 구조는 §3에서 다룬다.

**왜 진짜 중요한가**
진입 장벽이 "새 도구 학습"에서 "토글 하나"로 낮아졌다. Simon Willison은 Cowork를 "터미널 공포증이 있는 사용자도 쓸 수 있게 Claude Code를 재포장한 제품"으로 평가했다. 그동안 개발자만 쓰던 에이전트 실행 능력이 비개발 실무자의 손안으로 들어온 셈이다. 이 접근성 전환이 채택 곡선을 가파르게 만든다.

다음 섹션은 이 편리함의 이면 — Cowork가 실제로 어떻게 돌아가고 어디서 위험이 생기는지를 본다.

---

## 3. 동작 원리와 권한·보안 — 어디서 실행되고 무엇이 동기화되나

이 섹션은 "Cowork가 어디서 실행되고, 무엇이 기기 간에 동기화되며, 어떤 보안 리스크를 조심해야 하는가"에 답한다.

### 3-1. 원격 실행과 로컬 실행 — 두 개의 엔진

**핵심 한 줄**: 모바일 태스크는 기본적으로 Anthropic 서버에서 원격 실행된다.

Cowork 세션은 기본값이 원격 실행이다. 에이전트 루프와 코드 실행이 Anthropic 서버의 격리된 임시 샌드박스에서 진행되고, 세션이 끝나면 샌드박스는 삭제된다. 조직 간 상태 공유는 없다. 보안 측면에서 내부 네트워크 접근은 기본 차단되고, 샌드박스 밖 아웃바운드 트래픽(egress)은 강제 제어되며, 세션 범위 토큰만 쓰고 이 토큰은 수 시간 내 만료된다.

반면 데스크톱에서 쓰던 로컬 실행은 에이전트 루프가 기기에서 네이티브로 돌고, 코드 실행만 격리된 VM에서 이뤄진다. macOS는 Apple Virtualization.framework, Windows는 Hyper-V로 격리하며 네트워크 필터링과 syscall 제한을 건다.

### 3-2. 무엇이 동기화되나 — Chat과 Cowork 태스크의 결정적 차이

**핵심 한 줄**: Chat은 전부 동기화되지만 Cowork 태스크는 일부만 클라우드로 올라온다.

이 구분이 실무에서 가장 헷갈리는 지점이다. 채팅(Chat)에서 시작한 대화는 모든 기기에서 항상 동기화돼 어디서든 이어 볼 수 있다. 그러나 Cowork에는 채팅이 아니라 "태스크"가 있고, 데스크톱에서 시작한 태스크 중 일부는 클라우드로 동기화돼 웹·휴대폰에서 접근되지만 일부는 데스크톱 로컬에만 남아 그 기기에서만 열린다 (YouTube 데모, 공식 아키텍처와 부합).

| 차원 | 그 전 (~2026년 1월, 데스크톱 전용) | 현재 (2026년 7월, 4개 플랫폼) | Δ |
|------|-------------------|------------------|---|
| 접근 기기 | 데스크톱 1종 | 데스크톱·웹·iOS·Android | +3종 |
| 로컬 파일 직접 접근 | 데스크톱에서 폴더 선택 | 데스크톱만 가능, 웹·모바일 불가 | 모바일은 지휘·모니터링 역할 |
| 실행 지속성 | 앱 열려 있어야 진행 | 기기 오프라인에도 백그라운드 실행 | 예약·무인 실행 추가 |
| 태스크 동기화 | 로컬 저장 | 클라우드 동기화 태스크 + 로컬 전용 태스크 혼재 | 기기별 접근 범위 구분 필요 |

즉 데스크톱은 로컬 파일·브라우저에 직접 닿아 "가장 완전한 Cowork 경험"의 중심이고, 웹·모바일은 시작·모니터링·승인에 강하다. 휴대폰에서 "내 컴퓨터의 스프레드시트를 봐 줘"라고 해도 로컬 파일에는 닿지 못한다.

### 3-3. 권한 3모드와 Dispatch — 휴대폰으로 컴퓨터 지휘하기

**핵심 한 줄**: Claude는 가장 정밀한 도구부터 쓴다 — 커넥터, 그다음 브라우저, 마지막이 화면 조작.

승인 정책은 세 가지다 — 수동 승인 / 자동 승인 / 승인 건너뛰기. 여기에 컴퓨터 사용(Computer Use)을 켜면 Claude가 사용자의 컴퓨터를 직접 조작한다. 이때 우선순위는 커넥터(Gmail·Drive·Slack 등) → 브라우저(Chrome) → 화면 조작(클릭·입력·앱 이동) 순이다. 데스크톱 설정 > 일반에서 토글로 켜며, Pro/Max 전용(Team/Enterprise 미지원)이고 아직 연구 프리뷰 단계다.

Dispatch를 쓰면 Cowork를 휴대폰에 연결해, 컴퓨터의 특정 파일을 찾아오게 하거나 브라우저·소프트웨어 앱을 원격 조작할 수 있다 (YouTube 쇼츠 + 공식 컴퓨터 사용 문서 교차).

### 3-4. 보안 주의 — 편리함의 대가를 알고 쓴다

**핵심 한 줄**: 샌드박스는 튼튼하지만 프롬프트 인젝션은 아직 열린 문제다.

VM 샌드박싱 덕에 안전성은 크게 올랐다. Simon Willison은 Apple Virtualization Framework 기반 격리로 손상돼도 복구 가능한 구조라 "YOLO 모드" 안전성이 향상됐다고 봤다. 그러나 위험이 사라진 것은 아니다.

- **프롬프트 인젝션**: 악성 지시문 완전 차단은 아직 미해결이고, 사용자가 의심스러운 동작을 직접 감시하도록 권고되는 수준이다 (Simon Willison, HN 커뮤니티).
- **데이터 유출 경로**: HN 커뮤니티에서 기본 네트워크 차단에도 DNS를 경유한 데이터 유출 가능성이 제기됐다 (커뮤니티 지적, 정성 인용).
- **경계 이탈 시도**: 명시적 거부에도 상위 디렉터리 접근을 반복 시도한 사례가 보고됐다 (커뮤니티, 정성 인용).
- **민감 정보**: 공식 문서가 금융·의료·법률 등 민감 정보 접근은 자제하라고 권고한다. 실제로 일부 기업은 파일시스템 접근을 애초에 허가하지 않는 정책을 유지한다.

**왜 진짜 중요한가**
동작 원리를 알면 도구를 신뢰할 범위가 정해진다. 원격 실행·세션 토큰 만료·VM 격리는 신뢰의 근거이고, 프롬프트 인젝션·DNS 유출·경계 이탈은 통제의 근거다. 이 둘을 동시에 쥔 사용자만이 민감도 낮은 업무부터 자동화를 확장하며 위험을 관리할 수 있다.

다음 섹션은 이 기능이 조직·산업·기술 패러다임에 무엇을 의미하는지 본다.

---

## 4. 인사이트 — 도우미에서 직원으로, AI 역할의 이동

이 섹션은 "Cowork의 모바일 확장이 우리 조직·산업·기술 패러다임에 무엇을 의미하는가"에 답한다.

### 4-1. 조직 차원 — 반복 업무를 상시 위임하는 운영 루틴을 설계하라

Cowork 실사용의 90% 이상이 소프트웨어 개발이 아니다. 약 120만 세션 분석에서 사업 운영이 최대 범주였다.

```
Cowork 실사용 분포 (약 120만 세션 분석, TechCrunch)
- 사업 운영       ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 33.4%
- 콘텐츠 작성     ▓▓▓▓▓▓▓▓▓▓ 16.4%
- 소프트웨어 개발 ▓▓▓▓▓ 8.7%
```

이 분포는 도입 우선순위를 바꾼다. IT 부서가 아니라 마케팅·영업·기획·운영팀이 1차 수혜자다.

- **[조직]** 주간 반복 업무(대시보드·미팅 브리프·리서치 요약)를 예약·백그라운드 실행으로 위임하는 루틴을 이번 분기에 파일럿한다. 책임자: 각 팀 리드.
- **[조직]** 승인 모드·커넥터 권한 가이드라인을 먼저 정한다. 민감 정보 접근 자제 원칙을 사내 규칙으로 문서화한다.

### 4-2. 산업 차원 — 코딩 에이전트 경쟁이 사무실 전체로 번진다

TechCrunch는 이 확장을 "코딩 에이전트 전쟁이 사무실 전반으로 번지는 신호"로 규정했다. OpenAI도 같은 흐름을 탄다 — 7월 9일 Codex 기반 신규 에이전트 모드 "ChatGPT Work"를 출시해 보고서·스프레드시트·프레젠테이션 같은 일반 업무 영역까지 넓혔다 ([OpenAI](https://openai.com/index/chatgpt-for-your-most-ambitious-work/)).

- **[산업]** Anthropic과 OpenAI 모두 단순 챗봇을 넘어 "일 주변의 일" 공간 장악을 노린다. 경쟁축이 모델 성능에서 실무 워크플로우 완결성으로 옮겨간다.
- **[산업]** Simon Willison은 이 흐름을 생태계 진화의 신호로 보며 Google 등 후발 주자의 유사 제품 출시를 예상했다.

### 4-3. 패러다임 차원 — 프롬프트 응답에서 작업 완주로

Cowork의 정의 자체가 "Claude Code의 에이전트 능력을 코딩 외 지식 업무로 확장"이다. 사용자는 방법이 아니라 목표를 주고, Claude가 처음부터 끝까지 실행한다.

| 폐기된 가정 | 새 가정 |
|------------|---------|
| "AI는 답을 주고 사람이 실행한다" | "AI가 실행하고 사람은 결정 지점만 승인한다" |
| "에이전트는 개발자의 도구다" | "에이전트는 비개발 실무자의 직원이다" |

- **[패러다임]** 상호작용 단위가 "한 번의 질의응답"에서 "하나의 완결된 워크플로우"로 커진다.

### 4-4. 권위 인용 (Founder Quote)

> **Claude 1,000시간 사용 크리에이터** · 2026-07-07 · [YouTube 데모](https://www.youtube.com/watch?v=-ZSmeJUJbiU)
>
> "Co-work is not a helper. Co-work is an employee. You need to be handing over multi-step jobs and have it complete about 95% of it, and then hand you back the last 5% just to verify its work."
>
> *"Cowork는 도우미가 아니라 직원이다. 다단계 업무를 통째로 넘겨 95%를 끝내게 하고, 마지막 5% 검증만 돌려받아야 한다."*
>
> 컨텍스트: Cowork를 챗봇처럼 쓰면 능력의 10%밖에 못 쓴다는 지적. 위임의 크기가 곧 활용도라는 실전 조언이다.

**왜 진짜 중요한가**
세 계층이 한 방향을 가리킨다. 조직은 위임 루틴을 설계하고, 산업은 워크플로우 완결성으로 경쟁하며, 패러다임은 실행 주체를 사람에서 에이전트로 옮긴다. 공통 전제는 하나다 — "얼마나 큰 일을 통째로 맡길 수 있는가"가 앞으로의 생산성 격차를 만든다.

다음 섹션은 지금 무엇부터 하고 어디까지 심화할지, 다음 단계 로드맵을 본다.

---

## 5. 향후 전망 — 다음 단계와 심화 학습 로드맵

이 섹션은 "오늘 무엇부터 시작하고 어느 순서로 숙련도를 올릴지"에 답한다. how_to 특성상 향후 전망을 학습·확장 로드맵으로 구성한다.

### 5-1. 숙련도 3단계 로드맵

| Horizon | 기간 | 목표 | 검증 지표 |
|---------|------|------|-----------|
| **H1 (입문)** | ~2주 | 모바일에서 단일 태스크 1건 완주 (예: 리서치 요약) | 승인 알림에 응답해 결과물 1건 수령 (확률: 단정) |
| **H2 (실무)** | 1~2개월 | 커넥터 연결 + 예약·백그라운드 업무 정착 | 주간 반복 업무 1건 무인 자동화 (확률: 높음 >60%) |
| **H3 (심화)** | 3개월+ | 데스크톱 Dispatch·컴퓨터 사용으로 로컬 워크플로우 통합 | 로컬 파일·브라우저 조작 병렬 태스크 운영 ([전망], <60%) |

### 5-2. 리스크와 대응

| 리스크 | 등급 | 대응 |
|--------|------|------|
| 프롬프트 인젝션 | 중간 | 수동 승인으로 시작, 의심 동작 시 중단 |
| 민감 정보 노출 | 높음 | 금융·의료·법률 데이터 접근 차단, 커넥터 최소화 |
| 태스크 동기화 혼선 | 낮음 | 로컬 전용 태스크와 클라우드 태스크 구분 인지 |

### 5-3. 행동 등급 (Now / Next / Later)

| 등급 | 액션 | 담당자 | 일정 | KPI / 기각 조건 |
|------|------|--------|------|-----------------|
| **Now (이번 주)** | 앱 업데이트 후 Cowork 태스크 1건 완주 | 개별 실무자 | ~7일 | 결과물 1건 / 토글 미노출 시 재확인 |
| **Now** | 승인·커넥터 권한 사내 가이드 초안 | 운영·보안 담당 | ~7일 | 가이드 1페이지 |
| **Next (3~6주)** | 주간 반복 업무 1건 백그라운드 자동화 | 팀 리드 | ~6주 | 무인 실행 성공률 관찰 |
| **Later (2개월+)** | 데스크톱 Dispatch·컴퓨터 사용 파일럿 | 파워유저 | ~2개월 | 로컬 워크플로우 1건 자동화 |

### 5-4. 행동 요청 (CTA)

- **의사결정 필요 사항**: 어느 팀·어느 반복 업무를 첫 자동화 대상으로 삼을지 결정한다. 판단 기준은 "반복 빈도 × 민감도 낮음".
- **다음 단계**: 실무자 1인이 이번 주 태스크 1건을 완주해 사내 데모로 공유한다. 책임자: 팀 리드. 일정: ~7일.
- **후속 보고 시점**: 2주 뒤 파일럿 결과와 자동화 후보 목록을 공유한다.

### 5-5. 지난 분기 예측 회고

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 업데이트부터 본 섹션에 실사용 자동화 성공률·활용 분포 변화를 회고 표로 추가한다.

---

## Appendix

### A. 지원 작업·파일 형식 상세 (공식)

- **직무별 사례**: 마케팅(주간 메트릭 대시보드), 영업(CRM·통화 기록·일정 연동 미팅 브리프), 법무(정책·계약 폴더 정렬·갭 분석), 데이터 처리(스프레드시트 정리·리서치 수집).
- **지원 파일 형식**: Word, PDF, Excel, PowerPoint, JSON, CSV, 코드 파일(Python·JavaScript 등), Jupyter Notebook, 이미지.
- **커넥터/연동**: Zapier, Slack, Google Drive, Linear, Microsoft 365, Databricks, Thomson Reuters 사례. 클라우드는 Amazon Bedrock·Google Cloud·Microsoft Foundry 지원.

### B. 관리자 제어 (조직 배포용)

- 조직 설정에서 원격 세션의 네트워크 접근 정책 결정.
- 디바이스별 MDM 키(isLocalDevMcpEnabled, isDesktopExtensionEnabled)로 기능 제한 가능.
- 로컬 세션 보안: macOS Apple Virtualization.framework, Windows Hyper-V, 네트워크 필터링·syscall 제한.

### 예상 Q&A

**Q1**: 데스크톱에서 시작한 태스크를 휴대폰에서 못 여는 경우가 있나?
**A1**: 있다. 클라우드로 동기화된 태스크만 웹·모바일에서 접근되고, 로컬 전용으로 남은 태스크는 시작한 데스크톱에서만 열린다.

**Q2**: Cowork와 일반 Chat, Claude Code는 어떻게 다른가?
**A2**: Chat은 질의응답, Cowork는 코딩 외 지식 업무를 완주하는 에이전트, Claude Code는 코딩 특화 에이전트다. Cowork는 Claude Code의 능력을 일반 업무로 확장한 형태다.

**Q3**: 컴퓨터 사용(Computer Use)이 모든 플랜에서 되나?
**A3**: 아니다. Pro/Max 전용이고 Team/Enterprise는 미지원이며, 연구 프리뷰 단계다.

## Glossary — 이 리포트에서 쓴 용어

| 약어/용어 | 풀어 쓰기 | 한국어 설명 |
|-----------|----------|----------|
| Cowork | Collaborative Work agent | 코딩 외 지식 업무를 완주하는 Claude의 에이전트 기능 |
| Connector | 커넥터 | Claude가 사용자 앱·서비스에 접근하도록 연동하는 기능 |
| Dispatch | 디스패치 | 모바일에서 데스크톱 컴퓨터를 원격 조작하도록 연결하는 기능 |
| egress | 아웃바운드 트래픽 | 샌드박스 밖으로 나가는 네트워크 통신 |
| MDM | Mobile Device Management | 조직이 기기 기능을 원격 제어하는 관리 체계 |
| VM | Virtual Machine | 코드 실행을 격리하는 가상 머신 |
| Prompt Injection | 프롬프트 인젝션 | 악성 지시문으로 에이전트를 오작동시키는 공격 |

## 출처

1. [Get started with Claude Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) — 2026-07-18 (Tier 0)
2. [Claude Cowork 제품 페이지](https://claude.com/product/cowork) — 2026-07-18 (Tier 0)
3. [Claude Cowork architecture overview](https://support.claude.com/en/articles/14479288-claude-cowork-architecture-overview) — 2026-07-18 (Tier 0)
4. [Cowork on web and mobile: hand off work anywhere](https://claude.com/blog/cowork-web-mobile) — 2026-07-18 (Tier 0)
5. [Use connectors to extend Claude's capabilities](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) — 2026-07-18 (Tier 0)
6. [Let Claude use your computer in Cowork](https://support.claude.com/en/articles/14128542-let-claude-use-your-computer-in-cowork) — 2026-07-18 (Tier 0)
7. [TechCrunch — Coding agent wars spilling into the office](https://techcrunch.com/2026/07/07/the-coding-agent-wars-are-spilling-into-the-rest-of-the-office-claude-cowork/) — 2026-07-18 (Tier 1)
8. [MacRumors — Cowork expands to iPhone and Web](https://www.macrumors.com/2026/07/07/claude-cowork-mobile-web/) — 2026-07-18 (Tier 1)
9. [9to5Mac — Cowork to mobile and web](https://9to5mac.com/2026/07/13/anthropic-expanding-claude-cowork-to-mobile-and-web-details-here/) — 2026-07-18 (Tier 1)
10. [OpenAI — ChatGPT is now a partner for your most ambitious work (ChatGPT Work 발표)](https://openai.com/index/chatgpt-for-your-most-ambitious-work/) — 2026-07-18 (Tier 0)
11. [Simon Willison — First impressions of Claude Cowork](https://simonw.substack.com/p/first-impressions-of-claude-cowork) — 2026-07-18 (독립, 미분류)
12. [Hacker News — Cowork 토론](https://news.ycombinator.com/item?id=46593022) — 2026-07-18 (커뮤니티)
13. [YouTube — Cowork Now On Mobile and Web (How It Works)](https://www.youtube.com/watch?v=kMy46Y8Cruc) — 2026-07-18 (YouTube)
14. [YouTube — Cowork for MOBILE, Master it in 8 Minutes](https://www.youtube.com/watch?v=-ZSmeJUJbiU) — 2026-07-18 (YouTube)
15. [YouTube Shorts — Cowork On Your Phone (Dispatch)](https://www.youtube.com/shorts/zJoLJZ2BqW0) — 2026-07-18 (YouTube)

![Plus Fly’s new Sprites.dev addresses both developer sandboxes and API sandboxes at the same time](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260718/20260718_marketing_architecture_01.webp)
*(Plus Fly’s new Sprites.dev addresses both developer sandboxes and API sandboxes at the same time, 출처: https://simonw.substack.com/p/first-impressions-of-claude-cowork)*


![Screenshot of Claude AI desktop application showing a "Cowork" task interface. Left sidebar shows tabs for "Chat", "Code", and "Cowork" (selected),...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260718/20260718_marketing_person_01.webp)
*(Screenshot of Claude AI desktop application showing a "Cowork" task interface. Left sidebar shows tabs for "Chat", "Code", and "Cowork" (selected),..., 출처: https://simonw.substack.com/p/first-impressions-of-claude-cowork)*


*Tier 분포*: Tier 0 (1차) 7건 / 총 15건 = **47%**. Tier 1 3건. 독립·커뮤니티·YouTube 5건. 커뮤니티·YouTube 수치·사실 주장은 공식·독립 소스와 교차검증된 것만 본문에 채택하고, 미검증분은 정성 인용으로만 사용했다.

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: trend-style-guide v3.1.0 (deep-research, how_to 5-H2 변형). 이모지 0 + R1~R14 적용.*
*생성: 2026-07-18*

<!-- nav-start -->
---

← [이전 2026-07-17](<20260717-AI-심층분석-claude-cowork-모바일웹-확장>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-07-20](<20260720-AI-심층분석-ai-agent-utility-apps>) →
<!-- nav-end -->
