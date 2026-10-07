# Claude Cowork 모바일·웹 확장 — 데스크톱을 못 끄는 모바일 확장을 어떻게 볼 것인가

*📅 2026-07-17*

---

> 작성일: 2026-07-17 | 작성: AI 리서치팀

---

## 1. Executive Summary — 모바일 확장이 아니라 업무 시장 선점으로 읽는다

**Cowork 모바일 확장은 대체가 아니라 접근 경로다.** Anthropic이 2026-05 기준 120만 세션·60만 개 조직을 분석한 결과, Cowork 사용의 90% 이상이 소프트웨어 개발 밖에서 일어났다. 가장 큰 범주는 33.4%의 비즈니스 운영 업무였다.

**상황**: Anthropic이 2026-07-07 Cowork를 웹·모바일 베타로 확장했고, Max 플랜부터 순차 롤아웃한다.
**판단**: 확장의 본질은 이동성이 아니라 업무 접점 선점이며, 데스크톱은 여전히 기능의 중심이다.
**액션**: Pro 1석으로 2주 PoC(Proof of Concept, 개념검증)를 돌려 반복 업무 3종의 시간 절감폭을 측정한다.
**신뢰도**: 높음 — 확인한 핵심 출처 20개, **1차 출처(Tier 0) 9개**(Anthropic 공식 5건·Microsoft 공식 1건·권위 기관 프레임 3건).

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (전기 대비) | 기준/출처 |
|------|------|---------------|----------|
| 비개발 업무 세션 비중 | 90% 이상 | n/a (신규 공개) | 2026-05, [TechCrunch](https://techcrunch.com/2026/07/07/the-coding-agent-wars-are-spilling-into-the-rest-of-the-office-claude-cowork/) |
| 분석 표본 규모 | 120만 세션 / 60만+ 조직 | n/a (신규 공개) | 2026-05, [TechCrunch](https://techcrunch.com/2026/07/07/the-coding-agent-wars-are-spilling-into-the-rest-of-the-office-claude-cowork/) |
| 최소 진입 가격 | $17/월 (Pro 연간) | -83% (2026-01 Max $100 전용 대비) | 2026-07-17, [claude.com/pricing](https://claude.com/pricing) |
| 지원 플랫폼 | 데스크톱 정식 + 웹·모바일 베타 | +2 채널 (2026-07-07) | [claude.com/blog](https://claude.com/blog/cowork-web-mobile) |
| 경쟁사 GA 선행 격차 | 3주 | n/a | [Microsoft 365 Blog](https://www.microsoft.com/en-us/microsoft-365/blog/2026/06/16/copilot-cowork-is-now-generally-available/) |

![Claude Cowork on web and mobile: hand off work anywhere | Claude by Anthropic](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260717/20260717_marketing_key_content_02.webp)
*(Claude Cowork on web and mobile: hand off work anywhere | Claude by Anthropic, 출처: https://claude.com/blog/cowork-web-mobile)*


![Plans & Pricing | Claude by Anthropic](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260717/20260717_marketing_person_01.webp)
*(Plans & Pricing | Claude by Anthropic, 출처: https://claude.com/pricing)*


### Top Takeaways

- **Cowork 사용의 91.3%는 코딩이 아니다**: 비즈니스 운영 33.4%, 콘텐츠 제작 16.4%, 개발 8.7% (2026-05).
- **모바일은 데스크톱을 대체하지 못한다**: 로컬 파일·브라우저 제어는 데스크톱 앱 실행 시에만 작동한다.
- **진입가가 6개월 만에 83% 내려갔다**: Max $100/월 전용에서 Pro $17/월까지 열렸다.
- **경쟁자가 먼저 GA에 도달했다**: Copilot Cowork는 2026-06-16 출시했고, 기반 모델은 Anthropic Opus 4.8이다.
- **감사 추적에 구멍이 있다**: Cowork 활동은 Compliance API에 기록되지 않는다 (Anthropic 공식 명시).

### Key Insights

- **[조직]** 도입 판단의 축은 모델 성능이 아니라 감사 공백을 감수할 업무 범위를 어디까지 그을 것인가다.
- **[산업]** Anthropic과 Microsoft가 같은 모델 위에서 유통 채널로 싸우며, 승부처가 업무 접점으로 옮겨갔다.
- **[패러다임]** AI 도구의 가치 척도가 응답 품질에서 위임 가능한 업무의 폭으로 바뀌었다.

다음 섹션은 제품 스펙·역량·한계·경쟁 위치를 사실 수준에서 확인한다.

---

## 2. 핵심 내용 — 90%가 코딩 밖에서 일어나고, 그 절반이 폰으로 넘어온다

이 섹션은 "Cowork 모바일·웹 확장이 실제로 무엇을 주고 무엇을 주지 않는가"에 답한다.

### 2-1. 제품 개요 — Cowork는 대화가 아니라 위임 인터페이스다

**핵심 한 줄**: 답을 받는 게 아니라 일을 넘긴다.

Cowork는 사용자가 지정한 파일·폴더·연결 도구를 직접 읽고 쓰며 멀티스텝 작업을 자율 실행한다. Anthropic은 이를 "터미널이 필요 없는 Claude Code와 동일한 agentic architecture"로 규정한다. 세션이 Anthropic 서버에서 원격 실행되므로 노트북을 닫아도 작업이 이어진다.

| 항목 | 사양 (2026-07-17 기준) |
|------|----------------------|
| 제품 성격 | 에이전트형 업무 자동화 (Claude Code와 동일 아키텍처) |
| 데스크톱 | macOS · Windows · Linux · ChromeOS — 정식 |
| 웹 · 모바일 | claude.ai · iOS/Android — **베타** (Max 플랜부터 롤아웃) |
| 실행 위치 | Anthropic 서버 원격 실행 (기기 오프라인에도 지속) |
| 접근 조건 | 유료 플랜 전용 (Pro · Max · Team · Enterprise) |
| 연동 범위 | 파일 · 캘린더 · 이메일 · 메신저 · 웹 · 커넥터 · 스킬 |
| 승인 구조 | 사람만 판단 가능한 결정은 사용자 승인 게이트 통과 |

**함의 (So what)**
- **[조직]** 검토 단위를 모델 교체가 아니라 위임할 업무 목록으로 잡는다 — 2026-Q3, 업무팀 리드가 3종 선정.
- **[패러다임]** 이전 가정 "AI는 초안을 준다" → 새 가정 "AI가 완성물을 반납하고 사람은 승인한다".

**지켜볼 것**: Pro·Team 플랜의 웹·모바일 베타 개방 시점.

### 2-2. 핵심 역량·차별점 — 사용 데이터가 코딩 도구라는 정체성을 부정했다

**핵심 한 줄**: Cowork의 90%는 개발자의 것이 아니다.

Anthropic이 2026-05 익명 세션 120만 건을 분석한 결과는 제품 포지셔닝을 뒤집는다. 소프트웨어 개발은 8.7%에 그쳤고, 가장 큰 덩어리는 보고서 취합·체크리스트 작성·스프레드시트 정리 같은 운영 업무였다.

```
Cowork 세션 용도 분포 (2026-05, 120만 세션)

- 기타(재무·법무·영업·마케팅)  ▓▓▓▓░░░░░░ 41.5%
- 비즈니스 프로세스·운영        ▓▓▓░░░░░░░ 33.4%
- 콘텐츠 제작·카피라이팅        ▓▓░░░░░░░░ 16.4%
- 소프트웨어 개발               ▓░░░░░░░░░  8.7%

Bar 1칸 = 10%p · 데이터: Anthropic 세션 분석 (TechCrunch·VentureBeat 보도)
```

VentureBeat는 이를 "가장 큰 엔터프라이즈 기회가 일상 지식노동에 있다"는 신호로 읽는다. 이번 확장이 모바일을 향한 이유가 여기서 드러난다. 지식노동자는 데스크에 붙어 있지 않다.

차별점은 세 축이다. 연속성은 기기 간 세션·파일을 유지하고, 백그라운드 실행은 예약 작업을 새벽에도 돌리며, 승인 게이트는 완전 자율을 막는다.

| 차원 | 2026-01 (데스크톱 출시) | 2026-07 (웹·모바일 확장) | Δ |
|------|------------------------|--------------------------|---|
| 접근 기기 | 데스크톱 단독 | 데스크톱 + 웹 + 모바일 | +2 채널 |
| 최소 플랜 | Max $100/월 | Pro $17/월 (연간) | -83% |
| 실행 지속 | 앱 실행 중에만 | 기기 오프라인에도 원격 지속 | 상시화 |
| 제품 구조 | Chat과 별도 | Chat·Cowork 단일 홈 뷰 통합 | 통합 |
| 성숙도 | research preview | 데스크톱 정식 · 웹/모바일 베타 | 1단계 상승 |

**함의 (So what)**
- **[조직]** PoC 대상을 개발팀이 아니라 재무·영업 지원·마케팅 운영으로 잡는다 — 2026-Q3, 각 팀 리드.
- **[산업]** OpenAI도 Codex를 리포트·스프레드시트로 확장 중이며, 경쟁축이 모델 벤치마크에서 업무 커버리지로 이동했다.
- **[패러다임]** 이전 가정 "에이전트 시장 = 개발자 시장" → 새 가정 "세션의 91.3%는 사무 업무".

**지켜볼 것**: 다음 세션 분석에서 개발 비중이 8.7% 아래로 더 내려가는지.

### 2-3. 실전 활용과 한계 — 데스크톱을 켜두지 않으면 반쪽이 된다

**핵심 한 줄**: 폰은 리모컨이고 본체는 책상에 있다.

Anthropic 공식 헬프센터가 기기별 기능 격차를 명시한다. 작업 시작·조정·재개, 커넥터, 예약 작업은 모든 기기에서 된다. 라이브 아티팩트와 로컬 파일·브라우저 제어는 데스크톱 앱이 실행 중일 때만 작동한다.

| 기능 | 데스크톱 | 웹 | 모바일 |
|------|---------|-----|--------|
| 작업 시작·조정·검토·재개 | 지원 | 지원 | 지원 |
| 커넥터 · 스킬 · 파일 미리보기 | 지원 | 지원 | 지원 |
| 예약 작업 · 프로젝트 | 지원 | 지원 | 지원 |
| 라이브 아티팩트 | 지원 | 미지원 | 미지원 |
| 로컬 파일 접근 | 지원 | 데스크톱 앱 실행 시만 | 데스크톱 앱 실행 시만 |
| 브라우저 · 컴퓨터 제어 | 지원 (research preview) | 미지원 | 미지원 |

MacRumors는 Anthropic이 "완전한 Cowork 경험에는 여전히 데스크톱이 최적"이라고 밝힌 대목을 인용한다. 이번 확장의 실체는 원격 모니터링·승인 경로 추가다. 가격은 모든 유료 플랜이 동일 기능을 포함하고 사용량 한도만 차등화된다.

| 플랜 | 가격 (2026-07-17 기준) | Cowork |
|------|----------------------|--------|
| Free | $0 | 미포함 |
| Pro | $17/월(연간) · $20/월(월간) | 포함 |
| Max 5x/20x | $100~200/월 | 포함 (한도 확대) |
| Team 표준석 | $20/석/월(연간) · $25(월간) | 포함 + SSO·감사 로그 |
| Enterprise | API 요금 + $20/석 | 포함 + 부서별 권한 관리 |

한계는 네 갈래로 확인된다.

- **감사 공백**: Anthropic은 "Cowork 활동이 현재 Compliance API에 기록되지 않는다"고 공식 명시한다. 규제 산업에서 이 한 줄이 결재를 막는다.
- **보안 설계**: Hacker News 스레드는 로컬 샌드박스를 인정하면서도 DNS 터널링 유출과 프롬프트 주입에 의한 파일 조작을 반복 지적했다. 커뮤니티 정성 신호로만 인용한다.
- **실행 완결성**: 핸즈온 데모에서 전사본 320편 폴더를 지정했으나 40편만 분석하는 미완성 실행이 관찰됐다. 독립 리뷰는 응답 지연·한도 조기 소진·Windows 크래시도 지적한다.
- **대응**: 민감 데이터 폴더를 접근 범위에서 분리하고, 산출물 전수 검증 SOP(Standard Operating Procedure, 표준 운영 절차)로 오류 유출을 막는다.

**함의 (So what)**
- **[조직]** 데스크톱 상시 가동 정책과 접근 폴더 화이트리스트를 먼저 정한다 — 2026-Q3, 정보보안 담당.
- **[패러다임]** 이전 가정 "클라우드 에이전트는 기기 독립적" → 새 가정 "로컬 권한이 필요한 순간 기기 종속이 되살아난다".

**지켜볼 것**: Compliance API에 Cowork 활동이 반영되는 시점.

### 2-4. 경쟁 포지셔닝 — Copilot Cowork가 3주 먼저 GA에 도달했다

**핵심 한 줄**: 같은 모델 위에서 유통망이 싸운다.

Microsoft는 2026-06-16 Copilot Cowork를 전세계 정식 출시(GA, General Availability)했다. Anthropic의 웹·모바일 베타보다 3주 빠르다. 그런데 이 제품의 기반 모델은 정작 Anthropic Opus 4.8·Sonnet 4.6이다. Microsoft는 비용 최적화용 자체 모델 "Cowork 1"을 예고했다.

| 차원 | Claude Cowork | Copilot Cowork |
|------|--------------|----------------|
| 가용성 | 데스크톱 정식 · 웹/모바일 베타 (2026-07-07) | 전세계 GA (2026-06-16) |
| 기반 모델 | Claude (자사) | Anthropic Opus 4.8 · Sonnet 4.6 (+GPT-5.5) |
| 과금 | 플랜 정액 ($17~200/월, 석당 $20~125) | M365 라이선스 + Copilot Credits 종량 |
| 비용 주장 | 정액이라 예측 가능 | 자사 테스트 기준 30~40% 저렴 (주장) |
| 감사·거버넌스 | SSO·감사 로그. **Compliance API 미반영** | 감사 로그·DSPM·eDiscovery·Insider Risk |
| 로컬 제어 | 로컬 파일·브라우저·컴퓨터 제어 (데스크톱) | 클라우드 호스팅, M365 데이터 경계 중심 |

비용 비교 수치는 Microsoft 자체 테스트 주장이며 독립 검증이 확인되지 않았다. 정액제와 종량제는 사용량 패턴에 따라 우열이 뒤집히므로 자사 워크로드로 재측정해야 한다.

**함의 (So what)**
- **[조직]** M365 사용 조직은 Copilot Cowork를 기본선에 두고 Claude Cowork를 로컬 파일 특화로 병행 검토한다 — 2026-Q3, IT 기획.
- **[산업]** Anthropic이 모델 공급자이자 애플리케이션 경쟁자인 이중 위치에 섰고, Cowork 1 계획은 Microsoft가 이 의존을 끊으려는 신호다.

**왜 진짜 중요한가**
같은 이름의 제품이 같은 모델 위에서 3주 간격으로 붙었다는 사실은 이 카테고리의 차별점이 모델이 아님을 증명한다. 경쟁은 누가 사용자의 파일·캘린더·메일에 이미 앉아 있느냐로 결정된다. 그래서 Anthropic은 모바일로 접점을 늘렸고, Microsoft는 M365 안에 이미 앉아 있다. 모델을 잘 만드는 회사가 업무 시장을 가져간다는 가정이 깨지는 지점이다.

다음 섹션은 이 변화가 조직·산업·기술 패러다임에 무엇을 의미하는지 본다.

---

## 3. 인사이트 — 도구 선택이 아니라 업무 경계 재설계로 다룬다

이 섹션은 "이 확장이 우리 조직·산업·기술 패러다임에 무엇을 의미하는가"에 답한다.

### 3-1. 조직 차원 — 감사 공백을 감수할 업무 범위부터 그린다

HBR은 생성형 AI 도입을 기술 질문이 아니라 운영 모델 질문으로 다루라고 요구한다. 이 프레임에 따르면 결정 순서가 뒤바뀐다. 모델 성능 비교가 아니라 "어떤 업무를 감사 로그 없이 넘길 것인가"가 첫 질문이 된다.

1차 후보는 세션 분포가 알려준다. 운영과 콘텐츠 제작이 절반을 차지하고 대체로 사내 비민감 데이터로 완결된다. 반대로 인사·재무 원장·계약 원본처럼 유출 시 회복이 불가능한 데이터는 접근 범위 밖에 둔다. 비용도 재계산이 필요하다. 정액 $17~20/월은 싸지만 한도 소진과 데스크톱 상시 가동이라는 숨은 비용이 붙으므로, TCO(Total Cost of Ownership, 총소유비용)에 검증 인건비를 넣는다.

- **[조직]** Pro 1석으로 반복 업무 3종 2주 PoC를 돌린다 — 2026-Q3, 업무팀 리드, KPI는 건당 처리시간 -50%.
- **[조직]** 접근 폴더 화이트리스트와 금지 데이터 목록을 문서화한다 — 2026-Q3, 정보보안 담당.
- **[조직]** 산출물 전수 검증 SOP를 만들어 사람 검수 없는 대외 발송을 금지한다.

### 3-2. 산업 차원 — 접점 소유자가 모델 소유자를 이긴다

Gartner의 Hype Cycle 프레임으로 보면 이 카테고리는 과열기 한복판이다. 근거는 셋이다. 6개월 만에 3채널로 확장됐고, 최소 가격이 83% 내려갔으며, 경쟁 제품이 3주 간격으로 GA에 도달했다. 채택률보다 출시 속도가 빠른 국면이 과열기의 정의다.

| 단계 | 위치 |
|------|------|
| 태동기 | 모바일 네이티브 에이전트 UX |
| 과열기 | **지연 실행 업무 에이전트 (Cowork·Copilot Cowork)** ← 현재 |
| 환멸기 | (해당 없음) |
| 회복기 | 코딩 에이전트 (Claude Code·Codex) |
| 안정기 | (18~24개월 후 예상) |

더 중요한 신호는 Microsoft가 Anthropic 모델로 Anthropic과 경쟁한다는 사실이다. 모델은 부품이 됐고 차별화는 배급망으로 옮겨갔다. TechCrunch는 두 회사가 "챗봇 품질이 아니라 일이 벌어지는 공간을 누가 소유하느냐"에 베팅한다고 정리한다.

- **[산업]** Anthropic은 Claude Tag(Slack 통합)·모바일로 접점을 넓히고 Microsoft는 M365 안에서 방어한다. 유통 채널 없는 순수 모델 회사는 이 카테고리에서 마진을 잃는다.
- **[산업]** OpenAI Codex까지 3사가 같은 지점에서 충돌했고, 국내 SaaS는 커넥터 제공자로 붙거나 대체당하는 갈림길에 섰다.

### 3-3. 패러다임 차원 — 척도가 응답 품질에서 위임 폭으로 바뀌었다

세션의 91.3%가 코딩 밖에 있다는 데이터는 단순 통계가 아니다. AI 도구를 평가하던 축 자체가 무효화됐다. 벤치마크 점수는 이 90%의 업무에서 무엇도 예측하지 못한다. 재무 마감 대사를 끝냈는지, 전사본 320편을 실제로 다 읽었는지가 평가 기준이 된다.

동시에 모바일 확장의 한계가 반대 방향의 진실을 드러낸다. 로컬 파일 권한이 필요한 순간 데스크톱이 다시 필수가 됐다. 자율성은 권한의 함수지 위치의 함수가 아니다.

| 폐기된 가정 | 새 가정 |
|------------|---------|
| "AI 도구의 가치는 응답 품질이 결정한다" | "가치는 위임 가능한 업무의 폭이 결정한다" |
| "에이전트 시장은 개발자 시장이다" | "세션의 91.3%는 사무 업무다" |
| "클라우드 실행이면 기기에서 자유롭다" | "로컬 권한이 필요하면 기기 종속이 돌아온다" |
| "좋은 모델을 가진 회사가 시장을 갖는다" | "업무 접점을 가진 회사가 시장을 갖는다" |

- **[패러다임]** 이전 가정 "도입 성과는 모델 벤치마크로 예측된다" → 새 가정 "성과는 업무 커버리지와 검증 비용으로 예측된다".

### 3-4. 권위 인용 (Founder Quote)

> **Armmand Hosseini (Ramp, Customer Success)** · 2026-07-07 · [Anthropic 공식 블로그](https://claude.com/blog/cowork-web-mobile)
>
> "I built a dashboard to track my clients while traveling. I started on my laptop and picked the session up on my phone while waiting for my bag to come out. It just held the thread."
>
> *이동 중에 고객 추적 대시보드를 만들었다. 노트북에서 시작해 수하물을 기다리며 폰에서 세션을 이어받았다. 맥락이 그대로 유지됐다.*
>
> 컨텍스트: 벤더가 고른 사례라 편향이 있으나, 확장의 가치 제안이 새 기능이 아니라 세션 연속성임을 정확히 보여준다. 이 증언이 성립하는 범위는 로컬 파일이 필요 없는 작업까지다.

**왜 진짜 중요한가**
세 계층이 같은 방향을 가리킨다. 조직은 감사 공백 때문에 업무 경계를 다시 그어야 하고, 산업은 경쟁축을 모델에서 접점으로 옮겼으며, 패러다임은 평가 척도를 응답 품질에서 위임 폭으로 바꿨다. 따로 보면 제품 뉴스 하나지만 같이 보면 AI 도입 의사결정의 문법이 바뀌었다는 결론이 나온다. 모델을 고르는 회의는 이제 업무를 고르는 회의로 대체된다.

다음 섹션은 시점별 전망과 행동 계획을 본다.

---

## 4. 향후 전망 — 90일 안에 위임 업무 3종을 확정한다

이 섹션은 "어느 시점에 무엇이 펼쳐지고 우리 조직이 어떻게 대응할지"에 답한다. McKinsey의 Three Horizons 프레임으로 시간 축을 분리한다.

### 4-1. Three Horizons 전망 (Predictions Calibration)

| Horizon | 기간 | 전망 | 검증 시점·기각 조건 |
|---------|------|------|---------------------|
| **H1 (단기)** | ~2026-12 | [전망] 웹·모바일 베타가 Pro·Team 전 플랜으로 개방되고 GA로 승격된다 (가능성 높음, >60%) | 2026-12-31 / Max 외 플랜 미개방이면 기각 |
| **H1 (단기)** | ~2026-10 | [전망] Compliance API에 Cowork 활동 기록이 추가된다 (시나리오, <60%) | 2026-10-31 / 헬프센터 문구 유지 시 기각 |
| **H2 (중기)** | 2027~2028 | [전망] Microsoft가 Cowork 1을 투입해 Anthropic 모델 의존을 50% 아래로 낮춘다 (가능성 높음, >60%) | 2027-12-31 / Opus 기반 유지 공지 시 기각 |
| **H2 (중기)** | 2027~2028 | [추론] 지연 실행 에이전트가 환멸기에 진입하고 감사·검증 역량을 갖춘 제품만 남는다 (시나리오, <60%) | 2028-06-30 / 채택률 상승 지속 시 기각 |
| **H3 (장기)** | 2029~2031 | [추론] 업무 위임 비율이 KPI로 관리되고 사람 역할이 실행에서 승인·검증으로 이동한다 (시나리오, <60%) | 2031-12-31 / 검증 인건비가 절감액을 넘으면 기각 |

### 4-2. 리스크와 대응

| 리스크 | 등급 | 대응 |
|--------|------|------|
| Compliance API 미기록으로 감사 추적 불가 | 높음 | 규제 데이터 접근 범위 분리. Enterprise 감사 로그로 부분 보완 |
| 프롬프트 주입·DNS 터널링 데이터 유출 | 높음 | 폴더 화이트리스트 강제. 외부 문서 입력 시 승인 게이트 필수 |
| 미완성 실행·환각에 따른 산출물 오류 | 중간 | 전수 검증 SOP. 대외 발송물 사람 검수 의무화 |
| 데스크톱 상시 가동 요구 | 중간 | 로컬 파일 불요 업무부터 모바일화 |
| 정액 한도 소진에 따른 실효 비용 상승 | 중간 | 2026-08-05 한도 2배 기간에 실사용량 측정 후 플랜 확정 |
| 벤더 종속 심화 (모델·앱 동시 의존) | 낮음 | Copilot Cowork 병행 PoC로 대체 경로 확보 |

### 4-3. 행동 등급 (Now / Next / Later)

| 등급 | 액션 | 담당자 | 일정 | KPI / 기각 조건 |
|------|------|--------|------|-----------------|
| **Now (이번 분기)** | Pro 1석으로 반복 업무 3종 2주 PoC 실행 | 업무팀 리드 | 2026-08-15 | 건당 처리시간 -50% 미달 시 확대 보류 |
| **Now (이번 분기)** | 한도 2배 기간에 실사용량 측정 | 업무팀 리드 | 2026-08-05 | 측정 실패 시 플랜 결정 연기 |
| **Now (이번 분기)** | 접근 폴더 화이트리스트·금지 데이터 목록 문서화 | 정보보안 담당 | 2026-08-31 | 문서 미승인 시 PoC 중단 |
| **Next (3~6개월)** | Copilot Cowork 병행 PoC로 비용·감사 비교 | IT 기획 | 2026-Q4 | 30~40% 절감 주장 재현 여부 |
| **Next (3~6개월)** | 산출물 검증 SOP 수립 및 팀 교육 | 업무팀 리드 | 2026-Q4 | 오류 유출 건수 0 |
| **Later (6개월+)** | Compliance API 반영 추적 후 규제 업무 확대 검토 | 정보보안 담당 | 2027-Q1 | 미반영 시 확대 보류 |

### 4-4. 행동 요청 (CTA)

- **의사결정 필요 사항**: Pro 1석 PoC 예산(월 $20 이하) 승인 여부. 판단 기준은 반복 업무 3종의 건당 처리시간 50% 절감 달성 여부다.
- **다음 단계**: 위임 후보 업무 3종 선정 + 접근 폴더 화이트리스트 초안 | 책임자: 업무팀 리드·정보보안 담당 | 일정: 2026-08-15.
- **후속 보고 시점**: 2026-09-01 (PoC 결과 + 한도 실측치 + Copilot 비교 계획).

### 4-5. 지난 분기 예측 회고

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 4-1의 H1 전망 2건(전 플랜 GA 승격 · Compliance API 반영)에 대한 회고 표를 추가한다.

---

## Appendix

### A-1. 소스별 상세 관찰

- **Anthropic 공식 (Tier 0, 5건)**: 제품 페이지·헬프센터 2건·블로그·가격 페이지. 기능 격차와 Compliance API 한계를 벤더 스스로 명시한 점이 특이하다.
- **Microsoft 공식 (Tier 0, 1건)**: Copilot Cowork GA 발표. 기반 모델·비용 주장·컴플라이언스 스택·Cowork 1 계획이 이 문서에서 확인된다.
- **Tier 1 미디어 (4건)**: TechCrunch·VentureBeat는 세션 분석 해석에, 9to5Mac·MacRumors는 iOS 제약과 데스크톱 우위 인용에 기여했다.
- **Tier 2 전문 미디어 (3건)**: TestingCatalog·The Decoder·WinBuzzer가 플랫폼 기능 격차와 롤아웃 순서를 교차 확인했다. The Decoder는 Chat·Cowork 통합 방향도 짚었다.
- **Tier 3 커뮤니티·영상 (4건)**: 보안 우려와 실행 완결성 문제의 정성 신호로만 사용했다. 수치 주장은 본문에 채택하지 않았다.

### A-2. 사용 데이터 원본 수치 (2026-05, 120만 세션 / 60만+ 조직)

| 범주 | 비중 | 대표 작업 |
|------|------|----------|
| 비즈니스 프로세스·운영 | 33.4% | 분기 대사, 편차 리포트, 온보딩 체크리스트, 스프레드시트 정리 |
| 콘텐츠 제작·카피라이팅 | 16.4% | 계약서 분석, 고객 덱 제작, 제안서·소셜 초안 |
| 소프트웨어 개발 | 8.7% | 코드 작성·리뷰 |
| 기타 (재무·법무·영업·마케팅) | 41.5% | 경비 대사, 메모 작성, 프레젠테이션 |

### A-3. 커뮤니티 정성 신호 (수치 미채택)

- **긍정**: 3일 걸리던 채용 검토를 30분으로 단축한 사례, 영상 편집·복잡 데이터 분석 자동화 증언. 비프로그래머에게 Claude Code 역량을 열었다는 평가.
- **부정**: 반복되는 신기능 출시 대비 실제 정착도에 대한 회의론, 브라우저 확장 부재, 복잡한 서드파티 연동 미흡, 파일시스템 손상 사례.
- **판단**: 두 방향 모두 표본이 자기선택된 얼리어답터라 일반화하지 않는다. PoC 자체 측정치로 대체한다.

### A-4. 예상 Q&A

**Q1**: 데스크톱 없이 모바일만으로 도입 가능한가?
**A1**: 로컬 파일이 필요 없는 업무에 한해 가능하다. 파일·브라우저·컴퓨터 제어가 필요하면 데스크톱 앱이 켜져 있어야 한다.

**Q2**: Copilot Cowork가 30~40% 저렴하다는 주장을 믿어도 되나?
**A2**: Microsoft 자체 테스트 주장이며 독립 검증이 확인되지 않았다. 정액제와 종량제는 사용량에 따라 우열이 뒤집히므로 자사 워크로드로 재측정한다.

**Q3**: 규제 산업에서 지금 도입해도 되나?
**A3**: 권장하지 않는다. Cowork 활동이 Compliance API에 기록되지 않으므로 감사 추적이 성립하지 않는다.

**Q4**: 개발팀부터 도입하는 게 맞나?
**A4**: 데이터는 반대를 가리킨다. 세션의 8.7%만 소프트웨어 개발이며 절감 여지는 운영·콘텐츠 제작에 있다.

**Q5**: 한도 2배 프로모션이 끝나면 어떻게 되나?
**A5**: 2026-08-05 종료 후 기본 한도로 돌아간다. 그전에 실사용량을 측정해 플랜 등급을 확정한다.

**Q6**: Chat에서 쓰던 메모리가 Cowork로 넘어가나?
**A6**: 넘어가지 않는다. 다만 Cowork 안의 프로젝트 단위로는 메모리가 유지된다.

## Glossary — 이 리포트에서 쓴 용어

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| GA | General Availability | 정식 출시. 베타를 지나 전체 사용자에게 공급되는 단계 |
| PoC | Proof of Concept | 개념검증. 소규모로 실효성을 확인하는 시험 도입 |
| SOP | Standard Operating Procedure | 표준 운영 절차 |
| TCO | Total Cost of Ownership | 총소유비용. 도입가 외 운영·검증 비용 포함 |
| SSO | Single Sign-On | 통합 인증. 한 번 로그인으로 여러 서비스 접근 |
| DSPM | Data Security Posture Management | 데이터 보안 상태 관리 |
| eDiscovery | Electronic Discovery | 전자 증거 개시. 법적 분쟁 시 전자 기록 수집 |
| agentic architecture | — | 모델이 계획·도구 호출·실행을 스스로 반복하는 구조 |
| 프롬프트 주입 | Prompt Injection | 외부 문서에 숨긴 지시로 모델 행동을 탈취하는 공격 |
| lethal trifecta | — | 데이터 접근·명령 실행·외부 통신이 동시 성립할 때의 위험 조합 |

## 출처

1. [Claude Cowork — 공식 제품 페이지](https://claude.com/product/cowork) — 2026-07-17 확인 (Tier 0)
2. [Get started with Claude Cowork — Claude Help Center](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) — 2026-07-17 확인 (Tier 0)
3. [Claude Cowork on web and mobile: hand off work anywhere — Anthropic 공식 블로그](https://claude.com/blog/cowork-web-mobile) — 2026-07-07 (Tier 0)
4. [Use Claude Cowork on web, desktop, and mobile — Claude Help Center](https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile) — 2026-07-17 확인 (Tier 0)
5. [Plans & Pricing — Claude by Anthropic](https://claude.com/pricing) — 2026-07-17 확인 (Tier 0)
6. [Copilot Cowork is now generally available — Microsoft 365 Blog](https://www.microsoft.com/en-us/microsoft-365/blog/2026/06/16/copilot-cowork-is-now-generally-available/) — 2026-06-16 (Tier 0)
7. [Gartner Hype Cycle Research Methodology](https://www.gartner.com/en/research/methodologies/gartner-hype-cycle) — 성숙도 프레임 참조 (Tier 0)
8. [McKinsey — Three Horizons of Growth](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/enduring-ideas-the-three-horizons-of-growth) — 시간 축 프레임 참조 (Tier 0)
9. [HBR — The Gen AI Playbook for Organizations](https://hbr.org/2025/11/the-gen-ai-playbook-for-organizations) — 조직 함의 프레임 참조 (Tier 0)
10. [The coding agent wars are spilling into the rest of the office: Claude Cowork — TechCrunch](https://techcrunch.com/2026/07/07/the-coding-agent-wars-are-spilling-into-the-rest-of-the-office-claude-cowork/) — 2026-07-07 (Tier 1)
11. [Anthropic brings Claude Cowork to mobile and web as usage data shows most users aren't coding — VentureBeat](https://venturebeat.com/technology/anthropic-brings-claude-cowork-to-mobile-and-web-as-usage-data-shows-most-users-arent-coding) — 2026-07 (Tier 1)
12. [Anthropic expanding Claude Cowork to mobile and web — 9to5Mac](https://9to5mac.com/2026/07/13/anthropic-expanding-claude-cowork-to-mobile-and-web-details-here/) — 2026-07-13 (Tier 1)
13. [Claude Cowork Expands to iPhone and the Web — MacRumors](https://www.macrumors.com/2026/07/07/claude-cowork-mobile-web/) — 2026-07-07 (Tier 1)
14. [Anthropic brings Claude Cowork to web and mobile for Max users — TestingCatalog](https://www.testingcatalog.com/anthropic-brings-claude-cowork-to-web-and-mobile-for-web-and-mobile-for-max-users/) — 2026-07 (Tier 2)
15. [Anthropic's Claude Cowork AI agent is now available on mobile and web — The Decoder](https://the-decoder.com/anthropics-claude-cowork-ai-agent-is-now-available-on-mobile-and-web/) — 2026-07 (Tier 2)
16. [Anthropic Opens Claude Cowork Beta to Mobile and Web — WinBuzzer](https://winbuzzer.com/2026/07/08/anthropic-opens-claude-cowork-beta-to-mobile-and-web-xcxwbn/) — 2026-07-08 (Tier 2)
17. [Cowork: Claude Code for the rest of your work — Hacker News](https://news.ycombinator.com/item?id=46593022) — 정성 신호 (Tier 3)
18. [First impressions of Claude Cowork — Hacker News](https://news.ycombinator.com/item?id=46612919) — 정성 신호 (Tier 3)
19. [Claude Cowork Lightning Demo for Business Users — YouTube](https://www.youtube.com/watch?v=_nH1fc9HBSA) — 실동작 정성 신호 (Tier 3)
20. [Claude Cowork Honest Review 2026 — YouTube](https://www.youtube.com/watch?v=Hqwwun2qR2E) — 실동작 정성 신호 (Tier 3)

![With Claude Cowork, you can start a task at your desk, check in on it from your phone, and get a polished deck, document, or spreadsheet for review...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260717/20260717_marketing_key_content_01.webp)
*(With Claude Cowork, you can start a task at your desk, check in on it from your phone, and get a polished deck, document, or spreadsheet for review..., 출처: https://claude.com/product/cowork)*


![Leaders can’t afford to take a “wait and see” approach to adopting generative AI. They need a plan for applying it differently than others in the v...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260717/20260717_marketing_person_02.webp)
*(Leaders can’t afford to take a “wait and see” approach to adopting generative AI. They need a plan for applying it differently than others in the v..., 출처: https://hbr.org/2025/11/the-gen-ai-playbook-for-organizations)*


*Tier 분포*: Tier 0 (1차) 9건 / 총 20건 = **45%**. Tier 1 4건 (20%). Tier 2 3건 (15%). Tier 3 4건 (**20%**).

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: trend-style-guide v3.1.0 (deep-research). 4개 H2 구조 + 이모지 0 + R1~R14 강제.*
*생성: 2026-07-17*

<!-- nav-start -->
---

← [이전 2026-07-15](<20260715-AI-심층분석-mesh-llm-mesh-agent>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-07-18](<20260718-AI-심층분석-claude-모바일-앱의-cowork-기능동작활용법>) →
<!-- nav-end -->
