[VERIDYRA](../README.md) / [Guide index](index.md) / [Glossary](glossary.md)

# From an Industry Pack to an active rule

An agricultural Enterprise wants to add Inventory alongside Assets. The pack describes the composition. The Enterprise decides which published releases, provider sources and rules it uses.

## What each owner controls

| Object | Owner and scope |
|---|---|
| Industry Pack | The catalogue author selects required and optional disciplines and release constraints. A published pack revision is available for selection. |
| Operational Discipline | The registry author defines semantic properties, entity identity, typed facts, relationship contracts and default rules. A publisher releases reviewed content. |
| Provider | The provider administrator versions source contracts and mappings. An Enterprise selects eligible connections and sources. |
| Enterprise profile | A manager composes compatible releases. A publisher approves the exact candidate for that Enterprise. |
| Operational Rule | The policy manager configures permitted parameters. Policy publication has a separate right and revision history. |

[Discipline Registry](studio.md#discipline-registry) shows a stock-level contract with a required identifier, a quantity property and a stock-item identity reference. The identifier tells the mapping which item the quantity describes.

## Change a profile

[![Exact published releases form a candidate. Publication rechecks its digest and baseline before the active revision changes.](../assets/figures/06.png)](../assets/figures/06.png)

1. **Select.** In [Configure profile](studio.md#profile-configuration), choose one published revision per Industry. A shared discipline appears once. Its contributing packs retain their references. Required disciplines stay selected.
2. **Resolve.** Check dependencies, version compatibility and provider constraints. Resolve a conflict before proposing. An eligible version in the catalogue may still be incompatible with the other choices.
3. **Inspect.** Compare the active versions with the proposed set. Check source connections, mapped semantics, policy settings and exceptions. In this example, verify that the stock-level mapping supplies an item identity and a usable quantity.
4. **Propose.** The wizard draft belongs to the editing session. A manager submits a candidate with exact version references, a content digest, the baseline revision and catalogue and consumer registry positions. The active profile still serves readers.
5. **Decide.** A publisher confirms the reviewed digest. The server reloads the candidate and current head, checks dependencies and registry freshness, then repeats the checks under transactional locks. Approval and activation commit together. Dismissing a pending request records the actor and reason while leaving the active profile in place.
6. **Read back.** Compare the current revision and selected releases with the approved request. Check integration readiness and policy publication separately. A newly active profile alone says nothing about which deliveries have completed processing.

> [!NOTE]
> If another approval advances the profile first, the old baseline fails. Rebuild the proposal against the new head. To return to an earlier composition, select a previously approved revision as the source of a new proposal. Its releases must still be eligible. The same review applies.

## Which value wins?

In a **separate rule test**, the published definition supplies a default threshold of 10 units. The Enterprise sets the allowed parameter to 15. The evaluator uses that value with the pinned definition.

| Input | Decision with the Enterprise setting |
|---|---|
| 12 units, sufficient evidence | Below 15. The rule triggers. At the default of 10 it would stay clear. |
| 15 units, sufficient evidence | Equal to the threshold. The rule does not trigger. |
| 5 units, unknown evidence state | Evaluation is withheld. The finding is held. |

A numeric value alone cannot resolve an evidence problem. Evaluation and projection reload the exact definition. A changed or missing definition stops processing. The evaluation records the profile, discipline release, policy revision and content hash. Historical review uses those references even after a later publication.

[Compare the observed cycle](results.md#stock-cycle) · [Who can publish?](governance.md#who-can-do-what) · [Which source supplies the quantity?](truth.md#competing-observations)
