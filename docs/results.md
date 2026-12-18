[VERIDYRA](../README.md) / [Guide index](index.md) / [Glossary](glossary.md)

# What the records show

Each section describes a separate controlled check. Select the result that answers your question. Screens show the controls used to inspect evidence. Their counters belong to the session pictured.

## Stock cycle

**Question.** Does a new low count reopen an existing issue? The retained synthetic Inventory run uses one item and the published low-stock policy at revision 1. Its recorded condition is **quantity below 15 units**. This value belongs to that policy alone.

| Observation | Rule evaluation | Recorded transition |
|---|---|---|
| 8 units | Low, with the finding already open | **UPDATE** keeps it open |
| 25 units | No longer low | **RESOLVE** closes it |
| 12 units | Low again after resolution | **REOPEN** returns it to open |

Each observation contributes a quantity fact. Each evaluation produces a separate publication with verified source and graph delivery. The reasoning copy initially trails those publications. It requires its own verification.

[See the cycle figure](../assets/figures/11.png) · [See the expected plan in Intelligence Lab](studio.md#intelligence-lab)

### One advisory on the reopened finding

The retained request concerns **12 units**. Its frozen frame contains **1 fact, 1 finding, 3 graph nodes and 0 graph relationships**. The finding links to its predecessor. The supplier relationship from the separate Inventory study plays no part here.

One local **Qwen 2.5 7B** request through **Ollama** produces a validated response. The finalized finding review recommends **manual review**, with operation **NONE**. The history reader verifies the original request and final record. An independent read confirms persistence without another model call. That second read checks stored rows only.

[What does a citation establish?](reasoning.md) · [How can I verify the sequence?](audit.md)

## Intake

Across the controlled provider submissions, each delivery attempt has an outcome.

| Attempts | Outcome | Durable consequence |
|---|---|---|
| 4 submissions | Accepted | New evidence and ingestion |
| 12 repetitions | Duplicate | Reuse the original evidence and ingestion |
| 4 changed payloads | Integrity conflict | Record the conflict and preserve the original |

These are delivery counts. [Provider Intake](studio.md#provider-intake) shows separate counters for receipts, envelopes and downstream processing.

## Inventory and supply

Two controlled provider adapters represent stock differently. The shared Inventory contract resolves quantities within each Enterprise. Procurement supplies the supplier context.

| Enterprise | Resolved quantity | Frozen context |
|---|---|---|
| Agriculture | 120 units | 13 facts with lineage |
| Energy | 37 units | 13 facts with lineage |

An independent Neo4j read finds the supplier relationship in each context. Concurrent creation yields one logical relationship per context. Keep the quantities separate. They describe different items under different profiles.

A separate scoped Inventory advisory retains a proposal and citations to versioned findings and facts. Reopening its original request returns the same run and evidence without changing the underlying operational tables.

## Asset preparation

The Assets contract supports **two identity preparations** under separate profiles, an agricultural irrigation pump and a solar inverter in energy. The observed boundary is preparation. The study establishes neither registration nor a command to either machine.

[Compare the equipment and maintenance cases](industries.md#assets)

## Command approval

An isolated asset identity test uses a controlled catalogue and actor context. The reviewer approves the first draft, reads the same decision on replay and withdraws it. A contradictory decision and an attempt to revive the withdrawn approval fail. After a second revision, the first is stale. The current revision can be approved. The result is a decision history with no asset write.

[Inspect the decision boundary](audit.md#command-review) · [Check the actor’s scope](studio.md#access-checks)

## Decision history

A retained-data study persists **21 decisions and 21 citations** and verifies exact historical decision replay. The counts describe stored records across the study. They measure neither throughput nor the number of stock transitions.

## Event comparison

Generic Event Infrastructure (GEI) compares **30 of 30 versions** for **one approved address**, from version 1 through 30. The read window allows up to 32 entries. A separate check reconciles the finding delivery window and the current Neo4j node. The graph check reports a match without a delivery count.

[Why do the versions differ?](events.md#read-only-comparison)

## Graph recovery

In a separate controlled recovery, a restored PostgreSQL backup supplies a recorded projection for a replacement Neo4j store. An independent read confirms the original receipt, its hash, the Enterprise and **one reconstructed node**. The reader captures a frozen snapshot at the expected watermark. The source graph remains intact.

[How is progress checked?](events.md) · [Inspect Runtime Management](studio.md#runtime-management)
