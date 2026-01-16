# Executor Architecture

## Purpose
Shows how parallel EVM execution is managed through the Executor component, including the EVM instance pool, task scheduling, and integration with storage and miner.

## Diagram

```mermaid
graph TB
    %% External components
    RPC[RPC Server]
    Miner[Miner]
    Importer[Importer]

    %% Executor main component
    subgraph Executor["Executor"]
        direction TB

        API["Executor API<br/>• execute_transaction<br/>• execute_call<br/>• import_external_block"]

        Evms["EVM Pool Manager"]

        subgraph "EVM Worker Pool"
            direction LR
            EVM1[EVM Instance 1<br/>REVM]
            EVM2[EVM Instance 2<br/>REVM]
            EVM3[EVM Instance N<br/>REVM]
        end

        TaskQueue["Task Queue<br/>crossbeam_channel"]
        InspectorQueue["Inspector Queue<br/>debug/trace tasks"]

        API --> TaskQueue
        API --> InspectorQueue
        TaskQueue --> Evms
        InspectorQueue --> Evms
        Evms --> EVM1
        Evms --> EVM2
        Evms --> EVM3
    end

    %% Storage and Miner connections
    Storage[(StratusStorage)]

    RPC -->|eth_sendRawTransaction: execute_local_transaction| API
    RPC -->|eth_call| API
    RPC -->|eth_estimateGas| API
    Importer -->|import_external_block| API
    API -->|save_execution: Results + Changes| Miner

    EVM1 -->|Read State| Storage
    EVM2 -->|Read State| Storage
    EVM3 -->|Read State| Storage

    Evms -->|Results| TaskQueue
    TaskQueue -->|Results available via channel| API
    API -->|Return| RPC
    API -->|Return| Importer

    %% EVM Task lifecycle
    subgraph "EVM Task Lifecycle"
        direction TB
        CreateTask[Create EvmTask<br/>with input & response channel]
        SendToQueue[Send to Task Queue]
        PickupByWorker[Worker picks up task]
        ExecuteInEVM[Execute in EVM<br/>REVM execution]
        UpdateState[Update temporary state]
        SendResult[Send result via channel]

        CreateTask --> SendToQueue
        SendToQueue --> PickupByWorker
        PickupByWorker --> ExecuteInEVM
        ExecuteInEVM --> UpdateState
        UpdateState --> SendResult
    end

    %% Styling
    classDef executor fill:#4A90E2,stroke:#2E5C8A,stroke-width:2px,color:#fff
    classDef evm fill:#9B59B6,stroke:#6C3483,stroke-width:2px,color:#fff
    classDef storage fill:#50C878,stroke:#2E7D4E,stroke-width:2px,color:#fff
    classDef external fill:#F5A623,stroke:#B87A1A,stroke-width:2px,color:#fff
    classDef flow fill:#E67E22,stroke:#A04000,stroke-width:2px,color:#fff

    class API,Evms,TaskQueue,InspectorQueue executor
    class EVM1,EVM2,EVM3 evm
    class Storage storage
    class RPC,Miner,Importer external
    class CreateTask,SendToQueue,PickupByWorker,ExecuteInEVM,UpdateState,SendResult flow
```

## Key Components

### Executor (Main Struct)
**File**: [`src/eth/executor/executor.rs`](../src/eth/executor/executor.rs)

The main orchestrator for EVM execution, managing:
- Pool of EVM instances for parallel execution
- Task queues for execution requests
- Integration with StratusStorage and Miner
- Execution result tracking

### EVM Instances
**File**: [`src/eth/executor/evm.rs`](../src/eth/executor/evm.rs)

Individual EVM execution engines:
- **Implementation**: REVM (Rust Ethereum Virtual Machine)
- **Parallelism**: Multiple instances run concurrently in separate threads
- **State Access**: Each instance reads/writes through StratusStorage
- **Execution**: Handles both transactions and static calls

