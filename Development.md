# Development

## Prerequisites

- **Node.js 22+**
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

## Scripts

| Command | Description |
|---------|-------------|
| `npm run build` | Compile TypeScript (`nest build`) |
| `npm test` | Build and run protocol, replay, recovery, and script tests |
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
    ├── stream.service.ts   # Liquidsoap engine management and polling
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
}

interface InstantPayload {
  url: string;
  volume?: number;
}

interface MixerPayload {
  songVolume?: number;
  instantVolume?: number;
  songMuted?: boolean;
  instantMuted?: boolean;
}
```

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
  await this.telnet(`my.command ${this.esc(data.field)}`);
}
```

### New Liquidsoap sources

Modify the script template in `StreamService.onModuleInit()` to add new sources, fallbacks, or processing chains. The Liquidsoap Telnet command reference is available at [liquidsoap.info](https://www.liquidsoap.info/doc-script/reference.html).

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
songs.skip           # skip current song
intros.skip          # stop the armed recorded intro
instants.skip        # stop all instants
palazzo.arm_intro ID # arm a prepared intro for one parent song
palazzo.snapshot     # authoritative position, levels, and current metadata
palazzo.events       # bounded engine lifecycle journal
help                 # list available commands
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
