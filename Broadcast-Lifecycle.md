# Broadcast Lifecycle

Palazzo separates the radio program's automation lifecycle from its 24x7
transport. One Palazzo instance owns one configured Alcantara program with a
radio leg. Liquidsoap and the Icecast source mount remain connected across
normal Start and Stop commands.

## State machine

```mermaid
stateDiagram-v2
    [*] --> ReconciliationRequired: Palazzo process boot
    ReconciliationRequired --> Starting: authenticated Start
    ReconciliationRequired --> Stopping: authenticated Stop
    Starting --> Ready: Liquidsoap + control + Icecast healthy
    Starting --> Failed: readiness timeout
    Ready --> Degraded: dependency loss
    Degraded --> Ready: dependency recovery
    Ready --> Stopping: authenticated Stop
    Degraded --> Stopping: authenticated Stop
    Stopping --> Stopped: queues flushed + authoritative idle
    Stopping --> Failed: clear or idle confirmation fails
    Stopped --> Starting: authenticated Start
```

Process or container startup never restores a previous command as successful.
It reports `reconciliation-required` until Alcantara sends a new Start or Stop.
An Alcantara outage does not itself change the last requested state.

Start activates the program control surface without restarting Liquidsoap or
Icecast. It reaches Ready only when the Liquidsoap child, private Telnet
control/telemetry bridge, and Icecast source output are healthy. No queued or
audible song is required.

Stop sends Liquidsoap 2.4.5's `flush_and_skip` command to the `songs`,
`instants`, and dedicated `intros` request queues. Palazzo then waits for authoritative song idle and
zero instant activity. Liquidsoap and Icecast continue their safe idle output,
so listener transport remains connected and a later Start has no stale program
material.

Queue exhaustion, silence, a control disconnect, Liquidsoap failure, or Icecast
failure never becomes an explicit Stop. Dependency loss reports `degraded`
while preserving the requested state.

## Private authenticated API

The supplied Compose stack binds the API to host loopback and joins the private
external `broadcast-control` network. Only the Icecast listener interface may
be exposed separately.

Every lifecycle request needs `Authorization: Bearer <token>`. Start and Stop
also require `Idempotency-Key` and a monotonically increasing positive
`X-Command-Sequence`.

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/v1/programs/{programId}/automation` | Requested/actual state, readiness, transition, dependencies, authoritative playback, timestamps, and last command |
| `POST` | `/v1/programs/{programId}/automation/start` | Reconcile to running/Ready without restarting transport |
| `POST` | `/v1/programs/{programId}/automation/stop` | Flush program material and reconcile to idle/Stopped |

Another program ID returns 404 after authentication. Duplicate delivery of the
same key/action/sequence returns current state without repeating effects. A key
reused for another command or a stale sequence returns 409. Tokens and raw
idempotency keys are not retained, returned, logged, or used as metric labels.

The program-scoped playback surface uses the same bearer and readiness
boundary. Its durable playout journal provides at-most-once song-intro delivery
across retries and restarts. Legacy root playback routes remain temporarily for
migration; new Alcantara callers use `/v1/programs/{programId}/playback/*`.
The journal defaults to
`/var/lib/palazzo/fillers/playout-commands.json` on the existing persistent
`palazzo-fillers` volume.

## Configuration and recovery

Set:

- `PROGRAM_ID` to the Alcantara program identity;
- `PALAZZO_INSTANCE_ID` to the stable appliance identity;
- `PALAZZO_CONTROL_TOKEN_FILE` to the mounted control-token file; and
- `LIFECYCLE_TRANSITION_TIMEOUT_MS` to the bounded readiness/idle wait.

Create the shared network and local secret before Compose startup:

```bash
docker network create broadcast-control
mkdir -p secrets
openssl rand -hex 32 > secrets/palazzo-control-token
```

The production workflow requires the host to have a non-empty
`/etc/palazzo/control-token`, the `broadcast-control` network, and a configured
`PROGRAM_ID` Actions variable. It mounts the host token read-only and does not
create or rotate production credentials.

Recovery checks:

1. Restart Palazzo and confirm lifecycle is `reconciliation-required`.
2. Start with a fresh key/sequence and confirm Ready with an empty queue.
3. Play a song and instant, Stop, and confirm idle with Icecast still connected.
4. Interrupt Telnet/Liquidsoap and verify `degraded`, not `stopped`.
5. Disconnect Icecast and verify only the Icecast dependency becomes false.
