# Configuration

Copy `.env.example` to `.env` and adjust before running.

## Active Variables

These are read by the running application:

| Variable | Default | Description |
|----------|---------|-------------|
| `PALAZZO_PORT` | `3100` | HTTP API listen port |
| `ALLOWED_ORIGINS` | *(empty)* | Comma-separated additional CORS origins. `localhost`/`127.0.0.1` (any port) are always allowed. |
| `ICECAST_MOUNT` | `/stream` | Icecast mount point |
| `ICECAST_PORT` | `8000` | Icecast streaming port (inside container) |
| `ICECAST_SOURCE_PASSWORD` | `palazzo-source` | Icecast source authentication (also used for relay and admin) |
| `STREAM_NAME` | `Palazzo` | Public stream name shown in listener clients |
| `STREAM_GENRE` | `Various` | Public stream genre metadata |
| `BITRATE` | `128` | MP3 output bitrate in kbps |
| `RTMP_URL` | *(disabled)* | Optional RTMP live input URL. When set, the stream mixes in this live source alongside songs and instants. |

## Reserved (Future)

These variables appear in `.env.example` but are **not yet used** by the codebase. They are reserved for planned multi-stream functionality:

| Variable | Intended Purpose |
|----------|-----------------|
| `DOCKER_SOCKET_PATH` | Docker socket path for managing per-stream containers |
| `STREAM_IMAGE` | Docker image name for stream containers |
| `STREAMS_WORKDIR` | Working directory for per-stream configurations |
| `TELNET_PORT_START` | Start of Telnet port range for per-stream Liquidsoap instances |
| `TELNET_PORT_END` | End of Telnet port range |
| `ICECAST_HOST` | External Icecast host (for multi-container setups) |
| `ICECAST_ADMIN_PASSWORD` | Icecast admin password (separate from source password) |
| `ICECAST_RELAY_PASSWORD` | Icecast relay password |

## CORS Behaviour

The CORS policy allows requests that match any of these conditions:

1. No `Origin` header (server-to-server, curl)
2. `Origin: null` (opaque origins)
3. Origin is in the `ALLOWED_ORIGINS` list
4. Origin matches `http(s)://localhost(:port)?` or `http(s)://127.0.0.1(:port)?`

All other origins are rejected. This ensures local web UIs work out of the box while blocking unauthorized external access.

## Icecast Configuration

Generated at container startup by `docker-entrypoint.sh`. Key settings:

| Setting | Value |
|---------|-------|
| Max listeners | 100 |
| Max sources | 2 |
| CORS | `Access-Control-Allow-Origin: *` |
| All passwords | `ICECAST_SOURCE_PASSWORD` |
| Queue size | 512 KB |
| Burst on connect | Enabled (64 KB) |

## Liquidsoap Configuration

Generated dynamically at startup in `/tmp/palazzo/stream.liq`. Key settings:

| Setting | Value |
|---------|-------|
| Telnet port | `14000` (bind `0.0.0.0`) |
| Log level | `3` (info) |
| Root access | Allowed (`init.allow_root = true`) |
| Request queues | `songs` (sequential), `instants` (interrupt) |
| Output | Icecast MP3 at configured bitrate |

## Docker Compose Variables

`compose.yml` passes these to the container:

- `ICECAST_PORT` — from `.env`, default `8000`
- `ICECAST_SOURCE_PASSWORD` — from `.env`, default `palazzo-source`

The Icecast port is bound to `127.0.0.1` on the host by default for security. To expose it publicly, remove the `127.0.0.1` prefix from the port mapping.
