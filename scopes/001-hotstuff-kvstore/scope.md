# Scope: 001-hotstuff-kvstore

**ID**: 001-hotstuff-kvstore
**Status**: Active
**Timeline**: 2026-01-19 → TBD

---

# Brief

Build a distributed key-value store powered by HotStuff BFT consensus with TikV as the single source of truth for all state. This scope extracts the existing HotStuff implementation from btc-federation, ports the libp2p network stack, implements a TikV storage backend, and creates a simple state machine that processes transactions on a map[string]int.

The goal is a complete blockchain system where nodes reach consensus on transaction ordering, then execute those transactions to modify shared state stored durably in TikV.

## Business Objectives

- Extract and reuse proven HotStuff consensus implementation
- Create a working distributed state machine with Byzantine fault tolerance
- Establish TikV as the persistent storage layer for both consensus and application state

## Success Criteria

- All consensus tests pass after extraction
- 4-node network achieves consensus on blocks
- State machine correctly executes transactions and persists to TikV
- Node restart recovers state from TikV without replay

## Target Users

Internal development team building distributed blockchain systems.

## Scope Boundaries

**In Scope:**
- Copy HotStuff consensus from btc-federation
- Port libp2p network layer
- Implement TikV storage backend
- Build map[string]int state machine

**Out of Scope:**
- Production cryptography (using mocks for now)
- Client API / RPC interface
- State sync between nodes
- Dynamic membership changes

## Constraints

- **Technical**: TikV must be running (PD + TiKV nodes)
- **Dependencies**: github.com/tikv/client-go/v2, libp2p

---

# Features

## [Feature 1: Consensus Copy](./feature-1-consensus-copy.md)
**Status**: ready
**Priority**: high

Copy entire pkg/consensus from btc-federation and update import paths.

## [Feature 2: Network Port](./feature-2-network-port.md)
**Status**: ready
**Priority**: high

Port libp2p network stack from btc-federation internal packages.

## [Feature 3: TikV Storage](./feature-3-tikv-storage.md)
**Status**: ready
**Priority**: high

Implement StorageInterface for consensus and application state using TikV.

## [Feature 4: State Machine](./feature-4-state-machine.md)
**Status**: ready
**Priority**: high

Build state machine that processes transactions and writes to TikV.

---

# Discovery Progress

**Features Identified**: 4
**Features Ready for Arch**: 4
**Features Needing Clarification**: 0

## Change Log

| Date       | Changes               |
|------------|-----------------------|
| 2026-01-19 | Initial scope created |
