# System Architecture Overview

## Purpose
Provides a high-level view of the Stratus blockchain infrastructure, showing the main components and their relationships in both Leader and Follower modes.

## Leader Mode Architecture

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

    %% External connections
    Client <-->|JSON-RPC| RPC
    Miner -.->|Publish Events| Kafka

    %% Internal flows - Leader mode
    RPC -->|Submit Tx| Miner
    RPC -->|Execute Call| Executor
    RPC -->|Query State| Storage

    Miner -->|Execute Tx| Executor
    Executor -->|Read/Write State| Storage
    Executor -->|Results + Changes| Miner
    Miner -->|Save Block + Changes| Storage

    %% Styling
    classDef coreComponent fill:#4A90E2,stroke:#2E5C8A,stroke-width:2px,color:#fff
    classDef storage fill:#50C878,stroke:#2E7D4E,stroke-width:2px,color:#fff
    classDef external fill:#F5A623,stroke:#B87A1A,stroke-width:2px,color:#fff

    class RPC,Executor,Miner coreComponent
    class Storage,Kafka storage
    class Client external
```

## Follower Mode Architecture

```mermaid
graph TB
    %% External clients
    Client[JSON-RPC Client<br/>Read-Only]
    ExternalChain[External Blockchain]

    %% Core Stratus components
    RPC[RPC Server<br/>HTTP & WebSocket<br/>Read-Only]
    Executor[Executor<br/>EVM/REVM]
    Miner[Miner<br/>Block Persistence]
    Importer[Importer<br/>Block Import]
    Storage[(StratusStorage<br/>RocksDB + In-Memory)]

    %% External services
    BlockchainClient[Blockchain Client]

    %% External connections
    Client <-->|JSON-RPC Queries| RPC
    ExternalChain -->|Blocks| BlockchainClient
    BlockchainClient -->|Fetch Blocks| Importer

    %% Internal flows - Follower mode
    RPC -->|Execute Call| Executor
    RPC -->|Query State| Storage

    %% Importer flows - Reexecution mode (solid lines)
    Importer -->|1. Reexecution Mode:<br/>Execute Block| Executor
    Importer -->|2. Mine Block| Miner

    %% Importer flows - Replication mode (dashed lines)
    Importer -.->|Replication Mode:<br/>Commit with Pre-computed Changes| Miner

    Executor -->|Read/Write State| Storage
    Executor -->|Results + Changes| Miner
    Miner -->|Save Block + Changes| Storage

    %% Styling
    classDef coreComponent fill:#4A90E2,stroke:#2E5C8A,stroke-width:2px,color:#fff
    classDef storage fill:#50C878,stroke:#2E7D4E,stroke-width:2px,color:#fff
    classDef external fill:#F5A623,stroke:#B87A1A,stroke-width:2px,color:#fff

    class RPC,Executor,Miner,Importer coreComponent
    class Storage storage
    class Client,ExternalChain,BlockchainClient external
```

## Key Components

### Core Services
- **RPC Server**: Entry point for JSON-RPC requests (HTTP and WebSocket)
- **Executor**: Executes EVM transactions using parallel REVM instances
- **StratusStorage**: Unified storage facade managing RocksDB (permanent) and In-Memory (temporary) backends
- **Miner**: Leader mode - produces blocks; Follower mode - persists imported blocks
- **Importer**: Follower-mode component that imports blocks from external blockchains

### External Services
- **Kafka**: Event streaming for ledger events and block notifications (Leader mode)
- **Blockchain Client**: HTTP/WebSocket client for connecting to external blockchain nodes (Follower mode)

## Leader Mode

### Components
- **RPC Server**: Full read/write operations
- **Miner**: Autonomous block production from transaction mempool
- **Executor**: Executes transactions submitted via RPC
- **Storage**: Persists self-produced blocks and state changes
- **Kafka**: Optional event publishing for downstream consumers

### Data Flow
1. Client submits transaction via RPC
2. Miner queues transaction and triggers execution
3. Executor runs transaction through EVM
4. Miner constructs block with execution results
5. Block and state changes saved to Storage
6. Events optionally published to Kafka

## Follower Mode

### Components
- **RPC Server**: Read-only operations (write operations rejected)
- **Importer**: Fetches and imports blocks from external blockchain
- **Blockchain Client**: Connects to external chain
- **Executor**: Re-executes transactions (Reexecution mode only)
- **Miner**: Persists imported blocks
- **Storage**: Stores imported blocks and state changes

### Import Modes

#### 1. Reexecution Mode (Default)
- Fetches blocks from external blockchain via Blockchain Client
- Re-executes all transactions through the Executor
- Validates execution matches external receipts
- Flow: `Importer → Executor (execute) → Miner (commit) → Storage`

#### 2. Replication Mode
- Receives blocks with pre-computed execution changes
- Skips Executor entirely
- Flow: `Importer → Miner (commit) → Storage`
