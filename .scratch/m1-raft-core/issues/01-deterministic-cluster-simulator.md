# 01: Deterministic cluster simulator

**What to build:** A simulator that runs N nodes in one process on a fake clock and an in-memory network, driven by a single seed. Tests can delay, drop, and partition messages between nodes, and crash and restart nodes. Running the same seed twice produces the exact same sequence of events, and a failing test prints its seed so the run can be replayed. Per ADR-0001, the simulator drives each node by delivering ticks and messages directly; there are no goroutines or real timers inside a node. A trivial stand-in node is enough to prove the simulator works; the real Raft core arrives in ticket 02.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] A cluster of 3 or 5 nodes can be started, advanced tick by tick, and stopped
- [ ] Messages can be delivered, delayed, dropped, or blocked by a one-way or two-way partition, per link
- [ ] A node can be crashed (loses its volatile state) and restarted (keeps whatever its log store persisted)
- [ ] Two runs with the same seed produce an identical event trace; a test asserts this
- [ ] A failing simulator test prints the seed needed to replay it
- [ ] All randomness comes from the seed; no wall-clock time is read
