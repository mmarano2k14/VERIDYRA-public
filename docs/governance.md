[VERIDYRA](../README.md) / [Guide index](index.md) / [Glossary](glossary.md)

# Who can decide, approve and act?

At 12 units, the rule reopens the finding. A Practitioner can agree with the advice to investigate and still lack permission to change an asset record. Start with **which Enterprise, which object, which revision and which operation**.

## How the server establishes context

1. Generic Identity authenticates the person. The server resolves the session and tenant membership. The tenant bounds the directory. An organization can group people for administration.
2. The selected Enterprise identifies the operation under review. The server checks the Enterprise against the tenant, verifies active status and matches an active Enterprise membership to the principal.
3. The server resolves the active resource binding for that Enterprise and requests the specific capability from Identity. A missing, inactive or foreign binding stops the request. A Site can narrow an operational question when present in the data. Its name conveys no access.
4. The workspace reflects that context. Opening a saved link requires authorization again. A platform administrator who publishes a shared definition still needs appropriate Enterprise access to read the resulting facts.

[![Illustrative supplier key S-17 in two Enterprises. A grant for the farm cannot retrieve the plant record.](../assets/figures/04.png)](../assets/figures/04.png)

**Example.** Both Enterprises call their supplier S-17. Resolve each key under its own connection, source account and Enterprise. Follow the item relationship within that boundary, even when the Industry Pack and visible label coincide.

## Who can do what?

One person may hold several permissions. The server checks each operation against the selected resource. Where a technical permission appears in code formatting, it identifies an additional check or the specific operation being described.

### Access and shared definitions

| Responsibility | Server check and permitted result |
|---|---|
| Consult data | The reader needs permission to view the selected Enterprise and to read its governed records (`data/record/read`). Both checks apply to the same resource scope. |
| Configure access | Assigning or removing a scoped group membership requires permission to update the selected Enterprise and to change group membership (`identity-access/group-membership/write`). The server rechecks the group, member and scope. |
| Configure an Operational Rule | Permission to manage Enterprise policies allows a Practitioner to prepare a revision. Publishing it requires separate permission to publish policies for that Enterprise. Check the active revision after publication. |
| Publish a shared discipline | `domain-registry/domain/publish` controls registry publication. An Enterprise chooses the release in its own profile. |

### Enterprise profile

| Responsibility | Server check and permitted result |
|---|---|
| Propose a profile | Permission to manage the Enterprise profile allows a manager to submit a candidate against the active revision. The current profile stays in force. |
| Review a profile | Permission to read the Enterprise profile allows inspection of its contents. The publisher checks the exact release versions and confirms the digest of the candidate under review. |
| Approve and activate | Permission to publish the Enterprise profile allows the holder to approve the reviewed candidate. The server rechecks the baseline and digest, then records approval and activates the revision in one transaction. |

### Review, execution and audit

| Responsibility | Server check and permitted result |
|---|---|
| Review an advisory | The personal review path checks Enterprise read plus frame, run and advisory reads listed below. Select, defer or decline against the displayed evidence. |
| Approve a command | The isolated Assets ledger check requires `action-workbench/assets/approve-register-asset-identity` for the reviewed effect. An absent permission definition blocks recording. |
| Execute a scoped operation | `data/record/materialize` concerns data processing. `governed-reasoning/run/execute` concerns reasoning. Neither grants an order or equipment change. |
| Audit a proposal | Recheck `reasoning-frame/frame/read`, `governed-reasoning/run/read` and `claim-law/advisory-output/read` with Enterprise read. Match the actor and memberships for personal records. |

For example, the operational attention inbox checks data, frame, run and advisory output read rights for the same actor. A personal proposal has its own review checks.

**A visible denial.** [Identity & Access](studio.md#access-checks) allows governed data read and denies Inventory read for the selection pictured. A positive answer to one question cannot stand in for another.

### Granting and removing access

In [Enterprise Control](studio.md#enterprise-control), distinguish membership from access. Generic Identity evaluates the applicable role and policy assignments. The scoped group path reloads the target, verifies the model and resource versions and checks write authority. It reads back the exact assignment after adding or removing a member. A removal leaves operational membership intact. Another group can still confer access, so check the effective permission again.

## Machine authority

[![A service principal supplies a finite token. A worker must confirm its exact mandate before use. Expiry or revocation blocks use.](../assets/figures/05.png)](../assets/figures/05.png)

| Actor | Responsibility |
|---|---|
| Person | Reviews an operation in a session and confirms its intended scope. |
| Service principal | Identifies the technical client to Generic Identity. |
| Worker | Runs the permitted operation and presents the service credentials for a fresh check. |
| Model | Receives selected material and returns advice. It cannot issue a grant. |

**Example · materializing accepted stock evidence.** An authorized administrator checks the target service, client application, operation, Enterprise resource and authorization model. The service mandate administration path uses `identity-access/service-operation-mandate/read` and `write` on that feature. The permission to administer a mandate and the service permission to process records have different purposes.

- **Issue or renew.** Confirm a finite term or explicitly confirm a standing mandate until revoked. Renewal creates a successor against the reviewed version and revision. A changed operator, lost permission, revoked head or stale review stops confirmation. A standing mandate still requires a fresh, finite token.
- **Use.** The client checks the intended Identity endpoint and the session. It verifies the returned service principal, application, client, token, operation, tenant, resource, model and mandate version. The receipt includes check time, expiries and an audit event reference. Missing or mismatched confirmation blocks use.
- **Withdraw.** Revoke the reviewed mandate through its administration path. A denied check cannot renew it. In the graph worker admission test, withdrawal blocks the next claim. In-flight writes also depend on their own lease or transaction checks. A refusal does not undo earlier committed work.

## When the draft changes

[![A Practitioner prepares a preview. A command-specific permission governs the separate decision in the ledger.](../assets/figures/07.png)](../assets/figures/07.png)

In the isolated [Assets approval example](audit.md#command-review), a reviewer loads revision 1. Another edit creates revision 2. The server recomputes the preview and policy binding and refuses the stale decision. If access changes between preparation and confirmation, the fresh check can also deny the write. The earlier preview remains evidence of what the reviewer saw.

[Which rule takes priority?](profiles.md) · [Review recorded results](results.md#stock-cycle) · [Inspect approval and recovery](audit.md)
