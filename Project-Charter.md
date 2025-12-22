# Project Charter (Acropolis)

| Core Infrastructure Roadmap Working Group |  |
| --- | --- |
| **GENERAL PROJECT INFORMATION** |  |
| **NAME** | Acropolis |
| **SPONSOR** | IOE |
| **LEAD** | [Christopher Tilt](/people/712020:90dbd2d2-9715-47ca-8ecf-57f14e30e9bd) |
| **STAKEHOLDERS** | TBC |
| **CORE TEAM** | [Leonard Hegarty](/people/619c1cd1ebce47006705c92f) - Delivery  [Rupert Whitehead](/people/712020:124919b6-3d55-4f8f-95e4-1652b381c8c4) - Community/Coms [Michael Karg](/people/6244a496fd5e45007043d262) - Performance  [Martin Kourim](/people/5efb66ec25cebd0bb6b9ece1) - Testing   [Jessica Gilbert](/people/712020:bf4aef80-9b3c-4818-bbf1-3ddf5c2c5211) - Release   [Paul Clark](/people/712020:960506d1-b7af-42be-9cfe-2c9989222da1) - Architecture   [Ramsay Taylor](/people/712020:de792281-51d7-43f2-9549-c4ad23ba66e8) - Formal Methods   [Roger Willis](/people/712020:93524433-cf03-4316-bbef-6d0659ee7bf4) (acting) - Product Management |
| **EXPECTED START DATE (Current Scope)** | Q2 2025 |
| **EXPECTED COMPLETION DATE (Quarter is enough)** | Q4 2025 |
|  |  |
| **PROJECT DETAILS** |  |
| **EXECUTIVE SUMMARY** | The upcoming target for Acropolis is referred to as the Data Node, which includes Intersect Milestones MS5.1-MS5.6 |
| **OBJECTIVES** | - Load Snapshot and start chain instance  - Sync to tip   - Rewards calculation   - Validation to a Phase 1 definition |
| **EXPECTED BENEFITS** | Chain Indexing endpoint, Fast sync |
| **SCOPE** | Boot from snapshot into a selected Cardano epoch, loading state, validating messages and calculating rewards. Provide API access to an external app to reach loaded chain data |
| **OUT OF SCOPE** | Deep validation and transaction confirming Storage of transaction data into an unconfirmed mempool   Deep non-functionals verifying network fabric |
| **Project Phases** | Phase 1 - Data Node - **Completed**  Phase 2 - Under Definition   Phase 3 - Under Definition |
| **Phase 1 - MILESTONES** | - Minimal necessary tracking of governance actions and SPD (MS5.1)  - REST APIs (MS 5.2)  - Integrate and test with application team (MS5.3)   - Block header validation (MS5.4)   - Ledger state validation (MS5.5)   - Transaction validation - phase 1 (MS5.6) |
| **Phase 2 - MILESTONES** | Refer to IntersectMBO Acropolis s/s |
| **MEETING CADENCE** | Daily - Standup Mon/Wed/Fri 16UTC |
| **SUCCESS METRICS (OPTIONAL)** | Under Definition |
| **BUDGET APPROVAL** | 730 |
| **INTERNAL RESOURCES** |  |
| **DATE** | December 2025 |