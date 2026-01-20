# Scope: 002-mempool-architecture

**ID**: 002-mempool-architecture
**Status**: Discovery
**Timeline**: 2026-01-19 → TBD

---

# Brief

Implement a proper mempool architecture to replace the current naive transaction submission flow. Currently, each transaction immediately attempts to become a block via `ProposeBlock()`, which only works for the leader node and results in inefficient 1-TX-per-block operation with no transaction propagation to non-leader nodes.

The new architecture introduces a mempool that collects pending transactions, gossips them across the network via libp2p, and allows the leader to periodically build blocks containing batches of transactions. This is essential for a realistic consensus system.

## Business Objectives

- Enable efficient transaction batching (multiple TXs per block)
- Allow any node to accept transactions (not just the leader)
- Propagate pending transactions across all nodes in the network
- Provide foundation for proper consensus-based transaction ordering

## Success Criteria

- Non-leader nodes can accept transactions via REST API
- Transactions are gossiped to all peers within network propagation time
- Leader builds blocks with configurable batch sizes
- Duplicate transactions are rejected
- System handles transaction validation (nonce checking)

## Target Users

Internal development team building the BTC gateway distributed system.

## Scope Boundaries

**In Scope:**

- Mempool data structure for pending transaction storage
- Transaction gossip protocol via libp2p pubsub
- Block builder that batches transactions from mempool
- Transaction validation (deduplication, nonce checking, signature verification)
- Account model with per-sender nonces (stored in TikV)
- REST endpoint for nonce queries

**Out of Scope:**

- Transaction fee prioritization / fee market
- Mempool size limits and eviction policies (v2)
- Transaction replacement (RBF)
- Advanced mempool persistence across restarts

## Constraints

- **Technical**: Must integrate with existing HotStuff consensus and libp2p network stack
- **Dependencies**: Existing `statemachine.Transaction`, `statemachine.TransactionBatch`, libp2p

---

# Features

## [Feature 1: Mempool](./feature-1-mempool.md)

**Status**: ready
**Priority**: high

In-memory pool that stores pending transactions until they are included in a block. FIFO ordering.

## [Feature 2: TX Gossip](./feature-2-tx-gossip.md)

**Status**: ready
**Priority**: high

Broadcast new transactions to peers via libp2p pubsub so all nodes have the same pending TX set.

## [Feature 3: Block Builder](./feature-3-block-builder.md)

**Status**: ready
**Priority**: high

Leader component triggered by consensus view change, proposes blocks (including empty for liveness), max 128MB.

## [Feature 4: TX Validation](./feature-4-tx-validation.md)

**Status**: ready
**Priority**: high

Validation layer for deduplication (mempool + TikV lookup), per-sender nonce checking, signature verification.

## [Feature 5: Account Model](./feature-5-account-model.md)

**Status**: ready
**Priority**: high

Account entity (address, nonce, balance) with L1-agnostic crypto abstraction layer. Pluggable interfaces for address generation, validation, and signature verification. Includes "set_balance" TX type.

---

# Discovery Progress

**Features Identified**: 5
**Features Ready for Arch**: 5
**Features Needing Clarification**: 0

## Change Log

| Date       | Changes               |
|------------|-----------------------|
| 2026-01-19 | Initial scope created |
| 2026-01-19 | Updated with client answers, 3 features ready, 1 needs clarification |
| 2026-01-19 | Added Feature 5 (Account Model) for per-sender nonces, Feature 4 now ready |
| 2026-01-19 | Feature 5 ready - L1-agnostic crypto layer, balance field, set_balance TX type |
