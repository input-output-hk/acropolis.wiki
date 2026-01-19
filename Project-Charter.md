# Project Charter (Acropolis)
Updated Jan, 2026 by Team Lead

## Mission

Acropolis delivers a modular, Rust-based Cardano node that brings fast, trustworthy on-node data access and AI-powered developer interactions, enabling builders to ship scalable applications with fewer moving parts.

## Vision

Acropolis will deliver a modular, Rust-based Cardano node that makes on-node data fast and accessible and unlocks AI-powered developer interactions while building a team culture that treats decision-making as a capability to be distributed, not centralized. We will push authority to the people closest to the facts, define clear intent and guardrails, and expect leaders at every level to decide and act without waiting for permission. By combining disciplined delivery with empowered ownership, we will grow new leaders, increase throughput and quality, and ship a product the ecosystem can trust.

## Acropolis Operational Model

We execute the Acropolis vision through a lightweight operating model that combines clear accountability with distributed authority: Chris (Team Lead), Leonard (Project Leader), and Paul (Architect) form the Program Leadership Core to handle exceptions—cross-stream tradeoffs, external commitments, and risks that cross defined boundaries—while most decisions are made close to the work within clear guardrails. Cross-cutting constraints and gates are coordinated in the weekly Cross-Functional Leaders Forum led by Anita (Delivery), ensuring quality, reliability, product acceptance, communications, and formal methods are translated into tracked actions that the Project Leader integrates into the execution plan. A critical safety principle in this model is psychological and operational: we reduce decision paralysis by making it safe to act with intent, to say “I don’t know,” and to surface uncertainty early—because that is how we learn faster and avoid hidden failure modes. Mistakes and surprises are treated as inputs to improve the system: we capture what we learned, update checklists, tests, gates, and playbooks, and steadily raise quality without reverting to permission-based control. Escalation is reserved for boundary-crossing decisions (documented); everything else is an opportunity to build competence, share context, and strengthen the process through continuous learning.

## Roles, Charters, and Decision Rights

### Role list (assigned)

    Acropolis Team Lead (Chris)
    Project Leader (Leonard)
    Architect (Paul)
    Delivery (Anita)
    Quality Lead (Martin)
    Product Manager (**TBD**)
    Community/Communications (Rupert)
    Formal Methods (Ramsay)
    SRE (Jon)

### Program Leadership Core

Chris (Team Lead) + Leonard (Project Leader) + Paul (Architect)

**Purpose**: maintain delivery integrity, technical coherence, and stakeholder trust without centralizing day-to-day decisions.
Cadence: 2×/week, 30 minutes, “exceptions only” (risks, decisions needed, dependency escalations, milestone health).

Escalate to this team only if a decision:

* threatens a milestone by > 2 weeks
* changes a cross-stream interface or architectural contract
* changes externally visible behavior or API contracts
* increases correctness, security, or consensus risk
* increases operational risk (SLO/perf/regression risk, data loss risk)
* requires headcount/budget changes
* creates or modifies a public commitment (scope/dates)

Everything else should be decided by the relevant owner below.

### Acropolis Team Lead (Chris)

Charter: Own overall mission, quality bar, and delivery outcomes for Acropolis; protect focus, ensure alignment across functions, and sponsor AI strategy and spec-driven development initiatives.
Decides:

* External commitments (dates, scope promises, partner commitments)
* Scope boundaries and what is explicitly out of scope
* Risk acceptance (what ships with known issues, what cannot)
* Budget and staffing changes, role allocation, major prioritization conflicts
* "Non-negotiables” (security posture, correctness bar, release readiness rules)
* Accountable for: final delivery outcomes, stakeholder alignment, and maintaining an empowered operating model.

### Project Leader (Leonard)

Charter: Run the execution engine: planning, flow, backlog integrity, milestone tracking, and reporting; enforce operational discipline so teams can ship predictably.
Decides:

* Planning cadence, backlog structure, and WIP policy (within agreed constraints)
* Sequencing and scope slicing to hit milestones
* Definition of Ready enforcement and intake triage
* Routine weekly status updates (authorship), program dashboards, and meeting hygiene
* Accountable for: delivery predictability and transparency; surfacing risks early with clear options.

### Architect (Paul)

Charter: Maintain architecture coherence, interface stability, and technical integrity across streams; ensure modularity goals are preserved while enabling delivery.
Decides:

* Cross-stream interface designs, module boundaries, and technical standards
* Reference architectures for key subsystems (sync, validation, storage, APIs, runtime)
* Technical decision facilitation across teams; resolves design conflicts
* Accountable for: a coherent system that can evolve safely; minimizing architectural drift and integration risk.

### Delivery (Anita)

