---
status: todo
from: claude-code
created: 2026-11-30T01:02:00+09:00
---

## 할 일
Supabase 대시보드 SQL Editor에서 Still Here 8단계 DB 변경(신고·차단·관리자·회원 탈퇴)을 적용해 주세요.
Claude Code 쪽 MCP로 적용하려 했더니 확인 창이 떠서 시간 초과로 멈췄습니다(SON 앱에는 그 창이 안 보입니다).

1. https://supabase.com/dashboard 에 로그인 → 프로젝트 **yegam-dev** (ref `xywxzfpwxlmuoakalpsn`, 서울)를 엽니다.
   **"yegam" 프로젝트(ref tkrsbuxmjtuetnpiavtr)는 절대 열거나 건드리지 마세요.**
2. 왼쪽 메뉴 SQL Editor → New query.
3. 아래 "SQL 1" 전체를 붙여넣고 Run. (함수 안에 delete 문이 있어 "파괴적 작업" 경고가 뜰 수 있습니다. 실제로 지우는 것은 없고 함수만 만듭니다. 그대로 실행해 주세요.)
4. 새 query에 "SQL 2"를 붙여넣고 Run. SON 계정(닉네임 중앙공원)을 관리자로 지정합니다.
5. 새 query에 "확인 SQL"을 붙여넣고 Run. 결과를 그대로 보고해 주세요.
   기대값: functions = 10, son_role = admin, trigger = 1

## 보고할 것
- SQL 1, 2가 오류 없이 끝났는지 (오류가 나면 오류 문구 전체)
- 확인 SQL 결과 한 줄

## 맥락
- 저장소: github.com/caprison00/ottsns, PR #11 (8단계). 이 SQL은 그 PR의 supabase/migrations/20261129000008_moderation.sql 과 같습니다.
- 이 DB가 적용된 뒤에 Claude Code가 PR을 합치고 운영 화면을 확인합니다.

## 주의
비밀번호, API 키, 토큰은 이 파일에 절대 넣지 않는다.

