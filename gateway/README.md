# The gateway pattern

A front door, a small crew of projects, one place for each project's rules, and one shared inbox. You talk to the front door. It routes. Each crew project does one job and reads its own rules from a repo.

```
                     YOU (phone or desktop)
                            |
                     FRONT DOOR project
              (routes, never does the crew's work)
                  |         |          |
            writes requests to the LEDGER (shared table)
                  |         |          |
            +-----+   +-----+    +-----+
            | Crew A  | Crew B   | Crew C |   <- each reads its inbox at chat start,
            +---------+----------+--------+      replies with one row when done
                  ^         ^          ^
                  |         |          |
        MASTER INSTRUCTIONS: one file per project in a private repo
        (each project's Instructions box holds only a stub that reads it)
```

## The three parts

| Part | What it is | Why |
|---|---|---|
| Master instructions | One markdown file per project in a private repo. The project's Instructions box holds a short stub that says "read this file". | Edit rules in one place, with history. Rules survive a project being rebuilt. See [master-instructions.md](master-instructions.md). |
| Crew inbox | Requests and replies are rows in a shared table (the ledger). Append-only. | Projects can't see each other. A shared table they can all read and write is the cheapest message bus. See [crew-inbox.md](crew-inbox.md). |
| Front door | One project that triages and routes and hands you copy-paste prompts. | You open one place, it tells you which project to open next. See [../prompts/front-door-instructions.md](../prompts/front-door-instructions.md). |

| Self-onboarding | One prompt per project that writes its own master file and returns its stub. | No retyping, no lost rules. See [self-onboarding.md](self-onboarding.md). |
| Watcher | A database job that pings your phone when a request goes unanswered or a reply lands. | Reactive for you. See [watcher.md](watcher.md). |
| No database? | Same inbox as files in the repo. | See [github-only-inbox.md](github-only-inbox.md). |

## Order of build

1. Private repo for agent text. Add it as a repository in each project.
2. Front door instructions (template in `prompts/`).
3. Master file and stub for one project. Prove it. Then the rest, one at a time.
4. Ledger table, then the inbox block in each crew project.
5. Test: ask the front door to send one request, open the crew project, check it sees it and replies.

## Hard-won caveats

- Only chats started after the repo is added to a project can read it. Start a new chat to test.
- A project's chat can't read a repo it hasn't been given. Keep a short fallback under the stub.
- Never switch a project over from a starter draft. Save its real current instructions to the repo first, then switch. Otherwise real rules get replaced by guesses.
- Default authority for anything arriving by inbox is draft only: no sends, payments, invites or deletions. Those go back to a human.
- Keep personal data out of the repo. Names and roles at most.
