# PRD Execution Map

**Scope**: 002-mempool-architecture
**Generated**: 2026-01-20

## Overview

4 PRDs implementing mempool architecture for transaction batching, gossip propagation, and block building. Critical path: Account Model -> Mempool+Validation -> (Gossip || Block Builder).

## Execution Phases

### Phase 1: Foundation
PRDs with no dependencies - must complete first.

- **PRD-002-001**: account-model - Crypto abstraction layer and account entity with nonce/balance

### Phase 2: Core
PRDs that depend on Phase 1 completion.

- **PRD-002-002**: mempool-validation - In-memory FIFO mempool + validation pipeline
  - Requires: PRD-002-001 (provides CryptoProvider for signature validation, AccountStore for nonce validation)

### Phase 3: Integration
PRDs that depend on Phase 2 - can run in parallel.

- **PRD-002-003**: tx-gossip - libp2p GossipSub for TX propagation
  - Requires: PRD-002-002 (provides Pool and TxSubmitService for incoming TX handling)

- **PRD-002-004**: block-builder - Leadership-triggered batch building
  - Requires: PRD-002-002 (provides Pool.Drain for TX retrieval)

## Dependency Graph

```
PRD-002-001 (Account Model)
      |
      v
PRD-002-002 (Mempool + Validation)
      |
      +----------------+
      |                |
      v                v
PRD-002-003        PRD-002-004
(TX Gossip)     (Block Builder)
   [parallel]       [parallel]
```

## PRD Summary

| PRD | Name | Features | Phase |
|-----|------|----------|-------|
| PRD-002-001 | account-model | feature-5-account-model | 1 |
| PRD-002-002 | mempool-validation | feature-1-mempool, feature-4-tx-validation | 2 |
| PRD-002-003 | tx-gossip | feature-2-tx-gossip | 3 |
| PRD-002-004 | block-builder | feature-3-block-builder | 3 |

## Feature to PRD Mapping

| Feature | PRD(s) |
|---------|--------|
| feature-1-mempool | PRD-002-002 |
| feature-2-tx-gossip | PRD-002-003 |
| feature-3-block-builder | PRD-002-004 |
| feature-4-tx-validation | PRD-002-002 |
| feature-5-account-model | PRD-002-001 |

## ADR to PRD Mapping

| ADR | PRD(s) |
|-----|--------|
| 001-adr-mempool-architecture | PRD-002-002 |
| 002-adr-tx-gossip-protocol | PRD-002-003 |
| 003-adr-block-builder | PRD-002-004 |
| 004-adr-tx-validation-pipeline | PRD-002-002 |
| 005-adr-account-model | PRD-002-001 |
| 010-adr-stack-storage | PRD-002-001, PRD-002-002 |
| 011-adr-stack-networking | PRD-002-003 |
| 012-adr-stack-consensus | PRD-002-004 |

## New Packages

```
internal/
├── account/           # PRD-002-001
├── crypto/            # PRD-002-001
├── mempool/           # PRD-002-002
├── validation/        # PRD-002-002
├── gossip/            # PRD-002-003
├── builder/           # PRD-002-004
└── service/           # PRD-002-001, PRD-002-002
```

## Modified Packages

```
internal/api/handler.go           # PRD-002-001, PRD-002-002
internal/statemachine/            # PRD-002-001, PRD-002-002, PRD-002-004
cmd/kvnode/main.go                # All PRDs (wiring)
pkg/consensus/integration/        # PRD-002-004
```

## Notes

- **Shared Dependencies**: All PRDs use TikV (inherited) and libp2p (inherited)
- **No New Infrastructure**: This scope extends existing stack
- **Testing Order**: Unit tests per-PRD. Integration tests require Phase 1+2 for end-to-end TX flow.
- **Docker Compose**: Existing 5-node cluster setup works for testing

## Estimated Effort

| PRD | Complexity | Est. Lines | Key Files |
|-----|------------|------------|-----------|
| PRD-002-001 | Medium | ~400 | internal/crypto/, internal/account/ |
| PRD-002-002 | High | ~600 | internal/mempool/, internal/validation/ |
| PRD-002-003 | Medium | ~300 | internal/gossip/ |
| PRD-002-004 | Medium | ~350 | internal/builder/, consensus mods |

Total estimated: ~1650 lines of new Go code + modifications to existing files.
