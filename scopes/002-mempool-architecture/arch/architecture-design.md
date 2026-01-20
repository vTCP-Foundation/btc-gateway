# Architecture Design: 002-mempool-architecture

**Date**: 2026-01-20
**Status**: In Review

## Overview

Clean Architecture design for the mempool system. Integrates with existing codebase in `development/src/`.

## Existing Components (Unchanged)

| Component | Location | Purpose |
|-----------|----------|---------|
| `Transaction` | `internal/statemachine/transaction.go` | KV transaction with nonce |
| `TransactionBatch` | `internal/statemachine/transaction.go` | Batch for blocks |
| `StateMachine` | `internal/statemachine/machine.go` | KV store backed by TikV |
| `Executor` | `internal/statemachine/executor.go` | Applies committed blocks |
| `api.Handler` | `internal/api/handler.go` | REST API |
| `tikv.Storage` | `internal/storage/tikv/storage.go` | TikV persistence |
| `network.Manager` | `internal/network/manager.go` | libp2p networking |
| `Node` | `pkg/consensus/integration/node.go` | Consensus node |

## Current vs New Transaction Flow

**Current** (Problem):
```
REST API → ProposeBlock() immediately → Consensus → Executor
```
- Each TX becomes its own block
- Only leader can accept TXs effectively

**New** (Solution):
```
REST/Gossip → Validate → Mempool → [Leader] BlockBuilder → Consensus → Executor
                ↓                        ↓
          Account State            Gossip to Peers
```

---

## Domain Layer

### Entities

| Entity | Package | Attributes |
|--------|---------|------------|
| `Account` | `internal/account` | Address string, Nonce uint64, Balance uint64 |

Note: `Transaction` already exists in `internal/statemachine/`.

### Ports (Interfaces)

| Port | Package | Methods | Purpose |
|------|---------|---------|---------|
| `AccountStore` | `internal/account` | `Get(addr)`, `Save(acc)`, `SetBalance(addr, bal)`, `IncrementNonce(addr)` | Account persistence |
| `TxPool` | `internal/mempool` | `Add(tx)`, `Remove(hashes)`, `Drain(limit)`, `Contains(hash)`, `Size()` | Mempool operations |
| `TxValidator` | `internal/validation` | `Validate(tx) error` | TX validation |
| `TxBroadcaster` | `internal/gossip` | `Broadcast(tx)` | TX gossip |
| `CryptoProvider` | `internal/crypto` | `Sign(msg)`, `Verify(msg, sig, pubkey)`, `ValidateAddress(addr)`, `DeriveAddress(pubkey)` | L1-agnostic crypto |
| `CommittedTxStore` | `internal/validation` | `Contains(hash) bool`, `Add(hash)` | Track committed TX hashes for dedup |
| `ConsensusProposer` | `internal/builder` | `ProposeBlock(batch)` | Abstract consensus block proposal |

---

## Use Case Layer

| Service | Package | Ports Used | Description |
|---------|---------|------------|-------------|
| `TxSubmitService` | `internal/service` | TxValidator, TxPool, TxBroadcaster | Validate → mempool → gossip |
| `BlockBuildService` | `internal/builder` | TxPool, ConsensusProposer | Drain mempool, build batch, propose |
| `AccountQueryService` | `internal/service` | AccountStore | Query account state |

Note: TxValidator internally uses AccountStore, CommittedTxStore, TxPool, and CryptoProvider.

### TxSubmitService Flow
1. Validate signature, nonce, dedup via TxValidator
2. Add to mempool via TxPool
3. Broadcast to peers via TxBroadcaster

### BlockBuildService Flow
1. On leadership gain, drain mempool (up to 128MB)
2. Create TransactionBatch
3. Call ConsensusProposer.ProposeBlock(batch)

---

## Adapter Layer

### Handlers (Entry Points)

| Handler | Package | Transport | Routes To |
|---------|---------|-----------|-----------|
| `TxHandler` | `internal/api` | HTTP POST /tx | TxSubmitService |
| `AccountHandler` | `internal/api` | HTTP GET /account/{addr} | AccountQueryService |
| `GossipHandler` | `internal/gossip` | libp2p GossipSub | TxSubmitService |
| `LeadershipHandler` | `internal/builder` | Consensus events | BlockBuildService |

