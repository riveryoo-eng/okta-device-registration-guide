Okta Verify 기기등록 웹 매뉴얼 - 정적 호스팅 배포 안내

이 패키지는 Google Apps Script가 아니라 Cloudflare Pages, GitHub Pages, Netlify 같은 정적 호스팅에 올리는 용도입니다.

구성 파일
- index.html: 실제 웹 매뉴얼입니다. PDF 화면 이미지 16개가 파일 안에 포함되어 있어 별도 이미지 업로드가 필요 없습니다.
- okta_webapp_preview.png: 게시판 대표 캡처 이미지입니다.
- hosting_post_body_okta.txt: 게시판에 올릴 본문 예시입니다.

Cloudflare Pages에 올리는 간단 절차
1. Cloudflare Pages에서 새 프로젝트를 만듭니다.
2. 업로드 방식으로 이 ZIP 파일을 올립니다.
3. 루트에 index.html이 있는지 확인합니다.
4. 배포 후 생성된 pages.dev 주소를 엽니다.
5. 화면이 정상적으로 보이면 게시판에 해당 URL을 공유합니다.

GitHub Pages에 올리는 간단 절차
1. 새 저장소를 만들고 index.html을 루트에 올립니다.
2. Settings > Pages에서 배포 브랜치를 선택합니다.
3. 생성된 GitHub Pages URL을 게시판에 공유합니다.

주의
- 링크를 아는 사람이 열 수 있는 공개 웹페이지 형태입니다.
- 내부 정책상 공개가 부담스러운 경우에는 Cloudflare Access 등 별도 접근 제한을 적용하세요.

