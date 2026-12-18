[VERIDYRA](../README.md) / [Guide index](index.md) / [Glossary](glossary.md)

# What supports the recommendation?

At 12 units the stock finding is open again. A reviewer wants to know whether to investigate. The rule has already evaluated the quantity when the model receives the question.

## Freeze the question

[![A frozen frame ties the 12-unit fact, low-stock policy decision and reopened finding to separate citation targets.](../assets/figures/12.png)](../assets/figures/12.png)

For the [retained request](results.md#one-advisory-on-the-reopened-finding), VERIDYRA binds the Enterprise, item, evidence cutoff, published fact and policy decision to the finding assessment and its predecessor. It records a fingerprint of that frame. A verified graph snapshot can contribute projected context. This frame contains three nodes and no relationships.

The support catalogue identifies exactly which facts, decisions, transitions and verified projections the response can cite. The request carries a bounded selection with references into that catalogue. Replay uses the stored request and evidence. A later count can change the current finding without changing the meaning of that earlier review.

## What the model receives

| Step | Responsibility |
|---|---|
| Prepare | Deterministic checks establish scope, source versions, currentness, eligible evidence and a permitted model configuration. An ambiguous or unsupported selection stops preparation. |
| Ask | The selected model receives the prepared material and allowed response structure. The reviewed local request allows one call with limits of 8,192 input and 2,048 output tokens. |
| Validate | Check cited references and the connected typed assertion. The cited fact must support the triggered rule and the rule must account for the open finding. |
| Retain | Preserve the request, model descriptor, response fingerprint, supported result and finalization. A missing link cannot qualify as a supported finding review. |

The recorded request uses **Qwen 2.5 7B via Ollama**, with 1,300 input and 245 output tokens. The model catalogue also supports configurable OpenAI-compatible services. The measurement covers the named local model only.

> [!IMPORTANT]
> A valid reference shows where the evidence came from. It cannot certify every sentence in free text. For example, the stock fact supports a low count. It cannot explain a supplier delay without additional evidence.

## From advice to a human choice

[![The recorded advisory ends at manual review with no operation. The illustrative human path needs a separate command check.](../assets/figures/13.png)](../assets/figures/13.png)

1. **Advice.** The typed finding review recommends manual review. Its operation is **NONE**.
2. **Review.** In [Intelligence Lab](studio.md#intelligence-lab), recover the original request. In the personal proposal path a Practitioner can select an option, defer or decline, with evidence and a reason tied to the displayed proposal. An old review cannot silently attach to changed evidence.
3. **Proposal.** Where an eligible published command exists, examine the proposed inputs and effect in Action Workbench. Check the exact revision before deciding.
4. **Authority.** A command decision requires its own permission. Any claimed Operational Effect needs independent evidence from the target. The stock request stops at the advisory.

## Agents and assisted authoring

An agent operates within the selected task, inputs and execution limits. Its output carries no additional rights. In assisted authoring, a reviewer can examine a proposed **provider mapping** or **discipline extension** against the source document and the versioned semantic contract.

The authoring input policy bounds the submitted field descriptions and restricts suggestions to permitted content for the pinned contract. For example, a suggested mapping from a received quantity to a stock field may overlook the unit. Inspect the proposed fields, type compatibility and document references. Reject or revise the suggestion if the units differ. A reviewed mapping can be handed to the draft workflow. Changes to shared definitions go through candidate validation, review and publication with the appropriate rights. Review feedback can inform mapping rankings without editing a published contract.

[Who can publish a revision?](governance.md#who-can-do-what) · [How can I check the final decision?](audit.md)
