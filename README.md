# lectior0902.github.io

Quarto로 만든 개인 사이트. 주소: https://lectior0902.github.io

예전 Jekyll 블로그는 `jekyll-backup` 브랜치에 그대로 있고, 글은 [study-log](https://github.com/lectior0902/study-log) 저장소로 옮겼다.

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
