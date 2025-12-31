# Views of Relay, Data, Wallet, and Block Producing Nodes

- **Alternative A (Sizing):** L1 component catalog with **fidelity targets** per node (L/M/H/VH). **No extra notes column.**
- **Alternative B (Communications):** node “stack slices” with the same L1 boundaries.
- **Alternative C (Implementation Sequencing):** dependency-ordered spine including a **guarded** block producer assumption (peers only with relays).

## Fidelity scale
- **L:** happy-path; limited self-heal; minimal abuse resistance  
- **M:** typical production conditions; bounded churn; basic backpressure  
- **H:** robust under churn/partial outages; strong backpressure; automated remediation  
- **VH:** edge-grade hardening; adversarial peers; strict resource isolation; forensic telemetry

---

## Alternative A — Sizing View (L1 × Node Fidelity Matrix)

| L1 Component (staffable boundary) | Relay Node | Data Node | Wallet Node | Block Producing Node (guarded) |
|---|---:|---:|---:|---:|
| **Edge P2P Hardening** (connection lifecycle, churn storms, quotas, isolation) | **VH** | M | M | **L–M** |
| **Protocol Correctness & Defensive Parsing** (state machines, bounded decode, invalid msgs/headers) | **VH** | H | H | **M–H** |
| **Propagation Engine** (gossip strategy, fairness, anti-stall scheduling) | **VH** | L–M | L | **M** |
| **Producer Uplink Gateway** (relay↔BP bridging, allowlists, overload protection) | **H** | — | — | — |
| **Chain Sync & Rollback** (canonical tracking, rollback semantics, fork handling) | **H** | **H** | **H** | **H** |
| **Header & Block Validation Gates** (structural/header/crypto gates; deterministic rejection) | M–H | **H** | **H** | **H** |
| **Snapshot Bootstrap & Fast Catch-up** (trusted import, integrity checks, replay) | L–M | **H** | M–H | M |
| **Chain DB / Storage Primitives** (durable storage, rollback support, compaction) | L–M | **H** | **H** | **H** |
| **Indexing: Explorer/Research** (address/value history, stake/delegation, pool state) | — | **H** | — | — |
| **Indexing: Wallet Semantics** (UTxO/address/balance/history, rollback-correct) | — | L–M | **VH** | L |
| **Governance & DRep Infrastructure** (proposals/votes/DReps/enactment boundaries) | — | **H** | M–H | **H** |
| **Query Serving Layer** (API substrate: pagination, caching, quotas, rollback-consistency) | — | **H** (BlockFrost-class) | **H** (wallet APIs) | L–M |
| **Mempool Observability** (pending lifecycle, subscriptions, rollback-aware notifications) | L–M (optional) | L–M (unless embedded/MEV) | **H** | **H** |
| **Transaction Submission** (admission, propagation handoff, retries, confirmation tracking) | L–M (forward/precheck) | — | **H** | **H–VH** |
| **Mempool Management & Tx Selection** (prioritization, eviction, block assembly inputs) | M | L | M | **VH** |
| **Block Forging & Operational Keys** (leader checks, KES/VRF, signing, cert rotation) | — | — | — | **VH** |
| **Embedded Runtime Host** (module lifecycle, subscriptions to ingest stream) | — | **H** | optional (H if used) | L–M (optional) |
| **Sandboxing & Isolation** (resource limits, crash containment, permissions) | — | **H** | optional | L–M (optional) |
| **Observability & Operations** (SLIs/SLOs, tracing, capacity metrics, auto-remediation hooks) | **VH** | **H** | **H** | **H** |

---

## Alternative B — Communications View (Node Stack Slices)

### Relay Node (edge appliance)
**Purpose:** public-facing network edge: resilience + fast diffusion + operability.

