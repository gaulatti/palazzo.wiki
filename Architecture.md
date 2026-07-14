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
            Instants["instants queue<br/>(jingles/SFX)"]
        end
    end

    NestJS -->|"Telnet :14000"| Liquid
    Liquid -->|"MP3"| Icecast
    Icecast -->|"HTTP stream"| Listeners["Listeners<br/>(browsers, apps)"]
    NestJS -->|"REST API"| Clients["Clients<br/>(web UI, automation)"]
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
    NestJS->>Liquidsoap: Telnet: songs.skip
    NestJS->>Liquidsoap: Telnet: songs.push <url>
    Liquidsoap->>Liquidsoap: Fetch & decode audio URL
    Liquidsoap->>Liquidsoap: Mix sources (songs + instants + RTMP)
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
| `stream/stream.module.ts` | Feature module registering the controller and service |
| `stream/stream.controller.ts` | REST endpoints for status, songs, instants, mixer, and audio proxy |
| `stream/stream.service.ts` | Core engine — generates Liquidsoap script, spawns process, sends Telnet commands |

### Liquidsoap Engine

At startup, `StreamService.onModuleInit()` generates a Liquidsoap script at `/tmp/palazzo/stream.liq` and spawns the process. The script defines:

- **`songs` request queue** — Sequential, gapless main playlist. Tracks play one after another.
- **`instants` request queue** — Short clips that interrupt and overlay the current song.
- **Optional RTMP input** — Live audio source mixed in when `RTMP_URL` is set.
- **Icecast MP3 output** — Encoded at the configured bitrate, pushed to Icecast2 on `127.0.0.1`.

Control is via Liquidsoap's built-in Telnet server on port `14000`.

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
    state "instants queue" as Instants
    state "Live RTMP" as RTMP

    [*] --> Songs: POST /song
    [*] --> Instants: POST /instant
    [*] --> RTMP: RTMP_URL set

    Songs --> Radio: sequential, gapless
    Instants --> Radio: interrupt, overlay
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
    G --> H[Generate stream.liq]
    H --> I[Spawn liquidsoap child process]
    I --> J[Listening on :3100]

    K[Container stop] --> L[StreamService.onModuleDestroy]
    L --> M["process.kill()"]
    M --> N[Icecast exits via container teardown]
```
