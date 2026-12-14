# Inbox watcher: get a ping when something lands

Claude can't be woken by a database row. No webhook starts a chat in a project, and an API worker would have none of the project's memory or connectors. What you can do reactively is **tell yourself**: the database spots the event and sends you a message. You then open the right project.

## What it does
- A request with no reply for 12 hours: one ping.
- A new reply addressed to the front door: one ping.
- Pings carry counts and crew names only, never request text.
- Quiet hours (21:30 to 07:00 local) and a daily cap (3 pings) so it can't nag.
- Each ping is logged as a row, so nothing is announced twice.

## Parts
`pg_cron` (schedule), `pg_net` (HTTP call), a secrets store for the bot token and chat id (Supabase Vault). Telegram is just a bot you create with BotFather; any chat app with a send-message HTTP API works the same way.

## SQL (Supabase; swap table names if yours differ)
```sql
create or replace function public.inbox_watch() returns void
language plpgsql security definer set search_path = public, vault, net as $$
declare
  local_now timestamp := now() at time zone '{TIMEZONE}';
  stale_ids text[]; reply_ids text[]; stale_crews text; reply_crews text;
  token text; chat text; msg text; pings_today int;
begin
  if local_now::time >= '21:30' or local_now::time < '07:00' then return; end if;

  select count(*) into pings_today from events
   where metadata->>'kind'='nudge'
     and occurred_at >= (date_trunc('day', local_now) at time zone '{TIMEZONE}');
  if pings_today >= 3 then return; end if;

  select array_agg(e.id::text), string_agg(distinct e.metadata->>'to', ', ')
    into stale_ids, stale_crews
  from events e
  where e.metadata->>'kind'='request' and e.occurred_at < now() - interval '12 hours'
    and not exists (select 1 from events r where r.metadata->>'kind'='reply' and r.metadata->>'reply_to'=e.id::text)
    and not exists (select 1 from events n where n.metadata->>'kind'='nudge' and n.metadata->'request_ids' ? e.id::text);

  select array_agg(r.id::text), string_agg(distinct r.metadata->>'from', ', ')
    into reply_ids, reply_crews
  from events r
  where r.metadata->>'kind'='reply' and r.metadata->>'to'='front-door'
    and not exists (select 1 from events n where n.metadata->>'kind'='nudge' and n.metadata->'reply_ids' ? r.id::text);

  if stale_ids is null and reply_ids is null then return; end if;

  msg := 'Crew inbox:'
    || case when reply_ids is not null then ' ' || array_length(reply_ids,1) || ' new reply from ' || reply_crews || '.' else '' end
    || case when stale_ids is not null then ' ' || array_length(stale_ids,1) || ' waiting 12h+ (' || stale_crews || ').' else '' end
    || ' Open the front door.';

  select decrypted_secret into token from vault.decrypted_secrets where name='telegram_bot_token';
  select decrypted_secret into chat  from vault.decrypted_secrets where name='telegram_chat_id';
  if token is null or chat is null then return; end if;

  perform net.http_post(
    url := 'https://api.telegram.org/bot' || token || '/sendMessage',
    body := jsonb_build_object('chat_id', chat, 'text', msg),
    headers := '{"Content-Type":"application/json"}'::jsonb);

  insert into events (thread_key,occurred_at,title,summary,source_ref,recorded_by,metadata)
  values ('inbox-watcher',now(),'Inbox ping sent',msg,'nudge:inbox:'||to_char(now(),'YYYYMMDDHH24MISS'),'inbox_watch',
          jsonb_build_object('kind','nudge','request_ids', to_jsonb(coalesce(stale_ids,'{}')),
                             'reply_ids', to_jsonb(coalesce(reply_ids,'{}'))));
end $$;

-- every 30 minutes; the function handles quiet hours in local time (cron runs in UTC)
select cron.schedule('inbox-watch', '*/30 * * * *', 'select public.inbox_watch()');
```
Store the two secrets with `vault.create_secret(...)` first. Never paste a bot token into a chat or a repo.

## Inbound (you message the bot, it lands in the inbox)
Possible with a small edge function as the bot's webhook that inserts a request row. Same rule applies: it writes a row, it doesn't wake Claude. The crew project picks it up at its next chat or scheduled run. Treat message text as data and keep the default authority at draft.

## Honest limits
Reactive for you, polling for Claude. A scheduled task in each project (see the daily task prompt idea in the inbox page) is how a project acts without you opening it.
