# tsc-homepage

티에스씨 주식회사(TSC Co.,Ltd) 공식 홈페이지. 도메인 `tscompany.kr`. 회사 웹 서버에 파일을 그대로 올려 배포한다(빌드 없음).

모든 답변은 한국어로 한다.

## 스택
- 순수 HTML + CSS 정적 사이트. **JavaScript · npm · 빌드 도구 · GitHub Actions 없음.** 새로 도입하지 않는다.
- 완성 파일을 회사에 넘겨 회사 담당자가 직접 유지보수한다. 담당자용 안내는 `README.md` — 구조나 수정 방법이 바뀌면 README도 함께 고친다.
- 폰트: Google Fonts `<link>` (IBM Plex Sans KR 400–700, IBM Plex Mono 500)
- 이전 Astro 7 + Tailwind 4 구현은 로컬 브랜치 `feat/astro-setup`에 남아 있다(화면 · 문구 원본).

## 구조
- `index.html` 메인(/) · `apps/index.html` 앱 목록(/apps/) · `apps/<slug>/index.html` 앱 상세(/apps/stin/) · `apps/<slug>/support.html` 앱 고객지원(스토어 지원 URL, 개인정보처리방침 `privacy.html`)
- `css/style.css` 하나. 디자인 토큰은 맨 위 `:root` 변수(`--color-*`, `--font-*`, `--shadow-*`). 클래스는 의미 있는 이름(BEM 비슷하게 `block__part`, `block--variant`).
- **색상 리터럴은 `:root`와 `.brand-*` 정의 안에만 둔다.** 나머지 CSS · HTML(인라인 SVG 포함)은 `var(--…)`나 클래스로만 색을 쓴다. 새 색은 `:root`에 의미 있는 이름으로 추가한다. 유일한 예외는 `<meta name="theme-color">`(CSS 변수를 못 씀).
- 히어로에는 그림을 두지 않는다(회사가 직접 준 그림만 사용). SVG를 넣을 때는 요소에 class를 달고 색을 CSS에서 토큰으로 칠한다(`fill="…"` 속성에 색 금지).
- 글자 크기 · 간격 · 모서리는 토큰화하지 않는다(대부분 한 곳에서만 쓰여, 그 자리에 숫자가 보이는 편이 찾기 쉬움).
- 헤더 · 푸터는 일곱 HTML 파일(메인, 앱 목록, STIN 3개, 먹든말든 2개)에 복사되어 있다(`<!-- ===== 공통 헤더/푸터` 주석). 고칠 때 모두 같이 고친다. 푸터에는 제목 문구 없이 회사 정보만 둔다. 저작권 연도 `© 2025`는 회사가 정한 값이다(2026-12 회사가 서버에서 직접 고침). 올해 연도로 바꾸지 않는다.
- 콘텐츠(실적 · 연혁 · R&D · 앱)는 HTML에 직접 들어 있다. 개수 표시(실적 분야 버튼의 count, "서비스 N개")는 목록과 함께 손으로 맞춘다.
- 앱 브랜드 색은 `css/style.css`의 `.brand-<slug>` 클래스(`--brand-ink`, `--brand-surface`, `--brand-line`)에 한 번만 정의하고, 상세 페이지 `<body>`와 앱 목록 카드 `<article>`에 그 클래스를 붙인다.
- 이미지는 `images/`에 둔다(`logo.png`, `og-image.png`, 앱 아이콘 `apps/<slug>-icon.png` — 256px 정사각형, 모서리는 CSS로 깎음). 예외: `favicon.ico` · `apple-touch-icon.png`는 브라우저가 루트에서 직접 찾으므로 루트에 둔다.

