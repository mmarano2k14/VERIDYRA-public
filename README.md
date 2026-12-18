![VERIDYRA | Governed Operational Intelligence. One intelligence core. Multiple industries. Shared operational disciplines.](assets/banner.png)

# VERIDYRA | Governed Operational Intelligence

**VERIDYRA is a multi-tenant operational intelligence platform spanning industries and operational disciplines.** A farm and a power plant can share definitions for equipment and supplies. Each Enterprise selects its own Industry Packs, sources and rules.

**Which evidence can Maintenance, Quality and Procurement use, and who can act?** The server checks each person’s access within the selected tenant and Enterprise.

[Industries](#industries--disciplines) · [Stock cycle](#one-finding-three-counts) · [Governance](#who-can-decide-approve-and-act) · [Agentic AI](#governed-agentic-intelligence) · [Studio](docs/studio.md) · [Demo](#bring-your-own-rule)

[![Scope checked per Enterprise](https://img.shields.io/badge/Scope-Enterprise-d1f781?labelColor=19352b)](docs/governance.md)
[![AI advice with citations](https://img.shields.io/badge/AI-Cited_advice-d1f781?labelColor=19352b&logo=ollama&logoColor=white)](docs/reasoning.md)
[![TypeScript application](https://img.shields.io/badge/TypeScript-204337?logo=typescript&logoColor=white)](docs/studio.md)
[![PostgreSQL evidence](https://img.shields.io/badge/PostgreSQL-204337?logo=postgresql&logoColor=white)](docs/truth.md)
[![Neo4j projections](https://img.shields.io/badge/Neo4j-204337?logo=neo4j&logoColor=white)](docs/events.md)

**Three independent checks** · [12 duplicates linked to originals](docs/results.md#intake) · [21 decisions, 21 citations](docs/results.md#decision-history) · [30 of 30 versions matched](docs/results.md#event-comparison)

[![Command Center shows the selected Enterprise, its active profile revision and links to available workspaces.](assets/screenshots/veridyra-1.png)](assets/screenshots/veridyra-1.png)

*Command Center. Confirm the Enterprise and profile before opening a workspace. [Tour all nine screens](docs/studio.md).*

## Industries × Disciplines

**Demonstrated in controlled studies.** Read across each row to see how two Enterprises use the same discipline with their own data and profiles.

| Discipline | Agriculture | Energy |
|---|---|---|
| Inventory | 120 units | 37 units |
| Procurement | Supplier link verified | Supplier link verified |
| Assets | Pump identity prepared | Inverter identity prepared |

The [quantities and supplier links](docs/results.md#inventory-and-supply) belong to separate Enterprises. The [Assets study](docs/results.md#asset-preparation) ends at identity preparation. [Compare the two machines](#across-industries).

**Illustrative applications.** The same inspection question takes different forms across industries. These examples show how Maintenance and Quality could cooperate.

| Industry | Maintenance | Quality |
|---|---|---|
| Agriculture | Inspect a pump | Check vibration limits |
| Energy | Inspect an inverter | Check output tolerance |
| Logistics | Inspect a truck | Check tyre wear |
| Manufacturing | Inspect a press | Check part dimensions |

[Follow a pump inspection across Maintenance, Quality and Inventory](docs/industries.md#maintenance-and-quality).

## One finding, three counts

**A count goes from 8 to 25 to 12 units. Should the team reopen the stock investigation?**

Yes, for this item. The last count meets the low-stock rule again. VERIDYRA shows the observation that changed the decision, the policy in force and the authority required for the next step.

[![At 8 units UPDATE keeps an existing finding open. At 25 RESOLVE closes it. At 12 REOPEN brings it back for review.](assets/figures/11.png)](assets/figures/11.png)

The first observation updates a finding that is already open. A recovery closes it. The next fall reopens the same issue, preserving its history. In a separate step, a local model recommends manual review of the 12-unit observation. **No replenishment order follows.**

[Follow the rule and the three publications](docs/results.md#stock-cycle) · [Reconstruct the decision](docs/audit.md)

## Who can decide, approve and act?

| Decision | Who has authority? |
|---|---|
| Which releases should we use? | A profile manager proposes exact versions. A holder of profile publication rights can approve and activate the reviewed revision. |
| Does the count warrant attention? | The published rule evaluates the resolved fact. A Practitioner reviews the evidence and advice. |
| May we approve a proposed change? | The server checks the specific command permission and reviewed revision. |
| Did anything happen? | Look for a durable result on the target. An approval records a choice. |

> [!IMPORTANT]
> A reviewer opens a preview, then the draft changes. Even with the right permission, the reviewer cannot approve the old preview. Reopen the current revision and compare its effect.

[Who can do what?](docs/governance.md) · [Manage releases and rules](docs/profiles.md) · [Inspect AI advice](docs/reasoning.md) · [Check refusals](docs/audit.md#protection-scenarios)

## Across industries

*One intelligence core. Multiple industries. Shared operational disciplines.*

In controlled Inventory studies, an agricultural Enterprise resolves **120 units** and an energy Enterprise resolves **37 units**. Each can trace its item to a supplier. The same Assets contract also supports preparing identities for two very different machines.

[![An irrigation pump and a solar inverter use separate Enterprise profiles and one Assets contract.](assets/figures/02.png)](assets/figures/02.png)

**An illustrative handoff.** A pump starts vibrating. Maintenance records the inspection, Quality checks the acceptance criteria and Inventory checks the supplier and spare seals before anyone requests a replacement.

[Explore the four field stories](docs/industries.md) · [Inspect the measurements](docs/results.md#inventory-and-supply)

## Governed Agentic Intelligence

**The rule explains why the finding reopened. What should the team do next?** A model can recommend a review. A Practitioner can check that advice against the same evidence the model received.

[![A canonical fact, rule decision and finding join verified graph context in a frozen frame. The system checks the model’s citations before human review. Authority to act is separate.](assets/figures/17.png)](assets/figures/17.png)

*Figure 17 · How evidence becomes advice. The arrows follow the evidence through a review. The stock example ends at a recommendation for manual review.*

### Establish the facts

- **Semantic canonicalization** maps each provider’s fields to a shared identity, type and unit. [Source authority](docs/truth.md#competing-observations) determines which observations support the value.
- **Deterministic operational intelligence** applies the published rule to the resolved quantity and checks the prior finding state. At 12 units, the previous resolution explains why the decision is REOPEN.
- **Knowledge Graph** connects items to suppliers through [traceable assertions](docs/truth.md#supplier-lineage). The supplier link belongs to the Inventory and Procurement study. The stock advisory uses no graph relationships.
- **Event-driven architecture** lets [separate workers](docs/events.md) process durable publications and graph events. Each path has its own version and recovery checks.

### Choose and check the reasoning

- **Specialized agents** have defined tasks. In a readiness preview, a deterministic agent checks graph evidence and reports gaps without calling a model. For a separate advisory request, the server uses the Enterprise profile and the reason for the request to select a task from a versioned catalogue.
- **Hybrid AI inference** pairs deterministic checks with bounded model use. The [recorded stock review](docs/results.md#one-advisory-on-the-reopened-finding) uses Qwen 2.5 7B locally through Ollama. OpenAI-compatible services are separate configuration options.
- **Evidence-grounded reasoning** binds each request to a [frozen frame](docs/reasoning.md#freeze-the-question). A supported finding review must connect the cited fact, triggered rule and open finding. A citation alone cannot establish why a supplier was late.

### Keep decisions accountable

- **Human oversight** lets a Practitioner inspect the supporting records. In the [proposal review path](docs/reasoning.md#from-advice-to-a-human-choice), the reviewer can choose an option, defer or decline.
- **Governed operational decisions** require [authority for the specific change](docs/audit.md#command-review). The server rechecks the reviewed revision and effect before recording a command decision. To establish that the target changed, inspect the resulting record.

## From a count to a decision

1. [Provider Intake](docs/truth.md) records the delivery. A versioned mapping connects it to the right item, quantity and unit.
2. [Source authority](docs/truth.md#competing-observations) determines which observations can support a fact. An Operational Rule evaluates the fact.
3. [Event-driven workers](docs/events.md) project evidence and graph changes independently. A reader can compare each projection with its source before relying on it.
4. [Intelligence Lab](docs/reasoning.md) preserves the reasoning context. A Practitioner can inspect the citations in Studio, review a proposal and look for a recorded decision.

<details>
<summary>Choose a route by responsibility</summary>

- **Operations director** · [Stock decision](docs/results.md#stock-cycle) → [Industry examples](docs/industries.md)
- **Practitioner** · [Inspect a source](docs/studio.md#provider-intake) → [Trace a fact](docs/truth.md)
- **Access administrator** · [Check the mandate](docs/governance.md#machine-authority) → [Review activation](docs/profiles.md)
- **Architect** · [Trace a version](docs/events.md) → [Verify recovery](docs/audit.md)
- **Auditor** · [Read the history](docs/audit.md) → [Check the evidence boundaries](docs/results.md)

</details>

[All guides](docs/index.md) · [Glossary](docs/glossary.md) · [Studio gallery](docs/studio.md)

## Bring your own rule

[Ask Marco Marano for a demonstration](mailto:m.marano2k14@gmail.com?subject=VERIDYRA%20demonstration). Bring one operational rule and an example where two sources disagree. Follow the evidence, change the count and see who can approve the next step.
