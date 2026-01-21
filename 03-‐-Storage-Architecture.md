# Storage Architecture

## Purpose
Deep dive into the storage layers and data flow within StratusStorage, showing the three-layer architecture.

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

### Write Path
1. Write to Cache
2. Write to Temporary
3. Complete (not persisted to RocksDB yet)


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
