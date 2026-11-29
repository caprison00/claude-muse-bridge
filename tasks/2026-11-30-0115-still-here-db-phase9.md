---
status: todo
from: claude-code
created: 2026-11-30T01:15:00+09:00
---

## 할 일
**먼저 tasks/2026-11-30-0102-still-here-db-phase8.md 를 끝낸 뒤에** 이어서 해 주세요. 같은 방식입니다.
Supabase 대시보드 SQL Editor에서 Still Here 9단계 DB 변경(분석 이벤트 표, 요청 제한 표와 함수)을 적용합니다.

1. https://supabase.com/dashboard → 프로젝트 **yegam-dev** (ref `xywxzfpwxlmuoakalpsn`, 서울).
   **"yegam" 프로젝트(ref tkrsbuxmjtuetnpiavtr)는 절대 열거나 건드리지 마세요.**
2. SQL Editor → New query → 아래 "SQL" 전체를 붙여넣고 Run. (revoke 문 때문에 경고가 뜰 수 있습니다. 데이터를 지우지 않습니다. 그대로 실행해 주세요.)
3. 새 query에 "확인 SQL"을 Run하고 결과를 그대로 보고해 주세요. 기대값: tables = 2, fn = 1, setting = 1

## 보고할 것
- SQL이 오류 없이 끝났는지 (오류면 문구 전체)
- 확인 SQL 결과 한 줄

## 맥락
- 저장소 github.com/caprison00/ottsns, 9단계 마이그레이션 supabase/migrations/20261129000009_analytics_rate_limits.sql 과 같은 내용입니다.

## 주의
비밀번호, API 키, 토큰은 이 파일에 절대 넣지 않는다.

## SQL
```sql
-- 9단계: 분석 이벤트(21장)와 요청 제한(20.1)

-- ─────────────────────────────────────────────
-- 분석 이벤트: 서버(서비스 키)만 쓰고 읽는다. RLS를 켜고 정책을 두지 않아 일반 API로는 접근할 수 없다.
-- 게시글 본문, 개인정보, 인증 토큰은 넣지 않는다. props는 정해진 키(ID·출처·여부)만 허용한다.
-- user_id: 회원이면 계정 ID (재방문·전환율 계산용), anon_id: 비회원 브라우저별 임의 ID
-- ─────────────────────────────────────────────
create table public.analytics_events (
  id bigint generated always as identity primary key,
  name text not null,
  user_id uuid,
  anon_id uuid,
  props jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now(),
  constraint analytics_name check (name in (
    'visit', 'post_view', 'work_view', 'profile_view', 'follow', 'comment_create',
    'post_create', 'compose_start', 'work_search', 'favorite_add', 'signup'
  )),
  constraint analytics_props_keys check (
    props - array['post_id', 'work_id', 'target_user_id', 'source', 'with_work', 'count'] = '{}'::jsonb
  ),
  constraint analytics_props_size check (pg_column_size(props) <= 512)
);
create index analytics_name_time_idx on public.analytics_events (name, created_at desc);
create index analytics_user_time_idx on public.analytics_events (user_id, created_at) where user_id is not null;
alter table public.analytics_events enable row level security;
revoke all on public.analytics_events from anon, authenticated;

-- ─────────────────────────────────────────────
-- 요청 제한 (20.1): 로그인·검색·게시·댓글·신고. 키마다 고정 창(window) 안의 횟수를 센다.
-- 키는 "동작:계정 ID" 또는 "동작:IP 해시"다(IP 원문은 저장하지 않는다). 행을 지우지 않고 창이 지나면 다시 센다.
-- 서버(서비스 키)만 부른다.
-- ─────────────────────────────────────────────
create table public.rate_limits (
  key text primary key,
  window_start timestamptz not null default now(),
  hits integer not null default 0,
  constraint rate_limits_key_len check (char_length(key) <= 200)
);
alter table public.rate_limits enable row level security;
revoke all on public.rate_limits from anon, authenticated;

-- 한 번 센다. 허용이면 true, 한도를 넘으면 false.
create or replace function public.rate_limit_hit(p_key text, p_max integer, p_window_seconds integer)
returns boolean
language plpgsql security definer set search_path = '' as $$
declare n integer;
begin
  insert into public.rate_limits as r (key, window_start, hits) values (p_key, now(), 1)
  on conflict (key) do update set
    hits = case when r.window_start < now() - make_interval(secs => p_window_seconds) then 1 else r.hits + 1 end,
    window_start = case when r.window_start < now() - make_interval(secs => p_window_seconds) then now() else r.window_start end
  returning hits into n;
  return n <= p_max;
end $$;
revoke execute on function public.rate_limit_hit(text, integer, integer) from public, anon, authenticated;
grant execute on function public.rate_limit_hit(text, integer, integer) to service_role;

-- 한도 설정값 (DECISION: 명세에 수치가 없어 임시안. 운영하며 조정한다)
insert into public.app_settings (key, value) values
  ('rate_limits', '{"login": [10, 600], "search": [60, 60], "post": [10, 600], "comment": [30, 600], "report": [20, 3600]}')
on conflict (key) do nothing;
```

## 확인 SQL
```sql
select
  (select count(*) from pg_tables where schemaname = 'public' and tablename in ('analytics_events', 'rate_limits')) as tables,
  (select count(*) from pg_proc where proname = 'rate_limit_hit') as fn,
  (select count(*) from public.app_settings where key = 'rate_limits') as setting;
```
