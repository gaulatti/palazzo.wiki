# Architecture

## System Overview

Palazzo runs three co-located processes inside a single Docker container:

```mermaid
graph TB
    subgraph Container["Docker Container"]
        subgraph Entrypoint["docker-entrypoint.sh"]
            Icecast["Icecast2<br/>:8000"]
        end
        NestJS["NestJS (Palazzo)<br/>Fastify :3100"]
        subgraph Liquid["Liquidsoap Engine"]
            Songs["songs queue<br/>(main playlist)"]
            Intros["intros queue<br/>(recorded song intros)"]
            Instants["instants queue<br/>(jingles/SFX)"]
            Filler["program_filler playlist<br/>(local prepared filler)"]
        end
    end

    NestJS -->|"Persistent Telnet :14000"| Liquid
    Liquid -->|"MP3"| Icecast
    Icecast -->|"HTTP stream"| Listeners["Listeners<br/>(browsers, apps)"]
    NestJS -->|"REST API"| Clients["Clients<br/>(web UI, automation)"]
    NestJS -->|"loopback GET ICECAST_MOUNT"| Icecast
```

## Data Flow

```mermaid
sequenceDiagram
    participant Client
    participant NestJS
    participant Liquidsoap
    participant Icecast2
    participant Listener

    Client->>NestJS: POST /song {"url": "https://...mp3"}
    NestJS->>Liquidsoap: Telnet: songs.flush_and_skip
    NestJS->>Liquidsoap: Telnet: songs.push <annotated uri>
    Liquidsoap->>Liquidsoap: Fetch & decode audio URL
    Liquidsoap->>Liquidsoap: Mix sources (songs + intros + instants + filler + RTMP)
    Liquidsoap->>Icecast2: MP3 stream
    Icecast2->>Listener: HTTP MP3 stream
```

The same flow applies to instants via `POST /instant`, using the `instants` queue instead.

## Component Details

### NestJS Application (`src/`)

| File | Role |
|------|------|
| `main.ts` | Bootstraps Fastify server with dynamic CORS, listens on `0.0.0.0` |
| `app.module.ts` | Root module — imports `ConfigModule` and `StreamModule` |
| `stream/stream.module.ts` | Feature module registering the controller, services, and HTTP metrics interceptor |
| `stream/stream.controller.ts` | REST endpoints for status, songs, instants, mixer, audio proxy, program-scoped playback, automation lifecycle, filler, and program audio return |
| `stream/stream.service.ts` | Core engine — generates Liquidsoap script, spawns process, sends Telnet commands, owns playout idempotency journal and media preflight |
| `stream/broadcast-lifecycle.service.ts` | Program automation lifecycle: requested/actual state, Start/Stop transitions, idempotency and command sequencing |
| `stream/filler-store.service.ts` | Immutable versioned filler preparation, validation, activation, and cleanup |
| `stream/program-monitor.service.ts` | Private program audio return — relays the configured Icecast mount over the API |
| `stream/liquidsoap-telnet.client.ts` | Persistent command socket, serialized writes, incremental `END` framing, bounded reconnect |
| `stream/liquidsoap-script.ts` | Deterministic Liquidsoap 2.4.5 script generator |
| `stream/playback-telemetry.service.ts` | Current state, lifecycle deduplication, SSE replay journal, sampling, and Prometheus metrics |
| `stream/metrics.interceptor.ts` | Normalized-route HTTP request count and duration instrumentation |

### Liquidsoap Engine

At startup, `StreamService.onModuleInit()` initializes the filler store, loads the
playout command journal, reserves the durable telemetry sequence range, generates
a Liquidsoap script at `/tmp/palazzo/stream.liq`, validates it with
`liquidsoap --check`, and spawns the process. The script defines:

- **`songs` request queue** — Sequential, gapless main playlist. Tracks play one after another.
- **`intros` request queue** — Pre-resolved recorded intros gated to the
  matching parent song ID and mixed with song-only ducking and per-item gain/fades.
- **`instants` request queue** — Short clips that overlay the current song. Each request's gain is multiplied by the operator-controlled instant bus.
- **`program_filler` playlist** — Watches the active filler playlist file and is
  the fallback source when the song queue is empty, so the mount keeps playing
  prepared local material without network access.
- **Interactive mixer** — Telnet-controlled song, instant, and main gains are applied inside Liquidsoap; mute is an effective zero gain.
- **Optional RTMP input** — Live audio source mixed in when `RTMP_URL` is set.
- **Icecast MP3 output** — Encoded at the configured bitrate, pushed to Icecast2 on `127.0.0.1`.

Control and telemetry use Liquidsoap's built-in Telnet server on port `14000`.
It is bound to `127.0.0.1` inside the container because the protocol has no
authentication. Palazzo keeps one connection open, serializes commands, and
parses the protocol's standalone `END` response delimiter incrementally.
After a command timeout, the replacement connection starts with a clean response
buffer. Delayed data, close, error and write callbacks from the old connection
cannot complete or reject a command on its replacement. This preserves the
existing command timeout, bounded retries and reconnect metric semantics.

### Authoritative Playback Telemetry

The generated script observes the pulled `songs` source, not the API's command
intent. Liquidsoap attaches the `playbackRequestId`, URL, title, and artist to
each request and records actual `on_track` and end-position callbacks in a
bounded 128-event engine journal. Separate 100 ms meters expose song, intro,
instant, and combined-output RMS and peak; elapsed and estimated remaining time
come directly from the active song source.

