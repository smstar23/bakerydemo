# 풀 문제 — Wagtail 8.1 · Django 6 · Python 3.12로 올리기

출처: `notes/gap.md`에서 올리기를 막는 줄(A)과 `notes/keep.md`의 기능을 깨뜨릴 수 있는 줄(B)만 골랐다(2026-12-15).
뺀 것: 운영 설정 전용(A10 Elasticsearch 5 · A11 옛 저장소 설정), 영향이 없다고 확인한 줄(☰ 메뉴 · 템플릿 `self` · 빵 · 매장 · 문의 · 사이트맵).

명령 표기: `modernize\bakerydemo`에서 명령 창(PowerShell)으로 친다. `<새py>`는 목표 판을 깐 새 가상환경의 python(예: `.\.venv312\Scripts\python.exe`)이고, 가상환경은 활성화하지 않고 경로로 친다.
「지금」은 2026-12-15 원본에서 같은 명령을 돌린 결과다.

## A. 올리기를 막는 문제

| 문제 | 근거 | 완료 상태 | 확인 방법 |
|---|---|---|---|
| **A1** 설치 범위가 2022년 판에 묶여 있다 | `requirements/base.txt:1` `Django>=4.0,<4.1` · `:3` `wagtail>=2.16,<2.17` · `:4` `wagtailfontawesome<1.2` · `:5` `django-debug-toolbar<4` | 새 가상환경에 Wagtail 8.1 · Django 6.x가 깔려 있다 | `<새py> -m pip list` → 지금 2.16.3 · 4.0.10 → **8.1 · 6.x** |
| **A2** Pillow 9.5에는 Python 3.12용 설치 파일이 없다 | `../setup/lock-2022.txt:22` `pillow==9.5.0`, Wagtail 2.16이 Pillow를 10 아래로 묶는다 | Python 3.12 위에 Pillow 10 이상이 깔려 있다 | `<새py> -c "import sys,PIL; print(sys.version[:6], PIL.__version__)"` → 지금 3.10 · 9.5.0 → **3.12 · 10 이상** |
| **A3** `wagtail.core`가 8.1에 없다 | `bakerydemo/settings/base.py:60` · `bakerydemo/urls.py:9` · `bakerydemo/base/models.py:16-17` · `bakerydemo/base/blocks.py:3` · `bakerydemo/blog/models.py:14-15` · `bakerydemo/breads/models.py:10-11` · `bakerydemo/locations/models.py:9,11` · `bakerydemo/base/templatetags/navigation_tags.py:3` · `bakerydemo/search/views.py:5` · `bakerydemo/base/management/commands/load_initial_data.py:8` | 앱 코드에 `wagtail.core`가 없고 시스템 점검이 통과한다 | `git grep -n "wagtail\.core" -- "*.py" ":!*/migrations/*"` → 지금 **14줄** → **0줄**, 이어서 `<새py> manage.py check` → `System check identified no issues` |
| **A4** 마이그레이션 파일도 `wagtail.core`를 import한다 | `bakerydemo/base/migrations/0001_initial.py:8-9` · `0002_auto_20170329_0055.py:6-7` · `bakerydemo/blog/migrations/0001_initial.py:10-11` · `0003_auto_20170329_0055.py:6-7` · `bakerydemo/breads/migrations/0001_initial.py:8-9` · `0003_auto_20170329_0055.py:6-7` · `bakerydemo/locations/migrations/0001_initial.py:9-10` · `0003_auto_20170329_0055.py:6-7` | 마이그레이션에 `wagtail.core`가 없고 테스트 DB가 만들어진다 | `git grep -n "wagtail\.core" -- "*/migrations/*.py"` → 지금 **36줄** → **0줄**, 이어서 `<새py> manage.py test` → `Creating test database` 뒤에 오류가 없다 |
| **A5** 편집 패널 모듈 · 클래스가 8.1에 없다(`wagtail.admin.edit_handlers` · `StreamFieldPanel` · `ImageChooserPanel` · `SnippetChooserPanel`) | `bakerydemo/base/models.py:8,19` · `bakerydemo/blog/models.py:13,16,18` · `bakerydemo/breads/models.py:7,14` · `bakerydemo/locations/models.py:10,13` | 옛 패널이 없고(`FieldPanel` 등으로 바뀜) 시스템 점검이 통과한다 | `git grep -nE "edit_handlers\|StreamFieldPanel\|ImageChooserPanel\|SnippetChooserPanel" -- "*.py" ":!*/migrations/*"` → 지금 **31줄** → **0줄**, 이어서 `<새py> manage.py check` |
| **A6** `wagtail.contrib.modeladmin`이 8.1에 없다(`wagtail_hooks`는 서버가 뜰 때 읽혀 유저 화면까지 멈춘다) | `bakerydemo/settings/base.py:57` · `bakerydemo/base/wagtail_hooks.py:1-2, 71-72` | `wagtail.contrib.modeladmin`을 쓰지 않고(`wagtail_modeladmin` 패키지나 스니펫으로 옮김) 서버가 뜬다 | `git grep -n "contrib.modeladmin" -- "*.py"` → 지금 **5줄** → **0줄**, 이어서 `<새py> manage.py runserver 8040` → 홈 `/`이 200 |
| **A7** 검색 기록용 `Query`가 `wagtail.search.models`에서 `wagtail.contrib.search_promotions.models`로 옮겨졌다 | `bakerydemo/search/views.py:6` (사용 `:38`, `:41`) · `bakerydemo/urls.py:11`이 이 view를 import | 옛 위치에서 import하지 않고 검색 화면이 열린다 | `git grep -n "wagtail.search.models import Query"` → 지금 **1줄** → **0줄**, 이어서 브라우저에서 `/search/?q=bread` → 200 |
| **A8** `wagtailfontawesome`이 더는 관리되지 않는다(최신 1.2.1도 `pkg_resources` · `wagtail.core`를 쓴다) | `requirements/base.txt:4` · `bakerydemo/settings/base.py:65` · `bakerydemo/templates/includes/head.html:30-31` | 이 패키지를 쓰지 않는다(아이콘은 B2로 따로 지킨다) | `git grep -n "wagtailfontawesome"` → 지금 **3줄** → **0줄**, 이어서 `<새py> -m pip show wagtailfontawesome` → `Package(s) not found` |
| **A9** django-debug-toolbar가 `<4`로 묶여 Django 6용 판을 깔 수 없다 | `requirements/base.txt:5` · `bakerydemo/settings/base.py:66, 78` · `bakerydemo/urls.py:5, 24` | Django 6을 지원하는 판이 깔려 있거나 개발 설정에서만 쓰도록 빠져 있고, 서버가 뜬다 | `<새py> -m pip show django-debug-toolbar` → 지금 3.8.1 → **Django 6 지원 판**(또는 없음), 이어서 개발 서버로 홈 `/`이 200 |

