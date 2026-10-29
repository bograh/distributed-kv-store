# Distributed KV Store: Architecture

Draft v0.1 · October 29, 2026

## 1. Overview

A fault-tolerant, replicated key-value database written in Go. It combines four independently built components into one system:

- **Raft** for consensus and replication
- **An LSM-tree storage engine** as the replicated state machine
- **A gateway** for rate limiting, load shedding, and leader routing
- **A chaos proxy** for fault injection and verification

Each component is first built and tested standalone over a weekend, then integrated behind the interfaces defined here.

## 2. Goals and Non-Goals

**Goals**

- Linearizable writes that survive the loss of a minority of nodes.
- No acknowledged write is ever lost, even across leader crashes.
- Every component is testable in isolation using fakes of its neighbours.
- Failures are injectable and reproducible, not just theorised.

**Non-goals (v1)**

- Sharding across multiple Raft groups.
- Dynamic cluster membership changes.
- SQL, secondary indexes, or transactions.
- Production-grade performance tuning.

## 3. System Architecture

```
                    Clients
                       |
               +---------------+
               |    Gateway    |  rate limit, shed load,
               |               |  route to leader
               +-------+-------+
                       |
          +------------+------------+
          |            |            |
      +---+---+    +---+---+    +---+---+
      | Node1 |    | Node2 |    | Node3 |
      |-------|    |-------|    |-------|
      | API   |    | API   |    | API   |
      | Raft  |<-->| Raft  |<-->| Raft  |   peer traffic goes
      | LSM   |    | LSM   |    | LSM   |   through chaos proxies
      +-------+    +-------+    +-------+
```

Every node runs the same binary and holds a full replica. One node is leader at a time; the others are followers.

## 4. Components

### 4.1 Raft Layer

Responsible for leader election, log replication, and commit ordering.

- Persistent state: current term, voted-for, and the log (stored via the same WAL machinery as the storage engine, or a separate file). M1 uses an in-memory `LogStore`; the choice is made after M2 (see section 12).
- Volatile state: commit index, last applied, and per-follower next/match index on the leader.
- Committed entries are handed to the state machine in order, exactly once.
- Followers redirect or reject client writes with a hint pointing at the known leader.
- The core is single-threaded and deterministic: it advances on ticks and incoming messages and returns messages to send and entries to apply. A node driver connects it to a real clock, `Transport`, and `LogStore` (ADR-0001).

### 4.2 Storage Engine (LSM-tree)

The state machine that Raft applies committed entries to.

- **Write path:** append to local WAL, then insert into the memtable.
- **Flush:** when the memtable reaches a size threshold, write it as an immutable sorted SSTable.
- **Read path:** memtable, then SSTables from newest to oldest, skipping files via a Bloom filter.
- **Compaction:** merge SSTables to drop overwritten keys and tombstones (stretch goal for the first version).
- **Snapshots:** produce and restore a consistent point-in-time image for Raft log compaction and for bringing lagging nodes up to date.

### 4.3 Gateway

A reverse proxy in front of the cluster.

- Pluggable rate limiters: token bucket, sliding window, leaky bucket.
- Distributed counters in Redis, so multiple gateway instances share limits.
- Load shedding: reject early with `429` or `503` when downstream latency or queue depth crosses a threshold.
- Leader discovery: caches the current leader and retries on redirect hints.

### 4.4 Chaos Proxy

A TCP proxy placed on links between nodes, and optionally between the gateway and nodes.

- Faults: added latency and jitter, packet drops, connection resets, one-way and two-way partitions.
- Controlled from a CLI or a small HTTP API, so tests can script scenarios.
- Deterministic mode: seeded randomness so a failing run can be replayed.

## 5. Key Interfaces

These boundaries are what make the weekend builds composable. Define them first.

```go
// StateMachine is what Raft applies committed entries to.
type StateMachine interface {
    Apply(index uint64, cmd []byte) (result []byte, err error)
    Snapshot() (io.ReadCloser, error)
    Restore(r io.Reader) error
}

// Transport carries Raft messages between peers. Used by the node driver,
// not the Raft core (ADR-0001). Implementations: gRPC, chaos-wrapped.
// The simulator delivers messages to the core directly.
type Transport interface {
    Send(to NodeID, msg Message) error
    Recv() <-chan Message
    Close() error
}

// Store is the storage engine's public API.
type Store interface {
    Get(key []byte) ([]byte, error)
    Put(key, value []byte) error
    Delete(key []byte) error
    Scan(start, end []byte) Iterator
    Snapshot() (io.ReadCloser, error)
    Restore(r io.Reader) error
}

// LogStore persists Raft's log and hard state.
type LogStore interface {
    Append(entries []Entry) error
    Entries(lo, hi uint64) ([]Entry, error)
    TruncateAfter(index uint64) error
    SaveState(term uint64, votedFor NodeID) error
    LoadState() (term uint64, votedFor NodeID, err error)
}
```

