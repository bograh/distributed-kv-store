# Distributed KV Store: Specification

Draft v0.1 · October 29, 2026 · Companion to the Architecture doc

## 1. Purpose and Scope

This document specifies the externally visible behaviour, wire formats, on-disk formats, and acceptance criteria for a replicated key-value store built from four components: a Raft consensus layer, an LSM-tree storage engine, a gateway, and a chaos proxy. The architecture doc explains how the pieces fit; this document defines what each must do.

Keywords **MUST**, **SHOULD**, and **MAY** are used in their usual RFC 2119 sense.

## 2. Terminology

| Term | Meaning |
| --- | --- |
| Node | One process holding a full replica |
| Cluster | A fixed set of 3 or 5 nodes |
| Leader | The single node accepting writes in the current term |
| Term | Monotonic election epoch |
| Committed | Persisted on a majority and safe to apply |
| Applied | Executed against the storage engine |
| Command | A client write encoded into a Raft log entry |

## 3. Functional Requirements

**Data model**

- FR-1: Keys and values are arbitrary byte strings. Keys MUST be 1 to 1,024 bytes. Values MUST be 0 to 1 MiB.
- FR-2: The store MUST support `Put`, `Get`, `Delete`, and ordered `Scan` over a key range.

**Replication and durability**

- FR-3: A write MUST be acknowledged only after it is committed and applied on the leader.
- FR-4: An acknowledged write MUST NOT be lost while a majority of nodes survive.
- FR-5: A node MUST recover its full state from disk after a crash and rejoin the cluster without operator action.

**Availability**

- FR-6: With a majority of nodes reachable, the cluster MUST elect a leader and accept writes.
- FR-7: Without a majority, the cluster MUST refuse writes rather than return incorrect results.

**Gateway**

- FR-8: The gateway MUST route writes to the current leader and retry after a redirect.
- FR-9: The gateway MUST enforce a configurable per-client rate limit.
- FR-10: The gateway SHOULD shed load when downstream latency exceeds a configured threshold.

**Fault injection**

- FR-11: The chaos proxy MUST support latency, packet drop, connection reset, and partition faults, applied per link.
- FR-12: A seeded chaos run MUST be reproducible.

## 4. Client API

Transport is HTTP/1.1 with JSON bodies. Values are Base64-encoded in JSON. A gRPC equivalent MAY be added later.

### 4.1 Endpoints

| Method | Path | Description |
| --- | --- | --- |
| PUT | `/v1/kv/{key}` | Create or overwrite a key |
| GET | `/v1/kv/{key}` | Read a key |
| DELETE | `/v1/kv/{key}` | Delete a key (idempotent) |
| GET | `/v1/scan?start=&end=&limit=` | Ordered range read, start inclusive, end exclusive |
| GET | `/v1/status` | Node role, term, leader id, commit index |

### 4.2 Request headers

| Header | Applies to | Meaning |
| --- | --- | --- |
| `X-Client-Id` | writes | Stable client identifier, used for deduplication |
| `X-Request-Seq` | writes | Strictly increasing sequence number per client |
| `X-Read-Mode` | reads | `linearizable` (default) or `stale` |

### 4.3 Responses

Successful write:

```json
{ "index": 4217, "term": 6 }
```

Successful read:

```json
{ "key": "dXNlcjox", "value": "aGVsbG8=", "index": 4217 }
```

Error body (all failures):

```json
{ "error": "NOT_LEADER", "message": "...", "leader_hint": "node2:7001" }
```

### 4.4 Status and error codes

| HTTP | Error code | When |
| --- | --- | --- |
| 200 | none | Success |
| 400 | `INVALID_KEY`, `VALUE_TOO_LARGE` | Request violates FR-1 |
| 404 | `NOT_FOUND` | Key absent or deleted |
| 307 | `NOT_LEADER` | Write sent to a follower; `leader_hint` set if known |
| 429 | `RATE_LIMITED` | Gateway limit exceeded; `Retry-After` set |
| 503 | `NO_LEADER` | Election in progress or no quorum |
| 503 | `OVERLOADED` | Gateway is shedding load |
| 504 | `COMMIT_TIMEOUT` | Write outcome unknown; client MUST retry with the same sequence number |

## 5. Consistency and Delivery Semantics

- Writes MUST be linearizable.
- `X-Read-Mode: linearizable` reads MUST reflect every write acknowledged before the read began. The leader MUST confirm leadership through a heartbeat round (read index) before serving.
- `X-Read-Mode: stale` reads MAY be served by any node and MAY return older data. The response MUST include the `index` it reflects.
- Writes are exactly-once from the client's view: the state machine MUST track the latest sequence number per client id and return the cached result for a duplicate, without re-applying it.
- A `COMMIT_TIMEOUT` means the write may or may not have been applied. Retrying with the same `X-Client-Id` and `X-Request-Seq` is always safe.

## 6. Raft Specification

### 6.1 Persistent state (fsynced before replying to any RPC)

