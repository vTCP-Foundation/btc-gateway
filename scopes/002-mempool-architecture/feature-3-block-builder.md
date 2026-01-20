# Feature: Block Builder

## Discovery

### Status: ready

### Requirements:

- [ ] Block building triggered by consensus view change (when node gains leader status)
- [ ] Propose empty blocks when no transactions pending (for liveness)
- [ ] Batch multiple transactions into a single block
- [ ] Maximum block size: 128 MB excluding signatures
- [ ] Propose block via ConsensusProposer port (NodeProposer adapter wraps HotStuff Node)
- [ ] Clear proposed transactions from mempool after successful block commit
- [ ] Handle leadership changes (stop building when no longer leader)
- [ ] Leader detection via consensus module (architect to analyze existing API or propose modifications)

### Metrics:

- [ ] Block building latency <100ms from leadership gain to propose
- [ ] Block size respects 128 MB limit (excluding signatures)
- [ ] Leader correctly stops proposing when leadership is lost
- [ ] Empty blocks proposed for liveness when mempool is empty

### Clarification Q&A:

#### Sector 1: Functional Requirements

**Q1:** What triggers block building - time interval, TX count threshold, or both?
**A1:** Consensus view change (when node gains leader status) | **STATUS:** ANSWERED

**Q2:** Should empty blocks be proposed when no transactions are pending (for liveness) or only propose when TXs exist?
**A2:** Yes, propose empty blocks for liveness | **STATUS:** ANSWERED

**Q3:** How does the block builder detect it is the current leader? Is there an existing API in the consensus module?
**A3:** See consensus implementation. Architect to analyze and propose modifications if needed | **STATUS:** ANSWERED

#### Sector 2: Non-Functional Requirements

**Q4:** What is the maximum block size (in bytes or TX count)?
**A4:** 128 MB excluding signatures | **STATUS:** ANSWERED

---

## Arch

### Status:

ready

### PRDs:

- [PRD-002-004: Block Builder](../../development/docs/arch/prds/prd-002-004-block-builder.md)

### ADRs:

- [ADR-003: Block Builder](../../development/docs/arch/adrs/003-adr-block-builder.md)

---

## Development

### Status:

pending

---

## Demo

### Status:

pending
