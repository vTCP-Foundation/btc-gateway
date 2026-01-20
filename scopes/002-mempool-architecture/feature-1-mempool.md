# Feature: Mempool

## Discovery

### Status: ready

### Requirements:

- [ ] Thread-safe in-memory data structure to store pending transactions
- [ ] FIFO ordering - transactions retrieved in order they were added
- [ ] Add transaction to mempool (after validation passes)
- [ ] Remove transactions when included in a committed block
- [ ] Query mempool for pending transactions (for block builder)
- [ ] Get mempool size/stats for monitoring
- [ ] Handle concurrent access from REST API, gossip handler, and block builder

### Metrics:

- [ ] Mempool operations (add/remove) complete in <1ms under normal load
- [ ] No race conditions under concurrent access (verified by race detector)

### Clarification Q&A:

#### Sector 1: Functional Requirements

**Q1:** Should the mempool maintain transaction ordering (FIFO) or is unordered retrieval acceptable for block building?
**A1:** FIFO ordering | **STATUS:** ANSWERED

#### Sector 2: Non-Functional Requirements

**Q2:** What is the expected maximum mempool size?
**A2:** Out of scope for this version - no size limits or eviction | **STATUS:** ANSWERED

**Q3:** Should the mempool persist across node restarts or is in-memory only acceptable for this scope?
**A3:** In-memory only for this scope | **STATUS:** ANSWERED

---

## Arch

### Status:

ready

### PRDs:

- [PRD-002-002: Mempool and TX Validation](../../development/docs/arch/prds/prd-002-002-mempool-validation.md)

### ADRs:

- [ADR-001: Mempool Architecture](../../development/docs/arch/adrs/001-adr-mempool-architecture.md)

---

## Development

### Status:

pending

---

## Demo

### Status:

pending
