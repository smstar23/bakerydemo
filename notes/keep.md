# 지킬 기능 — 유저가 하는 일 → 보이는 결과

목표: Wagtail 8.1 · Django 6 · Python 3.12로 올린 뒤에도 아래가 모두 그대로다(`notes/request.md`의 「유지할 기능」 8가지).
범위: 유저 화면과 외부 연동 API. 관리 화면 `/admin/`은 넣지 않는다.
기대값: 2022 원본(Wagtail 2.16.3 · Django 4.0.10 · Python 3.10.22)이 2026-12-15에 실제로 낸 결과. 올리는 동안 테스트와 기대값은 고치지 않는다.

## 1. 메뉴 — 홈과 위 메뉴로 모든 화면에 간다. 좁은 화면에서는 ☰ 단추로 메뉴가 열린다
- [ ] 홈 `/`을 연다 → 제목 `Welcome to the Wagtail Bakery!`와 Breads · Locations · Blog 세 구역이 보인다
- [ ] 위 메뉴를 본다 → Breads · Locations · Blog · Gallery · Contact Us · About 여섯 개가 있다
- [ ] 메뉴 여섯 개를 하나씩 누른다 → 모두 열린다(200)
- [ ] 창 폭을 좁히고 ☰ 단추를 누른다 → 메뉴가 펼쳐진다
- [ ] 아무 하위 화면을 연다 → 위치 경로(예: Home › Breads › Anpan)와 꼬리말 `Copyright The Wagtail Bakery, 2019`가 보인다
- [ ] Gallery를 연다 → 사진 11장이 보인다
- [ ] 없는 주소(`/nope-404/`)로 간다 → 404 화면이 뜬다

## 2. 블로그 — 글 목록의 순서가 그대로이고, 태그를 누르면 그 태그의 글만 남는다
- [ ] `/blog/`를 연다 → 글 6개가 발행일 최신순이다
      icelandic-baking → desserts-benefits → bread-circuses → joy-baking-soda → sliced-bread → wild-yeast
- [ ] 태그 줄을 본다 → baking · dessert · fermentation · fire · grain · sandwich · soda · yeast 8개가 있다
- [ ] 태그 하나를 누른다(`/blog/tags/<태그>/`) → 그 태그가 붙은 글만 남는다
- [ ] 없는 태그 주소(`/blog/tags/nope/`)나 `/blog/tags/`로 간다 → `/blog/`로 돌아온다(302)
- [ ] 글 하나를 연다(`/blog/wild-yeast/`) → 제목 `Tracking Wild Yeast` · 부제 · 본문 · 작성자 `Roberta Johnson` · 날짜가 보인다

## 3. 빵 — 빵마다 원산지와 종류가 보인다
- [ ] `/breads/`를 연다 → 빵 11개가 보인다(한 쪽에 12개라 쪽 번호는 없다)
- [ ] 주소에 `?page=2`나 `?page=x`를 붙인다 → 오류 없이 목록이 열린다
- [ ] 빵 하나를 연다(`/breads/anpan/`) → 소개 글과 Origin `Japan` · Type `Sweet bun`이 보인다

## 4. 매장 — 영업시간과 영업 상태 문구가 보인다
- [ ] `/locations/`를 연다 → 매장 6곳이 이름순으로 주소와 함께 보인다: Akranes · Hof · Höfn · Reykjavik · Selfoss · Vik
- [ ] 매장 하나를 연다 → 요일별 영업시간 표가 보인다
- [ ] 매장 하나를 연다 → 그 시각의 영업시간에 맞는 영업 상태 문구가 보인다(닫혔을 때 `Sorry, this location is currently closed`)
- [ ] 매장 하나를 연다 → 주소와 지도 좌표가 있다(예: `/locations/london/` → Vik · 63.419061, -19.0064982)
- [ ] 매장 주소로 간다 → 주소와 이름이 어긋난 원본 그대로다: `/london/` = Vik · `/new-york/` = Hof · `/wellington/` = Selfoss

