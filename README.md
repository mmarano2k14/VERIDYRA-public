# VERIDYRA

**Universal Operational Intelligence Platform**

*One Intelligence Core. Every Industry. Every Discipline.*

> From fragmented enterprise data to trusted operational intelligence, evidence-grounded decisions and governed action.

`Agentic AI` | `Industrial Intelligence` | `Semantic Canonicalization` | `Knowledge Graphs` | `Multi-Provider Integration` | `Enterprise Governance`

---

## Vision

Enterprises operate through a complex ecosystem of ERP systems, operational applications, databases, APIs and specialized software. Each system represents business reality through its own entities, terminology, data structures and rules.

VERIDYRA brings these fragmented perspectives into a common operational intelligence layer. It is designed to understand business data in context, resolve heterogeneous observations into canonical facts, connect them across business disciplines, and support decisions with traceable evidence.

The ambition is not to replace every enterprise application with another monolithic ERP. It is to give enterprises a shared intelligence foundation that can work across their existing systems, industries and operational disciplines.

**Data becomes knowledge. Knowledge becomes intelligence. Intelligence supports accountable decisions.**

## One Core, Multiple Industries

VERIDYRA separates the reusable intelligence core from the business semantics of each industry and discipline. An enterprise selects the capabilities relevant to its operations instead of requiring a separate intelligence platform for every sector.

```text
+--------------------------------------------------------------------------+
|                        VERIDYRA INTELLIGENCE CORE                        |
|        Identity | Canonical Data | Graph | Reasoning | Governance        |
+--------------------------------------------------------------------------+
                                      |
+--------------------------------------------------------------------------+
|                        Composable Industry Packs                         |
+--------------------------------------------------------------------------+
                                      |
        +-------------------+---------+---------+-------------------+
        |                   |                   |                   |
+--------------+    +--------------+    +--------------+    +--------------+
| Agriculture  |    |Manufacturing |    |    Energy    |    |  Logistics   |
+--------------+    +--------------+    +--------------+    +--------------+
        |                   |                   |                   |
        +-------------------+---------+---------+-------------------+
                                      |
+--------------------------------------------------------------------------+
|                       SHARED BUSINESS DISCIPLINES                        |
|     Inventory | Procurement | Assets | Maintenance | Quality | Audit     |
+--------------------------------------------------------------------------+
```

An Industry Pack describes an industry-specific composition of capabilities. A Discipline Pack defines reusable business entities, facts, relationships, rules, workflows and action contracts. These concepts are independent of technical tenancy and enterprise authorization.

Illustrative industries include agriculture, manufacturing, energy, logistics and services. The same discipline can participate in several industry compositions without duplicating the intelligence core.

### Enterprise Context

```text
Tenant                 Technical isolation and identity boundary
  |
Organization           Customer administration and ownership
  |
Enterprise             Operated business, site or business unit
  |
Industry Context       Relevant sector and operating profile
  |
Discipline Packs       Composable business capabilities
  |
Enterprise Profile     Versioned composition of installed capabilities
```

Industry classification is not a security boundary. Enterprise context, resource permissions and applicable policy determine access to operational information.

---

## Core Capabilities

| Capability | Purpose |
|---|---|
| Multi-provider data integration | Connect heterogeneous operational systems through versioned provider contracts and mappings. |
| Semantic normalization | Translate source-specific data into common business concepts, types and units. |
| Canonical entity resolution | Represent business identities independently of individual provider schemas. |
| Business truth resolution | Evaluate source observations using explicit rules, authority and applicability. |
| Evidence and provenance | Preserve original observations, source references, revisions and derivation history. |
| Knowledge graph | Connect business entities and facts across disciplines and enterprise context. |
| Governed AI reasoning | Analyze frozen business context and produce traceable findings, claims and proposals. |
| AI-assisted authoring | Assist with semantic definitions, provider mappings and reviewed learning feedback. |
| Action Workbench | Prepare, validate, revise and preview structured business commands. |
| Enterprise governance | Enforce scoped access, versioned contracts, policy and approval boundaries. |
| Operational observability | Inspect evidence, reasoning runs, proposals and historical outcomes. |

---

## From Provider Data to Operational Intelligence