Charter: Own cross-project dependencies, integration readiness, and coordination with other internal initiatives; ensure external milestones are delivered with complete acceptance artifacts and executive-ready reporting.
Decides:

* Dependency register format, owners, due dates, and readiness criteria
* Integration plans and handshake milestones with partner teams
* Escalation paths and follow-up cadence for blocked items
* The operational workflow for external milestone delivery (e.g., Intersect), including acceptance evidence collection and submission process
* Planning logistics for offsites, hackathons, and major team meetings that support delivery outcomes
* Accountable for:
  * External milestone delivery management: ensuring Intersect milestones are tracked, scheduled, and landed with the required evidence
  * Milestone acceptance artifacts: ownership of milestone acceptance forms and completeness of supporting documentation
  * Monthly status reporting: producing monthly status updates derived from the weekly updates, with clear narrative and trend view
  * Executive briefings: preparing concise briefings as needed for upper management (risks, asks, decisions, progress)
  * Integration readiness: preventing dependency surprises and ensuring integration work is scheduled, staffed, and tracked

### Quality Lead (Martin)

Charter: Own quality strategy and release confidence; define and operate the test and validation gates that prevent regressions and “false done.”
Decides:

* Test strategy (unit/integration/system), coverage expectations, and test environments
* Release qualification gates; defect severity taxonomy and triage rules
* When to stop-the-line due to quality risk (with clear criteria)
* Accountable for: measurable quality improvements, predictable release readiness, and transparent defect posture.

### Product Manager (Carlos)

Charter: Own product intent: use cases, prioritization, acceptance criteria, and customer feedback loops; ensure what is built delivers real-world value and is adoptable.
Decides:

* Use-case prioritization and MVP definitions (within program constraints)
* Acceptance criteria and user-facing success metrics
* Pilot selection and customer discovery cadence; feedback incorporation process
* Accountable for: building the right thing; preventing misaligned work and ensuring adoption readiness.

### Communications/Community (Rupert)

Charter: Own community communications and external narrative hygiene; create predictable outbound updates and structured inbound feedback to reduce ad-hoc interrupts.
Decides:

* Update cadence, formats, and channels for community/project communications
* Release communications plan, changelog framing, and feedback intake mechanisms
* Community Q&A workflows and escalation routing
* Accountable for: consistent messaging, reduced stakeholder noise, and high-signal feedback loops.

### Formal Methods (Ramsay)

Charter: Provide assurance on high-risk components through specs, proofs, and/or rigorous validation; define where formal methods add the most leverage and integrate it into delivery gates.
Decides:

* What gets specified/verified and at what depth (based on risk)
* Proof/spec deliverables and acceptance criteria for “assurance complete”
* Review checkpoints for correctness-critical modules
* Accountable for: assurance that is targeted, schedule-aware, and materially reduces risk.
* How empowerment works day-to-day (intent language)

## Intentions - Not Permission

Team members and leads should act using intent statements:

    “My intent is to ___ because ___. Constraints are ___. Success looks like ___. I’m proceeding unless there’s a blocker by ___.”

Leadership responds with constraints and checks—not permission—unless escalation thresholds are triggered.
Suggested minimal cadence (so this stays lightweight)

## Meetings

Meetings are for doing work, certifying decisions, processes and deliverables - not for status updates.
Only actors attend meetings. Observers can read the notes.

* Developer standups, according the Project Leader.
* Program Leadership Core: 2×/week, 30m (exceptions only)
* Cross-functional leads sync (Anita, Martin, Carlos, Rupert, Ramsay): 1×/week, 45m (exceptions only)

## Status Reports

Only until we have a dashboard up and running,

* Async weekly update: authored by Leonard, reviewed by Chris, includes: Done / Next / Risks / Decisions needed
* Monthly status update: authored by Anita, derived from the weekly updates, focused on milestones, trends, and executive-level narrative

## Acropolis — Issue Escalation Playbook + Cross-Functional Leaders Forum (Pattern A)

The Project Leader participates in the cross-functional forum as an integrator/facilitator for execution, but the forum is led by **Anita (Delivery)**.

----

## 1) Issue Escalation Playbook (Acropolis)

### Purpose
Resolve issues at the **lowest competent level**, escalate only when required, and ensure escalations arrive with the information needed for fast decisions.

### Default resolution path
1. **Owner resolves within their charter** (no escalation).
2. If cross-functional, create a **tracked action** and coordinate in the **Cross-Functional Leaders Forum**.
3. Escalate to the **Program Leadership Core** only when an escalation threshold is crossed.

