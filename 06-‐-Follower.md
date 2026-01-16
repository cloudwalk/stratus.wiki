# Importer/Follower Architecture

## Purpose
Explains the follower node block import mechanisms, including the three import strategies and the fetcher/supervisor architecture.

## Diagram

```mermaid
graph TB
    %% External chain
    ExternalChain[External Blockchain<br/>Ethereum/Polygon/L2]

    %% Blockchain client
    BlockchainClient[Blockchain Client<br/>HTTP/WebSocket RPC]

    ExternalChain -->|Blocks & Receipts| BlockchainClient

    %% Importer components
    subgraph Importer["Importer (Follower Mode)"]
        direction TB

        %% Supervisor and consensus
        Supervisor[Importer Supervisor<br/>Orchestrator]
        Consensus[Importer Consensus<br/>Lag Tracking]

        Supervisor <--> Consensus

        %% Fetchers
        subgraph Fetchers["Fetcher Components"]
            direction LR
            NumberFetcher[Number Fetcher<br/>Track external head]
            BlockFetcher[Block Fetcher<br/>Retrieve block data]
        end

        Supervisor --> NumberFetcher
        Supervisor --> BlockFetcher

        %% Import strategies
        subgraph Strategies["Import Strategies (Choose One)"]
            direction TB

            subgraph Strategy1["1. ReexecutionFollower"]
                direction TB
                R1[Fetch block + receipts]
                R2[Re-execute all transactions]
                R3[Verify state matches]
                R4[Save to storage]
                R1 --> R2 --> R3 --> R4
            end

            subgraph Strategy2["2. FakeLeader"]
                direction TB
                F1[Fetch block + receipts]
                F2[Re-execute all transactions]
                F3[Mine own block]
                F4[Save to storage]
                F1 --> F2 --> F3 --> F4
            end

            subgraph Strategy3["3. BlockWithChanges"]
                direction TB
                B1[Fetch block with state changes]
                B2[Apply pre-computed changes]
                B3[Skip execution]
                B4[Save to storage]
                B1 --> B2 --> B3 --> B4
            end
        end

        Supervisor --> Strategy1
        Supervisor --> Strategy2
        Supervisor --> Strategy3
    end

    %% Core services
    Executor[Executor]
    Miner[Miner]
    Storage[(StratusStorage)]
    Kafka[(Kafka)]

    %% Fetcher connections
    NumberFetcher <-->|Get latest block| BlockchainClient
    BlockFetcher <-->|Fetch block data| BlockchainClient

    %% Strategy connections to core services
    Strategy1 -->|Execute txs| Executor
    Strategy1 -->|Commit block| Miner
    Strategy2 -->|Execute txs| Executor
    Strategy2 -->|Mine & commit| Miner
    Strategy3 -.->|Skip execution| Executor
    Strategy3 -->|Commit block| Miner

    Executor -->|Read state| Storage
    Miner -->|Save block + changes| Storage

    Kafka -.->|Optional events| Supervisor

    %% Styling
    classDef importer fill:#E67E22,stroke:#A04000,stroke-width:2px,color:#fff
    classDef fetcher fill:#3498DB,stroke:#2874A6,stroke-width:2px,color:#fff
    classDef strategy fill:#9B59B6,stroke:#6C3483,stroke-width:2px,color:#fff
    classDef core fill:#4A90E2,stroke:#2E5C8A,stroke-width:2px,color:#fff
    classDef storage fill:#50C878,stroke:#2E7D4E,stroke-width:2px,color:#fff
    classDef external fill:#F5A623,stroke:#B87A1A,stroke-width:2px,color:#fff

    class Supervisor,Consensus importer
    class NumberFetcher,BlockFetcher fetcher
    class Strategy1,Strategy2,Strategy3,R1,R2,R3,R4,F1,F2,F3,F4,B1,B2,B3,B4 strategy
    class Executor,Miner core
    class Storage,Kafka storage
    class ExternalChain,BlockchainClient external
```

## Key Components

### Importer Supervisor
**File**: [`src/eth/follower/importer/importer_supervisor.rs`](../src/eth/follower/importer/importer_supervisor.rs)

The orchestrator for block importing:
- Coordinates fetchers to retrieve blocks from external chain
- Selects and invokes the appropriate import strategy
- Manages import loop and error handling
- Tracks import progress and lag

