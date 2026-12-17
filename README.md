# 티에스씨 주식회사 홈페이지

주소: https://tscompany.kr

HTML과 CSS 파일만으로 만든 홈페이지입니다.

## 파일 구조

```
index.html              메인 페이지 (회사소개 · 사업분야 · 주요실적 · 연구개발 · 연혁)
apps/index.html         앱 개발 사업 목록 페이지
apps/stin/index.html    STIN 앱 소개 페이지
apps/stin/support.html  STIN 고객지원 페이지 (앱스토어에 '지원 URL'로 등록할 주소)
apps/stin/privacy.html  STIN 개인정보처리방침 (지금은 준비 중 안내만 있음)
apps/meokdeunmaldeun/index.html  먹든말든(구 칼캘) 앱 소개 페이지
apps/meokdeunmaldeun/support.html  먹든말든 고객지원 페이지 (앱스토어에 '지원 URL'로 등록할 주소)
images/apps/            앱 아이콘 (예: meokdeunmaldeun-icon.png)
css/style.css           모든 페이지의 디자인(색 · 글꼴 · 간격)
images/logo.png         로고
images/og-image.png     카카오톡 · 문자 등으로 링크를 보낼 때 뜨는 미리보기 그림
favicon.ico             브라우저 탭 아이콘 (맨 바깥 폴더에 그대로 두기)
apple-touch-icon.png    아이폰 홈 화면 아이콘 (맨 바깥 폴더에 그대로 두기)
README.md               이 안내 문서 (서버에 올리지 않아도 됨)
```

> 새 그림은 `images/` 폴더에 넣습니다. 단, `favicon.ico`와 `apple-touch-icon.png`는 일부 브라우저가 맨 바깥 폴더에서 바로 찾기 때문에 옮기지 않습니다.

## 미리보기

`index.html`을 더블클릭하면 브라우저에서 열립니다. 메뉴 · 링크 · 그림이 모두 그대로 동작합니다.

## 배포 (홈페이지에 반영하기)

회사 웹 서버의 홈페이지 폴더(웹 루트)에 위 파일들을 폴더 구조 그대로 올리면 반영됩니다. 서버에 따로 설치하거나 설정할 프로그램은 없습니다.

- 도메인(tscompany.kr) 연결과 HTTPS 인증서는 서버(호스팅) 쪽에서 설정합니다.
- 도메인이 바뀌면 일곱 HTML 파일 `<head>` 안의 `https://tscompany.kr/…` 주소(canonical, og:url, og:image)도 새 도메인으로 고칩니다.

## 자주 하는 수정

### 주요실적 추가 — `index.html`

1. `<!-- 주요실적` 주석을 찾습니다.
2. 해당 분야(설계 · 컨설팅 · 해외사업) 목록의 마지막 줄을 복사해 바로 아래에 붙입니다.
   ```html
   <li><span class="num">12</span><span class="name">새 실적 이름</span></li>
   ```
3. 번호(`num`)를 다음 번호로, 이름(`name`)을 새 실적으로 고칩니다.
4. 목록 위쪽 바로가기 버튼의 개수도 고칩니다. 예: `설계 <span class="count">11</span>` → `12`

국가 R&D 과제는 `<!-- 연구개발` 아래 `<li>…</li>` 덩어리를 복사해 맨 위(최신순)에 붙이고 기간 · 과제명 · 기관을 고칩니다.

### 연혁 추가 — `index.html`

`<!-- 연혁` 아래에서
- 같은 해의 항목이면: 그 연도 블록 안에 `<li>새 항목</li>` 한 줄을 추가합니다.
- 새 연도면: `<div class="history-year"> … </div>` 덩어리를 통째로 복사해 맨 아래에 붙이고 연도와 항목을 고칩니다. 가장 마지막 연도에는 오렌지색 선이 자동으로 그어집니다.

### 연락처 · 사업자 정보 — 7개 파일 모두

푸터의 사업자 정보(상호 · 대표자 · 사업자등록번호 · 주소 · 전화)는 전자상거래법에 따라 모든 페이지에 보여야 하므로 지우지 않습니다. 고칠 때는 **일곱 파일 모두**(`index.html`, `apps/index.html`, `apps/stin/index.html`, `apps/stin/support.html`, `apps/stin/privacy.html`, `apps/meokdeunmaldeun/index.html`, `apps/meokdeunmaldeun/support.html`)의 `<!-- ===== 공통 푸터` 안을 같이 고칩니다.

```html
<dt>전화</dt>
<dd>02-2138-1240</dd>
```

이메일 `support@tscompany.kr`은 전화 줄 아래에 있습니다.

통신판매업 신고번호는 아직 신고 전이라 이메일 줄 아래에 주석(`<!-- … -->`)으로만 넣어 두었습니다. 신고증이 나오면 주석 표시를 지우고 번호를 넣습니다.

