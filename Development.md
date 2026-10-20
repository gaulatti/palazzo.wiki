# Development

## Prerequisites

- **Node.js 22.22.0** (the version pinned in CI and the container)
- **ffmpeg and ffprobe** — required by media/coverage tests
- **Liquidsoap** — for running the audio engine locally
- **Icecast2** — for the streaming server
- **Docker** — optional, for containerised development

## Local Setup

```bash
# Install dependencies
npm install

# Copy and configure environment
cp .env.example .env

# Start in watch mode
npm run start:dev
```

The API starts on `http://localhost:3100`. Liquidsoap and Icecast2 must be running separately outside the container for local dev.

`PROGRAM_ID` is required: startup fails when it is empty. The durable paths
(`RADIO_FILLER_STORE_DIR`, `PLAYBACK_EVENT_SEQUENCE_PATH`,
`PLAYOUT_COMMAND_JOURNAL_PATH`) default inside `/var/lib/palazzo/fillers`, so a
local run needs a writable directory there or explicit overrides. See
[Configuration](Configuration).

## Scripts

| Command | Description |
|---------|-------------|
| `npm run build` | Compile TypeScript (`nest build`) |
| `npm test` | Build and run application tests |
| `npm run test:coverage` | Build, run all unit/media tests, and enforce exact 100% line/branch coverage per application file |
| `npm run typecheck` | Type-check without emitting files |
| `npm run start` | Start production server |
| `npm run start:dev` | Start with file watch and auto-restart |
| `npm run start:debug` | Start with `--debug` flag |
| `npm run start:prod` | Run compiled output (`node dist/main.js`) |
| `npm run lint` | Lint with ESLint |
| `npm run format` | Format with Prettier |

## Project Structure

```
src/
├── main.ts                 # Bootstrap — Fastify + CORS + listen
├── app.module.ts           # Root module (ConfigModule + StreamModule)
└── stream/
    ├── stream.module.ts    # Feature module
    ├── stream.controller.ts # REST endpoints
    ├── stream.service.ts   # Liquidsoap engine management, polling, playout journal, preflight
    ├── broadcast-lifecycle.service.ts # Automation Start/Stop state and idempotency
    ├── filler-store.service.ts # Immutable filler preparation, validation, activation
    ├── program-monitor.service.ts # Private program audio return relay
    ├── liquidsoap-script.ts # Versioned script generator
    ├── liquidsoap-telnet.client.ts # Persistent framed command client
    ├── metrics.interceptor.ts # Bounded-cardinality HTTP metrics
    └── playback-telemetry.service.ts # State, SSE replay, and metrics
```

## Key Types

```typescript
// src/stream/stream.service.ts

interface SongPayload {
  url: string;
  title?: string;
  artist?: string;
  coverUrl?: string;
  playbackRequestId?: string;
}

interface InstantPayload {
  url: string;
  volume?: number;
  playbackRequestId?: string;
}

interface ProgramInstantPayload extends InstantPayload {
  programId: string;
  playbackId: string;
}

interface ProgramSongPayload {
  song: ProgramAsset & { title?: string; artist?: string; coverUrl?: string };
  intro?: ProgramAsset & {
    gain?: number;
    duckGain?: number;
    fadeInSeconds?: number;
    fadeOutSeconds?: number;
  };
}

interface MixerPayload {
  mainVolume?: number;
  songVolume?: number;
  instantVolume?: number;
  songMuted?: boolean;
  instantMuted?: boolean;
}
```

`ProgramAsset` carries `programId`, `playbackId`, and `url`. Gains must be
numbers between 0 and 1; intro fades must be between 0 and 5 seconds. Invalid
values return 400 before any Liquidsoap command.

## Adding Features

### New REST endpoints

Add methods to `StreamController` and corresponding Telnet commands in `StreamService`:

```typescript
// stream.controller.ts
@Post('my-endpoint')
async myEndpoint(@Body() data: MyPayload) {
  await this.streamService.myCommand(data);
  return { ok: true };
}

// stream.service.ts
async myCommand(data: MyPayload): Promise<void> {
  await this.telnet.send(`my.command ${this.esc(data.field)}`);
}
```