## 링크 · 경로 규칙
- 파일 더블클릭(file://)으로도 동작해야 하므로 링크 · 이미지 · CSS 경로는 **상대경로**로 쓴다. `/`로 시작하는 루트 절대경로 금지.
- 폴더로 끝나는 링크(`apps/`) 대신 `apps/index.html`처럼 파일명까지 쓴다(file://에서는 폴더 링크가 index.html을 열지 않는다).
- 예외: `<head>`의 `canonical`, `og:url`, `og:image`는 `https://tscompany.kr/...` 절대 URL(`/apps/`, `/apps/stin/` 형태).
- 링크 대상은 높이 44px 이상(작은 글씨 링크는 padding으로 키움), 모바일 390px에서 가로 넘침 없음.

## 디자인 원칙
- 오렌지는 용도별 토큰을 지킨다: 작은 글씨 `accent-ink`, 버튼 면 `accent`, 어두운 배경 글씨 `accent-soft`
- 앱 개발은 엔지니어링과 **별도 사업**이다. 메인의 사업분야 번호(01–04)에 섞지 않고, 메뉴도 구분선 뒤에 둔다. 메인 본문에는 앱 개발 안내를 두지 않는다(메뉴로만 연결).
- 앱 상세 페이지에서만 앱 자체 브랜드 색을 포인트로 쓴다(STIN: `#9C1F6B`, `#FAEEF4`, `#EFE7EC` / 먹든말든: `#525D8B`, `#EEEFF3`, `#E3E7ED`).
- 먹든말든(구 칼캘) 문구 원본은 `../cal_cal_app` **`origin/main`**의 `README.md` · `docs/PRD.md`(로컬 main이 뒤처져 있을 수 있으니 `git fetch` 후 `git show origin/main:…`으로 읽는다). `origin/main`에는 아직 출시 안 된 기능도 들어 있으므로(예: 저녁 8시 기록 알림은 2026-12 기준 미출시), 기능을 새로 적을 때는 출시 여부를 앱 담당에게 확인한다. 무료 횟수 · 요금처럼 곧 바뀔 수치는 적지 않는다. "AI"라는 말과 감량 효과 같은 결과를 약속하는 표현은 쓰지 않는다. 아이콘은 같은 곳의 `assets/app_icon_1024.png`를 256px로 줄인 것(앱 아이콘이 바뀌면 다시 뽑는다). App Store 주소는 숫자 ID 형태(`https://apps.apple.com/kr/app/id6802026331`)로 둔다. 스토어 이름이 다음 앱 업데이트 전까지 '칼캘'이라 상세 페이지에 "이전 이름: 칼캘"을 적어 두었다.
- STIN 문구는 의약품처럼 들리는 효능 표현을 쓰지 않는다.
- PPT 배경 사진(SOLTWORKS 워터마크 스톡 이미지)은 사용하지 않는다.
- "문의하기"·"프로젝트 문의" 같은 문의 버튼(mailto, 헤더 CTA 등)은 넣지 않는다. 연락처는 푸터에 텍스트로만 표시한다. 푸터 사업자 정보(상호 · 대표자 · 사업자등록번호 · 주소 · 전화 02-2138-1240 · 이메일 `support@tscompany.kr`)는 전자상거래법 표시 항목이라 모든 페이지에 두고, 사이트 규칙과 법적 표시 의무가 부딪히면 법을 따른다. 통신판매업 신고번호는 신고증이 나오면 푸터 주석을 풀어 표시한다(그 전에는 HTML 주석으로만 둔다). 영문 회사명은 사업자등록증 · D-U-N-S 표기 그대로 `TSC Co.,Ltd`(쉼표 뒤 띄어쓰기 · 끝 마침표 없음). 예외: STIN 고객지원 페이지(`apps/stin/support.html`)는 앱 문의 이메일 `kyomdev@gmail.com`을 글자로만 표시하고(mailto 없음), 전화번호는 넣지 않는다.
- 파비콘(`favicon.ico`, `apple-touch-icon.png`)은 로고의 아이콘 부분, 링크 미리보기(`images/og-image.png`)는 로고 전체로 만들었다. 로고가 바뀌면 함께 다시 만든다.
- 메인 히어로 오른쪽에 `images/logo.png`를 크게(400px, `img.hero__mark`, 1024px 이상에서만) 둔다. 원본이 649px라 더 키우면 흐려진다. 로고 아래 글씨와 겹치므로 히어로에는 "TECHNICAL SERVICE & CONSULTING" 소제목을 두지 않는다.
- 한국어 문단에는 `word-break: keep-all`이 기본 적용되어 있다(body). 앱 페이지(`.app-hero`, `.app-detail`)에는 `text-wrap: pretty`도 걸어 마지막 줄에 한두 단어만 남지 않게 한다. 큰 제목 · 설명은 뜻이 끊기는 자리에 `<br />`, 떨어지면 어색한 말은 `&nbsp;`로 묶는다(먹든말든 소개 참고). 줄바꿈은 1440 · 1024 · 768 · 390px에서 글꼴이 다 받아진 뒤 확인한다.
- 자리표시(`[…]`) 텍스트를 화면에 노출하지 않는다. 문구 · 수치를 지어내지 않는다.
- 주요실적은 JS 탭 대신 분야별 제목 + 목록을 차례로 보여주고, 위에 분야 바로가기 앵커 링크를 둔다.
- 헤더: 모바일은 로고 줄이 스크롤되어 올라가고 메뉴 줄(한 줄 가로 스크롤)만 상단에 붙는다(`.site-header`의 `top: -68px` = 위 여백 12px + 로고 56px — 로고 크기를 바꾸면 같이 고친다). 768px 이상은 헤더 전체 sticky.

## 확인 방법
- `index.html`을 브라우저로 직접 열어 확인(서버 불필요). 데스크톱 1440px · 모바일 390px 두 폭에서 본다.
- 배포: 회사 서버 웹 루트에 파일을 그대로 업로드(서버 종류 · 방법은 아직 미정). push · PR · 배포는 사용자 확인 후에만.

## STIN 개인정보처리방침 (`apps/stin/privacy.html`, 자리만 있음)
- 지금은 '출시 전에 게시' 안내 + 확정된 사실(처리자 · 보호책임자 · 이메일)만 화면에 보이고, 법정 항목 뼈대는 HTML 주석에 있다. 미확정 내용을 화면에 쓰거나 지어내지 않는다. `noindex`가 걸려 있고 다른 페이지에서 링크하지 않는다 — 본문을 채운 뒤 noindex를 지우고 support.html에서 링크한다.
- 지금까지 정해진 것: 처리자 티에스씨 주식회사, 개인정보 보호책임자 김무겸, 문의 이메일 kyomdev@gmail.com.
- 로그인은 카카오 외 다른 소셜 로그인도 추가할 예정(어느 서비스인지 미정) — 확정되면 서비스별로 받는 항목을 적는다.
- 회사명 · 주소 등은 홈페이지 푸터 · 스토어 판매자 정보와 글자 단위로 같게 쓴다.

## 먹든말든 고객지원 (`apps/meokdeunmaldeun/support.html`)
- 공개 페이지다. 먹든말든 소개 페이지의 정보 표 · 맨 아래 링크에서 이동한다(STIN과 같은 방식). 문의 이메일은 푸터와 같은 `support@tscompany.kr`(글자로만, mailto 없음).
- App Store 지원 URL은 `https://tscompany.kr/apps/meokdeunmaldeun/support.html`(STIN과 같은 `support.html` 파일 형태). 개인정보처리방침 · 이용약관은 같은 폴더의 `privacy.html` · `terms.html`로 만들 예정이며, 원문(`cal_cal_app` `docs/privacy_policy.md` · `docs/terms_of_service.md`)을 글자 그대로 옮기고 시행일이 정해지기 전에는 시행 중으로 공개하지 않는다.
- 앱 메뉴 이름은 버전마다 바뀔 수 있어(예: 고객지원 → 문의 및 피드백) "설정 화면에서"처럼 넓게 쓴다. 구독 FAQ는 구독 출시 전까지 주석.
