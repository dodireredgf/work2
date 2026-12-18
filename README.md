# 중앙 식탁

날짜별 부산중앙고등학교 급식을 조회하는 정적 웹사이트입니다. 나이스 교육정보 개방 포털의 급식식단정보를 사용하며 별도 서버나 빌드 과정 없이 열 수 있습니다.

## GitHub Pages 배포

1. GitHub에서 저장소를 만듭니다. 저장소 이름은 `jungang-table`을 예로 들 수 있습니다.
2. 이 폴더 **안의 파일**인 `index.html`, `.nojekyll`, `README.md`를 저장소의 최상위에 추가하고 `main` 브랜치에 커밋합니다.
3. 저장소의 **Settings → Pages**로 이동합니다.
4. **Build and deployment**에서 **Deploy from a branch**를 선택하고, 브랜치는 `main`, 폴더는 `/(root)`를 선택한 다음 **Save**를 누릅니다.
5. 배포가 끝나면 **Settings → Pages**에 표시되는 주소를 엽니다. 프로젝트 사이트의 일반적인 주소는 `https://<계정명>.github.io/<저장소명>/`입니다.

[GitHub Pages 게시 소스 안내](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 배포 후 확인

- 사이트가 열리면 날짜를 `2026-12-18`로 선택하고 **급식 조회**를 누릅니다. 중식과 석식이 표시되는지 확인합니다.
- 조회는 브라우저에서 나이스 Open API에 접속하므로 인터넷 연결이 필요합니다. 인증키 없이 공개 조회를 먼저 시도합니다. 발급받은 인증키가 필요한 경우 페이지의 **나이스 API 인증키** 입력란을 사용하고 키는 저장소에 올리지 마세요.

[나이스 급식식단정보](https://open.neis.go.kr/portal/data/service/selectServicePage.do?infId=OPEN17320190722180924242823&infSeq=1)