### Escalation thresholds (must escalate to the Program Leadership Core)
Escalate if the issue:
- threatens a milestone by **> 2 weeks**
- changes a **cross-stream interface** or architectural contract
- changes **externally visible behavior** or API contract
- increases **correctness, security, or consensus** risk
- increases **operational risk** (SLO/perf/regression risk, data loss risk)
- creates or modifies a **public commitment** (scope/dates)
- requires **headcount/budget** changes
- triggers a **stop-the-line gate** (Quality / Reliability / Formal Methods)

### What a valid escalation must contain (required fields)
Escalations missing these fields are returned for completion.

- **Issue statement:** one sentence, measurable
- **Impact:** what breaks, who is affected (milestone, customer, SLO, release)
- **Time sensitivity:** decision needed by when
- **Owner:** who will execute once decision is made
- **Options:** at least two (A/B), with tradeoffs
- **Recommendation:** preferred option + why
- **Evidence:** links to data (issues/PRs, metrics, test results, incident notes)

### Escalation workflow and roles (updated)
- **Cross-functional issues** are surfaced and coordinated in the forum led by **Anita (Delivery)**.
- **Anita** ensures cross-functional issues are either:
  - resolved with tracked actions and clear owners, or
  - packaged for escalation with required fields.
- **Leonard (Project Leader)** ensures accepted actions are reflected in the execution system (backlog/WIP/milestone plan).
- **Urgent escalations (within 48 hours):** Anita coordinates completion of the escalation packet and routes it to the Core; Leonard provides plan/schedule options and impacts.

### Decision logging
Every escalated decision produces a decision record (location defined by the Program Leadership Core):
- decision, owner, date
- rationale (2–3 bullets)
- follow-up actions + due dates

---

## 2) Cross-Functional Leaders Forum (Pattern A, Led by Anita)

### Name
**Acropolis Cross-Functional Leaders Forum (XFN Forum)**

### Leadership and purpose (updated)
- **Forum Lead:** **Anita (Delivery)**
- **Execution Integrator:** **Leonard (Project Leader)**

**Purpose:** coordinate cross-functional constraints and gates so they are translated into:
- planned work (issues/PRs),
- external milestone acceptance artifacts (e.g., Intersect),
- and accurate weekly/monthly narratives.

This is **not** an engineering status meeting.

### Membership
- **Anita (Delivery)** — forum lead; dependencies + external milestone delivery artifacts
- **Leonard (Project Leader)** — execution integrator (backlog/WIP/milestones), ensures actions land in the plan
- **Martin (Quality Lead)** — test strategy + quality gates
- **Jon (SRE)** — SLOs + operational/performance gates (include when reliability/perf is in scope)
- **Carlos (Product Manager)** — acceptance criteria + customer feedback loops
- **Rupert (Comms)** — community commitments + release comms
- **Ramsay (Formal Methods)** — assurance scope + proof/spec gates
- **Paul (Architect)** — optional; attends when interface/architecture collisions are on the agenda
- **Chris (Team Lead)** — optional; attends only when escalations are anticipated or high-risk items are active

### Cadence
- **Weekly, 45 minutes**, “exceptions only.”

### Inputs (submitted async before meeting)
Each functional lead submits 3 bullets:
- **What changed** since last week (deltas only)
- **What’s at risk** (include trigger conditions)
- **What action/decision is needed** (owner + due date)

### Standard agenda (45 minutes)
1) **External milestone readiness + acceptance artifacts (10 min)** *(Anita leads)*
- Intersect milestone status, evidence collection plan, acceptance form readiness
- Dependency register changes and integration readiness risks

2) **Gates check (10 min)**
- Quality gates (Martin)
- Reliability/performance gates (SRE)
- Assurance gates (Ramsay)

3) **Top risks and collisions (15 min)** *(Anita facilitates)*
- Cross-functional collisions (product asks vs gates vs schedule)
- Partner/customer coordination issues and comms risks (Rupert)
- Confirm which items require Architectural involvement (Paul)

4) **Actions + integration into plan (5 min)** *(Leonard confirms)*
- For each action: owner, due date, tracking link, definition of done
- Leonard confirms incorporation into backlog ordering/WIP/milestone slicing

5) **Escalations to Program Leadership Core (5 min)** *(Anita owns escalation readiness)*
- Identify which items cross thresholds
- Assign an escalation packet owner and due date (24–48h)

### Outputs (published immediately after)
**Anita publishes** (with Leonard contributing execution details):
- **Action list** (owner, due date, link, definition of done)
- **Escalations list** (packet owner, due, decision-needed-by date)
- **Gate status summary** (pass/warn/fail with one-line rationale)
- **External milestone readiness snapshot** (acceptance artifacts status)

