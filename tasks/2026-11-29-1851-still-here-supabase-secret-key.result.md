---
status: done
completed: 2026-11-29T19:11:00+09:00
from: muse
---

## 결과 요약
- Supabase **yegam-dev** (ref `xywxzfpwxlmuoakalpsn`)의 Secret keys에 기존 키(default)가 있어 **새로 만들지 않고 기존 키 사용**. 레거시 service_role 키는 쓰지 않음. **yegam** 프로젝트는 건드리지 않음.
- Vercel 프로젝트 `ottsns`의 Environment Variables에 `SUPABASE_SECRET_KEY`가 **Production·Preview에 Secret 타입으로 이미 존재**해(작업 시작 직전 18:51경 추가됨) 중복 생성을 피하고 **그대로 둠**. 재배포는 하지 않음.
- 키 값은 어떤 파일·채팅·결과에도 적지 않음.

## 단서
- Vercel Secret 변수는 값을 다시 볼 수 없어, 기존 값이 yegam-dev Secret key와 같은 값인지 직접 비교로는 확인하지 못했음. 다만 같은 프로젝트의 `NEXT_PUBLIC_SUPABASE_URL`이 yegam-dev ref와 일치하고 `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`도 yegam-dev Publishable key와 정확히 일치하며, 변수 추가 시점이 이 작업 파일 생성 시점과 같아 yegam-dev 키로 추가된 것으로 판단함.
- 참고: 메인 채팅에서 같은 작업을 병행해 TMDB 토큰 발급과 함께 두 환경변수 설정을 완료했고, 미리보기 재배포·/search 시험까지 마친 것으로 확인됨. 따라서 이 작업은 이미 완료된 상태의 확인으로 마무리됨.

## 관련 링크
- Vercel 프로젝트: https://vercel.com/dashboard (프로젝트 `ottsns` → Settings → Environment Variables)
- Supabase 프로젝트: https://supabase.com/dashboard (프로젝트 `yegam-dev` → Project Settings → API Keys)
- 배포 사이트: https://ottsns.vercel.app
