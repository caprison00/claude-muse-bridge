# 결과: 카카오 OIDC 설정 + 미리보기 시험 (2026-11-29)

status: completed

## 완료된 것
1. OpenID Connect 활성화: ON ("성공적으로 반영되었습니다"). 비즈 앱 전환 요구 없음.
2. Redirect URI 2개 추가 (기존 Supabase 콜백 유지): https://ottsns.vercel.app/auth/kakao/callback, https://ottsns-git-claude-project-thread-dvij9n-caprison-4408s-projects.vercel.app/auth/kakao/callback. 저장 확인 (수정 일시 2026.11.29 17:28).
3. Vercel 환경변수 2개 (KAKAO_REST_API_KEY, KAKAO_CLIENT_SECRET)를 Production + Preview에 Sensitive로 저장. 값은 기록하지 않음.
4. Supabase yegam-dev Kakao Client ID = REST API 키 일치 확인. Supabase 설정 변경 없음. (yegam 프로젝트는 열지 않음.)
5. 미리보기 재배포 완료 (Ready, 배포 8v5ZxQbtZ, 2026.11.29 17:35 생성). Vercel 본인 확인 코드는 보호된 입력으로 처리.
6. 카카오 로그인 시험 성공: 미리보기 /login에서 "카카오로 계속하기" → 카카오 로그인 화면 바로 표시, KOE205 없음. scope는 openid, profile_nickname, profile_image (이메일 없음). 동의 후 /onboarding/profile?next=%2F 도착. 앱 오류 문구 없음. 닉네임 입력·약관 동의는 시험 범위 밖이라 진행하지 않음.

## 남은 것
- PR #3은 아직 main에 머지 안 됨. ottsns.vercel.app(Production)에서 카카오 로그인이 되려면 PR #3 머지 + Production 재배포가 필요.
- 로그아웃 동작은 아직 미검증.
