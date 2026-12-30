# 랩프라우드 labproud — 정적 카탈로그 (Vercel 배포)

- 라이브: https://labproud-kr.vercel.app/ (Vercel `rabbitlabs808-9453's projects` · 프로젝트 `labproud-kr` · 100% 정적 HTML, 빌드 없음)
- 가이드: https://labproud-kr.vercel.app/guide/
- 이전 Vercel 배포(`labproud-shop.vercel.app`)는 2026-12-30 `hubiolab` 팀 정지(HTTP 402)로 내려갔습니다. 내부 링크는 상대경로(루트·서브패스 모두 동작)로 바꿨고 canonical·og:url·sitemap·rss·JSON-LD는 새 도메인 기준입니다. GitHub Pages 설정은 남아 있으나 GitHub Actions 빌드가 queued로 게시되지 않아 `rabbitlabs808` Vercel에 재배포했습니다.

실험실 소모품·장비·병리·진단·안전·보호용품·바이오 품목을 **42개 브랜드**(브랜드별 20~34종, 총 **1,000개 품목**)와 **5대 카테고리·32개 세부분류**로 구분한 견적 전용 정적 카탈로그입니다.  
외부 CDN·외부 URL·빌드 도구가 전혀 없는 순수 정적 사이트(HTML 1장 + 스튜디오 이미지 20장 + 제품 사진 스프라이트 시트 53장)로, Vercel에 그대로 올리면 바로 배포됩니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 미니앱과 동일한 완성본 (42개 브랜드 · 1,000개 품목 · 24개씩 페이지네이션/더 보기 · 검색 · 브랜드관 · 견적함 · 상세 모달(주요 특징·적용 분야·제출 서류/공급 안내·연관 품목) · 공지사항/랩스토리 · FAQ · 안내 모달) |
| `img/` | 상품·카테고리·브랜드용 스튜디오 이미지 20장 (`bsc.jpg`, `centrifuge.jpg`, `freezer.jpg`, `hero-autoclave.jpg`, `incubator.jpg`, `lab-supplies.jpg`, `ultrasonic.jpg`, `waterbath.jpg` 외 품목별 12종) |
| `img/sprite/` | 제품 사진 스프라이트 시트 53장 (`s01.jpg`~`s53.jpg`, 각 2×2 = 4개 제품 사진, 총 212컷) |
| `robots.txt` | 검색 크롤러 수집 허용 및 `sitemap.xml` 위치 안내 |
| `sitemap.xml` | 메인 URL·카테고리(`?cat=` 5종)·주요 섹션 앵커 URL을 담은 사이트맵 |
| `vercel.json` | 정적 라우팅(`cleanUrls`, `trailingSlash: false`), 보안 헤더, 캐시 헤더 |
| `package.json` | 프로젝트 메타데이터 (`labproud-shop`) |
| `README.md` | 이 문서 |

## 동작 방식

