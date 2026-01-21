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
    participant Kafka

    Note over Client,Kafka: Leader Node Transaction Flow

    %% Transaction submission
    Client->>RPC: eth_sendRawTransaction(signed_tx)
    activate RPC

    RPC->>RPC: Parse & validate JSON-RPC
    RPC->>RPC: Decode transaction (RLP)
    RPC->>RPC: Validate signature
    RPC->>RPC: Check chain ID

    RPC->>Executor: execute_local_transaction(tx)
    activate Executor

    Executor->>Executor: Create EvmTask
    Executor->>EVM: Send task to worker queue
    activate EVM

    EVM->>Storage: Read account state
    activate Storage
    Storage-->>EVM: Account (balance, nonce, code)
    deactivate Storage

    EVM->>Storage: Read contract slots
    activate Storage
    Storage-->>EVM: Slot values
    deactivate Storage

    EVM->>EVM: Execute in REVM
    Note over EVM: - Run bytecode<br/>- Track state changes in journal (NOT written)<br/>- Emit logs<br/>- Calculate gas

    EVM-->>Executor: EvmExecutionResult + ExecutionChanges
    deactivate EVM

    Executor->>Miner: save_execution(tx_execution)
    activate Miner

    Miner->>Storage: save_execution() to temporary storage
    activate Storage
    Note over Storage: Write to InMemory temp storage<br/>(pending transactions)
    Storage-->>Miner: Ok()
    deactivate Storage

    Miner-->>Executor: Ok()
    deactivate Miner

    Executor-->>RPC: tx_hash
    deactivate Executor

    RPC-->>Client: {"result": "0x<tx_hash>"}
    deactivate RPC

    Note over Client,Kafka: Transaction accepted and executed<br/>Block mining triggered based on configuration

    %% Mining process
    Note over Miner: Mining triggered based on configuration
    activate Miner

    Miner->>Miner: mine_local_and_commit()
    Note over Miner: - Collect pending txs from temp storage<br/>- Construct block header<br/>

    Miner->>Miner: commit_block(block)

    Miner->>Storage: save_block(block, changes)
    activate Storage

    Storage->>Storage: Acquire transient_state_lock (write)
    Note over Storage: Prevent concurrent reads

    Storage->>Storage: Flush temporary → permanent
    Note over Storage: - Commit account changes<br/>- Commit slot changes<br/>- Save transactions<br/>- Save receipts

    Storage->>Storage: Save block metadata
    Note over Storage: - Block header<br/>- Block number mapping<br/>- Transaction index

    Storage->>Storage: Clear temporary storage
    Note over Storage: Ready for next block

    Storage->>Storage: Release transient_state_lock

    Storage-->>Miner: Ok()
    deactivate Storage

    opt Kafka enabled
        Miner->>Kafka: Publish block event
        activate Kafka
        Note over Kafka: For downstream consumers
        deactivate Kafka
    end

    deactivate Miner

    Note over Client,Kafka: Block finalized, transaction confirmed
```
