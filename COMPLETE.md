# 완료 기록

## 완료 이력

- 2026-11-03: 별도 taskdo-web 폴더에 추가 의존성 없는 홈페이지·개인정보처리방침·이용약관과 자체 호스팅 이미지·글꼴을 작성했다. 실제 날짜의 1–4주 달력 체험, 앱 화면 전환과 Mac·Windows 미리보기 다운로드 구성을 포함했다.
- 2026-11-03: 공개 taskdo-web 저장소와 GitHub Pages를 게시했다. 앱 소스는 기존 비공개 TaskDo 저장소에 유지했다.
- 2026-11-03: 앱 소스 16b0a68 기준 Mac Apple Silicon·Windows x64 0.10.0 미리보기를 GitHub Release로 공개했다. SHA-256·라이선스 고지·검증 상태 파일을 포함했다.
- 2026-11-03: Chrome에서 390·768·1440px 화면, 1–4주 달력·주 이동·갤러리 키보드 조작·정책 이동을 확인했다. 태블릿 날짜 줄바꿈과 모바일 정책 표 너비를 수정했다.

- 2026-11-03: 사용자 제공 Search Console HTML 소유권 확인 파일을 Pages 루트에 원본 그대로 추가하고 인증 파일 유지·OAuth 심사 구분을 문서화했다.

- 2026-11-03: 앱 소스 cd40303의 Google 로그인 설정·탭 닫기 요청/설정 창 복귀를 포함한 Mac·Windows 0.10.2를 공개 Release로 게시하고 홈페이지·약관 버전과 두 다운로드 링크를 갱신했다. ZIP CRC·서버 SHA-256과 네 파일의 비로그인 다운로드 응답을 확인했다.

## 현재 진행

- 홈페이지: https://ghdic.github.io/taskdo-web/
- 개인정보처리방침: https://ghdic.github.io/taskdo-web/privacy/
- 이용약관: https://ghdic.github.io/taskdo-web/terms/
- 다운로드: https://github.com/ghdic/taskdo-web/releases/tag/v0.10.2
- 세 페이지 HTTPS 200, 네 릴리스 파일의 비로그인 부분 다운로드 206과 ZIP 헤더를 확인했다. 업로드 크기·GitHub 서버 SHA-256도 로컬 파일과 일치한다.
- 정적 HTML 검사: 3페이지·로컬 링크 38개 통과. JavaScript 문법 검사 통과. 디자인 소스 lint는 실패 0개이며 ISO 날짜의 padStart(2, '0') 경고 1개는 유효한 날짜 포맷 처리다. 브라우저 콘솔 오류는 없었다.
- 화면별 가로 넘침 없음. 태블릿 날짜는 한 줄, 모바일 개인정보 표는 342px 안에 표시된다. 스크린샷은 Git에서 제외한 artifacts/qa에 보관한다. 개발 서버와 별도 CDP 검사기는 실행하지 않았다.
- 두 ZIP CRC 검사·개인 DB/작업 데이터 제외를 확인했다. Mac은 기존 MacroKit 서명·엄격 검증을 통과한 배포본이다. Windows는 Windows SDK 트리밍 경고를 피하도록 트리밍 없이 교차 빌드했고 최종 빌드 경고는 없었다.

## 남은 검증·제약

- Windows 실제 실행·Store 결제, 이번 브라우저 자동 닫기·운영체제 전면 활성화와 두 실기기 동기화는 미검증이다. Mac의 Google 로그인 뒤 판매 설정 미연결 상태는 사용자 보고로 확인했다. Mac 공증과 Windows 코드 서명은 미완료다.
- 판매 URL·Store 상품 ID·라이선스 발급 공개키가 준비되지 않아 현재 미리보기에서 구매와 Pro 동기화는 잠겨 있다.
- OAuth 정식 도메인 인증은 Google Cloud 설정에서 별도로 진행한다. 현재 공식 안내는 DNS TXT를 통한 Search Console Domain property 검증을 요구하므로 기본 GitHub Pages 주소만으로 심사 통과를 보장하지 않는다. 직접 소유한 도메인을 연결하는 경우 OAUTH_SETUP.md의 URL도 함께 변경한다.

## Search Console HTML 확인 파일

- 추가 파일: google5880cf420efa6ac1.html. 원본 바이트 일치를 확인했다.
- GitHub Pages 게시 완료. https://ghdic.github.io/taskdo-web/google5880cf420efa6ac1.html 에서 비로그인 HTTP 200·리디렉션 없음·원본 53바이트 일치를 확인했다. Search Console의 확인 버튼 및 OAuth 재심사는 아직 실행하지 않았다.

