# llouis0622.github.io

오신의(Shinui Oh) · LLouis 개인 홈페이지. 이력서와 활동 로그를 담습니다.

- 사이트: https://llouis0622.github.io
- 스택: Jekyll(GitHub Actions로 빌드 · 배포) · 커스텀 레이아웃 · Pretendard · 흑백 · 다크 모드 기본

## 구조

```
_config.yml          사이트 설정
_data/profile.yml    이름 · 소개 · 현재 소속 · 링크 (홈 · 헤더 · 푸터)
_data/resume.yml     이력서 데이터 → /resume/
_data/projects.yml   프로젝트 카드 → /projects/ 와 홈 하이라이트(featured)
_data/navigation.yml 상단 메뉴
_posts/              로그(블로그) 글
_templates/          글 템플릿 (빌드에서 제외)
_layouts/ _includes/ 레이아웃
assets/css|js|img    스타일 · 스크립트 · 이미지
index.md resume.md projects.md log.md 404.md  페이지
```

## 글 쓰기

1. `_templates/post-template.md` 를 `_posts/YYYY-MM-DD-slug.md` 로 복사
2. front matter의 `title` · `description` · `category` · `tags` 채우기
3. 본문 작성 후 `master` 에 반영 → GitHub Actions가 빌드해서 배포

수치를 적을 때는 측정 시점 · 환경 · 비교 기준을 함께 적습니다. 지난 글을 고칠 때는 고친 날짜를 남깁니다.
글을 합치거나 주소를 바꾸면, 남는 글의 front matter `redirect_from` 에 옛 주소를 적어 잇습니다.

`category`는 자유롭게 정할 수 있고, `/log/` 페이지의 필터 칩으로 자동 노출됩니다.

## 이력서 · 프로젝트 수정

- 이력서는 이 사이트 한 곳에서만 관리합니다. 내용은 `_data/resume.yml` 만 수정하면 됩니다. (경력 · 프로젝트 · 도구 · 스킬 · 수상 · 학력)
- `resume.yml` 의 `highlights` 는 이력서 상단과 홈의 '한눈에 보기'가 함께 읽습니다.
- 도구(`side_projects`)는 항목마다 `links` 를 여러 개 둘 수 있습니다.
- 사진은 `assets/img/profile.jpg`(이력서, 세로)와 `assets/img/avatar.jpg`(홈, 정사각형)입니다. 같은 이름으로 바꿔 넣으면 됩니다.
- `/resume/` 의 「PDF로 저장 · 인쇄」로 A4 PDF를 만듭니다.
- 프로젝트 카드는 `_data/projects.yml` 에 항목을 추가하고, 홈에 노출하려면 `featured: true` 로 두세요. 홈에는 `order` 순으로 앞의 4개가 나옵니다.
- 카드의 `links` 에서 `url` 이 `/` 로 시작하면 사이트 안의 글로 보고 같은 탭에서 엽니다. (예: `/log/hr-chatbot/`)
- 현재 소속 · 하는 일은 `_data/profile.yml` 의 `now` 항목입니다.

## 로컬 실행

```bash
bundle install
bundle exec jekyll serve --livereload
# http://localhost:4000
```

## 배포

`.github/workflows/pages.yml` 이 `master` 에 push 될 때 Jekyll로 빌드해서 GitHub Pages에 배포합니다. 다른 브랜치나 PR에서는 배포되지 않습니다. 저장소 Settings → Pages → Source는 **GitHub Actions** 입니다.
