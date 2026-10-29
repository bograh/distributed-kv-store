# 02: Leader election

**What to build:** A cluster of 3 or 5 nodes elects exactly one leader per term. Election timeouts are randomised per node per election in the 300 to 600 ms range (spec section 6.3). A node persists its current term and voted-for through the log store before replying to any RequestVote. When the leader is crashed, the remaining majority elects a new leader. The log store is in-memory for M1 (see the architecture doc, section 4.1). The voting rule about log up-to-dateness is covered in ticket 05, once logs have entries.

**Blocked by:** 01: Deterministic cluster simulator

**Status:** ready-for-agent

- [ ] A healthy 3-node and 5-node cluster elects a single leader within the election timeout range, across many seeds
- [ ] A checker asserts at most one leader per term on every simulator run (spec invariant 6.4.1)
- [ ] A node grants at most one vote per term, and a node that sees a higher term steps down to follower
- [ ] Current term and voted-for are saved before any RequestVote reply is sent
- [ ] Crashing the leader leads to a new leader being elected by the remaining majority
- [ ] Without a majority, no node becomes leader