- **가격·할인·적립·마일리지 표기 없음**: 모든 품목은 규격·용량·포장단위와 상세 사양만 표시하고 `견적함 담기 → 견적 요청 접수 → 이 내용으로 메일 바로 보내기(mailto:rabbitlabs808@gmail.com, 제목·요청 품목·내용 자동 채움) / 전화 문의(tel:010-6610-2589)` 흐름으로 안내합니다. 견적함 드로어 아래에도 `메일로 견적 문의`·`전화 문의` 링크가 항상 있습니다.
- **페이지네이션**: 카탈로그는 한 번에 24개 카드만 렌더링하며 `더 보기 (24 / 1,000) ↓` 버튼과 페이지 이동(이전/번호/다음)을 제공합니다. 검색·카테고리·브랜드 필터를 바꾸면 1페이지부터 즉시 다시 필터링됩니다. 1,000개 품목의 상세 모달은 170개 정적 `DETAIL` + 830개 동적 생성(`genDetail`)으로 모든 품목이 주요 특징 4개·적용 분야 3~4개·제출서류/공급안내·연관 품목 3개를 표시합니다.
- **저장 값**: 견적함(`lpq_<제품ID>`)과 최근 입력한 견적 요청 정보·접수 내역(`lpreq_*`, 접수번호 `LP-YYYYMMDD-XXXX`)은 브라우저 `localStorage`에 저장되고, 접수 시 Supabase `quote_requests` 테이블에도 INSERT로 저장합니다(공개 publishable 키, anon INSERT만 허용 · 조회/수정은 관리자 RLS · `QUOTE_SB.enabled=true`). `@supabase/supabase-js@2` CDN은 접수 순간에만 1회 불러옵니다. SQL은 `projects/labproud-shop-supabase/quote_requests.sql`.
- **외부 요청 0건**: 폰트는 Pretendard를 이름으로만 지정하고, 아이콘은 인라인 SVG, 이미지는 로컬 `img/`만 사용합니다(Vercel Web Analytics 스크립트 제외).
- **안내 콘텐츠**: 상단 내비·푸터의 고객센터 / A/S / 입점문의 / 회사소개 링크와 공지사항·랩스토리 카드 4종이 상세 안내 모달을 열며, 자주 묻는 질문(FAQ)은 아코디언으로 펼쳐집니다.
- **운영사 정보**: 상호 `래빗랩스`, 주소 `경기도 성남시 고등동 603 B156`, 연락처 `010-6610-2589`, 이메일 `rabbitlabs808@gmail.com`을 푸터 정적 HTML과 회사소개·고객센터·A/S·입점 모달에 반영했습니다. 푸터에는 5대 카테고리와 취급 브랜드 42개 이름이 정적 HTML로 들어 있습니다.
- **검색 노출(SEO)**: `<title>`·`meta description`·`keywords`·`canonical`·`robots`·Open Graph·Twitter Card·JSON-LD(`WebSite` + `Organization` + `Store`) 구조화 데이터를 `<head>`에 넣었습니다. `?cat=supplies|equip|patho|safety|bio`, `?brand=브랜드명`, `?q=검색어` 파라미터로 카탈로그 필터에 바로 진입할 수 있습니다.
- **반응형**: 모바일(360px~)·태블릿·데스크톱(1240px) 대응, `prefers-color-scheme` 다크모드 지원, `<html data-wide>` 선언.

## 로컬 미리보기

```bash
cd projects/labproud-vercel
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 접속
```

## 배포 (Vercel)

현재 라이브는 Vercel `rabbitlabs808-9453's projects`의 `labproud-kr` (Vercel Drop으로 정적 zip 업로드, Git 연동 없음). 아래는 예전 Vercel 배포 안내 기록입니다.

## Vercel 배포 방법(이전 기록)

### 방법 A — GitHub 연결 후 Vercel Import (권장)

이 저장소는 이미 `git init` 및 초기 커밋이 완료되어 있습니다. GitHub 연결만 하면 바로 push할 수 있습니다.

```bash
cd projects/labproud-vercel

# 1) GitHub 저장소 생성 + 푸시 (gh CLI 로그인 상태 기준)
gh repo create labproud-shop --public --source=. --remote=origin --push

# 2) Vercel 대시보드(https://vercel.com/new)에서 위 저장소 Import
#    - Framework Preset: Other
#    - Build Command: (비움)
#    - Output Directory: (비움 / 루트)
#    - Deploy 클릭 → https://<프로젝트명>.vercel.app 발급
```

이후 `main` 브랜치에 push할 때마다 Vercel이 자동으로 재배포합니다.

### 방법 B — Vercel CLI로 즉시 배포

```bash
cd projects/labproud-vercel
npx vercel login
npx vercel --prod
```

### 방법 C — 압축 파일(zip)을 풀어 Vercel 대시보드에 업로드

`projects/labproud-vercel.zip`은 이 폴더의 배포 파일(`index.html`, `img/`, `vercel.json`, `package.json`, `README.md`)만 담은 패키지입니다(`.git` 제외).

1. zip 파일의 압축을 풉니다.
2. Vercel 대시보드 → **Add New → Project** → 저장소 연결 없이 **Upload**에서 압축을 푼 폴더를 끌어다 놓거나, CLI에서 해당 폴더로 이동해 `npx vercel --prod`를 실행합니다.
3. Framework Preset은 **Other**, Build Command·Output Directory는 비워 둔 채 Deploy를 누르면 바로 배포됩니다.

### 참고

- `vercel.json`의 `cleanUrls: true`로 `/index.html` 대신 `/`로 접근됩니다.
- 정적 사이트이므로 별도 빌드 단계·환경 변수·서버 함수가 필요 없습니다.
- 사이트를 공개할 때는 기관·고객에게 보여줄 품목과 브랜드 정보가 최신인지 `index.html`의 `PRODUCTS` / `BRANDS` 데이터를 확인하세요.