- `currentTerm`, `votedFor`
- `log[]` entries of `(index, term, command)`

### 6.2 RPCs

**RequestVote**

| Field | Type | Notes |
| --- | --- | --- |
| term | uint64 | Candidate's term |
| candidateId | string |  |
| lastLogIndex | uint64 |  |
| lastLogTerm | uint64 |  |

Reply: `term`, `voteGranted`. A vote MUST be granted only if the candidate's log is at least as up to date as the voter's, and the voter has not voted for another candidate this term.

**AppendEntries**

| Field | Type | Notes |
| --- | --- | --- |
| term | uint64 | Leader's term |
| leaderId | string |  |
| prevLogIndex | uint64 |  |
| prevLogTerm | uint64 |  |
| entries | \[\]Entry | Empty for heartbeat |
| leaderCommit | uint64 |  |

Reply: `term`, `success`, plus `conflictIndex` and `conflictTerm` to let the leader back up quickly.

**InstallSnapshot**

| Field | Type | Notes |
| --- | --- | --- |
| term | uint64 |  |
| leaderId | string |  |
| lastIncludedIndex | uint64 |  |
| lastIncludedTerm | uint64 |  |
| data | bytes | Sent in chunks; `offset` and `done` fields control streaming |

### 6.3 Timing parameters (defaults)

| Parameter | Default | Rule |
| --- | --- | --- |
| Heartbeat interval | 50 ms | MUST be well below election timeout |
| Election timeout | 300 to 600 ms | Randomised per node per election |
| RPC timeout | 100 ms | Per call; retried on next heartbeat |
| Commit wait (client) | 2 s | Then `COMMIT_TIMEOUT` |

### 6.4 Invariants (MUST hold at all times)

1. At most one leader per term.
2. A leader never overwrites or deletes entries in its own log.
3. If two logs contain an entry with the same index and term, the logs are identical up to that index.
4. A committed entry is present in the log of every future leader.
5. Entries are applied in log order, each exactly once per node.

## 7. Storage Engine Specification

### 7.1 Write-ahead log record

```
+---------+---------+------+-----------+-----------+
| crc32   | length  | type | key_len   | key | val |
| 4 bytes | 4 bytes | 1 B  | varint    | ...       |
+---------+---------+------+-----------+-----------+
```

- `type`: `1` = put, `2` = delete (tombstone).
- A record with a bad checksum or a truncated tail MUST be treated as the end of the log; earlier records remain valid.
- Every write MUST be appended and fsynced (or covered by a documented group-commit) before it is acknowledged.

### 7.2 Memtable

- Ordered in-memory structure (skip list or balanced tree).
- Flushed when size reaches 4 MiB (configurable). A new WAL segment starts at each flush; the old one is deleted only after its SSTable is durable.

### 7.3 SSTable layout

```
[ data blocks ][ index block ][ bloom filter ][ footer ]
```

- Data blocks are about 4 KiB of sorted key-value entries.
- The index block maps the first key of each data block to its offset.
- The Bloom filter targets a 1% false-positive rate.
- The footer holds offsets to the index and filter, plus a magic number and checksum.
- SSTables are immutable. Files are named by a monotonically increasing id.

### 7.4 Read path order

Memtable, then SSTables from newest to oldest. The first match wins; a tombstone ends the search with `NOT_FOUND`.

### 7.5 Compaction (phase 3)

- Trigger: more than 4 SSTables at level 0.
- Merge sorted runs, drop shadowed versions, and drop tombstones only when no older file could contain the key.

### 7.6 Snapshots

- `Snapshot()` MUST return a consistent point-in-time image tagged with the last applied index.
- `Restore()` MUST atomically replace the store contents; a crash mid-restore MUST leave either the old or the new state, never a mix.

## 8. Command Encoding

Each Raft log entry carries a command:

| Field | Type | Notes |
| --- | --- | --- |
| op | uint8 | 1 = put, 2 = delete, 3 = no-op (new-leader barrier) |
| clientId | string | For deduplication |
| seq | uint64 | Per-client sequence |
| key | bytes |  |
| value | bytes | Empty for delete and no-op |

The state machine keeps a table `clientId -> (lastSeq, lastResult)`. This table MUST be included in snapshots.

## 9. Gateway Specification

### 9.1 Rate limiting

| Algorithm | Config |
| --- | --- |
| Token bucket | `capacity`, `refill_per_sec` |
| Sliding window | `window`, `max_requests` |
| Leaky bucket | `rate_per_sec`, `queue_size` |

- Limits are keyed by client id (falling back to source IP).
- With Redis configured, counters MUST be shared across gateway instances. If Redis is unreachable, the gateway SHOULD fail open and log loudly.

### 9.2 Load shedding

- Track an exponentially weighted moving average of downstream latency and the in-flight request count.
- When p95 latency exceeds `shed_latency_ms` or in-flight exceeds `max_inflight`, reject new requests with `503 OVERLOADED` and a `Retry-After` header.
- Health checks and `/v1/status` MUST bypass shedding.

### 9.3 Leader routing

