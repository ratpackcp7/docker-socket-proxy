<!-- agents-md: v1 -->
# AGENTS.md — Docker Socket Proxy

Filtered Docker API proxy (`tecnativa/docker-socket-proxy`): exposes a permission-limited Docker API on localhost:2375 so clients never mount the raw socket.

Done means: `curl -s http://127.0.0.1:2375/version` answers, and the Dashboard tab lists containers again.

## Docs
- Before permission changes, read `docker-compose.yml` (the env block is the full permission set — allowlist only, everything else denied by default).

## Related Projects

| Project | Path | Via | Contract (read first) | You may |
|---------|------|-----|-----------------------|---------|
| _(none)_ | — | — | — | — |

## Key Facts
- **Run**: `docker compose up -d` in this repo; restart with `docker compose restart`; bound to `127.0.0.1:2375` only
- **Socket**: `/var/run/docker.sock` mounted read-only (`:ro`)
- **Dependents**: CP7 Dashboard container list (Dashboard tab), CP7 Bridge `docker_list`/`docker_logs`/`docker_restart` tools (`DOCKER_HOST=tcp://127.0.0.1:2375`), Bob's Docker inspection via gateway tools
- **Blast radius**: if the proxy dies, running containers keep running; only listings, logs and restarts through it fail

## Key Files
- `docker-compose.yml` — single-service compose; the env block is the permission set

## Permissions
- **Allowed**: `CONTAINERS`, `IMAGES`, `INFO`, `NETWORKS`, `SERVICES`, `TASKS`, `VERSION` (read) + `ALLOW_RESTARTS`, `ALLOW_STOP` (limited mutate)
- **Denied**: `BUILD`, `COMMIT`, `CONFIGS`, `DISTRIBUTION`, `EXEC`, `GRPC`, `NODES`, `PLUGINS`, `POST`, `SECRETS`, `SWARM`, `SYSTEM`, `VOLUMES`

## Rules
- Grant the narrowest permission that unblocks the caller; never enable broad `POST=1` (a targeted `ALLOW_*` covers restarts and stops).
- Keep `EXEC` and `SYSTEM` denied: no shell into containers, no prune/df beyond basic version.
- Keep the bind on localhost: no external access to the proxy port.

## Gotchas
- No `docs/` in this repo: the compose env block is the documentation for permissions.
- Restarting the proxy does not touch running containers.

## Go live
`cd /home/chris/docker-socket-proxy && docker compose up -d`; verify with `curl -s http://127.0.0.1:2375/version`.
