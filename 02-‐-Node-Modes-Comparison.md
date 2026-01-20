# Node Modes Comparison

## Purpose
Shows the architectural differences between Leader and Follower node configurations, highlighting which components are active in each mode.

## Diagram

```mermaid
graph TB
    %% External Components
    L_Client[JSON-RPC Client]
    F_Client[JSON-RPC Client]
    F_External[External Chain<br/>Usually Leader Stratus]

    subgraph "Leader Node"
        direction TB
        L_RPC[RPC Server]
        L_Executor[Executor]
        L_Miner[Miner]
        L_Storage[(StratusStorage)]

        %% RPC Query Flow
        L_RPC <-->|Execute Call<br/>Return Results| L_Executor
        L_RPC -->|Query State| L_Storage

        %% Transaction Submission Flow
        L_RPC -->|Execute Tx| L_Executor
        L_Executor -->|Save Execution| L_Miner
        L_Executor -->|Read State| L_Storage
        L_Miner -->|Write to Temp<br/>Mine & Commit| L_Storage
    end

    subgraph "Follower Node - Query Flow"
        direction TB
        F_RPC[RPC Server<br/>Read-Only]
        F_Executor_Query[Executor]
        F_Storage_Query[(StratusStorage)]

        %% Query Flow
        F_RPC -->|Execute Call| F_Executor_Query
        F_Executor_Query -->|Return Results| F_RPC
        F_RPC -->|Query State| F_Storage_Query
        F_Executor_Query -->|Read State| F_Storage_Query
    end

    subgraph "Follower Node - Import Flow"
        direction TB
        F_Importer[Importer]
        F_BlockchainClient[Blockchain Client]
        F_Executor_Import[Executor]
        F_Miner[Miner<br/>Commit Only]
        F_Storage_Import[(StratusStorage)]
        F_Kafka[(Kafka)]

        %% Import Flow - Importer orchestrates
        F_Importer -->|Orchestrate:<br/>Re-execute Txs| F_Executor_Import
        F_Executor_Import -->|Execution Results| F_Importer
        F_Importer -->|Orchestrate:<br/>Commit Block| F_Miner
        F_BlockchainClient -->|Fetch Data| F_Importer
        F_Executor_Import -->|Read State| F_Storage_Import
        F_Miner -->|Write Block| F_Storage_Import
        F_Importer -->|Publish Events| F_Kafka
    end

    %% External to Internal Connections
    L_Client <-->|eth_call<br/>eth_getBalance<br/>eth_getLogs| L_RPC
    L_Client -->|eth_sendRawTransaction| L_RPC

    F_Client <-->|RPC Queries| F_RPC

    F_External -.->|Blocks & Receipts| F_BlockchainClient

    %% Cross-node communication
    F_Client -->|eth_sendRawTransaction| F_RPC
    F_RPC -.->|Forward to Leader| L_RPC

    %% Shared Storage (visual connection)
    F_Storage_Query -.->|Same Storage| F_Storage_Import

    %% Styling
    classDef leader fill:#4A90E2,stroke:#2E5C8A,stroke-width:2px,color:#fff
    classDef follower fill:#E67E22,stroke:#A04000,stroke-width:2px,color:#fff
    classDef storage fill:#50C878,stroke:#2E7D4E,stroke-width:2px,color:#fff
    classDef external fill:#F5A623,stroke:#B87A1A,stroke-width:2px,color:#fff
    classDef entrypoint fill:#9B59B6,stroke:#6C3483,stroke-width:3px,color:#fff

    class L_RPC,L_Executor,L_Miner leader
    class F_RPC,F_Executor_Query,F_Executor_Import,F_Miner follower
    class L_Storage,F_Storage_Query,F_Storage_Import,F_Kafka storage
    class L_Client,F_Client,F_BlockchainClient,F_External external
    class F_Importer entrypoint
```

## Key Differences

