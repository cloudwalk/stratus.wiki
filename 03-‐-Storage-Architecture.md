# Storage Architecture

## Purpose
Deep dive into the storage layers and data flow within StratusStorage, showing the three-layer architecture and lock management.

## Diagram

```mermaid
graph TB
    %% Storage Layers
    subgraph Layers["Storage Layers"]
        direction LR
        Cache[StorageCache<br/>In-Memory Cache]
        Temp[InMemoryTemporaryStorage<br/>Temporary State]
        Perm[RocksPermanentStorage<br/>RocksDB Backend]
    end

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
        WriteTemp --> WriteDone[Write Complete<br/>Not persisted yet]
    end

    %% Block save flow
    subgraph "Save Block Flow"
        direction TB
        SaveStart[save_block] --> AcquireLock[Acquire Write Lock]
        AcquireLock --> FlushTemp[Flush Temporary → Permanent<br/>All pending changes written to RocksDB]
        FlushTemp --> SaveBlockData[Save Block Metadata<br/>to RocksDB]
        SaveBlockData --> ClearTemp[Clear Temporary<br/>Ready for next block]
        ClearTemp --> ReleaseLock[Release Lock]
    end

    %% Styling
    classDef storage fill:#50C878,stroke:#2E7D4E,stroke-width:2px,color:#fff
    classDef flow fill:#F5A623,stroke:#B87A1A,stroke-width:2px,color:#000

    class Cache,Temp,Perm storage
    class ReadStart,WriteStart,SaveStart,CheckCache,CheckTemp,CheckPerm flow
```

## Storage Layers

### 1. StorageCache
- In-memory hash maps for frequently accessed state
- First layer checked on reads
- Populated on cache misses from lower layers
- Cleared on cache flush

### 2. InMemoryTemporaryStorage
- Holds uncommitted state changes for the current block
- All writes go here immediately
- Checked second if cache misses
- Cleared after each block is saved

### 3. RocksPermanentStorage (RocksDB)
- Persistent, on-disk storage of finalized blockchain state
- Only written during `save_block` operation
- Checked last if cache and temp miss
- Contains blocks, accounts, slots, receipts, logs

## Data Flow Patterns

### Read Path
1. Check Cache → return if found
2. Check Temporary → return if found
3. Check Permanent → populate cache and return if found
4. Return default (zero value)

Requires read lock on `transient_state_lock` when reading from cache or permanent to prevent stale reads during block saves.

### Write Path
1. Write to Cache
2. Write to Temporary
3. Complete (not persisted to RocksDB yet)

No lock required. Writes only affect temporary state.

### Save Block Flow
1. Acquire write lock on `transient_state_lock`
2. Flush all changes from Temporary → Permanent (RocksDB)
3. Save block metadata to RocksDB
4. Clear Temporary storage
5. Release lock

Write lock prevents concurrent reads during flush to ensure consistency.

## Lock Management (transient_state_lock)

The `transient_state_lock` is an RwLock that ensures consistency between cache, temporary, and permanent layers during block saves.

### Lock Contract
From `src/eth/storage/stratus_storage.rs:58`:
```rust
// CONTRACT: Always acquire a lock when reading slots or accounts
// from latest (cache OR perm) and when saving a block
```

| Operation | Lock Type | Reason |
|-----------|-----------|--------|
| Read from cache/permanent | Read lock | Prevent stale reads during block save |
| Write to temporary | No lock | Only affects uncommitted state |
| save_block | Write lock | Exclusive access during flush |

Without locking, a race condition occurs: Thread A flushes temp → permanent while Thread B reads from cache, returning stale data. The lock prevents this.

## Implementation Details

### File Locations
- `src/eth/storage/stratus_storage.rs` - Main storage interface
- `src/eth/storage/cache.rs` - Cache layer
- `src/eth/storage/temporary/inmemory/mod.rs` - Temporary storage
- `src/eth/storage/permanent/rocks/mod.rs` - RocksDB backend

### RocksDB Column Families
- `blocks` - Block headers and metadata
- `transactions` - Transaction data and receipts
- `accounts` - Account state
- `slots` - Contract storage slots
- `block_by_hash` - Block number lookup
- `logs` - Event logs

## Performance Characteristics

| Layer | Read | Write | Capacity |
|-------|------|-------|----------|
| Cache | ~1-10 μs | N/A | RAM (LRU) |
| Temporary | ~10-100 μs | ~10-100 μs | RAM |
| Permanent | ~100 μs - 1 ms | ~1-10 ms | Disk (TB+) |
