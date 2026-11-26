@AGENTS.md

## Claude Code specifics

- Project skills live in `.claude/skills/`. Invoke the matching skill before
  starting a task it covers.
- `.claude/settings.json` allows `bash -n` and `shellcheck` on `proxy.sh` and
  denies executing it.
