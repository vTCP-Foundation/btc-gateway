# Feature: TX Gossip

## Discovery

### Status: ready

### Requirements:

- [ ] Subscribe to a dedicated libp2p pubsub topic for transaction propagation
- [ ] Broadcast new local transactions to all peers
- [ ] Receive transactions from peers and add to local mempool (after validation)
- [ ] Avoid re-broadcasting transactions already in mempool (prevent loops)
- [ ] Handle peer disconnection/reconnection gracefully

### Metrics:

- [ ] Transaction propagates to all connected peers within 2 seconds
- [ ] No duplicate transaction broadcasts for same TX
- [ ] Gossip handler processes incoming TXs without blocking

### Clarification Q&A:

#### Sector 1: Functional Requirements

**Q1:** Should we use libp2p GossipSub (existing in codebase) or implement a simpler flooding protocol?
**A1:** Architect decides based on codebase analysis | **STATUS:** ANSWERED

**Q2:** What serialization format for gossiped transactions - protobuf, JSON, or the existing `Transaction.Serialize()` method?
**A2:** Architect decides based on codebase analysis | **STATUS:** ANSWERED

#### Sector 2: Non-Functional Requirements

**Q3:** Should there be rate limiting on incoming gossiped transactions to prevent spam?
**A3:** Out of scope for this implementation | **STATUS:** ANSWERED

---

## Arch

### Status:

ready

### PRDs:

- [PRD-002-003: TX Gossip](../../development/docs/arch/prds/prd-002-003-tx-gossip.md)

### ADRs:

- [ADR-002: TX Gossip Protocol](../../development/docs/arch/adrs/002-adr-tx-gossip-protocol.md)

---

## Development

### Status:

pending

---

## Demo

### Status:

pending
