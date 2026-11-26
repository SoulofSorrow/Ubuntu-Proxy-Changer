# Architecture

## Files

| Path | Responsibility |
| --- | --- |
| `proxy.sh` | Script: `read_config()`, `set_proxy()`, `remove_proxy()`, `main()` |
| `proxy.conf` | Configuration, sourced as shell; placeholder values |
| `proxy-check.service` | systemd unit: `ExecStart=/pfad/zum/bash/proxy.sh` (placeholder), `User=root`, `Restart=always`, `RestartSec=10`, `WantedBy=default.target` |
| `Makefile` | Repo scaffolding only (`.editorconfig`, `.gitignore`, `.dockerignore`, pre-commit hook checking the git identity, `set-git-local`, `clean`); no build or test target |
| `README.md` | German usage and install guide |

## Flow (`proxy.sh`)

1. `main()` calls `read_config()`, which sources `CONFIG_FILE`
   (placeholder `/pfad/zur/proxy.conf`, must be edited).
2. `ping -c 1 "$PING_HOST"`.
3. Exit code 0: `set_proxy()`. Otherwise: `remove_proxy()`.
4. The script runs once and exits; the unit's `Restart=always` with
   `RestartSec=10` re-runs it every 10 seconds.

## Configuration (`proxy.conf`)

| Key | Use |
| --- | --- |
| `PING_HOST` | Host pinged to decide whether the proxy network is reachable |
| `PROXY_HOST` | Proxy host, used as `$PROXY_HOST:$PROXY_PORT` (include the scheme if the consumer needs it) |
| `PROXY_PORT` | Proxy port |

## Effects on the host

| Target | `set_proxy()` | `remove_proxy()` |
| --- | --- | --- |
| Shell variables | `export http_proxy`, `https_proxy`, `ftp_proxy` (script process only) | `unset` the same |
| Docker | Writes `/etc/systemd/system/docker.service.d/http-proxy.conf` with `HTTP_PROXY`, `HTTPS_PROXY`; `systemctl daemon-reload`; `systemctl restart docker` | Deletes that file; `daemon-reload`; `restart docker` |
| apt | Writes `/etc/apt/apt.conf.d/99proxy` (`Acquire::http::Proxy`) | Deletes `/etc/apt/apt.conf.d/99proxy` |

Notes:

- The exported variables only live in the script process; they do not reach
  user shells.
- Docker is restarted on every run, also when nothing changed.

## Installation

Follow `README.md`; adjust paths to the real file names: copy `proxy.sh` to
the target path, set `CONFIG_FILE` in it and `ExecStart` in
`proxy-check.service`, copy the unit to `/etc/systemd/system/`, then
`systemctl daemon-reload`, `enable` and `start` `proxy-check.service`.

## Invariants

- `set_proxy()` and `remove_proxy()` touch the same set of targets.
- Requires root, `ping`, `systemctl`, and Docker installed as a systemd
  service.
