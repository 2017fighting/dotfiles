# chezmoi owns the global agent skill set

> **Status: Superseded (2026-12-24)** — global skills moved to the unified Pi
> package `github.com/2017fighting/pi-mono`. `.chezmoiexternals/skills.yaml`,
> `.chezmoiscripts/run_onchange_after_73-browser-skill.sh`, the `just skills`
> recipe, and the doctor skill checks were removed. See ADR 0001 in pi-mono.

Global skills used to be installed per machine by hand (`skills add -g`), documented
as a boundary chezmoi must not cross. They are now chezmoi-owned: one `archive`
external per upstream source in `.chezmoiexternals/skills.yaml`, each landing in its
own wrapper directory under `~/.agents/skills/`, plus `run_onchange_after_73-browser-skill.sh`
for the one skill whose content lives inside a binary (bsk). `~/.agents/.skill-lock.json`
and the `npm:skills` CLI are gone: the lockfile tracked installs that no longer exist,
and `skills update -g` would rewrite the managed directory. pi's recursive skill
discovery is what makes the wrapper layout work, so nothing is symlinked and no
source file lives outside this repo's control.

## Considered Options

- **Vendored copies** (`dot_agents/skills/<name>/`, sync via `chezmoi re-add`) —
  rejected: 3.1MB of third-party markdown in git history, and updates needed the CLI.
- **`.chezmoiexternals` with `type: git-repo`** — impossible: that type ignores
  `include`/`stripComponents` and clones the whole repo, `.git` included.
- **Symlinks into a clone** — worked, but the user asked for real files over links.
- **`run_onchange` + `skills add`** — rejected: apply depends on GitHub, upstream
  renames lose a skill silently, and the CLI has no version pinning.

## Consequences

- Flat `~/.agents/skills/<name>` is gone; paths carry provenance instead
  (`~/.agents/skills/mattpocock-engineering/tdd`). Anything that expects the CLI's
  layout (the CLI itself, other agents' installers) no longer sees these skills.
- `exclude` cannot be used in any external entry: it silently disables `include`.
- Upstream is followed by branch; a bad upstream commit lands on the next
  `just skills`. Pin a tag/SHA URL if that ever bites.
- Adding a skill means editing this repo, not running a CLI. `just doctor` derives
  its expectations from the externals file, so it fails loudly on a stray or missing
  wrapper directory.
- **A local deviation never edits a `SKILL.md`.** chezmoi records an entry-state hash for
  every external file it writes, so patching one after apply makes every later
  `chezmoi apply` stop at "has changed since chezmoi last wrote it?" (non-interactively:
  an error). Instruction that has to beat a skill's own wording therefore lands where no
  external owns the file: the global `AGENTS.md`, and the tool's own prompt through
  `~/.config/rpiv-*/config.json` — `dot_config/rpiv-ask-user-question/config.json`
  replaces the `ask_user_question` guidelines so a round larger than the tool's
  4-question cap stays legal, and `just doctor` asserts it still parses and carries it.
- **Paseo is the other writer into `~/.agents/skills/`.** `@getpaseo/server` runs
  `orchestrationSkills.autoUpdate()` on every daemon start, copying its six bundled
  `paseo*` skills (each with a `.paseo-managed-files.json` manifest) into `~/.agents/skills/`,
  `~/.claude/skills/`, `~/.gemini/config/skills/` and `~/.codex/skills/`. Deleting them is
  not enough — they return on the next start. The selection is switched off in
  `private_dot_paseo/private_config.json` (`agents.skills.selection` = empty custom list),
  which is the persistent path the CLI and the daemon both read; `just doctor` asserts
  it, because a daemon-side settings change that drops the key would silently turn the
  sync back on. That config file has two writers (chezmoi `apply`, the daemon's own
  `config set` / app settings), so after changing anything in Paseo's settings,
  `chezmoi re-add ~/.paseo/config.json` or the next apply stops on that file.
