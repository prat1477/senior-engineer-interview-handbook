---
title: Latest Vehicle Location Dashboard — Live Telemetry, Replay, and Freshness
description: A worked system-design interview scenario for latest vehicle state, offline replay, and dashboard freshness.
status: in-progress
audience: advanced
tags: [system-design, telemetry, distributed-systems, kafka, postgresql]
created: 2026-12-09
updated: 2026-12-09
---

# Latest Vehicle Location Dashboard — Live Telemetry, Offline Replay, and Dashboard Freshness

## 30–45 second answer

“I’d keep the existing authenticated vehicle gateway and durably append every reading before acknowledging it. I’d classify fresh and replayed uploads at ingestion and preserve that lane in the log, so reserved live workers can keep up while replay workers drain bounded batches. Both lanes use the same atomic ‘accept only a newer fix’ rule. In one database transaction, an accepted fix updates the vehicle’s latest location and appends a fleet-scoped dashboard change with a commit-visible cursor. The dashboard gets a consistent fleet snapshot and cursor, then polls for changes after that cursor. I’d measure freshness from gateway receipt through marker rendering, and size the real write path and polling path with load tests rather than treating an assumed per-pod number as fact.”

```mermaid
flowchart TB
  subgraph receive["1 · Receive and durably classify"]
    direction LR
    gateway["Existing authenticated<br/>vehicle gateway"]
    ingest["Ingestion<br/>validate · classify"]
    ingress[("Ingress log<br/>received telemetry<br/><b>LIVE</b> | <b>REPLAY</b> streams")]
    gateway -->|"fresh GPS fixes + buffered uploads"| ingest
    ingest -->|"append tagged reading; ack only after durable append"| ingress
  end

  subgraph serve["2 · Process accepted state and serve the fleet"]
    direction LR
    processor["One location-processing service<br/>LIVE: reserved workers<br/>REPLAY: bounded batches"]
    store[("PostgreSQL transaction<br/>latest location state<br/>────────────<br/>dashboard change feed<br/>(accepted changes only)")]
    api["Fleet-scoped dashboard API"]
    browser["Dispatcher dashboard<br/>map + vehicle details"]
    processor -->|"newer fix: upsert location + append accepted change atomically"| store
    store -->|"fleet snapshot + matching cursor"| api
    store -->|"accepted changes after cursor"| api
    api -->|"snapshot + cursor; then changes + next cursor"| browser
    browser -->|"snapshot request; then poll after cursor"| api
  end

  ingress -->|"consume LIVE independently; consume REPLAY in bounded batches"| processor
```

The two records in this picture have different jobs. The **ingress log** durably records
telemetry that arrived, whether live or replayed. The **dashboard change feed** records only
accepted state changes that a client may need to observe. They can share a storage platform, but
they are not the same log. Live and replay workers are lanes in one logical processing service;
separate deployments are an operational choice, not a different design.

> **Scenario boundary:** This is a worked mock interview exercise using the requirements and
> scale assumptions below. It is not a statement about Sibros’s architecture, nor a claim that
> this exact question appears in any company’s interviews.

## Whiteboard opening

### Clarify before drawing

Ask a short set of questions, then use the interviewer-supplied assumptions rather than inventing
requirements:

1. Is this a current-location map or route history? Which dashboard actions matter?
2. Is the dispatcher authorized for one selected fleet, and should offline vehicles disappear?
3. What is the freshness target, and does it end at server read or at the marker rendering?
4. Can a vehicle upload old fixes after reconnecting, and can those arrive out of event-time order?
5. Are we optimizing initial snapshots, continuous updates, or both?

### Assumptions supplied for this exercise

- The dispatcher monitors **one selected fleet**, sees one marker per vehicle with a known fix,
  and can inspect vehicle details.
- Route history and vehicle commands are out of scope.
- Keep the last marker when a vehicle goes offline; show it as stale when its fix is more than
  two minutes old.
- Fleet membership and the authenticated vehicle gateway already exist.
- The scale and service-capacity figures in this chapter are **exercise assumptions**, not
  measured production traffic or guaranteed hardware performance.

### First boxes to draw