Palazzo polls the snapshot and journal at no more than 10 Hz, deduplicates the
engine sequence, and publishes:

- lifecycle events exactly once per observed engine sequence;
- level samples at up to 10 Hz;
- position/status samples at 1 Hz;
- heartbeats approximately every 10 seconds.

Every event carries a stable `instanceId`, per-process `bootId`, and monotonic
Palazzo sequence. Every connection begins with a snapshot. The SSE journal retains 512 events and honors
`Last-Event-ID`. If the command socket fails, the last-known track is marked
stale rather than ended. Recovery reconciles from a fresh snapshot and bounded
engine journal. A failed child is restarted with capped exponential backoff;
an engine sequence rollback is reconciled without fabricating a track end.

Prometheus metrics combine the preserved playback/HTTP collector with
prom-client's Node/process collector and bounded build identity. Liquidsoap
poll, process-exit, Telnet-retry, and process-restart outcomes use fixed
dependency/operation/result enums. HTTP methods, routes, and status classes are
normalized to closed sets. Program and instance IDs, track IDs, URLs, titles,
artists, credentials, and free-form errors never become metric labels.

`GET /metrics` is part of the private API and has no application credential.
The central Prometheus service reaches port 3100 over `broadcast-control`; no
separate public metrics listener exists. Palazzo
does not use Dockerode in the active runtime, so it does not fabricate a Docker
dependency metric.
The prom-client active-handle, active-request, and active-resource type
families are omitted because library-defined async-resource names are not a
closed label set; the remaining Node/process collector stays enabled.

### Program Audio Return

`ProgramMonitorService` opens a loopback HTTP request to the configured
`ICECAST_PORT` and `ICECAST_MOUNT`, requests `audio/mpeg` without interleaved
Icecast metadata, and relays the response body incrementally through
`GET /v1/programs/{programId}/output/audio`. Only a `200` response with an
`audio/*` content type is accepted; other outcomes return `502`. The upstream
request has an eight-second header timeout, and closing the downstream client
aborts the upstream connection. The relay never issues a Liquidsoap or mixer
command, so monitoring cannot change broadcast playback.

### Icecast2

Started by `docker-entrypoint.sh` before Node.js takes over. Configuration is generated from environment variables:

- All passwords (`source`, `relay`, `admin`) set to `ICECAST_SOURCE_PASSWORD`
- CORS headers set to `Access-Control-Allow-Origin: *`
- Max 100 clients, 2 sources
- Listens on `ICECAST_PORT` (default `8000`)

### Audio Proxy

```mermaid
sequenceDiagram
    participant Browser
    participant NestJS
    participant Remote["Remote Server"]

    Browser->>NestJS: GET /proxy-audio?url=https://remote/audio.mp3
    NestJS->>Remote: fetch(url)
    Remote-->>NestJS: audio bytes + Content-Type
    NestJS-->>Browser: StreamableFile (no CORS issue)
```

Browsers fetch audio through this proxy when the remote URL lacks permissive CORS headers. The server fetches server-side and streams back with the original `Content-Type`.

## Request Queues

```mermaid
stateDiagram-v2
    state "songs queue" as Songs
    state "intros queue" as Intros
    state "instants queue" as Instants
    state "program_filler playlist" as Filler
    state "Live RTMP" as RTMP

    [*] --> Songs: POST /song
    [*] --> Intros: POST /v1/programs/:programId/playback/song
    [*] --> Instants: POST /instant
    [*] --> Filler: prepared filler version active
    [*] --> RTMP: RTMP_URL set

    Songs --> Radio: sequential, gapless
    Intros --> Radio: gated to parent song, ducked
    Instants --> Radio: interrupt, overlay
    Filler --> Radio: fallback when songs empty
    RTMP --> Radio: continuous

    state Radio {
        direction LR
        Mixer["add(normalize=false)"]
    }

    Radio --> Icecast: MP3 output
    Icecast --> [*]: HTTP stream
```

- **Songs** play sequentially with gapless transitions. Pushing a new song skips the current one.
- **Instants** play over the current song and stop when done. Can be skipped en masse.
- **Intros** play only over their correlated song. They never replace or duck
  manual instants and cannot become available without the matching song.
- **Filler** is the prepared local playlist used when the song queue is empty;
  the final `mksafe` boundary keeps the Icecast transport alive.
- **RTMP** is an optional continuous live input, mixed alongside songs and instants.

## Lifecycle

```mermaid
flowchart LR
    A[Container starts] --> B[docker-entrypoint.sh]
    B --> C[Generate icecast.xml]
    C --> D[Start Icecast2 daemon]
    D --> E["exec node dist/main.js"]
    E --> F[NestJS bootstrap]
    F --> G[StreamService.onModuleInit]
    G --> G1[Initialize filler store]
    G1 --> G2[Load playout journal]
    G2 --> G3[Reserve telemetry sequence range]
    G3 --> H[Generate stream.liq]
    H --> I[Spawn liquidsoap child process]
    I --> J[Listening on :3100]

    K[Container stop] --> L[StreamService.onModuleDestroy]
    L --> M["process.kill()"]
    M --> N[Icecast exits via container teardown]
```

Automation lifecycle state is separate from process lifecycle: every Palazzo
process boot reports `reconciliation-required` until Alcantara sends a new
Start or Stop. See [Broadcast Lifecycle](Broadcast-Lifecycle).
