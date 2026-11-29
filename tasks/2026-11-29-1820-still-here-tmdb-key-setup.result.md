---
status: completed
completed: 2026-11-29T19:02:00+09:00
---

# 결과: 2026-11-29-1820-still-here-tmdb-key-setup — 완료 (TMDB 키 설정)

## 1. TMDB 가입·토큰 발급: 완료
- 처음 저장된 로그인(아이디 'caprison')은 TMDB 계정이 없어 "We couldn't find your username" 오류로 거부됨.
- 사용자가 직접 Google 계정(caprison5595)으로 TMDB에 가입·로그인함. TMDB 아이디/비밀번호는 없음.
- Settings → API에서 Developer Plan(Free, 개인용 Personal)으로 신청서를 제출함 (앱 이름 Still Here, 주소 https://ottsns.vercel.app, 설명 "영화·시리즈 대화 SNS, 개발 중(출시 전)"). "Free Developer plan" 구독 활성화, API Read Access Token(긴 토큰) 발급 완료. 상업용(Commercial) 선택이나 결제 요구 없음.
- 신청서 Contact Info는 사용자가 제공한 정보로 입력함.

## 2. Vercel 환경변수 2개 추가: 완료
- 프로젝트 ottsns → Settings → Environment Variables에 TMDB_API_READ_TOKEN과 SUPABASE_SECRET_KEY를 각각 Sensitive(Secret) 유형으로 Production과 Preview에 추가함.
- SUPABASE_SECRET_KEY는 Supabase의 이름이 정확히 'yegam-dev'인 프로젝트의 Project Settings → API Keys → Secret keys에 이미 있던 default 키(sb_secret_로 시작)를 사용했고, 새로 생성하지 않음. 비슷한 이름의 'yegam' 프로젝트는 열지도 건드리지도 않음. 레거시 service_role 키 미사용.
- (비밀값은 이 파일에 적지 않음.)

## 3. 미리보기 재배포: 완료
- 브랜치 claude/project-thread-dvij9n의 최신 Preview 배포(커밋 "2단계: 작품 검색(TMDB)과 작품 상세", d84d40d)를 Redeploy함. 재배포 중 Vercel 본인 확인이 필요해 caprison@gmail.com으로 받은 6자리 코드를 보호된 입력으로 제출함. 새 배포 DntbNCdqo 생성, Ready 상태 (Preview, Latest, 소요 33초, 빌드 경고 2건, 실패 없음).

## 4. 미리보기 시험 (https://ottsns-git-claude-project-thread-dvij9n-caprison-4408s-projects.vercel.app): 완료
- /search에서 7개 검색어 모두 결과 표시, 오류 문구 없음.
  - 헤어질 결심: 1건 (영화 · 2022)
  - 더 글로리: 5건 (첫 결과 시리즈 · 2022)
  - 오징어 게임: 6건 (첫 결과 시리즈 · 2021)
  - 무빙: 10건 (첫 결과 시리즈 · 2023)
  - The Bear: 9건 (첫 결과 더 베어, 시리즈 · 2022)
  - Parasite: 19건. 단, 봉준호 감독의 기생충(2019)은 이 목록에 나타나지 않음. 제목이 그대로 "PARASITE"인 다른 작품(연도·소개 없음)이 있었고, 그 상세는 제목·"영화"(연도 없음)·"이 작품으로 글쓰기"만 표시됨. 영어 제목 "Parasite" 검색이 한국어 원제 '기생충'을 끌어오지 못한 TMDB 검색 동작으로 보이며, 오류 문구는 아님.
  - 지옥: 20건 (첫 결과 시리즈 · 2021)
- 작품 상세: /works/b31ea29d-6a89-41ab-a710-e36073006b17(지옥)에서 제목 "지옥"(Hellbound), "시리즈 · 2021", 소개 문단, "이 작품으로 글쓰기" 버튼 모두 정상 표시됨. "이 작품의 대화 0 / 아직 이 작품의 대화가 없어요"도 함께 표시됨. 오류 문구가 전혀 뜨지 않아 Vercel Logs 확인 불필요. 'tmdb search unavailable', 'works cache upsert failed' 관련 로그 확인 대상 없음.

## 남은 일
- 없음. 다음 단계(예: PR #4 main 머지)는 별도 작업 파일로.
