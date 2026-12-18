[VERIDYRA](../README.md) / [Guide index](index.md) / [Glossary](glossary.md)

# VERIDYRA Studio

**Which screen answers my question?** Each image opens its original resolution. The nine views capture particular sessions. Follow the links to the separately recorded outcomes.

[Find work](#command-center) · [Inspect a rule](#discipline-registry) · [Read history](#intelligence-lab) · [Configure](#administration-hub) · [Check intake](#provider-intake) · [Check rights](#access-checks)

## Command Center

[![Selected Enterprise with profile revision 6, verified releases and workspace links.](../assets/screenshots/veridyra-1.png)](../assets/screenshots/veridyra-1.png)

*1 · Check the active Enterprise before searching for a workspace. The displayed session has an authorized profile read. Its pinned discipline determines which operational views are offered.*

Use **Find a workspace** to locate a destination. Open an Operational Workspace to inspect the published discipline in context. Use Insight Builder to frame the question around an item. Changing the Enterprise changes the scope to check.

## Discipline Registry

[![Published stock-level contract showing the identifier, quantity and stock-item identity reference.](../assets/screenshots/veridyra-2.png)](../assets/screenshots/veridyra-2.png)

*2 · Check which property identifies the item and which carries the count. The release and registry revision provide two coordinates for later review.*

Compare the published version with the draft, including entities, facts, default rules, configuration and mappings. A new version must pass review before an Enterprise can select it. [Follow profile approval](profiles.md).

## Intelligence Lab

[![Truth cycles showing expected stock transitions for 8, 25 and 12 units with deliveries still awaited.](../assets/screenshots/veridyra-3.png)](../assets/screenshots/veridyra-3.png)

*3 · This is the expected plan. For observed outcomes, open the [recorded cycle](results.md#stock-cycle).*

Use **Operational attention** to find the issue, **Prepare reasoning** to inspect eligibility and **Truth cycles** to follow the observations. Use **Native reasoning history** for the retained request. **Saved analyses** provides a separate route to earlier analytical work.

## Administration Hub

[![Administration directory with links to Enterprise, discipline, provider, ingestion, graph and runtime controls.](../assets/screenshots/veridyra-4.png)](../assets/screenshots/veridyra-4.png)

*4 · Choose the owner of the change. The directory provides navigation. Each destination checks authority on the server.*

Use **Enterprise Control** for the local composition, **Discipline Registry** for shared meanings and **Provider Registry** for source contracts. Use **Knowledge Graph** for relation definitions and scoped exploration.

## Enterprise Control

[![Enterprise overview showing membership, Identity access authority, active profile revision and active policy count.](../assets/screenshots/veridyra-5.png)](../assets/screenshots/veridyra-5.png)

*5 · Distinguish an active member from a granted permission. Compare the active profile and policy before interpreting the stock history.*

Use **Members** to check participation and **Access** to inspect scoped assignments. Under **Enterprise Profile**, compare the current revision with earlier ones. Open **Canonical Truth** to inspect the resolved operational record.

## Profile configuration

[![Profile wizard showing one published Industry Pack revision and an inherited required discipline.](../assets/screenshots/veridyra-6.png)](../assets/screenshots/veridyra-6.png)

*6 · The selection is a draft. The active profile remains in force during editing.*

Choose published releases, resolve dependencies, review provider sources and governance options, then preview changes. Compare the proposed release references with the [reviewed baseline](profiles.md#change-a-profile).

## Provider Intake

[![Intake dashboard separating delivery receipts, accepted envelopes, semantic work and the materialization queue.](../assets/screenshots/veridyra-7.png)](../assets/screenshots/veridyra-7.png)

*7 · Start at the delivery attempt. Follow an accepted receipt to the envelope, then check the processing result. These counters are independent of the [submission study](results.md#intake).*

In **Providers**, inspect the connection, source contract, published transformations and mappings. For a mass import, check submission outcomes before examining downstream materialization. Intake completion alone cannot confirm that an Operational Rule has run.

## Runtime Management

[![Supervisor status and component rows with saved configuration, loaded revision and process controls.](../assets/screenshots/veridyra-8.png)](../assets/screenshots/veridyra-8.png)

*8 · Compare the saved revision with the one loaded by each owned worker. The graph and evidence processes have separate entries.*

Check startup selection, configuration storage and availability. Read the component journal for starts, stops and blocks. After recovery, check [durable delivery progress](events.md) independently. A process restart cannot settle an uncertain write.

## Access checks

**Identity & Access** evaluates permissions for the selected Enterprise.

[![Identity and Access permission checks showing both allowed and denied operations in the selected Enterprise.](../assets/screenshots/veridyra-9.png)](../assets/screenshots/veridyra-9.png)

*9 · The screen allows governed data read and denies Inventory read in this context. A menu entry cannot override that decision.*

Use the directory for memberships and service identities. Inspect effective rights for the active resource. For technical work, compare the [reviewed mandate](governance.md#machine-authority) with the exact operation and validity period.

## From proposals to audit

- **Proposals** brings the recommendation, evidence and review choices together. Check the subject and cited version before selecting, deferring or declining.
- **Action Workbench** is the actor’s workspace for a command draft. Inspect the command definition, revise inputs and compare the predicted effect. A personal review and a recorded command approval answer different questions.
- **Workflows** distinguishes saved analyses, native reasoning history and linked Runtime execution. Use the matching history for the question you are investigating.
- **Audit & Governance** provides an entry point for review. [Trace the original request](audit.md) through its source, permission evidence and result.

## System boundaries

Studio uses React and Next.js with TypeScript and Node.js. VERIDYRA owns Enterprise context, source interpretation, policy decisions and operational records. PostgreSQL preserves reference records and Neo4j provides graph projections.

[Generic Semantic Factory](https://github.com/mmarano2k14/generic-semantic-factory-public) studies provider capabilities and semantics. A reviewer can examine proposed knowledge before a versioned handoff. Local publication remains a separate decision.

[Deterministic AI Runtime](https://github.com/mmarano2k14/deterministic-ai-runtime-public) handles durable workflow orchestration, recovery and observation. A linked execution history can inform an investigation. The local Runtime Management screen shows VERIDYRA components. External execution history conveys no authority over Enterprise records.

[Which results are recorded?](results.md) · [Who can act on them?](governance.md)