### Importer Consensus
**File**: [`src/eth/follower/consensus.rs`](../src/eth/follower/consensus.rs)

Tracks synchronization status:
- **Lag calculation**: Difference between external chain head and local head
- **Sync status**: Whether the follower is catching up or in sync
- **Exposed to RPC**: Used for `eth_syncing` responses
- **Health monitoring**: Alerts if lag exceeds thresholds

### Fetcher Components

#### Number Fetcher
**File**: [`src/eth/follower/importer/fetchers/`](../src/eth/follower/importer/fetchers/)

Monitors external chain head:
- Polls `eth_blockNumber` on external chain
- Detects when new blocks are available
- Signals Supervisor to start importing
- Configurable poll interval

#### Block Fetcher
**File**: [`src/eth/follower/importer/fetchers/`](../src/eth/follower/importer/fetchers/)

Retrieves block data:
- Calls `eth_getBlockByNumber` with full transaction details
- Optionally fetches `eth_getBlockReceipts` for receipts
- Handles retries and errors
- Returns structured block data

### Blockchain Client
**File**: [`src/infra/blockchain_client/`](../src/infra/blockchain_client/)

HTTP/WebSocket RPC client:
- Connects to external Ethereum-compatible node
- Supports both polling (HTTP) and streaming (WebSocket)
- Implements Ethereum JSON-RPC protocol
- Handles connection pooling and retries

## Import Strategies

### 1. ReexecutionFollower (Full Verification)
**File**: [`src/eth/follower/importer/importers/`](../src/eth/follower/importer/importers/)

**Purpose**: Re-execute all transactions to fully verify the block.

**Process**:
1. Fetch block and receipts from external chain
2. For each transaction in the block:
   - Execute transaction via Executor
   - Compare execution result with external receipt
   - Verify gas used, logs, and status match
3. If all verifications pass, call `Miner.commit()` to save block + changes to Storage
4. If verification fails, log error and retry or skip

**Use Cases**:
- Maximum security (verify external chain is correct)
- Audit mode (detect discrepancies)
- Testing import reliability

**Pros**:
- Full verification of external chain
- Catches execution bugs or malicious blocks

**Cons**:
- Slowest import speed (re-executes everything)
- High CPU and I/O usage

### 2. FakeLeader (Re-execute + Mine)
**File**: [`src/eth/follower/importer/importers/`](../src/eth/follower/importer/importers/)

**Purpose**: Behave like a leader node, but with transactions from external chain.

**Process**:
1. Fetch block from external chain
2. Extract transactions (but ignore external block metadata)
3. For each transaction:
   - Execute via Executor
   - Collect execution results
4. Call `mine_and_commit()` on Miner
5. Miner produces block with Stratus-specific metadata (different hash, timestamps)
6. Miner commits block + changes to Storage

**Use Cases**:
- Want to maintain Stratus-native block format
- Need different block metadata (timestamp, miner address, etc.)
- Testing Miner functionality in follower mode

**Pros**:
- Full control over block structure
- Can customize block metadata

**Cons**:
- Blocks won't match external chain exactly (different hashes)
- Slower than BlockWithChanges

### 3. BlockWithChanges (Fast Import)
**File**: [`src/eth/follower/importer/importers/`](../src/eth/follower/importer/importers/)

**Purpose**: Apply pre-computed state changes without re-executing transactions.

**Process**:
1. Fetch block **with state changes** from external source
   - Special API endpoint that provides execution changes
   - State changes: account modifications, slot updates, logs
2. Call `Miner.commit()` with block and pre-computed changes
3. Miner saves block + changes to Storage
4. Skip Executor entirely (changes already provided)

**Use Cases**:
- Fast synchronization (catching up quickly)
- Trusted external data source
- Replaying historical data

**Pros**:
- Fastest import speed (no execution overhead)
- Lower CPU usage

**Cons**:
- Requires external source to provide state changes
- No verification (trusts external data)
- Vulnerable to malicious state changes

## Strategy Selection

### Configuration
**File**: [`src/eth/follower/importer/importer_config.rs`](../src/eth/follower/importer/importer_config.rs)

The import strategy is chosen at startup via configuration:
```rust
pub enum ImporterStrategy {
    Reexecution,   // Full verification
    FakeLeader,    // Re-execute + mine
    BlockWithChanges, // Fast import
}
```

