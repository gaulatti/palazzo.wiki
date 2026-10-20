# Configuration

Copy `.env.example` to `.env` and adjust before running.

## Active Variables

These are read by the running application:

| Variable | Default | Description |
|----------|---------|-------------|
| `PALAZZO_PORT` | `3100` | HTTP API listen port. Required: bootstrap throws when it is unset or zero. |
| `PROGRAM_ID` | *(required)* | Alcantara program owned by this Palazzo instance. Startup fails when it is empty. |
| `PALAZZO_INSTANCE_ID` | `palazzo` | Stable logical appliance ID attached to state and every event. Set explicitly in deployed environments. |
| `PALAZZO_BUILD_VERSION` | `development` | Bounded image revision exposed by `palazzo_build_info`; CI injects the Git commit SHA. Values outside `[A-Za-z0-9._-]{1,64}` are reported as `unknown`. |
| `LIFECYCLE_TRANSITION_TIMEOUT_MS` | `5000` | Bounded Start readiness and Stop idle wait. Must be a positive integer or startup fails. |
| `ALLOWED_ORIGINS` | *(empty)* | Comma-separated additional CORS origins. `localhost`/`127.0.0.1` (any port) are always allowed. |
| `ICECAST_MOUNT` | `/stream` | Icecast mount point, used by Liquidsoap output and the program audio return |
| `ICECAST_PORT` | `8000` | Icecast streaming port (inside container) |
| `ICECAST_SOURCE_PASSWORD` | `palazzo-source` | Icecast source authentication (also used for relay and admin) |
| `STREAM_NAME` | `Palazzo` | Public stream name shown in listener clients |
| `STREAM_GENRE` | `Various` | Public stream genre metadata |
| `BITRATE` | `128` | MP3 output bitrate in kbps. Must be an integer from 32 to 320 or startup fails. |
| `TELEMETRY_LEVEL_HZ` | `10` | Song, instant, and output level sampling rate, clamped to 1–10 Hz. Lower it for constrained appliances. |
| `RTMP_URL` | *(disabled)* | Optional RTMP live input URL. When set, the stream mixes in this live source alongside songs and instants. |
| `RADIO_FILLER_STORE_DIR` | `/var/lib/palazzo/fillers` | Durable root for prepared filler versions. Program IDs are hashed into subdirectory names. |
| `RADIO_FILLER_PLAYLIST_PATH` | `/run/palazzo/active-filler.m3u` | Watched playlist file Liquidsoap uses as the filler fallback source |
| `PLAYBACK_EVENT_SEQUENCE_PATH` | `/var/lib/palazzo/fillers/playback-event-sequence.json` | Durable telemetry sequence cursor. Startup fails closed when it cannot be read or reserved. |
| `PLAYOUT_COMMAND_JOURNAL_PATH` | `/var/lib/palazzo/fillers/playout-commands.json` | Durable song-intro idempotency journal. Startup fails closed when it exists but cannot be read. |
| `PREFLIGHT_LOOKAHEAD_SECONDS` | `900` | Ahead-of-air preflight window, clamped to 1–86,400 seconds |
| `PREFLIGHT_BATCH_SIZE` | `20` | Maximum assets per preflight request, clamped to 1–100 |
| `PREFLIGHT_CONCURRENCY` | `2` | Concurrent probes per preflight request, clamped to 1–8 |
| `PREFLIGHT_CACHE_ENTRIES` | `128` | Retained readiness records, clamped to 1–512 |
| `PREFLIGHT_TTL_SECONDS` | `300` | Readiness lifetime, clamped to 1–3,600 seconds |
| `PREFLIGHT_TIMEOUT_MS` | `10000` | Per-probe timeout, clamped to 100–30,000 ms |

Non-integer values for the `PREFLIGHT_*` bounds fall back to the documented
default; integer values are clamped to the stated range rather than rejected.
`BITRATE` and `LIFECYCLE_TRANSITION_TIMEOUT_MS` are validated instead: an
out-of-range value stops startup.

The three durable paths default inside the `palazzo-fillers` volume that Compose
and the deploy workflow mount at `/var/lib/palazzo/fillers`. Setting an explicit
path environment variable selects that path regardless of which volumes are
mounted; the mount is what provides durability, not the variable. The filler
playlist default lives under `/run/palazzo`, which is recreated at startup and
is not a durable store — Palazzo reconstructs it from the persisted active
selection.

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

Generated dynamically at startup in `/tmp/palazzo/stream.liq` and validated with
`liquidsoap --check` before the long-lived process starts. Key settings:

| Setting | Value |
|---------|-------|
| Telnet port | `14000` (bind `127.0.0.1`, container-internal only) |
| Log level | `3` (info) |
| Root access | Allowed (`init.allow_root = true`) |
| Request queues | `songs` (sequential), `intros` (gated to parent song), `instants` (interrupt) |
| Filler source | `program_filler` playlist watching `RADIO_FILLER_PLAYLIST_PATH`, used as fallback when the song queue is empty |
| Output | Icecast MP3 at configured bitrate |

## Docker Compose Variables

`compose.yml` passes these to the container:

- `PALAZZO_PORT` — internal API is `3100`; host override defaults to `3100`
- `PALAZZO_INSTANCE_ID` — defaults to `palazzo-local`
- `PROGRAM_ID` — defaults to `program-local`
- `LIFECYCLE_TRANSITION_TIMEOUT_MS` — defaults to `5000`
- `ICECAST_PORT` — from `.env`, default `8000`
- `ICECAST_SOURCE_PASSWORD` — from `.env`, default `palazzo-source`

Other variables in `.env` reach the container through `env_file: .env`. The
`palazzo-fillers` named volume is mounted at `/var/lib/palazzo/fillers`.

Both host mappings are loopback-only by default. Keep the API, SSE, metrics,
and Liquidsoap command interfaces private. Palazzo does not require an
application bearer token on these private interfaces; host and Docker-network
isolation are the access boundary. Expose Icecast through an approved reverse
proxy or listener-facing port when required.