Start with four boxes and one contract at each boundary:

1. **Existing gateway** receives live and buffered uploads.
2. **Ingestion + durable ingress log** classifies, appends, then acknowledges.
3. **Live/replay processor** reserves live capacity and bounds replay batches.
4. **Latest state + accepted-change feed** commits together; a fleet API serves snapshot/cursor
   and incremental polling.

Do not begin with a list of products. Name a technology only when it supports a requirement:
the durable log separates receipt from processing; PostgreSQL is a concrete way to make the
latest-state update and feed append atomic.

## 1. Requirements

### Functional

| Requirement | Contract |
| --- | --- |
| Fleet map | One latest known marker per vehicle in the selected fleet |
| Vehicle detail | Read current location and its `recordedAt`; no route history |
| Offline display | Retain the last marker; mark it stale when `now - recordedAt > 2 minutes` |
| Reconnect | Accept buffered telemetry without allowing an older fix to overwrite a newer one |
| Dashboard | Load an initial fleet snapshot, then request accepted changes after a cursor |
| Access | Scope every snapshot, poll, and detail read to the authenticated fleet |

### Non-functional

- Durable acceptance: acknowledge a reading only after the ingress log confirms durable append.
- Correct latest state: concurrent or replayed updates never move the marker backward in
  device event time.
- Freshness: **99% of eligible fresh fixes** are visible on an active dashboard within five
  seconds of gateway receipt.
- Bounded recovery: replay can catch up without starving live work or exhausting shared write
  capacity.
- Recoverable reads: a dashboard can recover from a lost/expired cursor by taking a new snapshot.

**Product assumption for the freshness denominator:** A fresh fix that is superseded by a newer
fix for the same vehicle before the dashboard’s next render is not expected to appear as its own
marker. Exclude that superseded fix from “eligible”; measure the newest still-current eligible
fix. Otherwise a latest-only map would be held to displaying intermediate states it intentionally
coalesces.

## 2. Scale and capacity

The interviewer supplies these scale inputs for this mock exercise; they are not production
measurements. **Demand is calculated; service capacity is an assumption to validate.**

| Workload | Arithmetic | Demand |
| --- | --- | --- |
| Fleet population | `1,000,000 registered; 300,000 online during busy period` | **300,000 active senders** |
| Live telemetry | `300,000 online × 1 reading / 10 s` | **30,000 live records/s** |
| Raw live payload | `30,000 records/s × 200 bytes per reading` | **6,000,000 bytes/s = 6 MB/s** (decimal; payload only) |
| Snapshot requests | `2,000 dashboards / 5 s` | **400 full-snapshot requests/s** |
| Snapshot entries | `400 requests/s × 500 vehicles` | **200,000 vehicle-location entries/s returned** |
| Replay backlog | `10,000 vehicles × 60 records` | **600,000 replay records** |
| Replay over one minute | `600,000 / 60 s + 30,000 live/s` | **10,000 replay/s + 30,000 live/s = 40,000 records/s** |
| Replay compressed to ten seconds | `600,000 / 10 s + 30,000 live/s` | **60,000 replay/s + 30,000 live/s = 90,000 records/s** |

### Demand is not capacity

For illustration only, suppose one processor pod sustains **5,000 records/s** on the real
write path, and we target **70% utilization**. That gives `5,000 × 0.70 = 3,500 records/s`
planned per pod, so live traffic alone suggests:

`ceil(30,000 / 3,500) = ceil(8.57) = 9 pods`

That is an illustrative live floor, **not** a capacity claim and not enough to prove the replay
burst is safe. Benchmark the actual conditional upsert plus transaction/feed append, shared
database/log limits, contention and skewed fleets, and end-to-end p99 freshness under concurrent
snapshot and poll load. Then test replay bursts with live traffic present. Reserve live worker and
downstream write capacity; scale replay into the remaining measured headroom. A pod count derived
from an assumed records/s figure cannot substitute for those tests.

## 3. Write path

1. The existing authenticated gateway sends both a fresh GPS fix and buffered uploads through
   the same ingestion endpoint. Each reading includes `vehicleId`, coordinates, device
   `recordedAt`, a stable reading ID, and a per-vehicle sequence. The example SQL below uses
   that sequence as its equal-time tie-breaker.
