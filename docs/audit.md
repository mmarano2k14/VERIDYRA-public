[VERIDYRA](../README.md) / [Guide index](index.md) / [Glossary](glossary.md)

# Reconstruct a decision without changing it

Use read access to the original Enterprise and retained request. Keep the investigation separate from any new delivery, model invocation, approval or replay that writes state.

## Why did the finding reopen?

| Question | Read-only check |
|---|---|
| Which item? | In [Command Center](studio.md#command-center), confirm the Enterprise. In [Intelligence Lab](studio.md#intelligence-lab), select the discipline, subject and rule. Open recorded history. |
| What changed? | Follow each publication to its quantity fact, observation and [intake receipt](studio.md#provider-intake). Check identity, unit, observation time and the preceding assessment. |
| Which policy applied? | Read the evaluation’s retained revision and definition fingerprint. The [recorded cycle](results.md#stock-cycle) uses low-stock revision 1, below 15 units. |
| Why reopen? | At 8 units the finding is already open and receives UPDATE. At 25 it receives RESOLVE. At 12 the condition holds again and the predecessor is resolved, so the result is REOPEN. |
| Who could approve? | Identify the object first. For a profile, check the publisher right. For a command, inspect its policy, actor, exact resource and decision-time permission evidence. A [current access check](studio.md#access-checks) cannot prove a past grant. |
| What happened? | Read the frozen frame, citations and final result under the same request. One local advisory recommends manual review with operation NONE. The record shows no order and identifies no order approver. |

If all you see is the expected plan, stop there. Find the recorded run before reporting an observed result. If the historical authorization receipt is unavailable, leave the historical entitlement unconfirmed.

## Command review

**Follow the distinction in two examples.** The stock finding supports a review recommendation. The separate, isolated Assets test uses a controlled command catalogue and actor context. It exercises the approval ledger for a proposed identity registration. It does not extend the stock run.

1. Open the proposal and compare its evidence and intended target with the selected Enterprise. A personal selection, deferral or decline records the reviewer’s response to advice.
2. In Action Workbench, inspect the published command, draft revision, inputs and predicted effect. For the Assets example, the preview describes creation of an entity identity. Verify the proposed target before considering approval.
3. Match the preview hash and authority policy digest to the reviewed revision. The server rechecks the actor, memberships, resource and exact command permission. It recomputes the binding in the transaction. Changed scope, lost authority or an edited draft blocks recording.
4. Inspect the ledger for approval, rejection or withdrawal. Matching repeats recover the same decision. A competing opposite choice cannot replace it. If two writes race and one cannot commit, the server reports an unsuccessful attempt. Read the ledger again before deciding what to do. Withdrawal adds a record and replay cannot restore the old approval.
5. Identify the last confirmed effect. The ledger path records a decision. The Identity receipt and ledger entry have separate commit boundaries. To claim actual execution, require an independently authorized operation and read back its result at the target. The demonstrated ledger path stops before execution.

[Check the permission matrix](governance.md#who-can-do-what) · [See the asset study](results.md#asset-preparation)

## Lost acknowledgement

[![A consumer retains version N before losing its acknowledgement. On recovery it verifies the same identity and digest before confirming delivery.](../assets/figures/16.png)](../assets/figures/16.png)

**Illustrative recovery.** The consumer persists a result but loses contact before confirming delivery. The next authorized owner looks up the same scoped event and version. Matching content allows reuse. A conflicting digest requires investigation. Keep the original receipt and compare the final delivery state with the stored result.

An acknowledgement records transport progress. An authorization permits a specific operation. A result shows what changed. When the target cannot confirm the first operation, a retry could repeat an external effect. Leave the outcome uncertain until reconciliation supplies evidence.

## Protection scenarios

“Observed” refers to a retained result. “Test” identifies a focused behavior check. “Procedure” describes how to investigate an uncertain outcome.

| Case | Evidence and response |
|---|---|
| Wrong scope | **Test.** A foreign resource fails authorization before access to the personal ledger. |
| Expired mandate | **Test.** Invalid local expiry stops the service check before credentials are sent. A stale remote receipt cannot authorize use. |
| Duplicate | **Observed.** [12 repeats](results.md#intake) reuse original ingestion evidence. |
| Conflict | **Observed.** Four changed submissions retain conflict receipts. The accepted evidence survives. |
| Superseded version | **Test.** A changed preview or baseline blocks the old decision. Read the new revision. |
| Missing evidence | **Test.** Insufficient fact support holds evaluation. A broken citation chain cannot finalize a supported claim. |
| Lagging projection | **Observed.** The reasoning copy trails the source in the [stock study](results.md#stock-cycle). Check each projection independently. |
| Repeated execution request | **Test.** An equivalent GEI trigger request stages no second outgoing request. **Procedure.** Verify a downstream effect separately before retrying it. |

[How do the consumers recover?](events.md) · [Where is process state visible?](studio.md#runtime-management)