The adapter that wraps `Store` as a `StateMachine` is a thin layer: decode the command, call `Put` or `Delete`, return the result.

## 6. Data Flow

### 6.1 Write

1. Client sends `PUT k v` to the gateway.
2. Gateway applies rate limiting and forwards to the believed leader.
3. The leader appends the command to its log and replicates to followers.
4. Once a majority has persisted the entry, the leader advances the commit index.
5. Each node applies the entry to its storage engine in log order.
6. The leader replies to the client after applying locally.

A non-leader replies with a redirect; the gateway updates its leader cache and retries.

### 6.2 Read

Two modes, selectable per request:

- **Linearizable (default):** the leader confirms it still holds leadership (read-index via a heartbeat round) before serving from its store.
- **Stale:** any node serves from its local store immediately. Faster, but may return old data.

The contrast between these two is a direct, measurable demonstration of the consistency versus latency tradeoff.

### 6.3 Recovery

- **Follower restart:** replays its WAL, rejoins, and catches up from the leader's log.
- **Far-behind follower:** if the needed log prefix was compacted, the leader sends a snapshot, then the remaining entries.
- **Leader crash:** followers time out, a new election runs, and the new leader continues from the committed prefix.

## 7. Failure Model

| Failure | Expected behaviour |
| --- | --- |
| Minority of nodes crash | Cluster stays available; writes continue |
| Leader crash | Brief unavailability, then a new leader; no acknowledged write lost |
| Majority crash | Writes unavailable; no incorrect results served |
| Network partition (minority side) | Minority cannot commit; it steps down or stalls |
| Network partition (majority side) | Elects a leader and continues |
| Message loss, delay, reordering | Tolerated by Raft's retry and term logic |
| Disk write crash mid-flush | WAL replay restores a consistent store |

**Out of scope:** Byzantine faults, silent disk corruption, clock-based correctness guarantees.

## 8. Testing Strategy

Tests describe behaviour, not internals, so they survive refactors.

1. **Unit tests** for each component against its interface, using fakes (in-memory transport, in-memory store).
2. **Deterministic cluster simulation:** run N nodes in one process on a fake clock and fake network, with seeded fault schedules. Failures replay exactly from the seed.
3. **Integration tests** over real sockets with the chaos proxy: kill the leader, partition the network, add latency.
4. **Linearizability checking:** record every client operation (start time, end time, result) during chaos runs, then verify the history is linearizable with a checker such as Porcupine.
5. **Crash-recovery tests** for the storage engine: kill the process at random points and verify WAL replay.
6. **Load tests** for the gateway: bursty traffic against each limiter algorithm, plotted side by side.

Headline invariants to assert in every chaos run:

- At most one leader per term.
- Committed entries are never lost or reordered.
- All nodes eventually converge to identical state.

## 9. Repository Layout

One Go module, so integration never involves cross-repo friction.

```
/cmd
  /node        cluster node binary
  /gateway     gateway binary
  /chaosctl    chaos proxy CLI
/raft          consensus, log store, transport interface
/storage       WAL, memtable, SSTable, bloom filter, compaction
/gateway       limiters, proxy, leader cache
/chaos         fault-injecting TCP proxy
/sim           deterministic cluster simulator
/internal      shared types, config, logging
/docs          this document, ADRs
/test          integration and linearizability tests
```

## 10. Build Plan

**Phase 1: standalone weekend builds**

- Raft with an in-memory map as the state machine, tested in the deterministic simulator.
- Storage engine with WAL, memtable, SSTables, and Bloom filters, tested standalone.
- Gateway with at least two limiter algorithms and a load-test script.
- Chaos proxy with latency, drop, and reset faults.

**Phase 2: integration**

1. Replace the in-memory map with the storage engine via the `StateMachine` adapter.
2. Add the node driver over a gRPC `Transport`, then wrap it with the chaos proxy.
3. Put the gateway in front, with leader discovery and redirects.
4. Add the recording client and linearizability checks to the chaos test suite.

**Phase 3: hardening**

- Raft log compaction using storage snapshots.
- Snapshot-based catch-up for lagging followers.
- Compaction in the LSM engine.
- Metrics and a small dashboard (leader changes, commit latency, rejected requests).

## 11. Extensions

- Leader leases for faster linearizable reads.
- Cluster membership changes (single-server changes first).
- Sharding the keyspace across multiple Raft groups, with a routing layer.
- Pre-vote and leadership transfer to reduce disruption.
- Range scans with consistent iterators.

## 12. Open Questions

- Should Raft's log and the LSM WAL share one implementation, or stay separate? Sharing is less code; separating keeps the layers independent.
- Is gRPC the right peer transport, or is a simpler custom framing over TCP enough for this project?
- How should client request deduplication work, so retries after a leader crash don't apply a write twice? (Likely client IDs plus sequence numbers tracked in the state machine.)
- What is the target scale for the gateway tests, and does it justify Redis, or is in-process state enough for v1?

