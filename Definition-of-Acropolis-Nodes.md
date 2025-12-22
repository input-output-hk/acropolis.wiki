# 1. RELAY NODE

## What is a Relay Node?

A **relay node** is a public-facing Cardano network node whose primary purpose is to **rapidly distribute blocks and transactions** across the peer-to-peer network. Unlike a block-producing node, a relay node:

- Holds **no private keys**
- Performs **no block forging**
- Exposes **no sensitive APIs**

Its sole responsibility is network diffusion and protection of the consensus layer.

Relay nodes act as a **buffer layer** between the open internet and secured block producers, enabling high availability and fast propagation without increasing attack surface.

---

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

---

# 2. Relay vs. Data Node vs. Block-Producing Node

| Capability / Property | Relay Node | Data Node | Block-Producing Node |
|----------------------|------------|-----------|----------------------|
| Produces blocks | No | No | **Yes** |
| Holds private keys | **No** | No | **Yes (VRF/KES)** |
| Internet-facing | **Yes** | Sometimes | **No** |
| Primary function | Network diffusion | Read-only ledger queries | Block creation |
| Ledger validation | Basic | Full (for queries) | Full (authoritative) |
| Runs mempool | Yes | Optional | Yes |
| Replaceable | **Yes** | Yes | No |
| Typical peer count | High (10–20+) | Low–medium | Low |
| Exposes APIs | No | Yes | No |
| Attack surface | Low | Medium | High |

---

# 3. Architectural Diagrams

## 3.1 Basic Stake Pool Topology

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

## 3.2 Acropolis Node Roles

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

---

# 4. Use Cases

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

