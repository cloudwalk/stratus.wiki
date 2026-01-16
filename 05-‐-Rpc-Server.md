# RPC Server Architecture

## Purpose
Shows the RPC request handling flow, including HTTP and WebSocket endpoints, middleware layers, and integration with core components.

## Diagram

```mermaid
graph TB
    %% External clients
    HTTPClient[HTTP Client<br/>curl, web3.js, ethers.js]
    WSClient[WebSocket Client<br/>subscriptions]

    %% RPC Server components
    subgraph RpcServer["RPC Server"]
        direction TB

        subgraph Endpoints["Network Endpoints"]
            HTTPEndpoint[HTTP Endpoint<br/>:3000]
            WSEndpoint[WebSocket Endpoint<br/>:3000/ws]
        end

        subgraph Middleware["Middleware Stack"]
            direction TB
            HTTPMiddleware[rpc_http_middleware<br/>CORS, logging, auth]
            RPCMiddleware[rpc_middleware<br/>rate limiting, validation]
        end

        subgraph Processing["Request Processing"]
            direction TB
            Parser[rpc_parser<br/>JSON-RPC parsing]
            Context[rpc_context<br/>request context]
            ClientApp[rpc_client_app<br/>business logic]
        end

        subgraph Subscriptions["Subscription Manager"]
            direction TB
            SubManager[rpc_subscriptions<br/>newHeads, logs, etc.]
        end
    end

    %% Core services
    Executor[Executor]
    Storage[(StratusStorage)]
    Miner[Miner]
    Consensus[ImporterConsensus<br/>follower mode]

    %% Client connections
    HTTPClient -->|POST JSON-RPC| HTTPEndpoint
    WSClient <-->|WebSocket| WSEndpoint

    %% Request flow
    HTTPEndpoint --> HTTPMiddleware
    WSEndpoint --> RPCMiddleware

    HTTPMiddleware --> RPCMiddleware
    RPCMiddleware --> Parser
    Parser --> Context
    Context --> ClientApp

    %% Subscription flow
    WSEndpoint --> SubManager
    SubManager <-->|Subscribe/Unsubscribe| ClientApp

    %% Business logic to core services
    ClientApp -->|eth_call| Executor
    ClientApp -->|eth_estimateGas| Executor
    ClientApp -->|eth_sendRawTransaction| Executor
    ClientApp -->|eth_getBalance| Storage
    ClientApp -->|eth_getBlockByNumber| Storage
    ClientApp -->|eth_getLogs| Storage
    ClientApp -->|eth_subscribe| SubManager
    ClientApp -.->|Check lag| Consensus
    Executor -->|save_execution| Miner

    %% Event notifications
    Miner -.->|New block| SubManager
    Storage -.->|New logs| SubManager
    SubManager -.->|Push events| WSClient

    %% Styling
    classDef rpc fill:#4A90E2,stroke:#2E5C8A,stroke-width:2px,color:#fff
    classDef core fill:#9B59B6,stroke:#6C3483,stroke-width:2px,color:#fff
    classDef storage fill:#50C878,stroke:#2E7D4E,stroke-width:2px,color:#fff
    classDef client fill:#F5A623,stroke:#B87A1A,stroke-width:2px,color:#fff

    class HTTPEndpoint,WSEndpoint,HTTPMiddleware,RPCMiddleware,Parser,Context,ClientApp,SubManager rpc
    class Executor,Miner,Consensus core
    class Storage storage
    class HTTPClient,WSClient client
```

## Key Components

### Network Endpoints

#### HTTP Endpoint
**File**: [`src/eth/rpc/rpc_server.rs`](../src/eth/rpc/rpc_server.rs)

- **Protocol**: HTTP/1.1 and HTTP/2
- **Default Port**: 3000 (configurable)
- **Format**: JSON-RPC 2.0
- **Methods**: Standard Ethereum JSON-RPC methods
- **Concurrency**: Multiple concurrent requests supported

