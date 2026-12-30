# Autonomous GEO Research Lab · GitHub Pages 설치

## 1. 최초 설치 (무료)

1. GitHub 로그인 후 https://github.com/new 에서 새 **Public** 저장소를 만듭니다. 개인 홈페이지가 아직 없다면 저장소 이름은 `내GitHub아이디.github.io` (아이디는 소문자)로 설정하세요. 이미 사용 중이라면 기존 사이트를 덮어쓰지 말고 `autonomous-geo-lab` 같은 별도 저장소를 만드세요. 이 경우 프로젝트 주소는 `https://내GitHub아이디.github.io/autonomous-geo-lab/`이고, robots.txt는 도메인 루트에서 관리해야 합니다.
2. 압축을 풀고 이 ZIP의 **내부 파일과 폴더 전체**를 저장소 루트에 업로드합니다. ZIP 자체나 외부 폴더 하나를 업로드하지 않습니다. GitHub 화면의 Add file → Upload files에서 여러 파일·폴더를 함께 드래그하고 Commit changes를 클릭합니다. `_posts/.gitkeep`이 누락되어도 이후 최초 게시글 생성 시 폴더가 생성됩니다.
3. 저장소 Settings → Pages에서 Source를 **Deploy from a branch**, Branch를 **main**, Folder를 **/ (root)**로 선택하고 Save 합니다. GitHub가 Jekyll 빌드 및 배포를 실행합니다.
4. Pages 화면의 Visit site로 공개 주소를 확인한 뒤 연구 에이전트에게 전달합니다. 사이트 URL과 경로는 GitHub Pages가 자동 설정합니다. 특정 주소가 잘못 출력되는 경우 그때만 `_config.yml`의 url과 baseurl을 설정합니다.
5. 첫 배포 후 홈페이지, 메뉴, `/sitemap.xml` 및 robots.txt, 게시글 URL이 정상인지 확인합니다. 실패한 경우 Actions의 Pages 빌드 로그를 공유하세요.

무료 GitHub Pages는 공개 저장소를 이용합니다. 코드·원고와 커밋 기록은 공개되므로 개인 식별 정보·비밀번호·비공개 연구 자료는 올리지 마세요. 도메인을 구입할 필요는 없습니다.

## 2. 원고 발행 (검토 후)

- AI 에이전트가 제공한 Markdown 원고를 검토합니다. 제목, 출처, 날짜를 확인합니다.
- 저장소 Add file → Create new file을 선택합니다. 파일명에 예를 들어 `_posts/2027-01-04-brain-mri-overview.md`처럼 경로를 포함해 입력합니다.
- 완성된 원고 전체를 붙여넣고 Commit changes를 누릅니다. 또는 준비된 .md 파일을 _posts 폴더에 업로드합니다.
- 실제 발행일과 원고 front matter date를 맞추고, 예약일이 미래인 경우 Jekyll에서 표시되지 않을 수 있음을 유의합니다.
- Jekyll이 본문, 콘텐츠 목록, 카테고리, 사이트맵을 갱신합니다. 글 URL은 `/articles/slug/`입니다. 같은 slug를 재사용하지 마세요.
- 정상 공개된 URL을 연구 에이전트에게 알려줍니다. 검토를 완료하지 않았으면 공개 저장소에 넣지 않습니다.

원고 구조 예시: POST_TEMPLATE.md. 실제 원고가 아니고 사이트에 게시되지 않습니다. Markdown 본문은 H2(##)부터 작성합니다. H1은 레이아웃에서 생성합니다.

## 3. 검색 도구 연결

- Google Search Console: https://search.google.com/search-console/ 에서 URL 접두어 속성을 등록합니다. HTML 태그 방식에서 content 값만 복사하여 _config.yml의 google_site_verification 항목에 넣고 저장합니다. 빌드 후 확인을 수행합니다.
- Bing Webmaster Tools: https://www.bing.com/webmasters/ 에서 동일 사이트 등록 또는 인증된 Google Search Console 속성 가져오기를 사용합니다. 직접 메타 인증 시 msvalidate.01의 content 값을 bing_site_verification 항목에 입력합니다.
- 양쪽에 새 사이트의 sitemap.xml 주소를 제출합니다. 과거 WordPress 사이트와 분리합니다.
- 인증값은 공개 메타 확인용 코드이며, 개인 비밀번호/API 토큰을 여기에 넣지 않습니다. 색인이나 검색·AI 인용 순위를 보장하지 않습니다.

## 4. 운영

- 결과 페이지는 검증된 실제 자료를 확보한 후에만 갱신합니다.
- 실험 원고는 원본 출처 링크를 포함하고 의료·법률 안내는 정확성과 안전을 우선합니다.
- 공신력 있는 출처, 편집 원칙, 공정한 실험 배정, 관찰 날짜를 별도 Notion 연구 기록에 보존합니다.
