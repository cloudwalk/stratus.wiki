# Source Directory Structure

## Purpose
Visual map of the Stratus codebase organization, showing where to find specific functionality.

## Diagram

```mermaid
graph TD
    Root[src/]

    %% Main directories
    Root --> Eth[eth/<br/>Ethereum Core]
    Root --> Infra[infra/<br/>Infrastructure]
    Root --> Ledger[ledger/<br/>Events]
    Root --> Bin[bin/<br/>Binaries]

    %% eth/ subdirectories
    Eth --> Executor[executor/<br/>EVM Execution]
    Eth --> Storage[storage/<br/>RocksDB + Cache]
    Eth --> RPC[rpc/<br/>JSON-RPC Server]
    Eth --> Miner[miner/<br/>Block Production]
    Eth --> Follower[follower/<br/>Block Import]
    Eth --> Primitives[primitives/<br/>Types]

    %% infra/ subdirectories
    Infra --> BlockchainClient[blockchain_client/<br/>External RPC]
    Infra --> Kafka[kafka/<br/>Events]
    Infra --> Metrics[metrics/<br/>Prometheus]
    Infra --> Tracing[tracing/<br/>OpenTelemetry]

    %% Styling
    classDef topLevel fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px,color:#fff
    classDef eth fill:#9B59B6,stroke:#6C3483,stroke-width:2px,color:#fff
    classDef infra fill:#E67E22,stroke:#A04000,stroke-width:2px,color:#fff

    class Root topLevel
    class Eth,Ledger,Bin eth
    class Infra infra
    class Executor,Storage,RPC,Miner,Follower,Primitives eth
    class BlockchainClient,Kafka,Metrics,Tracing infra
```

## Directory Organization

### Top-Level Structure

```
src/
├── main.rs                    # Entry point for Stratus binary
├── lib.rs                     # Library exports
├── config.rs                  # Configuration parsing and validation
├── globals.rs                 # Global state and services (GlobalServices, GlobalState)
├── utils.rs                   # Utility functions
├── alias.rs                   # Type aliases
├── ext.rs                     # Extension traits for external types
├── eth/                       # ⭐ Ethereum core functionality
├── infra/                     # ⭐ Infrastructure services
├── ledger/                    # Ledger event management
└── bin/                       # Additional binary executables
```

## Core Directories

### `src/eth/` - Ethereum Functionality
The heart of Stratus, containing all blockchain-specific logic.

```
eth/
├── executor/                  # ⭐ EVM execution engine
│   ├── executor.rs            # Main executor orchestration
│   ├── evm.rs                 # REVM wrapper
│   ├── evm_input.rs           # Transaction input structures
│   ├── evm_result.rs          # Execution result types
│   └── executor_config.rs     # Configuration
│
├── storage/                   # ⭐ Storage layer (3-tier architecture)
│   ├── stratus_storage.rs     # Storage facade (main interface)
│   ├── cache.rs               # In-memory cache layer
│   ├── mod.rs                 # Storage traits and types
│   ├── permanent/             # Permanent storage
│   │   └── rocks/             # RocksDB implementation
│   │       ├── rocks_db.rs    # Main RocksDB logic
│   │       ├── rocks_cf.rs    # Column families
│   │       ├── rocks_config.rs # Configuration
│   │       └── types/         # Serialization types
│   └── temporary/             # Temporary storage
│       └── inmemory/          # In-memory implementation
│
├── rpc/                       # ⭐ JSON-RPC server
│   ├── rpc_server.rs          # HTTP/WebSocket server
│   ├── rpc_client_app.rs      # Business logic (method handlers)
│   ├── rpc_parser.rs          # JSON-RPC parsing
│   ├── rpc_middleware.rs      # RPC-level middleware
│   ├── rpc_http_middleware.rs # HTTP-level middleware
│   ├── rpc_context.rs         # Request context
│   ├── rpc_subscriptions.rs   # WebSocket subscriptions
│   └── rpc_config.rs          # Configuration
│
├── miner/                     # ⭐ Block production
│   ├── mod.rs                 # Miner logic
│   └── miner_config.rs        # Configuration
│
├── follower/                  # ⭐ Follower mode (importing blocks)
│   ├── consensus.rs           # Lag tracking and sync status
│   └── importer/              # Import mechanisms
│       ├── importer_supervisor.rs  # Orchestrates importing
│       ├── importer_config.rs      # Configuration
│       ├── fetchers/          # Block fetchers
│       │   ├── number_fetcher  # Tracks external chain head
│       │   └── block_fetcher   # Retrieves block data
│       └── importers/         # Import strategies
│           ├── reexecution     # Re-execute and verify
│           ├── fake_leader     # Re-execute and mine
│           └── block_with_changes # Apply pre-computed changes
│
├── primitives/                # Core Ethereum types
│   ├── account.rs             # Account state
│   ├── address.rs             # Ethereum addresses
│   ├── block*.rs              # Block types
│   ├── transaction*.rs        # Transaction types
│   ├── gas.rs                 # Gas types
│   ├── hash.rs                # Hash types
│   ├── slot*.rs               # Storage slot types
│   ├── execution_result.rs    # Execution results
│   └── ... (40+ files)        # Other primitive types
│
├── external_rpc/              # External blockchain integration
│   └── postgres.rs            # PostgreSQL for external RPC data
│
├── genesis.rs                 # Genesis block configuration
├── decode.rs                  # Transaction decoding utilities
└── codegen.rs                 # Smart contract code generation
```

