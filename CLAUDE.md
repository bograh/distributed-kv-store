## Project

A fault-tolerant, replicated key-value store in Go. Four components in one module:

- **raft**: consensus, log replication, leader election
- **storage**: LSM-tree engine (WAL, memtable, SSTables, Bloom filters). This is the Raft state machine.
- **gateway**: reverse proxy with rate limiting, load shedding, and leader routing
- **chaos**: TCP fault-injection proxy

Design docs are in `/docs`: `architecture.md` and `spec.md`. Read the relevant section before changing a component.

## Layout

```
/cmd         binaries (node, gateway, chaosctl)
/raft        consensus, log store, transport interface
/storage     WAL, memtable, SSTable, bloom filter, compaction
/gateway     limiters, proxy, leader cache
/chaos       fault-injecting proxy
/sim         deterministic cluster simulator
/internal    shared types, config, logging
/test        integration and linearizability tests
/docs        architecture, spec, ADRs
```

## Commands

```
go build ./...
go test -race ./...
go test ./test/... -tags=integration
go vet ./... && gofmt -l .      # gofmt output must be empty
```

## Clean Code Principles

### YAGNI: build only what is needed now
- Implement the current milestone, not the next one. Do not add hooks, options, or abstractions "for later."
- Features listed under Extensions or Non-goals in the docs are off limits unless asked.
- No config flags, interfaces, or parameters without a current caller.
- Delete dead code instead of commenting it out. Git remembers.

### DRY: one source of truth, but not at any cost
- Do not duplicate logic, constants, or encoding rules. Extract once the same knowledge appears a third time.
- Prefer a little duplication over a wrong abstraction. If two pieces of code look alike but change for different reasons, keep them separate.
- Wire formats, error codes, and defaults are defined in one place and referenced everywhere else.

### KISS: the simplest thing that is correct
- Choose the boring solution. Avoid clever tricks, reflection, and generics unless they remove real complexity.
- Prefer the standard library and plain structs and functions over frameworks and patterns.
- If an explanation needs a diagram, simplify the code first.

### SOLID, the Go-friendly parts
- **Single responsibility:** each package and file has one reason to change.
- **Interfaces belong to the consumer.** Define small interfaces (one to three methods) where they are used, not next to the implementation.
- **Depend on interfaces at boundaries:** `StateMachine`, `Transport`, `Store`, `LogStore`. Use concrete types everywhere else.
- Do not create an interface with only one implementation unless a test or a boundary needs it.

### Functions and naming
- Functions do one thing and fit on one screen. If you need a comment to explain a block, extract it into a named function.
- Names reveal intent: `commitIndex`, not `ci`. No abbreviations beyond common ones (`ctx`, `err`, `idx`).
- Keep nesting shallow. Use early returns and guard clauses.
- Avoid boolean parameters; use two functions or a named option type.
- Limit parameters to about four. Beyond that, group them in a struct.

### Comments
- Code says what; comments say why. Explain non-obvious decisions, Raft paper references, and invariants.
- No comments that restate the code. Fix unclear code instead of explaining it.
- Keep exported identifiers documented in standard Go doc-comment style.

### Errors and state
- Handle every error. Wrap with `fmt.Errorf("doing x: %w", err)`. Never swallow errors silently.
- No panics outside `main` and true invariant violations.
- No global mutable state. Inject clocks, randomness, and transports.
- Pass `context.Context` as the first argument to anything that blocks or does I/O.

### Concurrency
- Share memory by communicating where it is clearer; otherwise guard state with one mutex and document what it protects.
- Every goroutine has an owner and a clear shutdown path. No fire-and-forget goroutines.
- Always run tests with `-race`.

## Testing

- Test behaviour, not internals: "kill the leader, a new one is elected, no committed write is lost."
- Raft tests use the fake clock and in-memory transport in `/sim`, with seeded randomness. Print the seed on failure so it can be replayed.
- Table-driven tests for pure logic. One clear assertion per case.
- Every bug fix gets a regression test.
- Storage changes need a crash-recovery test.

## Correctness Rules (never break)

- Raft persistent state (`currentTerm`, `votedFor`, log) is fsynced before replying to any RPC.
- An acknowledged write is never lost or reordered.
- Entries are applied in log order, exactly once per node.
- Duplicate writes (same `clientId` and `seq`) return the cached result and are never re-applied.
- Reads are linearizable by default; stale reads are opt-in.

## Working Style

- Small, focused changes. One concern per commit, with a clear message.
- Refactor only when it serves the current task, and keep refactors separate from behaviour changes.
- Leave the code cleaner than you found it, within the scope of the task.
- If the spec is ambiguous or wrong, say so and propose a change instead of guessing.
- Before finishing: `go test -race ./...`, `go vet ./...`, and `gofmt -l .` must all be clean.

## Agent skills

### Issue tracker

Issues and specs are local markdown files under `.scratch/<feature>/`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`), recorded as a `Status:` line in each issue file. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Current Status

- [ ] M1: Raft core
- [ ] M2: Storage engine
- [ ] M3: Gateway
- [ ] M4: Chaos proxy
- [ ] M5: Integration
- [ ] M6: Hardening
