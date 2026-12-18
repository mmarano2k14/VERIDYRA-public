[VERIDYRA](../README.md) / [Guide index](index.md) / [Glossary](glossary.md)

# From a supplier event to a defensible fact

**Illustration.** A warehouse system reports 12 individual seals for item S-17 at 09:00 UTC. The message arrives at 09:04 UTC. The event identifies the observation. The item key identifies what was counted. A second count can describe the same item under a new event identity.

## The record at each step

1. The **provider** defines a source format. Its versioned contract identifies the schema. A **connection** ties a source account to an Enterprise. The server resolves the tenant, active profile, provider version and eligible mappings from trusted configuration.
2. A **source event** carries the count and observation time. A **receipt** records the delivery outcome. An accepted **envelope** preserves the payload identity, event and receipt times, version references and mapping inputs. In [Provider Intake](studio.md#provider-intake), open the receipt before checking the downstream queue.
3. A published **transformation** maps the source identifier and quantity to a typed observation. Normalize units only where the mapping defines the conversion. For example, two boxes can support 12 individual seals only with an established six-per-box conversion. Otherwise the two quantities need clarification.
4. Identity resolution connects the observation to a canonical item. A **fact** carries the value and provenance. A source rule selects admissible observations for the resolved fact. The Enterprise policy produces a **decision** about that fact. A **finding** retains the issue and its transitions.
5. A **publication** identifies a committed version of resolved evidence with the source run and policy references. Publication, finding assessment and graph delivery each have their own records. [Trace a publication through the workers](events.md).

## Deliveries and corrections

[![One scoped event identity leads to new evidence, reuse of original evidence or an integrity conflict according to the content.](../assets/figures/08.png)](../assets/figures/08.png)

| Case | Durable result and next check |
|---|---|
| New valid event | Accepted receipt and new envelope. Inspect semantic work and materialization independently. |
| Identical repeat | Duplicate receipt points to the original ingestion and evidence. Reuse that record. |
| Same identity, different content | Integrity conflict receipt. Keep the previous evidence. Investigate the sender before submitting a distinct correction. |
| Late observation | A valid new identity can still receive an accepted receipt. Compare observed time with freshness and applicability rules. Arrival order alone cannot select the winning value. |
| Missing required version | If the server cannot resolve a required contract or mapping, validation can stop before intake. Do not assume a receipt exists. Resolve the missing reference before resubmission. |

A missing **stream** version is a different problem. A consumer must account for the missing predecessor before it advances. An old measurement and a missing event sequence number need different remedies.

**Corrections and replay.** A fresh correcting event preserves the earlier receipt. Exact reproduction checks the recorded input and version references. Reprocessing with a new mapping needs a distinct execution context. Retained provenance can outlive raw input availability. A reviewer needs permission to read the history and the required material must still be available for replay.

## Identity across a key change

The source account, provider key, entity type and normalizer revision give an external key meaning. When a provider changes the key format, a reviewed **REKEY** moves the active binding and records the alias with the review. It retains the earlier decision. A conflicting binding needs resolution before the new association can be trusted.

A likely match between two canonical entities is a candidate for review. A reviewer can reject it. Even an exact suggestion alone cannot authorize a link. Check the identity decision used at the time before aggregating relations.

## Competing observations

[![With observations of 120 and 115 units, an approved primary selects 120. A consensus rule reports a disagreement.](../assets/figures/09.png)](../assets/figures/09.png)

**Rule tests.** Two current observations disagree. An approved primary for this fact supplies 120 units. The supporting source reports 115. The primary rule preserves both contributions and selects 120. If the required primary is missing, the supporting value cannot quietly replace it. A consensus rule on those same disagreeing inputs returns conflict. A stale or insufficient result must remain visible to the next decision.

This comparison demonstrates source selection. The [Agriculture and Energy results](results.md#inventory-and-supply) are independent measurements. The [low-stock policy](profiles.md#which-value-wins) answers another question, whether a resolved quantity warrants attention.

## Supplier lineage

[![PostgreSQL retains the supplier assertion. Neo4j projects the link. A reverse trace follows its delivery and provenance to the facts.](../assets/figures/10.png)](../assets/figures/10.png)

Start in Knowledge Graph with the item and the **supplied by** relationship. Match both endpoints to the selected Enterprise. Check the projection version against its delivery record. Follow the PostgreSQL assertion to its versioned relation definition and provenance references, then inspect the supporting facts and evidence hashes.

An absent source reference, a different scope or a lagging projection breaks that verification. Use the recorded source and reconcile the projection before relying on the link. A graph view can explain an association without deciding which stock observation wins.

[How is a delayed projection handled?](events.md) · [Where do I inspect a contract?](studio.md#discipline-registry)
