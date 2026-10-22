# ChatGPT 이미지 '비밀코드'의 실체: 슬래시 한 단어 대신 한 줄 브리프로 광고컷 만들기

*📅 2026-10-17 · 🔖 ChatGPT, ChatGPT-Images, 이미지생성, 프롬프트, 제품사진, 광고소재, 인스타그램*

---

## 1. 30초 요약

인스타그램 릴스에 'GPT 이미지 비밀코드'가 돌고 있다. /showcase, /metaads, /3d billboard 같은 슬래시 한 단어다. 이 코드는 ChatGPT 공식 기능이 아니다. OpenAI 이미지 도움말은 대화로 요청하거나 Images 메뉴·템플릿에서 시작하는 방법을 안내한다. 슬래시 명령은 이 문서에 나오지 않는다. [OpenAI 도움말](https://help.openai.com/en/articles/11084440-images-in-chatgpt) 코드 목록을 처음 정리한 영어권 가이드도 "공식 숨은 명령이 아니라 프롬프트 줄임말"이라고 스스로 밝힌다. [The AI Impact](https://www.theaiimpact.co/guides/chatgpt-visual-cheat-codes)

그래도 이미지가 나오는 이유는 단순하다. ChatGPT는 "/metaads"를 명령으로 실행하지 않는다. 단어 뜻을 읽고 "메타 광고처럼 만들어 달라"는 요청으로 추론한다. [schieb.de](https://www.schieb.de/?p=814488) 그래서 같은 코드도 결과가 매번 다르고, 라벨 글자나 배경이 원하지 않게 바뀐다.

이 리포트는 제품 사진으로 광고컷을 만들려는 소상공인과 마케터를 위해 썼다. 다음 행동은 하나다. 코드 대신 장면·조명·용도·보존할 요소를 한 줄씩 적은 요청문을 쓴다. 그리고 결과물의 라벨 글자를 실제 제품과 한 글자씩 대조한다.

## 2. 이 질문이 필요한 사람과 상황

촬영 예산 없이 제품 사진 한 장으로 광고 이미지를 만들려는 소상공인이 주 독자다. 릴스를 보고 "댓글로 목록을 받아야 하나" 고민하는 실무자와 팀의 AI 이미지 기준을 세우는 마케터에게도 맞다.

출발점은 릴스 한 편이다. @grappt_ 계정이 2026년 10월 1일 올린 35.9초짜리 영상으로, 오프닝 자막은 "나만 빼고 다 쓰는 GPT 이미지 비밀코드"다. 영상은 제품 사진 한 장을 올리고 한 단어를 입력하는 장면을 다섯 번 보여 준다. 입력어는 /showcase, /metaads, /3d billboard, /360view, /lifestyle shot이다. [릴스 원문](https://www.instagram.com/reel/Dd9GKV2hJCQ/)

## 3. 슬래시 코드는 공식 기능인가, 그런데 왜 한 단어로도 이미지가 나오나

공식 기능이 아니고, 모델이 단어 뜻을 추론해서 이미지가 나온다.

OpenAI의 'Images in ChatGPT' 도움말은 이미지를 만드는 방법을 세 가지로 적는다. 대화에서 요청하기, More 메뉴에서 Images 고르기, Images의 Templates에서 시작하기다. 모바일 앱에서는 입력창에 @를 치고 Sketch를 고르면 그린 스케치로 이미지를 만든다. [OpenAI 도움말](https://help.openai.com/en/articles/11084440-images-in-chatgpt) 플러그인도 @ 멘션이나 + 메뉴로 고른다. [Plugins 도움말](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)

ChatGPT 릴리스 노트에서도 이미지용 슬래시 명령은 찾지 못했다. 최근 이미지 관련 공지는 2026년 9월 8일의 ChatGPT Images 2.5다. 이 공지가 소개한 것은 템플릿에서 시작하기 같은 새 생성·공유 방식이다. [릴리스 노트](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) OpenAI 공식 문서에서 "/를 치면 명령이 뜬다"고 설명하는 곳은 개발 도구 Codex였다. 확인한 범위의 그 목록에도 이미지 생성 명령은 없다. [Codex 명령 문서](https://learn.chatgpt.com/docs/developer-commands?surface=cli)

ChatGPT 웹 입력창의 / 메뉴를 설명한 공식 문서는 찾지 못했다. 일본의 한 사용자는 2026년 10월 8일 ChatGPT Plus PC 화면을 기록했다. / 메뉴에 Feedback, Model, Voice Input 세 항목만 떴고 이미지 코드는 없었다고 한다. [神海 실측 글](https://note.com/kamiumi_ai/n/nd353e086d9c4) 개인 화면 하나의 기록이라 계정과 시점에 따라 다를 수 있다.

코드를 퍼뜨린 쪽도 공식 기능이라고 주장하지 않는다. The AI Impact 가이드는 "이미지용 숨은 슬래시 명령 메뉴는 없다"고 적었다. 그리고 /를 쳤을 때 메뉴가 뜨면 무시하고 계속 입력하라고 안내한다. [The AI Impact](https://www.theaiimpact.co/guides/chatgpt-visual-cheat-codes) 독일 IT 칼럼니스트 Jörg Schieb도 9월 4일 공식 기능이 아니라고 썼다. 그는 ChatGPT가 /droneview라는 단어에서 의도를 추론한다고 설명했다. [schieb.de](https://www.schieb.de/?p=814488) Inside AI는 10월 10일 OpenAI가 이 코드를 문서화하지 않았고 논평 요청에도 답하지 않았다고 보도했다. [Inside AI](https://insideai.news/news/prompt-engineering/chatgpt-visual-diagram-prompts/14015/)

릴스와 영어권 목록을 나란히 놓으면 이 설명이 맞는지 확인할 수 있다.

| 릴스 입력어 | The AI Impact 목록 | 확인 결과 |
|---|---|---|
| /showcase | 없음 | 목록 밖 단어도 작동한다고 릴스가 보여 줌 |
| /metaads | /metaads (헤드라인·혜택·CTA 자리가 있는 소셜 광고 레이아웃) | 같은 단어 |
| /3d billboard | /3dbillboard (도심 대형 빌보드에서 튀어나오는 제품) | 띄어쓰기가 다름 |
| /360view | 없음 | 목록 밖 단어 |
| /lifestyle shot | /lifestyleshot (일상 공간 속 제품) | 띄어쓰기가 다름 |

코드가 프로그램 명령이라면 철자와 띄어쓰기가 정확해야 한다. 그런데 띄어 쓴 코드와 목록에 없는 코드로도 릴스 속 결과가 나왔다. 그래서 모델이 단어 뜻을 읽는다는 설명이 더 맞다. 이 판단은 두 자료를 비교한 작성자의 해석이다.

실측 기록도 같은 방향을 가리킨다. 앞의 일본 사용자는 코드 12개를 한 번씩 돌렸다. /fog와 일본어 평문 "안개를 추가해 줘"의 결과는 구분하기 어려울 만큼 비슷했다. 뜻이 없는 /zqxv를 넣자 이미지를 만들지 않고 어떤 처리를 원하는지 되물었다. 반대로 원하지 않는 변화도 생겼다. /rolling은 마른 돌길을 흰 선이 그어진 아스팔트로 바꿨다. /blueprint는 청사진 스타일이 되지 않았다. [神海 실측 글](https://note.com/kamiumi_ai/n/nd353e086d9c4)

릴스 캡션도 이 한계를 스스로 보여 준다. 캡션은 이미지가 잘 생성되지 않을 때 보완 문장을 덧붙이라고 안내한다. "첨부한 사진을 참조해서 위 콘셉트의 실제 이미지를 생성해줘. 이미지 생성 도구를 바로 실행하고 텍스트 설명만 반환하지 마." [릴스 원문](https://www.instagram.com/reel/Dd9GKV2hJCQ/) 한 단어만으로는 모델이 그림을 그릴지 글로 답할지도 정하지 못할 때가 있다는 뜻이다. 결국 평범한 요청 문장이 다시 필요하다.

## 4. 이 유행은 어디서 와서 어떻게 퍼지나

국내 릴스(10월 1일)보다 앞서 영어권과 독일어권에 같은 형식의 목록과 해설이 있었다. 8월의 100개 목록 글과 9월 4일의 Schieb 칼럼이 그 예다. [Panstag](https://www.panstag.com/2026/08/100-chatgpt-slash-style-codes-for-photos.html) 릴스 코드와 가장 많이 겹치는 정리본은 The AI Impact의 'ChatGPT Visual Cheat Codes'다. 이 가이드는 제품·광고용 15개를 포함해 코드 30개를 세 갈래로 나눴다. 같은 계정은 Threads에도 이 유행을 올렸다. [The AI Impact Threads](https://www.threads.com/@theaiimpact/post/Dd9AgmAoK2U/) 다이어그램용 코드(/timeline 등)는 인스타그램 크리에이터 Lucky Balaraman이 유행시켰다고 Inside AI가 전했다. [Inside AI](https://insideai.news/news/prompt-engineering/chatgpt-visual-diagram-prompts/14015/)

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20261017/20261017_marketing_architecture_02.webp" alt="ChatGPT 슬래시 코드가 텍스트 요청을 다이어그램으로 바꾼다는 Inside AI 기사 대표 이미지" /><br />
<figcaption><p><sub>▲ 다이어그램용 슬래시 코드 유행을 다룬 Inside AI 기사(2026-10-10)의 대표 이미지 · 출처: <a href="https://insideai.news/news/prompt-engineering/chatgpt-visual-diagram-prompts/14015/">Inside AI</a></sub></p></figcaption>
</figure>


국내 릴스는 같은 내용을 다른 방식으로 유통한다. The AI Impact는 목록을 웹페이지에 무료로 공개했다. 반면 @grappt_ 릴스의 캡션은 "비밀프롬프트 50개를 용도별로 정리"했다며 필요하면 'GPT'를 댓글로 남기라고 쓴다. 실제로 댓글 대부분이 "GPT", "gpt", "지피티" 같은 한 단어다. [릴스 원문](https://www.instagram.com/reel/Dd9GKV2hJCQ/)

이 구조는 Meta가 공식 제공하는 기능으로 돌아간다. Meta 개발자 문서에 따르면 앱은 릴스 댓글을 Webhook(이벤트 알림)으로 받는다. 그리고 작성자에게 비공개 답장(DM)을 보낸다. 조건은 댓글 작성자 한 명당 메시지 1건, 댓글이 달린 뒤 7일 이내다. 후속 메시지는 상대가 답한 뒤 24시간 안에만 보낼 수 있다. [Meta 개발자 문서](https://developers.facebook.com/docs/instagram-platform/private-replies) 이 계정이 어떤 자동화 도구를 쓰는지는 확인하지 못했다.

이 구조가 숫자에 남긴 흔적이 있다. 2026년 10월 17일 조회 기준으로 이 릴스의 좋아요는 5,191개, 댓글은 약 1.9만 개다. 댓글이 좋아요의 약 3.7배다. 이 릴스에서는 목록을 받는 조건이 좋아요가 아니라 댓글이다. 좋아요만 누른 사람은 목록을 받지 못한다. 그래서 댓글 수가 좋아요보다 많아진 것으로 보인다. 이 해석은 캡션의 안내 문구와 댓글 내용에서 끌어낸 추정이다. 같은 계정의 다른 게시물과 비율을 비교하지는 않았다.

댓글이 도달에 어떤 영향을 주는지는 공식 자료로 확인하지 못했다. Instagram 책임자 Adam Mosseri는 2023년 글에서 릴스 추천 신호를 설명했다. 사용자가 최근 좋아요·저장·공유·댓글을 남긴 릴스가 첫 번째 신호라는 내용이다. [Instagram 공식 블로그](https://about.instagram.com/blog/announcements/instagram-ranking-explained) Meta는 참여를 대놓고 요구하는 게시물을 'engagement bait(참여 낚시)'로 정의하고 노출을 낮춘다. 다만 이 지침은 Facebook을 대상으로 하고, Instagram은 언급하지 않는다. [Meta 투명성 센터](https://transparency.meta.com/features/approach-to-ranking/content-distribution-guidelines/engagement-bait/) 그래서 "댓글 유도가 알고리즘에 유리하다"거나 "불리하다"고 단정하지 않는다.

'GPT' 댓글로 받는 50개 목록은 공식 기능 목록이 아니고, 같은 성격의 목록은 웹에 무료로 공개되어 있다. 그래서 목록을 받으려고 댓글을 남길 이유는 크지 않다.

## 5. 제품 사진 한 장으로 광고컷을 만드는 더 안정적인 방법

코드는 아이디어를 고르는 메뉴판으로 쓰고, 실제 요청은 문장으로 쓴다. 근거는 OpenAI의 이미지 프롬프트 가이드다. 이 가이드는 광고 이미지가 기술 사양보다 크리에이티브 브리프처럼 쓸 때 잘 나온다고 설명한다. 순서는 배경·장면, 주체, 핵심 디테일, 제약이다. [OpenAI 프롬프트 가이드](https://developers.openai.com/cookbook/examples/multimodal/image-gen-models-prompting-guide) 이 가이드는 API 개발자용 문서이고, ChatGPT에 그대로 적용된다는 공식 설명은 없다. 그래도 요청문을 짜는 원칙으로는 참고할 만하다. 이 적용은 작성자의 판단이다.

가이드에서 제품 광고에 바로 쓰는 원칙은 네 가지다.

1. 보존할 것을 명시한다. 가이드는 제품 형상과 라벨 가독성을 정확히 유지하라고 적기를 권한다. 수정할 때는 "X만 바꾸고 나머지는 그대로 둬"라고 쓴다.
2. 라벨 글자는 따옴표로 적는다. 가이드는 이미지에 들어갈 글자를 따옴표나 대문자로 쓰고, 서체 조건을 제약으로 붙이라고 권한다.
3. 여러 장을 올리면 번호로 부른다. "첫 번째 사진은 제품, 두 번째 사진은 분위기 참고"처럼 각 이미지의 역할을 적는다.
4. 한 번에 하나만 고친다. 기본 요청으로 시작해 한 가지씩 바꾸고, 디테일이 흐트러지면 보존 조건을 다시 적는다.

### 바로 복사해 쓸 수 있는 요청 예시

릴스의 다섯 코드를 같은 원칙으로 풀어 썼다. 대괄호 부분은 자기 제품에 맞게 바꾼다.

| 릴스 코드 | 대신 쓸 요청문 |
|---|---|
| /showcase | "첨부한 [핸드크림] 사진으로 제품 촬영컷을 만들어 줘. 장면은 밝은 회색 스튜디오 배경, 조명은 왼쪽 위 소프트박스 하나. 제품의 모양, 색, 라벨 글자 '[브랜드명]'과 로고는 원본과 똑같이 유지해." |
| /metaads | "이 제품으로 인스타그램 피드 광고용 1:1 이미지를 만들어 줘. 위쪽 25%는 문구를 넣을 빈 공간으로 비워 두고, 이미지 안에 새 글자는 넣지 마. 라벨은 원본 그대로." |
| /3d billboard | "도시 대형 전광판에서 이 제품이 입체로 튀어나오는 장면을 만들어 줘. 저녁 시간, 거리에 사람은 넣지 마. 제품 라벨 글자는 바꾸지 마." |
| /360view | "같은 제품을 정면, 측면, 뒷면, 위에서 본 4장으로 나눈 이미지를 만들어 줘. 흰 배경, 같은 조명. 사진에 안 보이는 뒷면은 지어내지 말고 단색 처리해." |
| /lifestyle shot | "아침 햇살이 드는 욕실 선반 위에 이 제품을 놓은 일상 사진을 만들어 줘. 세로 4:5, 스마트폰으로 찍은 느낌. 제품만 그대로 두고 주변 소품만 새로 만들어." |

/360view 예시에 "지어내지 말라"는 조건을 넣었다. 사진 한 장에는 뒷면 정보가 없어서, 모델이 그린 뒷면은 추측일 뿐이기 때문이다. Schieb도 원본 사진에 없는 디테일은 모델이 지어낸다고 지적했다. [schieb.de](https://www.schieb.de/?p=814488) 실제 뒷면이 필요하면 뒷면 사진을 한 장 더 찍어 함께 올린다.

광고 문구는 이미지 안에 넣지 않는 편이 낫다. 왜냐하면 OpenAI는 이미지 속 글자 렌더링이 안정적이라고 설명하지만, 사용자 실측에서는 보존을 지시한 글자도 바뀌었기 때문이다. 일본 사용자의 실측에서는 "번호판을 유지해"라고 적었는데도 번호판 글자 일부가 다른 글자로 바뀌었다. [神海 실측 글](https://note.com/kamiumi_ai/n/nd353e086d9c4) 그래서 이미지는 글자 없이 만들고, 문구는 캔바 같은 편집 도구에서 얹는다. 이 권고는 두 자료를 종합한 작성자의 판단이다.

부분만 고칠 때는 ChatGPT 편집기의 선택 도구를 쓴다. 다만 OpenAI 도움말은 선택 영역이 항상 정확하지 않고, 수정이 선택 범위 밖으로 번질 수 있다고 적는다. [OpenAI 도움말](https://help.openai.com/en/articles/11084440-images-in-chatgpt) API에는 로고·제품 디테일 보존을 높이는 input_fidelity 설정이 있다. [OpenAI 쿡북](https://developers.openai.com/cookbook/examples/generate_images_with_high_input_fidelity) 그런데 ChatGPT 화면에서 이 설정을 고르는 방법은 도움말에서 찾지 못했다.

## 6. 올리기 전에 무엇을 확인해야 하나

광고에 쓰기 전에 확인할 위험은 네 가지다. 출처를 확인한 항목만 적었다.

첫째, 실제 제품과 다른 연출이다. 표시광고법 제3조는 거짓·과장되거나 기만적인 표시·광고를 금지한다. [표시광고법](https://www.law.go.kr/법령/표시ㆍ광고의공정화에관한법률) AI가 용량, 색, 구성품을 실제와 다르게 그렸다면 이 조항에 걸릴 수 있다. 어디까지가 허용되는 연출인지 판단한 공정위 기준은 이번 조사에서 찾지 못했다. 그래서 실제 제품과 다른 부분이 있으면 쓰지 않는 것을 기본으로 한다.

둘째, AI로 만든 사람이 제품을 추천하는 장면이다. 공정위는 2026년 4월 추천·보증 심사지침 개정안을 행정예고했다. 개정안은 추천·보증 주체에 '가상인물'을 새로 넣었다. 영상 매체에서는 가상인물이 나오는 동안 가까운 곳에 '가상인물' 문구를 표시하게 했다. [디지털데일리](https://www.ddaily.co.kr/page/view/2026040811563569528) 법무법인 세종은 이 개정 지침이 6월 1일부터 시행됐다고 정리했다. [세종 뉴스레터](https://shinkim.com/kor/media/newsletter/3350) 제품만 나오는 컷에는 추천하는 사람이 없어서 이 지침의 직접 대상으로 보기 어렵다. 이 판단은 작성자의 해석이다. 반면 AI로 만든 사람이 제품을 들고 추천하는 장면을 쓰면 이 표시를 붙인다.

셋째, AI 생성 표시 의무의 주체다. 2026년 1월 22일 시행된 AI 기본법의 생성형 AI 결과물 표시 의무는 AI 사업자에게 있다. 결과물을 소비하거나 게시하는 일반 이용자는 대상이 아니라고 보도됐다. [뉴시스](https://www.newsis.com/view/NISX20260121_0003484769) 반면 둘째 항목의 공정위 지침은 광고주에게 적용된다. 그래서 두 규정을 따로 판단한다.

넷째, 플랫폼 라벨과 출처 정보다. Meta는 자사 생성형 AI 광고 도구로 만들거나 크게 편집한 광고 이미지에 'AI info'를 붙인다. 같은 도움말은 서드파티 AI 도구로 만든 광고를 AI info가 붙지 않는 예로 든다. 사회·선거·정치 광고는 서드파티 AI 도구를 썼어도 공개해야 한다. [Meta 도움말](https://www.meta.com/en-gb/help/artificial-intelligence/355108217670024/) OpenAI는 ChatGPT로 만든 이미지에 C2PA(콘텐츠 출처 표준) 메타데이터와 SynthID 워터마크를 넣는다. 메타데이터는 스크린샷이나 파일 변환으로 사라질 수 있다. [OpenAI 출처 신호 도움말](https://help.openai.com/en/articles/8912793-provenance-signals-in-openai-generated-content)

### 실전 체크리스트

만들기 전:

- 제품 정면 사진을 밝은 곳에서 찍는다. 뒷면·측면이 필요하면 그 사진도 따로 찍는다.
- 이미지의 용도와 비율을 정한다. 예: 피드 1:1, 릴스 커버 9:16, 상세페이지 4:5.
- 보존할 요소를 적는다. 라벨 글자, 로고, 색, 용량 표기를 따옴표로 쓴다.

만드는 중:

- 코드 한 단어 대신 장면·조명·용도·보존 조건을 적은 요청문을 쓴다.
- 한 번에 한 가지만 바꾸고, 디테일이 흐트러지면 보존 조건을 다시 적는다.
- 이미지 안에 광고 문구를 넣지 않고, 편집 도구에서 따로 얹는다.

올리기 전:

- 라벨 글자와 로고를 실제 제품과 한 글자씩 대조한다.
- 용량, 색, 구성품이 실제와 같은지 확인한다. 다르면 쓰지 않는다.
- AI로 만든 사람이 추천하는 장면이면 '가상인물' 표시를 붙인다.

## 7. 출처와 조사 범위

핵심 출처:

- [OpenAI: Images in ChatGPT](https://help.openai.com/en/articles/11084440-images-in-chatgpt)
- [OpenAI: ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- [OpenAI Cookbook: GPT Image Generation Models Prompting Guide](https://developers.openai.com/cookbook/examples/multimodal/image-gen-models-prompting-guide)
- [OpenAI: Provenance signals in OpenAI-generated content](https://help.openai.com/en/articles/8912793-provenance-signals-in-openai-generated-content)
- [The AI Impact: ChatGPT Visual Cheat Codes](https://www.theaiimpact.co/guides/chatgpt-visual-cheat-codes)
- [Jörg Schieb: ChatGPT-Bildbefehle, 2026-09-04](https://www.schieb.de/?p=814488)
- [神海: 168 ChatGPT Photo Editing /Commands 실측, 2026-10-08](https://note.com/kamiumi_ai/n/nd353e086d9c4)
- [Meta for Developers: 댓글 작성자에게 비공개 답장 보내기](https://developers.facebook.com/docs/instagram-platform/private-replies)
- [Meta: How AI-generated images in ads are identified and labelled](https://www.meta.com/en-gb/help/artificial-intelligence/355108217670024/)
- [뉴시스: AI기본법 시행, 2026-01-21](https://www.newsis.com/view/NISX20260121_0003484769)

조사 기준일은 2026-10-17이다. OpenAI·Meta 공식 문서 11건, 보도·칼럼·법률 자료 6건, 크리에이터 가이드와 사용자 실측 4건, 시드 릴스 1건을 읽었다. ChatGPT에서 코드를 직접 실행하지 않았고, 릴스 계정의 자동화 도구와 50개 목록 내용도 확인하지 않았다. 확인하지 못한 항목은 세 가지다. ChatGPT 입력창 / 메뉴의 공식 설명, 댓글 유도가 Instagram 도달에 주는 영향, AI 연출 광고에 대한 공정위 판단 기준이다. 다른 브랜드 상표를 이미지에 넣는 문제는 조사 범위에서 뺐다.

<!-- nav-start -->
---

← [이전 2026-10-17](<20261017-AI-심층분석-claude-slides>) · [심층 분석·마케팅 아카이브](아카이브-심층분석) · [다음 2026-10-22](<20261022-AI-심층분석-musemaxxing-meta-muse-consumer-trend>) →
<!-- nav-end -->
