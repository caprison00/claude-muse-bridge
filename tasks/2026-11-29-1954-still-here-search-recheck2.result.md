---
status: done
completed: 2026-11-29T20:01:00+09:00
---

# 결과: Still Here 영어 검색 재시험 2차 (커밋 a207d31, PR #4)

## 배포 상태: Ready ✅
- Vercel ottsns → Deployments 최상단: 커밋 `a207d31` (브랜치 `claude/project-thread-dvij9n`), Preview, Ready (13초 소요, 배포 시각 2026-11-29 19:54:31 KST)
- 커밋 메시지: "작품 검색: 영어 검색어는 en-US로도 검색해 영어 제목 매칭"
- 오류 없음. Redeploy 하지 않음. 설정 변경 없음.
- 확인 페이지: https://vercel.com/caprison-4408s-projects/ottsns/deployments

## 검색 시험 (미리보기 https://ottsns-git-claude-project-thread-dvij9n-caprison-4408s-projects.vercel.app/search)
- `Parasite` → 1위: 기생충 (영화 · 2019) ✅ — 제목이 한국어 "기생충"으로 표시됨. (결과 20개)
- `Decision to Leave` → 1위이자 유일한 결과: 헤어질 결심 (영화 · 2022) ✅
- `The Glory` → 더 글로리 없음 ❌ — 결과 20개 전수 확인. 1위는 "귀녀 (귀신 소녀의 비밀) · 시리즈 · 2025"였고 나머지도 영문 제목과 무관한 작품들.
- `무빙` → 1위: 무빙 (시리즈 · 2023) ✅ — 한글 검색 그대로 동작. (2위 무빙 · 영화 · 1998, 3위 마인드 무빙 · 영화 · 2015 등)

## 작품 상세 페이지: 정상 ✅
- 무빙 상세(/works/b65cce0b-4271-40be-be0d-23550bf0411c): "무빙 / Moving / 시리즈 · 2023" 표시됨.

## 오류 문구
- 4개 검색 페이지와 무빙 상세 페이지에서 오류 문구 없음. 상세 페이지의 "아직 이 작품의 대화가 없어요"는 대화가 없는 빈 상태 안내일 뿐 오류가 아님.

## 결론
영어 검색어 Parasite와 Decision to Leave는 이제 한국어 제목으로 매칭된다. 단, `The Glory`로는 더 글로리(2022 시리즈)를 찾지 못하는 문제가 남았다 — 추가 수정 필요.