2. Ingestion validates the envelope and classifies it as `LIVE` or `REPLAY`. The classifier can
   use explicit batch/replay metadata, device time versus gateway receipt time, and upload
   context. Classification is operational, not a statement that old GPS time makes a reading
   invalid.
3. Append the tagged reading to a durable ingress stream and acknowledge the gateway **only
   after** successful append. A timeout before confirmation is retried using the stable reading
   ID; the processor must tolerate delivery more than once.
4. The location-processing service consumes the live stream with reserved workers and the replay
   stream in bounded batches. Within a replay batch, group by vehicle and keep the greatest
   `(recordedAt, deviceSequence)` candidate before attempting writes. This is a write-reduction
   optimization; it does not replace reading and checkpointing the batch.
5. Apply the same conditional update rule to either lane. If accepted, atomically update latest
   state and append one dashboard-feed entry. If it is duplicate or older, do not append a
   dashboard change.
6. Advance the input checkpoint only after processing has safely committed. A crash may replay
   input; the conditional update makes the state effect idempotent.

Keep receipt separate from processing so a slow database does not cause the gateway to lose an
already accepted reading. The log absorbs a bounded backlog and supports retry/replay. Separate
live and replay deployments are justified if independent autoscaling, resource limits, deployment
schedules, or failure isolation are needed. Start with one service and isolated worker pools if
that is operationally sufficient; do not make separate services a correctness prerequisite.

## 4. Read path and API

The dashboard API authenticates the dispatcher, derives the selected fleet from authorization,
and never trusts a caller-supplied fleet ID without checking membership. It reads a full snapshot
occasionally and polls for incremental accepted changes more frequently (for example, once per
second to leave time in a five-second freshness budget).

### Full snapshot

```http
GET /fleets/{fleetId}/locations
Authorization: Bearer …
```

```json
{
  "cursor": 120,
  "locations": [
    {
      "vehicleId": "V7",
      "latitude": 37.7749,
      "longitude": -122.4194,
      "recordedAt": "2026-12-09T10:05:00Z"
    }
  ]
}
```

The response contains the fleet's known latest locations and the cursor for the same consistent
view. A vehicle with no known fix has no marker. Keep the last marker after disconnect and
calculate its stale badge from its `recordedAt`.

### Incremental changes

```http
GET /fleets/{fleetId}/locations/changes?after=120&scanLimit=5
Authorization: Bearer …
```

```json
{
  "changes": [
    {
      "cursor": 125,
      "vehicleId": "V7",
      "latitude": 37.7755,
      "longitude": -122.4186,
      "recordedAt": "2026-12-09T10:05:50Z"
    }
  ],
  "nextCursor": 125,
  "hasMore": false
}
```

`scanLimit` bounds **feed entries scanned**, not distinct vehicles returned. If the API scans
entries `121–125`, it has covered through cursor `125`, so it returns `nextCursor: 125`. The
example response shows V7 changing several times in that range; it collapses those entries to
V7's newest marker (at cursor `125`). It must still advance past the entire covered range. If
there are more entries, the next poll starts after `125`.

The browser applies all returned marker changes and only then saves `nextCursor`. If it crashes
before applying, it polls again from the older cursor. If it advances first and crashes before
applying, it can miss a change. Retain the feed for a bounded policy independent of any one
reader. On an expired cursor, return an explicit resnapshot-required response; the dashboard loads
a fresh snapshot and resumes at its matching cursor.

### A matching snapshot and cursor

Use the PostgreSQL transaction as the consistency boundary. Every accepted change transaction
updates the latest-location row, increments that fleet's cursor, and inserts the feed row before
commit. Read the fleet cursor and all latest locations in one `REPEATABLE READ` snapshot
transaction. The response then describes one database view.

For example, if V7 moves at cursor `121` while a snapshot is being prepared, a snapshot that sees
state only through `120` must return cursor `120`; the next poll after `120` returns change `121`.
If the snapshot sees the committed V7 update, it also sees cursor `121`. There is no state where
the snapshot shows cursor `120` but silently includes V7's location from `121`, or shows cursor
`121` while omitting that location.

