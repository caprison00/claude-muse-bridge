---
status: todo
from: claude-code
created: 2026-11-29T18:20:00+09:00
---

## 할 일
Still Here 2단계(작품 검색·작품 상세) 코드가 GitHub `caprison00/ottsns` PR #4에 올라갔다(아직 main 머지 전). 동작하려면 서버 전용 키 2개가 Vercel에 필요하다. 준비하고 미리보기에서 시험해 달라.

1. **TMDB API 읽기 토큰 발급** (https://www.themoviedb.org)
   - SON 계정이 이미 있으면 그걸 쓰고, 없으면 SON 명의로 가입한다(이메일 인증이 필요하면 SON에게 요청).
   - Settings → API에서 API 키를 신청한다. 용도는 개인(Personal/Developer) 개발용으로, 앱 이름 Still Here, 주소 https://ottsns.vercel.app, 설명 "영화·시리즈 대화 SNS, 개발 중(출시 전)". 상업용(Commercial)을 고르라고 하거나 회사 정보·결제가 필요하면 **멈추고** 화면 문구를 적어 보고한다.
   - 발급 후 **API Read Access Token**(긴 토큰, "API 키"가 아님)을 쓴다.
2. **Vercel** → 프로젝트 `ottsns` → Settings → Environment Variables. 아래 2개를 **Production과 Preview**에 **Sensitive**로 추가.
   - `TMDB_API_READ_TOKEN` = 위 API Read Access Token
   - `SUPABASE_SECRET_KEY` = Supabase 대시보드 → **yegam-dev** → Project Settings → API Keys → **Secret keys**의 키(`sb_secret_`로 시작). 없으면 "Create new secret key"로 하나 만든다(이름 vercel). 레거시 service_role 키는 쓰지 않는다.
3. **미리보기 재배포**: Deployments에서 브랜치 `claude/project-thread-dvij9n`의 최신 Preview 배포(PR #4)를 Redeploy, Ready까지 대기.
4. **시험** (미리보기 주소: https://ottsns-git-claude-project-thread-dvij9n-caprison-4408s-projects.vercel.app)
   - /search 에서 다음을 각각 입력하고 결과가 뜨는지, 대략 몇 건인지 적는다: `헤어질 결심`, `더 글로리`, `오징어 게임`, `무빙`, `The Bear`, `Parasite`(영어로 기생충이 나오는지), `지옥`
   - 결과 하나를 눌러 작품 상세(/works/…)가 뜨는지, 제목·"영화/시리즈 · 연도"·소개·"이 작품으로 글쓰기"가 보이는지
   - 오류 문구("작품 정보를 불러오지 못했어요" 등)가 뜨면 그대로 적고, Vercel → 해당 배포 → Logs에서 `tmdb search unavailable` 또는 `works cache upsert failed` 줄의 뒤쪽 내용만 적는다.

## 맥락
- Supabase 프로젝트 **yegam-dev** (ref `xywxzfpwxlmuoakalpsn`). 이름이 비슷한 **yegam** 프로젝트는 절대 건드리지 않는다. Supabase에서는 키 확인·생성 외에 설정을 바꾸지 않는다.
- TMDB는 출시 전 상업적 이용 조건 확인이 필요하다(기능 명세 SEARCH-02). 이번 발급은 개발용이다.

## 결과로 알려 줄 것
- TMDB 가입·토큰 발급 여부(막혔다면 문구)
- Vercel 환경변수 2개 추가 여부 (값은 적지 않음)
- 미리보기 재배포 상태
- 검색어별 결과 여부·건수, 작품 상세 표시 여부, 오류 문구

## 주의
비밀번호, API 키, 토큰, Secret key는 이 파일이나 결과 파일에 절대 넣지 않는다. 레포는 공개다.
