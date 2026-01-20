# Feature: Account Model

## Discovery

### Status: ready

### Requirements:

- [ ] Account entity with: address, nonce, balance
- [ ] Store account state in TikV (address → {nonce, balance})
- [ ] Increment nonce when transaction from account is executed
- [ ] REST endpoint to query account: `GET /account/{address}` (returns nonce, balance)
- [ ] State machine updates account nonce on successful TX execution
- [ ] Handle account creation (first TX from new address creates account with nonce=0, balance=0)
- [ ] New TX type: "set_balance" - sets account balance directly (no validation of fund source)

### Crypto Abstraction Layer (L1-agnostic):

- [ ] Interface for address generation (pluggable per L1 network)
- [ ] Interface for address validation (pluggable per L1 network)
- [ ] Interface for TX signing (pluggable per L1 network)
- [ ] Interface for signature/ownership verification (pluggable per L1 network)
- [ ] Primitive test implementation for development/testing

### Metrics:

- [ ] Account query completes in <10ms
- [ ] Nonce correctly increments after each TX execution
- [ ] New accounts auto-created on first transaction
- [ ] Crypto interfaces allow swapping implementations without core changes

### Clarification Q&A:

#### Sector 1: Functional Requirements

**Q1:** What is the address format - hex string, base58, or other?
**A1:** Abstract/pluggable - interface-based to support different L1 networks. Primitive implementation for testing | **STATUS:** ANSWERED

**Q2:** Should accounts have a balance field, or just nonce for now?
**A2:** Yes, balance field included. No validation of fund origin. Simple "set_balance" TX type | **STATUS:** ANSWERED

**Q3:** Is there a concept of account "types" (e.g., user vs contract) or just simple accounts?
**A3:** Generic/simple accounts only | **STATUS:** ANSWERED

#### Sector 2: Integration

**Q4:** Should the existing `statemachine.Transaction` be extended with sender address, or is it already present?
**A4:** Architect decides, keeping system generic/pluggable | **STATUS:** ANSWERED

---

## Arch

### Status:

ready

### PRDs:

- [PRD-002-001: Account Model](../../development/docs/arch/prds/prd-002-001-account-model.md)

### ADRs:

- [ADR-005: Account Model](../../development/docs/arch/adrs/005-adr-account-model.md)

---

## Development

### Status:

pending

---

## Demo

### Status:

pending
