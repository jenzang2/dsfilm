# 견적 시스템 보안 잠금 — 적용 순서

지금 `estimate/` 페이지는 Firebase Firestore를 **로그인 없이** 사용합니다. 그래서 주소를 아는 사람이면 누구나 견적서(거래처명·금액)와 회사 정보(계좌번호·도장)를 읽고, 고치고, 지울 수 있습니다. 입금계좌를 바꿔치기당하면 다음 견적서에 그 계좌가 그대로 인쇄됩니다.

이 브랜치(`fix/security-login`)는 ① 로그인 화면을 추가하고 ② Firestore 규칙 파일(`firestore.rules`)을 넣은 것입니다.

**순서를 지키세요.** 계정을 만들기 전에 코드를 배포하면 앱이 잠깁니다.

## 1. Firebase 콘솔에서 로그인 수단 켜기
1. https://console.firebase.google.com → 프로젝트 `dsfilm-d211c`
2. **Authentication → 시작하기 → Sign-in method → 이메일/비밀번호** 사용 설정
3. **Users 탭 → 사용자 추가** → 관리자 이메일과 비밀번호 입력 (예: 회사 이메일)

## 2. 규칙 파일에 관리자 이메일 넣기
`firestore.rules` 안의 `CHANGE_ME@example.com` 을 1번에서 만든 이메일로 바꿉니다.
(여러 명이면 배열에 이메일을 추가: `['a@a.com','b@b.com']`)

## 3. 규칙 게시
Firebase 콘솔 → **Firestore Database → 규칙** 탭에 `firestore.rules` 내용을 붙여넣고 **게시**.
또는 CLI: `firebase deploy --only firestore:rules`

## 4. 코드 배포
`fix/security-login` 을 `main` 에 머지하면 GitHub Pages에 반영됩니다(1~2분).
이후 `https://dsfilm.kr/estimate/` 에서 1번의 계정으로 로그인합니다.

## 확인 방법
- 로그아웃 상태에서 https://dsfilm.kr/estimate/ → 로그인 화면만 보여야 정상
- 시크릿 창에서 Firestore REST 주소를 열어 401/403 이 나오면 잠긴 것
  `https://firestore.googleapis.com/v1/projects/dsfilm-d211c/databases/(default)/documents/estimates`

## 함께 정리할 것
- 저장소 루트의 `dsfilm_admin_v3.html`, `dsfilm_admin_v4.html`, `dsfilm_admin_v5.html` 이 그대로 공개 서빙 중입니다. 필요 없으면 삭제하세요.
- `dsfilm_data.json` 도 공개로 열립니다(메인 사이트가 읽는 데이터라 공개여도 내용상 문제는 없지만, 수정 API가 붙어 있다면 확인 필요).
