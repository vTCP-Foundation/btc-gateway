# Feature: State Machine

## Discovery

### Status: ready

### Requirements:
- [ ] Define Transaction types (Set, Add, Sub, Del)
- [ ] Implement StateMachine that reads/writes directly to TikV
- [ ] Create ConsensusExecutor that listens for committed blocks
- [ ] Execute transactions from block payloads
- [ ] Implement replay protection via nonce tracking
- [ ] Build cmd/kvnode main entry point

### Metrics:
- [ ] State machine executes transactions correctly
- [ ] State persists in TikV (survives restart)
- [ ] Replay protection prevents duplicate execution
- [ ] 4-node consensus test commits and executes transactions

## Arch
### Status: pending
### PRDs: TBD

## Development
### Status: pending

## Demo
### Status: pending
