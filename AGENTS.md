# AGENTS.md — Docker Socket Proxy

Secure Docker API proxy. Exposes a filtered Docker API on localhost:2375 instead of mounting the raw socket.

## What It Is
A `tecnativa/docker-socket-proxy` container that proxies the Docker socket (`/var/run/docker.sock`) with granular permission filtering. Prevents any client from doing more than explicitly allowed.

## Key Facts
- **Port**: 127.0.0.1:2375 (localhost only)
- **Compose**: `/home/chris/docker-socket-proxy/docker-compose.yml`
- **Restart**: `cd /home/chris/docker-socket-proxy && docker compose restart`
- **Health**: `curl -s http://127.0.0.1:2375/version`

## What Depends on It
- **CP7 Dashboard** (`app/api/status/route.ts`) — fetches container list via `http://127.0.0.1:2375/containers/json` for the Dashboard tab
- **CP7 Bridge** scripts — `docker_list`, `docker_logs`, `docker_restart` tools use `DOCKER_HOST=tcp://127.0.0.1:2375`
- **Bob** — Docker inspection via gateway tools

## What Breaks If It Dies
- Dashboard tab shows no containers
- Any `docker_list`/`docker_logs`/`docker_restart` calls fail
- No impact on running containers — they keep running

## Permissions (allowed)
`CONTAINERS`, `IMAGES`, `INFO`, `NETWORKS`, `SERVICES`, `TASKS`, `VERSION` (read) + `ALLOW_RESTARTS`, `ALLOW_STOP` (limited mutate)

## Permissions (denied)
`BUILD`, `COMMIT`, `CONFIGS`, `DISTRIBUTION`, `EXEC`, `GRPC`, `NODES`, `PLUGINS`, `POST`, `SECRETS`, `SWARM`, `SYSTEM`, `VOLUMES`

## Security
- Socket mounted read-only (`:ro`)
- Bound to `127.0.0.1` only (no external access)
- No `POST` permission — prevents arbitrary API calls
- No `EXEC` — prevents shell access to containers
- No `SYSTEM` — prevents prune/df/info beyond basic version
