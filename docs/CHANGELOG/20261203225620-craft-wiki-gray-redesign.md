# 변경 기록 — 2026-12-03 22:56 KST craft.wiki 무드 그레이 위키 리디자인

// 파일명: docs/CHANGELOG/20261203225620-craft-wiki-gray-redesign.md
// 목적: moduai-pr Pages 화면을 craft.wiki 무드의 읽기 편한 그레이 위키 레이아웃으로 재디자인한 내역을 기록한다.
// 작성 일시: 2026-12-03 22:56:00 KST
// 관련 로그: docs/askLogs/ask-20261203225620.md
// 스타일 근거: moduai-dev 저장소 docs/참고자료/craft-wiki-스타일-분석.md (2026-12-03)

---

## 1. 변경 요약

`public/`의 랜딩(`index.html`)과 문서 뷰어(`docs.html`)를 craft.wiki 스타일로 재디자인했다. 다크 모드 없이 웜 그레이 라이트 팔레트(배경 `#f4f4f2`, 표면 `#ffffff`, 경계 `#e3e3df`, 잉크 `#17181c`, 액센트 `#3156b3`)에 1px 선처리를 기본으로 하고, Pretendard Variable(750~800 굵기·좁은 자간 헤드라인) + Instrument Serif 이탤릭(히어로 `worth building.` 시그니처) + Geist Mono(번호·카운트·메타) 타이포 체계를 도입했다. 좌측 탐색 패널은 카테고리 제목 1px 언더라인 + 문서 수 카운트로 정리했고, 랜딩의 문서 영역 4타일에는 앱 고유색 번호 배지를 부여했다. 콘텐츠(`public/content/`)는 변경하지 않았다.

## 2. 변경 파일 목록

| 파일 | 내용 |
|---|---|
| `public/assets/css/style.css` | 그레이 라이트 팔레트·타이포 토큰 전면 교체, 히어로·타일(번호 배지)·카드 재디자인 |
| `public/assets/css/docs.css` | 좌측 패널 270px + 본문 780px + 우측 TOC 220px 구성, 본문 타이포·코드 블록·TOC 재스타일 |
| `public/index.html` | 히어로(세리프 이탤릭 시그니처)·타일 마크업 갱신, 웹폰트 로딩 |
| `public/docs.html` | 웹폰트 로딩 추가 |
| `public/assets/js/markdown-viewer.js` | 사이드바 카테고리 제목에 문서 수(`sidebar-count`) 표기 |
| `public/assets/images/symbol.svg` | 심볼 색 `#0284C7` → `#3156B3` |
| `docs/ask.md`, `docs/todo.md`, `docs/todo.history.md`, `docs/askLogs/`, 본 문서 | 기록 갱신 |

## 3. 검증

- 로컬 서버에서 페이지·자산 7종 HTTP 200, JS 4종 `node --check` 통과, `navigation.json` 파싱 통과.
- HTML·JS 사용 클래스와 CSS 정의 정합성 확인(미정의 0건), CSS 중괄호 균형 확인.
- 미수행: 시각 스크린샷 검증(호스트 브라우저 자동화 불가) — Pages 배포 후 브라우저 확인 권장.

## 4. 비고

- 커밋·푸시·Pages 배포는 사용자 지시 대기.
- 기존 기능(사이드바 접기, 코드 복사, Mermaid, TOC 스크롤)의 클래스 훅은 모두 유지했다.