The cursor is a monotonically increasing **per-fleet** integer allocated by locking/updating a
per-fleet counter row in the same transaction as the accepted location and feed entry. The lock
serializes cursor allocation for that fleet: a later transaction cannot allocate its cursor until
the prior transaction commits or rolls back. A rollback removes both its change and cursor
increment. Readers query only committed feed rows. This makes cursor positions follow committed,
visible changes within one fleet.

Do not replace this with a plain database sequence allocated before commit: transaction 122 can
commit before transaction 121, so a client could advance past a not-yet-visible 121. Likewise,
the maximum offset across independent partitions is not a safe global cursor. The per-fleet
counter is simple and concrete, but its row is a serialization point: benchmark write contention
for the largest fleet. If a single fleet becomes too hot, partition the cursor scope and expose
multiple cursors or adopt a commit-ordered change-log mechanism; that adds client and snapshot
complexity and should be justified by measurements.

## 5. Correctness: event time, arrival time, and replay

### Three different notions of time

- **`recordedAt` (event time):** device time that decides which fix is newest for a vehicle.
  Assume vehicle clocks are synchronized to UTC within a stated error bound; validate or quarantine
  implausible future timestamps. For equal timestamps, compare a monotonic per-vehicle
  `deviceSequence`. If a device cannot supply it, use a stable reading ID as a deterministic
  fallback and document that it is not true event ordering; persist and compare one consistent
  tie-break key for that device.
- **`receivedAt` (arrival time):** server/gateway timestamp captured on receipt. It starts the
  five-second freshness stopwatch and helps identify delayed uploads. It does not decide which
  location wins.
- **Dashboard cursor:** commit-visible order of accepted changes for the fleet. It says which
  changes a reader has covered, not which fix has the latest GPS timestamp.

Timeline example:

```text
10:03 fix recorded ── accepted as V7's current state
10:05 dashboard poll ── cursor 120
10:04 fix recorded, arrives at 10:06 ── newer than stored 10:03, accepted at cursor 121
next poll after 120 ── returns V7's 10:04 fix, cursor 121
```

Filtering changes by GPS time would miss this update: its `recordedAt=10:04` is earlier than the
dashboard's 10:05 poll time, even though it improves the stored 10:03 location and was accepted
after cursor 120. Use the cursor to find unseen accepted changes; use device event time to decide
which state is latest.

### Atomic conditional upsert

PostgreSQL can enforce the “newer only” rule in one statement. Coordinates and timestamp change
in the same write; the predicate also handles the first fix, where the insert creates the row.

```sql
INSERT INTO latest_location (
    vehicle_id, fleet_id, latitude, longitude, recorded_at, device_sequence
)
VALUES (
    :vehicle_id, :fleet_id, :latitude, :longitude, :recorded_at, :device_sequence
)
ON CONFLICT (vehicle_id) DO UPDATE
SET latitude        = EXCLUDED.latitude,
    longitude       = EXCLUDED.longitude,
    recorded_at     = EXCLUDED.recorded_at,
    device_sequence = EXCLUDED.device_sequence
WHERE (EXCLUDED.recorded_at, EXCLUDED.device_sequence)
    > (latest_location.recorded_at, latest_location.device_sequence)
RETURNING vehicle_id, fleet_id, latitude, longitude, recorded_at, device_sequence;
```

No returned row means this candidate was not newer, so do not allocate a dashboard cursor or
append a feed entry. In production, enforce vehicle identity/fleet ownership and stable reading
deduplication as well. If a device can report equal sequence values with different payloads,
quarantine that conflict rather than silently treating it as a valid next fix. This SQL variant
assumes a non-null device sequence; for a device without one, replace `device_sequence` in the
stored comparison with its stable reading-ID tie-break key rather than mixing null and sequence
ordering.

The state upsert, fleet cursor increment, and feed insert are one transaction. For example:

```text
BEGIN
  conditionally upsert the location
  if a row was returned:
    lock/update this fleet's cursor row
    insert the accepted change with that cursor
COMMIT
```

