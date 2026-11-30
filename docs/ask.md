# 요청 기록 — moduai-pr

## 2026-11-30 — intro 문서 전체 검토 요청

사용자 요청(요약):
> `https://moduai-pr.smartflex.org/docs.html#intro/01-overview` 및 `#intro/` 하위 전체를 검토해 달라. 원본은 `public/content/intro/`다.

**처리 요약**:
- `public/content/intro/` 13개 문서 전체 검토(읽기 전용). 콘텐츠 수정 없음.
- 발견: 번호 체계 어긋남(overview의 "11. 비전" 링크 vs 실제 03-vision), 02-architecture만 메타주석 형식 상이, 12-issues-improvements 빈 스캐폴드, 1R 사업계획서 확정 내용(6단계 기간·수익원)의 사이트 미반영.
- 수정은 사용자 승인 후 별도 작업으로 진행 예정.

**처리 상태**: ✅ 완료(검토·보고, 코드 변경 없음)
**완료 일시**: 2026-11-30 06:25:00 UTC (KST 2026-11-30 15:25)
**관련 로그**: `docs/askLogs/ask-20261130062300.md`

---

## 2026-11-29 — GitHub Pages 로컬 미리보기(server 필요 여부) 문의

사용자 질문:
> 깃헙 페이지인데 현제 로컬에서 보이게 하려면 서버로 띄워야 하는거야?

**답변 요약**:
- `docs.html`이 `fetch()`로 `navigation.json`과 마크다운을 읽으므로 `file://` 직접 열기는 CORS로 차단된다.
- 로컬 정적 서버를 띄우고 `public/`을 루트로 서빙하면 된다: `python3 -m http.server 8000 --directory public` → `http://localhost:8000/`.
- CDN(marked.js·highlight.js·mermaid) 사용으로 인터넷 연결이 필요하다. 포트 39741은 OpenCode 전용과 별개다.

**처리 상태**: ✅ 완료(안내 전용, 코드 변경 없음)
**완료 일시**: 2026-11-29 01:11:56 UTC
**관련 로그**: `docs/askLogs/ask-20261129011156.md`

---

## 2026-11-27 — 강의 가이드 스타일 기준 가이드 수립 및 docs 전면 디자인 리팩토링

사용자 요청:
> 강의 가이드 부분의스타일이 엉망인데 메인 페이지 만 스타일이 적용된거 같아 . 스타일의 기준과 가이드를 정해야 할거 같아

**요청 해석(적용한 기본값)**:
- 원인 분석: `index.html`에 비해 `docs.html`(강의/가이드 뷰어)의 컨테이너 폭 미제한, 마크다운 본문 타이포그래피 정밀도 부족, 사이드바와 본문의 레이아웃 불균형 등으로 인해 디자인 완성도가 떨어져 보임.
- 조치 방안:
  1. **스타일 기준 문서 수립**: `docs/스타일-가이드.md`에 색상(ChatGPT 라이트), 타이포그래피 스케일, 여백/패딩, 컴포넌트 규격(사이드바, 본문, TOC, 코드블록, 콜아웃, 버튼) 명문화.
  2. **`github-markdown-light.css` 표준 베이스 도입**: 검증된 GitHub 공식 마크다운 라이트 스타일을 기반으로 적용하여 마크다운 본문의 모든 요소(H1~H6, 리스트, 표, 체크박스 등)를 최상급 완성도로 보장.
  3. **`docs.css` 및 `style.css` 전면 리팩토링**: 1400px 중앙 컨테이너, 미려한 사이드바 네비게이션, 코드 블록 복사 버튼, 세련된 이전/다음 카드 적용.

**처리 상태**: ✅ 완료 (스타일 가이드 제정 및 전면 리팩토링 푸시 완료)
**완료 일시**: 2026-11-27 05:36:00 UTC (KST 2026-11-27 14:36:00)
**관련 로그**: `docs/askLogs/ask-20261127053600.md`

---

## 2026-11-27 — 화면 미반영 원인 진단 및 Actions 배포 완료·CNAME 적용

사용자 질문:
> 왜 바뀐게 없지 https://moduai-pr.smartflex.org/

**원인 분석 및 조치**:
- 원인 1: 첫 번째 Actions 배포 작업이 아티팩트 메타데이터 API 일시 지연으로 실패했었음.
- 조치 1: `gh run rerun`으로 즉시 재실행하여 초록색 성공(✓) 배포 완료.
- 원인 2: `public/CNAME` 파일 누락 시 도메인 매핑 유지 위험 → `public/CNAME` 생성 및 푸시(`f26f6f5`).
- 원인 3: 브라우저 캐시 → curl 실측 결과 라이브 서버는 최신 HTML 서빙 중 확인, 강력 새로고침(`Ctrl + F5`) 안내.

**처리 상태**: ✅ 완료
**완료 일시**: 2026-11-27 05:30:00 UTC (KST 2026-11-27 14:30:00)
**관련 로그**: `docs/askLogs/ask-20261127053000.md`

