# tsc-homepage

티에스씨 주식회사(TSC Co., Ltd.) 공식 홈페이지. 도메인 `tscompany.kr`. 회사 웹 서버에 파일을 그대로 올려 배포한다(빌드 없음). GitHub Pages는 쓰지 않으므로 `CNAME` 파일은 두지 않는다.

모든 답변은 한국어로 한다.

## 스택
- 순수 HTML + CSS 정적 사이트. **JavaScript · npm · 빌드 도구 · GitHub Actions 없음.** 새로 도입하지 않는다.
- 완성 파일을 회사에 넘겨 비개발자 담당자가 직접 유지보수한다. 담당자용 안내는 `README.md` — 구조나 수정 방법이 바뀌면 README도 함께 고친다.
- 폰트: Google Fonts `<link>` (IBM Plex Sans KR 400–700, IBM Plex Mono 500)
- 이전 Astro 7 + Tailwind 4 구현은 로컬 브랜치 `feat/astro-setup`에 남아 있다(화면 · 문구 원본).

## 구조
- `index.html` 메인(/) · `apps/index.html` 앱 목록(/apps/) · `apps/<slug>/index.html` 앱 상세(/apps/stin/)
- `css/style.css` 하나. 디자인 토큰은 맨 위 `:root` 변수(`--color-*`, `--font-*`, `--shadow-*`). 클래스는 의미 있는 이름(BEM 비슷하게 `block__part`, `block--variant`).
- **색상 리터럴은 `:root`와 `.brand-*` 정의 안에만 둔다.** 나머지 CSS · HTML(인라인 SVG 포함)은 `var(--…)`나 클래스로만 색을 쓴다. 새 색은 `:root`에 의미 있는 이름으로 추가한다. 유일한 예외는 `<meta name="theme-color">`(CSS 변수를 못 씀).
- 히어로에는 그림을 두지 않는다(회사가 직접 준 그림만 사용). SVG를 넣을 때는 요소에 class를 달고 색을 CSS에서 토큰으로 칠한다(`fill="…"` 속성에 색 금지).
- 글자 크기 · 간격 · 모서리는 토큰화하지 않는다(대부분 한 곳에서만 쓰여, 그 자리에 숫자가 보이는 편이 비개발자에게 찾기 쉬움).
- 헤더 · 푸터는 세 파일에 복사되어 있다(`<!-- ===== 공통 헤더/푸터` 주석). 고칠 때 세 파일 모두 같이 고친다. 푸터 제목 문구만 페이지마다 다르다.
- 콘텐츠(실적 · 연혁 · R&D · 앱)는 HTML에 직접 들어 있다. 개수 표시(실적 분야 버튼의 count, "서비스 N개", 메인 핵심 숫자)는 목록과 함께 손으로 맞춘다.
- 앱 브랜드 색은 `css/style.css`의 `.brand-<slug>` 클래스(`--brand-ink`, `--brand-surface`, `--brand-line`)에 한 번만 정의하고, 상세 페이지 `<body>`와 앱 목록 카드 `<article>`에 그 클래스를 붙인다.
- 이미지는 `images/`에 둔다(`logo.png`, `og-image.png`). 예외: `favicon.ico` · `apple-touch-icon.png`는 브라우저가 루트에서 직접 찾으므로 루트에 둔다.

## 링크 · 경로 규칙
- 파일 더블클릭(file://)으로도 동작해야 하므로 링크 · 이미지 · CSS 경로는 **상대경로**로 쓴다. `/`로 시작하는 루트 절대경로 금지.
- 폴더로 끝나는 링크(`apps/`) 대신 `apps/index.html`처럼 파일명까지 쓴다(file://에서는 폴더 링크가 index.html을 열지 않는다).
- 예외: `<head>`의 `canonical`, `og:url`, `og:image`는 `https://tscompany.kr/...` 절대 URL(`/apps/`, `/apps/stin/` 형태).
- 링크 대상은 높이 44px 이상(작은 글씨 링크는 padding으로 키움), 모바일 390px에서 가로 넘침 없음.

## 디자인 원칙 (A 시안 · Precision)
- 기준 시안: Claude 디자인 캔버스 "TSC 홈페이지 시안"의 A 시안(Main, Apps 아트보드)
- 오렌지는 용도별 토큰을 지킨다: 작은 글씨 `accent-ink`, 버튼 면 `accent`, 그래픽 `accent-bright`(텍스트 금지), 어두운 배경 글씨 `accent-soft`
- 앱 개발은 엔지니어링과 **별도 사업**이다. 메인의 사업분야 번호(01–04)에 섞지 않고, 메뉴도 구분선 뒤에 둔다. 메인에서는 하단 한 줄 배너로만 안내한다.
- 앱 상세 페이지에서만 앱 자체 브랜드 색을 포인트로 쓴다(STIN: `#9C1F6B`, `#FAEEF4`, `#EFE7EC`).
- STIN 문구는 의약품처럼 들리는 효능 표현을 쓰지 않는다.
- PPT 배경 사진(SOLTWORKS 워터마크 스톡 이미지)은 사용하지 않는다.
- "문의하기"·"프로젝트 문의" 같은 문의 버튼(mailto, 헤더 CTA 등)은 넣지 않는다. 연락처는 푸터에 텍스트로만 표시한다(전화 · 이메일 미정 → 표시 안 함).
- 파비콘(`favicon.ico`, `apple-touch-icon.png`)은 로고의 아이콘 부분, 링크 미리보기(`images/og-image.png`)는 로고 전체로 만들었다. 로고가 바뀌면 함께 다시 만든다.
- 한국어 문단에는 `word-break: keep-all`이 기본 적용되어 있다(body).
- 자리표시(`[…]`) 텍스트를 화면에 노출하지 않는다. 문구 · 수치를 지어내지 않는다.
- 주요실적은 JS 탭 대신 분야별 제목 + 목록을 차례로 보여주고, 위에 분야 바로가기 앵커 링크를 둔다.
- 헤더는 모바일에서 고정하지 않고 메뉴를 한 줄 가로 스크롤, 768px 이상에서만 sticky.

## 확인 방법
- `index.html`을 브라우저로 직접 열어 확인(서버 불필요). 데스크톱 1440px · 모바일 390px 두 폭에서 본다.
- 배포: 회사 서버 웹 루트에 파일을 그대로 업로드(서버 종류 · 방법은 아직 미정). push · PR · 배포는 사용자 확인 후에만.
