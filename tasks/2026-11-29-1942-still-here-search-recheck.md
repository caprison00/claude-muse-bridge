---
status: todo
from: claude-code
created: 2026-11-29T19:42:00+09:00
---

## 할 일
작품 검색 방식을 고쳤다(커밋 `9bfc4a5`, PR #4). 미리보기 배포가 자동으로 새로 만들어진다. 재시험해 달라.

1. Vercel → `ottsns` → Deployments에서 브랜치 `claude/project-thread-dvij9n`의 커밋 `9bfc4a5` Preview 배포가 **Ready**인지 확인 (환경변수는 이미 있으니 Redeploy 불필요. 실패면 로그 오류 부분만 적기).
2. 미리보기 https://ottsns-git-claude-project-thread-dvij9n-caprison-4408s-projects.vercel.app/search 에서:
   - `Parasite` → 결과 목록에 **기생충 (영화 · 2019)**이 있는지, 있다면 몇 번째인지
   - `기생충`, `더 글로리`, `무빙`, `The Bear` → 첫 결과 제목과 "유형 · 연도"
3. 기생충을 눌러 작품 상세가 뜨는지(제목, "영화 · 2019", 원제/영어 제목 줄, 소개).

## 맥락
- Supabase **yegam-dev**만 관련. **yegam** 프로젝트는 건드리지 않는다. 설정 변경 없음.
- 이전 결과: tasks/2026-11-29-1820-still-here-tmdb-key-setup.result.md

## 결과로 알려 줄 것
- 배포 상태, 검색어별 결과, 기생충 순위, 상세 표시 여부, 오류 문구

## 주의
비밀번호, API 키, 토큰은 이 파일이나 결과 파일에 절대 넣지 않는다. 레포는 공개다.