---

## 2026-11-27 — Git 푸시 거부 해결 및 원격 워크플로우 커밋 Rebase 푸시 완료

사용자 요청:
> To github-xtx9:xtx9/moduai-pr.git
>  ! [rejected]        main -> main (fetch first)
> error: failed to push some refs to 'github-xtx9:xtx9/moduai-pr.git'

**원인 및 해결**:
- 원인: GitHub 웹에서 Actions 워크플로우(`static.yml`)를 커밋(`f66d381`)하여 원격이 앞서 있었음.
- 조치: `git pull --rebase origin main`으로 충돌 없이 병합 후 `git push origin main` 성공(`d352ce4`).

**처리 상태**: ✅ 완료 (rebase 및 push 완료)
**완료 일시**: 2026-11-27 05:26:00 UTC (KST 2026-11-27 14:26:00)
**관련 로그**: `docs/askLogs/ask-20261127052600.md`

---

## 2026-11-27 — 심볼 적용·사이드바 토글·이모티콘 정돈·ChatGPT 라이트 모드 개편

사용자 요청:
> 사이트 심볼은 /mnt/e/up/0-project/git/xtx9999/moduai-dev/docs/참고자요/심볼/심볼.svg 으로 해주고 왼쪽 사이드 바는 토글되게 해줘 . 그리고 과도한 이모티콘은 자제 해 깔끔한 문서야 되니까. 테마를 chatgpt 라이트 모드로 해줘

**요청 해석(적용한 기본값)**:
- 심볼: `moduai-dev/docs/참고자요/심볼/심볼.svg` 원본을 `public/assets/images/symbol.svg`로 복사하여 파비콘 및 헤더 로고로 적용.
- 사이드바 토글: 상단 토글 버튼(`<button class="sidebar-toggle-btn">`) 및 `localStorage` 기반 상태 보존 지원.
- 이모티콘 정돈: 사이드바, 본문 마크다운, 랜딩 페이지에서 장식용 이모티콘 배제 및 미니멀 테크 스타일 정돈.
- 테마: ChatGPT 라이트 모드(화이트 `#ffffff`, 사이드바 `#f9f9f9`, 차콜 텍스트 `#0d0d0d`, 미니멀 보더 `#e5e5e5`, 라이트 Mermaid) 전면 개편.

**처리 상태**: ✅ 완료 (심볼 탑재, 토글 구현, 이모지 제거, ChatGPT 라이트 테마 전환 완료)
**완료 일시**: 2026-11-27 05:23:00 UTC (KST 2026-11-27 14:23:00)
**관련 로그**: `docs/askLogs/ask-20261127052300.md`

---

## 2026-11-27 — GitHub 저장소(xtx9/moduai-pr) Pages 웹 화면별 설정 절차 안내

사용자 요청:
> 이제 깃헙 주소에 가서 페이지 설정을 어떻게 하지

**요청 해석(적용한 기본값)**:
- 대상: `https://github.com/xtx9/moduai-pr`
- 원격 상태 실사: 사용자가 커밋 `ae6dc68`로 `public/` 구조를 `origin/main`에 이미 정상 푸시 완료함 확인.
- 작업 내용:
  1. GitHub Pages 웹 화면에서 `GitHub Actions`를 통한 `public/` 배포 설정 절차 안내 (Static HTML 템플릿의 `path: './public'` 설정).
  2. Custom domain(`moduai-pr.smartflex.org`) 등록 절차.
  3. DNS 확인 및 `Enforce HTTPS` 체크박스 활성화 절차.
- 산출: 단계별 가이드 안내 및 기록 완료.

**처리 상태**: ✅ 완료 (GitHub Actions public 배포 4단계 안내 완료)
**완료 일시**: 2026-11-27 04:46:00 UTC (KST 2026-11-27 13:46:00)
**관련 로그**: `docs/askLogs/ask-20261127044600.md`

---

## 2026-11-27 — 웹 루트 보안 노출 방지를 위한 public/ 하위 디렉토리 분리

사용자 요청:
> 디렉토리 루트를 공개하면 위험하잖아 하위 구조 디렉토리 만들어서 하는게 좋지 않아 ?

**요청 해석(적용한 기본값)**:
- 원인 분석: 저장소 루트(`/`)를 그대로 웹 루트로 서비스할 경우, 내부 파일(`.env.example`, `package.json`, `AGENTS.md`, `docs/askLogs/` 등)이 웹 브라우저 URL 경로로 노출될 수 있는 보안 리스크를 방지하고자 함.
- 조치 방안:
  1. `moduai-dev`와 동일하게 웹 서비스 전용 디렉터리인 **`public/`**을 생성하고 웹 자산(`index.html`, `docs.html`, `assets/`, `content/`, `.nojekyll`)을 `public/` 하위로 이동 격리.
  2. 내부 관리 폴더(`docs/`, `scripts/`, 설정 파일 등)와 웹 서빙 경로를 완전 분리.
  3. GitHub Pages에서 `public/`을 안전하게 배포하는 방법(GitHub Actions의 Static HTML 템플릿 연동) 안내 및 가이드 갱신.