### `src/infra/` - Infrastructure Services
Supporting infrastructure not specific to Ethereum.

```
infra/
├── blockchain_client/         # ⭐ HTTP/WebSocket client for external chains
│   └── blockchain_client.rs   # RPC client implementation
│
├── kafka/                     # ⭐ Event streaming
│   └── kafka.rs               # Kafka producer/consumer
│
├── metrics/                   # Metrics
│   ├── metrics_config.rs      # Configuration
│   ├── metrics_macros.rs      # Helper macros
│   ├── metrics_types.rs       # Metric definitions
│   └── mod.rs                 # Initialization
│
├── tracing/                   # Tracing
│   ├── mod.rs                 # Initialization and configuration
│   └── tracing_entered_wrap.rs # Span helper utilities
│
├── sentry/                    # Error tracking
│   └── mod.rs
│
└── build_info.rs              # Build metadata (version, commit hash)
```

### `src/ledger/` - Ledger Event Management
```
ledger/
└── mod.rs                     # Ledger event types and processing
```

### `src/bin/` - Additional Binaries
Separate executables built from the same codebase.

```
bin/
├── rpc_downloader.rs          # Download blocks from external RPC to temp storage
├── importer_offline.rs        # Import blocks from storage to Stratus
└── historic_events_processor.rs # Process historical blockchain events
```

## Key Files by Use Case

### Starting Point: Entry and Configuration
- **`src/main.rs`**: Application entry point
- **`src/config.rs`**: Configuration parsing
- **`src/globals.rs`**: Global initialization

### Core Execution Flow
- **`src/eth/executor/executor.rs`**: Transaction execution orchestration
- **`src/eth/executor/evm.rs`**: REVM integration
- **`src/eth/miner/mod.rs`**: Block production

### Storage Operations
- **`src/eth/storage/stratus_storage.rs`**: Main storage interface (facade)
- **`src/eth/storage/permanent/rocks/rocks_db.rs`**: RocksDB implementation
- **`src/eth/storage/temporary/inmemory/mod.rs`**: In-memory temporary storage

### RPC Handling
- **`src/eth/rpc/rpc_server.rs`**: HTTP/WebSocket server setup
- **`src/eth/rpc/rpc_client_app.rs`**: Method handlers (business logic)
- **`src/eth/rpc/rpc_subscriptions.rs`**: WebSocket subscriptions

### Follower Mode (Importing)
- **`src/eth/follower/importer/importer_supervisor.rs`**: Import orchestration
- **`src/eth/follower/importer/fetchers/`**: Fetch blocks from external chain
- **`src/eth/follower/importer/importers/`**: Import strategies

### Observability
- **`src/infra/metrics/`**: Metrics
- **`src/infra/tracing/`**: Tracing
- **`src/infra/sentry/`**: Error tracking

## Finding Specific Functionality

### "Where do I find...?"

| Functionality | Location |
|---------------|----------|
| **Transaction execution** | `src/eth/executor/executor.rs` |
| **EVM integration (REVM)** | `src/eth/executor/evm.rs` |
| **Block production** | `src/eth/miner/mod.rs` |
| **Storage interface** | `src/eth/storage/stratus_storage.rs` |
| **RocksDB backend** | `src/eth/storage/permanent/rocks/` |
| **RPC server setup** | `src/eth/rpc/rpc_server.rs` |
| **RPC method handlers** | `src/eth/rpc/rpc_client_app.rs` |
| **WebSocket subscriptions** | `src/eth/rpc/rpc_subscriptions.rs` |
| **Block importing (follower)** | `src/eth/follower/importer/` |
| **Import strategies** | `src/eth/follower/importer/importers/` |
| **External RPC client** | `src/infra/blockchain_client/` |
| **Metrics definitions** | `src/infra/metrics/metrics_types.rs` |
| **Tracing setup** | `src/infra/tracing/mod.rs` |
| **Configuration parsing** | `src/config.rs` |
| **Global initialization** | `src/globals.rs` |
| **Primitive types (Address, Hash, etc.)** | `src/eth/primitives/` |
| **Genesis block setup** | `src/eth/genesis.rs` |

## File Naming Conventions

- **`mod.rs`**: Module entry point (re-exports submodules)
- **`<component>.rs`**: Main implementation file
- **`<component>_config.rs`**: Configuration for the component
- **`types/`**: Subdirectory for type definitions and serialization

## Code Organization Principles

1. **Separation of concerns**: Core Ethereum logic (`eth/`) vs. infrastructure (`infra/`)
2. **Modularity**: Each major component (Executor, Storage, RPC, Miner) in its own directory
3. **Configuration**: Each component has its own `*_config.rs` file
4. **Primitives**: Shared types in `eth/primitives/` used across components
5. **Binary targets**: Additional executables in `bin/` share the library code

## Notes

- The **`src/eth/`** directory contains ~90% of the core blockchain logic
- **`src/infra/`** contains reusable infrastructure components (could be extracted to separate crates)
- All major components implement their initialization via `init()` methods
- Configuration is centralized in `StratusConfig` but each component has its own config struct
- Primitive types are extensively used throughout the codebase for type safety
- The codebase uses `Arc` extensively for shared ownership across components
