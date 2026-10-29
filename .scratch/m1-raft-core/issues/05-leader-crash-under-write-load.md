# 05: Leader crash under write load (AC-2)

**What to build:** Killing the leader while clients are writing never loses an acknowledged write. A node grants its vote only to a candidate whose log is at least as up to date as its own (spec section 6.2). A leader only counts replicas of entries from its own current term when advancing the commit index. A crashed node loses its volatile state but keeps what its log store persisted, and on restart it rejoins and catches up. This delivers acceptance criterion AC-2 and, together with ticket 04, completes M1.

**Blocked by:** 03: Log replication on a healthy cluster

**Status:** ready-for-agent

- [ ] AC-2: under a steady write load, crashing the leader leads to a new leader, and every write acknowledged before or after the crash is present on all surviving nodes, across many seeds
- [ ] A candidate with a less up-to-date log cannot win an election; a test constructs this case directly
- [ ] An entry from an earlier term is never marked committed by counting replicas alone (Raft paper, figure 8 scenario); a test reproduces the scenario
- [ ] A committed entry is present in the log of every later leader (spec invariant 6.4.4); a checker asserts this
- [ ] A crashed and restarted node rejoins and catches up to the leader
