# Turning on the shared garden

Out of the box, "Plant a flower" works per visitor: each person sees their own flower, saved in their browser.
To make one garden that every visitor adds to, connect a free Supabase database (about 10 minutes).

## 1. Create the database
1. Sign up at supabase.com and create a new project (the free tier is enough).
2. Open **SQL Editor**, paste the following, and click **Run**:

```sql
create table public.garden_flowers (
  id bigint generated always as identity primary key,
  kind smallint not null check (kind between 0 and 5),
  created_at timestamptz not null default now()
);

alter table public.garden_flowers enable row level security;

-- Anyone can see the garden and plant one flower type (0-5). Nobody can edit or delete.
create policy "see the garden"  on public.garden_flowers for select to anon using (true);
create policy "plant a flower"     on public.garden_flowers for insert to anon with check (kind between 0 and 5);

-- Throttle: reject inserts if more than 30 flowers arrived in the last minute.
create or replace function public.garden_throttle() returns trigger
language plpgsql security definer set search_path = public as $$
begin
  if (select count(*) from public.garden_flowers where created_at > now() - interval '1 minute') >= 30 then
    raise exception 'too many flowers, try again shortly';
  end if;
  return new;
end $$;

create trigger garden_throttle before insert on public.garden_flowers
for each row execute function public.garden_throttle();
```

## 2. Connect the site
1. In Supabase, open **Project Settings → API**.
2. Copy the **Project URL** and the **anon public** key.
3. In `index.html`, find `const GARDEN_DB` and fill both in:
```js
const GARDEN_DB = { url: "https://YOUR-PROJECT.supabase.co", anonKey: "YOUR-ANON-KEY" };
```
4. Commit and push. The garden is now shared, and a flower counter appears.

## Why this is safe to publish
- The anon key is designed to be public. What it can do is limited by the row-level security rules above.
- Visitors can only add a single number from 0 to 5 (the flower type). There's no free text, so there's nothing to moderate and nothing to inject.
- No names, emails, IP addresses or cookies are stored. Each visitor's own flower is remembered only in their browser.
- Flowers can't be edited or deleted through the site, and the throttle limits spam.
- "One flower per visitor" is enforced in the browser, so it's a courtesy, not a security control. The database rules and the throttle are the real limits.
