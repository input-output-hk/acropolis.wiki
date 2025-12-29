# What Does It Mean to Be a Relay Node?

This is a place where we can discuss the relay node and save our work...then curate it back into this document.
[FAQ Discussion](https://docs.google.com/document/d/1NiwZHMEyTzPHGeYfq1qF5YxJj5uIwqAog5ALxjTFIc8/edit?usp=sharing)

A **relay node** is a Cardano node whose sole purpose is to **participate in the peer-to-peer diffusion layer**—receiving blocks and transactions from other nodes and forwarding them onward—**without holding keys, producing blocks, or exposing sensitive APIs**.

[Cardano Relay Node Configuration](https://developers.cardano.org/docs/operate-a-stake-pool/relay-configuration/relay-node-configuration/)

It is an **infrastructure role**, not a consensus role.

In practical terms, a relay node acts as a **network-facing buffer** that protects block-producing nodes while ensuring fast, reliable propagation of blockchain data across the Cardano network.

# Relay Breakdown

| Index | L0 (Relay anchor) | L1 (1st-level component) | L2 (Story-level breakdown) |
|---|---|---|---|
| I1 | **Relay Node** is the network “edge” that peers with the world. | **P2P Networking Layer** | Relays discover peers, maintain connections, and gossip blocks/txs so the network stays connected and censorship-resistant. |
| I2 | Relay **feeds** candidate txs/blocks between the public network and private producers. | **Block Producer Node (BP)** | BP sits behind relays, selects txs, forges blocks when leader, and signs/serves blocks back out via relays. |
| I3 | Relay forwards artifacts; **validation happens at nodes** (relay/BP/full). | **Consensus (Ouroboros)** | Determines who can produce a block, how chain selection works, and how the network converges on a single canonical chain. |
| I4 | Relay propagates txs quickly; helps keep mempools “fresh” across peers. | **Ledger Rules (UTxO / Validation)** | Each node checks signatures, scripts, fees, UTxO consumption/creation, and protocol parameters before accepting txs/blocks. |
| I5 | Relay spreads txs; helps reduce missed slots by improving propagation latency. | **Mempool & Tx Propagation** | Valid txs land in the mempool, are prioritized (fees/size/policy), and are selected by BPs to build blocks. |
| I6 | Relay helps sync new peers; supports block fetch/headers exchange. | **Chain Sync & Block Fetch** | Nodes exchange headers, request missing blocks, verify them, and catch up safely from genesis (or checkpoints). |
| I7 | Relay enables distribution; state is kept locally once fetched/validated. | **Chain DB / Storage** | Stores blocks, snapshots, and indexes needed for validation and fast startup; supports rollback during forks. |
| I8 | Relay carries script-bearing txs; execution is deterministic on every validating node. | **Smart Contract Execution (Plutus)** | Scripts run under resource budgets (CPU/memory units), producing deterministic pass/fail results that the ledger enforces. |
| I9 | Relay carries staking-related txs/certs; helps distribute stake state updates. | **Staking / Delegation / Rewards** | Stake keys register, delegate to pools, pools register/retire, rewards accrue per epoch; this drives Sybil resistance and security. |
| I10 | Relay distributes governance txs; nodes enforce the “rules of change.” | **Governance & Protocol Updates** | Governance actions/parameters/treasury flows are submitted on-chain; nodes validate update rules and enact changes at the right time. |


---

## 1. Core Definition

A **relay node**:

- Connects to many peers in the Cardano P2P network
- Receives and forwards blocks
- Receives and forwards transactions (mempool diffusion)
- Performs basic validation needed for safe forwarding
- **Does not** produce blocks
- **Does not** hold VRF, KES, stake, or payment keys
- **Does not** participate in governance or voting
- Is safe to expose to the public internet
- Is disposable and easily replaceable

A relay node is best thought of as a **specialized network router for blockchain data**.

---

## 2. What a Relay Node Does

### 2.1 Block Diffusion

Relay nodes:

- Receive newly produced blocks from peers
- Verify basic structural validity
- Forward blocks rapidly to other peers
- Reduce global block propagation time

Fast block diffusion reduces stale blocks and temporary forks.

---

### 2.2 Transaction Diffusion

Relay nodes:

- Accept transactions into their mempool
- Forward transactions to peers
- Help ensure transactions reach block producers quickly

They do not decide which transactions get included in blocks.

---

### 2.3 Peer Connectivity and Network Health

Relay nodes:

- Maintain many peer connections
- Handle churn, reconnects, and latency variation
- Balance inbound and outbound traffic
- Provide redundant propagation paths

They are a critical part of the **network resilience layer**.

---

## 3. What a Relay Node Does Not Do

A relay node does **not**:

- Forge blocks
- Participate in leader election
- Sign blocks or certificates
- Hold any private keys
- Serve ledger query APIs
- Control stake, delegation, or governance actions

---

## 4. Role in a Stake Pool Topology

# Relay Nodes in Cardano

## Overview

A **relay node** is a Cardano node whose sole responsibility is to participate in the **peer-to-peer diffusion layer** of the network. It receives blocks and transactions from peers and forwards them onward as efficiently and reliably as possible. Relay nodes are **public-facing**, **keyless**, and explicitly designed to be safe to expose to the internet.

A relay node is an **infrastructure component**, not a consensus authority. Its purpose is to provide fast, resilient network connectivity while protecting consensus-critical components from direct exposure.

---

## What a Relay Node Is

A relay node:

- Participates in block and transaction diffusion
- Maintains many inbound and outbound peer connections
- Receives and forwards blocks
- Receives and forwards transactions via a mempool
- Performs basic structural and protocol-level validation required for safe forwarding
- Is public-facing and internet-accessible
- Holds **no private keys**
- Is stateless, disposable, and easy to replace

---

## What a Relay Node Is Not

A relay node does **not**:

- Produce blocks
- Participate in leader election
- Hold VRF, KES, stake, or payment keys
- Sign blocks or certificates
- Participate in governance or voting
- Serve ledger query APIs for wallets or explorers
- Act as a source of ledger authority

These responsibilities belong to block-producing nodes and data nodes.

---

## Benefits of Relay Nodes

Relay nodes provide critical benefits to both stake pool operators and the Cardano network:

- **Security isolation**  
  Block-producing nodes remain protected from direct internet exposure.

- **Fast block propagation**  
  High peer connectivity reduces propagation latency and stale blocks.

- **Network resilience**  
  Multiple relays create redundant paths for blocks and transactions.

- **Operational simplicity**  
  Relay nodes are keyless, disposable, and easy to scale or redeploy.

- **Protocol health**  
  Reliable diffusion supports Ouroboros timing assumptions and overall network liveness.

Relay nodes collectively form the **backbone of Cardano’s P2P networking layer**.

---

## Technical Specification

### Functional Responsibilities

**Block Diffusion**
- Receive newly produced blocks from peers
- Perform basic validation for protocol correctness
- Forward blocks rapidly to other peers
- Minimize global propagation latency

**Transaction Diffusion**
- Accept transactions into a local mempool
- Relay transactions to peers
- Ensure transactions are available to block-producing nodes

**Peer Connectivity**
- Maintain a high number of peer connections (typically 10–20+)
- Handle peer churn, reconnections, and latency variance
- Balance inbound and outbound traffic
- Provide redundant propagation paths

---

### Explicitly Excluded Responsibilities

Relay nodes intentionally exclude:

- Block forging or signing
- Consensus decision-making
- Ledger authority
- Governance participation
- Long-term secret or key management

This strict separation of concerns is central to Cardano’s security model.

---

## Role in Stake Pool Topology

Internet / P2P Network
|
Relay Nodes
|
Block-Producing Node

- Relay nodes connect to the global network
- Block-producing nodes connect only to trusted relays
- No public peer connects directly to a block-producing node

---

## Node Role Comparison (Relay vs Data vs Block Producer vs Wallet)

| Capability / Property | Relay Node | Data Node | Block-Producing Node | Wallet Node |
|---|---|---|---|---|
| Produces blocks | No | No | Yes | **No** |
| Holds private keys | No | No | Yes (VRF/KES) | **Yes** (payment/stake; often HW wallet) |
| Internet-facing | Yes | Sometimes | No | **Usually No** (local or behind gateway) |
| Primary function | Network diffusion | Read-only ledger queries | Block creation | **Key/address mgmt; UTxO tracking; tx build/sign/submit** |
| Ledger validation | Basic (for forwarding) | Full (for queries) | Full (authoritative) | **Minimal** (relies on backend data) |
| Runs mempool | Yes | Optional | Yes | **No** |
| Replaceable | Yes | Yes | No | **Yes** (if keys/mnemonics backed up) |
| Typical peer count | High (10–20+) | Low–Medium | Low | **Very low** (1–3 backends) |
| Exposes APIs | No | Yes | No | **Yes** (CLI/REST/GUI; CIP-30 bridge) |
| Attack surface | Low | Medium | High | **Medium** (key custody risk) |
| Address/Key management | No | No | No (ops keys only) | **Yes** (HD derivation, import/export) |
| Restore from mnemonic | No | No | No | **Yes** (deterministic restore; watch-only) |
| Hardware wallet support | No | No | No | **Yes** (USB/BLE; external signing) |
| Transaction construction | No | No | No | **Yes** (coin/asset select, change, fee/size est.) |
| Plutus awareness | No | Read/inspect only | Executes in block assembly | **Build-time only** (datums, redeemers, reference inputs/scripts, collateral) |
| Delegation/Governance | No | Query only | Applies certs in blocks | **Yes** (build/sign staking certs, votes; submit) |
| Chain data dependency | Peers | Indexed storage + peers | Full ledger + peers | **Backend node/API** (data + submit endpoints) |
| Mempool visibility | For relay policy | Optional read-only | Full | **No** (may track own pending set) |
| Local storage footprint | Small | Medium→Large (indexes) | Large (full chain/state) | **Small** (keys + wallet indices) |
| Typical interfaces | P2P only | gRPC/REST for queries | P2P only | **CLI/REST/GUI; browser bridge** |
| SLO highlights | Propagation latency | Tip lag; query P50/P95 | Production & propagation | **Build latency; restore time; submit success rate** |

### Glossary (brief)
- **VRF/KES:** Keys used by block producers for leader election (VRF) and block signing (KES).  
- **UTxO:** Unspent Transaction Output—wallet balances are tracked as sets of UTxOs.  
- **CIP-30 bridge:** Browser wallet API that dApps use to request addresses, signatures, and transaction submission from the user’s wallet.  
- **Plutus build-time:** Preparing script inputs (datums, redeemers, reference inputs/scripts, collateral) before submission; actual execution occurs during block validation.  
- **SLO:** Service Level Objective—target reliability/latency metrics (e.g., submit success ≥ X%, restore ≤ Y minutes).


---

## Operational Characteristics

From an operational perspective, relay nodes:

- Require good bandwidth and stable connectivity
- Benefit from geographic distribution
- Are safe to redeploy without key recovery
- Are suitable for testing and experimentation
- Contain no secrets that must be backed up

---

## Summary

A **relay node** is a public, keyless Cardano node dedicated to the rapid forwarding of blocks and transactions. By separating networking concerns from consensus and ledger authority, relay nodes improve security, performance, and resilience across the Cardano ecosystem.

## Why Relay Nodes Matter

Cardano’s consensus protocol depends on timely block propagation to:

- Minimize stale (or orphaned) blocks
- Reduce temporary forks
- Preserve protocol timing assumptions (Δ bounds)
- Ensure fairness among stake pools

Relay nodes form the **mesh network** that sustains Cardano’s global synchronization.

---

## Role in Stake Pool Architecture

A standard stake pool topology separates responsibilities:

- **Relays**: Public, network-facing
- **Block Producers**: Private, consensus-critical

This isolation improves both **security** and **performance**.

---

## Key Benefits

- High-speed block and transaction propagation
- Reduced attack surface for block producers
- Improved resilience to network churn
- Easier horizontal scaling and geographic diversity
- Safe public exposure (keyless operation)

## Architectural Diagrams

                ┌───────────────────────────┐
                │     Global Cardano P2P     │
                │           Network          │
                └───────────┬────────────────┘
                            │
                            │
            ┌───────────────▼───────────────┐
            │            Relay Node           │
            │  - Public                       │
            │  - No private keys              │
            │  - Forwards blocks + txs        │
            └───────────────┬───────────────┘
                            │ Internal-only
            ┌───────────────▼───────────────┐
            │       Block Producer Node       │
            │  - VRF/KES keys                 │
            │  - Mints blocks                 │
            │  - Not internet-exposed         │
            └────────────────────────────────┘

---

## Acropolis Node Roles

                            ┌────────────────────────────┐
                            │         Data Nodes          │
                            │   (Wallets / Explorers)     │
                            └───────────────┬────────────┘
                                            │
    ┌────────────────────────────────────────▼────────────────────────────────────────┐
    │                                   Relay Nodes                                     │
    │  - Public-facing                                                                  │
    │  - High peer counts                                                               │
    │  - Block and transaction diffusion                                                │
    └─────────────────────────┬──────────────────────┬─────────────────────────────────┘
                              │                      │
                              │ Internal-only         │ Internal-only
                              │                      │
               ┌──────────────▼─────────────┐   ┌────▼──────────────────┐
               │     Block Producer Node     │   │   Block Producer Node │
               │   (VRF/KES, isolated)       │   │   (VRF/KES)           │
               └────────────────────────────┘   └───────────────────────┘

# Use Cases

## Use Case 1 — Stake Pool Operator

**As a Stake Pool Operator**, I want to deploy relay nodes that connect to the global Cardano network so that my block-producing node can remain isolated and secure while still propagating newly minted blocks quickly.

---

## Use Case 2 — Systems Reliability Engineer

**As a Systems Reliability Engineer**, I want to monitor relay node peer counts, propagation latency, and connection churn so that I can maintain network resilience and diagnose diffusion issues.

---

## Use Case 3 — Network Researcher / Protocol Tester

**As a Network Researcher**, I want to configure relay nodes with artificial latency, packet loss, and peer churn so that I can evaluate the robustness of the node’s networking mini-protocols under adverse conditions.

---

## Use Case 4 — Ecosystem Developer

**As an Ecosystem Developer**, I want to deploy a relay node on testnets without holding keys so that I can experiment with protocol changes and network behavior safely.

---

## Use Case 5 — Security Engineer

**As a Security Engineer**, I want relay nodes to be keyless and disposable so that public network exposure does not increase the risk to consensus-critical infrastructure.

# Wallet Node

Role

A wallet node is an application/service that manages keys and addresses, tracks the wallet’s UTxOs, and builds/signs/submits transactions on behalf of users. It does not participate in consensus or block production.

Core capabilities

Key & address management

BIP-32/HD derivation (payment/stake keys), bech32 addresses, mnemonic import/restore.

Support for hardware wallets; optional passphrase/encryption at rest.

Wallet state tracking

Maintains the set of UTxOs belonging to its addresses (and associated metadata like tokens, datums).

Keeps balances per account/asset; tracks stake key registration/delegation state.

Transaction construction

Coin/asset selection (min-ADA rules, multi-asset bundles).

Fee and size estimation; change output creation.

Plutus-aware building: redeemers, datums (inline/hash), reference inputs, reference scripts, collateral, execution-unit budgeting.

Signing & submission

Locally signs with private keys (or delegates to hardware).

Submits transactions to the network via a full node API (own node or a remote provider).

Delegation & governance (Conway+)

Staking certificates (register/delegate/deregister), withdrawals.

Governance votes/certificates if supported by policy.

Recovery & portability

Deterministic restore from mnemonic; resync wallet state from chain data.

Export/import of watch-only wallets (no private keys).

How it gets chain data (common deployment patterns)

Bundled “light” mode: connects to a Data Node (or Haskell node APIs via Ogmios/Kupo-style services) for read-only queries; keeps only wallet-scoped indices locally.

Self-hosted “full” mode: runs a local full node (or data node) and queries it directly; higher reliability/privacy, more storage.

Interfaces

Programmatic: gRPC/REST (for apps and services), WebSocket for updates.

End-user: CLI and/or GUI.

dApp integration: browser extension or CIP-30-style bridge (exposes signing and submission under user consent).

Security posture

Key isolation: private keys never leave the wallet; optional hardware-wallet flow or air-gapped signing.

Least privilege: read-only chain access; only transaction submission as a “write”.

Deterministic builds & audit logs: record tx build inputs/outputs, witness counts, and hashes for support/forensics.

Performance & reliability targets (typical)

Sync/restore: complete restore from snapshot/back end within a bounded time (e.g., <30–60 min for active wallets).

Build latency: P50/P95 transaction build (including script pre-eval) within product targets.

Resilience: graceful handling of node outages; automatic resubmission/backoff; idempotent operations.

Non-goals (by design)

No consensus/validation beyond what’s required to build valid transactions (it trusts its data source for chain state).

No block production, VRF/KES, or op-cert handling.

No public mempool service (may cache pending submissions for UX, but it isn’t a relay).

How it differs from other nodes

Relay: network edge for propagation; no keys/tx building.

Data Node: read-only chain indexing/queries at scale; no keys/tx submission.

Block Producer (Praos/Leios): forges blocks; holds hot keys; sits behind relays.

Wallet Node: user-facing, key-holding, builds/signs/submits transactions; relies on relay/full/data nodes for chain data and propagation.

