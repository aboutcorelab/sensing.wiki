# AI가 쓴 가이드로 사진 금고 앱을 키운 방법: Vaultaire 사례에서 확인된 것과 아닌 것

*📅 2026-11-01*

---

## 30초 요약

Rasty Turek은 블로그 광고로 돈을 벌지 않았다. 웹 가이드가 검색 유입을 모으고, 그 유입이 iPhone 앱 결제로 이어진다. 앱 이름은 Voltaire가 아니라 Vaultaire다. [App Store 목록](https://apps.apple.com/app/id6758529311)과 [공식 사이트](https://vaultaire.app/)가 그렇게 표기한다.

Turek은 2026-10-18 공개된 [Starter Story 인터뷰](https://www.starterstory.com/stories/this-app-is-making-2-000-per-day)에서 수치를 밝혔다. 첫 달 66, 지난달 약 4만 1천 달러, 지금 하루 2,000~3,000달러다. 하지만 이 수치는 제3자가 확인하지 않은 본인 발표다. 제3자 자료로 확인되는 것은 가격표, 사이트 규모, 방법의 뼈대다.

방법은 이렇다. 매일 아침 검색 데이터에서 노출은 있는데 클릭이 없는 검색어를 찾는다. 그 검색어를 겨냥한 가이드를 AI가 쓰고 하루 1편 올린다. 그래서 따라 하려면 먼저 검색 데이터가 쌓인 사이트와 결제 상품을 갖춘다. 그다음 사람이 검수하는 하루 1편 흐름부터 시작한다. 대상 독자는 앱·디지털 상품을 파는 1인 운영자다.

## 돈은 블로그가 아니라 앱 결제에서 나온다

Vaultaire는 사진과 파일을 기기 안에서 암호화해 숨기는 iPhone 앱이다. 무료로 받을 수 있지만 금고 3개, 사진 100장, 영상 10개까지만 쓴다. 이 제한을 풀려면 Pro를 산다. App Store 기준 가격은 주간 1.99달러, 연간 19.99달러, 평생 39.99달러다.

그래서 수익 구조는 웹 가이드, 앱 다운로드, 무료 제한, 유료 전환 순서로 이어진다. 가이드 페이지에는 광고가 아니라 App Store 버튼이 있다. 예를 들어 [사진 금고 앱 7선 가이드](https://vaultaire.app/guides/best-photo-vault-apps-iphone/)는 다운로드 링크를 세 곳에 둔다.

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20261101/20261101_marketing_key_content_03.webp" alt="Vaultaire — local-first encrypted vault for iOS" /><br />
<figcaption><p><sub>▲ Vaultaire — local-first encrypted vault for iOS · 출처: <a href="https://vaultaire.app/guides/best-photo-vault-apps-iphone/">사진 금고 앱 7선 가이드</a></sub></p></figcaption>
</figure>


인터뷰에서 Turek은 이 흐름의 숫자를 밝혔다. 웹 방문자의 약 10%가 앱을 받는다. 받은 사람의 5.47%가 첫날 결제한다. 평생권은 구매 건수의 약 60%, 매출의 80% 이상이다. 그래서 App Store의 월 반복 매출 지표는 실제 매출보다 낮게 보인다고 했다.

평생권 비중이 크다는 점은 수익 구조에 영향을 준다. 작성팀 계산으로 월 41,000달러를 평생권 가격 39.99달러로 나누면 약 1,025건이다. 매달 새 구매자가 들어와야 매출이 유지된다. 작성팀은 그래서 매일 신규 유입을 만드는 검색 채널이 이 앱의 매출을 떠받친다고 본다. 다만 인터뷰는 매출이 Apple 수수료를 뺀 값인지 밝히지 않았다.

## 매일 아침 무엇을 하나: 빈틈 검색어에서 가이드 1편까지

인터뷰가 설명한 하루 흐름은 다섯 단계다. 작성팀은 이 흐름을 재현하지 않았다.

1. 매일 아침 Gum이라는 오픈소스 CLI가 Google 검색 데이터를 조회한다.
2. 사이트가 노출되지만 클릭이 없는 검색어를 고른다. 예로 든 검색어는 노출 16,000회, 클릭 0회, 약 50위였다.
3. Claude 에이전트가 그 검색어를 겨냥한 가이드를 쓴다.
4. 하루 약 1편을 발행하고, 트래픽이 많은 기존 페이지에서 새 가이드로 내부 링크를 건다.
5. Google이 새 페이지를 등록하기까지 3~4일을 기다린다.

노출, 클릭, 평균 게재순위는 Google Search Console 성과 보고서의 지표다. [Search Console 도움말](https://support.google.com/webmasters/answer/7576553)은 노출을 검색 결과에 사이트가 나타난 횟수로 정의한다. 그래서 2단계의 데이터는 Search Console에서 온다고 보는 편이 맞다. Keyword Planner는 검색량을 보조로 줄 수 있다. 인터뷰는 Google 검색과 Keyword Planner를 함께 말했다. 그런데 [BigGo 기사](https://finance.biggo.com/news/4873b81dd6555acd)는 Keyword Planner라고만 적었다.

Gum으로 보이는 저장소는 [ehmo/gum](https://github.com/ehmo/gum)이다. 설명은 "CLI and MCP server for discovering and calling Google APIs from agents and scripts"다. MCP(에이전트가 외부 도구를 부르는 규약)로 Search Console과 Google Ads를 부른다. 그런데 저장소에 Turek의 이름은 없다. 그래서 그가 만든 도구인지는 확인하지 못했다.

<figure>
<img src="https://raw.githubusercontent.com/aboutcorelab/sensing/main/data/images/20261101/20261101_marketing_key_content_02.webp" alt="CLI and MCP server for discovering and calling Google APIs from agents and scripts. - ehmo/gum" /><br />
<figcaption><p><sub>▲ CLI and MCP server for discovering and calling Google APIs from agents and scripts. · 출처: <a href="https://github.com/ehmo/gum">ehmo/gum</a></sub></p></figcaption>
</figure>


Turek은 코드도 웹 문구도 직접 쓰지 않았다고 말했다. 남은 일의 약 99%는 Claude가 맡는다고 했다.

## 숫자와 방법은 어디까지 확인됐나

이 사례는 본인 발표 수치, 제3자 확인 사실, 재현 가능한 방법을 나눠 읽어야 한다. 아래 표는 그 구분이다.

| 구분 | 내용 | 근거와 기준일 |
|---|---|---|
| 본인 발표 | 첫 달 66, 지난달 약 41,000달러, 하루 2,000~3,000달러 | Starter Story 2026-10-18 |
| 본인 발표 | 다운로드 6만+, 첫날 결제 5.47%, 웹→다운로드 약 10% | Starter Story 2026-10-18 |
| 제3자 확인 | 판매자 Wraxle LLC, 가격 7종, 평점 55개 4.7점 | App Store 2026-11-01 확인 |
| 제3자 확인 | 사이트 URL 7,550개, 영어 250개(가이드 122개) | 사이트맵 2026-11-01 작성팀 집계 |
| 제3자 확인 | Pex는 2025년 Vobile에 인수됨 | Pex 소개 페이지 |
| 재현 가능 | 노출·클릭 데이터로 빈틈 검색어 찾기 | Search Console 공식 지표 |

수치끼리 맞지 않는 부분도 있다. 하루 2,000~3,000달러를 한 달로 늘리면 6만~9만 달러다. 지난달 4만 1천 달러와 맞지 않는다. 시점이 다를 수 있지만 인터뷰는 이를 설명하지 않았다. 첫 달 66도 통화 단위가 없다.

2차 자료 사이에도 충돌이 있다. 실제로 자료가 엇갈리므로 아래에 정리한다.

| 항목 | 주장 주체 | 확인 결과 |
|---|---|---|
| 앱 이름 Voltaire | BigGo 2026-10-18 | App Store·공식 사이트는 Vaultaire |
| 가격 $19.99/$199.99/$399.99 | BigGo 2026-10-18 | App Store는 $1.99/$19.99/$39.99 |
| 성장 채널은 App Store 검색 | stork.ai 2026-10 | 인터뷰 원문은 웹 SEO가 주 유입 |

Pex 창업자와 같은 사람인지도 확인했다. 인터뷰와 BigGo는 그가 2025년 Pex를 팔았다고 소개한다. [Pex 소개 페이지](https://pex.com/about/)는 "In 2025, Pex was acquired by Vobile"이라고 적는다. [CB Insights 프로필](https://www.cbinsights.com/company/pexeso)도 검색 요약에서 Pex 창업자 겸 CEO를 Rasty Turek으로 표기한다. 세 자료의 연도와 이름이 맞으므로 같은 사람일 가능성이 높다. 다만 Pex 쪽 자료가 Vaultaire를 언급하지는 않는다.

## 따라 할 때의 비용과 위험

도구 비용은 크지 않다. Search Console과 PostHog는 무료로 시작할 수 있고, ehmo/gum은 MIT 라이선스다. 대신 Google Ads API를 쓰려면 개발자 토큰이 필요하다. 글을 쓰는 AI 구독료와 검수 시간은 따로 든다. 가장 큰 비용은 결제로 이어지는 상품을 먼저 갖추는 일이다.

가장 큰 위험은 Google 스팸 정책이다. [Google 스팸 정책](https://developers.google.com/search/docs/essentials/spam-policies)(2026-08-28 수정)은 scaled content abuse를 정의한다. 순위 조작을 목적으로 사용자에게 가치 없는 페이지를 대량으로 만드는 행위다. 예시에는 생성형 AI로 가치를 더하지 않고 많은 페이지를 만드는 경우가 들어 있다. 위반 사이트는 순위가 내려가거나 결과에서 빠질 수 있다.

반대로 AI로 썼다는 이유만으로 벌을 받지는 않는다. Google은 [2023-02-08 블로그 글](https://developers.google.com/search/blog/2023/02/google-search-and-ai-content)에서 생산 방식보다 품질을 본다고 밝혔다. 같은 글은 순위 조작이 목적인 자동 생성이 스팸 정책 위반이라고 적는다. 그래서 기준은 페이지가 검색한 사람의 문제를 푸는지다.

Vaultaire 사이트에는 이 경계에 걸리는 신호가 있다. 작성팀이 센 사이트맵 URL은 7,550개다. 영어 페이지 250개를 31개 언어판으로 옮긴 결과다. 하루 1편이라는 설명보다 실제 페이지 수가 훨씬 많다. 또 자사 앱을 1위로 둔 비교 가이드는 본문에 이해관계를 밝히지 않는다. 정책 판정이 바뀌면 유입이 한꺼번에 줄 수 있고, BigGo 기사도 이 점을 지적했다.

측정의 한계도 있다. Turek은 개인정보 보호를 이유로 분석을 최소화했다. 그래서 진행자는 성장이 어디서 오는지 그가 다 보지 못한다고 지적했다. 따라 하는 사람은 이 사례의 인과를 그대로 믿지 말고 자기 데이터로 다시 재야 한다.

## 1인 운영자가 따라 하는 순서

인터뷰의 방법만 따르면 앞 절의 정책 위험을 그대로 안는다. 그래서 아래 순서는 검수 단계를 더했고, 단계마다 확인 기준을 붙였다.

1. 결제로 이어지는 상품을 먼저 정한다. 무료 제한과 유료 전환 지점이 있어야 한다. 확인 기준은 가이드에서 결제 페이지까지 세 번 안쪽의 클릭이다.
2. 사이트를 Search Console에 등록하고 최소 몇 주 동안 데이터를 쌓는다. 노출이 없으면 빈틈 검색어도 없다.
3. 성과 보고서에서 노출은 있고 클릭이 0이거나 순위가 20위 밖인 검색어를 고른다. 확인 기준은 후보 검색어 목록 10개다.
4. 검색어마다 독자가 실제로 묻는 질문 하나를 적는다. 자기 상품이 답의 일부가 될 때만 글을 쓴다.
5. AI에게 초안을 맡기고 사람이 사실, 가격, 자기 경험을 검수한다. 비교 글이면 본문 첫머리에 자사 상품이라는 사실을 밝힌다.
6. 하루 1편 이하로 발행하고, 트래픽이 있는 기존 글에서 내부 링크를 건다.
7. 2~4주 뒤 해당 검색어의 클릭과 결제 전환을 다시 본다. 클릭이 늘지 않은 글은 고치거나 지운다.

5단계에서 범위를 넓게 주면 AI가 없는 사실을 채운다. 그래서 초안을 맡길 때는 아래처럼 범위를 좁힌다.

```
검색어: "iPhone 사진 숨기기 무료"
이 검색어를 쓴 사람이 실제로 풀고 싶은 문제를 한 문장으로 적어라.
그 문제를 푸는 단계별 가이드를 써라. 기본 기능으로 되는 방법을 먼저 쓴다.
우리 앱은 기본 기능으로 안 되는 경우에만 소개하고, 우리 앱이라고 밝힌다.
가격과 기능은 아래 표의 값만 쓴다. 표에 없는 사실은 [확인 필요]로 남긴다.
```

### 실전 체크리스트

- 발행 전: 무료 제한과 유료 전환 지점을 적는다.
- 발행 전: 비교 글에 자사 상품이라는 사실을 밝혔는지 본다.
- 발행 중: 번역본을 늘리기 전에 원문 글의 클릭부터 확인한다.
- 발행 후: 매출 수치는 Apple 수수료 공제 전후를 나눠 기록한다.

## 출처와 조사 범위

- [Starter Story 인터뷰](https://www.starterstory.com/stories/this-app-is-making-2-000-per-day) (2026-10-18)
- [BigGo Finance 기사](https://finance.biggo.com/news/4873b81dd6555acd) (2026-10-18)
- [App Store: Photo Vault - Vaultaire](https://apps.apple.com/app/id6758529311)
- [vaultaire.app](https://vaultaire.app/)와 [사진 금고 앱 7선 가이드](https://vaultaire.app/guides/best-photo-vault-apps-iphone/)
- [ehmo/gum](https://github.com/ehmo/gum)
- [Google 스팸 정책](https://developers.google.com/search/docs/essentials/spam-policies), [Google AI 생성 콘텐츠 안내](https://developers.google.com/search/blog/2023/02/google-search-and-ai-content), [Search Console 성과 보고서 도움말](https://support.google.com/webmasters/answer/7576553)
- [Pex 소개](https://pex.com/about/), [CB Insights: Pex](https://www.cbinsights.com/company/pexeso)

조사 기준일은 2026-11-01이다. 사례 분석이라서 24시간 기준은 적용하지 않았다. 그리고 수익 수치는 인터뷰 원문과 2차 기사로만 확인했고, 영상 전체 자막은 보지 않았다. 사이트 규모는 작성팀이 사이트맵을 내려받아 셌다. Gum의 실제 동작과 하루 흐름은 재현하지 않았다.

<!-- nav-start -->
---

← [이전 2026-10-27](<20261027-AI-심층분석-claude에게-일을-맡기는-법>) · [심층 분석·마케팅 아카이브](아카이브-심층분석)
<!-- nav-end -->
