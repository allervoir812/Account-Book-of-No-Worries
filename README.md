# 우리 가계부 설치 방법 (PC 권장)

## 1단계. 화면 띄우기 (체험 모드)
1. GitHub 오른쪽 위 + > New repository > 이름 `account-book`, Public > Create
2. "uploading an existing file" 클릭 > index.html, config.js, manifest.json, icon.png 끌어놓기 > Commit
3. Settings > Pages > Source: Deploy from a branch > main, /(root) > Save
4. 몇 분 뒤 `https://아이디.github.io/account-book/` 접속

## 2단계. 두 사람 공유 (Firebase)
1. https://console.firebase.google.com 에서 프로젝트 만들기 (Spark 무료 요금제, 애널리틱스 불필요)
2. Authentication > 시작하기 > 이메일/비밀번호 사용 설정
3. Authentication > Users > 사용자 추가 로 두 사람 계정 만들기 (긴 비밀번호)
4. Authentication > Settings > 사용자 작업 에서 "생성(가입) 허용" 끄기
5. Firestore Database > 데이터베이스 만들기 > 위치 asia-northeast3(서울) > 프로덕션 모드
6. 규칙 탭에 firestore.rules 내용 붙여넣기 > 이메일 2개 변경 > 게시
7. 프로젝트 설정 > 내 앱 > 웹(</>) 앱 등록 > firebaseConfig 값 복사
8. GitHub의 config.js 에서 `window.FIREBASE_CONFIG = null;` 을 복사한 값으로 바꿔 Commit
   (apiKey는 공개돼도 되는 식별값이며, 접근 제한은 6번 규칙이 담당합니다.)

## 3단계. 아이폰 설치
Safari로 주소 접속 > 공유 > 홈 화면에 추가 > 앱 아이콘으로 열어 로그인

* 체험 모드에서 입력한 내용은 공유 모드로 옮겨지지 않습니다.
