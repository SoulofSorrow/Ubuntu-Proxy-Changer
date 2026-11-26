---
name: add-proxy-target
description: Make proxy.sh set and remove the proxy for one more tool or service (besides Docker and apt). Use when the user wants the proxy switch to cover another program.
---

# Add a proxy target

Background: `docs/architecture.md`.

## Steps

1. In `set_proxy()` (`proxy.sh`): write the tool's proxy config using
   `$PROXY_HOST:$PROXY_PORT`. Prefer a dedicated drop-in file owned by this
   script (like `/etc/apt/apt.conf.d/99proxy`) over editing shared files.
2. In `remove_proxy()`: delete exactly that file (`rm -f`), plus any reload or
   restart the tool needs.
3. Comments and `echo` output in German, matching the script.
4. New config value needed: add it to `proxy.conf` with a placeholder and a
   German comment, never a real value.
5. Check: `bash -n proxy.sh` and `shellcheck proxy.sh` (no new findings
   beyond SC1090 and SC2181).
6. Update the "Effects on the host" table in `docs/architecture.md` and, if
   install steps change, `README.md`.
7. Then the `document-change` skill.

## Rules

- Do not run `proxy.sh` to test; it needs root and changes `/etc`.
- Every write in `set_proxy()` has a matching removal in `remove_proxy()`.