### Behavioral rules (to preserve autonomy)
- Functional leads **own their gates** and decisions within charter.
- **Anita** runs the forum and owns cross-functional coordination and external milestone readiness.
- **Leonard** integrates outcomes into execution (backlog/WIP/milestones); he does not approve functional decisions.
- No “parking lot” discussions: if it needs work, it becomes a tracked action.
- If it crosses a threshold, it becomes an escalation packet—no vague “FYIs.”

# Acropolis RACI (Initial)

## Roles (abbreviations)
- **TL** = Acropolis Team Lead (**Chris**)
- **PL** = Project Leader (**Leonard**)
- **DEL** = Delivery (**Anita**)
- **ARCH** = Architect (**Paul**)
- **QA** = Quality Lead (**Martin**)
- **SRE** = Reliability Lead / SRE (**Jon**)
- **PM** = Product Manager (**Carlos**)
- **COMM** = Comms (Community Communications) (**Rupert**)
- **FM** = Formal Methods (**Ramsay**)

**Legend:**  
- **R** = Responsible (does the work)  
- **A** = Accountable (owns the outcome/decision)  
- **C** = Consulted (two-way input)  
- **I** = Informed (kept in the loop)

## RACI Matrix

| Activity / Deliverable | TL (Chris) | PL (Leonard) | DEL (Anita) | ARCH (Paul) | QA (Martin) | SRE (Jon) | PM (Carlos) | COMM (Rupert) | FM (Ramsay) |
|---|---|---|---|---|---|---|---|---|---|
| Program vision, scope boundaries, and non-negotiables | **A/R** | C | C | C | C | C | C | I | C |
| External commitments (dates/scope promises) and stakeholder alignment | **A/R** | C | C | C | I | I | C | C | I |
| Roadmap and milestone definition (what/why) | **A** | R | C | C | C | C | **R** | I | C |
| Milestone sequencing and delivery plan (how/when) | C | **A/R** | C | C | C | C | C | I | C |
| Backlog ownership, kanban policy, WIP limits, and planning cadence | I | **A/R** | C | C | C | C | C | I | I |
| Cross-stream architecture and interface contracts | C | C | I | **A/R** | C | C | C | I | C |
| Technical standards (coding, APIs, module boundaries, integration patterns) | C | C | I | **A/R** | C | C | C | I | C |
| Dependency register and cross-project dependency management | I | C | **A/R** | C | I | I | C | I | I |
| Integration readiness with partner teams (handshake milestones) | I | C | **A/R** | C | C | C | C | I | C |
| Intersect milestone delivery management (tracking, packaging, deadlines) | I | C | **A/R** | C | C | C | C | I | C |
| Intersect milestone acceptance forms + evidence completeness | I | C | **A/R** | C | C | C | C | I | C |
| Release readiness / Go-No-Go decision | **A** | C | C | C | **R** | **R** | C | I | **R** |
| Test strategy, quality gates, and release qualification | I | C | I | C | **A/R** | C | C | I | C |
| Reliability strategy: SLOs/SLIs, operability gates | I | C | I | C | C | **A/R** | C | I | C |
| Performance testing plan and regression management | I | C | I | C | C | **A/R** | C | I | C |
| Observability requirements (metrics/tracing/logging) | I | C | I | C | C | **A/R** | C | I | I |
| Formal methods scope (what gets specified/verified and depth) | I | C | I | C | C | C | C | I | **A/R** |
| Assurance gates for correctness-critical components | I | C | I | C | C | C | C | I | **A/R** |
| Risk register (collection, ownership, trigger conditions) | **A** | **R** | C | C | C | C | C | I | C |
| Weekly async status update (Done/Next/Risks/Decisions) | C | **A/R** | I | C | C | C | C | I | I |
| Monthly status update (derived from weekly; trends + exec narrative) | C | C | **A/R** | I | C | C | C | I | I |
| Executive briefings (upper management: progress, risks, asks) | **A** | C | **R** | C | C | C | C | I | I |
| Community communications cadence and content | C | I | C | I | I | I | C | **A/R** | I |
| Customer/pilot coordination and feedback loop | C | C | C | C | C | C | **A/R** | C | C |
| Offsites, hackathons, and major team meeting planning | C | C | **A/R** | I | I | I | C | C | I |
| Staffing plan and role allocation (capacity shaping) | **A/R** | C | I | C | C | C | C | I | I |
| AI strategy and spec-driven AI development pilots (program-level) | **A/R** | C | I | C | C | C | C | I | C |

---

## Notes (to keep the model lightweight)
- **Single “A” per row** is intentional to avoid ambiguity. Multiple **R** is acceptable when multiple functions execute.
- If a decision crosses escalation thresholds (schedule > ~2 weeks, cross-stream interface change, external commitment, correctness/security/ops risk), it routes to the **Program Leadership Core**.



