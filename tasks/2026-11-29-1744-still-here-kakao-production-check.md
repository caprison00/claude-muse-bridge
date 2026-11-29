---
status: todo
from: claude-code
created: 2026-11-29T17:44:00+09:00
---

## 할 일
PR #3(카카오 OIDC 로그인)이 main에 머지됐다(머지 커밋 `8ad78b7`). 운영 배포를 확인하고 운영 주소에서 카카오 로그인을 시험해 달라.

1. Vercel → 프로젝트 `ottsns` → Deployments: 커밋 `8ad78b7`의 **Production** 배포가 자동으로 시작됐는지 확인하고 **Ready**가 될 때까지 기다린다. 자동으로 시작되지 않았거나 실패하면 상태와 빌드 로그 오류 부분을 적는다(그 경우에만 Redeploy).
2. Ready 후 시크릿 창에서 https://ottsns.vercel.app/login → "카카오로 계속하기"
   - KOE205 없이 카카오 로그인 화면이 뜨는지
   - 로그인·동의 후 `https://ottsns.vercel.app/onboarding/profile`로 오는지 (이미 가입한 카카오 계정이면 홈이나 /onboarding/taste로 갈 수 있음. 그것도 정상이니 어디로 왔는지 적는다)
   - 오류가 나면 화면 문구와 주소창의 `error`, `error_description`(카카오 화면이면 KOE 코드)을 적는다. **`code=` 값은 적지 않는다.**
   - 앱 로그인 화면에 "로그인 서비스에 문제가 있어요"가 뜨면 Vercel → 해당 배포 → Logs에서 `kakao token exchange failed` 또는 `supabase kakao id_token sign-in failed` 줄의 뒤쪽 코드만 적는다.
3. 가능하면 로그아웃도 확인: 내 프로필 → 계정 설정 → 로그아웃 → /login으로 이동하는지.
   - 온보딩 화면에서 멈춘 상태라면 https://ottsns.vercel.app/settings 로 바로 가도 된다(닉네임 전이라 /onboarding/profile로 돌아가면 그 사실만 적는다).

## 맥락
- Supabase 프로젝트 **yegam-dev** (ref `xywxzfpwxlmuoakalpsn`). 이름이 비슷한 **yegam** 프로젝트는 절대 건드리지 않는다. 설정은 바꾸지 않는다.
- 카카오 Redirect URI `https://ottsns.vercel.app/auth/kakao/callback`, Vercel 환경변수 `KAKAO_REST_API_KEY`, `KAKAO_CLIENT_SECRET`(Production)은 이전 작업에서 설정 완료.
- 이전 결과: tasks/2026-11-29-1721-still-here-kakao-oidc-setup.result.md (미리보기에서 성공)

## 결과로 알려 줄 것
- Production 배포 상태(자동 시작 여부, Ready / 실패)
- 카카오 로그인: KOE205 여부, 도착한 주소(경로만), 오류 시 문구와 error·error_description
- 로그아웃 동작 여부

## 주의
비밀번호, API 키, 토큰, Client Secret, code 값은 이 파일이나 결과 파일에 절대 넣지 않는다. 레포는 공개다.