### EVM Pool Manager (Evms)
**File**: [`src/eth/executor/executor.rs:98`](../src/eth/executor/executor.rs#L98)

Manages the pool of EVM workers:
- Spawns EVM worker threads at initialization
- Distributes tasks across available workers via channels
- Handles both execution tasks and inspector tasks (debug/trace)

### Task Queue System
- **EvmTask**: Transaction execution requests with response channels
- **InspectorTask**: Debug/trace requests (e.g., `debug_traceTransaction`)
- **Channels**: Uses `crossbeam_channel` for efficient multi-producer, multi-consumer communication
- **Response**: Each task includes a `oneshot` channel for returning results

## Execution Flow Types

### 1. Transaction Execution (Leader Mode)
```
RPC → Executor.execute_local_transaction()
         ↓
      Create EvmTask
         ↓
      Send to Task Queue
         ↓
      EVM Worker picks up task
         ↓
      Execute in REVM (reads storage only)
         ↓
      Track state changes in REVM journal (NOT written to storage)
         ↓
      Return TransactionExecution with ExecutionChanges
         ↓
      Executor → Miner.save_execution(tx_execution)
         ↓
      Miner writes to temporary storage
```

### 2. Call Execution (eth_call)
```
RPC → Executor.execute_call()
       ↓
    Create EvmTask (read-only)
       ↓
    Send to Task Queue
       ↓
    EVM Worker picks up task
       ↓
    Execute in REVM (no state changes)
       ↓
    Read state from StratusStorage
       ↓
    Return CallOutput
       ↓
    RPC receives result
```

### 3. Block Import (Follower Mode)
```
Importer → Executor.import_external_block()
            ↓
         For each transaction in block:
            ↓
         Create EvmTask
            ↓
         Send to Task Queue
            ↓
         EVM Worker executes
            ↓
         Collect all results
            ↓
         Return BlockExecution
            ↓
         Importer saves to storage
```

## EvmTask Structure

### EvmTask Fields
```rust
pub struct EvmTask {
    pub span: Span,                                           // Span for context tracking
    pub input: EvmInput,                                      // Transaction/call input data
    pub response_tx: oneshot::Sender<EvmExecutionResult>,    // Channel to send result back
}
```

### EvmInput Types
- **Transaction**: Full transaction to be executed and committed
- **Call**: Read-only call that doesn't modify state
- **EstimateGas**: Execution to determine gas requirements
- **DebugTrace**: Execution with detailed step-by-step tracing

### EvmExecutionResult
Contains:
- **ExecutionResult**: Success/revert/halt status
- **Gas used**: Actual gas consumed
- **Output**: Return data from execution
- **Logs**: Event logs emitted
- **State changes**: Modified accounts and slots

## Parallelism and Concurrency

### Worker Pool Sizing
- Default: Number of CPU cores
- Configurable via `ExecutorConfig.executor_evms`
- Each worker is a dedicated OS thread

### Task Distribution
- Tasks are distributed via `crossbeam_channel`
- Workers pull tasks from shared queue (work-stealing)
- No task affinity; any worker can execute any task

### State Synchronization
- **Read operations**: Multiple workers can read from StratusStorage concurrently
- **State tracking**: REVM tracks state changes internally in its journal (not written to storage)
- **Lock coordination**: StratusStorage manages locks internally (see diagram 03-storage-architecture.md)

### Parallelism Strategy
- **Within a block (Leader)**: Serial execution (transactions must execute in order)
- **Across blocks (Follower)**: Can parallelize block imports
- **For calls**: Fully parallel (no state modifications)

## Integration Points

### With StratusStorage
- Read operations: `read_account`, `read_slot`
- Changes tracked internally by REVM and returned as ExecutionChanges
- Point-in-time queries: Can execute calls at historical block numbers

### With Miner
- RPC calls `Executor.execute_local_transaction()` for each transaction
- Executor executes and returns `TransactionExecution` with:
  - Receipt data (status, gas used, logs)
  - ExecutionChanges (state diffs: accounts/slots modified)
- Executor calls `Miner.save_execution(tx_execution)` after execution
- Miner writes to temporary storage, then commits to permanent via `storage.save_block()`

### With Importer
- Importer calls `Executor.import_external_block()` with external block data
- Executor re-executes or applies state changes based on import strategy
- Returns aggregated execution results for the entire block

## Inspector Tasks (Debug/Trace)

### Purpose
Special execution mode for debugging and transaction tracing.

### Inspector Queue
Separate queue for inspector tasks to avoid blocking regular execution.

### Supported Traces
- **GethTrace**: Geth-compatible debug traces
- **Options**: `GethDebugTracingOptions` for trace configuration
- **Use cases**: `debug_traceTransaction`, `debug_traceCall`

### Execution
Inspector tasks run with additional instrumentation:
- Step-by-step EVM operation tracking
- Memory and stack snapshots
- Gas usage breakdown

## Configuration

### ExecutorConfig
**File**: [`src/eth/executor/executor_config.rs`](../src/eth/executor/executor_config.rs)

Key settings:
- `executor_evms`: Number of EVM worker instances
- `executor_reject_not_contract`: Reject calls to non-contract addresses
- `executor_chain_id`: Chain ID for transaction validation

## Performance Characteristics

| Operation | Latency | Parallelism |
|-----------|---------|-------------|
| **Transaction execution** | ~1-10 ms | Serial within block, parallel across blocks |
| **eth_call** | ~0.5-5 ms | Fully parallel |
| **eth_estimateGas** | ~1-10 ms | Fully parallel |
| **debug_traceTransaction** | ~10-100 ms | Parallel (separate queue) |

## Notes

- The Executor is initialized once at startup and shared via `Arc` across components
- EVM workers run for the entire lifetime of the Stratus process
- REVM is the underlying execution engine; Stratus wraps it with additional logic
- All state changes during execution go to the temporary storage layer first
- State is only committed to permanent storage when Miner saves the block
