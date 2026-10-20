# Broadcast Lifecycle

Palazzo separates the radio program's automation lifecycle from its 24x7
transport. One Palazzo instance owns one configured Alcantara program with a
radio leg. Liquidsoap and the Icecast source mount remain connected across
normal Start and Stop commands.

## State machine

```mermaid
stateDiagram-v2
    [*] --> ReconciliationRequired: Palazzo process boot
    ReconciliationRequired --> Starting: Start command
    ReconciliationRequired --> Stopping: Stop command
    Starting --> Ready: Liquidsoap + control + Icecast healthy
    Starting --> Failed: readiness timeout
    Ready --> Degraded: dependency loss
    Degraded --> Ready: dependency recovery
    Ready --> Stopping: Stop command
    Degraded --> Stopping: Stop command
    Stopping --> Stopped: queues flushed + authoritative idle
    Stopping --> Failed: clear or idle confirmation fails
    Stopped --> Starting: Start command
```

Process or container startup never restores a previous command as successful.
It reports `reconciliation-required` until Alcantara sends a new Start or Stop.
An Alcantara outage does not itself change the last requested state.

Start binds an immutable prepared filler version and activates the program
control surface without restarting Liquidsoap or Icecast. It reaches Ready only
when the Liquidsoap child, private Telnet control/telemetry bridge, and Icecast
source output are healthy. No queued or audible song is required.

Stop sends Liquidsoap 2.4.5's `flush_and_skip` command to the `songs`,
`instants`, and dedicated `intros` request queues, then clears the filler
binding. Palazzo then waits for authoritative song idle and zero instant
activity. Liquidsoap and Icecast continue their safe idle output, so listener
transport remains connected and a later Start has no stale program material.

Queue exhaustion, silence, a control disconnect, Liquidsoap failure, or Icecast
failure never becomes an explicit Stop. Dependency loss reports `degraded`
while preserving the requested state.

## Private API

The supplied Compose stack binds the API to host loopback and joins the private
external `broadcast-control` network. Only the Icecast listener interface may
be exposed separately.

Network isolation is the access boundary, so lifecycle requests do not need an
application credential. Start and Stop require `Idempotency-Key` and a
monotonically increasing positive `X-Command-Sequence`. Start additionally
requires `X-Filler-Version`.

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/v1/programs/{programId}/automation` | Requested/actual state, readiness, transition, dependencies, authoritative playback, timestamps, and last command |
| `POST` | `/v1/programs/{programId}/automation/start` | Bind the prepared filler version and reconcile to running/Ready without restarting transport |
| `POST` | `/v1/programs/{programId}/automation/stop` | Flush program material and reconcile to idle/Stopped |

Another program ID returns 404. A missing or over-long `Idempotency-Key`, a
missing `X-Filler-Version` on Start, or a non-positive/non-integer sequence
returns 400. Duplicate delivery of the same key/action/sequence/filler version
returns current state without repeating effects; if the original command ended
in a 5xx, the duplicate is reported as 503 with `duplicate: true`. A key reused
for another command, a stale sequence, or a different filler version during an
active session returns 409. Raw idempotency keys are not retained, returned,
logged, or used as metric labels.

The program-scoped playback surface uses the same private network and readiness
boundary. Its durable playout journal provides at-most-once song-intro delivery
across retries and restarts. Legacy root playback routes remain temporarily for
migration; new Alcantara callers use `/v1/programs/{programId}/playback/*`.
The journal defaults to
`/var/lib/palazzo/fillers/playout-commands.json` on the existing persistent
`palazzo-fillers` volume.

## Failure semantics

A Start that does not observe healthy dependencies within
`LIFECYCLE_TRANSITION_TIMEOUT_MS` deactivates the filler binding, records
`actualState: failed` with result `dependencies-not-ready`, and returns 503. A
Stop whose queue clear throws records `failed` with `queue-clear-failed`; a Stop
that clears the queues but never observes authoritative idle records `failed`
with `playback-did-not-reach-idle`. Both return 503. A `failed` state is not
recomputed from dependency health; a newer accepted command is required to
reconcile it.

A program-scoped song command also reconciles `reconciliation-required` to
Ready when Liquidsoap, control telemetry, and Icecast are all healthy, so direct
Alcantara playout survives a Palazzo process restart without weakening the
dependency checks. That path does not bind a filler version; explicit Start
remains the path that binds an immutable prepared version. If dependencies are
unhealthy or a transition is in progress, the song command is rejected with 409
`automation is not ready`.

## Configuration and recovery

Set:

- `PROGRAM_ID` to the Alcantara program identity;
- `PALAZZO_INSTANCE_ID` to the stable appliance identity;
- `LIFECYCLE_TRANSITION_TIMEOUT_MS` to the bounded readiness/idle wait.

Create the shared network before Compose startup:

```bash
docker network create broadcast-control
```

The production workflow requires the `broadcast-control` network and a
configured `PROGRAM_ID` Actions variable. Port 3100 remains bound to host
loopback and the private Docker network.

Recovery checks:

1. Restart Palazzo and confirm lifecycle is `reconciliation-required`.
2. Start with a fresh key/sequence and a prepared filler version, and confirm
   Ready with an empty queue.
3. Play a song and instant, Stop, and confirm idle with Icecast still connected.
4. Interrupt Telnet/Liquidsoap and verify `degraded`, not `stopped`.
5. Disconnect Icecast and verify only the Icecast dependency becomes false.
