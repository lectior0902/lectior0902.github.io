# lectior0902.github.io

Quarto로 만든 개인 사이트. 주소: https://lectior0902.github.io

예전 Jekyll 블로그는 `jekyll-backup` 브랜치에 그대로 있고, 글은 [study-log](https://github.com/lectior0902/study-log) 저장소로 옮겼다.

## 구성: 영어판과 한국어판

| | 영어판 (기본) | 한국어판 |
|---|---|---|
| 주소 | `/` | `/ko/` |
| 페이지 파일 | `index.qmd`, `research.qmd`, `projects.qmd`, `blog.qmd` | `ko/index.qmd`, `ko/research.qmd`, `ko/projects.qmd` |
| 메뉴 설정 | `_quarto-en.yml` | `_quarto-ko.yml` |
| 미리보기 | `quarto preview` | `quarto preview --profile ko` |

- 공통 설정(테마, 글꼴)은 `_quarto.yml`, 색은 `styles/light.scss`·`styles/dark.scss`.
- 글(`posts/`)은 한 곳에서 쓰고 두 판이 같이 쓴다. 한국어판 메뉴의 "글"은 영어판 글 목록으로 간다.
- 한쪽 페이지를 고치면 다른 쪽 같은 페이지도 맞춰 고칠 것.
- 배포 때 GitHub Actions가 두 판을 각각 빌드해서 `_site/ko/`로 합친다.

## 새 글 쓰기

1. `posts/` 아래에 `YYYY-MM-DD-짧은-영문-이름/` 폴더를 만들고 그 안에 `index.qmd`를 만든다.
   이미지는 같은 폴더에 넣고 `![설명](그림.png)`로 부른다.
2. 맨 위에 머리말을 쓴다.

   ```yaml
   ---
   title: "제목"
   date: 2026-12-10
   categories: [R, 텍스트분석]
   description: "목록에 보일 한 줄 요약"
   ---
   ```

3. 미리보기: `quarto preview` (브라우저가 열리고, 저장할 때마다 새로고침된다)
4. 올리기: 커밋하고 `master`에 푸시하면 GitHub Actions가 빌드해서 배포한다(2~3분).

Claude Code에서는 "새 글 만들어줘", "미리보기 열어줘", "사이트에 올려줘"라고 하면 된다.

## 코드 실행 결과가 있는 글

R이나 Python 코드 블록을 ```` ```{r} ```` / ```` ```{python} ````로 쓰면 실행 결과가 글에 들어간다.
실행은 **내 컴퓨터에서만** 한다: `quarto render posts/글폴더/index.qmd`를 하면 결과가 `_freeze/`에 저장되고,
GitHub에서는 그 저장본을 그대로 쓴다. `_freeze/` 폴더도 같이 커밋해야 한다.

연구 데이터(IRB 자료, 패널 원자료)는 글에 넣지 않는다. 공개 예제 데이터만 쓴다.

## 웹 화면에서 글쓰기 (Pages CMS)

1. https://app.pagescms.org 에 GitHub 계정으로 로그인하고, 이 저장소에 Pages CMS 앱을 설치한다.
2. 저장소를 열고 **글 (Posts) → 새 글 쓰기**. 저장하면 Pages CMS가 커밋하고, Actions가 사이트를 다시 빌드한다(1~2분).
3. 이미지는 `images/`에 올라가고 글에는 `/images/파일이름`으로 들어간다.
4. 편집 화면 설정은 `.pages.yml`. 코드를 실행해야 하는 글은 지금처럼 로컬에서 렌더해서 올린다.