**처리 상태**: ✅ 완료 (public/ 격리 이동 및 Actions 배포 가이드 갱신 완료)
**완료 일시**: 2026-11-27 04:38:45 UTC (KST 2026-11-27 13:38:45)
**관련 로그**: `docs/askLogs/ask-20261127043845.md`

---

## 2026-11-27 — GitHub Pages 구조화 및 Zero-Build 랜딩/강의 뷰어 플랫폼 구축

사용자 요청:
> 현재 내 /mnt/e/up/0-project/git/xtx9999/moduai-pr 디렉토릴를 검토해서 내 깃헙 Page를 만들기 좋은 구조로 해줘 . 난 참고로 md 문서를 왼쪽 사이드바와 본문 강의 형식으로 깔끔한 스타일과 랜딩 소개 페이지등을 만들꺼야 md 문서를 자동으로 hrml 문서로 파싱 해주는 js 도 필요하고 . 그래프 그려주는 js 도 필요하고 css 도 분리하고 . Page 설정 이전에 디렉토리 구조를 좀더 구조화한다음에 Page 설정 하는게 좋겠어

**요청 해석(적용한 기본값)**:
- 목표: GitHub Pages(`/ (root)`) 기반으로 추가 빌드 도구 없이 동작하는 모던 정적 웹사이트 및 마크다운 강의/문서 뷰어 플랫폼 구축.
- 아키텍처:
  1. **루트 레이아웃**: `index.html`(랜딩 소개 페이지), `docs.html`(강의/문서 뷰어 페이지), `.nojekyll`
  2. **에셋 분리**: `assets/css/`(`style.css`, `docs.css`), `assets/js/`(`app.js`, `markdown-viewer.js`, `diagram-renderer.js`)
  3. **콘텐츠 분리**: `content/` 폴더에 마크다운 파일 배치 및 `content/navigation.json`을 통해 사이드바 목차 자동 생성
  4. **파싱 & 다이어그램**: `marked.js` + `highlight.js` (실시간 MD -> HTML 파싱 및 문법 강조), `mermaid.js` (코드블록 기반 그래프/다이어그램 렌더링)
- 산출: 정적 사이트 소스 일체, 샘플 소개 및 강의 마크다운 문서군.

**처리 상태**: ✅ 완료 (Zero-Build 구조 개편 및 랜딩/강의 뷰어 구축 완료)
**완료 일시**: 2026-11-27 04:35:00 UTC (KST 2026-11-27 13:35:00)
**관련 로그**: `docs/askLogs/ask-20261127043500.md`

---

## 2026-11-05 — 모두의 AI 저장소 AI 에이전트 로컬 격리 및 권한 설정

사용자 요청(공용 요청 원문 발췌):

> 모두의 AI 프로젝트 관련 저장소 6곳(`moduai`, `moduai-dev`, `moduai-pr`, `moduai-Report`, `moduai-cdn`, `moduai-doc`)을 대상으로,
> 각 AI 에이전트가 각 디렉토리에 읽고 쓰고 수정·삭제할 수 있는 퍼미션을 정하고,
> 전역 설정이 아닌 저장소 로컬(격리) 환경으로 설정하며,
> 모든 절차와 변경 사항을 공용 문서 저장소 `E:\up\0-project\git\xtx9999\doc\AI\모두의ai`에 기록할 것.

이 저장소의 역할: 프레젠테이션·프론트엔드·GitHub Pages 저장소

---

## 2026-11-26 — GitHub Pages 대비 리포지토리 위생 정리

사용자 요청:
> /mnt/e/up/0-project/git/xtx9999/moduai-pr 이 저장소에 깃헙 페이지를 만드는데 현재 불필요하거나 보안등 문제되는 정보들이 존재 할거 같아. 깔끔 하게 깃헙 페이지 만드는데만 남기고 나머지는 정리해줘

**요청 해석(적용한 기본값)**:
- 목적: 공개(Pages) 대비 위생 정비 — 개인 식별·환경 특정 정보 최소화, 산출물 중심 재구성 기반 마련
- 선행 실측: 추적 파일 시크릿 스캔 → 매칭 0건, 실제 키(`.env`)는 무시·미추적(히스토리 유입 없음)
- 원칙: 기록 문서(`.md` 원문 인용·`askLogs` 쓰기 전용) 원문성 존중 → 자동 수정 없이 노출 등급 분류 후 판정
- 비기록 파일 편집 2건 수행(추적 파일 삭제 0건) — 기록 문서는 원문성 보존 판정

**처리 상태**: ✅ 정리 완료 / 사이트 산출물·도구 선택 대기
**완료 일시**: 2026-11-26 05:22 UTC
**관련 로그**: `docs/askLogs/ask-20261126052250.md`
