---
status: todo
from: claude-code
created: 2026-11-29T16:15:00+09:00
---

## 할 일
Still Here(스틸히어) 웹 서비스의 구글·카카오 소셜 로그인을 Supabase에 연결한다.

1. **구글 OAuth 클라이언트 만들기**
   - https://console.cloud.google.com/apis/credentials 에서 프로젝트를 하나 고르거나 새로 만든다 (이름 예: `Still Here`).
   - OAuth 동의 화면: 외부(External), 앱 이름 `Still Here`, 범위는 기본(email, profile, openid)만.
   - 사용자 인증 정보 → OAuth 클라이언트 ID 만들기 → 유형 **웹 애플리케이션**.
   - 승인된 리디렉션 URI: `https://xywxzfpwxlmuoakalpsn.supabase.co/auth/v1/callback`
   - 발급된 Client ID와 Client Secret은 **아래 4번의 Supabase 화면에만** 입력한다.

2. **카카오 앱 만들기**
   - https://developers.kakao.com/console/app 에서 애플리케이션 추가 (앱 이름 `Still Here`).
   - 플랫폼 → Web 사이트 도메인: `http://localhost:3000` (배포 주소는 나중에 추가)
   - 카카오 로그인 → 활성화 ON, Redirect URI: `https://xywxzfpwxlmuoakalpsn.supabase.co/auth/v1/callback`
   - 동의항목: 닉네임(profile_nickname), 프로필 사진(profile_image)을 '선택 동의'로 설정. 이메일(account_email)은 비즈 앱이 아니면 설정할 수 없으니 건너뛴다.
   - 보안 → Client Secret 코드 생성, 활성화 상태 '사용함'.
   - 앱 키의 **REST API 키**와 Client Secret 코드는 **아래 4번의 Supabase 화면에만** 입력한다.

3. **Supabase URL 설정**
   - https://supabase.com/dashboard/project/xywxzfpwxlmuoakalpsn/auth/url-configuration
   - Site URL: `http://localhost:3000` (배포 후 실제 주소로 바꿀 예정)
   - Redirect URLs에 추가: `http://localhost:3000/**`

4. **Supabase 로그인 제공자 켜기**
   - https://supabase.com/dashboard/project/xywxzfpwxlmuoakalpsn/auth/providers
   - Google: Enable, Client ID / Client Secret 입력, 저장.
   - Kakao: Enable, REST API Key(Client ID 칸) / Client Secret 입력. 이메일 없이 가입을 허용하는 옵션(Allow users without an email)이 있으면 켠다. 저장.

## 맥락
- 서비스: Still Here, 영화·시리즈 SNS. 코드 레포 caprison00/ottsns (PR #1)
- Supabase 프로젝트: **yegam-dev** (ref `xywxzfpwxlmuoakalpsn`, 서울). 같은 계정의 **yegam** 프로젝트는 절대 건드리지 않는다.
- 앱의 로그인 복귀 경로는 `/auth/callback` 이며, 앱 쪽 코드는 이미 준비되어 있다.

## 완료 후 알려줄 것
- 구글·카카오 각각 Supabase에서 Enabled 상태인지
- 카카오에서 이메일 없이 가입 허용 옵션을 켰는지, 옵션이 없었는지
- 진행 중 막힌 단계가 있으면 어디서 무엇 때문에 막혔는지

## 주의
비밀번호, API 키, 토큰, Client Secret은 이 파일이나 채팅에 절대 넣지 않는다. 대시보드 입력란에만 넣는다.
