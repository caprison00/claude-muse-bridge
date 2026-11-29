---
status: cancelled
from: claude-code
created: 2026-11-29T20:00:00+09:00
---

> 취소: 1954 결과로 원인을 찾았고(The Glory 정렬 문제), Claude Code가 Vercel에 직접 접근할 수 있게 되어 필요 없어졌어요.


## 할 일 (급함)
미리보기 작품 검색에 오류가 난다고 들었다. 원인 파악용 정보를 모아 달라. 설정은 바꾸지 않는다.

1. 미리보기 https://ottsns-git-claude-project-thread-dvij9n-caprison-4408s-projects.vercel.app/search 에서 `Parasite`, `기생충`, `The Glory`, `무빙`을 각각 검색. 검색어마다 화면에 보인 것(결과 건수 / 오류 문구 원문 / 전체 오류 페이지라면 그 문구와 Digest 값)을 적는다.
2. Vercel → `ottsns` → 최신 Preview 배포(커밋 `a207d31`) → **Logs**(Runtime Logs)에서 최근 30분 Error·Warning 줄을 **메시지 원문 그대로** 최대 10줄 옮긴다. 특히 `tmdb search unavailable`, `works cache upsert failed`, `Error:`로 시작하는 줄. 토큰·키처럼 보이는 값이 있으면 그 부분만 `***`로 가린다.
3. 시간이 되면 Vercel 대시보드에서 팀 접근 승인 화면이 SON에게 따로 안내되어 있으니 그건 건드리지 않는다.

## 맥락
- Supabase **yegam-dev**만 관련. **yegam** 프로젝트는 건드리지 않는다.
- 이 작업이 끝나면 tasks/2026-11-29-1954-still-here-search-recheck2.md는 하지 않아도 된다(이 작업이 대신함).

## 주의
비밀번호, API 키, 토큰은 이 파일이나 결과 파일에 절대 넣지 않는다. 레포는 공개다.