```text
+--------------------------------------------------------------------+
|                        OPERATIONAL SYSTEMS                         |
|         ERP | WMS | EAM | QMS | Business APIs | Databases          |
+--------------------------------------------------------------------+
                                   |
                                   v
+--------------------------------------------------------------------+
|                     PROVIDER INTEGRATION LAYER                     |
|       Versioned Contracts | Adapters | Mappings | Validation       |
+--------------------------------------------------------------------+
                                   |
                                   v
+--------------------------------------------------------------------+
|                     EVIDENCE & INGESTION LAYER                     |
|         Source Identity | Immutable Evidence | Idempotency         |
+--------------------------------------------------------------------+
                                   |
                                   v
+--------------------------------------------------------------------+
|                      CANONICAL BUSINESS TRUTH                      |
|     Entities | Typed Facts | Resolution | Conflicts | Lineage      |
+--------------------------------------------------------------------+
                                   |
                                   v
+--------------------------------------------------------------------+
|                          KNOWLEDGE GRAPH                           |
|      Cross-Discipline Relations | Scoped Context | Snapshots       |
+--------------------------------------------------------------------+
                                   |
                                   v
+--------------------------------------------------------------------+
|                       GOVERNED INTELLIGENCE                        |
|     Reasoning Frames | Agents | Findings | Claims | Proposals      |
+--------------------------------------------------------------------+
                                   |
                                   v
+--------------------------------------------------------------------+
|                     OPERATIONAL DECISION LAYER                     |
|     Human Review | Command Drafts | Effect Preview | Authority     |
+--------------------------------------------------------------------+
                                   |
                                   v
                     Governed Execution Boundary                      
```

The architecture keeps original evidence separate from the interpretation of that evidence. Provider data, canonical facts, analytical findings, AI-generated claims and authorized business effects are not interchangeable.

### Semantic Canonicalization

Canonicalization is more than renaming JSON properties. It requires a shared understanding of entity identity, business meaning, types, units, scope, source authority and the conditions under which a value can be used.

```text
 Provider A observation          Provider B observation
          |                               |
          v                               v
  Source-specific schema          Source-specific schema
          |                               |
          +---------------+---------------+
                          |
                   Versioned mapping
                          |
                          v
               Canonical observations
                          |
                   Source resolution
                          |
                          v
             Scoped, traceable business fact
                          |
            +-------------+-------------+
            |                           |
       Source evidence           Business context
```

Conflicting, incomplete or stale observations should remain visible rather than being silently converted into certainty. Resolution history is retained so that the same business fact can be traced back to the evidence and rules that produced it.

## Hybrid Intelligence and Governed Reasoning

VERIDYRA combines structured operational knowledge, deterministic processing and AI-assisted reasoning. Its model gateway supports configurable local inference and OpenAI-compatible model services, while the application retains ownership of business truth, permissions and operational effects.

```text
                  Operational question or finding
                                 |
                                 v
                    Frozen Reasoning Frame
          +---------------------------------------------+
          | Enterprise context, versioned facts, graph  |
          | relationships, findings and source evidence |
          +----------------------+----------------------+
                                 |
              +------------------+------------------+
              |                                     |
              v                                     v
+-----------------------------+       +-----------------------------+
| Deterministic Intelligence  |       | AI-Assisted Intelligence    |
| - Typed facts and rules     |       | - Local inference           |
| - Source authority          |       | - Frontier model services   |
| - Semantic relationships    |       | - Analysis and suggestions  |
| - Context validation        |       | - Complex reasoning support |
+--------------+--------------+       +--------------+--------------+
               |                                     |
               +------------------+------------------+
                                  |
                                  v
                    Evidence-backed proposal
                                  |
                                  v
               Claim validation and scoped review
                                  |
                                  v
                  Draft and deterministic preview
                                  |
                                  v
                    Governed action boundary
```

The intelligence layer is designed around a knowledge-first principle: use structured facts and deterministic mechanisms where sufficient, and use model assistance where interpretation or complex reasoning adds value.

A model output is an analytical claim, not a business fact or an execution grant. Proposals retain their evidence, reasoning context and model or adapter version. Missing or conflicting information is part of the result.

Versioned AI-assisted authoring and reviewer feedback also provide a foundation for improving mapping and ranking suggestions without silently changing published business contracts.

---

## Business Case Study 01 - Inventory and Supply Intelligence

**Business objective:** combine inventory and procurement information from different providers, resolve a common business fact and explain its relationship to a supplier.

The same Inventory contract was exercised in two enterprise contexts, agriculture and energy, using two controlled provider adapters with different source representations.

