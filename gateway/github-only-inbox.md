# GitHub-only inbox (no database)

If you don't want Supabase, the same inbox works as files in your private repo. Everything else in the pattern is unchanged.

## Layout
```
inbox/
  <crew>/
    open/    20261214T0912-<short-slug>.md     <- a request
    done/    20261214T0912-<short-slug>.md     <- request moved here with a reply appended
```

## Request file
```
---
to: {crew}
from: front-door
priority: normal
authority: draft
---
Title: <the ask, one line>

<detail, links, what done looks like>
```

## Rules
- Sender creates a file in `inbox/<crew>/open/` and commits to main.
- At chat start the crew project lists `inbox/<its name>/open/`, says what is waiting, and acts within `authority` (default draft: no sends, payments, invites, deletions).
- When done or blocked it appends a `## Reply` section (outcome: done, blocked or declined, plus the answer or the exact question) and moves the file to `done/`. One commit.
- Open request = a file in `open/`. History is git.

## Trade-offs
| | GitHub-only | Database |
|---|---|---|
| Setup | None beyond the repo | Table, connector in every project |
| Who can write | Any project with the repo and push access | Any project with the connector |
| Queries (stale, counts, per crew) | List files | SQL |
| Reactive pings | Possible with a GitHub Action that messages you, but slower to build | pg_cron, see [watcher.md](watcher.md) |
| Tasks and structure | Files only | Columns, joins, status rollups |
| Fits | Starting out, a friend, a handful of projects | Many projects, status dashboards |

Start with files. Move to a database when listing folders gets tedious.

## Caveats
Check that your Claude projects can push to the repo (the Claude GitHub app needs write access). If pushes are refused, the project posts the file text in chat instead, and you commit it.
