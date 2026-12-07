---
name: handoff
description: Pack unfinished work so it can resume on another machine. Use when the user says hand off, move this work to another PC, or pack my work.
---

# Hand off unfinished work

Use this skill to move the current work to another machine. `handoff.py` is in the root of the diffofday-handoff repository.

## Steps

1. Write the summary to a file outside the repository. Use this shape:

```
# Hand-off summary
## Task
One sentence: what the user wants.
## Last 5 steps
What you did, newest last. State only facts that you checked.
## Next step
The one next action.
## Suggested skills
Skills that the next agent needs. Write "none" if there are none.
```

2. Do not put secrets in the summary. Do not copy a token, a password or a connection string.
3. Run `python path/to/handoff.py pack --out ../handoff-bundle --summary ../summary.md`.
4. Add `--include-conversation` only when the user asks for the conversation to move too. Say this to the user first: the bundle then holds the whole conversation, with every command output.
5. If pack refuses because it found a secret, stop. Show the file name to the user. Do not work around the check.
6. Tell the user where the bundle is. Tell the user to copy the folder to the other machine and run `python path/to/handoff.py restore <bundle>` inside a clone of the same repository.

## Without an agent

`pack --auto-summary` drafts the summary from Git. It is less precise than a summary you write.