## B. keep.md의 기능을 깨뜨릴 수 있는 문제

| 문제 | 근거 | 완료 상태 | 확인 방법 |
|---|---|---|---|
| **B1** [keep 8. 데이터] StreamField 본문의 DB 저장 형식이 바뀐다(8.1은 `use_json_field=True`가 기본) — 필드 7개에 형식 변경 마이그레이션이 생긴다 | `bakerydemo/base/models.py:124, 174, 306, 350` · `bakerydemo/blog/models.py:70` · `bakerydemo/breads/models.py:101` · `bakerydemo/locations/models.py:142` | 빠진 마이그레이션이 없고, 페이지마다 본문(`body`) 내용이 원본과 같다 | ① `<새py> manage.py makemigrations --check --dry-run` → `No changes detected` ② **DB 사본**에 migrate한 뒤, 원본 · 새 환경에서 각각 `manage.py dumpdata base blog breads locations --indent 1 -o <파일>`로 뽑아 `body`를 견준다 → 같다 |
| **B2** [keep 1. 메뉴 · 공통] `wagtailfontawesome`을 빼면 아이콘 글꼴 CSS가 사라져 아이콘이 안 보인다 | `bakerydemo/templates/includes/head.html:30-31` · `bakerydemo/templates/tags/breadcrumbs.html:11` · `bakerydemo/templates/includes/footer.html:9-27` | 경로 표시의 집 아이콘과 꼬리말의 동그란 아이콘 3개가 원본처럼 보인다 | `/breads/`를 연다 → 아이콘 4개가 보인다. F12 → 네트워크 탭 → 빨간(404) CSS · 글꼴이 없다 |
| **B3** [keep 1. 갤러리] 갤러리 사진 쿼리에 순서 지정이 없고 8.1의 Image에도 기본 순서가 없다 | `bakerydemo/base/templatetags/gallery_tags.py:11` | `/gallery/` 사진 11장의 순서가 원본과 같다 | `/gallery/`를 연다 → breads1 · breads2 · breads3 · breads4 · bread5 · bread6 · yeast · Bedouins_making_bread · Olandshvedebrod · soda_bread · sliced |
| **B4** [keep 2. 블로그] 태그 목록을 `sorted(set(tags))`로 정렬해 django-taggit 판에 따라 순서가 바뀔 수 있다 | `bakerydemo/blog/models.py:213-219` | 태그 줄의 순서가 원본과 같고, 태그를 누르면 그 글만 남는다 | `/blog/`를 연다 → baking · dessert · fermentation · fire · grain · sandwich · soda · yeast, 태그 하나를 누른다 → 그 태그 글만 남는다 |
| **B5** [keep 5. 검색] 8.1은 검색을 별도 패키지 `modelsearch`로 옮겼다 — 색인을 다시 만들어야 할 수 있고 결과 수 · 순서가 달라질 수 있다 | `bakerydemo/search/views.py:26-35` · `bakerydemo/settings/base.py:179-184` · `bakerydemo/blog/models.py:91` · `bakerydemo/breads/models.py:143` · `bakerydemo/locations/models.py:160` | 검색 결과의 건수와 주소가 `keep.md` 5절과 같다 | `/search/?q=bread` · `anpan` · `reykjavik` · `yeast` · `zzzz` → 6 · 1 · 1 · 1 · 0건. 0건이 나오면 `<새py> manage.py update_index`를 한 번 돌리고 다시 본다 |
| **B6** [keep 7. API] 필드 이름은 같지만 값의 형식(날짜 표기 등)이 바뀔 수 있다 | `bakerydemo/api.py:1-15` · `bakerydemo/settings/base.py:189` | `/api/v2/pages/` 응답이 원본과 같다 | 올리기 전 원본 서버에서 `curl.exe -s http://127.0.0.1:8040/api/v2/pages/ -o notes\api-before.json`, 올린 뒤 같은 명령으로 `notes\api-after.json`을 받아 `fc.exe notes\api-before.json notes\api-after.json` → `FC: 다른 점이 없습니다`(공백만 다르면 JSON으로 견준다) |
| **B7** [keep 8. 그림] Pillow 9.5 → 10 이상, Willow 1.4 → 1.11 이상으로 렌디션을 다시 만들어 화면 비교에서 차이가 날 수 있다 | `../setup/lock-2022.txt:22` · 템플릿의 `{% image %}` | 그림의 크기 · 잘림이 원본과 같다(색 · 압축 차이는 육안으로 같으면 통과) | 원본과 새 판 화면을 나란히 연다. 홈 · 빵 목록 · 블로그의 `<img>`에 있는 `width` · `height` 값을 견준다 → 같다 |

## 알아 둘 것
- 원본에서도 `makemigrations --check`가 깨끗하지 않다 — 원본 상태에서 이미 `blog/migrations/0004_alter_blogpagetag_tag.py`(태그 필드)가 필요하다고 나온다(`--dry-run`이라 파일은 안 만들었다). B1 ①은 「원본부터 빠져 있던 이 1건은 따로 본다」로 판정한다.
- B1 · B3 · B6의 원본 값은 **올리기 전에 원본 환경으로 떠 둔다**(`dumpdata` 결과 · 갤러리 순서 · `api-before.json`). 교안의 「돌아갈 기준점」(테스트 커밋 + DB 사본)에 함께 넣는다.
