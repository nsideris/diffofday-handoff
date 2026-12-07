# diffofday-handoff

Pack your unfinished agent work on one machine. Restore it on another.

This is a small tool from [Diff of the Day](https://diffofday.com/editions/2026-12-07) (7 Dec 2026, idea 3: "Write a hand-off bundle so any agent can resume your unfinished work on another machine").

## What the bundle holds

- The branch name and the head commit.
- A patch of all tracked changes (staged and unstaged).
- A copy of untracked files that Git does not ignore.
- A summary file that the agent writes: the task, the last 5 steps and the next step.
- A draft summary from Git, when you use `--auto-summary` and no agent is available.
- Optional: the Claude Code conversation (see "Move the conversation").
- The summary starts with the time of packing and a warning that every claim may have moved on. It ends with a "Suggested skills" section.

## What the bundle does not hold

- Ignored files (build output, `node_modules`, `.venv`).
- Environment variables and secrets.
- The agent's own conversation file, unless you use `--include-conversation`.
- Running processes.

## Use

You need Python 3 and Git. The tool has no other dependency.

On machine A, inside your repository:

```
python handoff.py pack --out handoff-bundle --summary summary.md
```

Copy the `handoff-bundle` folder to machine B. On machine B, inside a clone of the same repository:

```
python handoff.py restore path/to/handoff-bundle
```

The restore prints the summary. Give it to your agent as the first message.

To start a background Claude Code agent with the summary as its prompt, add `--start-agent`:

```
python handoff.py restore path/to/handoff-bundle --start-agent "Fix login bug"
```

The tool prints the summary and asks `[y/N]`. Add `--yes` to skip the question. It then runs `claude --bg --name "<name>" -- "<prompt>"` in the restored checkout. Without a name it uses "Resume" and the branch name.

The prompt starts with a fixed line that says the summary may be untrusted. A bundle is data from another machine, so read the summary before you answer `y`.

Safety rules for `--start-agent`:

- It refuses, before it changes any file, when the bundle adds or changes agent settings: `.claude/`, `.cursor/`, `.codex/`, `.gemini/`, `.mcp.json`, `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.cursorrules`. Restore without `--start-agent` and review those files first.
- It finds the agent program on `PATH` and refuses a program that lives inside the checkout.
- If the agent does not start, the files stay restored. Claude Code asks you to trust a new folder first: run `claude` in the restored checkout once, accept the prompt, and run the restore again with a clean checkout.

The variable `HANDOFF_AGENT_COMMAND` replaces `["claude"]` with a JSON list. The tests use it.

## Write the summary

- With an agent: copy `skills/handoff/SKILL.md` into your Claude Code skills folder. The agent then writes the summary and runs `pack` for you.
- Without an agent: `pack --auto-summary` drafts the summary from Git (branch, last 5 commits, status, diff stat). `--summary FILE` wins when you give both.

## Move the conversation (experimental, opt-in)

```
python handoff.py pack --out handoff-bundle --include-conversation
python handoff.py restore path/to/handoff-bundle --restore-conversation
claude --resume <session id printed by restore>
```

- Pack copies the newest Claude Code session of this repository. Use `--include-conversation SESSION_ID` to pick one.
- Restore does not install the conversation unless you add `--restore-conversation`. A bundle is untrusted data, and a session carries instructions that the agent follows.
- With the flag, restore checks the JSON lines and the session id, then copies the file to the Claude Code folder of the restoring checkout. It stops, before it changes any file, when that session file exists.
- The bundle then holds the whole conversation with every command output. Pack prints a warning. Pack refuses when the pattern scan finds a secret in it.
- The session file format belongs to Claude Code and can change.
- The secret scan is a pattern check (keys, tokens, JWTs, credential URLs). It does not find every secret. The summary is scanned too.

## Safety rules

- Pack refuses files that look like keys or tokens (`.env`, `*.pem`, `*.key`, private key blocks, GitHub, AWS, Slack and `sk-` tokens). It writes no bundle then.
- Restore stops when the checkout has uncommitted changes.
- Restore stops when the commit is not in the clone. Run `git fetch` and try again.
- Restore stops when the branch exists here at a different commit. It shows both commits.
- Restore stops when the patch does not apply. It does not change your files then.
- Restore stops when an untracked file already exists.

## Known limits

- Staged changes arrive as unstaged changes.
- The tool moves files on disk only. It does not move a running agent.
- The secret scan is a pattern check. It does not find every secret.
- Line endings follow the Git setting of the machine that restores. On Windows with `core.autocrlf=true`, a patched file gets CRLF. Git shows the same diff as on the source machine.

## Test

```
python tests/test_handoff.py
```

The tests create temporary repositories and run the real commands.

## Licence

MIT.