### Recommendation

| Scenario | Recommended Strategy |
|----------|---------------------|
| **Production follower** | ReexecutionFollower (verify blocks) |
| **Fast sync** | BlockWithChanges (if state changes available) |
| **Testing** | FakeLeader (test Miner in follower mode) |
| **Audit/Security** | ReexecutionFollower (full verification) |

## Data Flow: Block Import

### High-Level Flow
```
1. Number Fetcher detects new block (e.g., block #12345)
   ↓
2. Supervisor checks if block #12345 already exists locally
   ↓
3. If not, Supervisor calls Block Fetcher to retrieve block #12345
   ↓
4. Block Fetcher queries external chain and returns block data
   ↓
5. Supervisor selects import strategy (configured at startup)
   ↓
6. Strategy imports block:
   - ReexecutionFollower: Execute + verify
   - FakeLeader: Execute + mine
   - BlockWithChanges: Apply changes directly
   ↓
7. Block saved to Storage
   ↓
8. Importer Consensus updates lag status
   ↓
9. Supervisor moves to next block (#12346)
```

### Error Handling
- **Fetch failure**: Retry with backoff, log error
- **Execution mismatch** (ReexecutionFollower): Log discrepancy, optionally halt
- **Storage error**: Retry or halt import
- **Lag threshold exceeded**: Alert via metrics/logs

## Integration with Core Components

### With Executor
- **ReexecutionFollower**: Calls `Executor.import_external_block()` to re-execute transactions
- **FakeLeader**: Calls `Executor.execute_transaction()` for each transaction
- **BlockWithChanges**: Skips Executor entirely

### With Miner
- **ReexecutionFollower**: Calls `Miner.commit()` to save block with execution results
- **FakeLeader**: Calls `Miner.mine_block()` to produce Stratus-native block, then `Miner.commit()`
- **BlockWithChanges**: Calls `Miner.commit()` with pre-computed state changes

### With Storage
- All strategies save blocks via `Miner.commit()`, which calls `StratusStorage.save_block()`
- State changes are tracked in REVM journal during execution (if execution happens)
- Miner writes execution results to temporary storage
- Temporary storage is flushed to permanent storage when Miner calls `save_block()`

### With Kafka (Optional)
- Importer can optionally publish imported blocks to Kafka
- Useful for downstream consumers or event-driven architectures
- Configured separately from import strategy

## Performance Characteristics

| Strategy | Import Speed | CPU Usage | Verification Level |
|----------|--------------|-----------|-------------------|
| **ReexecutionFollower** | Slow (~50-200 ms/block) | High | Full (100%) |
| **FakeLeader** | Medium (~40-150 ms/block) | High | Execution only (no external verification) |
| **BlockWithChanges** | Fast (~10-50 ms/block) | Low | None (trust external data) |

*Times vary based on block size, transaction complexity, and hardware.*

## Metrics and Monitoring

### Key Metrics
- `importer_blocks_imported_total`: Total blocks imported
- `importer_import_duration`: Time to import each block
- `importer_lag_blocks`: Current lag behind external chain
- `importer_fetch_errors_total`: Failed fetch attempts
- `importer_verification_errors_total`: Execution mismatches (ReexecutionFollower)

### Tracing
- Each block import is traced for distributed tracing
- Includes fetch time, execution time, and save time
- Correlated with external chain block number

## Configuration Example

### ImporterConfig
```rust
ImporterConfig {
    importer_strategy: ImporterStrategy::Reexecution,
    external_rpc_url: "https://eth-mainnet.g.alchemy.com/v2/...",
    external_rpc_timeout: Duration::from_secs(30),
    external_rpc_max_retries: 3,
    importer_poll_interval: Duration::from_secs(1),
    kafka_config: Some(KafkaConfig { ... }), // Optional
}
```

## Notes

- The Importer is **only active in follower mode** (see diagram 02-node-modes.md)
- All import strategies save blocks via `Miner.commit()`
- Follower nodes **do not** accept `eth_sendRawTransaction` (write operations disabled)
- Lag is calculated as: `external_block_number - local_block_number`
- Importer runs in a continuous loop, polling for new blocks
- Supervisor handles import concurrency (typically imports one block at a time)
- BlockWithChanges requires external API support for state change diffs (not standard Ethereum RPC)