- **Edge P2P Hardening (VH):** hostile/poor connections, churn storms, quotas, isolation, self-heal  
- **Protocol Correctness (VH):** strict mini-protocol state machines; bounded decode; misbehavior handling  
- **Propagation Engine (VH):** gossip fairness, anti-stall scheduling, diffusion latency focus  
- **Producer Uplink Gateway (H):** allowlisted bridge to BP, overload protection, failover paths  
- **Chain Sync & Rollback (H):** header exchange + block fetch sufficient to assist peers  
- **Validation Gates (M–H):** lightweight structural/header gates; not full ledger state  
- **(Optional) Admission Prechecks + Mempool participation (L–M/M):** reduce downstream load, improve propagation  
- **Observability (VH):** per-peer diagnostics, reason codes, brownouts, forensic logging

### Data Node (read-only, validating, analytics/query substrate)
**Purpose:** canonical, rollback-correct data + indexes + APIs; optional embedded DApps.

- **Chain Sync & Rollback (H)**  
- **Header & Block Validation Gates (H)**  
- **Chain DB / Storage Primitives (H)**  
- **Snapshot Bootstrap & Fast Catch-up (H)**  
- **Indexing: Explorer/Research (H):** address/value history, stake/delegation, pool state  
- **Governance & DRep Infrastructure (H)**  
- **Query Serving Layer (H):** BlockFrost-class compatibility, caching, quotas, rollback-consistency  
- **Embedded Runtime Host (H) + Sandboxing (H):** in-node modules without impacting ingest/query paths  
- **Observability (H):** ingest rate, slot lag, query latency, storage growth, tracing

### Wallet Node (privacy-preserving query + submission)
**Purpose:** wallet-grade semantics without third-party dependencies.

- **Chain Sync & Rollback (H)**  
- **Header & Block Validation Gates (H)**  
- **Chain DB / Storage Primitives (H)**  
- **Indexing: Wallet Semantics (VH):** UTxO/address/balance/history with rollback correctness  
- **Query Serving Layer (H):** wallet APIs, privacy controls, consistent semantics  
- **Mempool Observability (H):** pending/confirmed/evicted lifecycle + subscriptions  
- **Transaction Submission (H):** local submit, retry policy, confirmation tracking  
- **Observability (H):** submission latency, pending lag, error taxonomy, capacity signals

### Block Producing Node (guarded behind relays)
**Purpose:** forge blocks safely and reliably; keys never exposed to the public network.

- **Edge P2P Hardening (L–M):** stable allowlisted connections to relays; basic backpressure  
- **Protocol Correctness (M–H):** correctness for liveness; bounded decode without adversarial penalties  
- **Chain Sync & Rollback (H):** must stay at tip and handle forks correctly  
- **Header & Block Validation Gates (H):** safe ingest for mempool and block assembly context  
- **Chain DB / Storage Primitives (H):** durable operation and recovery  
- **Mempool Observability (H):** accurate view of pending set and local admission outcomes  
- **Transaction Submission (H–VH):** admission and propagation coordination (often via relays)  
- **Mempool Management & Tx Selection (VH):** prioritization, eviction, block-building inputs  
- **Block Forging & Operational Keys (VH):** VRF/KES leader checks, signing, cert rotation, operational safety controls  
- **Governance & DRep (H):** enforce protocol updates and governance-related ledger transitions relevant to block validity  
- **Observability (H):** missed-slot diagnostics, forging latency, mempool pressure, peer health to relays

---

## Alternative C — Sequencing View (Implementation Spine Including BP)

Assumption: **guarded BP** topology (BP peers only with your relays). This lets you avoid relay-grade VH work on the BP.

### Phase 0 — Shared foundations (all nodes)
- Common **protocol correctness harness** (decoding bounds, state machine invariants)
- Shared **observability substrate** (metrics/tracing/log schema)
- Shared **storage abstractions** boundaries (so rollback semantics are consistent)

### Phase 1 — Core ingest (Data Node MVP)
- **Chain Sync & Rollback (H)**
- **Header/Block Validation Gates (H)**
- **Snapshot Bootstrap (H)**
- Minimal **operational metrics (H)**

Deliverable: a rollback-correct ingest pipeline and durable storage.

### Phase 2 — Data Node “useful” (APIs + key indexes)
- **Query Serving Layer (H)** (BlockFrost API)
- **Indexing: Explorer/Research (H)** (start minimal: blocks/txs/utxos exposure; then stake/delegation)
- **Governance & DRep Infrastructure (H)** (baseline)