## 5. 검색 — 검색하면 맞는 글 · 빵 · 매장이 나온다
- [ ] `bread`로 검색한다 → 6건이 나온다
- [ ] `anpan`으로 검색한다 → 빵 `/breads/anpan/` 1건
- [ ] `reykjavik`으로 검색한다 → 매장 `/locations/reykjavik/` 1건
- [ ] `yeast`로 검색한다 → 글 `/blog/wild-yeast/` 1건
- [ ] 없는 말(`zzzz`)로 검색하거나 빈 칸으로 검색한다 → 오류 없이 0건
- [ ] 결과가 많을 때 → 블로그 · 빵 · 매장만 나오고, 한 쪽에 10건씩이다

## 6. 문의 — 문의를 보내면 감사 화면이 뜬다
- [ ] `/contact-us/`를 연다 → Subject · Your Name · Your Email · Purpose(Comment / Question / Feedback) · Body 칸 5개가 있고 모두 필수다
- [ ] 칸을 비우거나 이메일을 틀리게 써서 보낸다 → 같은 화면에 오류가 보이고, 제출이 저장되지 않는다
- [ ] 다 채워 보낸다 → 감사 화면 `Thanks! We've received your message and will get back to you shortly.`이 뜬다
- [ ] 다 채워 보낸다 → 제출 1건이 저장되고 알림 메일 1통이 나간다(제목 `Contact message from Wagtail Demo site`)

## 7. 외부 연동 API — /api/v2/pages/ 응답의 항목 이름과 값이 그대로다
- [ ] 외부 시스템이 `/api/v2/pages/`를 부른다 → 200, `meta.total_count` 30
- [ ] 항목 하나를 본다 → 이름이 그대로다: `id` · `title` · `meta`(`type` · `detail_url` · `html_url` · `slug` · `first_published_at` · `locale`)
- [ ] 항목의 값을 본다 → 원본 응답과 같다(원본 응답을 저장해 두고 견준다)
- [ ] `/api/v2/pages/?type=breads.BreadPage`를 부른다 → 11건
- [ ] `/api/v2/images/`를 부른다 → 37건 · `/api/v2/documents/`를 부른다 → 200
- [ ] `/sitemap.xml`을 연다 → 200

## 8. 데이터 — DB의 페이지와 이미지가 그대로다
- [ ] 페이지와 이미지 수를 센다 → 페이지 31개(루트 제외 30 = API 건수) · 이미지 37개
- [ ] 화면에 나오는 수를 본다 → 빵 11 · 매장 6 · 블로그 글 6, 모두 게시(live) 상태

## 올릴 때 깨지기 쉬운 곳(판별 변경점에서 짐작 — 아직 확인 전)
- ☰ 메뉴: jQuery 1.12.4 · bootstrap.js 3.3.7에 기댄다
- 블로그 태그 주소: `RoutablePageMixin`의 경로(route) 설정을 쓴다
- 매장 · 문의 · 모든 모델: 모듈 경로(`wagtail.core` → `wagtail`)와 편집 패널 이름이 바뀌어, 불러오는 단계에서 먼저 막힐 수 있다
- API: `meta` 안의 필드 이름이나 값 형식(날짜 등)이 달라질 수 있다
- 검색: 검색 방식과 결과 순서가 달라질 수 있다 — 건수와 결과 주소로 견준다

## 테스트로 만들 때
- 영업 상태는 서버의 지금 시각(UTC)으로 정한다 → 테스트는 시각을 고정한다
- 검색은 검색어 횟수를, 문의는 제출을 DB에 남긴다 → 작업본 DB `bakerydemodb`가 아닌 테스트 DB에서 돌린다
- 지도는 코드에 박힌 예전 Google 키를 써서 원본에서도 안 뜰 수 있다 → 좌표 값까지만 지킨다