## 0.10.2 배포 검증

- Mac·Windows는 앱 소스 cd40303559c77c8d092b6b60ce02b8a98aec73f4에서 생성했다. Mac build 62, Windows x64 PE, 두 실행 파일의 Desktop OAuth 설정 포함, ZIP CRC와 앱 소스·사용자 DB·별도 인증 JSON 제외를 확인했다.
- Mac은 기존 MacroKit 서명·엄격 검증을 통과했다. Windows는 트리밍 없이 경고 없이 교차 빌드했다. OAuth 27개·loopback 복귀 38개·기존 동기화 설정 검사를 통과했다.
- 네 업로드 파일은 GitHub 서버의 SHA-256·크기가 로컬 파일과 일치하며 정식 v0.10.2 주소에서 비로그인 부분 다운로드 206 응답을 확인했다. 공개 시 초안의 untagged 임시 주소가 바뀌므로 공개 후 API에서 URL을 다시 조회한다. 검증 정보는 Git에서 제외한 artifacts/release/v0.10.2에 보관한다.
- 홈페이지 정적 검사 3페이지·38개 로컬 링크 및 diff 검사를 통과했다. UI 구조는 유지하고 버전·링크만 변경했다. 게시된 Chrome 화면에서 0.10.2 표시·Mac/Windows 정식 링크와 콘솔 오류 0개를 확인하고 다운로드 화면을 artifacts/qa/taskdo-downloads-0.10.2.jpg에 보관했다.
- Search Console 소유권 확인 파일은 유지한다. 실제 브라우저의 탭 닫기 여부는 표준 정책에 따라 달라질 수 있으며 코드에서 닫기를 요청하고 앱 창을 활성화하는 동작과 구분해 안내한다.

## 2026-12-18 개인정보처리방침·이용약관 갱신

- 두 문서를 시행일 2026-12-18로 갱신했다(게시).
- 방침: 첨부 이미지 Drive 동기화와 정리·보관, 기기 이름, 동기화 기록에 남는 이전 내용, Microsoft Store 결제 정보, AI 연결을 반영했다.
- 약관: Windows Pro 평생 이용권, 결제·환불, 첨부 이미지 동기화를 반영했다.
- 검증: `python3 tools/check_site.py` 통과(3페이지·로컬 링크 38개). 앱 소스·문서와 대조했으며 게시 화면, 외부 링크 응답, 법률 검토는 미확인이다.
- 방어 조항 보강(게시): 약관에 AI 연결, 서비스 변경·중단(30일 전 안내), 보증 한계, 책임 제한, 약관 변경, 준거법을 넣었고 방침에 보유·파기, 국외 이전, 권리, 14세 미만, 보호책임자·구제기관을 넣었다. 약관법·전자상거래법 일부 조문과 타사(Obsidian·TickTick·Todoist) 약관, Store 정책 7.20과 대조했다. 현행 개인정보 보호법 본문은 확보하지 못했고 변호사 검토는 받지 않았다.
- 게시 확인: 커밋 22adca4. 공개 privacy·terms URL이 HTTP 200이고 로컬 파일과 바이트 일치했다. 구제기관 링크 2개도 200으로 응답했다. 게시 화면의 시각 확인은 하지 않았다.
- 2026-12-18: 약관에 Pro 월 구독(자동 결제·해지·평생 전환)을, 방침에서 구매·이용권의 저장 위치 설명을 빼고 시행일을 2026-12-25로 두었다(게시). `python3 tools/check_site.py` 통과. 변호사 검토는 받지 않았다.
- 2026-12-18: 웹 버전(https://ghdic.github.io/taskdo-app/, 별도 공개 저장소 ghdic/taskdo-app)에 맞춰 방침과 약관을 고쳤다(게시, 커밋 5f4ba9e). 방침: 브라우저에 저장하는 정보, Google 직접 접속, Google 로그인 스크립트, 로그아웃 시 삭제. 약관: 웹 버전은 Pro 기능, 브라우저는 PC 2대 제한에 포함하지 않음. 웹 버전 내용의 시행일은 12-18, 나머지는 12-25다. `python3 tools/check_site.py` 통과, 게시 파일이 로컬과 바이트 일치. 변호사 검토는 받지 않았다.
