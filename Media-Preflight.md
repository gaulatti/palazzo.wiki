# Media Preflight

Palazzo probes upcoming media ahead of air so a broken asset is discovered
before it reaches a Liquidsoap queue. Preflight is program-scoped, private, and
read-only with respect to playback: it never pushes, skips, or flushes active or
queued material.

## Private API

Both routes require the exact configured `PROGRAM_ID` on the private control
network, like the rest of the program surface. Another program ID returns 404.

| Method | Path | Purpose |
| --- | --- | --- |
| `PUT` | `/v1/programs/{programId}/playback/preflight` | Probe a bounded batch of upcoming assets |
| `GET` | `/v1/programs/{programId}/playback/preflight` | Read retained ready/quarantined/expired states |

```json
{
  "assets": [
    {
      "programId": "program-1",
      "playbackId": "song-playback-42",
      "kind": "song",
      "url": "https://media.example/signed/song.mp3",
      "scheduledAt": "2026-09-06T18:15:00.000Z"
    }
  ]
}
```

Each asset carries the path `programId`, a bounded `playbackId`, a `kind` of
`song`, `intro`, or `instant`, an absolute `http`/`https` URL, and an ISO
`scheduledAt`. A missing or non-array `assets` field, an empty batch, a batch
larger than the configured maximum, a mismatched `programId`, an invalid
`kind`, or an unparseable `scheduledAt` returns 400 before any probe runs.

## Bounds and configuration

| Variable | Default | Clamp |
| --- | --- | --- |
| `PREFLIGHT_LOOKAHEAD_SECONDS` | `900` | 1–86,400 seconds |
| `PREFLIGHT_BATCH_SIZE` | `20` | 1–100 assets per request |
| `PREFLIGHT_CONCURRENCY` | `2` | 1–8 concurrent probes |
| `PREFLIGHT_CACHE_ENTRIES` | `128` | 1–512 retained records |
| `PREFLIGHT_TTL_SECONDS` | `300` | 1–3,600 seconds |
| `PREFLIGHT_TIMEOUT_MS` | `10000` | 100–30,000 ms per probe |

Non-integer values fall back to the documented default; integer values are
clamped to the stated range rather than rejected. See
[Configuration](Configuration).

The response echoes the effective limits and reports `cacheWarmBytes: 0`:
Palazzo caches readiness metadata only, never media bytes, so it does not assume
ownership of expiring signed content.

## Probing

Each asset is probed with `ffprobe` under the configured timeout, reading only
the first interval and the first audio stream. The probe must open at least one
audio packet and report a codec, a positive finite duration, a positive integer
sample rate, a positive integer channel count, and a positive readable packet
size. Verified facts are returned as `media` (`mediaType`, `format`, `codec`,
`durationSeconds`, `sampleRateHz`, `channels`, `readablePacketBytes`).

Probes run with bounded concurrency across the batch. The public result never
returns the URL or its digest.

## Readiness states and reasons

Every asset reports `readiness` of `ready`, `quarantined`, or `expired`, plus a
closed `reason`, `checkedAt`, `expiresAt`, and `reused`.

| Reason | Meaning |
| --- | --- |
| `ready` | Probe succeeded and the record is unexpired |
| `expired` | A retained record passed its `expiresAt` |
| `outside_lookahead` | `scheduledAt` is more than 30 seconds in the past or beyond the lookahead window |
| `missing` | Upstream reported not found / no such file |
| `unreachable` | Any other probe failure, including connection errors |
| `timeout` | The probe was killed or reported a timeout |
| `corrupt` | Invalid data, missing container atoms, or unreadable codec parameters |
| `unsupported_media` | No audio stream, or an unsupported/unknown format |
| `invalid_metadata` | Probe output parsed but failed the media fact checks |

`outside_lookahead` is decided deterministically before probing, so an asset
scheduled outside the window is quarantined without a network request.

## Cache behavior

Readiness records are keyed by program, kind, and playback ID, and are held in a
bounded least-recently-used map. Repeating the same playback ID and URL before
expiry reuses the stored result and marks it `reused: true`; a changed URL
digest, an expired record, or a quarantined record past expiry is probed again.
Inserting beyond `PREFLIGHT_CACHE_ENTRIES` evicts the least recently used entry.

`GET` on the same path returns the retained records for the program, sorted by
`scheduledAt`, with records past `expiresAt` reported as `expired`. The cache is
in-memory: a Palazzo process restart starts with no retained readiness records.

## Metrics and events

`GET /metrics` exposes `palazzo_media_preflight_total{result,reason}` with closed
`result` and `reason` labels. Successful probes report `ready`, cache hits report
`reused` with reason `cache_hit`, and quarantines report `failed` with the reason
class. Playback IDs, URLs, program names, and free-form errors never become
labels.

The SSE stream carries `preflight.ready` and `preflight.failed` events with the
program ID, playback ID, kind, reason, `checkedAt`, `expiresAt`, and a `reused`
flag. Event payloads are sanitized, so URL-shaped fields are removed; callers
obtain signed media URLs from their scheduling owner.

## Relationship to playout

`POST /v1/programs/{programId}/playback/song` probes the song and optional intro
through the same preflight path before touching Liquidsoap. A song that is not
`ready` rejects the whole command with 400 and changes neither queue. An intro
that is not `ready` follows the `song_only` fallback: Palazzo emits
`intro.failed` and `playout.fallback`, then plays the song alone.

Preflight itself never mutates playback state. A quarantined asset must be
repaired or replaced at the scheduling owner, or resubmitted with a new URL or
after expiry. See [Program-scoped playout](https://github.com/gaulatti/palazzo/blob/main/docs/program-playout.md)
and [API Reference](API-Reference) for the surrounding contracts.
