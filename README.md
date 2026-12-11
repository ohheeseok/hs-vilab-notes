# 개념 노트 사이트

15편의 학습 노트를 한 장에서 보는 정적 사이트입니다. 보드는 `index.html`이고
검색창과 종류 필터가 붙어 있습니다. 노트 본문은 조판(한성대·VILAB 브랜드 토큰)이
적용된 HTML이고, 서체는 `assets/fonts/`의 WOFF2를 한 번만 내려받아 씁니다.

## 갱신

노트 원본은 로컬 워크스페이스에 있습니다. 노트를 고친 뒤:

```
python3 tools/build_notes_site.py --push
```

이 명령이 md를 HTML로 다시 뽑고, PDF를 복사하고, 보드를 갱신한 뒤 커밋·푸시합니다.
GitHub Pages는 `main` 브랜치 루트를 그대로 게시합니다.

## 구성

- `index.html` — 보드(검색, 종류 필터)
- `notes/<주제>/` — 개념 노트
- `lessons/` — MIT 6.S184 과외 노트
- `papers/` — 미분방정식 발행본
- `pdf/` — PDF가 있는 노트
- `assets/` — 공용 서체
