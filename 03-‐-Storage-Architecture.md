# Storage Architecture

## Purpose
Deep dive into the storage layers and data flow within StratusStorage, showing the three-layer architecture and lock management.

## Diagram

```mermaid
graph TB
    %% External components
    Executor[Executor]
    RPC[RPC Server]
    Miner[Miner]
    Importer[Importer]

    %% StratusStorage facade
    subgraph StratusStorage["StratusStorage (Facade)"]
        direction TB

        Lock[transient_state_lock<br/>RwLock]

        subgraph Layers["Storage Layers"]
            direction LR
            Cache[StorageCache<br/>In-Memory Cache]
            Temp[InMemoryTemporaryStorage<br/>Temporary State]
            Perm[RocksPermanentStorage<br/>RocksDB Backend]
        end

        Operations["Key Operations:<br/>• read_account<br/>• write_account<br/>• read_slot<br/>• write_slot<br/>• save_block<br/>• read_block<br/>• read_logs"]
    end

    %% External connections
    Executor -->|Read State| StratusStorage
    RPC -->|Query State| StratusStorage
    Miner -->|Save Blocks + Changes| StratusStorage
    Importer -->|Commit via Miner| Miner

    %% Read path flow
    subgraph "Read Path (Account/Slot)"
        direction TB
        ReadStart[Read Request] --> CheckCache{Check Cache}
        CheckCache -->|Hit| ReturnCached[Return from Cache]
        CheckCache -->|Miss| CheckTemp{Check Temporary}
        CheckTemp -->|Hit| ReturnTemp[Return from Temp]
        CheckTemp -->|Miss| CheckPerm{Check Permanent}
        CheckPerm -->|Hit| CacheAndReturn[Cache & Return]
        CheckPerm -->|Miss| ReturnDefault[Return Default/Zero]
    end

    %% Write path flow
    subgraph "Write Path (Account/Slot)"
        direction TB
        WriteStart[Write Request] --> WriteCache[Write to Cache]
        WriteCache --> WriteTemp[Write to Temporary]
        WriteTemp --> WriteDone[Write Complete]
    end

    %% Block save flow
    subgraph "Save Block Flow"
        direction TB
        SaveStart[save_block] --> AcquireLock[Acquire transient_state_lock]
        AcquireLock --> FlushTemp[Flush Temporary → Permanent]
        FlushTemp --> SaveBlockData[Save Block Metadata]
        SaveBlockData --> ClearTemp[Clear Temporary]
        ClearTemp --> ReleaseLock[Release Lock]
    end

    %% Styling
    classDef storage fill:#50C878,stroke:#2E7D4E,stroke-width:2px,color:#fff
    classDef component fill:#4A90E2,stroke:#2E5C8A,stroke-width:2px,color:#fff
    classDef flow fill:#F5A623,stroke:#B87A1A,stroke-width:2px,color:#000
    classDef lock fill:#E74C3C,stroke:#C0392B,stroke-width:2px,color:#fff

    class Cache,Temp,Perm storage
    class Executor,RPC,Miner,Importer component
    class ReadStart,WriteStart,SaveStart,CheckCache,CheckTemp,CheckPerm flow
    class Lock lock
```

## Storage Layers

### 1. StorageCache (In-Memory Cache)
- **Purpose**: Fast lookup cache for frequently accessed state
- **Type**: In-memory hash maps
- **Lifespan**: Session-based (cleared on cache flush)
- **Contents**: Recently read accounts and slots
- **Read**: First layer checked on all read operations
- **Write**: Not directly written; populated on cache misses from lower layers

### 2. InMemoryTemporaryStorage
- **Purpose**: Holds uncommitted state changes for the current block being constructed/imported
- **Type**: In-memory data structures
- **Lifespan**: Cleared after each block is saved
- **Contents**:
  - Pending account changes (balance, nonce, bytecode)
  - Pending slot modifications
  - Transaction execution results
- **Read**: Checked second if cache misses
- **Write**: All write operations go here immediately

### 3. RocksPermanentStorage (RocksDB)
- **Purpose**: Persistent, on-disk storage of finalized blockchain state
- **Type**: RocksDB key-value store
- **Lifespan**: Permanent (survives restarts)
- **Contents**:
  - Finalized blocks and their headers
  - Finalized account state
  - Finalized slot values
  - Transaction receipts and logs
  - Block number ↔ block hash mappings
- **Read**: Checked last if cache and temp miss
- **Write**: Only written during `save_block` operation

