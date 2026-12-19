# Prompt the User for a Done-Check Decision

At the start of work in a project, check for `.rook-loop/decision`.

If `.rook-loop` is missing, or it holds no decision about `./verify`, you MUST ask the human
before you install anything:

> This project has no done-check decision. Do you want me to set up the Pi stop hook and a
> ./verify script here?

Record the answer at once. When the human answers, your next tool call writes
`.rook-loop/decision`, before you reply or start other work. Do not keep the answer only in the
conversation: a later session cannot see it, so it would ask again.

Write their answer to `.rook-loop/decision`, one line:

- `on` — the human wants the hook and the done check here.
- `off` — the human does not want them here.

If the answer is on:

1. Copy `~/.agents/skills/rook-loop/hooks/pi-stop.ts` to `.pi/extensions/`.
2. Agree with the human what "done" means as a command, write it as `./verify`, and ask them
   to approve that exact file.
3. Write `on` to `.rook-loop/decision`.

If the answer is off, write `off`. Do not install the hook.

Read the decision at the start of later sessions. Ask again only if the file is missing, or if
the human asks to change it.

A hook runs outside the human's prompts, so they must read it before it runs.