### Leader Node
- **Purpose**: Produces new blocks from incoming transactions
- **Active Components**:
  - RPC Server (full read/write)
  - Executor (transaction execution)
  - Miner (block production)
  - StratusStorage

- **Data Flow**:
  1. Client submits transaction via RPC (`eth_sendRawTransaction`)
  2. RPC passes transaction to Executor
  3. Executor executes transaction in EVM (background thread)
  4. Executor passes execution result to Miner (`save_execution`)
  5. Miner writes execution to temporary storage (in-memory)
  6. If automine enabled: Miner mines and commits block to permanent storage (RocksDB)

- **Characteristics**:
  - Accepts `eth_sendRawTransaction` (write operations)
  - Autonomous block production (automine mode or manual mining)
  - Executor reads state; Miner writes state
  - Two-tier storage: temporary (pending transactions) → permanent (committed blocks)
  - No external blockchain dependency

### Follower Node
- **Purpose**: Replicates blockchain state from an external chain (typically a Leader Stratus node)
- **Active Components**:
  - RPC Server (read-only queries)
  - Importer (block importing)
  - Executor (re-execution or validation)
  - Miner (commit operations only, no block production)
  - StratusStorage
  - Blockchain Client (external chain connection)
  - Kafka (event publishing)

- **Data Flow (Import Flow)**:
  1. Blockchain Client fetches blocks and receipts from external chain
  2. Importer processes import based on strategy:
     - **Reexecution**: Re-execute all transactions via Executor
     - **FakeLeader**: Re-execute + mine own block
     - **BlockWithChanges**: Apply pre-computed state changes
  3. Importer calls Executor to execute transactions (if needed)
  4. Executor executes transactions, tracks changes in REVM journal
  5. Executor returns execution results with ExecutionChanges to Importer
  6. Importer calls `Miner.commit(block, changes)`
  7. Miner writes to temporary storage then commits block to permanent Storage
  8. Importer publishes events to Kafka (optional)
  9. RPC serves read-only queries from Storage (separate flow)

- **Characteristics**:
  - Forwards `eth_sendRawTransaction` to Leader node (does not process locally)
  - Accepts read operations: `eth_call`, `eth_getBalance`, `eth_getLogs`, etc.
  - Depends on external blockchain for new blocks
  - Uses Miner for block commits only (no autonomous block production)
  - Publishes ledger events to Kafka for downstream consumers (optional)
  - Tracks consensus lag with external chain

## Configuration Differences

| Aspect | Leader Node | Follower Node |
|--------|-------------|---------------|
| **Config Required** | `miner`, `executor`, `storage` | `importer`, `executor`, `miner`, `storage` |
| **Miner Role** | Block production + commit | Commit only (no production) |
| **Importer Active** | No | Yes |
| **Kafka** | No | Optional (for ledger events) |
| **Blockchain Client** | No | Yes |
| **RPC Write Operations** | Enabled | Forwarded to Leader |
| **Block Source** | Self-produced | External chain (usually Leader Stratus) |

## Notes

- **Shared Components**: Although shown separately for clarity, Executor and Storage are the same instances serving both flows
- Both modes use the same Executor for EVM execution
  - Executor executes transactions and reads state
  - Miner handles all writes to storage
  - Executor uses background thread pools for parallel execution
- Both modes use the same Miner for state persistence
  - Leader: Receives executions from Executor, mines blocks, commits to storage
  - Follower: Receives blocks from Importer, commits to storage (no mining)
- Both modes use the same StratusStorage interface with two tiers:
  - Temporary storage: In-memory pending block state
  - Permanent storage: RocksDB persisted blockchain data
- Follower mode can operate in different import strategies (see diagram 06-importer-architecture.md)
- Only Follower nodes can publish ledger events to Kafka for downstream consumers
- External chain is typically a Leader Stratus node, but can be any Ethereum-compatible chain
- RPC Server in follower mode forwards `eth_sendRawTransaction` to the Leader node instead of processing locally
