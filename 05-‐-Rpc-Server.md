# RPC Server Architecture

## Purpose
Shows the RPC request handling flow, including HTTP and WebSocket endpoints, middleware layers, and integration with core components.

## Diagram

```mermaid
graph TB
    %% External clients
    Client[Clients<br/>HTTP / WebSocket]

    %% RPC Server components
    subgraph RpcServer["RPC Server :3000"]
        direction TB
        Endpoint[Endpoints<br/>HTTP + WebSocket]
        Middleware[Middleware<br/>auth, validation, metrics]
        Server[Server<br/>JSON-RPC methods]
        SubManager[Subscriptions<br/>newPendingTransactions, newHeads, logs]
    end

    %% Core services
    Executor[Executor<br/>EVM execution]
    Storage[(Storage<br/>read state)]
    Miner[Miner<br/>write & mine blocks]

    %% Main flows
    Client <-->|JSON-RPC 2.0| Endpoint
    Endpoint --> Middleware
    Middleware --> Server

    %% Read operations
    Server -->|eth_getBalance<br/>eth_getBlockByNumber<br/>eth_getLogs| Storage

    %% Execution operations
    Server -->|eth_call<br/>eth_estimateGas| Executor

    %% Write operations
    Server -->|eth_sendRawTransaction| Executor
    Executor -->|save_execution| Miner

    %% Subscriptions
    Endpoint <-->|WebSocket| SubManager
    Server -->|eth_subscribe| SubManager
    Miner -.->|notify| SubManager
    SubManager -.->|push events| Client

    %% Styling
    classDef rpc fill:#4A90E2,stroke:#2E5C8A,stroke-width:2px,color:#fff
    classDef core fill:#9B59B6,stroke:#6C3483,stroke-width:2px,color:#fff
    classDef storage fill:#50C878,stroke:#2E7D4E,stroke-width:2px,color:#fff
    classDef client fill:#F5A623,stroke:#B87A1A,stroke-width:2px,color:#fff

    class Endpoint,Middleware,Server,SubManager rpc
    class Executor,Miner core
    class Storage storage
    class Client client
```

## Key Components

### Endpoints
**File**: `src/eth/rpc/rpc_server.rs`

Handles incoming HTTP and WebSocket connections:
- **HTTP**: Port 3000 (configurable), JSON-RPC 2.0 format
- **WebSocket**: Automatic subscription support
- **Protocols**: HTTP/1.1, HTTP/2, WebSocket
- **Additional Routes**: `/health`, `/version`, `/config`, `/state`

### Middleware
**Files**: `src/eth/rpc/rpc_http_middleware.rs`, `src/eth/rpc/rpc_middleware.rs`

Request processing layers:
- **Client identification**: Parses client info from headers/query params
- **Authentication**: Admin password validation
- **Validation**: Rejects unknown clients (if configured), validates JSON-RPC format
- **Observability**: Request/response tracking, metrics, and tracing

### Server
**File**: `src/eth/rpc/rpc_server.rs`

Core RPC server implementing Ethereum JSON-RPC methods:
- Holds references to Storage, Executor, Miner, and Importer
- Routes requests to appropriate backend service based on operation type
- Implements standard Ethereum RPC methods
- Returns JSON-RPC 2.0 formatted responses

### Subscriptions
**File**: `src/eth/rpc/rpc_subscriptions.rs`

Manages WebSocket subscriptions:
- **newPendingTransactions**: Executed transactions not yet mined into blocks
- **newHeads**: New blocks containing executed transactions
- **logs**: Logs/events emitted by executed transactions (with optional filter)
- Uses Miner's broadcast channels to push events to subscribers

## RPC Method Categories

### Read Methods (Query State)
Route to **StratusStorage**:
- `eth_getBalance(address, block)`
- `eth_getCode(address, block)`
- `eth_getStorageAt(address, slot, block)`
- `eth_getTransactionCount(address, block)`
- `eth_getBlockByNumber(block, full_tx)`
- `eth_getBlockByHash(hash, full_tx)`
- `eth_getTransactionReceipt(hash)`
- `eth_getLogs(filter)`

### Execution Methods (State Simulation)
Route to **Executor**:
- `eth_call(tx, block)` - Execute call without committing state
- `eth_estimateGas(tx, block)` - Estimate gas for transaction
- `debug_traceTransaction(hash, options)` - Trace historical transaction
- `debug_traceCall(tx, block, options)` - Trace call execution

