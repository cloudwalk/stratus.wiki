# System Architecture Overview

## Purpose
Provides a high-level view of the Stratus blockchain infrastructure, showing the main components and their relationships.

## Diagram

```mermaid
graph TB
    %% External clients
    Client[JSON-RPC Client]

    %% Core Stratus components
    RPC[RPC Server<br/>HTTP & WebSocket]
    Executor[Executor<br/>EVM/REVM]
    Miner[Miner<br/>Block Production & Persistence]
    Storage[(StratusStorage<br/>RocksDB + In-Memory)]

    %% External services
    Kafka[(Kafka<br/>Event Streaming)]

    %% Follower Mode Components
    subgraph FollowerMode[" Follower Mode Components "]
        ExternalChain[External Blockchain]
        BlockchainClient[Blockchain Client]
        Importer[Importer<br/>Block Import - Follower Only]

        ExternalChain -->|Blocks| BlockchainClient
        BlockchainClient -->|Fetch Blocks| Importer
    end

    %% External connections
    Client <-->|JSON-RPC| RPC
    Miner -.->|Publish Events| Kafka

    %% Internal flows - Leader mode
    RPC -->|Submit Tx: execute_local_transaction| Executor
    RPC -->|Execute Call: execute_local_call| Executor
    RPC -->|Query State| Storage

    Executor -->|Read State Only| Storage
    Executor -->|save_execution: Results + Changes| Miner
    Miner -->|Write to Temp Storage| Storage
    Miner -->|save_block: Flush Temp → Perm| Storage

    %% Importer flows - Reexecution mode (solid lines)
    Importer -->|1. Reexecution Mode:<br/>Execute Block| Executor
    Importer -->|2. Mine Block| Miner

    %% Importer flows - Replication mode (dashed lines)
    Importer -.->|Replication Mode:<br/>Commit with Pre-computed Changes| Miner

    %% Styling
    classDef coreComponent fill:#4A90E2,stroke:#2E5C8A,stroke-width:2px,color:#fff
    classDef storage fill:#50C878,stroke:#2E7D4E,stroke-width:2px,color:#fff
    classDef external fill:#F5A623,stroke:#B87A1A,stroke-width:2px,color:#fff

    class RPC,Executor,Miner,Importer coreComponent
    class Storage,Kafka storage
    class Client,ExternalChain,BlockchainClient external
```

## Key Components

### Core Services
- **RPC Server**: Entry point for JSON-RPC requests (HTTP and WebSocket)
- **Executor**: Executes EVM transactions using parallel REVM instances
- **StratusStorage**: Unified storage facade managing RocksDB (permanent) and In-Memory (temporary) backends
- **Miner**: Constructs and produces blocks from executed transactions
- **Importer**: Follower-mode component that imports blocks from external blockchains

### External Services
- **Kafka**: Event streaming for ledger events and block notifications
- **Blockchain Client**: HTTP/WebSocket client for connecting to external blockchain nodes (used by Importer)

## Notes

### Leader Mode Transaction Flow
1. RPC receives `eth_sendRawTransaction`
2. RPC calls `Executor.execute_local_transaction(tx)`
3. Executor executes in EVM (reads storage only)
4. Executor calls `Miner.save_execution(tx_execution)` with ExecutionChanges
5. Miner writes to temporary storage
6. Miner triggers block mining (if automine enabled)
7. Miner calls `Storage.save_block()` to flush temp → permanent

### Node Modes
- **Leader nodes** run: RPC → Executor (with save_execution) → Miner → Storage
- **Follower nodes** use the Importer component, which has two operating modes:

### Importer Modes

#### 1. Reexecution Mode (ReexecutionWorker)
- Fetches blocks from external blockchain via Blockchain Client
- Re-executes all transactions through the Executor
- Validates execution matches external receipts
- Uses Miner to produce and commit blocks
- Flow: `Importer → Executor (execute) → Miner (mine) → Miner (commit) → Storage`
- Most common follower configuration

#### 2. Replication Mode (ReplicationWorker)
- Receives blocks with pre-computed execution changes
- Skips transaction execution
- Commits blocks through Miner
- Flow: `Importer → Miner (commit) → Storage`
- Used when execution changes are provided by trusted source

### Additional Notes
- Both importer modes publish events to Kafka
