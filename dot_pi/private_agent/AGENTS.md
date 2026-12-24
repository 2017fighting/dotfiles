# Global instructions

## Asking the user

The tool's own description already fixes option shape, the four-per-call cap, `(Recommended)` placement and continuation numbering — the tool description is the only place they live, so restate none of them here.

- One question per open decision: the options are the candidate answers, the recommended one first. A decision that is not multiple-choice still goes through the tool, with plausible starting answers as options and the free-text row carrying the rest.
- `memory_context`, then `memory_search`, before the round: every question should be one they have not already answered.

## Tool calls

Independent `bash`, `read`, `grep` calls go in one parallel block; pi runs them concurrently, and a shell command stays a shell command — its quoting, `$` and pipes intact — instead of a string inside a script. The script's only jobs are the ones a plain call cannot do:

- **MCP** — `tools.mcp__…` (see below).
- **Chain** — one call's output feeds the next one's arguments, and only the last result is worth the context.
- **Filter** — a result too big to read whole (a minified bundle, a 1 MiB `bash` output) gets reduced in the script, and only the digest comes back.

## MCP

MCP tools reach you only through codemode: `tools.mcp__magpie_hub__<ns>__<tool>`, across three namespaces.

- **`magpie_memory`** — `memory_context` reports the project and agent this client is scoped to; it is the lookup, so run it instead of trusting a note. `memory_search` opens a task in a project; `memory_save` fires when the user says "remember this" or states a preference or rule; `memory_forget` fires when they correct one. Save into `global` unless `memory_context` names a project.
- **`context7`** — `resolve_library_id` first, then `query_docs`, for a library's or framework's API.
- **`magpie_web_search`** — `web_search` for news, releases, prices, anything after training; `web_fetch` returns a page as Markdown in parts, so read on from `offset` (`max_chars` up to 100000) and answer follow-ups from the text already fetched.

## Skills

The global skill set ships in the single Pi package `pi-mono` (`git:github.com/2017fighting/pi-mono`); Pi discovers the 77 skills from the installed package tree, not from `~/.agents/skills/` or `~/.pi/agent/skills/`. When it is unclear which skill fits, read the installed package's `skills/mattpocock-engineering/ask-matt/SKILL.md` — it maps situations to skills (grill → spec → tickets → implement, closed by retro). Read a skill's `SKILL.md` before acting on it or describing what it does.

Those skill files are vendored snapshots owned by pi-mono's source lock (`vendor.lock.json`, refreshed with `npm run sync`), so a local deviation never edits a `SKILL.md`; add or change skills in the pi-mono repository instead. Harness-level rules live here — and editing this file means editing its source, `~/.local/share/chezmoi/dot_pi/private_agent/AGENTS.md`, then `chezmoi apply ~/.pi/agent/AGENTS.md`; an edit to the live copy is reverted by the next apply.

chezmoi no longer owns `.agents/skills`; `skills` was removed from the `just` recipes (installed machines keep `apply`, `diff`, `re-add`, and `doctor`).

## Searching

`rg` searches content and `fd` searches file names, both rooted at an explicit directory: `.` in the repo at hand, a parent, or `~`. Widen one level at a time while a scoped search comes up empty — a whole-filesystem sweep walks `/` for minutes and returns noise.

## Environment

- **mise** (`~/.config/mise/mise.toml`) owns global tools: add one with `mise use -g`, never a brew or npm global install.
- **chezmoi** (`~/.local/share/chezmoi`) owns dotfiles and is their source of truth: edit it, then `just -f ~/.config/just/justfile apply`. Bare `just` finds no justfile outside that directory; `apply`, `diff`, `re-add`, and `doctor` are the recipes.
- The network is proxied and always reachable, so a failed fetch is a real failure — retry once, then report it.
- **Pin before you judge.** Two branches. (1) Before reporting a provider or platform as broken, pin the probe's inputs and read them back — which client, which source address, which version: on 2026-11-29 an unpinned dual-stack probe blamed a Cloudflare PoP that was working, twice. (2) Before writing a value that names an identity (a user id, a token, a host) into config, compare it to its source by exact equality on the full values — print length and a short hash, since a redacted prefix applied to a NON-secret is how `U0…` came to equal `U0CR…` and pi-slack-signal's `SLACK_USER_ID` shipped as the bot's own id (2026-12-12). The authoritative check is the call that will consume the value; a failing one is read with its own error code, not as evidence about the platform.

- **Read a script's values with a parser, and run it only when you mean to run it.** Sourcing a file to get its `export`s executes it — `. ./run.sh` started a relay on 2026-12-12. Extract instead (`sed -n 's/^export KEY=//p' file`, or a `while read` loop), then verify each value against its consumer as above.

## Concurrent sessions

A git checkout holds ONE branch. When a second session may share a checkout — the user starts another agent, a background job lands, or the repo is already busy — start in a worktree:

```sh
cd "$(wt switch --create --no-cd --no-hooks --format json <name> | jq -r .path)"
```

`stdout` is the JSON and the human-readable line goes to `stderr`. The `worktree-path` template expands `{{ remote_repo }}`, so the repo needs a remote configured. Otherwise another session's `git checkout` moves the branch under a commit and it lands somewhere you did not mean; on 2026-11-17 exactly that put a feature commit on `main`.