## SQL 1
```sql
-- 8단계: 신고, 차단, 관리자, 회원 탈퇴 (MOD-02·03, ADMIN-01~04, AUTH-04)

-- ─────────────────────────────────────────────
-- 탈퇴한 회원의 글·답글 (AUTH-04, 2026-11-29 사용자 결정)
-- 글과 답글은 남기고 작성자는 "탈퇴한 사용자"로 보인다. 프로필(닉네임·소개·사진)은 계속 가린다.
-- 그래서 글·답글 공개 조건에서 '탈퇴 계정 제외'를 빼고 차단 관계만 거른다.
-- ─────────────────────────────────────────────
alter policy posts_read on public.posts using (
  (status = 'published' and not private.is_blocked_with(author_id))
  or (author_id = (select auth.uid()) and status <> 'deleted')
  or private.is_admin()
);

alter policy comments_read on public.comments using (
  private.is_admin()
  or (
    exists (select 1 from public.posts p where p.id = post_id)   -- 원글을 볼 수 있을 때만
    and (
      (status = 'published' and not private.is_blocked_with(author_id))
      or (author_id = (select auth.uid()) and status <> 'deleted')
    )
  )
);

-- 탈퇴하지 않은 계정인지 (차단 여부와 무관). 차단 대상 확인 등에 쓴다.
create or replace function private.is_live_user(target uuid) returns boolean
language sql stable security definer set search_path = '' as $$
  select exists (select 1 from public.users u where u.id = target and u.status <> 'withdrawn');
$$;
revoke execute on function private.is_live_user(uuid) from public, anon;
grant execute on function private.is_live_user(uuid) to authenticated;

-- 추천 피드 후보: 탈퇴 회원의 글도 넣고 차단 관계만 뺀다. (0007의 함수와 이 조건 한 줄만 다르다)
create or replace function public.feed_recommended(as_of timestamptz default now(), page_offset integer default 0, page_size integer default 20)
returns table (post_id uuid, score double precision)
language sql stable security definer set search_path = '' as $$
  with cfg as (
    select
      coalesce((s.value->>'recency')::float8, 0.40) as w_rec,
      coalesce((s.value->>'reaction')::float8, 0.25) as w_react,
      coalesce((s.value->>'taste')::float8, 0.25) as w_taste,
      coalesce((s.value->>'follow')::float8, 0.10) as w_follow,
      greatest(coalesce((s.value->>'reaction_window_hours')::float8, 72), 1) as win,
      greatest(coalesce((s.value->>'recency_half_life_hours')::float8, 24), 1) as half
    from (select 1) one left join public.app_settings s on s.key = 'feed_weights'
  ),
  me as (select (select auth.uid()) as id),
  my_favs as (select f.work_id from public.favorite_works f join me on f.user_id = me.id),
  my_follows as (select fo.followee_id from public.follows fo join me on fo.follower_id = me.id),
  avail as (
    select
      exists (select 1 from my_favs) as has_taste,
      exists (select 1 from my_follows) as has_follow
  ),
  cand as (
    select p.id, p.author_id, p.created_at
    from public.posts p
    where p.status = 'published' and p.created_at <= as_of
      and not private.is_blocked_with(p.author_id)
    order by p.created_at desc
    limit 1000
  ),
  scored as (
    select c.id, c.author_id, c.created_at,
      power(0.5, greatest(extract(epoch from (as_of - c.created_at)) / 3600.0, 0) / cfg.half) as s_rec,
      (select count(*) from public.post_likes l
         where l.post_id = c.id and l.created_at > as_of - make_interval(secs => cfg.win * 3600))
      + (select count(*) from public.comments m
         where m.post_id = c.id and m.status = 'published'
           and m.created_at > as_of - make_interval(secs => cfg.win * 3600)) as n_react,
      least((select count(*) from public.favorite_works fa
               where fa.user_id = c.author_id and fa.work_id in (select work_id from my_favs)), 3) / 3.0 as s_taste,
      case when c.author_id in (select followee_id from my_follows) then 1.0 else 0.0 end as s_follow
    from cand c, cfg
  ),
  norm as (
    select s.*, max(s.n_react) over () as max_react from scored s
  )
  select n.id,
    (cfg.w_rec * n.s_rec
      + cfg.w_react * case when n.max_react > 0 then ln(1 + n.n_react) / ln(1 + n.max_react) else 0 end
      + case when avail.has_taste then cfg.w_taste * n.s_taste else 0 end
      + case when avail.has_follow then cfg.w_follow * n.s_follow else 0 end)
    / nullif(cfg.w_rec + cfg.w_react
      + case when avail.has_taste then cfg.w_taste else 0 end
      + case when avail.has_follow then cfg.w_follow else 0 end, 0) as score
  from norm n, cfg, avail, me
  order by
    (n.author_id = me.id and n.created_at > as_of - interval '10 minutes') desc nulls last,
    score desc nulls last, n.created_at desc, n.id desc
  offset greatest(page_offset, 0) limit least(greatest(page_size, 1), 50);
$$;

-- ─────────────────────────────────────────────
-- 차단 (MOD-03)
-- 차단하면 서로 팔로우가 풀린다(blocks_unfollow 트리거, 0002). 해제해도 팔로우는 되살리지 않는다.
-- 탈퇴 계정은 차단할 대상이 아니다.
-- ─────────────────────────────────────────────
alter policy blocks_insert on public.blocks with check (
  blocker_id = (select auth.uid()) and private.is_active_member() and private.is_live_user(blocked_id)
);

-- 내가 차단한 사람 목록. 차단 상대의 프로필은 RLS로 가려지므로 목록에 필요한 최소 정보만 돌려준다.
create or replace function public.my_blocks()
returns table (user_id uuid, nickname text, avatar_color text, avatar_path text, blocked_at timestamptz)
language sql stable security definer set search_path = '' as $$
  select b.blocked_id, pr.nickname::text, pr.avatar_color, pr.avatar_path, b.created_at
  from public.blocks b
  join public.profiles pr on pr.id = b.blocked_id
  join public.users u on u.id = b.blocked_id and u.status <> 'withdrawn'
  where b.blocker_id = (select auth.uid())
  order by b.created_at desc
  limit 500;
$$;
revoke execute on function public.my_blocks() from public, anon;
grant execute on function public.my_blocks() to authenticated;

-- ─────────────────────────────────────────────
-- 신고 (MOD-02): 대상이 실제로 있고 내 것이 아닐 때만 받는다. 신고 수로 자동 삭제하지 않는다.
-- ─────────────────────────────────────────────
create or replace function public.reports_validate() returns trigger
language plpgsql security definer set search_path = '' as $$
declare owner uuid;
begin
  if new.target_type = 'post' then
    select p.author_id into owner from public.posts p where p.id = new.target_id and p.status <> 'deleted';
  elsif new.target_type = 'comment' then
    select c.author_id into owner from public.comments c where c.id = new.target_id and c.status <> 'deleted';
  else
    select u.id into owner from public.users u where u.id = new.target_id and u.status <> 'withdrawn';
  end if;
  if owner is null then raise exception 'report target not found' using errcode = '23503'; end if;
  if owner = new.reporter_id then raise exception 'cannot report own content' using errcode = '42501'; end if;
  return new;
end $$;
create trigger reports_validate before insert on public.reports
  for each row execute function public.reports_validate();
revoke execute on function public.reports_validate() from public, anon, authenticated;

-- ─────────────────────────────────────────────
-- 관리자 (ADMIN-01~04). 모든 함수는 본문에서 관리자인지 확인하고, 처리할 때마다 moderation_logs에 남긴다.
-- ─────────────────────────────────────────────
create or replace function private.require_admin() returns uuid
language plpgsql stable security definer set search_path = '' as $$
begin
  if not private.is_admin() then raise exception 'admin only' using errcode = '42501'; end if;
  return (select auth.uid());
end $$;
revoke execute on function private.require_admin() from public, anon;
grant execute on function private.require_admin() to authenticated;

-- LIKE 검색어의 %, _, \ 를 글자 그대로 찾게 한다
create or replace function private.like_pattern(q text) returns text
language sql immutable set search_path = '' as $$
  select '%' || replace(replace(replace(coalesce(q, ''), '\', '\\'), '%', '\%'), '_', '\_') || '%';
$$;
grant execute on function private.like_pattern(text) to authenticated;

-- 대상 하나의 요약: 미리보기 글, 상태, 작성자
create or replace function private.report_target_summary(t public.report_target, tid uuid)
returns table (preview text, target_status text, author_id uuid, author_nickname text, post_id uuid)
language sql stable security definer set search_path = '' as $$
  select left(coalesce(nullif(p.title, ''), p.body), 120), p.status::text, p.author_id, pr.nickname::text, p.id
  from public.posts p left join public.profiles pr on pr.id = p.author_id
  where t = 'post' and p.id = tid
  union all
  select left(c.body, 120), c.status::text, c.author_id, pr.nickname::text, c.post_id
  from public.comments c left join public.profiles pr on pr.id = c.author_id
  where t = 'comment' and c.id = tid
  union all
  select left(pr.bio, 120), u.status::text, u.id, pr.nickname::text, null
  from public.users u left join public.profiles pr on pr.id = u.id
  where t = 'user' and u.id = tid;
$$;
revoke execute on function private.report_target_summary(public.report_target, uuid) from public, anon;
grant execute on function private.report_target_summary(public.report_target, uuid) to authenticated;

-- 신고 목록·상세 (ADMIN-04). p_id를 주면 그 신고 하나.
create or replace function public.admin_reports(
  p_status public.report_status default null, p_id uuid default null,
  page_offset integer default 0, page_size integer default 30)
returns table (
  id uuid, target_type public.report_target, target_id uuid, reason public.report_reason, detail text,
  status public.report_status, resolution text, created_at timestamptz, handled_at timestamptz,
  reporter_id uuid, reporter_nickname text, handler_nickname text,
  target_preview text, target_status text, target_author_id uuid, target_author_nickname text, target_post_id uuid,
  same_target_count integer
)
language plpgsql stable security definer set search_path = '' as $$
begin
  perform private.require_admin();
  return query
  select r.id, r.target_type, r.target_id, r.reason, r.detail, r.status, r.resolution, r.created_at, r.handled_at,
    r.reporter_id, rp.nickname::text, hp.nickname::text,
    s.preview, s.target_status, s.author_id, s.author_nickname, s.post_id,
    (select count(*)::integer from public.reports x where x.target_type = r.target_type and x.target_id = r.target_id)
  from public.reports r
  left join public.profiles rp on rp.id = r.reporter_id
  left join public.profiles hp on hp.id = r.handled_by
  left join lateral private.report_target_summary(r.target_type, r.target_id) s on true
  where (p_id is null or r.id = p_id) and (p_status is null or r.status = p_status)
  order by r.created_at desc, r.id
  offset greatest(page_offset, 0) limit least(greatest(page_size, 1), 100);
end $$;

-- 신고 상태 변경 (처리 대기 → 검토 중 → 처리 완료). 처리 결과와 담당자를 남긴다.
create or replace function public.admin_update_report(p_id uuid, p_status public.report_status, p_resolution text)
returns void
language plpgsql security definer set search_path = '' as $$
declare me uuid := private.require_admin(); r public.reports;
begin
  if p_status = 'resolved' and coalesce(btrim(p_resolution), '') = '' then
    raise exception 'resolution required' using errcode = '22023';
  end if;
  update public.reports set status = p_status,
    resolution = nullif(btrim(coalesce(p_resolution, '')), ''),
    handled_by = me, handled_at = now()
  where id = p_id returning * into r;
  if not found then raise exception 'report not found' using errcode = '23503'; end if;
  insert into public.moderation_logs (admin_id, action, target_type, target_id, reason)
  values (me, 'report_' || p_status::text, r.target_type, r.target_id,
          coalesce(nullif(btrim(coalesce(p_resolution, '')), ''), '신고 상태 변경'));
end $$;

-- 사용자 검색 (ADMIN-02): 닉네임 또는 ID. 신고 수 = 그 사람과 그 사람 글·답글에 들어온 신고.
create or replace function public.admin_users(q text default null, p_id uuid default null,
  page_offset integer default 0, page_size integer default 30)
returns table (
  id uuid, nickname text, role public.user_role, status public.account_status, suspended_reason text,
  created_at timestamptz, post_count integer, comment_count integer, report_count integer
)
language plpgsql stable security definer set search_path = '' as $$
begin
  perform private.require_admin();
  return query
  select u.id, pr.nickname::text, u.role, u.status, u.suspended_reason, u.created_at,
    (select count(*)::integer from public.posts p where p.author_id = u.id and p.status <> 'deleted'),
    (select count(*)::integer from public.comments c where c.author_id = u.id and c.status <> 'deleted'),
    (select count(*)::integer from public.reports r where
        (r.target_type = 'user' and r.target_id = u.id)
        or (r.target_type = 'post' and r.target_id in (select p.id from public.posts p where p.author_id = u.id))
        or (r.target_type = 'comment' and r.target_id in (select c.id from public.comments c where c.author_id = u.id)))
  from public.users u
  left join public.profiles pr on pr.id = u.id
  where (p_id is null or u.id = p_id)
    and (coalesce(btrim(q), '') = '' or pr.nickname::text ilike private.like_pattern(btrim(q)) or u.id::text = btrim(q))
  order by u.created_at desc, u.id
  offset greatest(page_offset, 0) limit least(greatest(page_size, 1), 100);
end $$;

-- 이용 정지·해제 (ADMIN-02). 관리자 자신과 탈퇴 계정은 바꿀 수 없다.
create or replace function public.admin_set_user_status(p_id uuid, p_status public.account_status, p_reason text)
returns void
language plpgsql security definer set search_path = '' as $$
declare me uuid := private.require_admin();
begin
  if p_status not in ('active', 'suspended') then raise exception 'bad status' using errcode = '22023'; end if;
  if coalesce(btrim(p_reason), '') = '' then raise exception 'reason required' using errcode = '22023'; end if;
  if p_id = me then raise exception 'cannot change self' using errcode = '42501'; end if;
  update public.users set status = p_status,
    suspended_reason = case when p_status = 'suspended' then btrim(p_reason) else null end
  where id = p_id and status <> 'withdrawn' and status <> p_status;
  if not found then raise exception 'user not changeable' using errcode = '23503'; end if;
  insert into public.moderation_logs (admin_id, action, target_type, target_id, reason)
  values (me, case when p_status = 'suspended' then 'suspend' else 'unsuspend' end, 'user', p_id, btrim(p_reason));
end $$;

-- 게시글·댓글 검색 (ADMIN-03). p_kind는 'post' 또는 'comment'.
create or replace function public.admin_content(p_kind public.report_target, q text default null,
  p_status public.content_status default null, p_id uuid default null, p_author uuid default null,
  page_offset integer default 0, page_size integer default 30)
returns table (
  id uuid, kind public.report_target, post_id uuid, author_id uuid, author_nickname text,
  title text, body text, is_spoiler boolean, status public.content_status, created_at timestamptz,
  report_count integer
)
language plpgsql stable security definer set search_path = '' as $$
begin
  perform private.require_admin();
  if p_kind = 'post' then
    return query
    select p.id, p_kind, p.id, p.author_id, pr.nickname::text, p.title, p.body, p.is_spoiler, p.status, p.created_at,
      (select count(*)::integer from public.reports r where r.target_type = 'post' and r.target_id = p.id)
    from public.posts p left join public.profiles pr on pr.id = p.author_id
    where (p_id is null or p.id = p_id) and (p_author is null or p.author_id = p_author)
      and (p_status is null or p.status = p_status)
      and (coalesce(btrim(q), '') = '' or p.body ilike private.like_pattern(btrim(q))
           or coalesce(p.title, '') ilike private.like_pattern(btrim(q)))
    order by p.created_at desc, p.id
    offset greatest(page_offset, 0) limit least(greatest(page_size, 1), 100);
  elsif p_kind = 'comment' then
    return query
    select c.id, p_kind, c.post_id, c.author_id, pr.nickname::text, null::text, c.body, c.is_spoiler, c.status, c.created_at,
      (select count(*)::integer from public.reports r where r.target_type = 'comment' and r.target_id = c.id)
    from public.comments c left join public.profiles pr on pr.id = c.author_id
    where (p_id is null or c.id = p_id) and (p_author is null or c.author_id = p_author)
      and (p_status is null or c.status = p_status)
      and (coalesce(btrim(q), '') = '' or c.body ilike private.like_pattern(btrim(q)))
    order by c.created_at desc, c.id
    offset greatest(page_offset, 0) limit least(greatest(page_size, 1), 100);
  else
    raise exception 'bad kind' using errcode = '22023';
  end if;
end $$;

-- 콘텐츠 숨김·복원·삭제 (ADMIN-03). 삭제는 되돌리지 않는다. 처리 사유는 반드시 남긴다.
create or replace function public.admin_set_content_status(p_kind public.report_target, p_id uuid,
  p_status public.content_status, p_reason text)
returns void
language plpgsql security definer set search_path = '' as $$
declare me uuid := private.require_admin(); cur public.content_status;
begin
  if coalesce(btrim(p_reason), '') = '' then raise exception 'reason required' using errcode = '22023'; end if;
  if p_kind = 'post' then
    select status into cur from public.posts where id = p_id for update;
  elsif p_kind = 'comment' then
    select status into cur from public.comments where id = p_id for update;
  else
    raise exception 'bad kind' using errcode = '22023';
  end if;
  if cur is null or cur = 'deleted' or cur = p_status then
    raise exception 'content not changeable' using errcode = '23503';
  end if;
  if p_kind = 'post' then
    update public.posts set status = p_status where id = p_id;
  else
    update public.comments set status = p_status where id = p_id;
  end if;
  insert into public.moderation_logs (admin_id, action, target_type, target_id, reason)
  values (me, case p_status when 'hidden' then 'hide' when 'published' then 'restore' else 'delete' end,
          p_kind, p_id, btrim(p_reason));
end $$;

-- 처리 이력 (ADMIN-02·03): 대상 하나에 대한 관리자 처리 기록. 사용자는 그 사람 글·답글 처리도 함께 보여 준다.
create or replace function public.admin_logs(p_type public.report_target, p_id uuid)
returns table (id uuid, action text, target_type public.report_target, target_id uuid, reason text,
  created_at timestamptz, admin_nickname text)
language plpgsql stable security definer set search_path = '' as $$
begin
  perform private.require_admin();
  return query
  select l.id, l.action, l.target_type, l.target_id, l.reason, l.created_at, pr.nickname::text
  from public.moderation_logs l left join public.profiles pr on pr.id = l.admin_id
  where (l.target_type = p_type and l.target_id = p_id)
     or (p_type = 'user' and (
          (l.target_type = 'post' and l.target_id in (select p.id from public.posts p where p.author_id = p_id))
       or (l.target_type = 'comment' and l.target_id in (select c.id from public.comments c where c.author_id = p_id))))
  order by l.created_at desc
  limit 200;
end $$;

revoke execute on function public.admin_reports(public.report_status, uuid, integer, integer) from public, anon;
revoke execute on function public.admin_update_report(uuid, public.report_status, text) from public, anon;
revoke execute on function public.admin_users(text, uuid, integer, integer) from public, anon;
revoke execute on function public.admin_set_user_status(uuid, public.account_status, text) from public, anon;
revoke execute on function public.admin_content(public.report_target, text, public.content_status, uuid, uuid, integer, integer) from public, anon;
revoke execute on function public.admin_set_content_status(public.report_target, uuid, public.content_status, text) from public, anon;
revoke execute on function public.admin_logs(public.report_target, uuid) from public, anon;
grant execute on function public.admin_reports(public.report_status, uuid, integer, integer) to authenticated;
grant execute on function public.admin_update_report(uuid, public.report_status, text) to authenticated;
grant execute on function public.admin_users(text, uuid, integer, integer) to authenticated;
grant execute on function public.admin_set_user_status(uuid, public.account_status, text) to authenticated;
grant execute on function public.admin_content(public.report_target, text, public.content_status, uuid, uuid, integer, integer) to authenticated;
grant execute on function public.admin_set_content_status(public.report_target, uuid, public.content_status, text) to authenticated;
grant execute on function public.admin_logs(public.report_target, uuid) to authenticated;

-- ─────────────────────────────────────────────
-- 회원 탈퇴 (AUTH-04)
-- 계정을 탈퇴 상태로 바꾸고 공개 프로필과 개인 활동 기록을 지운다.
--   지움: 닉네임(자리표시로 바꿔 다른 사람이 쓸 수 있게), 소개, 사진, 좋아하는 작품, 팔로우, 좋아요, 저장, 차단
--   남김: 글·답글("탈퇴한 사용자"로 표시), 신고 기록(운영 증거)
-- 로그인 수단(auth.users)은 서버가 서비스 키로 지운다. 돌려주는 값은 지울 프로필 사진 경로다.
-- ─────────────────────────────────────────────
create or replace function public.withdraw_account() returns text
language plpgsql security definer set search_path = '' as $$
declare me uuid := (select auth.uid()); old_avatar text;
begin
  if me is null then raise exception 'login required' using errcode = '42501'; end if;
  update public.users set status = 'withdrawn', suspended_reason = null
  where id = me and status <> 'withdrawn';
  if not found then raise exception 'already withdrawn' using errcode = '42501'; end if;

  select avatar_path into old_avatar from public.profiles where id = me;
  update public.profiles
     set nickname = 'withdrawn_' || left(replace(me::text, '-', ''), 10), bio = '', avatar_path = null
   where id = me;

  delete from public.follows where follower_id = me or followee_id = me;
  delete from public.favorite_works where user_id = me;
  delete from public.post_likes where user_id = me;
  delete from public.bookmarks where user_id = me;
  delete from public.blocks where blocker_id = me or blocked_id = me;
  return old_avatar;
end $$;
revoke execute on function public.withdraw_account() from public, anon;
grant execute on function public.withdraw_account() to authenticated;
```

## SQL 2
```sql
update public.users set role = 'admin' where id = '6d24e201-a461-4a66-b9ac-4eb80badad4d';
```

## 확인 SQL
```sql
select
  (select count(*) from pg_proc where proname in ('is_live_user','my_blocks','reports_validate','require_admin','admin_reports','admin_update_report','admin_users','admin_set_user_status','admin_content','withdraw_account')) as functions,
  (select role from public.users where id = '6d24e201-a461-4a66-b9ac-4eb80badad4d') as son_role,
  (select count(*) from pg_trigger where tgname = 'reports_validate') as trigger;
```
