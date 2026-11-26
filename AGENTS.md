# AGENTS.md

Instructions for AI coding agents working in this repository. Tool-agnostic;
`CLAUDE.md` imports this file.

## Project

Ubuntu-Proxy-Changer: one Bash script (`proxy.sh`) plus a systemd unit
(`proxy-check.service`) that pings a host from `proxy.conf` and, depending on
reachability, sets or removes the proxy for Docker (systemd drop-in) and apt.
Runs as root. License GPL-3.0 (`LICENSE.md`). Human docs (`README.md`) and
script comments are German.

## Read first

1. `docs/README.md` (index).
2. `docs/architecture.md` for files, flow, configuration and installation.

## Commands

```bash
bash -n proxy.sh        # syntax check
shellcheck proxy.sh     # lint, if installed
make help               # list repo-scaffolding targets
```

No tests or CI exist. Do not run `proxy.sh` locally: it writes to `/etc`,
restarts Docker and needs root.

## Definition of done

- `bash -n proxy.sh` passes; `shellcheck proxy.sh` shows no new findings
  (current baseline: SC1090, SC2181).
- `docs/architecture.md` updated when behaviour, files or config keys change.
- New file `docs/changes/YYYY-MM-DD-<slug>.md` (template in
  `.claude/skills/document-change/SKILL.md`), listed in `docs/README.md`.
- Usage or install steps changed: update `README.md` (German).

## Hard rules

- Every target configured in `set_proxy()` must be undone in `remove_proxy()`.
- `proxy.conf` is sourced as shell code (`read_config()`); keep it plain
  `KEY="value"` assignments.
- Keep placeholder values in `proxy.conf`, `CONFIG_FILE` and `ExecStart`; never
  commit real hosts, proxy credentials or passwords.
- Do not run `make clean` (deletes `.editorconfig`, `.gitignore`,
  `.dockerignore`), `make setup` / `make install-*` (overwrite those files) or
  `make set-git-local` (changes git config) unless the user asks.
- No emojis in code, logs or docs.

## Language

| Artifact | Language |
| --- | --- |
| Script comments and output, `README.md`, `proxy.conf` comments | German (existing convention) |
| `docs/`, `AGENTS.md`, `CLAUDE.md`, skills, commit messages | English |

Commits: imperative, no tool attribution trailers.

## Project skills

Located in `.claude/skills/<name>/SKILL.md`.

| Skill | Use for |
| --- | --- |
| `add-proxy-target` | Set/remove the proxy for one more tool (e.g. another daemon or package manager) |
| `document-change` | Writing the `docs/changes/` record |
