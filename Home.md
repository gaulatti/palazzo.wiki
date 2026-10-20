A self-hosted internet radio station controller. Palazzo manages a Liquidsoap process that streams audio to Icecast2, exposing a REST API so any web UI or automation tool can push songs, jingles, and live audio into the stream.

The entire stack runs inside a single Docker container: Node.js (NestJS) + Liquidsoap + Icecast2.

## Quick Start

```bash
cp .env.example .env
docker network create broadcast-control 2>/dev/null || true
docker compose up -d
```

API available at `http://localhost:3100`. Stream at `http://localhost:8000/stream`.

`PROGRAM_ID` is required and the external `broadcast-control` network must exist before Compose starts. See [Configuration](Configuration) and [Deployment](Deployment).

## Contents

- [Architecture](Architecture) — System design, data flow, and Liquidsoap engine
- [API Reference](API-Reference) — All endpoints with request/response schemas
- [Broadcast Lifecycle](Broadcast-Lifecycle) — Program Start/Stop while preserving 24x7 transport
- [Radio Filler](Radio-Filler) — Immutable, versioned local filler preparation and activation
- [Media Preflight](Media-Preflight) — Ahead-of-air probing, quarantine reasons, and cache bounds
- [Configuration](Configuration) — Environment variables and Icecast settings
- [Deployment](Deployment) — Docker, Docker Compose, and CI/CD
- [Development](Development) — Local development setup and project structure
- [Continuous Verification](Continuous-Verification) — Pull request checks, review, and merge gates
