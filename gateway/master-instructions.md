# Master instructions

Each project's full instructions live in your private repo as `instructions/<slug>.md`. The project's own Instructions box holds a stub plus a short fallback.

## Stub (top of the project's Instructions box)
```
MASTER INSTRUCTIONS. At the start of each chat, read instructions/{SLUG}.md in {OWNER}/{REPO} (main) and follow it. If you cannot read it, say so in one line and carry on with the text below.

FALLBACK: {three or four lines: who you are, what you own, your top rule}
```

## Switch-over, per project
1. In the project, ask it to post its current Instructions word for word. Save that as `instructions/{SLUG}.md` and merge to main.
2. Add the repo to the project (Project settings, then repositories).
3. Replace the Instructions box with the stub and fallback.
4. Start a new chat. It should say it read the master file.
5. From then on, edit the file in the repo, not the box.

## Track it
Keep a small table in the repo so you know where each project stands.

| Project | Slug | Master file on main | Repo added | Stub live | State |
|---|---|---|---|---|---|
| {name} | {slug} | no | no | no | waiting for current text |
