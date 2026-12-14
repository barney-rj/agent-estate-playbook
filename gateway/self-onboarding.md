# Self-onboarding: let each project write its own master file

Don't copy a project's instructions out by hand. Paste one prompt into the project as a new chat. It saves its own current instructions to the repo, checks it can reach the database, reads its inbox and hands you back the stub to paste in. You never retype the rules.

## Prerequisite
Add the private repo to the project first (Project settings, then repositories). Only chats started after that can read or write it.

## Prompt (paste once per project, as a new chat)
```
ONBOARD TO {FRONT DOOR}. You are {slug}. Do all of this in one go.
1. Repo: open {OWNER}/{REPO} (main). Read instructions/README.md, one worked example from instructions/, and the inbox template.
2. Database: run a one-line count query on {DB}. Report ok or the error.
3. Master: write this project's current Instructions verbatim to instructions/{slug}.md. Append the inbox block for {slug} (crew only), unless it is already there. Commit to main as "master instructions: {slug}". Touch no other file. If you can't commit, post the full file here instead.
4. Inbox: run the fetch query for {slug} and say what is waiting.
5. Report in 5 lines: repo, database, file (link), inbox, failures.
6. Last, give me my new Instructions in one code block: the MASTER INSTRUCTIONS stub line for {slug}, then a fallback of no more than 10 lines from my current text.
Never write to any frozen bus.
```

## Then you
1. Paste the stub and fallback into the project's Instructions box.
2. Start another new chat and check it says it read the master file.
3. The project can also send its front door a request row ("onboarded, update the tracker"), which the front door picks up on its next chat.

## Why this order
Verbatim first means no rules are lost. The stub comes last so nothing is switched over until the file is on main.
