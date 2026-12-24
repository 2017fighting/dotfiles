# Domain Glossary

Terms for the architecture of this dotfiles repo. Keep entries short; each names a
module or concept that architecture reviews should use instead of describing files.

## environment intake (`env.d`)

Every `*.zsh` under `~/.config/zsh/env.d/` is sourced by `~/.zshenv` in **every**
shell — interactive, non-interactive, and the login shells that launchd/systemd
spawn for the `run_onchange` service units (which rely on zshenv supplying their
tool environment). Plain snippets (e.g. `rclone.zsh`) and chezmoi-decrypted files
(e.g. `cloudflare.zsh`, from `encrypted_private_cloudflare.zsh.age`) are
equivalent citizens: drop a file in, every shell inherits it. New tool environment
belongs here, never as a decrypt-edit-encrypt cycle on a shared blob.

## manifest sync (`just dump`)

Machine → source sync for the declarative package manifests: Brewfile
(`brew bundle dump --force` + re-add) and `mise.toml` (explicit-path re-add —
bare `chezmoi re-add` would sweep unrelated churn). `Packages.pacman`/`.aur`
are source-curated manifests with comments — never dumped. Boundary: package
manifests only; drifting content files (settings.json, known_hosts) are
`chezmoi diff` discipline, not manifest sync.

## doctor (`just doctor`)

The repo's executable check surface — the closest thing this repo has to a
test suite. Three sections: SSH chain (agent, loaded key, GitHub auth),
externals (derived from `.chezmoiexternals/` — new externals are checked
automatically; git-repos need `.git`, `type: file` entries need the file),
and environment intake (every env.d source entry present on target + a
`zsh -lc` sentinel proving the glob loop runs in the login-shell shape).

## pinned-tool installer

A third-party tool pinned to an exact ref in `.chezmoidata.yaml` (`clonePath`,
`version`, `ref`), cloned and registered by its `run_onchange_after_7X`
installer script — **the script owns the clone**; there is no `.chezmoiexternals`
entry (externals are for HEAD-tracking clones; a tag-pinned external's refresh
aborts apply on detached HEAD). Upgrades bump the version. Self-healing: a
missing clone re-triggers the installer on the next apply (failing scripts
are never hash-recorded, and a `clone-present` target-stat hash line catches
post-install deletion). Error philosophy: loud clone, tolerant tail
(registration steps warn and continue). See
`docs/superpowers/specs/2026-08-21-pinned-tool-installer-design.md`.

## ssh keyset (exemplar of a deep module)

`ssh.keyItemIds` / `ssh.agent.version` in `.chezmoidata.yaml` is one data entry
with several consumers, each an adapter of its own: `bw-ssh-add` renders the item
ids into the load list, `run_onchange_after_81-ssh-agent.sh.tmpl` reads the version
to decide when to re-enable the unit, and `just doctor`'s ssh-agent section asserts
the result. The pattern other modules in this repo should copy: one interface,
every consumer behind it.

## clipboard backend (`wl-copy`)

The program that owns the OS clipboard on behalf of a TUI app. Under WSLg this is
`wl-copy` (from `wl-clipboard`). Apps that find no backend fall back to a bare
OSC 52, which tmux swallows — so the backend's presence is what makes copying
work, and its absence is a *silent* failure. Asserted by `just doctor`.
_Avoid_: clipboard tool, clipboard command (names the binary, not the role)

## bare OSC 52

An application writing `\e]52;c;<base64>\a` straight to its stdout to set the
terminal clipboard itself. Under tmux's default `set-clipboard external` this is
swallowed: tmux handles OSC 52 itself and never forwards the application's
sequence. Emitting it therefore *looks* like success while nothing is copied.
_Avoid_: OSC 52 (alone — ambiguous between the app's sequence and tmux's own)

## DCS passthrough wrapper

`\ePtmux;\e\e]52;...\a\e\\` — the DCS envelope that carries a bare OSC 52
*through* tmux, bypassing tmux's OSC 52 handling. The one form that works under
`set-clipboard external`, and also the one that survives ssh/nested tmux. Not
required for tmux's own copy-mode `y`, which tmux emits correctly by itself.
_Avoid_: passthrough (unqualified — could mean the `allow-passthrough` option)

## package-owned skills (`pi-mono`)

The global skill set now ships inside the single Pi package
`github.com/2017fighting/pi-mono`; Pi discovers it from the installed package
tree rather than from `~/.agents/skills/` or `~/.pi/agent/skills/`. chezmoi no
longer owns, deploys, or refreshes skills — edits belong in pi-mono's `skills/`,
with `npm run sync` for upstream updates.
_Avoid_: managed skill set, wrapper external, installed skills

## tool guidance (`~/.config/rpiv-*/config.json`)

A pi extension's own prompt text, configured per package and deployed by this repo
(`dot_config/rpiv-ask-user-question/config.json`). It is where instruction that a
third-party `SKILL.md` would otherwise drown out belongs — `ask_user_question`'s
guidelines carry "a grilling round larger than 4 questions continues in consecutive
calls", which is what keeps the tool and the skill from contradicting each other. The
file is silent when wrong: a malformed value drops to the built-in default, so
`just doctor` re-asserts the rule. Never edit a vendored `SKILL.md` in the pi-mono
package; skill changes go through that repository and its source lock.
_Avoid_: skill patch (implies editing upstream content), plugin config (nothing to do
with the paseo plugin system)
