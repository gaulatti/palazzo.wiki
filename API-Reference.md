# API Reference

Base URL: `http://localhost:3100`

Control and state endpoints return JSON. The event endpoint uses Server-Sent
Events and metrics use Prometheus text. `Content-Type: application/json` is
required for request bodies.

## Program-scoped playback

New Alcantara callers use `/v1/programs/{programId}`. The API is available only
on host loopback and the private `broadcast-control` Docker network; it does not
use an application bearer token. This single-program appliance accepts only its
configured `PROGRAM_ID`, and another program returns 404.

`POST /v1/programs/{programId}/playback/song` also requires
`Idempotency-Key` and accepts a `song` plus optional recorded `intro`.
Both assets carry the path `programId`, an authoritative `playbackId`, and
their authoritative URL. Song metadata is optional. Intro settings are
`gain`, `duckGain`, `fadeInSeconds`, and `fadeOutSeconds`.

Palazzo resolves both assets before replacing the song, durably reserves the
key, and gates the dedicated intro queue to the exact parent song ID. An intro
failure continues song-only and emits `intro.failed`; a song failure changes
neither queue. Duplicate keys return the original IDs with `duplicate: true`
without audible replay, including after process restart.

| Method | Path |
| --- | --- |
| POST | `/v1/programs/{programId}/playback/song/stop` |
| POST | `/v1/programs/{programId}/playback/instant` |
| POST | `/v1/programs/{programId}/playback/instant/stop` |
| PUT, GET | `/v1/programs/{programId}/playback/preflight` |
| GET | `/v1/programs/{programId}/playback/state` |
| GET | `/v1/programs/{programId}/playback/events` |
| GET, PUT | `/v1/programs/{programId}/mixer` |

`POST /v1/programs/{programId}/playback/instant` requires a body `programId`
matching the path, a bounded `playbackId`, and a `url`; it is rejected with 400
otherwise and with 409 when automation is not ready. The program-scoped mixer
`PUT` also requires readiness.

`PUT /v1/programs/{programId}/playback/preflight` accepts a bounded batch of
upcoming assets and returns `ready`, `quarantined`, or `expired` states with a
closed reason, `checkedAt`, `expiresAt`, and verified media facts; the URL and
its digest are never returned. `GET` on the same path returns the retained
states for the program. See [Media Preflight](Media-Preflight) for bounds,
reason classes, and cache behavior.

The SSE contract adds `intro.started`, `intro.ended`, and
`intro.failed`, correlated by intro playback ID, parent song playback ID,
program ID, and request ID. Event payloads are sanitized: URL-, token-,
password-, and credential-shaped fields are removed, so callers obtain signed
media URLs from their scheduling owner rather than from the event stream. State
includes active or failed intro state plus intro RMS/peak.

## Program audio return

`GET /v1/programs/{programId}/output/audio` forwards this appliance's configured
Icecast output on the private control network. The configured `PROGRAM_ID` is
enforced before opening the connection; another program returns 404. The API
requires no public DNS address or additional configuration: it reads the same
`ICECAST_PORT` and `ICECAST_MOUNT` used by Liquidsoap. It connects only to
loopback, requests audio without interleaved Icecast metadata, preserves the
producer's audio content type, and forwards bytes incrementally with normal
stream backpressure. It does not issue a Liquidsoap or mixer command.

Responses disable caching and nginx buffering. Closing the downstream client
closes the upstream Icecast listener. The connection has an eight-second header
timeout; missing mounts, unreachable Icecast, and non-audio responses return
502. An interrupted stream ends the client connection, which must explicitly
reconnect. No public listener URL is guessed or used as a fallback.

`palazzo_program_monitor_connections` counts active return connections.
`palazzo_program_monitor_sessions_total{result="opened|closed|aborted|failure"}`
counts connection transitions, distinguishing client cancellation from failure.
The standard private HTTP metrics include the normalized output route. Monitor
metrics are included in `/metrics`; labels contain no program IDs, URLs, or
free-form errors. This return tests Icecast output, not the public DNS/CDN path.

## Broadcast Automation Lifecycle

