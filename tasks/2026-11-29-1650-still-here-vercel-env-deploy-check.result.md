---
status: done
task: 2026-11-29-1650-still-here-vercel-env-deploy-check.md
completed: 2026-11-29T17:09:00+09:00
---

## 결과

### 1. 환경변수 (Vercel → ottsns → Settings → Environment Variables)
- `NEXT_PUBLIC_SUPABASE_URL`: 이미 있었고 값이 지정 URL과 일치. 다만 적용 범위가 Production 전용이라 Preview·Development를 추가해 세 환경 모두(All Environments)로 수정·저장함.
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`: 이미 있었고 Supabase yegam-dev의 Publishable key와 일치함을 직접 대조해 확인. 역시 Production 전용이라 세 환경 모두로 수정·저장함.
- 두 변수 모두 저장 시 "A new deployment is needed for changes to take effect." 안내가 뜸. Secret key·service_role 키는 넣지 않음. yegam 프로젝트는 건드리지 않음. (키 값은 적지 않음)

### 2. 재배포
- 작업 시작 시점에 커밋 3dfab37의 원래 Production 배포는 Error 상태였고, 그 위에 5분 전에 만든 Ready 상태의 재배포가 이미 최신 Production으로 떠 있었음.
- 과제대로 3dfab37 배포를 빌드 캐시 미사용으로 Redeploy. 새 배포(GBtoR7Lia)가 34초 만에 **Ready** (Environment Production, Source main, Latest). 빌드 오류 없음, 경고 2건만 표시됨.

### 3. 사이트 확인 — 성공
- https://ottsns.vercel.app 접속 시 404가 아니라 "Still Here" 홈(추천/팔로잉 탭이 있는 피드 화면, "아직 올라온 글이 없어요")이 정상 표시됨.

### 4. 로그인 화면 확인 — 성공
- https://ottsns.vercel.app/login 에 "카카오로 계속하기", "구글로 계속하기" 버튼이 모두 보임. "지금은 로그인할 수 없어요. 잠시 후 다시 시도해 주세요." 문구는 뜨지 않음.

### 5. 로그인 흐름 확인
- **구글 — 성공**: 버튼 클릭 후 계정 선택·동의 화면 없이(브라우저에 이미 활성화된 구글 세션으로 자동 진행) 홈 피드로 복귀. "앱이 확인되지 않음"이나 접근 차단, 오류 페이지 없음. 내 프로필(/me)에 닉네임 "중앙공원" 표시, "글쓰기" 버튼 보이는 로그인 상태 확인. 온보딩 화면(/onboarding/profile)으로는 가지 않았는데 해당 계정에 이미 프로필이 있는 기존 계정이라 정상. 닉네임 설정은 하지 않음.
- **카카오 — 실패 (KOE205)**: "카카오로 계속하기" 클릭 시 카카오 인증 페이지(kauth.kakao.com)에서 로그인 폼 대신 오류 페이지. 화면 문구: "Invalid Request (KOE205)" / "An error in the Still Here service settings prevents the service from being used." / "The service admin's confirmation is required." / "Authorization codes were requested with unset Kakao Login consent items." / "Unset consent item(s): account_email". 요청 scope는 account_email, profile_image, profile_nickname.
- 원인: 환경변수 미적용이 아니라 카카오 Developers 앱의 [Kakao Login] > [Consent Items]에 account_email 동의 항목이 설정돼 있지 않은 것. 해결하려면 카카오 앱 설정에 account_email 동의 항목을 추가하거나, Supabase 카카오 프로바이더의 요청 scope에서 account_email을 빼야 함. 이 설정은 이번 과제 범위(Vercel·Supabase 대시보드) 밖이라 수정하지 않음.

## 남은 조치
- 카카오 로그인을 쓰려면 카카오 Developers 콘솔에서 Still Here 앱의 동의 항목에 account_email을 추가한 뒤 다시 시도해야 함.
- 참고: 앱에 로그아웃 기능이 없어 구글 로그인 상태에서는 카카오 로그인을 다시 눌러볼 수 없음. 로그아웃 기능 추가 필요.