```text
                MULTI-PROVIDER INVENTORY INTAKE

   Provider A: stock data       Provider B: stock data
              |                            |
              +-------------+--------------+
                            |
                 Shared Inventory Contract
                            |
                     Canonical quantity
                            |
             +--------------+---------------+
             |                              |
      Agriculture context             Energy context
          120 units                       37 units
             |                              |
             +--------------+---------------+
                            |
           Procurement facts and supplier evidence
                            |
                            v
              Inventory item -- supplied-by --> Supplier
                            |
                            v
             Frozen, evidence-backed reasoning frame
```

The quantities shown are the separate resolved values from two controlled enterprise scenarios, not a sum or a comparison of production inventories.

### Demonstrated results

| Measure | Recorded qualification result |
|---|---|
| Accepted provider submissions in the intake study | 4 |
| Repeated submissions resolving to the original evidence | 12 |
| Changed payloads producing conflict receipts | 4 |
| Resolved inventory quantity in Agriculture | 120 units |
| Resolved inventory quantity in Energy | 37 units |
| Cross-discipline supplier relationship | Independently read back in Neo4j in both contexts |
| Concurrent relation creation | One logical relationship per context |
| Frozen reasoning context | 13 facts per context, with source lineage retained |

These results illustrate how VERIDYRA handles heterogeneous provider data, reproducible business truth, replay and cross-discipline graph relationships while preserving enterprise separation.

### Illustrative business questions

- Which supplier is associated with this stock item, and what evidence supports that relationship?
- Is the quantity current, stale, incomplete or disputed?
- Which source observations contributed to the resolved quantity?
- What additional information is required before preparing a replenishment proposal?

The local advisory workflow has also been exercised in a scoped inventory scenario with a persisted proposal and citations to versioned findings and facts. Reopening the original request recovered the same run and evidence without changing the underlying business tables.

---

## Business Case Study 02 - Asset Intelligence Across Industries

**Business objective:** reuse one asset discipline across different industries while retaining the identity, context and governance of each enterprise.

A controlled qualification exercised preparation of an irrigation pump identity in an agricultural enterprise and a solar inverter identity in an energy enterprise. Both scenarios used the same reusable Assets contract under distinct enterprise profiles.

```text
                 SHARED ASSET DISCIPLINE
                           |
             +-------------+-------------+
             |                           |
     Agriculture Enterprise        Energy Enterprise
      Irrigation pump               Solar inverter
             |                           |
             +-------------+-------------+
                           |
              Scoped reasoning proposal
                           |
                  Personal command draft
                           |
              Versioned input correction
                           |
                Deterministic effect preview
                           |
                  Review / approval boundary
```

### Demonstrated results

| Measure | Recorded qualification result |
|---|---|
| Enterprise contexts | 2, under separate tenant and enterprise scopes |
| Reused business contract | Assets |
| Draft provenance | Original reasoning run and proposal retained |
| Historical revision recovery | Original inputs remain readable after subsequent revisions |
| Repeated preview | Matching results on repeated reads of the same revision |
| Concurrent historical reads | 12 matching source references |
| Authorization loss during preparation | Writes rolled back in the tested path |
| Operational mutation in these draft/preview cases | None |

The objective is a reusable operational intelligence layer, not a separate asset application for every industry. The same command contract can be contextualized for different equipment, enterprise profiles and business constraints.

A proposed action is first represented as a structured command. Its inputs, origin, revision and potential effects remain reviewable before any operational execution is permitted.

---

## Reliability, Replay and Evidence Integrity

Operational intelligence needs to survive interruptions, retries, changes in data sources and infrastructure recovery. VERIDYRA uses versioned data contracts, immutable evidence, deterministic resolution and scoped historical read-back to make these situations inspectable.

A controlled graph recovery qualification restored a PostgreSQL backup and reconstructed an already recorded graph projection into a replacement Neo4j store. Independent read-back confirmed the original receipt, its hash, the expected enterprise and exactly one reconstructed node. A frozen graph snapshot was then captured at the expected watermark. The original source graph was preserved.

```text
       Durable PostgreSQL evidence and delivery history
                            |
                     Scoped replay
                            |
                            v
                  Replacement Neo4j graph
                            |
                  Independent read-back
                            |
                            v
            Verified projection and frozen snapshot
```

This illustrates why VERIDYRA treats graph projections as verifiable derived knowledge, not an untraceable replacement for source evidence.

## VERIDYRA Studio

VERIDYRA Studio provides a unified operational and intelligence workspace. Its application shell brings together enterprise context, business configuration, data and provider administration, semantic exploration, analysis, proposals and governance.