Deliverable: dashboards/explorers/governance analytics supported by a production-grade read path.

### Phase 3 — Wallet Node (semantics + lifecycle)
- **Wallet Indexing (VH)**
- **Wallet Query APIs (H)** (reuse serving substrate)
- **Mempool Observability (H)** (wallet-facing lifecycle)
- **Transaction Submission (H)** (admission + confirmation tracking)

Deliverable: privacy-preserving wallet service with reliable submission and pending state.

### Phase 4 — Block Producer core (without relay-grade networking)
- **Block Forging & Operational Keys (VH)** (VRF/KES, signing, cert rotation, safety boundaries)
- **Mempool Management & Tx Selection (VH)** (block assembly)
- **Submission integration (H–VH)** (local admission + relay handoff)
- **BP ↔ relay allowlisted P2P (L–M)** (stable connectivity)
- **BP observability (H)** (missed slots, forging latency, mempool pressure)

Deliverable: guarded BP that forges blocks reliably in a controlled topology.

### Phase 5 — Relay MVP (functional topology)
- **Edge P2P (M–H initial)** (enough to run public peering in a controlled rollout)
- **Protocol correctness (H initial)** (bounded decode + state correctness, lighter penalties)
- **Propagation engine (H baseline)**
- **Producer uplink gateway (H)**

Deliverable: end-to-end network topology: public ↔ relay ↔ BP, plus optional relay-to-data/wallet peering.

### Phase 6 — Relay hardening to VH (the expensive tranche)
- **Edge P2P Hardening → VH**
- **Protocol defensive parsing → VH**
- **Propagation engine → VH**
- **Edge observability → VH** (forensics, brownouts, automated remediation)

Deliverable: internet-grade relays that survive hostile conditions and high churn at scale.

---

# Use-case → L1/Fidelity → Earliest Phase Mapping (Markdown)

Below is a **use-case → L1/fidelity → earliest phase** mapping using the **Alternative C phases** defined above:

- **Phase 0:** Shared foundations  
- **Phase 1:** Data Node ingest MVP (chain sync + rollback + validation gates + storage primitives + basic ops)  
- **Phase 2:** Data Node “useful” (BlockFrost-class API + core indexes + governance/DRep baseline + snapshots)  
- **Phase 3:** Wallet Node (wallet indexing + mempool observability + transaction submission)  
- **Phase 4:** Block Producer core (forging + tx selection, guarded topology)  
- **Phase 5:** Relay MVP (public topology functional)  
- **Phase 6:** Relay VH hardening (internet-grade)

Assumption: **Block Producer is guarded behind relays**; embedded DApps are primarily hosted on the **Data Node** unless otherwise stated.

---

## Use-case mapping

