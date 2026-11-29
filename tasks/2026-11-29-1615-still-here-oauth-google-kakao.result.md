---
status: completed
task: 2026-11-29-1615-still-here-oauth-google-kakao.md
completed: 2026-11-29T17:02:00+09:00
---

## 결과
- Vercel 배포: https://ottsns.vercel.app — 라이브. PR #1이 16:50 main에 머지된 뒤 자동 배포가 실패했으나(정적 사이트 설정 + 환경변수 없음), Framework Preset을 Next.js로 바꾸고 NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY를 Production에 설정한 뒤 재배포해 Ready. 홈 피드 화면 정상 표시 확인.
- 구글: Supabase yegam-dev에서 Enabled. Google Cloud 'Still Here' 프로젝트의 OAuth 클라이언트(웹 애플리케이션) 값으로 저장됨.
- 카카오: Supabase yegam-dev에서 Enabled. 카카오 앱 'Still Here'(ID 1671241) 새로 생성, Web 도메인 https://ottsns.vercel.app, 카카오 로그인 ON, Redirect URI는 Supabase 콜백, 동의항목 닉네임·프로필 사진 선택 동의, Client Secret 사용함 상태. 이메일은 비즈 앱이 아니라 설정 불가.
- 카카오 이메일 없이 가입 허용 옵션: Supabase 카카오 설정에 있었고 켠 상태로 저장함.
- Supabase URL 설정: Site URL https://ottsns.vercel.app, Redirect URLs에 https://ottsns.vercel.app/** 추가, localhost:3000 항목 제거. 기존 https://dev.yegam.art/** 유지.

## 남은 일
- SUPABASE_SECRET_KEY와 TMDB_API_READ_TOKEN은 설정하지 않음 (.env.example에 있음). 서버 전용 기능이나 TMDB 연동이 필요하면 값을 설정하고 재배포해야 함.
- 구글·카카오 실제 로그인 흐름은 아직 테스트하지 않음. Google OAuth 동의 화면은 테스트 모드라 테스트 사용자 추가가 필요할 수 있음.
