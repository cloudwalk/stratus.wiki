# Executor Architecture

## Overview

The Executor is Stratus's EVM execution orchestrator, managing parallel execution through a 4-queue architecture powered by REVM. Transactions execute serially (1 worker), while calls execute in parallel (50+ workers per queue).

**Files**: `src/eth/executor/executor.rs`, `src/eth/executor/evm.rs`

## Architecture Diagram

```mermaid
graph TB
    RPC[RPC Server]
    Importer[Importer]

    subgraph Executor
        API[execute_local_transaction<br/>execute_local_call<br/>trace_transaction]

        Router{EvmRoute}

        TxQ[TX Queue<br/>1 worker<br/>serial]
        CallPresQ[Call Present Queue<br/>N workers default: 50<br/>parallel]
        CallPastQ[Call Past Queue<br/>N workers default: 50<br/>parallel]
        InspQ[Inspector Queue<br/>N workers default: 50<br/>parallel]

        TxWorker[REVM<br/>Transaction]
        CallWorkers[REVM Pool<br/>Call]
        InspWorker[REVM Pool<br/>+Tracer]
    end

    Storage[(Storage)]
    Miner[Miner]

    RPC --> API
    Importer --> API
    API --> Router

    Router -->|Transaction| TxQ
    Router -->|CallPresent| CallPresQ
    Router -->|CallPast| CallPastQ
    API -->|debug_trace*| InspQ

    TxQ --> TxWorker
    CallPresQ --> CallWorkers
    CallPastQ --> CallWorkers
    InspQ --> InspWorker

    TxWorker --> Storage
    CallWorkers --> Storage
    InspWorker --> Storage

    TxWorker -->|save_execution| Miner

    classDef queue fill:#E74C3C,stroke:#922B21,color:#fff
    classDef worker fill:#9B59B6,stroke:#6C3483,color:#fff
    class TxQ,CallPresQ,CallPastQ,InspQ queue
    class TxWorker,CallWorkers,InspWorker worker
```

## Core Components

### Four-Queue System

**Transaction Queue** (serial)
- 1 worker (not configurable)
- Enforces serial execution for state consistency
- Protected by `ExecutorLocks.transaction` mutex
- Handles: `eth_sendRawTransaction`, block imports

**Call Present Queue** (parallel)
- N workers (configurable via `call_present_evms`, default: 50)
- Workers use `EvmKind::Call` (relaxed validation)
- Multiple worker threads share a single unbounded channel
- Handles: `eth_call`, `eth_estimateGas` on pending blocks

**Call Past Queue** (parallel)
- N workers (configurable via `call_past_evms`, default: 50)
- Workers use `EvmKind::Call` (relaxed validation)
- Multiple worker threads share a single unbounded channel
- Handles: `eth_call`, `eth_estimateGas` on mined blocks

**Inspector Queue** (parallel)
- N workers (configurable via `inspector_evms`, default: 50)
- Workers use `EvmKind::Call` with tracing instrumentation
- Multiple worker threads share a single unbounded channel
- Handles: `debug_traceTransaction`, Geth tracers

### Routing Logic (EvmRoute)

```rust
pub enum EvmRoute {
    Transaction,   // → tx queue
    CallPresent,   // → call_present queue
    CallPast,      // → call_past queue
}
```

**Decision tree**:
- Transactions → `Transaction` queue
- Calls with `PointInTime::Pending` → `CallPresent` queue
- Calls with `PointInTime::Mined*` → `CallPast` queue

**Why separate call queues?**
- Workload isolation between pending and historical calls
- Separate queues prevent one type from blocking the other
- Workers themselves are identical REVM instances with `EvmKind::Call`

### EVM Configuration (EvmKind)

```rust
pub enum EvmKind {
    Transaction,  // Strict: nonce checks, chain ID, EIP-3607
    Call,        // Relaxed: no nonce checks
}
```

Transaction workers use `EvmKind::Transaction`, call workers use `EvmKind::Call`.

## Execution Flows

### Transaction Execution

```
RPC → execute_local_transaction()
  → Acquire ExecutorLocks.transaction
  → Route to TX queue (1 worker)
  → Execute in REVM (state changes in journal)
  → [Retry on EvmInputMismatch]
  → Miner.save_execution()
  → Release lock
```

**Key points**:
- Serial execution (1 worker + mutex)
- State changes tracked in REVM, not written directly
- Infinite retry on header mismatch during concurrent mining

### Call Execution

```
RPC → execute_local_call(point_in_time)
  → Route to CallPresent or CallPast queue
  → Execute in REVM (read-only)
  → Return result
```

**Key points**:
- Fully parallel (N workers per queue, default: 50)
- No state modifications
- Separate queues provide workload isolation

### Block Import (Follower)

```
Importer → execute_external_block(block, receipts)
  → For each tx (serial):
    → Re-execute if successful (validate against receipt)
    → Fake execution if failed
  → Return results
```

## Task Structure

```rust
pub struct EvmTask {
    pub span: Span,
    pub input: EvmInput,  // Contains ReadKind (Transaction or Call)
    pub response_tx: oneshot::Sender<Result<EvmExecutionResult>>,
}
```

**EvmExecutionResult** contains:
- `EvmExecution`: gas, output, logs, state changes
- `ExecutionMetrics`: performance data

## Integration Points

**With Storage** (`src/eth/storage/`):
- Read operations: `read_account`, `read_slot`

**With Miner** (`src/eth/miner/`):
- Executor calls `Miner.save_execution(tx_execution)`
- Miner writes to temporary storage
- Final commit via `storage.save_block()`

**With Importer** (`src/eth/follower/importer/`):
- Importer calls `execute_external_block()`
- Re-executes successful txs, validates against receipts
- Creates fake executions for failed txs

## Inspector/Tracing

Supports all Geth tracers:
- **CallTracer**: call frames + decoded errors (unique to Stratus)
- **FourByteTracer**: function signature stats
- **PreStateTracer**: state snapshots
- **JsTracer**: custom JavaScript logic
- **MuxTracer**: combine multiple tracers
- **FlatCallTracer**: Parity-style flat traces
- **NoopTracer**: baseline testing

Inspector tasks re-execute transactions with step-by-step instrumentation via `CacheDB`.

## Configuration

```rust
pub struct ExecutorConfig {
    pub call_present_evms: usize,    // Default: 50, configurable
    pub call_past_evms: usize,       // Default: 50, configurable
    pub inspector_evms: usize,       // Default: 50, configurable
    pub executor_evm_spec: SpecId,   // EVM hardfork
    // ... chain_id, reject_not_contract, etc.
}
```