If the upsert loses the comparison, the transaction has no feed side effect. If a crash occurs
after the database commit but before the consumer checkpoint advances, replay sees the same
`(recordedAt, deviceSequence)` and the conditional upsert returns no row; it does not create a
second accepted change. If the transaction did not commit, neither the location nor feed entry is
visible and replay can safely try again. This is at-least-once input with idempotent business
effects, not exactly-once message delivery.

### Out-of-order replay without sorting the whole log

Suppose the log delivers a vehicle's `10:15` fix before its `10:10` fix:

```text
stored: 10:05
receive 10:15 → conditional update succeeds; state becomes 10:15
receive 10:10 → predicate fails; state stays 10:15; no feed row
```

The worker compares each fix against the stored high-water mark as it arrives; it does not need
to sort the complete log. A replay batch can first reduce multiple records for one vehicle to its
greatest candidate, reducing writes. A later older record still fails the same database condition.
Concurrent live and replay workers use the identical rule, so correctness does not depend on
cross-stream ordering.

The same predicate protects concurrent fixes. If `10:10` obtains the row first, it may advance
`10:05`, then `10:15` advances it again. If `10:15` obtains the row first, the waiting `10:10`
upsert rechecks the predicate and changes nothing. Either interleaving ends at `10:15`.

## 6. Replay pressure, bottlenecks, and trade-offs

### Why a mixed FIFO is not enough

A processor reading one mixed FIFO partition cannot prioritize a fresh fix it has not reached:
the live record may be behind a replay backlog. In-memory deduplication can reduce repeated
database writes, but it still has to read and traverse the backlog and may be lost on restart.

Preserve `LIVE` and `REPLAY` as independently consumable streams (or equivalent independently
scheduled partitions/consumer groups). Reserve live workers and downstream database write
capacity; let replay workers consume bounded batches and use only measured spare capacity. Apply
backpressure rather than letting an unbounded replay queue overload the shared store. The shared
conditional upsert and cursor transaction remain a common bottleneck even when worker pools are
separate.

Lag-based autoscaling helps replay drain faster when spare capacity exists, but it has startup
delay: metrics must observe lag, the scaler must decide, and new pods must start and warm up.
Keep a live baseline and reserve database headroom instead of expecting autoscaling to rescue the
first seconds of a burst. Alert on live freshness and replay age separately; a healthy total
throughput can hide a live-lane regression.

### Snapshot polling versus incremental changes

Full snapshots are reasonable for a small fleet, a low poll rate, or an early product: they are
easy to recover and have no retained per-reader cursor state. At the exercise's stated rate,
however, the snapshots alone return 200,000 entries/s, plus 400 full requests/s. Repeatedly
transferring unchanged locations wastes bandwidth and database work.

Incremental polling sends only accepted changes after a cursor, with occasional full snapshots
for recovery. Polling a full snapshot every five seconds is also too slow as the only update
mechanism for a five-second receipt-to-render target: it can consume almost the entire budget
before processing, network delivery, and rendering begin. Poll incremental changes more often
(for example, every second), stagger snapshot refreshes, and measure the extra API QPS; server
push is an alternative if the product needs it, but is not required for this design.

### Failure and bottleneck checklist

| Failure / bottleneck | Behavior and response |
| --- | --- |
| Ingestion cannot durably append | Do not acknowledge successful acceptance; gateway retries with the stable reading ID |
| Processor crashes before DB commit | Input is replayed; no state/feed transaction was committed |
| Processor crashes after DB commit, before checkpoint | Duplicate is consumed; conditional update accepts no second change |
| Replay flood shares all workers or DB capacity | Live lane has reserved processing and write headroom; replay is bounded/backpressured |
| Cursor feed retention has expired | API requires a fresh snapshot; retention is not held open by a slow reader |
| One fleet becomes a cursor-lock hotspot | Measure lock wait/transaction time; consider sharded cursor scope only with explicit multi-cursor semantics |
| Snapshot or change query is slow | Index by fleet and cursor / fleet and vehicle; profile plans and database load before scaling API pods |
| Dashboard tab is suspended or offline | Cursor may expire; reload snapshot, then resume from its returned cursor |

## 7. Proving dashboard freshness

