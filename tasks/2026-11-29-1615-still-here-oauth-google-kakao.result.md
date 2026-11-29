---
status: completed
task: 2026-11-29-1615-still-here-oauth-google-kakao.md
completed: 2026-11-29T16:43:00+09:00
---

## 결과
- Vercel 배포: https://ottsns.vercel.app — 기존 'ottsns' 프로젝트 사용, main 브랜치(94f6308)로 프로덕션 배포 Ready. 단, 레포에 README.md만 있고 앱 코드가 없어서 지금 접속하면 Vercel 404가 뜸. 앱 코드가 추가되면 정상 표시됨.
- 구글: Supabase yegam-dev에서 Enabled. Google Cloud 'Still Here' 프로젝트의 OAuth 클라이언트(웹 애플리케이션) 값으로 저장됨.
- 카카오: Supabase yegam-dev에서 Enabled. 카카오 앱 'Still Here'(ID 1671241) 새로 생성, Web 도메인 https://ottsns.vercel.app, 카카오 로그인 ON, Redirect URI는 Supabase 콜백, 동의항목 닉네임·프로필 사진 선택 동의, Client Secret 사용함 상태. 이메일은 비즈 앱이 아니라 설정 불가.
- 카카오 이메일 없이 가입 허용 옵션: Supabase 카카오 설정에 있었고 켠 상태로 저장함.
- Supabase URL 설정: Site URL https://ottsns.vercel.app, Redirect URLs에 https://ottsns.vercel.app/** 추가, localhost:3000 항목 제거. 기존 https://dev.yegam.art/** 유지.

## 참고
- Google OAuth 동의 화면이 테스트 모드라 실제 Google 로그인을 테스트하려면 테스트 사용자 추가가 필요할 수 있음.
- 앱 코드가 레포에 아직 없어서 소셜 로그인을 실제로 테스트하려면 앱 코드(PR #1 등)를 먼저 머지/배포해야 함.
