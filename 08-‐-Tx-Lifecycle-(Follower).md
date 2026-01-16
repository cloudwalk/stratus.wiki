# Transaction Lifecycle (Follower Node)

## Purpose
Shows how a follower node imports and processes blocks from an external blockchain, including the different import strategies.

## Diagram

```mermaid
sequenceDiagram
    participant External as External Blockchain
    participant Client as Blockchain Client
    participant NumberFetcher as Number Fetcher
    participant BlockFetcher as Block Fetcher
    participant Supervisor as Importer Supervisor
    participant Strategy as Import Strategy
    participant Executor
    participant Miner
    participant Storage as StratusStorage
    participant Consensus as Importer Consensus
    participant RPC as RPC Server

    Note over External,RPC: Follower Node Block Import Flow

    %% Block detection
    External->>External: New block mined (#12345)

    loop Poll for new blocks
        NumberFetcher->>Client: eth_blockNumber()
        activate Client
        Client->>External: JSON-RPC request
        External-->>Client: 12345
        Client-->>NumberFetcher: 12345
        deactivate Client
    end

    NumberFetcher->>Supervisor: New block available: #12345
    activate Supervisor

    Supervisor->>Supervisor: Check if block exists locally
    Supervisor->>Storage: read_block_by_number(12345)
    activate Storage
    Storage-->>Supervisor: None (not imported yet)
    deactivate Storage

    %% Block fetching
    Supervisor->>BlockFetcher: Fetch block #12345
    activate BlockFetcher

    BlockFetcher->>Client: eth_getBlockByNumber(12345, true)
    activate Client
    Client->>External: JSON-RPC request
    External-->>Client: Block data (with txs)
    Client-->>BlockFetcher: ExternalBlock
    deactivate Client

    BlockFetcher->>Client: eth_getBlockReceipts(12345)
    activate Client
    Client->>External: JSON-RPC request
    External-->>Client: Receipts array
    Client-->>BlockFetcher: ExternalReceipts
    deactivate Client

    BlockFetcher-->>Supervisor: ExternalBlock + Receipts
    deactivate BlockFetcher

    %% Strategy selection and execution
    Supervisor->>Strategy: Import block (strategy-specific)
    activate Strategy

    Note over Strategy: Strategy chosen at startup:<br/>Reexecution, FakeLeader, or BlockWithChanges

    alt Strategy: ReexecutionFollower
        Note over Strategy: Re-execute all transactions and verify

        loop For each transaction in block
            Strategy->>Executor: execute_transaction(tx)
            activate Executor
            Executor->>Storage: Read state only
            Note over Executor: Track changes in REVM journal
            Executor-->>Strategy: TransactionExecution + ExecutionChanges
            deactivate Executor

            Strategy->>Strategy: Compare with external receipt
            Note over Strategy: Verify:<br/>- Gas used matches<br/>- Status matches<br/>- Logs match

            alt Verification fails
                Strategy->>Strategy: Log error
                Note over Strategy: Mismatch detected!<br/>Continue or halt (configurable)
            end
        end

        Strategy->>Miner: commit(block, changes)
        activate Miner
        Miner->>Storage: save_block(block)
        activate Storage
        Storage->>Storage: Flush temp → perm
        Storage-->>Miner: Ok()
        deactivate Storage
        Miner-->>Strategy: Ok()
        deactivate Miner

    else Strategy: FakeLeader
        Note over Strategy: Re-execute and mine own block

        loop For each transaction in block
            Strategy->>Executor: execute_transaction(tx)
            activate Executor
            Executor->>Storage: Read state only
            Note over Executor: Track changes in REVM journal
            Executor-->>Strategy: TransactionExecution + ExecutionChanges
            deactivate Executor
        end

        Strategy->>Miner: commit(block, changes)
        activate Miner
        Note over Miner: Construct block with<br/>Stratus-specific metadata

        Miner->>Storage: save_block(new_block)
        activate Storage
        Storage->>Storage: Flush temp → perm
        Storage-->>Miner: Ok()
        deactivate Storage

        Miner-->>Strategy: Block saved
        deactivate Miner

    else Strategy: BlockWithChanges
        Note over Strategy: Apply pre-computed state changes

        Strategy->>Strategy: Extract state changes
        Note over Strategy: From external API:<br/>- Account changes<br/>- Slot changes<br/>- Logs

        Strategy->>Miner: commit(ReplicationBlock(block), changes)
        activate Miner
        Note over Miner: Skips execution, applies pre-computed changes

        Miner->>Storage: save_block(block, changes)
        activate Storage
        Storage->>Storage: Flush temp → perm
        Storage-->>Miner: Ok()
        deactivate Storage

        Miner-->>Strategy: Ok()
        deactivate Miner
    end

    Strategy-->>Supervisor: Import complete
    deactivate Strategy

    %% Consensus update
    Supervisor->>Consensus: Update lag status
    activate Consensus
    Consensus->>Consensus: Calculate lag
    Note over Consensus: lag = external_height - local_height<br/>e.g., 12345 - 12345 = 0
    Consensus->>Consensus: Update sync status
    deactivate Consensus

    Supervisor->>Supervisor: Move to next block (#12346)
    deactivate Supervisor

    Note over External,RPC: Block imported, ready to serve

    %% Client query
    RPC->>RPC: Client queries eth_getBlockByNumber(12345)
    activate RPC
    RPC->>Storage: read_block_by_number(12345)
    activate Storage
    Storage-->>RPC: Block data
    deactivate Storage
    RPC-->>RPC: Return to client
    deactivate RPC

    Note over RPC: Follower serves read-only queries
```