Lifecycle routes are private and program-scoped. Network isolation is the
access boundary; no application credential is required. Mutations still
require `Idempotency-Key` and `X-Command-Sequence` headers.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/v1/programs/{programId}/automation` | Read requested/actual automation state, readiness, dependencies, playback, timestamps, and last command |
| `POST` | `/v1/programs/{programId}/automation/start` | Reach Ready without restarting Liquidsoap or Icecast |
| `POST` | `/v1/programs/{programId}/automation/stop` | Flush songs/instants and reach idle without disconnecting Icecast |

`POST .../automation/start` additionally requires `X-Filler-Version`; a missing
header returns 400 and an unprepared version returns 409. A key reused for a
different action, sequence, or filler version returns 409, as does a sequence
that is not newer than the last accepted command. A readiness timeout or failed
queue clear returns 503 with `actualState: "failed"`; replaying that same key
returns 503 again with `duplicate: true`.

See [Broadcast Lifecycle](Broadcast-Lifecycle) for state, idempotency, failure,
security, and recovery semantics.

## Immutable radio filler

| Method | Path | Description |
| --- | --- | --- |
| `PUT` | `/v1/programs/{programId}/fillers/{version}` | Prepare or idempotently inspect an immutable version |
| `GET` | `/v1/programs/{programId}/fillers/{version}` | Read bounded readiness or failure state |

`PUT` requires `Idempotency-Key`, and the JSON `commandId` must equal it.
`assets` contains one to 100 `{id, sha256, downloadUrl}` objects; `mode` is
`ordered` or `shuffle`, and shuffle also requires a bounded `shuffleSeed`.
Invalid identifiers, checksums, URLs, or counts return 400. Reusing a version
with different immutable content returns 409. A preparation failure returns 400
with a bounded `reason`. See [Radio Filler](Radio-Filler) for storage,
validation, and activation semantics.

---

## Status

### `GET /status`

Returns stream health and metadata.

**Response**

```json
{
  "mount": "/stream",
  "streamName": "Palazzo",
  "running": true,
  "uptime": 123456,
  "filler": {
    "activeVersion": "prepare-2026-08-24-a",
    "activeReady": true,
    "preparationStatus": "idle",
    "preparedVersions": 2
  },
  "playback": {
    "instanceId": "palazzo-production",
    "bootId": "816f3e89-5010-4fea-8c3b-38bd72fb43ac",
    "sequence": 42,
    "status": "playing"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `mount` | `string` | Icecast mount point |
| `streamName` | `string` | Public stream name |
| `running` | `boolean` | Whether the Liquidsoap process is alive |
| `uptime` | `number` | Milliseconds since service start |
| `filler` | `object` | Active filler version, whether a validated binding exists, current preparation status, and prepared version count |
| `playback` | `object` | Same authoritative snapshot returned by `GET /playback/state` |

---

## Song Queue

### `POST /song`

Push a song URL into the queue. Skips the currently playing track first so the new song starts immediately.

**Request Body**

```json
{
  "url": "https://example.com/song.mp3",
  "title": "My Song",
  "artist": "Artist Name",
  "playbackRequestId": "alcantara-command-42"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `url` | `string` | Yes | Publicly accessible audio file URL |
| `title` | `string` | No | Display title for Icecast metadata |
| `artist` | `string` | No | Artist name for Icecast metadata |
| `playbackRequestId` | `string` | No | Caller correlation ID. Palazzo generates one when omitted. |

**Response**

```json
{ "ok": true, "playbackRequestId": "7592470c-5707-4e67-a6ef-bbc2417c1035" }
```

The ID identifies the accepted request, not a predicted start. It reappears in
telemetry only when Liquidsoap actually starts or ends that request.

**Example**

```bash
curl -X POST http://localhost:3100/song \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/song.mp3", "title": "My Song"}'
```

### `POST /song/stop`

Skip the currently playing song.

**Response**

```json
{ "ok": true }
```

---

## Instant Clips

Instants are short audio clips (jingles, sound effects, station IDs) that play over the current song. They stop automatically when done.

### `POST /instant`

Push an instant audio URL into the queue.

**Request Body**

```json
{
  "url": "https://example.com/jingle.mp3",
  "volume": 0.8,
  "playbackRequestId": "alcantara-instant-17"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `url` | `string` | Yes | Publicly accessible audio file URL |
| `volume` | `number` | No | Per-instant linear gain (0.0–1.0), multiplied by the instant bus and main output gains. |
| `playbackRequestId` | `string` | No | Caller correlation ID. Palazzo generates one when omitted. |

**Response**

```json
{ "ok": true, "playbackRequestId": "7cb27c2d-25ce-4201-82c0-e1773cde0732" }
```

### `POST /instant/stop`

Stop all currently playing instant clips immediately.

**Response**

```json
{ "ok": true }
```

---

## Playback Telemetry

### `GET /playback/state`

Returns the latest Liquidsoap-derived snapshot. `liquidsoap.connected: false`
and a non-null `staleSince` mean the track and measurements are last-known
values. A transport failure never fabricates a track end.

```json
{
  "schemaVersion": 1,
  "instanceId": "palazzo-production",
  "bootId": "816f3e89-5010-4fea-8c3b-38bd72fb43ac",
  "sequence": 42,
  "availability": "available",
  "status": "playing",
  "liquidsoap": {
    "running": true,
    "connected": true,
    "staleSince": null,
    "lastSampleAt": "2026-08-23T17:26:21.830Z"
  },
  "icecast": {
    "connected": true
  },
  "track": {
    "playbackRequestId": "7592470c-5707-4e67-a6ef-bbc2417c1035",
    "title": "My Song",
    "artist": "Artist Name",
    "url": "https://example.com/song.mp3",
    "startedAt": "2026-08-23T17:26:21.020Z"
  },
  "intro": null,
  "positionSeconds": 12.4,
  "remainingSeconds": 187.6,
  "levels": {
    "song": { "rms": 0.12, "peak": 0.31 },
    "intro": { "rms": 0.0, "peak": 0.0 },
    "instant": { "rms": 0.0, "peak": 0.0 },
    "output": { "rms": 0.12, "peak": 0.31 }
  }
}
```

### `GET /playback/events`

Every connection starts with a complete versioned `snapshot` event. Subsequent
event types include `track.started`, `track.ended`,
`playback.position`, `audio.levels`, `heartbeat`, `telemetry.connected`, and
`telemetry.disconnected`. IDs use `<bootId>:<sequence>`. Reconnect with the
standard `Last-Event-ID` header to replay missed entries from the bounded
512-event journal. An unavailable ID or earlier boot receives a fresh current
snapshot instead of stale replay.

```text
event: snapshot
id: 816f3e89-5010-4fea-8c3b-38bd72fb43ac:42
data: {"instanceId":"palazzo-production","bootId":"...","sequence":42,...}
```

### `GET /metrics`

This endpoint is private but unauthenticated at the application layer. It is
reachable only through host loopback or the private `broadcast-control`
network; do not expose port 3100 publicly.

Prometheus text exposition includes service/build identity, Node/process
collectors, child/connection/degraded state, sample age, song/instant/output
RMS and peak, lifecycle, parsing, polling, bounded Liquidsoap dependency and
retry outcomes, replay-buffer/drop/coalescing behavior, active SSE subscribers,
HTTP count/duration by normalized route, filler preparation gauges and
counters, and program monitor connection metrics. Labels are closed enums and
never contain program or instance IDs, track metadata, request IDs, URLs,
credentials, or free-form errors.

---

## Mixer

### `GET /mixer`

Returns the mixer state currently applied to Liquidsoap.

### `PUT /mixer`

Update the live Liquidsoap song, instant, and main output gains. Muting a bus
sets its effective gain to zero while retaining its configured volume.

**Request Body**

```json
{
  "mainVolume": 1,
  "songVolume": 0.8,
  "instantVolume": 0.5,
  "songMuted": false,
  "instantMuted": false
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `mainVolume` | `number` | No | Final radio output gain (0.0–1.0) |
| `songVolume` | `number` | No | Song queue volume (0.0–1.0) |
| `instantVolume` | `number` | No | Instant queue volume (0.0–1.0) |
| `songMuted` | `boolean` | No | Mute the song queue |
| `instantMuted` | `boolean` | No | Mute the instant queue |

**Response**

The response is the complete applied mixer state. Invalid gains or toggle
types return `400`; Liquidsoap command failures return an error and do not
advance Palazzo's reported mixer state. The normalized `/mixer` HTTP metrics
distinguish successful and failed requests without exposing content labels.

---

## Audio Proxy

### `GET /proxy-audio?url=<URL>`

Fetch and relay audio from an external URL. Used by browser UIs when the remote server blocks CORS. The server fetches server-side and returns the audio bytes with the original `Content-Type`.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `url` | `string` | Yes | Remote audio URL to proxy |

**Response**

Binary audio stream with the original `Content-Type` header. Returns `400` if `url` is missing or the upstream fetch fails.

**Example**

```bash
curl "http://localhost:3100/proxy-audio?url=https://example.com/audio.mp3" -o output.mp3
```

---

## Error Responses

All endpoints return standard HTTP status codes:

| Status | Meaning |
|--------|---------|
| `200` | Success |
| `400` | Bad request — missing or invalid field, invalid media, or upstream fetch failure |
| `404` | Unknown program ID on a program-scoped route |
| `409` | Conflict — automation not ready, unprepared or immutable filler version, or idempotency key/sequence reuse |
| `502` | Program audio return could not open a valid Icecast audio response |
| `503` | Lifecycle transition failed (readiness timeout or queue clear failure) |
| `5xx` | Server error — Liquidsoap not running, Telnet connection failed |

Error body format:

```json
{
  "statusCode": 400,
  "message": "url is required",
  "error": "Bad Request"
}
```