회사 영문 이름은 사업자등록증 · D-U-N-S 표기 그대로 `TSC Co.,Ltd`로 씁니다(쉼표 뒤 띄어쓰기 · 끝 마침표 없음).

> 디자인 방침상 "문의하기" 같은 버튼은 넣지 않고, 연락처는 푸터에 글자로만 표시합니다.

### 메뉴 · 회사 정보 수정 — 7개 파일 모두

헤더(맨 위 메뉴)와 푸터(맨 아래 회사 정보)는 일곱 HTML 파일에 똑같이 복사되어 있습니다.
`<!-- ===== 공통 헤더` / `<!-- ===== 공통 푸터` 주석이 붙은 부분을 고칠 때는 **일곱 파일을 모두 같이** 고쳐 주세요. 앱 페이지를 새로 만들면 그 파일도 여기에 더해집니다.
(하위 폴더 파일은 링크 앞에 `../`, `../../`가 붙어 있는 것만 다릅니다.)

푸터의 저작권 연도(`© 2025`)는 회사가 정한 값이라 해가 바뀌어도 그대로 둡니다. 바꿀 일이 생기면 일곱 파일에서 함께 고칩니다.

### 앱 추가

예: 새 앱 이름이 "ABC"라면

1. `css/style.css`에서 `.brand-stin { … }` 덩어리를 찾아 바로 아래에 복사해 붙이고, 이름을 `.brand-abc`로, 색 3가지를 새 앱의 브랜드 색으로 바꿉니다.
   ```css
   .brand-abc {
     --brand-ink: #……;      /* 포인트 글씨 · 테두리 */
     --brand-surface: #……;  /* 옅은 배경 */
     --brand-line: #……;     /* 카드 테두리 */
   }
   ```
2. `apps/stin` 폴더를 통째로 복사해 `apps/abc` 폴더를 만듭니다.
3. `apps/abc/index.html`을 열어 내용을 바꿉니다.
   - `<head>` 안: `<title>`, `description`, `canonical`, `og:title`, `og:description`, `og:url` (주소는 `https://tscompany.kr/apps/abc/`)
   - `<body class="brand-stin">` → `<body class="brand-abc">`
   - 본문의 앱 이름 · 설명 · 특징 · 사용 순서
4. `apps/index.html`을 열어 `<article class="app-card brand-stin"> … </article>` 덩어리를 복사해 원하는 자리에 붙이고
   `brand-stin` → `brand-abc`, 이름 · 설명 · 링크(`stin/index.html` → `abc/index.html`)를 고칩니다.
   카드는 파일에 적힌 순서대로 보이므로(위에 있는 카드가 먼저), 순서를 바꾸려면 `<article>` 덩어리를 통째로 옮깁니다.
5. 같은 파일의 "서비스 N개" 개수를 고칩니다.
6. 새 상세 페이지도 헤더 · 푸터가 복사된 파일이 되므로, 모든 HTML 파일의 `공통 헤더` · `공통 푸터` 주석에 적힌 파일 수 · 목록과 이 README의 파일 목록에 추가합니다.

> 앱 개발은 메인 페이지의 사업분야(01–04)에는 넣지 않습니다.

앱 페이지 문구를 고친 뒤 줄이 어색하게 끊기면(한두 단어만 다음 줄로 넘어가는 경우) 두 가지로 다듬습니다.
- 뜻이 끊기는 자리에서 줄을 바꾸고 싶으면 그 자리에 `<br />`를 넣습니다(예: 먹든말든 소개의 큰 제목 · 설명).
- 떨어지면 어색한 말은 띄어쓰기를 `&nbsp;`로 바꿔 한 덩어리로 묶습니다(예: `만들&nbsp;수&nbsp;있음`).
휴대폰 폭(390px)에서도 함께 확인합니다. `<br />`는 휴대폰에서도 줄을 바꾸므로 넣은 뒤 짧은 줄이 생기지 않는지 봅니다.

앱 아이콘은 `images/apps/앱이름-icon.png`(정사각형, 256×256)로 넣습니다. 모서리는 화면에서 자동으로 둥글게 깎이므로 네모난 원본 그대로 넣으면 됩니다. 먹든말든 카드 · 상세 페이지의 `app-card__icon`, `app-hero__icon` 줄을 복사해 파일 이름만 바꿉니다. 아이콘을 바꿀 때는 같은 이름으로 덮어쓰면 됩니다.

앱 화면 이미지를 넣으려면 `images/apps/` 폴더에 그림을 넣고, 각 파일 안의 "앱 화면 이미지가 생기면" 주석을 따라 한 줄을 바꾸면 됩니다.

### 먹든말든 고객지원 페이지 — `apps/meokdeunmaldeun/support.html`

먹든말든 소개 페이지(`apps/meokdeunmaldeun/index.html`)의 정보 표와 맨 아래에서 이 페이지로 이동합니다.

