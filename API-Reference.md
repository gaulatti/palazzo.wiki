# API Reference

Base URL: `http://localhost:3100`

All endpoints return JSON. `Content-Type: application/json` is required for request bodies.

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
  "uptime": 123456
}
```

| Field | Type | Description |
|-------|------|-------------|
| `mount` | `string` | Icecast mount point |
| `streamName` | `string` | Public stream name |
| `running` | `boolean` | Whether the Liquidsoap process is alive |
| `uptime` | `number` | Milliseconds since service start |

---

## Song Queue

### `POST /song`

Push a song URL into the queue. Skips the currently playing track first so the new song starts immediately.

**Request Body**

```json
{
  "url": "https://example.com/song.mp3",
  "title": "My Song",
  "artist": "Artist Name"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `url` | `string` | Yes | Publicly accessible audio file URL |
| `title` | `string` | No | Display title for Icecast metadata |
| `artist` | `string` | No | Artist name for Icecast metadata |

**Response**

```json
{ "ok": true }
```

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
  "volume": 0.8
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `url` | `string` | Yes | Publicly accessible audio file URL |
| `volume` | `number` | No | Volume multiplier (0.0–1.0). Not yet wired. |

**Response**

```json
{ "ok": true }
```

### `POST /instant/stop`

Stop all currently playing instant clips immediately.

**Response**

```json
{ "ok": true }
```

---

## Mixer

### `PUT /mixer`

Update volume and mute settings. **Currently a no-op stub** — Liquidsoap-level mixer controls are not yet implemented.

**Request Body**

```json
{
  "songVolume": 0.8,
  "instantVolume": 0.5,
  "songMuted": false,
  "instantMuted": false
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `songVolume` | `number` | No | Song queue volume (0.0–1.0) |
| `instantVolume` | `number` | No | Instant queue volume (0.0–1.0) |
| `songMuted` | `boolean` | No | Mute the song queue |
| `instantMuted` | `boolean` | No | Mute the instant queue |

**Response**

```json
{ "ok": true }
```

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
| `400` | Bad request — missing required field or upstream fetch failure |
| `5xx` | Server error — Liquidsoap not running, Telnet connection failed |

Error body format:

```json
{
  "statusCode": 400,
  "message": "url is required",
  "error": "Bad Request"
}
```
