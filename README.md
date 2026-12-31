# J's 포트폴리오 — GitHub Pages 배포 안내

네이버 블로그처럼 주소 하나로 디자인·메뉴·내용을 고치면 바로 반영되는 형태입니다.
내용은 `content.json` 한 파일에 들어 있고, `index.html`이 그 파일을 불러와
홈·소개·책·영상·교육·콘텐츠·자격·문의 화면을 보여 줍니다.

## 파일 구성

- `index.html` — 화면(디자인·메뉴·문의 폼)
- `content.json` — 포트폴리오 내용 전체 (수정 대상)
- `admin/index.html`, `admin/config.yml` — Decap CMS 수정 화면 (`/admin`)
- `images/` — 사진 넣는 폴더 (Decap에서 올린 사진이 여기 쌓입니다)

## 배포 순서

### 1. GitHub 저장소 만들기

1. GitHub에 로그인합니다. (아이디: smartit4UL)
2. 오른쪽 위 **+ → New repository**를 누릅니다.
3. Repository name에 **`smartit4UL.github.io`** 라고 정확히 적습니다.
   이 이름이어야 대표 주소 `https://smartit4ul.github.io` 로 열립니다.
4. **Public**으로 두고 **Create repository**를 누릅니다.

### 2. 파일 올리기

1. 만든 저장소에서 **uploading an existing file** 링크(또는 **Add file → Upload files**)를 누릅니다.
2. 이 폴더의 파일들을 끌어다 놓습니다.
   - `index.html`, `content.json`, `README.md`
   - `admin` 폴더째로, `images` 폴더째로
3. 아래 **Commit changes**를 누릅니다.

### 3. Pages 켜기

1. 저장소 위쪽 **Settings → Pages**로 갑니다.
2. Source가 **Deploy from a branch**, Branch가 **main / (root)** 인지 확인하고 저장합니다.
3. 1~2분 뒤 `https://smartit4ul.github.io` 를 열어 화면이 보이는지 확인합니다.

이후에는 파일을 고쳐 올리거나 `/admin`에서 발행할 때마다 같은 주소에 바로 반영됩니다.
동기화 버튼을 따로 누를 필요가 없습니다.

### 4. Decap 인증 (수정 화면 로그인)

`/admin`에서 내용을 고쳐 발행하면 GitHub에 자동으로 커밋됩니다.
다만 GitHub 로그인을 중계해 줄 작은 인증 서버가 하나 필요합니다. 순서는 이렇습니다.

1. GitHub **Settings → Developer settings → OAuth Apps → New OAuth App**에서
   앱을 만들고, Homepage URL과 Authorization callback URL에
   인증 서버 주소를 적습니다. Client ID와 Client Secret을 받아 둡니다.
2. 무료 인증 중계(예: Cloudflare Workers에 Decap용 OAuth 프록시)를 배포하고,
   거기에 Client ID·Secret을 넣습니다.
3. `admin/config.yml`에서 `base_url`과 `auth_endpoint` 주석을 풀고
   인증 서버 주소로 바꿔 다시 올립니다.
4. `https://smartit4ul.github.io/admin` 을 열어 GitHub 계정으로 로그인되는지 확인합니다.
5. 내용을 고치고 **Publish**를 누르면 커밋이 생기고, 1분 안에 사이트에 반영됩니다.

인증 서버를 만들기 전에는 `/admin` 로그인이 되지 않습니다.
그동안 내용을 고칠 때는 GitHub 저장소에서 `content.json`을 직접 열어 수정·커밋하면
똑같이 바로 반영됩니다.

## 아직 연결되지 않은 것

- **문의 발송**: 문의 폼(이름/기관명·회신 이메일·문의 종류·제목·내용)은
  필수 입력까지 갖춰져 있지만, 제출하면 "연결 예정" 안내만 뜹니다.
  실제 발송은 폼 전송 서비스(예: Formspree, Web3Forms 등)를 연결한 뒤에 됩니다.
- **Decap 인증**: 위 4번 순서(인증 서버)를 마쳐야 `/admin` 로그인이 됩니다.

## 주의

- 비밀번호나 개인 정보는 이 폴더의 어떤 파일에도 넣지 마십시오.
  저장소가 Public이라 올린 내용은 누구나 볼 수 있습니다.
- 자격 목록은 연·월(`2026.12` 형식) 최신순으로 화면에서 자동 정렬됩니다.
- 영상은 완성된 뒤 `content.json`의 해당 영상 `linkUrl`에 주소를 넣으면
  "영상 보기" 링크가 나타납니다.