- Cache the last known leader. On `NOT_LEADER`, follow `leader_hint` once; if absent, probe nodes' `/v1/status`.
- Retry budget: at most 3 redirects or probes per request, with jittered backoff.

## 10. Chaos Proxy Specification

A TCP proxy with one listener per protected link.

### 10.1 Faults

| Fault | Parameters |
| --- | --- |
| `latency` | `base_ms`, `jitter_ms` |
| `drop` | `probability` (0 to 1) |
| `reset` | `after_bytes` or `probability` |
| `partition` | `direction`: `both`, `a_to_b`, `b_to_a` |
| `bandwidth` | `bytes_per_sec` |

### 10.2 Control interface

```
chaosctl add    --link node1-node2 --fault latency --base-ms 200 --jitter-ms 50
chaosctl add    --link node2-node3 --fault partition --direction both
chaosctl clear  --link node1-node2
chaosctl list
chaosctl seed   42
```

- All randomness MUST derive from the configured seed.
- Fault changes MUST take effect on established connections, not only new ones.

## 11. Configuration

| Key | Default | Component |
| --- | --- | --- |
| `node.id` | required | Node |
| `node.peers` | required | Node |
| `node.data_dir` | `./data` | Node |
| `raft.election_timeout_ms` | `300-600` | Raft |
| `raft.heartbeat_ms` | `50` | Raft |
| `raft.snapshot_threshold` | `10000` entries | Raft |
| `storage.memtable_bytes` | `4194304` | Storage |
| `storage.bloom_fp_rate` | `0.01` | Storage |
| `gateway.limiter` | `token_bucket` | Gateway |
| `gateway.shed_latency_ms` | `500` | Gateway |
| `gateway.max_inflight` | `1000` | Gateway |
| `gateway.redis_url` | unset | Gateway |

## 12. Observability

**Metrics**

- `raft_term`, `raft_is_leader`, `raft_commit_index`, `raft_applied_index`
- `raft_leader_changes_total`, `raft_election_duration_seconds`
- `kv_request_duration_seconds` (by operation and read mode)
- `kv_requests_total` (by operation and result code)
- `storage_memtable_bytes`, `storage_sstable_count`, `storage_flush_duration_seconds`
- `gateway_rate_limited_total`, `gateway_shed_total`, `gateway_redirects_total`

**Logs:** structured JSON with `node_id`, `term`, `role`, and `request_id` on every line. State transitions (role changes, snapshots, flushes) MUST be logged at info level.

## 13. Non-Functional Targets

Targets for a 3-node cluster on one development machine, intended as sanity checks rather than benchmarks.

| Target | Value |
| --- | --- |
| Leader election after leader crash | under 2 s |
| Write latency, p50 (no faults) | under 20 ms |
| Sustained write throughput | at least 1,000 ops/s |
| Node restart to caught up (10k entries) | under 5 s |
| Linearizability violations in chaos runs | zero |

## 14. Acceptance Criteria

| ID | Scenario | Pass condition |
| --- | --- | --- |
| AC-1 | Write then read on a healthy cluster | Value returned; `index` is monotonic |
| AC-2 | Kill the leader during a write load | New leader elected; no acknowledged write missing afterwards |
| AC-3 | Partition one follower away, then heal | Follower converges to identical state |
| AC-4 | Partition the leader into the minority | Minority rejects writes; majority elects a new leader |
| AC-5 | Kill a majority | Writes fail with `NO_LEADER`; no wrong reads |
| AC-6 | Restart all nodes at once | State fully recovered from disk |
| AC-7 | Retry a write with the same client id and seq | Applied exactly once |
| AC-8 | Kill the storage engine mid-flush | WAL replay restores all acknowledged writes |
| AC-9 | Lagging follower after log compaction | Catches up via snapshot |
| AC-10 | Burst traffic above the rate limit | Excess requests receive 429; others unaffected |
| AC-11 | Downstream latency injected above threshold | Gateway sheds with 503; recovers when latency drops |
| AC-12 | 5-minute chaos run with seeded faults | Recorded history passes the linearizability checker |

## 15. Milestones and Definition of Done

| Milestone | Done when |
| --- | --- |
| M1: Raft core | Election and replication pass AC-2 and AC-3 on the in-memory transport |
| M2: Storage engine | WAL replay and flush pass AC-8; Bloom filter verified |
| M3: Gateway | Two limiters and shedding pass AC-10 and AC-11 |
| M4: Chaos proxy | All faults in section 10 work and are reproducible from a seed |
| M5: Integration | AC-1 through AC-7 pass on the combined system |
| M6: Hardening | AC-9 and AC-12 pass; metrics from section 12 exposed |

## 16. Open Items

- Group commit versus fsync-per-write for the WAL, and the throughput target that follows from the choice.
- Whether `Scan` needs linearizable semantics in v1 or only stale mode.
- Bounded growth of the client dedup table (expire clients after a configured idle period).
- Whether the HTTP API is enough, or gRPC should be the primary client transport.

