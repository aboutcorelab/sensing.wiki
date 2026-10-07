# AI는 일을 통째로 빼앗지 않는다, 업무를 쪼개 다시 배분한다

*📅 2026-06-10*

---

> 작성일: 2026-06-10 | 작성: AI 리서치팀

---

## 1. Executive Summary

**AI는 일자리가 아니라 업무 단위를 재배치한다.** 통째 대체보다 직무를 구성하는 업무(task)가 쪼개져 사람과 기계 사이에 다시 나뉘는 중이며, McKinsey는 현재 기술이 직원 업무 시간의 60~70%를 자동화할 잠재력을 가진다고 본다([McKinsey](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/the-economic-potential-of-generative-ai-the-next-productivity-frontier)).

**상황**: 조직의 78%가 AI를 한 개 이상 기능에 도입했지만, 기업 생성형 AI 파일럿의 95%는 손익에 잡히는 성과를 내지 못한다.
**판단**: 도입 자체가 아니라 "어떤 업무를 어떻게 재배치하는가"가 성과를 가르며, 운영 방식을 바꾸지 않은 도입은 비용만 남긴다.
**액션**: 직무가 아니라 업무를 단위로 쪼개 자동화/증강 후보를 분류하고, 검증·책임 동선을 먼저 설계한다.
**신뢰도**: 높음 — 확인한 핵심 출처 20개, 1차 출처 4개(McKinsey·WEF·Stanford HAI·Microsoft 등 권위 기관 포함).

### 한눈에 보는 핵심 지표