## Import Lifecycle Stages

### Stage 1: Block Detection
**Duration**: Poll interval (e.g., 1 second)

**Steps**:
1. Number Fetcher polls external chain: `eth_blockNumber()`
2. Compare external block number with local latest block
3. If `external_height > local_height`, new blocks available
4. Notify Supervisor of new block number

**State**: Block detected, ready to fetch

### Stage 2: Block Fetching
**Duration**: ~50-200 ms (network latency)

**Steps**:
1. Supervisor checks if block already exists locally (deduplication)
2. Supervisor calls Block Fetcher for block data
3. Block Fetcher queries external chain:
   - `eth_getBlockByNumber(number, full_transactions=true)` → block + transactions
   - `eth_getBlockReceipts(number)` → receipts (if needed by strategy)
4. Block Fetcher returns structured `ExternalBlock` and `ExternalReceipts`

**Data Retrieved**:
- Block header (number, hash, timestamp, gas limit, etc.)
- Transactions (RLP-encoded, decoded into TransactionInput)
- Receipts (status, gas used, logs)

### Stage 3: Import Strategy Execution
**Duration**: Varies by strategy (see below)

The Supervisor delegates to the configured import strategy:

#### Strategy A: ReexecutionFollower
**Duration**: ~50-200 ms/block (depends on tx count and complexity)

**Steps**:
1. For each transaction in the block:
   - Call `Executor.execute_transaction(tx)`
   - Executor runs transaction through EVM (reads storage only)
   - Executor returns `TransactionExecution` with `ExecutionChanges`
2. Compare execution result with external receipt:
   - **Gas used**: Should match exactly
   - **Status**: Success (1) or failure (0) should match
   - **Logs**: Event logs should match (topic0, topic1, data)
3. If verification passes:
   - Call `Miner.commit(block, changes)`
   - Miner calls `Storage.save_block()`
4. If verification fails:
   - Log error with details (expected vs. actual)
   - Optionally halt import or skip block (configurable)

**File Reference**: `src/eth/follower/importer/importers/execution.rs:60` - Calls `miner.commit()`

