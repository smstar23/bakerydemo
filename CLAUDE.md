# bakerydemo — 현행 판 올리기

목표: Wagtail 2.16 · Django 4.0 · Python 3.10 → Wagtail 8.1 · Django 6 · Python 3.12, 한 번에 올린다.
범위: 유저 화면과 외부 연동 API(`/api/v2/`). 관리 화면 `/admin/`은 범위 밖이다.
지킬 기능은 `notes/keep.md`, 풀 문제와 완료 판정은 `notes/problems.md`에 있다. 작업 전에 읽는다.

## 실행 명령
가상환경은 활성화하지 않고 경로로 친다. 원본은 `.venv`(Python 3.10), 목표 판은 `.venv312`(Python 3.12).
- 원본 서버: `.\.venv\Scripts\python.exe manage.py runserver 8040`
- 목표 판 서버: `.\.venv312\Scripts\python.exe manage.py runserver 8041`
- 테스트(원본): `.\.venv\Scripts\python.exe manage.py test tests`
- 테스트(목표 판): `.\.venv312\Scripts\python.exe manage.py test tests`

## 규칙
- 테스트와 기대값은 고치지 않는다. 실패하면 앱 코드를 고친다. 기대값이 틀려 보이면 고치지 말고 근거를 보고하고 묻는다
- 작업본 DB `bakerydemodb`는 직접 바꾸지 않는다. migrate와 데이터 비교는 사본에서, 검색 · 문의 확인은 테스트 DB에서 한다
- 원본 환경 `.venv`는 그대로 둔다. 목표 판은 `.venv312`에만 깐다
- 올리기 전에 기준점을 남긴다: 기능 테스트, DB 사본, 원본 값(API 응답 · dumpdata · 갤러리 순서). 막히면 기준점으로 돌아가 묻는다
- 판을 나눠 올리지 않는다. 목표 판으로 한 번에 올리고 테스트가 모두 통과할 때까지 고친다
- `/admin/`은 열리게 만들 필요가 없다. 관리 화면 쪽 코드(`modeladmin` · 편집 패널 등)는 서버 구동과 유저 화면 · API를 막지 않게만 처리한다
- 커밋은 사람이 직접 한다. 커밋할 때가 되면 무엇을 커밋할지 알려 주고 멈춘다. push와 원격 저장소 작업도 하지 않는다
- 완료라고 말하기 전에 `notes/problems.md`의 확인 방법을 실제로 돌린다. 돌리지 못한 항목은 못 했다고 적는다
- `../setup/`, `../.tools/`의 키트 파일과 `lock-2022.txt`는 고치지 않는다
- 내가 켠 서버는 내가 끈다. 사람이 켠 서버는 끄지 않는다
- 답과 보고는 한국어로 쓴다

## 폴더별로 해도 되는 일
- `bakerydemo/` — 테스트를 통과시키려고 앱 코드 · 설정 · 템플릿을 고친다. 기존 마이그레이션은 import 경로만 바꾸고 동작은 바꾸지 않는다. `base/fixtures/`의 예제 데이터는 고치지 않는다
- `tests/` — 기준점 전에 기능 테스트를 만든다. 기대값은 원본이 실제로 낸 결과다. 기준점 뒤에는 고치지 않는다(사람이 허락할 때만)
- `notes/` — `request.md`는 사람의 요청이라 고치지 않는다. `keep.md` · `gap.md` · `problems.md`는 사실이 바뀌면 고치고, 고친 까닭을 보고한다

## 보고 형식
1. 결론 — 한두 줄
2. 근거 — 파일:줄 또는 실행 출력
3. 내가 판단할 것 — 사람이 정해야 할 것. 없으면 「없음」
