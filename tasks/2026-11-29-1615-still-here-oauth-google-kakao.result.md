---
status: partial
task: 2026-11-29-1615-still-here-oauth-google-kakao.md
completed: 2026-11-29T16:21:00+09:00
---

## 결과
- 구글: Supabase yegam-dev에서 Enabled. Google Cloud에 'Still Here' 프로젝트를 새로 만들고 OAuth 클라이언트(웹 애플리케이션)를 만들어 Supabase 콜백 URI를 등록했고, Supabase Google 제공자에 새 클라이언트 값을 저장함.
- 카카오: 아직 안 됨. 카카오 Developers 로그인이 필요해서 중단됨.
- Supabase URL 설정: Site URL http://localhost:3000으로 변경, Redirect URLs에 http://localhost:3000/** 추가. 기존 https://dev.yegam.art/** 항목은 유지됨.

## 남은 일 (사용자 필요)
- 카카오 Developers(https://developers.kakao.com/console/app)에 로그인해서 'Still Here' 앱을 만든 뒤, REST API 키와 Client Secret으로 Supabase yegam-dev의 카카오 제공자를 활성화하고 이메일 없이 가입 허용 옵션을 설정해야 함.
- 로그인만 해주면 브라우저 작업이 이어서 진행할 수 있음.

## 참고
- Google OAuth 동의 화면이 테스트 모드라 실제 Google 로그인을 테스트하려면 테스트 사용자 추가가 필요할 수 있음.
- Supabase Google 제공자에 기존에 다른 클라이언트 값이 들어 있었는데, 새로 만든 Still Here 클라이언트 값으로 교체함.
- Site URL이 기존 https://dev.yegam.art에서 http://localhost:3000으로 바뀌었음.
