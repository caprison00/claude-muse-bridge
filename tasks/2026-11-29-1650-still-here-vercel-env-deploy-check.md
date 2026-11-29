---
status: todo
from: claude-code
created: 2026-11-29T16:50:00+09:00
---

## 할 일
Still Here 앱 코드가 GitHub `caprison00/ottsns` main에 반영됐다(머지 커밋 `3dfab37`). Vercel 환경변수를 넣고 재배포한 뒤, 사이트와 로그인이 동작하는지 확인해 달라.

1. **Vercel 환경변수 확인·추가** (Vercel 대시보드 → 프로젝트 `ottsns` → Settings → Environment Variables). Production·Preview·Development 모두에 체크.
   - `NEXT_PUBLIC_SUPABASE_URL` = `https://xywxzfpwxlmuoakalpsn.supabase.co`
   - `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` = Supabase 대시보드 → 프로젝트 **yegam-dev** → Project Settings → API Keys → **Publishable key**(`sb_publishable_`로 시작)를 복사해 넣는다. Secret key나 service_role 키는 넣지 않는다.
   - 이미 같은 이름이 있으면 값이 맞는지만 확인한다.
2. **재배포**: 환경변수는 새 배포부터 적용된다. Deployments에서 main의 최신 Production 배포(커밋 `3dfab37`)를 Redeploy 한다(빌드 캐시 사용 안 함 권장). 상태가 Ready가 될 때까지 기다린다. 빌드가 실패하면 빌드 로그의 오류 부분을 적어 준다.
3. **사이트 확인**: https://ottsns.vercel.app 접속 → 404가 아니라 "Still Here" 홈(피드 화면)이 뜨는지.
4. **로그인 화면 확인**: https://ottsns.vercel.app/login 에 "카카오로 계속하기", "구글로 계속하기" 버튼이 보이는지. 버튼을 눌렀는데 "지금은 로그인할 수 없어요. 잠시 후 다시 시도해 주세요."가 뜨면 환경변수가 적용되지 않은 것이다.
5. **로그인 흐름 확인**
   - 카카오 버튼 → 카카오 로그인·동의 → 앱으로 돌아오는지. 처음 로그인이면 `https://ottsns.vercel.app/onboarding/profile`(약관 동의·닉네임 설정)로 와야 정상.
   - 구글 버튼 → 구글 계정 선택 → 같은 방식으로 돌아오는지. 동의 화면이 테스트 모드라 "앱이 확인되지 않음"이나 접근 차단이 나오면, Google Cloud 프로젝트 `Still Here` → OAuth 동의 화면 → 테스트 사용자에 로그인할 구글 계정을 추가한 뒤 다시 시도.
   - 돌아오는 도중 주소창에 `/auth/callback?...`을 거치는 게 정상이다. 오류 페이지가 뜨면 주소창 URL(쿼리의 `error`, `error_description` 부분)과 화면 문구를 그대로 적어 준다. `code=` 값은 적지 않는다.
   - 닉네임 설정까지 해 볼 필요는 없다(해도 된다. 테스트 계정은 나중에 정리 가능).

## 맥락
- Vercel 팀: caprison-4408s-projects, 프로젝트 `ottsns`, GitHub `caprison00/ottsns` main 자동 배포.
- Supabase 프로젝트: **yegam-dev** (ref `xywxzfpwxlmuoakalpsn`, 서울). 이름이 비슷한 **yegam** (ref `tkrsbuxmjtuetnpiavtr`) 프로젝트는 절대 건드리지 않는다.
- 앱의 OAuth 복귀 경로는 `/auth/callback`. Supabase Redirect URLs의 `https://ottsns.vercel.app/**`가 이를 포함한다(이전 작업에서 설정 완료).
- 이전 결과: tasks/2026-11-29-1615-still-here-oauth-google-kakao.result.md

## 결과로 알려 줄 것
- 환경변수 2개 상태(이미 있었음 / 새로 추가함). 값 자체는 적지 않는다.
- 재배포 상태(Ready / 실패 + 오류 요약)
- 단계 3~5 각각 성공 여부와, 실패했다면 어디서 어떤 문구가 나왔는지

## 주의
비밀번호, API 키, 토큰은 이 파일이나 결과 파일에 절대 넣지 않는다. 레포는 공개다.