**Pros**:
- Full verification of external chain
- Detects execution bugs or malicious blocks

**Cons**:
- Slowest import speed
- Highest CPU usage

#### Strategy B: FakeLeader
**Duration**: ~40-150 ms/block

**Steps**:
1. For each transaction in the block:
   - Call `Executor.execute_transaction(tx)`
   - Executor reads storage only, tracks changes in REVM journal
   - Collect `TransactionExecution` with `ExecutionChanges`
2. Call `Miner.commit(block, changes)`
3. Miner constructs new block with:
   - Stratus-specific metadata (different timestamp, hash, etc.)
   - Same transactions and execution results
4. Miner calls `Storage.save_block()`

**File Reference**: `src/eth/follower/importer/importers/fake_leader.rs:32` - Calls `miner.commit()`

**Pros**:
- Full control over block structure
- Can customize metadata

**Cons**:
- Block hash won't match external chain
- No verification against external receipts

#### Strategy C: BlockWithChanges
**Duration**: ~10-50 ms/block

**Steps**:
1. Extract pre-computed state changes from external API:
   - Account changes (balance, nonce, bytecode updates)
   - Slot changes (contract storage modifications)
   - Logs (event emissions)
2. Call `Miner.commit(ReplicationBlock(block), changes)` with pre-computed changes
3. Miner applies changes to temporary storage (skips execution)
4. Miner calls `Storage.save_block()` to flush temp → permanent
5. Skip Executor entirely (no transaction execution)

**File Reference**: `src/eth/follower/importer/importers/replication.rs:32` - Calls `miner.commit()`

**Pros**:
- Fastest import speed
- Lowest CPU usage

**Cons**:
- Requires special external API (not standard Ethereum RPC)
- No verification (trusts external data)

### Stage 4: Block Finalization
**Duration**: ~10-50 ms

**Steps**:
1. Call `Storage.save_block(block)`
2. StratusStorage acquires write lock (`transient_state_lock`)
3. Flush temporary storage to permanent (RocksDB):
   - Account changes
   - Slot changes
   - Transaction data
   - Receipts
   - Logs
4. Save block metadata
5. Clear temporary storage
6. Release write lock

**Storage State**: Block permanently saved

### Stage 5: Consensus Update
**Duration**: ~1 ms

**Steps**:
1. Supervisor notifies Importer Consensus of new block
2. Consensus updates lag calculation:
   - `lag = external_block_number - local_block_number`
3. Consensus updates sync status:
   - **Syncing**: If lag > threshold (e.g., 10 blocks)
   - **In sync**: If lag ≤ threshold

**RPC Behavior**:
- `eth_syncing` returns lag info if syncing, otherwise `false`

### Stage 6: Next Block
**Duration**: Immediate

**Steps**:
1. Supervisor increments target block number: `current_block + 1`
2. Loop back to Stage 1 (block detection)
3. Continue importing until caught up with external chain

## Timing Comparison

| Stage | Reexecution | FakeLeader | BlockWithChanges |
|-------|-------------|------------|------------------|
| **Block Detection** | 0-1000 ms | 0-1000 ms | 0-1000 ms |
| **Block Fetching** | 50-200 ms | 50-200 ms | 50-200 ms |
| **Strategy Execution** | 50-200 ms | 40-150 ms | 10-50 ms |
| **Block Finalization** | 10-50 ms | 10-50 ms | 10-50 ms |
| **Consensus Update** | 1 ms | 1 ms | 1 ms |
| **Total (per block)** | **~110-1450 ms** | **~100-1400 ms** | **~70-1300 ms** |

*Poll interval dominates if blocks arrive slowly.*

## Continuous Import Loop

```
Start Importer
    ↓
Poll external chain for latest block (Number Fetcher)
    ↓
While (external_height > local_height):
    ↓
  Fetch next block (local_height + 1)
    ↓
  Import block (strategy-specific)
    ↓
  Save to Storage
    ↓
  Update Consensus
    ↓
  Increment local_height
    ↓
Loop back to poll

(When caught up, continue polling for new blocks)
```