| Workspace | Focus |
|---|---|
| Mission Control | Operational and intelligence overview |
| Enterprises / Industries / Disciplines | Business context and capability composition |
| Providers | Provider integration and evidence review |
| Insights | Business findings and analytical context |
| Graph | Canonical entities and their relationships |
| Intelligence | Governed reasoning and evidence-backed proposals |
| Action Workbench | Structured command preparation and effect previews |
| Workflows / Audit | Execution observation, provenance and historical review |
| Identity & Access | Enterprise-scoped permissions and governance |

The Studio is designed to make knowledge and reasoning inspectable rather than hiding the source of a conclusion behind a chat response.

---

## Three Complementary Projects

```text
+-------------------------------+
|   GENERIC SEMANTIC FACTORY    |
|  Learns business capabilities |
|  across software providers    |
+---------------+---------------+
                |
       Reviewed knowledge handoff
                |
                v
+-------------------------------+       +----------------------------+
|            VERIDYRA           |       |  DETERMINISTIC AI RUNTIME  |
|  Operational data and context |<----->|  Technical orchestration   |
|  Canonical business truth     |       |  Durable execution         |
|  Intelligence and governance  |       |  Recovery and observation  |
+-------------------------------+       +----------------------------+
```

**Generic Semantic Factory** discovers and studies business capabilities, providers, documented behaviors and semantic relationships. Its knowledge can be proposed for use in VERIDYRA through reviewed, versioned handoffs.

**VERIDYRA** applies semantic contracts and operational intelligence to enterprise data. It owns the enterprise context, canonical truth, application-level reasoning, policies, approvals and business-effect decisions.

**Deterministic AI Runtime** is a separate technical execution platform designed for durable agentic workflows, recovery, orchestration and observability. VERIDYRA defines the integration boundary so that workflow execution does not replace business authorization or canonical persistence.

Learn more about [Generic Semantic Factory](https://github.com/mmarano2k14/generic-semantic-factory-public).

## Enterprise Governance by Design

- Tenant and enterprise resource scopes enforced on trusted server operations.
- Versioned semantic definitions, mappings, contracts and enterprise profiles.
- Explicit source authority, immutable evidence and traceable business facts.
- Scoped reasoning frames and claim validation against their captured context.
- Reviewable drafts, effect previews and historical revision read-back.
- Separation of model inference, business decisions and execution authority.
- Controlled failure, conflict and replay handling rather than silent overwrites.

A technical worker, model or workflow runtime cannot independently authorize an operational business effect. Application policy and appropriate authority remain separate responsibilities.

---

## Technology Stack

```text
+--------------------+--------------------------------------------+
| Layer              | Technologies                               |
+--------------------+--------------------------------------------+
| Application        | TypeScript, Node.js, Next.js               |
| Studio UI          | React, Tailwind CSS                        |
| Persistence        | PostgreSQL                                 |
| Knowledge graph    | Neo4j                                      |
| Data integration   | Versioned provider SDKs, APIs and mappings |
| AI integration     | Local inference, Ollama, OpenAI-compatible |
| Identity & access  | Generic Identity & Access                  |
| Workflow interface | Deterministic AI Runtime TypeScript SDK    |
| Qualification      | Node test runner, TypeScript, DB checks    |
+--------------------+--------------------------------------------+
```

## Why VERIDYRA?

| Traditional approach | VERIDYRA approach |
|---|---|
| Separate intelligence logic for each industry | Reusable core and composable industry/discipline packs |
| Provider-specific business schemas | Canonical contracts and source-aware mappings |
| Reports without a complete derivation trail | Evidence-linked facts, findings and proposals |
| Isolated application data | Cross-discipline relationships in an enterprise graph |
| Unstructured model recommendations | Typed, reviewable reasoning outputs |
| AI output treated as an action | Governed command preparation and explicit authority |

VERIDYRA is designed to complement enterprise software, preserve existing operational systems and make business knowledge more interoperable, explainable and actionable.

## About This Repository

VERIDYRA is a privately maintained product. This repository presents the platform without exposing its proprietary source code. The case studies summarize controlled qualification results, not customer deployments or universal provider coverage. The Factory evidence-review and Runtime historical observation interfaces have scoped qualification evidence; broader integration and operational execution remain subject to qualification and explicit authority. General business execution is not enabled in the currently qualified scope.

---

**VERIDYRA - One Intelligence Core. Every Industry. Every Discipline.**

Developed by **Marco Marano**, software architect and hands-on engineer focused on agentic AI, distributed systems, enterprise platforms and semantic intelligence.

Open to technical discussions, collaborations and live demonstrations.