- 문의 이메일(`support@tscompany.kr`)은 연락처 표의 "문의 이메일" 줄에서 바꿉니다. 푸터의 이메일과 같은 주소이니 바꿀 때 함께 고칩니다.
- 답변 시간이 정해지면 "답변" 주석을 풀고 고칩니다.

구독이 출시되면 자주 묻는 질문 안의 구독 질문 주석을 풉니다. 개인정보처리방침 · 이용약관 페이지를 만들면 맨 아래 주석을 따라 링크를 추가합니다.

### STIN 고객지원 페이지 — `apps/stin/support.html`

- 자주 묻는 질문은 `<dl class="faq">` 안에 `<div><dt>질문</dt><dd>답</dd></div>` 한 쌍씩 추가합니다.
- 앱 문의 이메일은 연락처 표의 `문의 이메일` 줄에서 바꿉니다. 앱 문의는 이메일로만 받으므로 전화번호는 넣지 않습니다.

### STIN 개인정보처리방침 — `apps/stin/privacy.html`

지금은 '출시 전에 게시합니다' 안내와 처리자 · 보호책임자 · 문의 이메일만 보입니다. 채워야 할 항목 목록은 파일 안 주석(`처리방침 본문 자리`)에 있습니다.
내용이 확정되면 (1) 항목을 주석 밖으로 꺼내 쓰고, (2) 머리말 문장을 바꾸고, (3) `<head>`의 `noindex` 줄을 지우고, (4) `support.html` 주석 자리에 이 페이지 링크를 넣습니다.

### 로고 교체

1. `images/logo.png`를 새 로고로 바꿉니다(파일 이름 그대로).
2. **아래 세 파일도 새 로고로 다시 만들어야 합니다.** 그렇지 않으면 브라우저 탭 · 링크 미리보기에 옛 로고가 남습니다.
   - `favicon.ico` — 로고의 아이콘 부분만, 48×48 (온라인 "favicon generator"로 만들 수 있음)
   - `apple-touch-icon.png` — 로고의 아이콘 부분만, 180×180
   - `images/og-image.png` — 로고 전체, 1200×630, 흰 배경
3. 메인 히어로 오른쪽의 큰 로고도 같은 `images/logo.png`를 쓰므로 따로 바꿀 필요가 없습니다.
4. 새 로고의 가로 · 세로 크기가 다르면 일곱 HTML 파일의 `<img src="…logo.png" … width="649" height="462">` 숫자도 새 크기로 고칩니다(`index.html`은 헤더와 히어로 두 곳).
5. 헤더 로고의 화면 높이(`css/style.css`의 `.site-header__logo img`의 `height: 56px`)를 바꾸면, 같은 파일 `.site-header`의 `top: -68px`도 함께 고칩니다(로고 높이 + 12). 모바일에서 스크롤할 때 메뉴 줄만 위에 붙어 있게 하는 값입니다.

> 카카오톡 등은 링크 미리보기를 한동안 저장해 두므로, og-image를 바꿔도 바로 안 바뀔 수 있습니다.

### 색 · 글꼴 바꾸기

`css/style.css` 맨 위 `:root { … }` 안의 색 값만 바꾸면 모든 페이지에 적용됩니다.
색은 모두 여기에 이름(예: `--color-line-soft`)을 붙여 모아 두었고, 나머지 CSS와 HTML에는 색 값(`#……`)을 직접 쓰지 않습니다. 새 색이 필요하면 `:root`에 이름을 붙여 추가한 뒤 `var(--이름)`으로 씁니다.
(예외: 앱 브랜드 색은 `.brand-앱이름`, HTML `<head>`의 `theme-color`는 직접 값.)

오렌지는 용도별로 3가지로 나뉘어 있으니(파일 맨 위 설명 참고), 글씨에는 `--color-accent-ink`를 써야 읽기 쉬운 대비가 유지됩니다.

## 링크 작성 규칙

파일을 더블클릭해서 열어도 동작하도록, 링크와 그림 경로는 **지금 파일 위치 기준의 상대경로**로 씁니다.

| 지금 파일 | 메인으로 | 앱 목록으로 | 로고 그림 |
| --- | --- | --- | --- |
| `index.html` | `index.html` | `apps/index.html` | `images/logo.png` |
| `apps/index.html` | `../index.html` | `index.html` | `../images/logo.png` |
| `apps/stin/index.html` 등 앱 폴더 안 파일 | `../../index.html` | `../index.html` | `../../images/logo.png` |

- `/`로 시작하는 경로(`/images/logo.png`)는 쓰지 않습니다. 더블클릭으로 열면 그림이 깨집니다.
- 폴더 이름으로 끝나는 링크(`apps/`) 대신 `apps/index.html`처럼 파일 이름까지 씁니다.
- 바깥 사이트 링크는 `https://…` 전체 주소로 씁니다.