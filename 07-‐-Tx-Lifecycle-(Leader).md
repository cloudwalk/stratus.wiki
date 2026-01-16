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

    Note over Client,Kafka: Transaction accepted and executed<br/>Mining triggered if automine enabled

    %% Mining process (automatic)
    opt Auto-mining enabled
        activate Miner
        Note over Miner: Triggered immediately or at interval

        Miner->>Miner: mine_local_and_commit()
        Note over Miner: - Collect pending txs from temp storage<br/>- Construct block header<br/>- Calculate state root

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
    end

    Note over Client,Kafka: Block finalized, transaction confirmed

    %% Client polling for receipt
    Client->>RPC: eth_getTransactionReceipt(tx_hash)
    activate RPC

    RPC->>Storage: read_transaction_receipt(tx_hash)
    activate Storage
    Storage-->>RPC: TransactionReceipt
    deactivate Storage

    RPC-->>Client: {"result": {...receipt...}}
    deactivate RPC

    Note over Client: Transaction confirmed!
```

## Transaction Lifecycle Stages

### Stage 1: Transaction Submission & Execution
**Duration**: ~1-50 ms

**Steps**:
1. Client creates signed transaction (off-chain)
2. Client calls `eth_sendRawTransaction` with RLP-encoded transaction
3. RPC Server receives request
4. RPC parses JSON-RPC and decodes transaction
5. RPC validates transaction:
   - Check signature (recover sender address)
   - Verify chain ID matches
6. **RPC calls `Executor.execute_local_transaction(tx)`** ← Key entry point
7. Executor creates `EvmTask` with transaction input
8. Executor sends task to worker queue
9. Available EVM worker picks up task
10. EVM worker executes transaction:
    - **Read phase** (from Storage):
      - Load sender account (balance, nonce, bytecode)
      - Load recipient account (if contract call)
      - Load contract storage slots as needed
    - **Execution phase** (in REVM):
      - Run REVM with transaction input
      - Execute bytecode operations
      - Track state changes in REVM's internal journal (**NOT written to storage**)
      - Emit logs (if any)
      - Calculate gas usage
11. EVM worker returns `EvmExecutionResult` with `ExecutionChanges` to Executor
12. **Executor calls `Miner.save_execution(tx_execution)`** ← Critical handoff
13. Miner writes execution to **temporary storage** (InMemory)
14. Miner returns success to Executor
15. Executor returns `tx_hash` to RPC
16. RPC responds to client with `tx_hash`

**File References**:
- `src/eth/rpc/rpc_server.rs:1208` - RPC calls Executor
- `src/eth/executor/executor.rs:440` - execute_local_transaction()
- `src/eth/executor/executor.rs:464` - Executor calls Miner.save_execution()
- `src/eth/miner/miner.rs:199` - save_execution() implementation

**Client State**: Transaction accepted and executed, waiting for block confirmation

### Stage 2: Block Mining & Finalization
**Duration**: Immediate (automine) or interval-based

**Mining Trigger Modes**:
- **Automine**: Block mined immediately after each transaction (fastest confirmation)
- **Interval**: Block mined periodically (e.g., every 1 second, batches transactions)
- **Manual**: Block mined on command (testing only)

**Steps**:
1. Miner triggers `mine_local_and_commit()`:
   - **Automatic**: Immediately after each transaction (automine) or at periodic interval
   - **Manual**: Via internal trigger (testing)
2. Miner collects all pending transactions from temporary storage
3. Miner constructs block:
   - **Block header**:
     - Block number (previous + 1)
     - Parent hash (hash of previous block)
     - Timestamp (current Unix time)
     - Gas used (sum of all transaction gas)
     - State root (calculated from state changes)
     - Logs bloom (bloom filter of all logs)
   - **Block body**:
     - List of transactions
     - List of receipts (one per transaction)
4. Miner calculates block hash
5. **Miner calls `Storage.save_block(block, changes)`** ← Single gateway for persistence
6. StratusStorage acquires write lock (`transient_state_lock`)
7. StratusStorage flushes temporary storage to permanent:
   - **Account changes**: Update RocksDB `accounts` column family
   - **Slot changes**: Update RocksDB `slots` column family
   - **Transaction data**: Save to RocksDB `transactions` column family
   - **Receipts**: Save to RocksDB `transactions` column family
   - **Logs**: Index logs for fast filtering
8. StratusStorage saves block metadata:
   - Block header to `blocks` column family
   - Block number → block hash mapping
   - Block hash → block number mapping
9. StratusStorage clears temporary storage (ready for next block)
10. StratusStorage releases write lock
11. Storage returns success to Miner
12. (Optional) Miner publishes block event to Kafka

**File References**:
- `src/eth/miner/miner.rs:262` - mine_local_and_commit()
- `src/eth/miner/miner.rs:297` - commit_block()
- `src/eth/storage/stratus_storage.rs:520` - save_block()

**Storage State**: Block permanently saved to RocksDB

### Stage 3: Receipt Retrieval (Client-Initiated)
**Duration**: ~1-5 ms

**Steps**:
1. Client polls `eth_getTransactionReceipt(tx_hash)`
2. RPC calls `Storage.read_transaction_receipt(tx_hash)`
3. StratusStorage queries RocksDB `transactions` column family
4. Storage returns receipt (or null if not yet mined)
5. RPC formats and returns receipt to client

**Receipt Contents**:
- `transactionHash`: Transaction hash
- `transactionIndex`: Index in block
- `blockHash`: Block hash
- `blockNumber`: Block number
- `from`: Sender address
- `to`: Recipient address (or null for contract creation)
- `cumulativeGasUsed`: Gas used up to this transaction
- `gasUsed`: Gas used by this transaction
- `contractAddress`: Address of created contract (if any)
- `logs`: Array of log entries
- `status`: Success (1) or failure (0)
- `effectiveGasPrice`: Gas price paid

## Timing Diagrams

### Automine Mode (Immediate Block Mining)

```
Time (ms)    Action
─────────────────────────────────────────────────────
0            Client sends eth_sendRawTransaction
1-5          RPC validates and forwards to Executor
5-50         Executor executes in EVM (reads storage)
50-55        Executor calls Miner.save_execution()
55-60        Miner writes to temp storage
60           Client receives tx_hash response

             [Automine triggered immediately]

