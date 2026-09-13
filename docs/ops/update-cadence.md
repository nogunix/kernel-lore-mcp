# Ops — update cadence

**See [`update-frequency.md`](./update-frequency.md) for the
authoritative policy doc + cost analysis.** This file documents the
per-stage cadence; the policy file documents the *why*.

## Pull cadence (lore → disk)

- `klmcp-sync.timer` fires every **5 minutes** and launches the
  one-shot `kernel-lore-sync` writer.
- lore.kernel.org itself trails vger by 1–5 minutes; our tick adds
  at most 5 min of jitter; ingest adds <1 min. End-to-end p50 ~5 min,
  p95 ~11 min.
- Self-hosters can override the timer cadence, but should also set
  `KLMCP_GROKMIRROR_INTERVAL_SECONDS` in the server env so
  `/status` and `/metrics` freshness math matches the real timer.
  Hosted instance runs the 300 s default by policy.

## Ingestion cadence (disk → indices)

- `kernel-lore-sync` does manifest fetch, shard fetch, ingest, and
  generation bump in one process under one writer lock.
- Single-writer invariant: sync acquires an exclusive `flock` on
  `state/writer.lock` (`src/state.rs::acquire_writer_lock`). A
  racing sync returns fast with "another writer is already
  running"; no deadlocks, no corruption.
- Cost of one tick with ~17 new messages: ~200–500 ms of one vCPU.
  Idle ticks (no changed shards) cost ~50 ms on disk stat alone.

## Index swap

After ingestion commits:
1. Metadata tier writes a new Parquet manifest file.
2. Trigram tier writes a new segment directory.
3. If `--with-over` is enabled, `over.db` is updated incrementally.
4. If explicit inline rebuild flags are enabled, tid/path-vocab/BM25
   rebuild and commit under the same writer lock.
5. Our index reader calls `.reload()` at next request boundary
   (not mid-query).

No mid-flight inconsistency — each running query sees one snapshot
start-to-finish.

## Freshness surface

`kernel-lore-mcp status --data-dir ...` and the HTTP `/status` route
return:
```json
{
  "service": "kernel-lore-mcp",
  "version": "0.3.5",
  "generation": 5,
  "last_ingest_utc": "2026-04-14T19:41:23Z",
  "last_ingest_age_seconds": 42,
  "configured_interval_seconds": 300,
  "freshness_ok": true,
  "writer_lock_present": false,
  "sync_active": false,
  "capabilities": {
    "metadata_ready": true,
    "over_db_ready": true,
    "bm25_ready": true
  }
}
```

Add `?per_list=1` on the HTTP route when you need shard-by-shard
details. During a live sync, status also includes the current stage
from `state/sync.json`.

## Reindex cadence

`kernel-lore-sync` defers `tid`, `path_vocab`, and BM25 on every tick,
so these tiers need their own timers or they drift behind the metadata
tier that keeps moving underneath them. Rebuilds read the local
compressed store — nothing is refetched from lore.

- `klmcp-reindex.timer` fires **daily at 04:30 local** and runs
  `kernel-lore-reindex --all`.
- `klmcp-tid.timer` fires **hourly** and runs
  `kernel-lore-reindex --tier tid`.
- Plus on-demand whenever the schema changes.
- Documented in [`../indexing/compressed-store.md`](../indexing/compressed-store.md).

### Why `tid` gets its own hourly timer

`lore_thread` resolves a thread with a single indexed `scan_eq(Tid)`
against `over.db`. Sync writes rows with `tid` NULL, and until a rebuild
backfills the column the tool falls back to a BFS over the whole metadata
tier — correct, but on a real corpus it exceeds the server's wall-clock
cap and the call fails outright:

```
[query_timeout] query exceeded the 5000 ms wall-clock cap
```

Point lookups and subject scans keep working throughout, so the failure
reads like a broken index rather than staleness, and it self-heals at
04:30 only to come back as the day's mail lands. On a 17.6M-message
corpus that meant thread queries were broken against same-day mail for
most of the working day.

Backfilling `tid` alone is cheap enough to run hourly — measured on a
7.25M-row corpus, 2m38s warm / 5m22s cold, 6.2 GB peak RSS — while a
full `--all` run is tens of minutes because of BM25. `path_vocab` and
BM25 stay on the daily timer: being a few generations stale there
degrades gracefully instead of failing.

### Writer-lock contention between the timers

All three units take the same exclusive `flock` on `state/writer.lock`,
and a run that lands on a held lock exits 1 — which systemd records as a
unit failure, burying real faults in the journal. Each unit therefore
carries an `ExecCondition` that skips the run when a lock holder is
active, so systemd logs a condition miss instead:

- `klmcp-sync` skips under `klmcp-reindex` and `klmcp-tid`.
- `klmcp-tid` skips under `klmcp-sync` and `klmcp-reindex` (`--all`
  rebuilds `tid` itself, so skipping under it loses nothing).
- `klmcp-reindex` skips under `klmcp-sync`.

Match on `ActiveState`, not `systemctl is-active --quiet`: these units
are `Type=oneshot`, so while one runs its state is `activating`, never
`active`. `is-active --quiet` exits non-zero for `activating`, so a
negated `is-active` guard reads that as "idle, go ahead" and walks
straight into the held lock — the exact window the guard exists to
cover. Treat anything but a settled `inactive`/`failed` as taken.

`klmcp-reindex` restarts `klmcp-mcp` when it finishes, because tantivy
may hold a cached BM25 reader until the process restarts. `klmcp-tid`
deliberately does not: `tid` is read out of `over.db` per query and a
running server picks the backfill up as-is, so an hourly restart would
drop live MCP sessions for nothing.

## Manifest re-fetch

`manifest.js.gz` is fetched on every sync tick. If a shard vanishes
from the manifest (lore occasionally retires shards), our state
file keeps its last-indexed oid but we stop adding to it. We don't
purge existing data.