## Error Handling

### Fetch Errors
**Causes**:
- Network timeout
- External RPC unavailable
- Invalid response

**Recovery**:
- Retry with exponential backoff
- Log error
- Continue polling

### Execution Mismatch (Reexecution only)
**Causes**:
- EVM implementation differences
- State divergence
- Malicious block

**Recovery**:
- Log detailed error (expected vs. actual)
- Optionally halt import (configurable)
- Alert operators

### Storage Errors
**Causes**:
- RocksDB write failure (disk full, I/O error)

**Recovery**:
- Log error
- Retry block import
- If persistent, halt import

## Read-Only RPC Behavior

### Allowed Methods
Follower nodes serve **read-only** queries:
- `eth_call` (execute call without committing)
- `eth_getBalance`, `eth_getCode`, `eth_getStorageAt`
- `eth_getBlockByNumber`, `eth_getBlockByHash`
- `eth_getTransactionReceipt`, `eth_getTransactionByHash`
- `eth_getLogs` (historical logs)
- `eth_blockNumber` (latest imported block)
- `eth_syncing` (sync status from Importer Consensus)

### Rejected Methods
Follower nodes **reject** write operations:
- `eth_sendRawTransaction` → Error: "node is in follower mode"
- `eth_sendTransaction` → Error: "node is in follower mode"

## Comparison: Leader vs. Follower Transaction Flow

| Aspect | Leader Node | Follower Node |
|--------|-------------|---------------|
| **Transaction Source** | RPC submission (`eth_sendRawTransaction`) | External chain (imported blocks) |
| **Execution Trigger** | Miner (autonomous) | Importer (on block fetch) |
| **Block Production** | Miner constructs new blocks | Import external blocks |
| **Write Operations** | ✅ Accepted | ❌ Rejected |
| **Verification** | N/A (self-produced) | Optional (ReexecutionFollower) |
| **Lag Tracking** | N/A | Importer Consensus |
| **Kafka Publishing** | Optional (event publishing) | N/A |

## Performance Characteristics

### Import Throughput
- **Reexecution**: ~200-1000 blocks/second (depends on tx complexity)
- **FakeLeader**: ~250-1200 blocks/second
- **BlockWithChanges**: ~500-2000 blocks/second

### Catch-Up Time
**Scenario**: Follower starts from genesis, external chain at block 1,000,000

| Strategy | Estimated Time |
|----------|----------------|
| **Reexecution** | ~5-50 hours |
| **FakeLeader** | ~4-40 hours |
| **BlockWithChanges** | ~2-20 hours |

*Highly variable based on hardware, network, block size.*

### Lag Tolerance
- **Production**: Aim for lag < 10 blocks
- **Alerting**: Trigger alert if lag > 100 blocks
- **Critical**: Halt if lag > 1000 blocks (investigate)

## Configuration Example

### ImporterConfig
```rust
ImporterConfig {
    importer_strategy: ImporterStrategy::Reexecution,
    external_rpc_url: "https://eth-mainnet.g.alchemy.com/v2/<KEY>",
    external_rpc_timeout: Duration::from_secs(30),
    external_rpc_max_retries: 3,
    importer_poll_interval: Duration::from_secs(1),
    importer_verify: true, // Halt on verification failure
}
```

## Notes

- All import strategies use `Miner.commit()` for block persistence
- Follower node does not participate in consensus (single-source-of-truth: external chain)
- Follower can serve read-only RPC queries while importing
- RPC queries always return the latest imported block (may lag behind external chain)
- Use `eth_syncing` to check if follower is caught up
- Follower can import from any Ethereum-compatible chain (Ethereum, Polygon, Arbitrum, etc.)
- BlockWithChanges requires custom external API (not available on public RPC endpoints)
