---
date: 2026-11-25
type: docs
scope: docs, agent tooling
files: [AGENTS.md, CLAUDE.md, .claude/settings.json, .claude/skills/add-proxy-target/SKILL.md, .claude/skills/document-change/SKILL.md, docs/README.md, docs/architecture.md, docs/changes/2026-11-25-ai-ready-docs.md, README.md]
breaking: false
---
# Agent-ready documentation and project skills

## Context

- The repository had no `docs/` folder and no instructions for AI coding
  agents. Knowledge lived in the German `README.md` and `proxy.sh`.
- Goal: an agent knows what the script changes on the host and which checks
  are safe to run.

## Change

- `docs/README.md`: index of docs and change records, maintenance rules.
- `docs/architecture.md`: files, script flow, `proxy.conf` keys, effects on
  the host, installation, invariants.
- `AGENTS.md`: agent instructions (read order, commands, definition of done,
  hard rules, language table, skill list).
- `CLAUDE.md`: imports `AGENTS.md`, Claude Code notes.
- `.claude/settings.json`: allows `bash -n proxy.sh`, `shellcheck proxy.sh`,
  `make help|check-git|info`; asks before `make clean|setup|all|install-*|
  set-git-local` and `git push`; denies reading `.env` and running
  `./proxy.sh` or `sudo`.
- `.claude/skills/`: `add-proxy-target`, `document-change`.
- `README.md`: German "Dokumentation" section linking `docs/` and `AGENTS.md`.

## Decisions

- One topic doc only: the repository is a single script; configuration and
  installation fit into `docs/architecture.md`.
- No `release` or deploy skill: no release or deploy process exists.
- `.dockerignore` not changed: the repository builds no Docker image.

## Usage / Verification

```bash
python3 -m json.tool .claude/settings.json
bash -n proxy.sh
shellcheck proxy.sh
```

`shellcheck` baseline: SC1090 (non-constant source), SC2181 (`$?` check).

## Follow-ups

- Missing standard files: `CHANGELOG.md`, `CONTRIBUTING.md`,
  `.pre-commit-config.yaml`, `README.de.md` (`README.md` is German; an
  English `README.md` is missing).
- `Makefile` has no build, test or tag targets.
- `README.md` references `proxy-check.sh` and `proxy-check.conf`, but the
  files are `proxy.sh` and `proxy.conf`; clone URL points to GitHub.
- `proxy.sh` has no `set -euo pipefail` and does not check that
  `CONFIG_FILE` exists; Docker is restarted on every run.