## Data Flow Patterns

### Read Path (Account or Slot)
1. **Check Cache**: First lookup in StorageCache
   - If found → return immediately (fastest path)
2. **Check Temporary**: If cache miss, check InMemoryTemporaryStorage
   - If found → return uncommitted state (for current block)
3. **Check Permanent**: If temp miss, query RocksPermanentStorage
   - If found → populate cache and return finalized state
4. **Return Default**: If not found in any layer, return zero/default value

**Lock Requirement**: `transient_state_lock` must be held (read lock) when reading from cache or permanent storage to ensure consistency during block saves.

### Write Path (Account or Slot)
1. **Write to Cache**: Update the cache with new value
2. **Write to Temporary**: Store change in InMemoryTemporaryStorage
3. **Complete**: Write operations are fast and don't touch RocksDB immediately

**Write Origin**: Write operations originate from Miner via `save_execution()` (writes to temporary) and `save_block()` (flushes to permanent).

**Lock Requirement**: Lock not required for writes; they only affect temporary state.

### Save Block Flow
This is the critical operation that commits a block and its state changes:

1. **Acquire Lock**: Obtain write lock on `transient_state_lock`
   - Prevents concurrent reads from cache/permanent during flush
2. **Flush Temporary → Permanent**: Transfer all changes from InMemoryTemporaryStorage to RocksDB
   - Account updates (balance, nonce, bytecode)
   - Slot modifications
   - Transaction executions
3. **Save Block Metadata**: Write block header, transactions, receipts to RocksDB
4. **Clear Temporary**: Reset InMemoryTemporaryStorage for next block
5. **Release Lock**: Allow reads to resume

**Lock Requirement**: `transient_state_lock` write lock **must** be held for entire operation.

## Lock Management (transient_state_lock)

### Purpose
Ensures consistency between cache, temporary, and permanent layers during block saves.

### Lock Contract
From [`src/eth/storage/stratus_storage.rs:58`](../src/eth/storage/stratus_storage.rs#L58):
```rust
// CONTRACT: Always acquire a lock when reading slots or accounts
// from latest (cache OR perm) and when saving a block
```

### When Locks Are Required

| Operation | Lock Type | Reason |
|-----------|-----------|--------|
| **Read from cache** | Read lock | Prevent reading stale cache during block save |
| **Read from permanent** | Read lock | Prevent reading while flushing temp to permanent |
| **Write to temporary** | No lock | Only affects uncommitted state |
| **save_block** | Write lock | Exclusive access during flush and commit |

### Why This Matters
Without proper locking, the following race condition could occur:
1. Thread A starts `save_block`, begins flushing temp → permanent
2. Thread B reads from cache (gets stale value)
3. Thread A completes flush (permanent now has newer value)
4. Thread B returns inconsistent state

The `transient_state_lock` prevents this by coordinating access.

## Implementation Details

### File Locations
- **StratusStorage**: [`src/eth/storage/stratus_storage.rs`](../src/eth/storage/stratus_storage.rs)
- **StorageCache**: [`src/eth/storage/cache.rs`](../src/eth/storage/cache.rs)
- **InMemoryTemporaryStorage**: [`src/eth/storage/temporary/inmemory/mod.rs`](../src/eth/storage/temporary/inmemory/mod.rs)
- **RocksPermanentStorage**: [`src/eth/storage/permanent/rocks/mod.rs`](../src/eth/storage/permanent/rocks/mod.rs)

### RocksDB Column Families
RocksDB organizes data into column families:
- `blocks` - Block headers and metadata
- `transactions` - Transaction data and receipts
- `accounts` - Account state (address → Account)
- `slots` - Contract storage slots (address + index → value)
- `block_by_hash` - Block number lookup by hash
- `logs` - Event logs

## Performance Characteristics

| Layer | Read Latency | Write Latency | Capacity |
|-------|--------------|---------------|----------|
| **Cache** | ~1-10 μs | N/A (read-only) | Limited (LRU eviction) |
| **Temporary** | ~10-100 μs | ~10-100 μs | RAM-limited |
| **Permanent** | ~100 μs - 1 ms | ~1-10 ms (async) | Disk-limited (TB+) |

## Notes

- The cache layer is transparent to callers; they don't explicitly manage it
- Temporary storage is cleared after every block, ensuring isolation between blocks
- RocksDB is configured for high write throughput with periodic compaction
- All three layers are initialized at startup in [`src/main.rs`](../src/main.rs#L23)
