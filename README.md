# Distributed KV Store

A fault-tolerant, replicated key-value database written in Go.

It combines four components:

- **Raft** for consensus and replication
- **LSM-tree storage engine** as the replicated state machine
- **Gateway** for rate limiting, load shedding, and leader routing
- **Chaos proxy** for fault injection and verification

## Status

Design phase. No code yet.

## Docs

- [Architecture](docs/architecture.md): how the pieces fit together
- [Specification](docs/spec.md): required behaviour, formats, and acceptance criteria
