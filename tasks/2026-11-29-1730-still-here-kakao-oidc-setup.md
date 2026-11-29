---
status: todo
from: claude-code
created: 2026-11-29T17:30:00+09:00
---

## 할 일
카카오 로그인을 이메일 없이 동작하도록 코드를 바꿨다(GitHub `caprison00/ottsns` PR #3, 아직 main에 머지 안 함). 이 방식이 동작하려면 아래 설정이 필요하다. 설정 후 **미리보기 주소**에서 카카오 로그인을 시험해 달라.

1. **카카오 Developers** → 내 애플리케이션 → **Still Here** (앱 ID 1671241)
   - 카카오 로그인 → **OpenID Connect 활성화: ON** (설정 화면의 "OpenID Connect" 항목). 비즈 앱 전환이 필요하다고 나오면 **전환하지 말고** 문구를 적어 보고.
   - 카카오 로그인 → **Redirect URI**에 다음 2개를 추가(기존 Supabase 콜백 주소는 지우지 않는다):
     - `https://ottsns.vercel.app/auth/kakao/callback`
     - `https://ottsns-git-claude-project-thread-dvij9n-caprison-4408s-projects.vercel.app/auth/kakao/callback`
   - 동의항목: 닉네임·프로필 사진은 지금 그대로 둔다.
2. **Vercel** → 프로젝트 `ottsns` → Settings → Environment Variables. 아래 2개를 **Production과 Preview**에 추가. 둘 다 **Sensitive**로 저장.
   - `KAKAO_REST_API_KEY` = 카카오 Developers → Still Here → 앱 키(또는 플랫폼 키)의 **REST API 키**
   - `KAKAO_CLIENT_SECRET` = 카카오 Developers → Still Here → 카카오 로그인 → 보안의 **Client Secret 코드**
   - 확인: Supabase 대시보드 → **yegam-dev** → Authentication → Sign In / Providers → Kakao의 Client ID가 위 REST API 키와 **같은 값**인지 대조만 한다(값은 적지 않는다). 다르면 그 사실만 보고.
3. **미리보기 재배포**: Vercel Deployments에서 브랜치 `claude/project-thread-dvij9n`의 최신 Preview 배포(PR #3)를 Redeploy 해서 새 환경변수가 들어가게 한다. Ready가 될 때까지 기다린다.
4. **시험** (시크릿 창 권장): https://ottsns-git-claude-project-thread-dvij9n-caprison-4408s-projects.vercel.app/login
   - "카카오로 계속하기" → 카카오 로그인 화면이 뜨는지(**KOE205가 사라졌는지**가 핵심) → 동의 → 앱으로 돌아와 `/onboarding/profile`(약관·닉네임) 또는 홈으로 오는지.
   - 미리보기 주소가 Vercel 로그인을 먼저 요구하면 SON 계정의 Vercel 로그인으로 통과하면 된다.
   - 오류가 나면 화면 문구와 주소창의 `error`, `error_description`(카카오 화면이면 KOE 코드)을 적는다. `code=` 값은 적지 않는다.
   - 오류가 앱의 로그인 화면 문구로 나오면("로그인 서비스에 문제가 있어요" 등), Vercel → 해당 배포 → Logs에서 `kakao token exchange failed` 또는 `supabase kakao id_token sign-in failed` 줄의 뒤쪽 코드만 적어 준다.

## 맥락
- Supabase 프로젝트 **yegam-dev** (ref `xywxzfpwxlmuoakalpsn`). 이름이 비슷한 **yegam** 프로젝트는 절대 건드리지 않는다. Supabase 설정은 대조만 하고 바꾸지 않는다.
- 이유: Supabase의 카카오 연동은 이메일 동의를 항상 요청해서 비즈 앱이 아니면 KOE205가 난다. 새 방식은 앱이 카카오 OpenID Connect로 직접 로그인하고 결과 토큰을 Supabase에 넘긴다.
- 이전 작업: tasks/2026-11-29-1714-still-here-kakao-email-consent.result.md

## 결과로 알려 줄 것
- OpenID Connect 활성화, Redirect URI 2개, Vercel 환경변수 2개 각각 완료 여부 (값은 적지 않음)
- Supabase Kakao Client ID와 REST API 키 일치 여부
- 미리보기 재배포 상태
- 카카오 로그인 시험 결과(성공 / 실패 + 문구·코드)

## 주의
비밀번호, API 키, 토큰, Client Secret은 이 파일이나 결과 파일에 절대 넣지 않는다. 레포는 공개다.
