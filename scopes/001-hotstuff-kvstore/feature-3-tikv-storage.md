# Feature: TikV Storage

## Discovery

### Status: ready

### Requirements:
- [ ] Implement StorageInterface using TikV rawkv client
- [ ] Design key schema for blocks, QCs, view, height index
- [ ] Design key schema for application state (state:kv:{key})
- [ ] Handle TikV connection lifecycle
- [ ] Support reconnection on failure

### Metrics:
- [ ] All StorageInterface methods implemented
- [ ] Round-trip test: store block, retrieve block
- [ ] Application state persists across restarts
- [ ] Response time < 10ms for single key operations

## Arch
### Status: pending
### PRDs: TBD

## Development
### Status: pending

## Demo
### Status: pending
