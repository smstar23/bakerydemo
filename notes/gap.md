# 차이 분석 — Wagtail 2.16 → 8.1 · Django 4.0 → 6 · Python 3.10 → 3.12

작성: 2026-12-15. 저장소는 고치지 않고 읽기만 했다.
근거 종류:
- **8.1 확인** — PyPI에서 받은 Wagtail 8.1 패키지(설치하지 않음, SHA-256 확인)를 직접 열어 봤다
- **판 이력** — Django의 판별 변경 이력(이번에 직접 확인하지 않음)
- **파일** — 이 저장소의 파일만으로 판단했다
- **추정** — 결과가 실제로 그렇게 될지는 테스트로 확인해야 한다

## A. 올리기를 막는 것

| # | 막는 것 | 근거(파일:줄) | 왜 막나 | 근거 종류 |
|---|---|---|---|---|
| A1 | 설치 범위가 2022년 판에 묶여 있음 | `requirements/base.txt:1` `Django>=4.0,<4.1` · `:3` `wagtail>=2.16,<2.17` · `:4` `wagtailfontawesome<1.2` · `:5` `django-debug-toolbar<4` | 이 범위로는 목표 판을 아예 설치할 수 없다 | 파일 |
| A2 | Pillow 9.5가 Python 3.12를 지원하지 않음 | `../setup/lock-2022.txt:22` `pillow==9.5.0` | Wagtail 2.16이 Pillow를 10 아래로 묶고, 9.5에는 Python 3.12용 설치 파일이 없다(교안 「겪는 문제」). Wagtail 8.1은 `Pillow>=9.1`만 요구한다 | 8.1 확인(PyPI) |
| A3 | `wagtail.core`가 없어짐 | `bakerydemo/settings/base.py:60` · `bakerydemo/urls.py:9` · `bakerydemo/base/models.py:16-17` · `bakerydemo/base/blocks.py:3` · `bakerydemo/blog/models.py:14-15` · `bakerydemo/breads/models.py:10-11` · `bakerydemo/locations/models.py:9,11` · `bakerydemo/base/templatetags/navigation_tags.py:3` · `bakerydemo/search/views.py:5` · `bakerydemo/base/management/commands/load_initial_data.py:8` | 8.1에는 `wagtail/core/`가 없다. 앱 설정과 모든 모델 import가 실패해서 서버가 뜨지 않는다 | 8.1 확인 |
| A4 | 마이그레이션 파일도 `wagtail.core`를 import함 | `bakerydemo/base/migrations/0001_initial.py:8-9`, `0002_auto_20170329_0055.py:6-7` · `bakerydemo/blog/migrations/0001_initial.py:10-11`, `0003_auto_20170329_0055.py:6-7` · `bakerydemo/breads/migrations/0001_initial.py:8-9`, `0003_auto_20170329_0055.py:6-7` · `bakerydemo/locations/migrations/0001_initial.py:9-10`, `0003_auto_20170329_0055.py:6-7` | `migrate`가 실패하고, 테스트용 DB도 만들 수 없다. 기능 고정 테스트가 돌지 않는다 | 8.1 확인 |
| A5 | 편집 패널 모듈과 클래스가 없어짐 | `bakerydemo/base/models.py:8,19` · `bakerydemo/blog/models.py:13,16,18` · `bakerydemo/breads/models.py:7,14` · `bakerydemo/locations/models.py:10,13` | 8.1에는 `wagtail.admin.edit_handlers`가 없다. `StreamFieldPanel` · `ImageChooserPanel` · `SnippetChooserPanel`도 없다(`FieldPanel`로 바꿔야 함). 모델을 불러오지 못해 화면 전체가 멈춘다 | 8.1 확인 |
| A6 | `modeladmin`이 없어짐 | `bakerydemo/settings/base.py:57` · `bakerydemo/base/wagtail_hooks.py:1-2, 71-72` | 8.1에는 `wagtail/contrib/modeladmin/`이 없다. 관리 화면은 범위 밖이지만 `wagtail_hooks`는 서버가 뜰 때 읽히므로 유저 화면까지 멈춘다. 따로 나온 `wagtail-modeladmin` 2.5.0(Wagtail 7.0 이상 지원)을 쓰거나 스니펫으로 옮겨야 한다 | 8.1 확인 · PyPI |
| A7 | 검색 기록용 `Query`의 위치가 바뀜 | `bakerydemo/search/views.py:6` (사용: `:38`, `:41`) · `bakerydemo/urls.py:11`이 이 view를 import | 8.1의 `wagtail.search.models`에는 `Query`가 없고 `wagtail.contrib.search_promotions.models`로 옮겨졌다. URL 설정을 불러오는 단계에서 실패해 모든 주소가 멈춘다 | 8.1 확인 |
| A8 | `wagtailfontawesome`이 더는 관리되지 않음 | `requirements/base.txt:4` · `bakerydemo/settings/base.py:65` | 마지막 판이 1.2.1(2020년)이고, 그 hooks 파일도 `from pkg_resources import …`와 `from wagtail.core import hooks`를 쓴다. Python 3.12 · Wagtail 8.1에서는 불러올 수 없다. 원본이 setuptools 81에 묶여 있는 것도 이 `pkg_resources` 때문으로 보인다(`lock-2022.txt:2`) | 8.1 확인(패키지 안) |
| A9 | debug-toolbar 판이 묶여 있음 | `requirements/base.txt:5` · `bakerydemo/settings/base.py:66, 78` · `bakerydemo/urls.py:5, 24` | `<4`로 묶여 Django 6를 지원하는 판을 설치할 수 없다. `urls.py`가 조건 없이 import하므로 빼면 그 자리에서 깨진다 | 판 이력 |
| A10 | (운영 설정만) Elasticsearch 5 백엔드가 없어짐 | `bakerydemo/settings/production.py:54` | 8.1에는 `elasticsearch5.py`가 없다(7 · 8 · 9 · OpenSearch만 있음). `ELASTICSEARCH_ENDPOINT`를 넣고 돌릴 때만 문제가 된다 | 8.1 확인 |
| A11 | (운영 설정만) 옛 저장소 설정이 없어짐 | `bakerydemo/settings/production.py:92, 101, 110` | Django 5.1에서 `STATICFILES_STORAGE` · `DEFAULT_FILE_STORAGE`가 없어지고 `STORAGES`로 바뀌었다. 오류 없이 조용히 무시되어 운영 환경의 정적 파일 · S3 설정이 적용되지 않는다 | 판 이력 |

