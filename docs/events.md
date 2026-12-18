[VERIDYRA](../README.md) / [Guide index](index.md) / [Glossary](glossary.md)

# Event-driven workers and governed delivery

A stock observation can be visible in the source while a reasoning copy still shows the previous quantity. **Which version has each consumer actually verified?** Check the durable event, the consumer’s stored result and the independent read of that result.

## VERIDYRA delivery paths

[![The publication outbox feeds evidence staging. A separate graph outbox feeds Neo4j. Each consumer has an independent progress check.](../assets/figures/14.png)](../assets/figures/14.png)

A producer records an event with the change it describes. The durable **outbox** preserves that work across interruption. A subscription defines which events a consumer processes. Here the evidence and graph consumers use separate records and progress measures.

| Responsibility | What to inspect |
|---|---|
| Publication producer | PostgreSQL commits the publication and immutable outbox entry together. The event carries the exact source version, run, policy references and content fingerprints. |
| Continuous evidence worker | Reads a bounded sequence per authorized address and inserts or recognizes a retained observation in its own transaction. |
| Independent reader | Compares the stored version and observation hash against the source. A running process alone cannot establish that comparison. |
| Graph producer and consumer | A node or assertion has a versioned event and a separate delivery record. A worker claims the delivery under a time-limited lease and applies the projection to Neo4j. |
| Reconciliation | Compares the expected projection and delivery evidence with the scoped graph head. A discrepancy blocks confirmation. |
| Process supervisor | Loads saved configuration, starts and stops owned processes and reports lifecycle events. It cannot acknowledge a delivery just because the process is healthy. |

### Follow a single publication

A stream address includes **tenant, Enterprise, representative entity, discipline, semantic definition and fact**. Order belongs to that address. A supplier relationship can have a different sequence from the quantity fact, and a finding can have another.

Suppose the last verified quantity publication is version 24. These version numbers illustrate recovery and are independent of the stock counts.

- **25 arrives.** Check the source head against its outbox in one read snapshot. Serialize the target write for this address. Retain the publication, predecessor and observation digest. Verify version 25 through an independent reader.
- **25 arrives again.** With the same publication and matching content, return the retained result. A different value under that identity is a conflict. Two different publications can legitimately contain the same quantity.
- **27 arrives before 26.** Stop at the gap. Find the missing event or verify the baseline before advancing. A source head with no matching outbox record also blocks progress.
- **The write outcome is uncertain.** Stop and retain ownership safeguards. Inspect durable state before any authorized restart. On resumption, compare the highest contiguous stored version with the source. A confirmed write can be recognized without adding another observation.

The consumer’s retained sequence supplies its recovery position. It does not establish that the graph is current or that the model may run.

### Graph delivery has its own clock

The graph worker checks its authorized deployment and claims eligible work. PostgreSQL keeps the immutable event separate from the mutable delivery state. A worker whose lease expires while waiting for a lock cannot mark the delivery complete or schedule its retry under that expired claim.

If Neo4j accepts the projection before acknowledgement fails, inspect the event key, projected version, hash and delivery state. Recovery must respect current ownership. Reconcile the existing result before repeating an effect. The [replacement graph study](results.md#graph-recovery) demonstrates scoped reconstruction from retained evidence.

## Generic Event Infrastructure

[![GEI compares a publication sequence and reconciles a finding projection in separate read-only checks. Redis Streams is a distinct transport example.](../assets/figures/15.png)](../assets/figures/15.png)

Generic Event Infrastructure (GEI) supplies typed event contracts and delivery mechanisms. Application policy authorizes the route and the permitted effect. A consumer checks an independently authorized scope against the envelope.

- **Address.** Tenant, Enterprise and domain bound the event. Aggregate type and identifier name the object whose version establishes order.
- **Identity.** The event ID identifies the occurrence. The correlation ID connects it to related work. A timestamp alone cannot establish sequence.
- **Content.** Validate the event type and payload. For the evidence comparison, a publication supplies the event identity and the historical run supplies correlation. A canonical digest tests whether the reconstructed observation matches.

### Read-only comparison

1. **Evidence parity.** The comparison reconstructs envelopes from approved publications and compares projected observations with retained evidence. [30 of 30 versions match](results.md#event-comparison) at one address.
2. **Graph reconciliation.** Starting from the selected fact and historical run, identify one low-stock finding. Check the continuity, uniqueness and projected delivery state of its event window. Reconstruct the expected node, verify the Neo4j database and scoped key, then compare version, hashes and properties. Read PostgreSQL again to detect a moving source.

A missing or ambiguous finding, a moving source or a mismatched node prevents confirmation. The second check covers the current node and delivery window. It neither reconstructs every historical graph state nor provides an atomic snapshot across databases. Both checks leave delivery ownership and the underlying records untouched.

## Generic delivery mechanisms

**Idempotent trigger.** The GEI PostgreSQL trigger checks input and output authority even on replay. An eligible event stages a receipt and one outgoing request in the caller’s transaction. The key combines scope, source, action, aggregate type, identity and version. An equivalent request reuses the original result. Changed content for the same key conflicts. A skipped event creates no trigger receipt. The isolated test ends with an outbox request. No model receives an advisory request in that test.

**Redis Streams.** In GEI’s transport tests, separate consumer groups can consume the same retained stream. Consumers in a group share work. The current owner explicitly acknowledges a delivery after durable processing. A second acknowledgement has no additional effect. Other groups retain their own progress.

**Pending recovery.** The Redis adapter requires consume and recovery rights for the route. It examines bounded pages of pending entries, reassigns eligible idle deliveries and validates them again. In an isolated Linux Redis test with a simulated missing acknowledgement, two contenders produce one successful claimant. Stale acknowledgements fail. A network interruption can leave ownership uncertain, so check it again.

> [!NOTE]
> The VERIDYRA integration demonstrated here consists of comparison and graph reconciliation. The isolated writer switch, trigger and Redis exercises establish GEI behavior separately. No universal transport or single-delivery guarantee follows from them.

[What survives a lost acknowledgement?](audit.md#lost-acknowledgement) · [Inspect the supervisor](studio.md#runtime-management) · [Who authorizes the worker?](governance.md#machine-authority)