### Repository Implementations

| Implementation | Package | Implements | Technology |
|----------------|---------|------------|------------|
| `TiKVAccountStore` | `internal/account/tikv` | AccountStore | TikV |
| `TiKVCommittedTxStore` | `internal/validation/tikv` | CommittedTxStore | TikV |

### Gateway Implementations

| Implementation | Package | Implements | Technology |
|----------------|---------|------------|------------|
| `GossipSubBroadcaster` | `internal/gossip` | TxBroadcaster | libp2p GossipSub |
| `Ed25519Provider` | `internal/crypto/ed25519` | CryptoProvider | Ed25519 |
| `NodeProposer` | `internal/builder` | ConsensusProposer | HotStuff Node |

---

## Infrastructure Layer

### Clients (Existing)
| Client | Package | Technology |
|--------|---------|------------|
| `tikv.Storage` | `internal/storage/tikv` | tikv/client-go |
| `network.Manager` | `internal/network` | libp2p |

### Servers (Existing)
| Server | Package | Technology |
|--------|---------|------------|
| HTTP Server | `cmd/kvnode` | net/http |
| libp2p Host | `internal/network` | libp2p |

---

## Dependency Graph

All dependencies point INWARD:

```
Infrastructure → Adapters → Use Cases → Domain
     ↓               ↓           ↓         ↓
  tikv.Storage   TiKVAccountStore     TxSubmitService    Account
  network.Manager TiKVCommittedTxStore BlockBuildService  AccountStore
  HTTP Server    GossipHandler        AccountQuerySvc    TxPool
                 TxHandler                               TxValidator
                 AccountHandler                          TxBroadcaster
                 LeadershipHandler                       CryptoProvider
                 GossipSubBroadcaster                    CommittedTxStore
                 Ed25519Provider                         ConsensusProposer
                 NodeProposer
```

### Dependency Rules
- **Domain** → nothing external
- **Use Cases** → Domain only
- **Adapters** → Use Cases + Domain
- **Infrastructure** → all layers can use

---

## Package Structure

New packages to create:
```
internal/
├── account/               # Account model
│   ├── account.go         # Account entity
│   ├── store.go           # AccountStore interface
│   └── tikv/
│       └── store.go       # TiKVAccountStore
├── mempool/               # Mempool
│   └── pool.go            # Pool struct (TxPool impl)
├── validation/            # TX validation
│   ├── validator.go       # TxValidator interface + impl
│   ├── committed.go       # CommittedTxStore interface
│   ├── errors.go          # Error types
│   └── tikv/
│       └── committed.go   # TiKVCommittedTxStore
├── gossip/                # TX gossip
│   ├── broadcaster.go     # TxBroadcaster interface
│   ├── handler.go         # GossipHandler (inbound)
│   └── gossipsub.go       # GossipSubBroadcaster
├── builder/               # Block builder
│   ├── builder.go         # BlockBuildService
│   ├── proposer.go        # ConsensusProposer interface + NodeProposer
│   └── leadership.go      # LeadershipHandler
├── service/               # Application services
│   ├── tx_submit.go       # TxSubmitService
│   └── account_query.go   # AccountQueryService
└── crypto/                # Crypto abstraction
    ├── provider.go        # CryptoProvider interface
    └── ed25519/
        └── provider.go    # Ed25519Provider
```

---

## Stack Decisions

| Infrastructure | Decision | Rationale |
|----------------|----------|-----------|
| Storage | TikV (existing) | Already in use, meets requirements |
| Networking | libp2p GossipSub (existing) | Already used for consensus |
| Consensus | HotStuff (existing) | Integrate via leadership events |
| Mempool | In-memory FIFO | Simple, meets scope requirements |
| Serialization | msgpack | Compact binary for gossip |
| Crypto | Ed25519 (pluggable) | Test impl, interface allows swap |

---

## Quality Checklist

- [ ] Domain layer can be extracted with zero external deps
- [ ] Use Cases define Port interfaces (not implementations)
- [ ] Adapters are thin wrappers delegating to Use Cases
- [ ] Infrastructure has no business logic
- [ ] All dependency arrows point inward
- [ ] No layer-skipping (Infrastructure → Domain)
- [ ] Each component has single responsibility
