# Single-threaded Raft core

The Raft core is a deterministic state machine with no goroutines, timers, or I/O: it advances on `Tick()` and on incoming messages, and returns the messages to send and the entries to apply. We chose this so the `/sim` simulator can replay any run exactly from its seed, which goroutines and real timers make impossible. The cost is a small driver that connects the core to a real clock, `Transport`, and `LogStore` for M5.

## Considered Options

- **Goroutines inside Raft, reading from `Transport.Recv()`**: the shape the first architecture draft assumed. Rejected because scheduling order changes between runs, so a seeded failure cannot be replayed.
