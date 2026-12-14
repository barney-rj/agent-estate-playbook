# Crew inbox

Projects can't see each other. Give them one table they can all read and write, and use it as an inbox. Append-only: no updates, no deletes.

## Table (minimum)
```sql
create table events (
  id          bigint generated always as identity primary key,
  occurred_at timestamptz not null default now(),
  thread_key  text not null,          -- 'inbox-<crew>'
  title       text not null,          -- the ask, one line
  summary     text,                   -- detail, links, what done looks like
  source_ref  text unique,            -- 'inbox:<to>:<timestamp>' or 'inbox:reply:<request id>'
  recorded_by text,                   -- 'claude.project.<name>'
  metadata    jsonb not null default '{}'
);
```
Use any database all your projects can reach through a connector. I used Supabase. A spreadsheet or Notion database also works if you rewrite the queries.

## Addresses
Each crew project has a short lowercase address (`pepper`, `cgca`...). The front door is `front-door`. Routing is by `metadata.to`.

## Request (any project writes)
`metadata = {"kind":"request","to":"<crew>","from":"<sender>","priority":"normal|urgent","authority":"read|draft|write"}`. Default authority is `draft`.

## Reply (the crew project writes when done or blocked)
Same table. `metadata = {"kind":"reply","to":"<sender>","from":"<crew>","reply_to":"<request id>","outcome":"done|blocked|declined"}`. Summary holds the answer, or the exact question if blocked.

## Open request = a request with no reply
```sql
select e.id, e.occurred_at, e.title, e.summary, e.metadata
from events e
where e.metadata->>'kind'='request' and e.metadata->>'to'='{CREW}'
  and not exists (select 1 from events r
    where r.metadata->>'kind'='reply' and r.metadata->>'reply_to'=e.id::text)
order by e.occurred_at;
```

## Paste into each crew project
See [templates/inbox-block.md](templates/inbox-block.md).

## Check it works
In each crew project, run the fetch query once. If the connector is missing, add it in that project's settings. Scheduled tasks may run without connectors, so the inbox may only work at chat start.