The measured interval starts when the gateway receives a fresh fix and ends when the
corresponding marker renders in an active dashboard. Instrument each boundary with a stable
reading ID (and vehicle/fleet IDs where permitted):

1. **Gateway receipt:** record `receivedAt` and classify the reading; this starts the SLO timer.
2. **Readable state:** record the commit/visibility time and accepted cursor when the transaction
   succeeds.
3. **Polling wait:** record how long the active dashboard waits until its next poll.
4. **Response delivery:** record when the browser receives the API response containing that fix.
5. **Marker render:** the browser reports a sampled render event asynchronously after applying
   the update and the marker is actually rendered. This is the end of the user-visible measure.

Compare server-side timestamps using synchronized clocks and track clock-offset/error bounds;
use browser monotonic duration measurements for within-page poll, delivery, and render spans.
Do not subtract unsynchronized device GPS time from server receipt to score freshness. If a
sampled browser report is missing, do not count that request as a success: publish report
coverage and a conservative missing-report/failure rate alongside the percentile. Sampling and
privacy retention must be explicit, and the browser report must not block applying the marker.

Demonstrate the 99% target with a load test using the supplied live rate, replay backlogs, active
polling/snapshot traffic, reconnects, and skewed fleet sizes. Inject consumer restarts, database
latency, and replay bursts; compare receipt-to-render latency for eligible non-superseded fixes.
Report p50/p95/p99, late/missing samples, live-lane lag, replay lag, database commit/lock latency,
and the load profile. The target is not proven by a worker benchmark alone.

## 8. Compact 60-second whiteboard redraw

Draw five boxes; keep **received telemetry** and **accepted dashboard changes** visually distinct:

```text
Existing authenticated gateway
   ── fresh fixes + buffered uploads ──>
Ingest: classify LIVE / REPLAY; append, then ack
   ── durable ingress log: LIVE stream | REPLAY stream ──>
One processor: reserved LIVE workers | bounded REPLAY batches
   ── newer fix only; one transaction ──>
PostgreSQL: latest location + accepted-change feed
   <── fleet snapshot + matching cursor / changes after cursor ──>
Fleet API <── snapshot, then cursor polls ──> dashboard
```

Say one sentence while drawing: “The log protects receipt; the conditional write protects
latest-state correctness; the transaction couples state to the feed; the cursor makes snapshot
recovery safe; reserved capacity protects fresh work from replay.”

## Revision card

| Question | One-line answer |
| --- | --- |
| What makes a fix newer? | Device `recordedAt`, then the per-vehicle sequence tie-breaker; arrival time does not decide state. |
| What does a cursor promise? | A fleet-scoped position through committed, visible accepted changes; not a GPS timestamp or a pre-commit sequence maximum. |
| Where can replay delay live traffic? | Shared FIFO consumption, processor slots, database writes, and cursor-row contention; reserve live capacity and bound replay. |
| How would I demonstrate five seconds? | Measure gateway receipt through sampled browser marker render under live, replay, and dashboard load; report missing samples and p99. |

## Interviewer follow-ups

**“How can your snapshot cursor be trusted while a location is changing?”**
“The writer commits the latest row, per-fleet cursor, and feed entry in one transaction. The
snapshot reads locations and cursor from one repeatable-read view. It sees either both sides of
the commit or neither, so the next poll cannot skip the update.”

**“Why not just poll every five seconds?”**
“That already spends the full five-second target waiting for the poll, before queueing, database
work, delivery, and render. I’d refresh the snapshot less often and poll the small change feed
more frequently, then measure the incremental request cost.”

**“What if a replay worker commits and crashes before acknowledging its input?”**
“The record is delivered again. The same event-time/sequence conditional upsert returns no
accepted row on the duplicate, so it creates no second feed entry. State and feed committed
together or neither did.”

**“How would you prove the processor capacity and the freshness target?”**
“Benchmark the complete conditional-upsert-plus-feed transaction against the shared database,
then run live traffic, replay bursts, snapshots, and polls together. The 5,000 records/s per pod
is only an exercise assumption until that test establishes sustainable throughput and
receipt-to-render latency.”
