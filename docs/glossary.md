[VERIDYRA](../README.md) / [Guide index](index.md)

# Operational glossary

A count of **12 units** is an observation. The decision to reopen a low-stock finding depends on a resolved fact, a rule and the previous finding state.

## People and scope

| Term | Meaning |
|---|---|
| Tenant | Technical boundary for identities and resources. |
| Enterprise | Operating context with its own membership, permissions, data and profile. |
| Site | Location relevant to an operation, when represented in the data. |
| Practitioner | Person responsible for work in a discipline. Their grants determine what they can do. |
| Resource scope | The precise target against which the server checks a permission. |
| Mandate | Reviewed authority for a service to perform a particular operation within a scope and validity period. |

## Shared definitions

| Term | Meaning |
|---|---|
| Industry | Operating setting, such as agriculture or energy. |
| Industry Pack | Versioned selection of disciplines and constraints for an Industry. |
| Operational Discipline | Reusable definitions for work such as Inventory, Assets or Quality. |
| Enterprise profile | Approved selection of releases in an Enterprise. A pinned reference identifies an exact version. |
| Operational Rule | Test applied to the facts under a policy revision. |
| Operational Effect | A change to a target, such as recording a new asset. A preview predicts it. |

## Evidence and history

| Term | Meaning |
|---|---|
| Receipt | Record of an attempt or check. Its type determines what it proves. |
| Envelope | Preserved source event with its processing context and version references. |
| Observation | What a source reported about an item at a particular time. |
| Canonical fact | Typed statement about an identified entity in a shared vocabulary. |
| Source authority | Rule governing which observations can support a resolved value. |
| Finding | Tracked issue with a history of assessments and state transitions. |
| Frame | Frozen evidence and context for a reasoning request. |
| Citation | Reference to an admissible piece of support in the frame. |
| Advisory | Recommendation for a person to consider. |
| Approval ledger | History of decisions bound to specific reviewed revisions. |

## Delivery

| Term | Meaning |
|---|---|
| Outbox | Durable events recorded in the same transaction as the change they describe. |
| Aggregate | Versioned object whose events share an ordering sequence. |
| Projection | Derived representation of a source record, such as a graph node. |
| Watermark | Recorded position up to which a sequence has been processed or checked. |
| Digest | Content fingerprint used to compare two records. |
| Lease | Time-limited ownership of a delivery attempt. |
| Idempotent handling | Repeating the same operation reuses the previous result without adding a second effect. |
| Acknowledgement | Confirmation of delivery progress under a transport contract. |

[How do these terms fit together?](events.md) · [Check the stock result](results.md#stock-cycle) · [See the screens](studio.md)
