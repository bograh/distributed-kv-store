# 03: Log replication on a healthy cluster

**What to build:** The leader accepts a command, appends it to its log, replicates it with AppendEntries, and marks it committed once a majority has persisted it. Every node applies committed entries in log order, exactly once, to an in-memory map state machine. The leader sends heartbeats every 50 ms, and a newly elected leader commits a no-op entry before anything else. A follower asked to accept a command rejects it with a hint naming the known leader. Commands are opaque bytes to the Raft core.

**Blocked by:** 02: Leader election

**Status:** ready-for-agent

- [ ] A command proposed to the leader is committed and applied on every node of a healthy cluster
- [ ] Entries are persisted through the log store before an AppendEntries reply is sent
- [ ] Every node applies entries in log order, each exactly once (spec invariant 6.4.5); a checker asserts this
- [ ] A checker asserts the log matching property: same index and term means identical logs up to that index (spec invariant 6.4.3)
- [ ] A leader never overwrites or deletes entries in its own log (spec invariant 6.4.2)
- [ ] A new leader commits a no-op entry at the start of its term
- [ ] A command proposed to a follower is rejected with the known leader's id as a hint