`StreamService` serializes Telnet operations through a single promise tail, so
new commands should go through `this.telnet.send(...)` rather than opening a
socket directly.

### New Liquidsoap sources

Modify the script template in `src/stream/liquidsoap-script.ts` to add new
sources, fallbacks, or processing chains. `StreamService.onModuleInit()`
validates the generated script with `liquidsoap --check` before spawning the
long-lived process, so a script error fails startup instead of leaving a broken
engine. The Liquidsoap Telnet command reference is available at [liquidsoap.info](https://www.liquidsoap.info/doc-script/reference.html).

## Docker Development

```bash
# Full containerised build and run
docker compose up -d

# Watch mode — auto-rebuild on source changes
docker compose watch
```

## Telnet Debugging

The Liquidsoap Telnet server listens on `127.0.0.1:14000` inside the container. Connect with:

```bash
# Inside the container
telnet 127.0.0.1 14000

# Useful commands
songs.flush_and_skip   # skip current song and clear the song queue
intros.flush_and_skip  # clear the armed recorded intro
instants.flush_and_skip # clear all instants
palazzo.arm_intro ID   # arm a prepared intro for one parent song
palazzo.snapshot       # authoritative position, levels, and current metadata
palazzo.events         # bounded engine lifecycle journal
help                   # list available commands
```

The Telnet socket must remain loopback-only because Liquidsoap does not
authenticate this protocol. Exercise public behavior through the private HTTP
API rather than publishing port `14000`.

## TypeScript Config

- **Target:** ES2022
- **Module:** CommonJS
- **Decorators:** Enabled (`experimentalDecorators`, `emitDecoratorMetadata`)
- **Strict null checks:** Enabled
- **Output:** `dist/`

## Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| HTTP framework | NestJS (Fastify adapter) | ^11 |
| Audio engine | Liquidsoap | 2.4.5 image digest |
| Stream server | Icecast2 | system package |
| Language | TypeScript | ^5.7 |
| Runtime | Node.js | 22.22.0 image digest |

## Production dependency gate

Run `npm ci`, `npm test`, `npm run typecheck`, and
`npm audit --omit=dev --audit-level=high` before publishing. NestJS remains on
major version 11. `package.json` pins Fastify 5.12.5 through an override because
the adapter's bundled version did not pass the production audit. Remove/update
that override only when the resolved adapter dependency is patched and the
private HTTP, audio-return, telemetry, and pinned runtime checks pass.

Dockerode is not a runtime dependency: the stream service controls its
Liquidsoap child process directly. Production metrics and their scrape boundary
remain unchanged by dependency repairs.

## Complete application coverage and CI

`npm run test:coverage` uses pinned c8 with source maps over every compiled
application JavaScript file. `--all` includes unloaded modules and bootstrap;
there are no application-path exclusions or coverage-ignore comments. Native
Istanbul JSON, summary JSON and LCOV are written under `coverage/`.

The shared Clouseau checker separately compares `coverage-final.json` against
all executable files under `src/`, validates native counters and requires exact,
nonempty 100% line and branch coverage. Rounded percentages and omitted source
files cannot pass. Type-checking and the production dependency audit must pass
as well.

Tests cover real Fastify bootstrap/CORS and module wiring, HTTP and Telnet
boundaries, media-probe validation, command idempotency, durable journals,
telemetry/SSE recovery, bounded metrics, subprocess restarts and immutable filler
storage. Fault-injection tests explicitly control external sockets, subprocess
responses and filesystem failures. Command-ordering fixtures provide explicit
probe metadata; missing probe results never create production readiness.

The separate pinned container check uses actual ffmpeg, Liquidsoap and Icecast
for media preparation, lifecycle Start/Stop, output bytes and Prometheus parsing.
Those checks run in parallel with unit tests and must both succeed before the
combined `verify` check can pass. See [Continuous Verification](Continuous-Verification).