60-65        Miner.mine_local_and_commit() triggered
65-70        Miner constructs block
70-120       StratusStorage.save_block() (flush temp→perm)
120-130      Kafka event published (optional)
130          Block finalized

             [Client polls for receipt]

150          Client sends eth_getTransactionReceipt
151-155      RPC queries Storage
155          Client receives receipt
```

**Total end-to-end**: ~150 ms

### Interval Mode (Batch Mining Every 1 Second)

```
Time (ms)    Action
─────────────────────────────────────────────────────
0            Client sends eth_sendRawTransaction (tx1)
1-5          RPC validates and forwards to Executor
5-50         Executor executes in EVM
50-55        Executor calls Miner.save_execution()
55-60        Miner writes to temp storage
60           Client receives tx_hash response

             [Multiple transactions arrive]

100          tx2 arrives, executes, saved to temp
200          tx3 arrives, executes, saved to temp
300          tx4 arrives, executes, saved to temp

             [Mining interval reached]

1000         Miner.mine_local_and_commit() triggered
1001-1010    Miner constructs block with tx1-tx4
1010-1060    StratusStorage.save_block() (flush temp→perm)
1060-1070    Kafka event published (optional)
1070         Block finalized

             [Client polls for receipt]

1100         Client sends eth_getTransactionReceipt
1101-1105    RPC queries Storage
1105         Client receives receipt
```

**Total end-to-end**: ~1100 ms (includes batching delay)

## Data Flow Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     LEADER NODE FLOW                         │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Client                                                      │
│    │                                                         │
│    │ eth_sendRawTransaction                                 │
│    ▼                                                         │
│  RPC Server                                                  │
│    │                                                         │
│    │ execute_local_transaction()                            │
│    ▼                                                         │
│  Executor ──────reads────▶ Storage (RocksDB + InMemory)     │
│    │                           ▲                            │
│    │                           │                            │
│    │ save_execution()          │                            │
│    ▼                           │                            │
│  Miner                         │                            │
│    │                           │                            │
│    │ write to temp             │                            │
│    ├───────────────────────────┘                            │
│    │                                                         │
│    │ mine_local_and_commit()                                │
│    │                                                         │
│    │ save_block()                                           │
│    ├───────────────────────────┐                            │
│    ▼                           │                            │
│  Storage                       │                            │
│    │                           │                            │
│    │ flush temp → perm         │                            │
│    └───────────────────────────┘                            │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

## Variations

### Automine Mode
- Block mined immediately after each transaction
- No batching delay
- Fastest confirmation (~50-150 ms)
- One transaction per block (higher storage overhead)
- Best for low-traffic environments or immediate confirmation needs

### Interval Mining Mode
- Block mined periodically (e.g., every 1 second)
- Transactions batched into blocks
- Higher throughput (multiple transactions per block)
- Slight delay for confirmation (up to interval duration)
- Better storage efficiency
- Best for high-traffic environments

### Manual Mining Mode (Testing Only)
- Mining triggered only by manual command
- Used for testing and development
- Predictable block production
- Allows inspection of pending transactions

## Error Scenarios

### Transaction Rejection (Before Execution)
**Causes**:
- Invalid signature
- Wrong chain ID
- Malformed transaction data

**Response**: `eth_sendRawTransaction` returns error immediately (no execution)

### Transaction Revert (During Execution)
**Causes**:
- Smart contract `require()` or `revert()` statement
- Assertion failure
- Out of gas
- Insufficient balance during execution

**Response**:
- Transaction still executed and saved
- Transaction included in block
- Receipt `status` = 0 (failure)
- Gas is still consumed
- State changes are reverted (REVM rolls back journal)

### Block Save Failure
**Causes**:
- RocksDB write error (disk full, I/O error)
- Corruption detected

**Response**:
- Miner logs error
- Block is not saved
- Transactions remain in temporary storage
- Retry on next mining cycle

## Performance Characteristics

| Stage | Typical Duration | Bottleneck |
|-------|------------------|------------|
| **RPC Validation** | 1-5 ms | Signature verification |
| **Executor → EVM** | 5-50 ms | EVM complexity, state reads |
| **Miner save_execution** | 1-5 ms | InMemory write |
| **Client Response** | 60 ms | *Transaction accepted* |
| **Block Mining** | 0-1000 ms | Mining mode (immediate vs interval) |
| **Block Construction** | 1-5 ms | Hashing, state root calculation |
| **Block Finalization** | 10-50 ms | RocksDB write (I/O) |
| **Event Publishing** | 1-10 ms | Kafka latency (optional) |
| **Total (automine)** | **70-130 ms** | **RocksDB I/O** |
| **Total (interval)** | **1000-1100 ms** | **Mining interval** |

## Throughput Analysis

### Automine Mode
- **Throughput**: 1 tx per block
- **Blocks per second**: ~7-14 (depends on execution time)
- **TPS**: ~7-14 (limited by one tx per block)

### Interval Mode (1 second intervals)
- **Throughput**: Multiple txs per block
- **Blocks per second**: 1
- **TPS**: Limited by EVM execution time and block gas limit
  - Simple transfers: 500-1000 TPS
  - Complex contracts: 50-100 TPS
  - **Target**: 2,500 TPS writes, 10,000 TPS reads

## Notes

- Transaction submission returns immediately with `tx_hash` after execution completes (not after block finalization)
- Client must poll `eth_getTransactionReceipt` to check if transaction is mined (included in finalized block)
- Block production is autonomous (no external consensus mechanism)
- Leader node does not coordinate with other nodes (single-node operation or assumes authority)
- Executor reads from storage; it returns ExecutionChanges to Miner, which writes them
- State changes are tracked in REVM's journal during execution
- All block persistence goes through `Miner.commit()` → `Storage.save_block()`
