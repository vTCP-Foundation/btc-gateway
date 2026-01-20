# Feature: TX Validation

## Discovery

### Status: ready

### Requirements:

- [ ] Reject duplicate transactions (same TX hash already in mempool)
- [ ] Check CommittedTxStore for already-committed TX hashes (TiKV-backed)
- [ ] Validate transaction nonce against sender's account state (per-sender sequential nonces)
- [ ] Signature verification included in this scope
- [ ] Basic sanity checks (valid signature, non-empty payload)
- [ ] Return clear error codes/messages for rejected transactions
- [ ] Validation must happen before mempool admission and before gossip relay

### Metrics:

- [ ] Validation completes in <10ms per transaction (includes CommittedTxStore lookup)
- [ ] 100% of duplicate transactions rejected (mempool + committed)
- [ ] 100% of invalid nonce transactions rejected
- [ ] 100% of invalid signatures rejected
- [ ] Clear error responses for all rejection reasons

### Clarification Q&A:

#### Sector 1: Functional Requirements

**Q1:** What is the nonce model - per-sender sequential nonces (Ethereum-style) or global sequence numbers?
**A1:** Per-sender sequential nonces (Ethereum-style). Requires Account Model (Feature 5) | **STATUS:** ANSWERED

**Q2:** Should we maintain a "recently committed" TX cache to reject duplicates that were already processed?
**A2:** Use CommittedTxStore port (TiKV-backed). Adapter implementation can add caching if needed | **STATUS:** ANSWERED

**Q3:** Is signature verification part of this scope or handled elsewhere?
**A3:** Yes, signature verification is in scope | **STATUS:** ANSWERED

---

## Arch

### Status:

ready

### PRDs:

- [PRD-002-002: Mempool and TX Validation](../../development/docs/arch/prds/prd-002-002-mempool-validation.md)

### ADRs:

- [ADR-004: TX Validation Pipeline](../../development/docs/arch/adrs/004-adr-tx-validation-pipeline.md)

---

## Development

### Status:

pending

---

## Demo

### Status:

pending