막지 않는다고 확인한 것:
- `DEFAULT_AUTO_FIELD`를 직접 지정해 두었다(`bakerydemo/settings/base.py:91`). Django 6에서 기본 ID 형식이 바뀌어도 영향이 없다(판 이력).
- 앱 마이그레이션이 기대는 `wagtailcore 0032` · `wagtailimages 0018`이 8.1에도 남아 있다(8.1 확인).
- `USE_L10N`(`bakerydemo/settings/base.py:152`)은 Django 5.0에서 없어졌지만 남아 있어도 해가 없다(판 이력).

## B. 올리면 깨질 수 있는 기능 (`notes/keep.md` 항목별)

| keep.md 항목 | 깨질 수 있는 점 | 근거(파일:줄) | 위험 | 근거 종류 |
|---|---|---|---|---|
| 전체 | A3 ~ A7 중 하나만 남아도 모든 화면이 열리지 않는다 | 위 A표 | 높음 | 8.1 확인 |
| 전체 · 본문 | StreamField 본문의 DB 저장 형식이 바뀐다. 8.1은 `use_json_field=True`가 기본이라 필드 7개에 형식 변경 마이그레이션이 생긴다. 변환 중 본문 데이터가 바뀌면 완료 조건 3(DB 데이터 그대로)이 깨진다 | `bakerydemo/base/models.py:124, 174, 306, 350` · `bakerydemo/blog/models.py:70` · `bakerydemo/breads/models.py:101` · `bakerydemo/locations/models.py:142` | 높음 | 8.1 확인 |
| 1. 메뉴 · 공통(아이콘) | `wagtailfontawesome`을 빼면 아이콘 글꼴 CSS가 사라진다. 경로 표시의 집 아이콘과 꼬리말의 GitHub · Twitter · 링크 아이콘이 보이지 않게 된다 | `bakerydemo/templates/includes/head.html:30-31` · `bakerydemo/templates/tags/breadcrumbs.html:11` · `bakerydemo/templates/includes/footer.html:9-27` | 중간 | 파일 |
| 1. 메뉴(☰) | 판 올리기와는 관계없다. jQuery 1.12.4 · bootstrap.js 3.3.7은 정적 파일이라 그대로 남는다. 다만 Bootstrap 5로 바꾸면 `data-toggle`을 `data-bs-toggle`로 고쳐야 한다 | `bakerydemo/templates/base.html:42-43` · `bakerydemo/templates/includes/header.html:8, 23` | 낮음 | 파일 |
| 1. 공통(제목 · 경로) | 템플릿과 경로 표시가 `self`를 쓴다. 8.1도 page context에 `"self"`를 넣어 주는 것을 확인했다 | `bakerydemo/templates/base.html:7, 12` · `bakerydemo/templates/includes/head.html:16-23` · `bakerydemo/base/templatetags/navigation_tags.py:82` | 낮음 | 8.1 확인 |
| 1. 갤러리 순서 | 사진 쿼리에 순서 지정이 없고, 8.1의 Image 모델에도 기본 순서(`ordering`)가 없다. 순서가 DB에 맡겨져 있어 데이터를 옮기면 바뀔 수 있다 | `bakerydemo/base/templatetags/gallery_tags.py:11` | 중간 | 8.1 확인 |
| 2. 블로그 태그 | `@route` 정규식은 8.1에서도 `route = re_path`로 그대로 지원한다. 태그 주소는 직접 문자열로 만든다. 태그 정렬은 `sorted(set(tags))`라서 django-taggit 판에 따라 결과가 달라질 수 있다 | `bakerydemo/blog/models.py:181-182, 110-121, 213-219` | 낮음 ~ 중간 | 8.1 확인 · 추정 |
| 3. 빵 · 4. 매장 | 쪽 나누기 · 원산지 · 종류 · 영업시간 · 영업 상태 문구는 Django · Wagtail 기본 기능만 쓴다. 영업 상태는 `datetime.now()`를 써서 시각 의존성이 그대로 남는다 | `bakerydemo/breads/models.py:195-210` · `bakerydemo/locations/models.py:185-207` | 낮음 | 파일 |
| 5. 검색 | 8.1은 검색 엔진을 별도 패키지 `modelsearch`로 옮겼다(`wagtail.search.index`가 modelsearch를 다시 내보내고, 색인 테이블 모델도 modelsearch 것을 쓴다). 색인을 다시 만들어야(`update_index`) 할 수 있고, 다시 만들지 않으면 결과가 0건이 될 수 있다. 결과 건수(`bread` 6건)와 순서도 달라질 수 있다 | `bakerydemo/search/views.py:26-35` · `bakerydemo/settings/base.py:179-184` · `bakerydemo/blog/models.py:91` · `bakerydemo/breads/models.py:143` · `bakerydemo/locations/models.py:160` | 높음 | 8.1 확인 · 결과는 추정 |
| 6. 문의 | 선택지를 쉼표로 나누는 방식(`Comment, Question, Feedback`)은 8.1에서도 한 줄일 때 쉼표로 나눠서 그대로 된다. 알림 메일 본문 형식과 Django 6의 폼 HTML 세부는 달라질 수 있다 | `bakerydemo/base/models.py:342-367` · `bakerydemo/templates/base/form_page.html:27-45` | 낮음 | 8.1 확인 · 추정 |
| 7. API | 목록의 기본 필드(`id` · `type` · `detail_url` · `title` · `html_url` · `slug` · `first_published_at` · i18n일 때 `locale`)가 8.1에서도 같다. 값의 형식(날짜 표기 등)과 이미지 API의 meta 필드는 원본 응답을 저장해 두고 견줘야 한다 | `bakerydemo/api.py:1-15` · `bakerydemo/settings/base.py:189` | 낮음 ~ 중간 | 8.1 확인 · 값은 미확인 |
| 7. 사이트맵 | `wagtail.contrib.sitemaps`가 8.1에도 그대로 있다 | `bakerydemo/urls.py:8, 22` | 낮음 | 8.1 확인 |
| 8. 데이터 · 그림 | Pillow 9.5 → 최신 판, Willow 1.4 → 1.11 이상으로 올라가면 그림 변환 결과물(렌디션)을 다시 만든다. 화면 비교에서 픽셀 차이가 날 수 있다. 페이지 · 이미지 수에는 영향이 없다 | `../setup/lock-2022.txt:22` · 템플릿의 `{% image %}` | 중간 | 8.1 확인(PyPI) · 추정 |

## 요약
- 서버가 뜨려면 반드시 풀어야 하는 것: A3 ~ A7(하나만 남아도 서버가 뜨지 않는다). 설치 단계에서 막는 것: A1 · A2 · A8 · A9.
- 기능 쪽에서 가장 위험한 곳: 검색(`modelsearch`로 옮겨져 색인을 다시 만들어야 할 수 있음)과 StreamField 본문의 DB 형식 변환. 둘 다 `keep.md`의 검색 · 데이터 항목으로 테스트를 걸어 둔다.
