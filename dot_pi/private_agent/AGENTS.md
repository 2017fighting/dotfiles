# Global instructions

## Asking the user

Ask through the `ask_user_question` tool, never as prose — this holds inside a skill too: when a skill prescribes its own question format, the tool wins and the skill's format is its fallback for harnesses without one. One question per open decision: the options are candidate answers, your recommended one first and suffixed `(Recommended)`; a question that is not multiple-choice still goes through the tool, with plausible starting answers as the options and the free-text row carrying the rest. Ask the whole round, then wait for the answers before the next one. Run `memory_search` first, so every question you ask is one they have not already answered.

The tool takes at most four questions per call. A larger round continues in consecutive calls — numbering running on (5, 6, 7…), one wait at the end — rather than being trimmed to fit or split into two rounds.

## MCP

MCP tools reach you only through codemode: `tools.mcp__magpie_hub__<ns>__<tool>`.

- **memory** — `memory_search` opens a task in a project; `memory_save` fires when the user says "remember this" or states a preference or rule; `memory_forget` fires when they correct one. Save into `global` scope: this client reports no project and no agent here.
- **documentation** — `context7` for a library's or framework's API, `resolve_library_id` first; `web_search` for news, releases, prices, anything after training.
- **pages** — `web_fetch` returns a page as Markdown in parts: read on from `offset` (`max_chars` up to 100000), and answer follow-ups from the text already fetched.

## Skills

`~/.agents/skills/` holds the mattpocock skill set. When it is unclear which one fits, read `~/.agents/skills/mattpocock-engineering/ask-matt/SKILL.md` — it maps situations to skills (grill → spec → tickets → implement, closed by retro). Read a skill's `SKILL.md` before acting on it or describing what it does. Those files are upstream externals that chezmoi hash-tracks, so a local deviation never edits a `SKILL.md` (the edit breaks every later `chezmoi apply`); harness-level rules live here and in the tool configs under `~/.config/rpiv-*/config.json`.

## Searching

`rg` searches content and `fd` searches file names, both rooted at an explicit directory: `.` in the repo at hand, a parent, or `~`. Widen one level at a time while a scoped search comes up empty — a whole-filesystem sweep walks `/` for minutes and returns noise.

## Environment

- **mise** (`~/.config/mise/mise.toml`) owns global tools: add one with `mise use -g`, never a brew or npm global install.
- **chezmoi** (`~/.local/share/chezmoi`) owns dotfiles and is their source of truth: edit it, then `chezmoi apply` (`just` wraps the usual commands).
- The network is proxied and always reachable, so a failed fetch is a real failure — retry once, then report it.
- **Confounded probes invent bugs.** Before reporting a provider or platform as broken, pin the measurement's inputs and read them back (which client, which source address, which version): on 2026-11-29 an unpinned dual-stack probe blamed a Cloudflare PoP that was working, twice. Pin first, then conclude.

## Concurrent sessions

A git checkout holds ONE branch. When a second session may share a checkout — the user starts another agent, a background job lands, or the repo is already busy — start in a worktree: `cd "$(wt switch --create --no-cd --no-hooks --format json <name> | jq -r .path)"` creates it and enters it (stdout is the JSON; the human-readable line is stderr). Otherwise another session's `git checkout` moves the branch under a commit and it lands somewhere you did not mean; on 2026-11-17 exactly that put a feature commit on `main`.
