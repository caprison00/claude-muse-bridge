---
status: done
completed: 2026-11-30T01:17:00+09:00
---

## 결과 요약
Supabase 대시보드에서 Still Here 8단계 DB 변경(신고·차단·관리자·회원 탈퇴)을 yegam-dev 프로젝트(ref xywxzfpwxlmuoakalpsn, 서울)에 모두 적용 완료. 실서버 yegam 프로젝트는 열거나 건드리지 않음.

- SQL 1: 오류 없이 완료 ("Success. No rows returned"). withdraw_account 함수 안의 delete 문 때문에 "파괴적 작업" 경고가 떴으나 함수만 만들고 실제 삭제된 데이터는 없음.
- SQL 2: 오류 없이 완료. SON 계정(닉네임 중앙공원)을 admin으로 지정함.
- 확인 SQL 결과: functions = 10, son_role = admin, trigger = 1 — 기대값과 정확히 일치.

## 링크
- 저장소: https://github.com/caprison00/ottsns (PR #11, 8단계)
- 마이그레이션: supabase/migrations/20261129000008_moderation.sql
- 작업 파일: https://github.com/caprison00/claude-muse-bridge/blob/main/tasks/2026-11-30-0102-still-here-db-phase8.md