| 지표 | 수치 | Δ (전기 대비) | 기준/출처 |
|------|------|---------------|----------|
| AI 1개 이상 기능 도입 조직 | 78% | +6%p (2024 초 대비) | 2025, [McKinsey](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/superagency-in-the-workplace-empowering-people-to-unlock-ais-full-potential-at-work) |
| 손익 성과 못 낸 기업 생성형 AI 파일럿 | 95% | n/a (첫 측정) | 2025, [MIT NANDA](https://mlq.ai/media/quarterly_decks/v0.1_State_of_AI_in_Business_2025_Report.pdf) |
| AI-스킬 임금 프리미엄 | 56% | +31%p (전년 25%) | 2025, [PwC](https://www.pwc.com/gx/en/news-room/press-releases/2025/ai-linked-to-a-fourfold-increase-in-productivity-growth.html) |
| 22~25세 청년 고용 변화(AI 노출 직군) | -13% | 3년 누적(ChatGPT 이후) | 2025, [Stanford/Fortune](https://fortune.com/2025/08/26/stanford-ai-entry-level-jobs-gen-z-erik-brynjolfsson/) |
| 2030년 순 일자리 변화 | +78M | 창출 170M / 소멸 92M | 2025, [WEF](https://www.weforum.org/stories/2025/01/future-of-jobs-report-2025-jobs-of-the-future-and-the-skills-you-need-to-get-them/) |
| AI 에이전트 도입 단계(실험→확장) | 62%→23% | 확장은 실험의 1/3 수준 | 2025, [McKinsey](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/superagency-in-the-workplace-empowering-people-to-unlock-ais-full-potential-at-work) |

![A young woman in front of a computer screen](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260610/20260610_marketing_key_content_01.webp)
*(A young woman in front of a computer screen, 출처: https://fortune.com/2025/08/26/stanford-ai-entry-level-jobs-gen-z-erik-brynjolfsson/)*


(이 표 수치는 본문에서 재인용 금지)

### Top Takeaways

- **대체가 아니라 재배치다**: 직무 전체가 사라지는 게 아니라 업무가 쪼개져 사람과 AI에 다시 나뉜다([McKinsey MGI](https://www.mckinsey.com/mgi/our-research/generative-ai-and-the-future-of-work-in-america)).
- **도입률과 성과는 별개다**: 78% 도입에도 파일럿 95%가 ROI 실패, 원인은 모델이 아니라 워크플로우 정렬이다([MIT NANDA 2025](https://mlq.ai/media/quarterly_decks/v0.1_State_of_AI_in_Business_2025_Report.pdf)).
- **증강이 자동화를 앞선다**: Claude.ai 대화의 52%가 증강, 45%가 자동화로 사람 곁의 보조가 우세하다([Anthropic Economic Index](https://www.anthropic.com/research/anthropic-economic-index-january-2026-report)).
- **충격은 신입에 먼저 온다**: AI 노출 직군 22~25세 고용 13% 감소, 동시에 경력자 고용은 유지된다([Stanford](https://fortune.com/2025/08/26/stanford-ai-entry-level-jobs-gen-z-erik-brynjolfsson/)).

![Figure 1.6: AUI concentration around the world and within the US in this and the prior report.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260610/20260610_marketing_key_content_02.webp)
*(Figure 1.6: AUI concentration around the world and within the US in this and the prior report., 출처: https://www.anthropic.com/research/anthropic-economic-index-january-2026-report)*


![Figure 3.1: Share of work use of Claude.ai globally.](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260610/20260610_marketing_person_01.webp)
*(Figure 3.1: Share of work use of Claude.ai globally., 출처: https://www.anthropic.com/research/anthropic-economic-index-january-2026-report)*


### Key Insights

- **[조직]** AI 성과는 도구 구매가 아니라 업무 분해·검증 동선 재설계에서 나온다.
- **[산업]** AI 노출 산업의 직원당 매출 성장률이 비노출 대비 3배로, 격차가 기업·직군 단위로 벌어진다([PwC](https://www.pwc.com/gx/en/services/ai/ai-jobs-barometer.html)).
- **[패러다임]** "기계가 일자리를 가져간다"에서 "기계가 업무를 가져가고 사람은 판단·검증으로 이동한다"로 노동의 정의가 바뀐다.

다음 섹션은 이 재배치가 현장에서 실제로 어떻게 나타나는지 데이터로 본다.

---

## 2. 핵심 내용 — 업무 단위로 쪼개 봐야 변화가 보인다

이 섹션은 "AI가 일하는 방식을 정확히 어떻게 바꾸는가"에 답한다. 일반론 대신 도입 실증·재배치 메커니즘·직무 이동·반론의 4축으로 쪼개 본다.

### 2-1. 도입은 폭발했지만 성과는 양극화됐다

**핵심 한 줄**: 도입률은 신호가 아니다, 성과는 운영 재설계가 가른다.

2025년 기준 조직의 78%가 최소 한 개 기능에서 AI를 쓰고, 71%는 생성형 AI를 정기적으로 운용한다([McKinsey](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/superagency-in-the-workplace-empowering-people-to-unlock-ais-full-potential-at-work)). 그런데 MIT NANDA가 150건 인터뷰·350명 설문·300건 배포를 분석한 결과, 기업 생성형 AI 파일럿의 95%는 손익에 잡히는 성과를 내지 못했다. 300~400억 달러가 투입됐지만 대부분은 P&L에 흔적을 남기지 못했다([MIT NANDA](https://mlq.ai/media/quarterly_decks/v0.1_State_of_AI_in_Business_2025_Report.pdf)).

원인은 모델 성능이 아니다. MIT는 깨지기 쉬운 워크플로우, 약한 맥락 학습, 일상 업무와의 부정합을 지목한다. McKinsey는 같은 현상을 "AI 시어터(AI theater)"로 부른다. 운영 모델을 다시 짜지 않은 채 도입 시늉만 내는 상태다([McKinsey](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/superagency-in-the-workplace-empowering-people-to-unlock-ais-full-potential-at-work)). 예산은 영업·마케팅에 절반 넘게 몰리지만, 실제 ROI는 백오피스 자동화에서 가장 크게 나왔다는 역설도 같이 관찰된다.

생산성 수치 자체도 인식과 실측이 갈린다. PwC는 AI 노출 산업의 생산성 성장률이 2022년 이후 거의 4배로 뛰었다고 본다(7%→27%)([PwC](https://www.pwc.com/gx/en/news-room/press-releases/2025/ai-linked-to-a-fourfold-increase-in-productivity-growth.html)). 반면 코딩 영역의 통제 실험에서는 개발자가 AI 사용 시 작업을 19% 더 오래 했는데도 스스로는 20% 빨라졌다고 느꼈다. 조직 단위 실측 생산성 향상은 약 10%로 수렴한다([METR/종합](https://philippdubach.com/posts/93-of-developers-use-ai-coding-tools.-productivity-hasnt-moved./)).

![Exhibit showing coding is 25-35% of the software development lifecycle with developers writing code only 52 minutes per day, meaning even a 100% co...](https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20260610/20260610_marketing_architecture_01.webp)
*(Exhibit showing coding is 25-35% of the software development lifecycle with developers writing code only 52 minutes per day, meaning even a 100% co..., 출처: https://philippdubach.com/posts/93-of-developers-use-ai-coding-tools.-productivity-hasnt-moved./)*


```
도입 → 성과 전환 (2025)
- AI 1개+ 기능 도입 조직  ▓▓▓▓▓▓▓▓░░ 78%
- 정기적 생성형 AI 운용    ▓▓▓▓▓▓▓░░░ 71%
- 에이전트 실험            ▓▓▓▓▓▓░░░░ 62%
- 에이전트 확장(스케일)    ▓▓░░░░░░░░ 23%
- 손익 성과 낸 파일럿       ▓░░░░░░░░░ 5%
```

**함의 (So what)**
- **[조직]** 도입률을 KPI로 삼으면 95% 함정에 빠진다. 분기 단위로 "업무 재설계 완료 비율"을 지표화하고 운영 책임자(COO/현업 리드)가 소유한다.
- **[산업]** AI 노출 산업의 직원당 매출 성장이 비노출 대비 3배로, 업종 간 격차가 구조화된다([PwC](https://www.pwc.com/gx/en/services/ai/ai-jobs-barometer.html)).
- **[패러다임]** "도입했다 = 성과가 난다"는 가정이 깨졌다. 성과는 도구가 아니라 워크플로우 정렬의 함수다.

**지켜볼 것**: 에이전트 실험(62%)→확장(23%) 간극이 좁혀지는 속도, 그리고 ROI 측정 기준이 "도입률"에서 "P&L 기여"로 이동하는지.

### 2-2. 핵심은 자동화가 아니라 업무 단위 재배치다

**핵심 한 줄**: 일은 직무가 아니라 업무로 쪼개져 사람과 기계에 다시 나뉜다.

McKinsey의 핵심 프레임은 "직무 대체"가 아니라 "업무 자동화"다. 한 직무는 수십 개 업무로 구성되고, AI는 그중 일부를 가져간다([McKinsey MGI](https://www.mckinsey.com/mgi/our-research/generative-ai-and-the-future-of-work-in-america)). 그래서 같은 직무라도 어떤 업무가 많은지에 따라 충격이 갈린다. WEF는 데이터화·정형화된(codified) 지식 업무일수록 더 빨리 대체된다고 본다([WEF](https://www.weforum.org/stories/2025/08/ai-jobs-replacement-data-careers/)).

이 재배치는 두 갈래로 나뉜다. 증강(augmentation)은 사람이 일하고 AI가 곁에서 돕는 방식, 자동화(automation)는 AI가 업무를 위임받아 처리하는 방식이다. Anthropic의 Economic Index는 Claude.ai 대화의 52%가 증강, 45%가 자동화라고 보고한다. 그런데 API 트래픽에서는 정반대로 77%가 자동화, 12%만 증강이다. 사람이 직접 쓰는 자리에선 보조가, 시스템에 끼워 넣는 자리에선 위임이 우세하다([Anthropic](https://www.anthropic.com/research/anthropic-economic-index-january-2026-report)).

먼저 바뀌는 업무는 반복·문서·코드·분석·고객응대다. Claude 사용에서 컴퓨터·수학 관련 업무가 Claude.ai 대화의 약 1/3, API 트래픽의 약 절반을 차지한다([Anthropic](https://www.anthropic.com/research/anthropic-economic-index-january-2026-report)). OECD는 회원국 고용의 27%가 자동화 고위험 직군에 속한다고 보며, 그 안에 관리자·회계·사무·소프트웨어 개발이 포함된다고 본다([OECD](https://www.oecd.org/content/dam/oecd/en/publications/reports/2025/04/bridging-the-ai-skills-gap_b43c7c4a/66d0702e-en.pdf)).

**함의 (So what)**
- **[조직]** 자동화 후보(반복·정형)와 증강 후보(판단·예외 처리)를 분리해 라인을 설계하면, 같은 예산으로 다른 성과가 난다.
- **[산업]** Anthropic·Microsoft·McKinsey가 모두 "업무 단위 재배치"로 수렴하며, 솔루션 시장이 직무 자동화가 아니라 업무 오케스트레이션 쪽으로 이동한다.
- **[패러다임]** "AI가 직업을 없앤다"는 이분법 대신 "AI가 업무 포트폴리오를 바꾼다"는 연속 스펙트럼으로 봐야 한다.

**지켜볼 것**: 증강(52%) 대 자동화(45%) 비율이 장기적으로 자동화 쪽으로 기우는 속도. Anthropic은 자동화 비중이 천천히 오르는 중이라고 본다.

### 2-3. 직무·스킬·조직이 동시에 움직인다

**핵심 한 줄**: 역할이 사라지는 게 아니라 요구 스킬이 판단·검증·오케스트레이션으로 이동한다.

WEF는 2030년까지 1억 7천만 개 일자리가 생기고 9천 2백만 개가 사라져 순 7천 8백만 개가 늘어난다고 본다. AI·정보처리만 보면 약 1천 1백만 개 창출, 9백만 개 소멸로 어떤 기술보다 양방향 변동이 크다([WEF](https://www.weforum.org/stories/2025/01/future-of-jobs-report-2025-jobs-of-the-future-and-the-skills-you-need-to-get-them/)). 핵심 스킬의 39%가 2030년까지 바뀌고, 고용주의 85%가 리스킬링을 우선한다.

스킬은 값으로도 갈린다. PwC는 AI 스킬 보유자가 평균 56% 임금 프리미엄을 받는다고 본다(전년 25%에서 급등). AI 노출 직군에서 요구 스킬이 66% 더 빠르게 변하고, 전체 채용 공고가 11.3% 줄어드는 와중에도 AI 스킬 공고는 7.5% 늘었다([PwC](https://www.pwc.com/gx/en/services/ai/ai-jobs-barometer.html)). Stanford HAI는 AI가 저숙련-고숙련 격차를 좁히는 "스킬 증강" 효과도 확인한다. 경험이 적은 직원이 AI 도움으로 전문가 수준 결과를 낸다([Stanford HAI](https://hai.stanford.edu/ai-index/2025-ai-index-report)).

문제는 신입이다. Stanford의 ADP 급여 데이터 분석에서 22~25세 고용은 ChatGPT 출시 후 3년간 13% 줄었고, 같은 기간 경력자는 유지됐다. 22~25세 소프트웨어 엔지니어는 20% 감소했다. 단 감소는 AI가 업무를 "자동화"하는 직군에 집중됐고, "증강"하는 직군에서는 같은 하락이 없었다([Stanford/Fortune](https://fortune.com/2025/08/26/stanford-ai-entry-level-jobs-gen-z-erik-brynjolfsson/), [CNBC](https://www.cnbc.com/2025/08/28/generative-ai-reshapes-us-job-market-stanford-study-shows-entry-level-young-workers.html)).

조직 구조도 바뀐다. Microsoft는 사람-에이전트 혼성팀으로 운영되는 "프런티어 펌(Frontier Firm)"과 새 역할 "에이전트 보스(agent boss)"를 제시한다. 핵심 지표는 사람당 에이전트 수를 재는 "휴먼-에이전트 비율"이다. 기업은 에이전트의 24/7 가용성(42%)과 속도·품질(30%)을 이유로 업무를 위임한다([Microsoft](https://www.microsoft.com/en-us/worklab/work-trend-index/2025-the-year-the-frontier-firm-is-born)). 다만 항상 켜진(always-on) 워크플로우는 새 병목을 만든다. Google Cloud는 2025년을 "에이전트가 취업했고, 평가가 아키텍처가 됐으며, 신뢰가 병목이 된 해"로 요약한다([Google Cloud](https://cloud.google.com/transform/ai-grew-up-and-got-a-job-lessons-from-2025-on-agents-and-trust)). 사람이 검토(human-in-the-loop)하는 지점이 처리량을 좌우하는 새 관문이 된다.

**함의 (So what)**
- **[조직]** 신입 채용을 줄이면 5년 뒤 시니어 파이프라인이 마른다. 주니어를 "AI 검증·오케스트레이션 담당"으로 재정의해 입구를 유지한다.
- **[산업]** Microsoft·Google·PwC가 모두 "에이전트 관리 역할"과 "검증 병목"을 핵심으로 지목하며, HR·거버넌스 도구 시장이 함께 커진다.
- **[패러다임]** "스킬 = 도메인 지식"에서 "스킬 = AI를 부리고 그 결과를 검증·책임지는 능력"으로 정의가 이동한다.

**지켜볼 것**: 신입 고용 13% 감소가 반등하는지, 리스킬링 투자(고용주 85%)가 실제 재배치로 이어지는지.

### 2-N. 좌우 비교 — 그 전과 무엇이 달라졌는가

| 차원 | 그 전 (~2022) | 현재 (2025~2026) | Δ |
|---|---|---|---|
| 변화 단위 | 직무(job) 대체 논쟁 | 업무(task) 재배치 | 분석 단위가 직무→업무로 |
| 사람-AI 관계 | 도구 사용 | 증강 52% vs 자동화 45%(소비자), 자동화 77%(API) | 위임과 보조의 분기 |
| 생산성 근거 | 기대·추정 | 산업 4배(인식) vs 코딩 +10%(실측) | 인식-실측 격차 확인 |
| 신입 영향 | 가설 | 22~25세 -13%(자동화 직군 집중) | 충격이 입구에 먼저 |
| 스킬 가치 | 도메인 전문성 | AI 스킬 56% 임금 프리미엄 | 검증·오케스트레이션 우위 |
| 조직 단위 | 사람 팀 | 사람-에이전트 혼성팀, 휴먼-에이전트 비율 | 검증이 새 병목 |

**왜 진짜 중요한가**
변화의 단위가 직무에서 업무로 내려오면, "내 직업이 사라지나"라는 질문은 "내 업무 중 무엇이 재배치되나"로 바뀐다. 이 전환이 실무적으로 결정적인 이유는, 업무 단위로 봐야 자동화 후보와 증강 후보를 분리할 수 있고, 그래야 95% 파일럿 실패를 피할 라인 설계가 가능하기 때문이다. 도입률은 더 이상 성과의 대리지표가 아니다.

다음 섹션은 이 변화가 조직·산업·기술 패러다임에 무엇을 의미하는지 본다.

---

## 3. 인사이트 — 도입이 아니라 재설계가 성과를 만든다

이 섹션은 "이 변화가 우리 조직·산업·기술 패러다임에 무엇을 의미하는가"에 답한다.

### 3-1. 조직 차원 — 도구를 사지 말고 업무를 다시 그려라

성과를 낸 5%와 실패한 95%의 차이는 모델이 아니라 운영 재설계였다([MIT NANDA](https://mlq.ai/media/quarterly_decks/v0.1_State_of_AI_in_Business_2025_Report.pdf)). MIT는 외부 전문 벤더와의 협업이 약 67% 성공률을 보인 반면 내부 자체 구축은 그 1/3 수준이라고 본다. 직접 다 만들기보다 검증된 솔루션을 업무 동선에 맞춰 끼우는 쪽이 유리하다. 동시에 에이전트가 늘면 사람의 검토 지점이 처리량을 좌우하므로, 검증을 사후 추가가 아니라 설계 초기에 넣어야 한다([Google Cloud](https://cloud.google.com/transform/ai-grew-up-and-got-a-job-lessons-from-2025-on-agents-and-trust)).

- **[조직]** 분기마다 업무를 자동화/증강/유지로 분류하고 "재설계 완료율"을 측정한다. 책임자: COO·현업 리드.
- **[조직]** 고위험 의사결정에는 사람 검토를 의무화한다. 구조화된 휴먼-인-더-루프는 AI 사고를 줄이는 것으로 보고된다([HITL 거버넌스 분석](https://tblocks.com/articles/human-in-the-loop-sdlc-governance/)).

### 3-2. 산업 차원 — 격차가 기업·직군 단위로 벌어진다

PwC는 AI 노출 산업의 직원당 매출 성장이 비노출 대비 3배라고 본다([PwC](https://www.pwc.com/gx/en/services/ai/ai-jobs-barometer.html)). OECD는 SME(중소기업) AI 도입이 일본 27%에서 독일 51%까지 편차가 크고, 도입 SME는 저숙련 수요 감소·고숙련 수요 증가를 더 자주 보고한다고 분석한다([OECD](https://www.oecd.org/content/dam/oecd/en/publications/reports/2025/04/bridging-the-ai-skills-gap_b43c7c4a/66d0702e-en.pdf)). 대기업과 중소, 고숙련과 저숙련 사이 격차가 동시에 벌어진다.

- **[산업]** McKinsey·PwC·OECD가 모두 "AI 노출도가 높을수록 직원당 가치가 커진다"로 수렴하며, 업종 내 승자독식 압력이 커진다.
- **[산업]** Microsoft·Google이 에이전트 관리·신뢰 계층을 제품화하면서, HR·거버넌스·평가(eval) 도구가 새 성장축이 된다.

### 3-3. 패러다임 차원 — 노동의 정의가 바뀐다

| 폐기된 가정 | 새 가정 |
|------------|---------|
| "AI는 일자리를 통째로 없앤다" | "AI는 업무를 가져가고 사람은 판단·검증으로 이동한다" |
| "도입하면 생산성이 오른다" | "재설계해야 생산성이 오른다, 인식과 실측은 다르다" |
| "스킬은 도메인 지식이다" | "스킬은 AI를 부리고 결과를 책임지는 능력이다" |

- **[패러다임]** 인식된 생산성과 실측 생산성의 격차(코딩 통제 실험: 체감 +20% vs 실측 -19%)는 "느낌"이 아니라 "측정 설계"로 성과를 봐야 한다는 신호다([METR/종합](https://philippdubach.com/posts/93-of-developers-use-ai-coding-tools.-productivity-hasnt-moved./)).

### 3-4. 권위 인용 (Founder Quote)

> **Jensen Huang (NVIDIA CEO)** · 2025 · [출처](https://www.entrepreneur.com/business-news/nvidia-ceo-jensen-huang-ai-jobs-message-for-graduates-commencement-speech)
>
> "AI is not likely to replace you, but someone who knows how to use AI might replace someone who does not."
>
> *AI가 당신을 대체할 가능성은 낮다. 다만 AI를 쓸 줄 아는 사람이 그렇지 못한 사람을 대체할 수는 있다.*
>
> 컨텍스트: 업무 재배치의 핵심을 한 문장으로 압축한다. 반대편에는 Anthropic CEO Dario Amodei의 경고가 있다. 그는 AI가 신입 화이트칼라 일자리의 약 절반을 없애고 실업률을 20%까지 올릴 수 있다고 본다([출처](https://www.linkedin.com/posts/planetoftheweb_dario-amodei-says-ai-could-eliminate-50-activity-7421647076846903296-EXoH)). 낙관과 비관은 같은 데이터의 다른 끝을 본다.

**왜 진짜 중요한가**
조직·산업·패러다임 세 층위가 한 곳을 가리킨다. 승부는 AI를 도입했느냐가 아니라 업무를 다시 그렸느냐에서 갈린다. 도구는 평준화되지만 재설계 역량은 그렇지 않다. 그래서 격차는 기업 간에도, 같은 조직 안의 직군 사이에도 벌어진다.

다음 섹션은 향후 전망과 행동 계획을 본다.

---

## 4. 향후 전망 — 지금 업무를 쪼개는 조직이 1년 뒤 앞선다

이 섹션은 "어느 시점에 무엇이 펼쳐지고, 우리 조직이 어떻게 대응할지"에 답한다.

### 4-1. Three Horizons 전망 (Predictions Calibration)

| Horizon | 기간 | 전망 | 검증 시점·기각 조건 |
|---------|------|------|---------------------|
| **H1 (단기)** | ~6개월 | 성과 지표가 "도입률"에서 "P&L 기여·재설계율"로 이동(높음 >60%) | 2026 Q4 / 주요 벤더·컨설팅이 여전히 도입률만 강조하면 기각 |
| **H2 (중기)** | 1~2년 | 에이전트 확장률(현 23%)이 40% 이상으로 상승, 휴먼-인-더-루프가 표준 관문화(시나리오 <60%) | 2027 / 확장률이 30% 미만 정체면 기각 |
| **H3 (장기)** | 3~5년 | 신입 직무가 "AI 검증·오케스트레이션" 중심으로 재정의되며 입구 회복(시나리오) | 2029~2030 / 22~25세 고용 하락이 지속·심화되면 기각 |

### 4-2. 리스크와 대응

| 리스크 | 등급 | 대응 |
|--------|------|------|
| 신입 채용 축소로 시니어 파이프라인 고갈 | 높음 | 주니어를 검증·오케스트레이션 역할로 재설계, 견습 트랙 유지 |
| 인식-실측 생산성 격차로 잘못된 투자 | 높음 | 체감이 아니라 통제된 측정(전후 비교)으로 성과 검증 |
| 검증 병목(휴먼-인-더-루프)이 처리량 저하 | 중간 | 위험 기반 라우팅 — 저위험은 자동, 고위험만 사람 검토 |
| 대기업-중소·직군 간 격차 심화 | 중간 | 리스킬링·공용 도구 표준화로 진입장벽 완화 |
| 항상 켜진 워크플로우로 번아웃·과의존 | 중간 | 에이전트 SLA·근무 경계 설정, 사람 최종 책임 명문화 |

### 4-3. 행동 등급 (Now / Next / Later)

| 등급 | 액션 | 담당자 | 일정 | KPI / 기각 조건 |
|------|------|--------|------|-----------------|
| **Now (이번 분기)** | 핵심 직무 3개를 업무 단위로 분해, 자동화/증강/유지 분류 | 현업 리드 | 4주 | 분류 완료 직무 수 / 분해 못 하면 재정의 |
| **Now** | AI 스킬(프롬프트·검증·오케스트레이션) 사내 기준 정의 | HR·L&D | 6주 | 직무별 스킬맵 1건 |
| **Next (3~6개월)** | 검증 동선 포함 파일럿 1건을 P&L 지표로 측정 | PM·재무 | 분기 | 측정 가능한 ROI 1건 / 도입률만 보면 실패 |
| **Next** | 고위험 의사결정에 휴먼-인-더-루프 게이트 설치 | 거버넌스 | 분기 | 게이트 적용 프로세스 수 |
| **Later (6개월+)** | 주니어 채용을 "AI 검증·오케스트레이션 견습"으로 재설계 | 인사·부문장 | 6~12개월 | 신입 입구 유지율 |

### 4-4. 행동 요청 (CTA)

- **의사결정 필요 사항**: AI 투자 성과 지표를 "도입률"에서 "재설계율·P&L 기여"로 전환할지. 판단 기준 — 파일럿 ROI 측정 가능 여부.
- **다음 단계**: 핵심 직무 업무 분해 워크숍 1회 | 책임자: 현업 리드 | 일정: 4주 내.
- **후속 보고 시점**: 2026 Q4 — 재설계율·신입 고용 동향 업데이트.

### 4-5. 지난 분기 예측 회고

> 이번 주제는 첫 발행이라 회고 대상이 없다. 다음 분기부터 본 섹션에 회고 표를 추가한다(기준 예측: 성과 지표가 P&L 기여로 이동, 에이전트 확장률 40% 돌파).

**왜 진짜 중요한가**
세 Horizon이 한 방향을 가리킨다. 도입 경쟁은 끝났고 재설계 경쟁이 시작됐다. 업무를 먼저 쪼갠 조직이 검증 병목과 신입 공백을 먼저 풀고, 1년 뒤 직원당 가치에서 앞선다.

---

## Appendix

### 예상 Q&A

**Q1**: AI가 결국 일자리를 줄이는가, 늘리는가?
**A1**: WEF는 2030년까지 순 7천 8백만 개 증가(창출 170M·소멸 92M)로 본다. 단 분포는 불균등하다. 자동화 직군의 신입은 줄고, 증강 직군·AI 스킬 보유자는 늘고 임금도 오른다([WEF](https://www.weforum.org/stories/2025/01/future-of-jobs-report-2025-jobs-of-the-future-and-the-skills-you-need-to-get-them/), [PwC](https://www.pwc.com/gx/en/services/ai/ai-jobs-barometer.html)).

**Q2**: 우리 회사 파일럿이 성과를 못 내는 이유는?
**A2**: 모델 문제가 아닐 가능성이 높다. MIT는 95% 실패의 원인을 워크플로우 부정합·약한 맥락 학습으로 본다. 업무 분해와 검증 동선 설계가 먼저다([MIT NANDA](https://mlq.ai/media/quarterly_decks/v0.1_State_of_AI_in_Business_2025_Report.pdf)).

**Q3**: 생산성이 정말 오르나? 코딩 실험은 더 느려졌다는데?
**A3**: 산업 단위로는 향상이 보이지만(PwC), 통제 실험에서는 체감과 실측이 갈린다. 결론은 "측정해서 보라"다. 체감 생산성을 성과로 착각하면 안 된다([METR/종합](https://philippdubach.com/posts/93-of-developers-use-ai-coding-tools.-productivity-hasnt-moved./)).

**Q4**: 신입 채용을 줄여야 하나?
**A4**: 단기 효율로는 유혹적이지만 시니어 파이프라인이 마른다. 주니어를 검증·오케스트레이션 역할로 재정의해 입구를 유지하는 편이 5년 관점에서 유리하다([Stanford](https://fortune.com/2025/08/26/stanford-ai-entry-level-jobs-gen-z-erik-brynjolfsson/)).

### 미확인·검증 불가 항목

- Dario Amodei의 "신입 화이트칼라 50% 소멸·실업률 20%"는 CEO 개인 전망으로, 실측이 아니라 예측이다. 균형을 위해 반대 관점으로만 인용한다.
- Gartner·McKinsey 인용 HITL 효과 수치(사고 47% 감소 등)는 2차 매체 경유 인용으로, 원문 대조 전까지 정성 신호로만 사용한다.

## Glossary — 이 리포트에서 쓴 용어

| 약어 | 풀어 쓰기 | 한국어 설명 |
|------|----------|----------|
| Task | Task | 직무를 구성하는 최소 업무 단위. 자동화/증강 분석의 기본 단위 |
| Augmentation | Augmentation | 증강. 사람이 일하고 AI가 곁에서 돕는 방식 |
| Automation | Automation | 자동화. AI가 업무를 위임받아 처리하는 방식 |
| HITL | Human-in-the-Loop | 사람이 중간 검토·승인하는 통제 구조 |
| ROI | Return on Investment | 투자 대비 성과 |
| P&L | Profit and Loss | 손익. 실제 재무 성과 지표 |
| SME | Small and Medium-sized Enterprise | 중소기업 |
| Frontier Firm | Frontier Firm | 사람-에이전트 혼성팀으로 운영되는 조직(Microsoft 용어) |
| Agent Boss | Agent Boss | 에이전트를 구축·위임·관리하는 새 역할 |

## 출처

1. [McKinsey — AI in the workplace: A report for 2025](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/superagency-in-the-workplace-empowering-people-to-unlock-ais-full-potential-at-work) — 2025 (Tier 0)
2. [McKinsey MGI — 생성형 AI의 경제적 잠재력](https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/the-economic-potential-of-generative-ai-the-next-productivity-frontier) — 2025 (Tier 0)
3. [McKinsey MGI — Generative AI and the future of work in America](https://www.mckinsey.com/mgi/our-research/generative-ai-and-the-future-of-work-in-america) — 2025 (Tier 0)
4. [WEF — Future of Jobs Report 2025](https://www.weforum.org/stories/2025/01/future-of-jobs-report-2025-jobs-of-the-future-and-the-skills-you-need-to-get-them/) — 2025-01 (Tier 0)
5. [MIT NANDA — The GenAI Divide: State of AI in Business 2025](https://mlq.ai/media/quarterly_decks/v0.1_State_of_AI_in_Business_2025_Report.pdf) — 2025 (Tier 0)
6. [Fortune — MIT 95% 파일럿 실패 보도](https://fortune.com/2025/08/18/mit-report-95-percent-generative-ai-pilots-at-companies-failing-cfo/) — 2025-08 (Tier 1)
7. [Stanford HAI — 2025 AI Index Report](https://hai.stanford.edu/ai-index/2025-ai-index-report) — 2025 (Tier 0)
8. [Anthropic — Economic Index report (2026-01)](https://www.anthropic.com/research/anthropic-economic-index-january-2026-report) — 2026-01 (Tier 0)
9. [Stanford/Fortune — 신입 노동자 영향 연구](https://fortune.com/2025/08/26/stanford-ai-entry-level-jobs-gen-z-erik-brynjolfsson/) — 2025-08 (Tier 0)
10. [CNBC — 청년 고용 13% 감소 보도](https://www.cnbc.com/2025/08/28/generative-ai-reshapes-us-job-market-stanford-study-shows-entry-level-young-workers.html) — 2025-08 (Tier 1)
11. [Microsoft — 2025 Work Trend Index: Frontier Firm](https://www.microsoft.com/en-us/worklab/work-trend-index/2025-the-year-the-frontier-firm-is-born) — 2025-04 (Tier 0)
12. [PwC — 2025 Global AI Jobs Barometer](https://www.pwc.com/gx/en/services/ai/ai-jobs-barometer.html) — 2025 (Tier 0)
13. [PwC — 생산성 4배·임금 프리미엄 56% 보도자료](https://www.pwc.com/gx/en/news-room/press-releases/2025/ai-linked-to-a-fourfold-increase-in-productivity-growth.html) — 2025 (Tier 0)
14. [OECD — Bridging the AI skills gap](https://www.oecd.org/content/dam/oecd/en/publications/reports/2025/04/bridging-the-ai-skills-gap_b43c7c4a/66d0702e-en.pdf) — 2025-04 (Tier 0)
15. [Google Cloud — Lessons from 2025 on agents and trust](https://cloud.google.com/transform/ai-grew-up-and-got-a-job-lessons-from-2025-on-agents-and-trust) — 2025 (Tier 1)
16. [HITL SDLC 거버넌스 분석 (Gartner·McKinsey 인용)](https://tblocks.com/articles/human-in-the-loop-sdlc-governance/) — 2025 (Tier 2)
17. [DORA — State of AI-assisted Software Development 2025](https://dora.dev/dora-report-2025/) — 2025 (Tier 0)
18. [METR/종합 — AI 코딩 생산성 패러독스](https://philippdubach.com/posts/93-of-developers-use-ai-coding-tools.-productivity-hasnt-moved./) — 2025~2026 (Tier 2)
19. [Entrepreneur — Jensen Huang 발언](https://www.entrepreneur.com/business-news/nvidia-ceo-jensen-huang-ai-jobs-message-for-graduates-commencement-speech) — 2025 (Tier 1)
20. [Dario Amodei 발언 (반대 관점)](https://www.linkedin.com/posts/planetoftheweb_dario-amodei-says-ai-could-eliminate-50-activity-7421647076846903296-EXoH) — 2025 (Tier 2)

*Tier 분포*: Tier 0 (1차/권위 기관) 12건 / 총 20건 = **60%**. Tier 1 4건. Tier 2 4건. Tier 3 0건.

---
*본 리포트는 AI 리서치팀이 발행했다. 형식: trend-style-guide v3.1.0 (deep-research). 4개 H2 구조 + 이모지 0 + R1~R14 강제.*
*생성: 2026-06-10*

<!-- nav-start -->
---

← [이전 2026-06-09](<20260609-AI-심층분석-wwdc-2026>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-06-10](<20260610-AI-심층분석-claude-fable-5-market>) →
<!-- nav-end -->
