# Transaction Lifecycle (Leader Node)

## Purpose
Shows how a transaction flows through the system on a leader node, from RPC submission to block finalization and event publishing.

## Diagram

```mermaid
sequenceDiagram
    participant Client as JSON-RPC Client
    participant RPC as RPC Server
    participant Executor
    participant EVM as EVM Worker
    participant Storage as StratusStorage
    participant Miner

    Note over Client,Miner: Leader Node Transaction Flow

    %% Transaction submission
    Client->>RPC: eth_sendRawTransaction(signed_tx)
    activate RPC

    RPC->>RPC: Parse & validate transaction

    RPC->>Executor: execute_local_transaction(tx)
    activate Executor

    Executor->>Executor: Create EvmTask
    Executor->>EVM: Send task to worker queue
    activate EVM

    EVM->>EVM: Execute in REVM

    EVM->>Storage: Read account state
    activate Storage
    Storage-->>EVM: Account (balance, nonce, code)
    deactivate Storage

    EVM->>Storage: Read contract slots
    activate Storage
    Storage-->>EVM: Slot values
    deactivate Storage

    NOTE over EVM: Several reads may be triggered during contract execution

    EVM-->>Executor: EvmExecutionResult + ExecutionChanges
    deactivate EVM

    Executor->>Miner: save_execution(tx_execution)
    activate Miner

    Miner->>Storage: save_execution() to temporary storage
    activate Storage
    Note over Storage: Write to InMemory temp storage<br/>(pending transactions)
    Storage-->>Miner: Ok()
    deactivate Storage
    Miner-->>RPC: notify subscribers
    Miner-->>Executor: Ok()
    deactivate Miner

    Executor-->>RPC: tx_hash
    deactivate Executor

    RPC-->>Client: {"result": "0x<tx_hash>"}
    deactivate RPC

    Note over Client,Miner: Transaction accepted and executed<br/>Block mining triggered based on configuration

    %% Mining process
    Note over Miner: Mining triggered based on configuration
    activate Miner

    Miner->>Miner: mine_local_and_commit()
    Miner->>Miner: mine_local()

    Miner->>Storage: finish_pending_block()
    activate Storage
    NOTE over Storage: Flush pending block from temporary storage and create a new pending block
    Storage-->>Miner: PendingBlock
    deactivate Storage

    Miner->>Miner: commit_block(block)
    


    Miner->>Storage: save_block(block, changes)
    activate Storage

    NOTE over Storage: Perform sanity checks and save blocks + changes to rocksdb

    Storage-->>Miner: Ok()
    deactivate Storage

    Miner-->>RPC: notify subscribers

    deactivate Miner

    Note over Client,Miner: Block finalized, transaction persisted
```
