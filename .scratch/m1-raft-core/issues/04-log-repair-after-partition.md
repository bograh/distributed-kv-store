# 04: Log repair after a partition (AC-3)

**What to build:** A follower that fell behind or holds conflicting entries is brought back in line with the leader. Rejected AppendEntries replies carry a conflict index and conflict term so the leader can back up quickly rather than one entry at a time (spec section 6.2). After a partition heals, every node converges to identical state. This delivers acceptance criterion AC-3.

**Blocked by:** 03: Log replication on a healthy cluster

**Status:** ready-for-agent

- [ ] AC-3: a follower partitioned away during writes, then healed, converges to the same log and state machine contents as the rest of the cluster
- [ ] A follower with conflicting uncommitted entries from an old term has them replaced by the leader's entries
- [ ] The leader uses the conflict index and term to skip back over a whole conflicting term in one step; a test shows repair takes fewer round trips than one entry at a time
- [ ] All invariant checkers from tickets 02 and 03 pass throughout, across many seeds
