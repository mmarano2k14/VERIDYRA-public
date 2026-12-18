[VERIDYRA](../README.md) / [Guide index](index.md) / [Glossary](glossary.md)

# One discipline in different industries

An Industry describes the setting. An Operational Discipline defines work that people can share across settings. A pump and an inverter need different inspections, yet both need an identity before anyone can attach an inspection to them.

[![Two illustrative Industry Packs select shared Assets and Inventory disciplines. Each Enterprise approves its own versions and sources.](../assets/figures/01.png)](../assets/figures/01.png)

The figure illustrates composition. For the actual selection and approval controls, open [Configure profile](studio.md#profile-configuration) and [follow a revision](profiles.md).

## Inventory and supply

**Controlled study.** Two providers express stock differently. Inventory supplies a common meaning for quantity. Procurement connects the stock item to the supplier. A Practitioner can ask which supplier supports this item and which observations justify the retained quantity.

| Question | Agriculture | Energy |
|---|---|---|
| Which quantity is retained? | 120 units | 37 units |
| What supports the analysis? | 13 facts with lineage | 13 facts with lineage |
| Can Procurement find the supplier? | Link verified in this Enterprise | Link verified in this Enterprise |

Each answer belongs to its own Enterprise. A new event adds evidence. An identical repeat points back to that evidence. A changed payload under the same event identity leaves a conflict receipt. [See delivery counts](results.md#intake) and [follow the supplier assertion](truth.md#supplier-lineage).

## Assets

**Controlled study.** The agriculture team prepares an irrigation pump identity. The energy team prepares a solar inverter identity. Both use the Assets contract to describe an equipment identity. Each profile determines eligible releases, source identifiers and the context in which the draft can be reviewed.

[Compare the two machines](../assets/figures/02.png). The [recorded result](results.md#asset-preparation) ends at preparation. A [separate ledger test](results.md#command-approval) checks the approval boundary. A maintenance schedule, an equipment registration and a physical intervention would each need further evidence.

## Low stock

**Controlled synthetic cycle.** A different item already has an open finding. At **8 units**, UPDATE refreshes it. At **25 units**, RESOLVE closes it. At **12 units**, REOPEN brings it back. The last observation justifies a new investigation even though the previous recovery remains valid in history.

The stock team can inspect the rule and observations. One local advisory recommends manual review of the reopened finding. [Open the result and its limits](results.md#stock-cycle).

## Maintenance and Quality

> [!NOTE]
> The following inspection is an illustrative exercise. It shows how three Practitioners could use the same equipment report.

[![A vibration report prompts Maintenance to inspect, Quality to verify criteria and Inventory to check spare seals and their supplier.](../assets/figures/03.png)](../assets/figures/03.png)

**Maintenance** receives a vibration report on the irrigation pump. Before preparing an inspection, the lead checks the Site, exact asset identity, observation time and measuring unit. The inspector records the reading and measurement conditions against that asset.

**Quality** retrieves the applicable acceptance criteria. Suppose the report lacks the operating speed required to interpret vibration. The reviewer retains *inspection incomplete* and asks for another measurement. The missing condition gives the team a concrete reason to withhold clearance.

**Inventory** checks the identity of a suitable spare seal, its resolved quantity and the supplier link. A stock figure for the wrong seal cannot justify the work. If the second inspection supports replacement, the lead can describe the intended part and impact for review.

**Decision point.** Check whether the active discipline actually declares a matching command and whether the reviewer has authority for that effect. Without both, keep the proposal for review. This exercise ends before any reservation, purchase, work order or equipment change.

[How would a reviewer inspect the effect?](audit.md#command-review) · [Where can I check the active context?](studio.md#command-center)
