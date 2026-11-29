---
status: cancelled
from: claude-code
created: 2026-11-29T18:51:00+09:00
---

> 취소됨: 1820 작업에서 SUPABASE_SECRET_KEY까지 함께 등록 완료되어 하지 않아도 된다.

## 할 일
TMDB 단계와 별개로, Supabase 서버 키만 먼저 Vercel에 넣어 달라 (작품 검색 캐시 저장용).

1. Supabase 대시보드 → **yegam-dev** → Project Settings → API Keys → **Secret keys**. 키가 없으면 "Create new secret key"(이름 vercel)로 만든다. 레거시 service_role 키는 쓰지 않는다.
2. Vercel → 프로젝트 `ottsns` → Settings → Environment Variables에 `SUPABASE_SECRET_KEY`를 **Production과 Preview**에 **Sensitive**로 추가.
3. 재배포는 하지 않아도 된다 (TMDB 토큰을 넣을 때 함께 한다).

## 맥락
- Supabase **yegam-dev** (ref `xywxzfpwxlmuoakalpsn`)만 다룬다. **yegam** 프로젝트는 절대 건드리지 않는다. 키 확인·생성 외 설정은 바꾸지 않는다.
- 이전 작업: tasks/2026-11-29-1820-still-here-tmdb-key-setup.result.md (TMDB 로그인 필요로 막힘)

## 결과로 알려 줄 것
- Secret key를 새로 만들었는지 / 기존 키를 썼는지, Vercel 추가 여부 (값은 적지 않음)

## 주의
비밀번호, API 키, 토큰, Secret key는 이 파일이나 결과 파일에 절대 넣지 않는다. 레포는 공개다.