### Write Methods (Submit Transactions)
Route to **Executor** (which then calls Miner):
- `eth_sendRawTransaction(signed_tx)` - Submit transaction for execution and inclusion
  - Leader mode: Executes locally via `executor.execute_local_transaction()`
  - Follower mode: Forwards to leader via `importer.forward_to_leader()`

### Subscription Methods (WebSocket)
Route to **Subscription Manager**:
- `eth_subscribe("newPendingTransactions")` - Subscribe to pending transactions
- `eth_subscribe("newHeads")` - Subscribe to new blocks (with executed transactions)
- `eth_subscribe("logs", filter)` - Subscribe to logs from executed transactions
- `eth_unsubscribe(subscription_id)` - Cancel subscription (via jsonrpsee)

### Metadata Methods
Various:
- `eth_chainId()` - Return chain ID
- `eth_blockNumber()` - Return latest block number (from Storage)
- `net_version()` - Return network version
- `stratus_state()` - Return node state (health, mode, transactions enabled, etc.)
  - Returns JSON from `GlobalState::get_global_state_as_json()` in `src/globals.rs`

## Request Flow Examples

### Example 1: eth_call (Read-Only Execution)
```
1. Client → POST /: {"method": "eth_call", "params": [...]}
2. Endpoint → Middleware: validate request
3. Server → Executor: execute call
4. Executor: run in EVM, read state from Storage
5. Response: {"result": "0x..."}
```

### Example 2: eth_sendRawTransaction (Leader Mode)
```
1. Client → POST /: {"method": "eth_sendRawTransaction", "params": ["0x..."]}
2. Endpoint → Middleware: validate request, decode transaction
3. Server → Executor: execute transaction
4. Executor: run in EVM, track state changes
5. Executor → Miner: save execution
6. Miner: write to temp storage, trigger mining
7. Response: {"result": "0x<tx_hash>"}
```

### Example 3: eth_sendRawTransaction (Follower Mode)
```
1. Client → POST /: {"method": "eth_sendRawTransaction", "params": ["0x..."]}
2. Endpoint → Middleware: validate request, decode transaction
3. Server → Importer: forward to leader
4. Importer: HTTP POST to leader node
5. Response: {"result": "0x<tx_hash>"} (from leader)
```

### Example 4: eth_subscribe (WebSocket)
```
1. Client → WebSocket: {"method": "eth_subscribe", "params": ["newHeads"]}
2. Server → SubManager: create subscription
3. Response: {"result": "0x<subscription_id>"}
4. (Later) Miner commits block → broadcast to subscribers
5. SubManager → Client: push notification
   {"jsonrpc": "2.0", "method": "eth_subscription", "params": {...}}
```

**Note**: Subscriptions work the same in Leader and Follower modes. In Follower mode, the Importer commits imported blocks which triggers notifications.

## Leader vs. Follower RPC Behavior

### Leader Mode
- **Write operations**: ✅ Executes transactions locally
- **Subscription sources**: Triggered when Miner mines blocks
- **Node status**: Check via `stratus_state` endpoint

### Follower Mode
- **Write operations**: 🔄 Forwards to leader node
- **Subscription sources**: Triggered when Importer commits imported blocks
- **Node status**: Check via `stratus_state` endpoint

The RPC Server automatically detects node mode from global state.

## Error Handling

**Error Definitions**: `src/eth/primitives/stratus_error.rs`, `src/eth/primitives/rpc_error.rs`, `src/eth/primitives/transaction_error.rs`

### Standard JSON-RPC Errors
- `-32700`: Parse error (invalid JSON)
- `-32600`: Invalid request (malformed JSON-RPC)
- `-32601`: Method not found
- `-32602`: Invalid params
- `-32603`: Internal error

### Custom Stratus Errors
- **Transaction reverted**: Execution failed (with optional revert reason or output data)
- **Insufficient gas**: Gas validation failures
- **Invalid nonce**: Nonce too low or too high
- **Not found**: Block or transaction not found in storage

All errors follow JSON-RPC 2.0 error format:
```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": -32000,
    "message": "execution reverted",
    "data": "0x..."
  },
  "id": 1
}
```