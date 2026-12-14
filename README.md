# Agent estate playbook

How to refactor a hand-built AI agent setup when the platform ships the thing you built. Written the day I did it, on Claude Projects with its coordinator, but the method is platform-agnostic.

Template, not memoir. Copy the prompts, swap the placeholders in `{braces}`.

## Three rules

1. **Build the governance, rent the plumbing.** Plumbing moves work and state around without you carrying it: launching workers, getting reports back, status boards, notifications, messaging between threads, schedules, context management. The platform will out-ship you on all of it. Governance is what you decide, who decides it and what shape the work comes back in. Nobody ships that for you. See [governance-vs-plumbing.md](governance-vs-plumbing.md).
2. **A project is who, a skill is how.** A skill earns its place if more than one project uses it, or it is a method. A character who lives in one place goes into that project's instructions. See [skill-test.md](skill-test.md).
3. **Freeze, don't delete.** Freeze the old message bus or shared table rather than dropping it. Archive every skill as it stands before switching anything off. Switch off rather than delete. Fold each old project into its successor before you archive it.

## The sequence

| Step | What | Prompt |
|---|---|---|
| 1 | Map what you've got: projects, skills, scheduled tasks, shared tables, repos | [prompts/survey.md](prompts/survey.md) in any project you're unsure about |
| 2 | Lay your setup against the native feature, capability by capability | [governance-vs-plumbing.md](governance-vs-plumbing.md) |
| 3 | Decide the shape: a front door, a small crew of projects, stand-alones | [prompts/front-door-instructions.md](prompts/front-door-instructions.md) |
| 4 | Freeze the old bus and stop anything writing to it | [prompts/stop-writes.md](prompts/stop-writes.md) |
| 5 | Archive every skill to a repo, then run the skill test | [skill-test.md](skill-test.md) |
| 6 | Fold out every project you're retiring | [prompts/fold-out.md](prompts/fold-out.md) |
| 7 | Fold in, once per receiving project | [prompts/fold-in.md](prompts/fold-in.md) |
| 8 | Archive the old projects, then switch off the skills whose home now has them | [runsheet-template.md](runsheet-template.md) |
| 9 | Wire the crew together: master instructions in a repo, a shared inbox, a front door | [gateway/](gateway/README.md) |

Order matters. All fold-outs first, then fold-ins, then archive. Skills whose character moves into a project get switched off only after that project has absorbed it.

## What I'd tell myself before starting

- The shared shape you built (one managing conversation that never does the work, workers on one task each, shared files, standing instructions) is probably what the platform now does. Don't defend it. Keep only what it doesn't do.
- Every handover you carry by hand is plumbing. Stop being the courier.
- A fold-out written by the old project, in its own words, keeps far more than you'd remember to copy across.
- Put agent text (prompts, instructions, archived skills) in one private repo. Put human documents where humans read them. Keep a single record of actions.
- Anything you need to tell another project, write as a copy-paste prompt and keep it in the repo.

## Contents

- [governance-vs-plumbing.md](governance-vs-plumbing.md): 21-capability checklist
- [skill-test.md](skill-test.md): the test and an audit table
- [runsheet-template.md](runsheet-template.md): tick list for the fold
- [gateway/](gateway/): the gateway pattern (master instructions, crew inbox, front door)
- [prompts/](prompts/): survey, fold-out, fold-in, stop-writes, front-door instructions
