# Stratus vs. a Traditional Blockchain

## Core Difference

Stratus is not a blockchain in the traditional sense. It is a **single-primary ledger database with an Ethereum-compatible API**.

A traditional blockchain primarily protects the canonical chain in an environment of independent, potentially untrusted participants. This is why it needs consensus, forks, reorgs, and finality.

Stratus primarily protects its **client-facing contract** and hides blockchain complexity from clients:

- If a transaction is accepted, its result is considered final.
- If a transaction is not accepted, it must not appear later.
- Clients do not need to wait for confirmations or handle finality and reorgs.

The block chain in Stratus is therefore a way to store and expose EVM-compatible data, rather than an asset that the system protects through decentralized consensus.

## Architectural Consequence

This model relies on the invariant that **there is exactly one active leader at any given time**. Replication and leader changes must preserve the client guarantee: accepted transactions cannot be lost or replaced by a different history.

During any incident, Stratus deliberately favors consistency over availability: transaction submission is disabled, causing client write downtime, while operators manually repair and reconfigure the cluster behind the load balancer. Traffic is restored only after the single-leader invariant has been re-established.

Leader failover is therefore an operational recovery procedure rather than an automatic consensus process.
