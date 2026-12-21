# 블로그 사용법 (내 메모)

글 하나 = `_posts/` 안의 md 파일 하나. GitHub Pages(Jekyll)가 자동으로 사이트를 만들어 줍니다.

## 새 글 쓰기

1. `TEMPLATE.md`를 복사해 `_posts/YYYY-MM-DD-영문-슬러그.md`로 저장
   - 예: `_posts/2026-12-18-python-decorator.md`
   - 파일명은 **영문/숫자/하이픈** 권장 (한글 파일명은 주소가 깨져 보임). 제목은 `title:`에 한글로 쓰면 됩니다.
   - 날짜가 미래면 게시되지 않습니다.
2. 커밋하고 푸시

```bash
git add .
git commit -m "post: 파이썬 데코레이터 정리"
git push
```

1~2분 뒤 사이트에 반영됩니다.

## 사진 넣기

- 사진 파일은 `assets/img/`에 두고 글에는 `![설명](../assets/img/파일.png)`로 씀. 옵시디언과 사이트 양쪽에서 보임
- 옵시디언 설정(파일 및 링크): 위키링크 끄기, 첨부 위치 `assets/img`, 새 링크 형식은 "파일 기준 상대 경로". 이러면 붙여넣기만 해도 됨
- 글과 사진 파일을 함께 커밋해야 함. `![[파일.png]]` 형식은 사이트에서 안 보임

## 글 수정

파일을 고치고 똑같이 커밋/푸시. 크게 고쳤으면 머리말에 `updated: 2026-12-20`을 넣으면 글에 "수정 날짜"가 표시됩니다.

커밋 메시지 규칙(선택): `post:` 새 글 / `edit:` 수정 / `chore:` 블로그 설정

## 임시 저장(초안)

`_drafts/` 폴더에 날짜 없이 `제목.md`로 두면 사이트에는 안 나오지만 커밋은 되므로 잔디는 채워집니다.
다 쓰면 `_posts/`로 옮기면서 파일명 앞에 날짜를 붙이세요.

## 잔디가 안 채워질 때 체크

- 커밋 이메일이 GitHub 계정에 등록된 이메일과 같은지: `git config user.email`
- 기본 브랜치(`main`)에 커밋했는지
- 포크한 저장소가 아닌지

## 처음 한 번만: GitHub에 올리기

1. GitHub에서 새 저장소 만들기
   - 이름을 `<아이디>.github.io`로 하면 주소가 `https://<아이디>.github.io`
   - 다른 이름이면 `_config.yml`의 `baseurl`을 `"/저장소이름"`으로
2. 연결 후 푸시

```bash
git remote add origin https://github.com/<아이디>/<저장소>.git
git push -u origin main
```

3. 저장소 **Settings → Pages → Source: Deploy from a branch**, Branch `main` / `/(root)` 선택

## 폴더 구조

```
_posts/        글 (md)
_drafts/       초안 (사이트에 안 나옴)
_layouts/      페이지 틀
assets/css/    스타일
_config.yml    블로그 제목·주소 설정
TEMPLATE.md    새 글 템플릿
```

## 로컬 미리보기

```powershell
bundle exec jekyll serve --livereload --drafts
```

→ http://127.0.0.1:4000/zyan-blog/ (파일 저장하면 자동 새로고침, `_drafts/` 글도 보임)

## 전체 분류 목록

`_data/categories.yml`에 모든 분류를 `name`(이름)과 `type`(category = 일반 카테고리 / series = 시리즈)으로 적음.
여기 적은 순서대로 전체 글 필터 뱃지와 시리즈 카드가 나오고, 여기 없는 분류를 글에 쓰면 맨 뒤에 자동으로 붙음.

## 시리즈

- 시리즈 정보 = `_series_infos/영문-이름.md` 파일 하나. 머리말(개요)만 쓰고 본문은 없음
  (`title`, `description`, `status: 진행 중|완료`). 시리즈끼리의 순서는 `_data/categories.yml`에서 정함
- 실제 글은 `_posts/`에 쓰고 머리말에 `series: 영문-이름`과 `order: 1`(회차 번호) 추가
- 회차 순서는 글의 `order` 순(작은 숫자가 앞, 0이나 건너뛴 숫자도 됨). 화면의 회차 번호는 `order` 값과 상관없이 항상 1부터 매김. 시리즈 글 안에는 목차 박스가 자동으로 붙고, 이전/다음 글도 같은 시리즈 안에서 이어짐

## 숨기기 (hide)

- 글 숨기기: 글 머리말에 `hide: true` 추가
- 시리즈 숨기기: `_series_infos/영문-이름.md` 머리말에 `hide: true` 추가. 그 시리즈에 속한 글도 모두 숨겨짐
- 숨긴 글과 시리즈는 첫 화면, 전체 글, 필터 뱃지와 개수, 시리즈 목록, 이전/다음 글, RSS 피드에서 빠지고 검색엔진 수집도 막음(noindex)
- 다시 보이게 하려면 그 줄을 지우거나 `hide: false`로 바꿈
- 주의: 페이지 자체는 만들어지므로 주소를 아는 사람은 들어갈 수 있고, 저장소가 공개라 md 파일도 보임. 완전히 빼려면 `_drafts/`로 옮기거나 `published: false` 사용

## 카테고리와 전체 글 필터

- 시리즈가 아닌 글은 머리말 `categories: [공부]`처럼 카테고리 지정
- `전체 글`(/posts/) 위쪽 카테고리 줄·시리즈 줄 뱃지로 필터. 여러 개 동시 선택 가능(하나라도 해당하면 표시), 아무것도 안 고르면 전체·최신순
- 글 목록의 `[분류]`를 누르면 그 분류로 필터된 목록으로 이동 (`/posts/?f=cat:공부`, `/posts/?f=series:homepage-growth`)

## 첫 화면 소개

`_config.yml`의 `profile:`에서 바꿈. `name` 이름, `avatar` 사진 경로, `bio` 소개글, `email` 소개글 아래 글자(링크 아님), `links` 구분선 아래 링크 목록(위에서부터 순서대로). 바꾼 뒤 로컬 서버는 재시작해야 반영됨