| ID | Use case (persona goal) | Primary node(s) | Required L1 components (minimum fidelity) | Earliest Phase |
|---:|---|---|---|---:|
| UC1 | **SPO:** read-only node follows Haskell peers and stays at tip; monitor chain health + pool status (registration, stake/epoch, block history, governance participation, topology health) | **Data Node** | Chain Sync & Rollback (H); Header & Block Validation Gates (H); Chain DB / Storage (H); Indexing: Explorer/Research (H); Governance & DRep (H); Query Serving Layer (H); Observability & Ops (H); P2P (M) | **2** |
| UC2 | **SPO:** fast catch-up from trusted snapshot after maintenance/outages | **Data Node** | Snapshot Bootstrap (H); Chain DB / Storage (H); Chain Sync & Rollback (H); Validation Gates (H); Observability & Ops (H) | **2** |
| UC3 | **SPO:** query APIs for blocks/txs/UTxOs/governance so dashboards/alerts don’t rely on BP | **Data Node** | Query Serving Layer (H); Indexing: Explorer/Research (H); Governance & DRep (H); Chain Sync & Rollback (H); Storage (H) | **2** |
| UC4 | **SRE:** Data Node peers with Haskell nodes and auto-heals peers under churn without human intervention | **Data Node** | P2P Hardening (M→H); Protocol Correctness (H); Chain Sync & Rollback (H); Observability & Ops (H) | **1** (basic) / **2** (operationally complete) |
| UC5 | **SRE:** metrics (slot lag, ingest rate, query latency, storage growth) for SLIs/SLOs and capacity plans | **Data Node** (also Relay/Wallet later) | Observability & Ops (H); Chain Sync & Rollback (H); Query Serving Layer (H) for query latency; Storage (H) for growth | **2** |
| UC6 | **Embedded DApp dev:** run inside node and access streams (blocks, txs, governance, stake) | **Data Node** | Embedded Runtime Host (H); Sandboxing & Isolation (H); Chain Sync & Rollback (H); Validation Gates (H); Observability & Ops (H) | **2** (if prioritized) |
| UC7 | **Explorer operator:** comprehensive blockchain visualization for users | **Data Node** | Indexing: Explorer/Research (H); Query Serving Layer (H); Chain Sync & Rollback (H); Storage (H); Observability & Ops (H) | **2** |
| UC8 | **Blockchain researcher:** analyze historical on-chain data for insights/publications | **Data Node** | Indexing: Explorer/Research (H); Query Serving Layer (H); Storage (H); Snapshot Bootstrap (H) (for rebuild/repro); Observability (H) | **2** |
| UC9 | **Governance participant/analyst:** track proposals and voting activity for informed decisions | **Data Node** | Governance & DRep (H); Query Serving Layer (H); Chain Sync & Rollback (H); Storage (H) | **2** |
| UC10 | **Embedded DApp dev:** submit transactions directly to the node it runs on (no side-protocol) | **Wallet Node** (preferred) or Data+Wallet extension | Transaction Submission (H); Mempool Observability (H); Protocol Correctness (H); Chain Sync & Rollback (H); *(If embedded)* Embedded Runtime Host (H) + Sandboxing (H) | **3** |
| UC11 | **Embedded DApp dev:** monitor mempool so DApp can react quickly | **Wallet Node** (preferred) or Data+Wallet extension | Mempool Observability (H); Chain Sync & Rollback (H); *(If embedded)* Embedded Runtime (H) + Sandboxing (H); Observability (H) | **3** |
| UC12 | **Embedded DApp dev:** monitor mempool for MEV activities | **Wallet Node** (preferred) | Mempool Observability (H); Transaction Submission (H) (often required to act); Query/Indexing sufficient for strategy (H on wallet APIs) | **3** |
| UC13 | **DEX dev:** query UTXOs and submit txs through a single service | **Wallet Node** | Indexing: Wallet Semantics (VH); Query Serving Layer (H); Transaction Submission (H); Mempool Observability (H); Chain Sync & Rollback (H) | **3** |
| UC14 | **Wallet service provider:** run own node with full query and submission for privacy and independence | **Wallet Node** | Indexing: Wallet Semantics (VH); Query Serving Layer (H); Transaction Submission (H); Mempool Observability (H); Storage (H); Chain Sync & Rollback (H); Observability (H) | **3** |
| UC15 | **Payment processor:** detect incoming payments and send confirmation txs automatically | **Wallet Node** | Indexing: Wallet Semantics (VH); Query/Subscriptions (H); Mempool Observability (H); Transaction Submission (H); Chain Sync & Rollback (H); Observability (H) | **3** |

---

## Conventions (for keeping this consistent as you add more use cases)

1. **“Embedded DApp + submission” is a product choice.**  
   Clean architecture: **Data Node hosts embedded read-only analytics modules**, while **Wallet Node hosts embedded “active” modules** requiring **mempool + submission**. That is why UC10–UC12 map to **Phase 3**.

2. **Relay and Block Producer are indirectly required for some use cases, but not gating.**  
   Many Data/Wallet use cases can be delivered **before** Phase 5/6 (public relay maturity) if you’re running in a controlled topology for development/testing. Full internet-facing relay robustness becomes gating only when your product depends on operating relays as a hardened edge.
