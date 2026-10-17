# Claude Slides 쓰는 법: 대화 내용을 바로 발표 덱으로

*📅 2026-10-17 · 🔖 Claude, Claude-Slides, Artifacts, 프레젠테이션, PowerPoint, Anthropic*

---

## 1. 30초 요약

Claude Slides는 Claude 대화 안에서 발표 덱을 만드는 기능이다. 만든 덱은 그 자리에서 고치고, 발표하고, 내보낸다. Anthropic은 2026년 9월 16일 이 기능을 공개했다. 10월 8일에는 베타 표시를 뗐고, Free를 포함한 모든 플랜에서 쓸 수 있다고 밝혔다. [릴리스 노트](https://support.claude.com/en/articles/12138966-release-notes) · [10월 8일 공지](https://claude.com/resources/articles/dashboards-and-motion)

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20261017/20261017_marketing_key_content_03.webp" alt="Claude 10월 8일 공지 대표 이미지" /><br />
<figcaption><p><sub>▲ Docs·Slides·Design 베타 종료를 알린 10월 8일 공지의 대표 이미지 · 출처: <a href="https://claude.com/resources/articles/dashboards-and-motion">10월 8일 공지</a></sub></p></figcaption>
</figure>


이 기능이 맞는 사람은 회의록·리포트·데이터를 이미 Claude와 다루는 실무자다. Anthropic 설명에 따르면 대화에서 정리한 내용을 재료로 슬라이드를 만들기 때문이다. 공식 도움말에 따르면 슬라이드를 직접 편집하고 Claude 안에서 발표할 수 있다. 파일은 PowerPoint·PDF로 받거나 Google Slides로 보낸다. [공식 도움말](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)

다음 행동은 하나다. 이번 주에 쓸 실제 덱 하나를 골라 Claude Slides로 초안을 만든다. 그다음 PowerPoint로 내보내서 회사 템플릿과 편집 가능 여부를 확인한다. 내보낸 파일이 실제 업무에서 쓸 만한지는 아직 독립 검증 자료가 없기 때문이다.

## 2. 누구에게 맞고, 언제 다른 도구가 나은가

Claude Slides는 내용이 이미 대화에 있는 사람에게 가장 유리하다. 공식 도움말은 덱의 재료를 "노트, 리포트, 또는 이미 대화에서 한 작업"으로 설명한다. 그래서 자료 조사부터 초안까지 Claude에서 끝낸 사람은 복사·붙여넣기 단계를 건너뛴다.

출발점이 된 발언도 이 지점을 가리킨다. Anthropic의 Boris Cherny는 Threads에서 "이제 이렇게 덱을 만든다"고 썼다. 예전처럼 "iphone frame svg"를 검색할 필요가 없다는 말도 덧붙였다. [Threads 원문](https://www.threads.com/@boris_cherny/post/DekJshXk1Vl) 이 말은 Anthropic 내부자의 경험담이다. 공식 문서에는 기기 프레임 같은 시각 요소를 만들어 준다는 설명이 없다. 그래서 이 리포트는 이 발언을 기능 근거가 아니라 사용 사례로만 다룬다.

반대로 다른 도구가 나은 상황도 있다. 회사가 Microsoft 365 Copilot 라이선스를 이미 쓴다고 하자. PowerPoint 템플릿까지 엄격하면 PowerPoint 안에서 만드는 편이 전환 비용이 적다. Google Workspace 중심 조직이면 Gemini in Google Slides가 편하다. Drive 파일을 참고 자료로 쓰고 기존 덱 스타일을 맞출 수 있기 때문이다.

다만 이 리포트는 이 두 도구의 성능을 직접 비교하지 않았다. 공식 문서에 나온 작동 방식과 제약만 비교한다.

## 3. 무엇을 할 수 있고, 기존 방식과 무엇이 다른가

공식 문서에서 확인한 기능은 다섯 가지다.

| 기능 | 공식 문서 내용 | 출처 |
|---|---|---|
| 만들기 | 채팅 요청, 메시지 창 Output 메뉴의 템플릿, Artifacts 탭에서 시작 | [도움말](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) |
| 고치기 | 슬라이드 직접 편집, 요소에 코멘트를 남기면 Claude가 그 자리를 수정, 대화로 수정 요청 | [기능 페이지](https://claude.com/features/artifacts) · [Claude 101](https://academy.claude.com/courses/claude-101/creating-with-artifacts) |
| 발표 | Claude를 떠나지 않고 툴바의 Present로 발표 | [도움말](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) |
| 공유 | 기본 비공개, 링크 공유 뒤 팀과 Claude가 같은 덱을 함께 수정 | [기능 페이지](https://claude.com/features/artifacts) |
| 내보내기 | PowerPoint·PDF 다운로드, Google Slides로 편집 가능한 파일 전송 | [10월 8일 공지](https://claude.com/resources/articles/dashboards-and-motion) |

덱에는 디자인 시스템(조직의 색·서체·컴포넌트 묶음)을 적용할 수 있다. 공식 도움말은 "새 작업이 색, 서체, 컴포넌트를 따른다"고 설명한다.

기존 Claude의 방식과 비교하면 차이가 분명해진다. Claude는 이전에도 샌드박스에서 코드를 실행해 .pptx 파일을 만들었다. [파일 생성 도움말](https://support.claude.com/en/articles/12111783) 그런데 그 방식은 결과를 보려면 파일을 내려받아야 했다. 고칠 때도 PowerPoint에서 열어야 했다. Claude Slides는 덱이 Claude 화면 안에 살아 있다. 그래서 수정 요청, 직접 편집, 발표가 한 화면에서 이어진다.

Claude Design과도 구분해야 한다. Claude Design 튜토리얼은 덱을 캔버스의 인터랙티브 HTML로 만든다고 설명한다. 내보내기는 HTML·PPTX·PDF·Canva 등 여섯 가지다. [Design 튜토리얼](https://academy.claude.com/tutorials/using-claude-design-for-presentations-and-slide-decks)

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20261017/20261017_marketing_architecture_01.webp" alt="Claude Design으로 발표 덱을 만드는 튜토리얼 대표 이미지" /><br />
<figcaption><p><sub>▲ Claude Design 발표 덱 튜토리얼(Claude Academy) 대표 이미지 · 출처: <a href="https://academy.claude.com/tutorials/using-claude-design-for-presentations-and-slide-decks">Design 튜토리얼</a></sub></p></figcaption>
</figure>


그런데 두 기능의 역할 구분은 공식 문서에 명확하게 나와 있지 않다. 독립 블로거 Chris Alarcon도 같은 점을 지적했다. [Alarcon 블로그](https://christopheralarcon.com/blog/claude-slides) 그래서 실무에서는 덱 성격으로 고른다. 애니메이션과 인터랙션이 필요하면 Design을, 일반 발표 덱이면 Slides를 먼저 쓴다. 이 구분은 두 문서를 읽고 내린 작성자의 판단이다.

경쟁 도구와는 시작 지점이 다르다.

| 도구 | 시작 지점 | 공식 문서의 제약 |
|---|---|---|
| Claude Slides | Claude 대화·Artifacts 탭 | 'Cloud code execution and file creation' 설정 필요 |
| Copilot in PowerPoint | PowerPoint의 Copilot 창, Agent Mode | 구독이나 조직 설정에 따라 제공되지 않을 수 있음. Word 원본은 24MB 미만 권장 |
| Gemini in Google Slides | Google Slides 시작 화면 | 데스크톱·영어 전용, 대상 Workspace 또는 Google AI 플랜 필요 |

출처: [Microsoft 도움말](https://support.microsoft.com/topic/beb15deb-3241-4711-a480-9cbd8dc4d755) · [Google 도움말](https://support.google.com/docs/answer/17111393?hl=en)

Copilot과 Gemini는 오피스 도구 안에 AI를 넣었다. Claude Slides는 AI 대화 안에 덱 편집기를 넣었다. 그래서 결과물이 처음부터 회사 파일 체계에 저장되어야 하면 앞의 두 도구가 편하다. 반면 생각을 정리하는 단계부터 Claude를 쓰면 Slides가 단계를 줄인다.

## 4. 요금제·출시 상태·주의사항은 무엇인가

현재 기준(2026-10-17)으로 Claude Slides는 모든 플랜에 포함된다. 공식 가격표는 모든 플랜에 Slides를 표시한다. Free는 $0, Pro는 월 $20(연간 결제 시 월 $17), Max는 월 $100부터다. Team과 Enterprise도 포함된다. [가격표](https://claude.com/pricing)

다만 플랜마다 사용량 한도가 다르다. 가격표는 Pro가 Free보다 5시간 세션당 최소 5배 사용량을 준다고 적는다. 덱을 여러 번 다시 만들면 이 한도를 빨리 쓴다. Slides 전용 한도는 공식 문서에 없다.

출시 상태는 자료마다 다르게 적혀 있다. 시점이 다르기 때문이다.

| 주장 주체 | 기준일 | 내용 | 확인 결과 |
|---|---|---|---|
| 출시 보도(Let's Data Science) | 2026-09-16 | 유료 플랜 베타, Pro·Max부터 배포 | 출시 당시 설명. 이후 변경됨 |
| Anthropic 릴리스 노트 | 2026-09-16 | Free 포함 모든 플랜, Enterprise만 베타·기본 꺼짐 | 공식 기록 |
| Claude 101 교육 과정 | 확인 불가 | 베타, 유료 플랜 전용 | 갱신되지 않은 문서로 판단 |
| Anthropic 공지 | 2026-10-08 | 베타 종료, Free 포함 모든 플랜 | 현재 상태 |

출처: [출시 보도](https://letsdatascience.com/news/anthropic-combines-claude-cowork-and-chat-adding-docs-and-sl-10a03b85) · [릴리스 노트](https://support.claude.com/en/articles/12138966-release-notes) · [Claude 101](https://academy.claude.com/courses/claude-101/creating-with-artifacts) · [10월 8일 공지](https://claude.com/resources/articles/dashboards-and-motion)

9월 보도는 "Pro·Max 우선 배포"가 무엇을 가리키는지 분명히 적지 않았다. 그런데 같은 날 릴리스 노트는 순차 배포 대상을 따로 적었다. 대상은 chat과 Cowork를 합친 새 화면이고, Pro·Max가 먼저 받는다. 그래서 오래된 글을 보고 Free에서는 못 쓴다고 판단하지 않는다.

Enterprise는 따로 확인한다. Docs·Slides·Design은 2026년 10월 15일부터 기본으로 켜진다. HIPAA가 적용된 조직은 예외다. 관리자는 Organization settings > Artifacts에서 관리한다. [기능 페이지](https://claude.com/features/artifacts)

주의사항은 네 가지다.

첫째, PowerPoint 호환성은 Anthropic 주장만 있다. 10월 8일 공지는 PowerPoint·PDF 다운로드가 "편집기에서 만든 모습과 같다"고 밝혔다. 그런데 출시 직후 Coursiv 분석은 다른 점을 짚었다. 내보낸 파일의 텍스트·도형이 편집 가능하게 남는지 문서에 없다는 것이다. [Coursiv 분석](https://coursiv.io/blog/claude-docs-slides-design) 이 충돌을 해결한 독립 테스트는 찾지 못했다.

둘째, 공유 범위가 플랜마다 다르다. Free·Pro·Max는 링크가 있는 누구나 볼 수 있다. 반면 Team·Enterprise 링크는 조직 안에서만 열린다. Owner나 Primary Owner가 외부 공유를 켜야 밖에서도 열린다. [기능 페이지](https://claude.com/features/artifacts)

셋째, 모바일 지원 범위가 문서마다 다르다. 공식 도움말은 iOS·Android에서 덱을 요청·보기·편집할 수 있다고 적는다. Claude 101은 직접 편집과 코멘트가 데스크톱·웹에서만 된다고 적는다. 공유 설정 변경은 두 문서 모두 웹이나 데스크톱에서만 가능하다고 본다.

넷째, 겉만 완성된 덱을 경계한다. HBR에 실린 한 연구가 그 비용을 보여 준다. BetterUp Labs와 Stanford Social Media Lab 연구진은 미국 정규직 1,150명을 조사했다. 응답자들은 받은 업무 콘텐츠의 15.4%가 겉은 그럴듯하지만 일을 진척시키지 않는 AI 산출물이라고 답했다. 이런 결과물 하나를 처리하는 데 약 2시간이 들었다. [HBR](https://hbr.org/2025/09/ai-generated-workslop-is-destroying-productivity) · [The Decoder](https://the-decoder.com/ai-generated-workslop-is-costing-companies-millions-and-hurting-team-morale-study-finds/)

덱 생성이 쉬워질수록 이 비용은 받는 사람에게 넘어간다. 그래서 숫자와 결론은 보내기 전에 사람이 확인해야 한다.

접근성 제약도 하나 있다. Chrome 150~152와 Claude Desktop에서 생기는 문제다. 슬라이드 텍스트 상자에 입력하는 글자를 VoiceOver가 읽어 주지 않는다. 그래서 공식 도움말은 Chrome 153 이상을 권한다.

## 5. 실제로 어떻게 시작하고 무엇을 요청하나

아래 순서는 2026-10-17 기준 공식 도움말을 따른다. 웹(claude.ai) 또는 Claude Desktop을 기준으로 한다.

1. 설정을 확인한다. 켤 항목은 'Cloud code execution and file creation'이다. Free·Pro·Max는 Settings > Capabilities에서 켠다. Team·Enterprise는 관리자가 켠다. 위치는 Organization settings > Capabilities다. 성공 기준은 메시지 창 Output 메뉴에 덱 템플릿이 보이는 것이다.
2. 재료를 준비한다. 회의록, 리포트, 데이터 파일을 대화에 올리거나 이미 나눈 대화를 그대로 쓴다. Claude 101은 문제를 충분히 이야기한 뒤 대화 끝에서 덱을 만들라고 권한다.
3. 덱을 요청한다. 채팅에 요청하거나 Output 메뉴에서 템플릿을 고른다. claude.ai/artifacts의 Artifacts 탭에서 시작해도 된다. 성공 기준은 대화 옆에 슬라이드 목록이 열리는 것이다.
4. 고친다. 바꿀 요소에 코멘트를 달거나 슬라이드를 직접 편집한다. 큰 방향 수정은 대화로 요청한다. 마지막 슬라이드 한 장은 지울 수 없다. 썸네일 목록에서 지운 슬라이드는 Cmd+Z(Windows는 Ctrl+Z)로 되살린다.
5. 발표하거나 내보낸다. 툴바의 Present로 발표한다. 파일이 필요하면 PowerPoint·PDF로 받거나 Google Slides로 보낸다. 성공 기준은 내보낸 파일을 PowerPoint에서 열어 텍스트를 고칠 수 있는 것이다.
6. 공유한다. 링크를 만들기 전에 플랜별 공개 범위를 확인한다. 공유 설정은 웹이나 Desktop에서 바꾼다.

### 바로 복사해 쓸 수 있는 요청 예시

아래 예시는 공식 문서의 사례와 팁을 업무 상황에 맞게 바꾼 것이다.

| 상황 | 요청 예시 | 근거 |
|---|---|---|
| 팀 회의 | "이 회의록을 팀 회의용 5장 덱으로 만들어 줘. 청중은 기획팀 8명이고, 마지막 장에 결정할 일 3개를 넣어 줘." | Claude 101 예시 프롬프트 |
| 분기 실적 보고 | "첨부한 분기 매출 데이터로 QBR 덱을 만들어 줘. 각 장은 목표 대비 숫자를 먼저 보여 주고, 슬라이드당 차트는 하나만 써." | 기능 페이지의 QBR 예시 |
| 리포트 요약 | "이 문서를 임원 보고용 덱으로 바꿔 줘. 10장 이내, 첫 장에 결론 한 문장." | Claude 101의 "turn this doc into a deck" |
| 제품 소개 | "새 앱 기능을 소개하는 덱을 만들어 줘. 스마트폰 화면 목업 안에 기능 화면 예시를 넣어 줘." | Boris Cherny의 사용 경험(공식 기능 설명 아님) |

요청에는 청중, 장수, 결론 위치를 넣는다. 왜냐하면 Claude 101은 청중을 밝히면 Claude가 그에 맞게 디자인을 고른다고 설명하기 때문이다. 그리고 회사 색과 서체가 필요하면 디자인 시스템을 먼저 연결한다.

## 6. 도입 전 체크리스트

실행 전:

- 내 플랜과 조직 설정에서 Slides가 켜졌는지 확인한다.
- Team·Enterprise라면 외부 공유 허용 여부를 관리자에게 묻는다.
- 덱에 넣을 데이터의 출처와 기준일을 대화에 함께 올린다.

실행 중:

- 숫자가 들어간 슬라이드는 원본 데이터와 하나씩 대조한다.
- 고칠 곳은 대화보다 요소 코멘트로 지정한다.
- 같은 덱을 처음부터 다시 만들지 않고 고칠 부분만 요청한다. 사용량 한도를 아끼기 위해서다.

실행 후:

- PowerPoint로 내보내 텍스트·도형·차트를 직접 고쳐 본다.
- 회사 템플릿 적용 여부와 서체 깨짐을 확인한다.
- 받는 사람이 다시 확인해야 할 내용이 없는지 마지막으로 읽는다.

## 7. 출처와 조사 범위

핵심 출처:

- [Anthropic 릴리스 노트, 2026-09-16](https://support.claude.com/en/articles/12138966-release-notes)
- [What are artifacts and how do I use them?](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)
- [Claude Artifacts 기능 페이지](https://claude.com/features/artifacts)
- [Build live dashboards and animate explainers with Claude, 2026-10-08](https://claude.com/resources/articles/dashboards-and-motion)
- [Claude 가격표](https://claude.com/pricing)
- [Claude 101: Creating with artifacts](https://academy.claude.com/courses/claude-101/creating-with-artifacts)
- [Microsoft: Copilot in PowerPoint](https://support.microsoft.com/topic/beb15deb-3241-4711-a480-9cbd8dc4d755)
- [Google: Gemini in Google Slides](https://support.google.com/docs/answer/17111393?hl=en)
- [HBR: AI-Generated Workslop Is Destroying Productivity, 2025-09-22](https://hbr.org/2025/09/ai-generated-workslop-is-destroying-productivity)

조사 기준일은 2026-10-17이다. Anthropic 공식 문서·가격표 8건, 경쟁사 공식 도움말 2건, 보도·연구·독립 분석 7건을 읽었다. 실제 계정에서 덱을 만들거나 내보내기를 시험하지 않았다. 그래서 확인 불가로 남은 항목이 있다. Slides 전용 사용량 한도, 내보낸 PowerPoint의 편집성, 덱 장수·파일 크기 제한이다. 경쟁 도구의 가격과 출력 품질은 비교 범위에서 뺐다.

<!-- nav-start -->
---

← [이전 2026-09-26](<20260926-AI-심층분석-노코드-ai-앱-월3000달러-릴스-클레임-검증>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-10-17](<20261017-AI-심층분석-gpt-image-slash-codes>) →
<!-- nav-end -->
