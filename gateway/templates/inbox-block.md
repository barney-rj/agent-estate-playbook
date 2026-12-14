# Inbox block (paste at the end of each crew project's master file)

```
INBOX. Database: {DB}. My address is '{crew}'.
Start of each chat: fetch open requests. select e.id,e.occurred_at,e.title,e.summary,e.metadata from events e where e.metadata->>'kind'='request' and e.metadata->>'to'='{crew}' and not exists (select 1 from events r where r.metadata->>'kind'='reply' and r.metadata->>'reply_to'=e.id::text) order by e.occurred_at;
Tell me what is waiting in one line, and do it if it is inside my remit and the request's metadata.authority (default draft: no sends, payments, invites, deletions).
When one is done or blocked, close it with one reply row: insert into events (thread_key,occurred_at,title,summary,source_ref,recorded_by,metadata) values ('inbox-{crew}',now(),'Re: <ask>','<answer, or the exact blocking question>','inbox:reply:<request id>','claude.project.{crew}','{"kind":"reply","to":"front-door","from":"{crew}","reply_to":"<request id>","outcome":"done|blocked|declined"}');
One statement per call.
```