#### WebSocket Endpoint
**File**: [`src/eth/rpc/rpc_server.rs`](../src/eth/rpc/rpc_server.rs)

- **Protocol**: WebSocket (ws:// or wss://)
- **Path**: `/ws` (or configurable)
- **Purpose**: Long-lived connections for subscriptions
- **Subscriptions**: `newHeads`, `logs`, `newPendingTransactions`, `syncing`

### Middleware Layers

#### rpc_http_middleware
**File**: [`src/eth/rpc/rpc_http_middleware.rs`](../src/eth/rpc/rpc_http_middleware.rs)

HTTP-level middleware:
- **CORS**: Cross-Origin Resource Sharing headers
- **Compression**: gzip/deflate response compression
- **Logging**: HTTP request/response logging
- **Authentication**: Optional auth token validation
- **Health checks**: `/health` endpoint

#### rpc_middleware
**File**: [`src/eth/rpc/rpc_middleware.rs`](../src/eth/rpc/rpc_middleware.rs)

RPC-level middleware:
- **Rate limiting**: Per-method or per-client rate limits
- **Request validation**: JSON-RPC format validation
- **Error handling**: Standardized error responses
- **Metrics**: Request count and latency tracking

### Request Processing

#### rpc_parser
**File**: [`src/eth/rpc/rpc_parser.rs`](../src/eth/rpc/rpc_parser.rs)

Parses JSON-RPC requests:
- Validates JSON-RPC 2.0 format (`jsonrpc`, `id`, `method`, `params`)
- Extracts method name and parameters
- Handles batch requests (multiple RPC calls in one HTTP request)
- Returns structured request object

#### rpc_context
**File**: [`src/eth/rpc/rpc_context.rs`](../src/eth/rpc/rpc_context.rs)

Request context management:
- Carries request metadata (client IP, timestamp, trace ID)
- Propagates tracing spans for observability
- Provides access to shared services (Executor, Storage, Miner)

#### rpc_client_app
**File**: [`src/eth/rpc/rpc_client_app.rs`](../src/eth/rpc/rpc_client_app.rs)

Business logic layer:
- Implements Ethereum JSON-RPC methods
- Routes to appropriate service (Executor, Storage, Miner)
- Formats responses to JSON-RPC format
- Handles errors and edge cases

### Subscription Manager

#### rpc_subscriptions
**File**: [`src/eth/rpc/rpc_subscriptions.rs`](../src/eth/rpc/rpc_subscriptions.rs)

Manages WebSocket subscriptions:
- **newHeads**: Notifies when new blocks are mined/imported
- **logs**: Notifies when new logs match filter criteria
- **newPendingTransactions**: Notifies when transactions enter mempool
- **syncing**: Notifies about sync status changes

Tracks active subscriptions per WebSocket connection and pushes events.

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
- `eth_sendTransaction(tx)` - (not typically supported; requires unlocked account)

### Subscription Methods (WebSocket)
Route to **Subscription Manager**:
- `eth_subscribe(type, params)` - Create new subscription
- `eth_unsubscribe(subscription_id)` - Cancel subscription

### Metadata Methods
Various:
- `eth_chainId()` - Return chain ID
- `eth_blockNumber()` - Return latest block number (from Storage)
- `net_version()` - Return network version
- `eth_syncing()` - Return sync status (from Consensus in follower mode)

## Request Flow Examples

### Example 1: eth_call (Read-Only Execution)
```
1. Client sends POST to /
   {
     "jsonrpc": "2.0",
     "method": "eth_call",
     "params": [{"to": "0x...", "data": "0x..."}, "latest"],
     "id": 1
   }

2. HTTP Endpoint receives request

3. HTTPMiddleware: CORS, logging

4. RPCMiddleware: rate limiting, validation

5. Parser: extract method="eth_call", params=[...]

6. Context: create request context with span

7. ClientApp: call Executor.execute_call(...)

8. Executor: execute in EVM, read state from Storage

9. ClientApp: format result as JSON-RPC response

10. Response sent back to client:
    {
      "jsonrpc": "2.0",
      "result": "0x...",
      "id": 1
    }
```

### Example 2: eth_sendRawTransaction (Transaction Submission)
```
1. Client sends POST with signed transaction

2. HTTP flow (same as above through middleware)

3. ClientApp: call Executor.execute_local_transaction(tx)

4. Executor: execute transaction in EVM
   - Reads state from Storage
   - Tracks changes in REVM journal
   - Returns TransactionExecution with ExecutionChanges

5. Executor: call Miner.save_execution(tx_execution)

6. Miner: write to temporary storage

7. Miner: (async) mine block if automine enabled
   - Calls Storage.save_block() to flush temp → permanent

8. ClientApp: return transaction hash

9. Response: {"jsonrpc": "2.0", "result": "0x<tx_hash>", "id": 1}
```

**File Reference**: `src/eth/rpc/rpc_server.rs:1208` - eth_sendRawTransaction calls Executor

### Example 3: eth_subscribe (WebSocket Subscription)
```
1. Client opens WebSocket connection to /ws

2. Client sends:
   {
     "jsonrpc": "2.0",
     "method": "eth_subscribe",
     "params": ["newHeads"],
     "id": 1
   }

3. SubManager: create subscription, return ID

4. Response:
   {
     "jsonrpc": "2.0",
     "result": "0x<subscription_id>",
     "id": 1
   }

5. (Later) Miner mines new block

6. Miner notifies SubManager

7. SubManager pushes to client:
   {
     "jsonrpc": "2.0",
     "method": "eth_subscription",
     "params": {
       "subscription": "0x<subscription_id>",
       "result": { block header data }
     }
   }
```

## Leader vs. Follower RPC Behavior

### Leader Mode
- **Write operations**: ✅ Enabled (`eth_sendRawTransaction`)
- **Subscription sources**: Miner-produced blocks
- **Sync status**: Always `false` (not syncing)

### Follower Mode
- **Write operations**: ❌ Disabled (returns error "node is in follower mode")
- **Subscription sources**: Importer-imported blocks
- **Sync status**: Reported via `eth_syncing` based on ImporterConsensus lag

The RPC Server detects mode based on whether Miner or Importer is active.

## Error Handling

### Standard JSON-RPC Errors
- `-32700`: Parse error (invalid JSON)
- `-32600`: Invalid request (malformed JSON-RPC)
- `-32601`: Method not found
- `-32602`: Invalid params
- `-32603`: Internal error

### Custom Stratus Errors
- Transaction reverted (execution failed)
- Insufficient gas
- Nonce too low/high
- Block not found
- Transaction not found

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

## Configuration

### RpcServerConfig
**File**: [`src/eth/rpc/rpc_config.rs`](../src/eth/rpc/rpc_config.rs)

Key settings:
- `rpc_address`: Bind address (default: `0.0.0.0:3000`)
- `rpc_max_connections`: Max concurrent connections
- `rpc_timeout`: Request timeout
- `rpc_cors`: CORS allowed origins

## Performance and Scaling

### Concurrency
- HTTP: Async request handling with Tokio runtime
- WebSocket: Multiple concurrent WebSocket connections
- Subscription broadcasts: Efficient fan-out to many subscribers

### Metrics
- `rpc_requests_total`: Total requests by method
- `rpc_request_duration`: Latency by method
- `rpc_errors_total`: Error count by method
- `rpc_active_subscriptions`: Current subscription count

### Optimization
- Request batching supported (multiple RPC calls in one HTTP request)
- Response caching for immutable data (historical blocks)
- Connection pooling for database queries

## Notes

- The RPC Server is the entry point for external clients
- All state queries go through StratusStorage
- Transaction submission flow: RPC → Executor → Miner
  - RPC calls `Executor.execute_local_transaction()`
  - Executor executes and calls `Miner.save_execution()`
  - Miner writes to temporary storage and triggers mining
- WebSocket subscriptions require persistent connections (HTTP/2 Server-Sent Events not supported)
- Follower mode automatically rejects write operations at the RPC layer
