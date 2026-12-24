# Global instructions

## Asking the user

- One question per open decision: the options are the candidate answers, the recommended one first. A decision that is not multiple-choice still goes through the tool, with plausible starting answers as options and the free-text row carrying the rest.
- `memory_context`, then `memory_search`, before the round: every question should be one they have not already answered.

## Tool calls

A shell command stays a shell command — its quoting, `$` and pipes intact — instead of a string inside a script. The script's only jobs are the ones a plain call cannot do:

- **MCP** — `tools.mcp__…` (see below).
- **Chain** — one call's output feeds the next one's arguments, and only the last result is worth the context.
- **Filter** — a result too big to read whole (a minified bundle, a 1 MiB `bash` output) gets reduced in the script, and only the digest comes back.

## MCP

- **`magpie_memory`** — `memory_context` reports the project and agent this client is scoped to; it is the lookup, so run it instead of trusting a note. `memory_search` opens a task in a project; `memory_save` fires when the user says "remember this" or states a preference or rule; `memory_forget` fires when they correct one. Save into `global` unless `memory_context` names a project.
- **`context7`** — for a library's or framework's API. **`magpie_web_search`** — for news, releases, prices, anything after training.

## Skills

To add or change a skill, edit the clone at `~/clone/pi-mono` (not the installed tree under `~/.pi/agent/git/`, which `pi update` overwrites), push to origin, then `pi update --extensions`. Vendored files are owned by `vendor.lock.json` (`npm run sync`); a local deviation never edits a `SKILL.md`. When it is unclear which skill fits, read `skills/mattpocock-engineering/ask-matt/SKILL.md` in that clone — it maps situations to skills (grill → spec → tickets → implement, closed by retro). Read a skill's `SKILL.md` before acting on it or describing what it does.

## Searching

Root searches (content `rg`, names `fd`) at an explicit directory: `.` in the repo at hand, a parent, or `~`. Widen one level at a time while a scoped search comes up empty — a whole-filesystem sweep walks `/` for minutes and returns noise.

## Environment

- **mise** (`~/.config/mise/mise.toml`) owns global tools: add one with `mise use -g`, never a brew or npm global install.
- **chezmoi** (`~/.local/share/chezmoi`) owns dotfiles, this file included: edit the source, then `just -f ~/.config/just/justfile apply`.
- The network is proxied and always reachable, so a failed fetch is a real failure — retry once, then report it.
- **Pin the probe's inputs before calling a platform broken.** Re-read which client, which source address, which version — an unpinned probe blames working infrastructure.
- **Match identity values on the full value.** Before a user id, token, or host goes into config, compare it to its source by exact equality — print length and a short hash rather than trusting a prefix. The authoritative check is the call that will consume the value; a failing one is read with its own error code, not as evidence about the platform.
- **Read a script's values with a parser; run it only when you mean to.** Sourcing a file to get its `export`s executes it — extract instead (`sed -n 's/^export KEY=//p' file`, or a `while read` loop), then verify each value against its consumer as above.

## Concurrent sessions

A git checkout holds ONE branch. When a second session may share a checkout — the user starts another agent, a background job lands, or the repo is already busy — start in a worktree:

```sh
cd "$(wt switch --create --no-cd --no-hooks --format json <name> | jq -r .path)"
```

`stdout` is the JSON and the human-readable line goes to `stderr`. The `worktree-path` template expands `{{ remote_repo }}`, so the repo needs a remote configured. Otherwise another session's `git checkout` moves the branch under a commit and it lands somewhere you did not mean.
