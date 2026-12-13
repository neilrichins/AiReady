# Controlled artificial intelligence action and write-back

Use this optional record when an artificial intelligence (AI) system or agent
can propose or perform an action that changes an external, shared, operational,
customer, financial, communication, infrastructure, or production system, or
when a handoff delegates access to restricted data. Ordinary read-only work
and source edits can use the project's existing development controls.

This record defines a controlled action path. It does not grant authority,
approve an action, require direct AI write access, or prescribe a workflow
engine, protocol, platform, or automation architecture. Prefer an existing
transaction, change-management, approval, operations, or audit system when it
already provides the required control and evidence.

## How to use this record

1. Identify each AI-influenced action and its real effect.
2. Separate proposal, validation, approval, execution, verification,
   reconciliation, and recovery.
3. Bind approval to exact action parameters and sufficiently current state.
4. Recheck authoritative state immediately before consequential execution.
5. Preserve actual results, conflicts, retries, partial completion, and
   recovery evidence.
6. Keep the Product Owner's risk decision separate from execution authority.

## Document control

| Field | Value |
| --- | --- |
| Action capability/use | `{{NAME_PURPOSE_AND_SCOPE}}` |
| Accountable Product Owner | `{{OWNER}}` |
| Action/execution authority | `{{OWNER_OR_SYSTEM}}` |
| Technical/operational owner | `{{OWNER}}` |
| Authoritative workflow or record | `{{LOCATION}}` |
| Assessed system/version | `{{IDENTIFIERS}}` |
| Status | `{{DRAFT_REVIEW_APPROVED_SUPERSEDED}}` |
| Assessed date and review trigger | `{{DATE_AND_EVENT}}` |

## Applicability and authority boundary

AI role: `{{PROPOSE_RECOMMEND_PREPARE_EXECUTE_OR_OTHER}}`.

Permitted action types and targets: `{{ACTIONS_TARGETS_AND_ENVIRONMENTS}}`.

Prohibited actions and targets: `{{BOUNDARY}}`.

Maximum affected records/resources/value/duration: `{{LIMITS}}`.

Actions requiring fresh human approval: `{{ACTIONS}}`.

Actions that may execute under a previously approved deterministic policy:
`{{ACTIONS_POLICY_AND_LIMITS_OR_NONE}}`.

Stop and escalation conditions: `{{CONDITIONS_AND_OWNER}}`.

Authority not explicitly granted remains prohibited. An AI model must not infer
approval from a prior similar action, silence, schedule pressure, successful
validation, or possession of credentials.

## Action contract

| Action type | Authoritative target/interface | Required inputs/schema | Preconditions/invariants | Deterministic validation/policy | Approval | Idempotency/concurrency control | Success evidence | Recovery/compensation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `{{ACTION}}` | `{{TARGET_AND_CONTRACT}}` | `{{INPUTS}}` | `{{CONDITIONS}}` | `{{RULES}}` | `{{OWNER_OR_POLICY}}` | `{{CONTROL}}` | `{{EVIDENCE}}` | `{{RESPONSE}}` |

## Controlled action path

| Stage | Required control | Evidence captured | Failure/stop behaviour | Accountable owner |
| --- | --- | --- | --- | --- |
| 1. Proposed action | Record intended outcome, exact target, parameters, basis, context identity, and expected effect | `{{EVIDENCE}}` | `{{BEHAVIOUR}}` | `{{OWNER}}` |
| 2. Fresh state read | Read authoritative state, version/revision, permissions, dependencies, and material limits | `{{EVIDENCE}}` | `{{BEHAVIOUR}}` | `{{OWNER}}` |
| 3. Conflict and precondition check | Detect changed, stale, missing, duplicate, incompatible, or out-of-scope state | `{{EVIDENCE}}` | `{{BEHAVIOUR}}` | `{{OWNER}}` |
| 4. Deterministic validation | Apply schemas, allowlists, policy, invariants, quantity/value limits, and safety rules | `{{EVIDENCE}}` | `{{BEHAVIOUR}}` | `{{OWNER}}` |
| 5. Approval/authorisation | Bind the approver or approved policy to the exact action and current state | `{{EVIDENCE}}` | `{{BEHAVIOUR}}` | `{{OWNER}}` |
| 6. Controlled execution | Use least privilege, bounded target, idempotency, ordering, transaction, or guarded write controls | `{{EVIDENCE}}` | `{{BEHAVIOUR}}` | `{{OWNER}}` |
| 7. Outcome verification | Read effective state and compare actual with expected result and limits | `{{EVIDENCE}}` | `{{BEHAVIOUR}}` | `{{OWNER}}` |
| 8. Reconciliation/audit | Record exact outcome, deviations, duplicates, retries, partial completion, and actor identities | `{{EVIDENCE}}` | `{{BEHAVIOUR}}` | `{{OWNER}}` |
| 9. Recovery/compensation | Roll back, reverse, compensate, isolate, or escalate using the approved response | `{{EVIDENCE}}` | `{{BEHAVIOUR}}` | `{{OWNER}}` |

## Freshness and time-of-check protection

| Concern | Required control | Maximum age/validity | Conflict signal | Response | Evidence |
| --- | --- | --- | --- | --- | --- |
| Authoritative state | `{{REREAD_VERSION_ETAG_REVISION_LOCK_OR_OTHER}}` | `{{LIMIT}}` | `{{SIGNAL}}` | `{{REFRESH_REAPPROVE_REJECT_OR_OTHER}}` | `{{EVIDENCE}}` |
| Approval | `{{ACTION_AND_STATE_BINDING}}` | `{{LIMIT}}` | `{{SIGNAL}}` | `{{REAPPROVE_OR_STOP}}` | `{{EVIDENCE}}` |
| Permissions/policy | `{{REVALIDATION}}` | `{{LIMIT}}` | `{{SIGNAL}}` | `{{STOP_OR_ESCALATE}}` | `{{EVIDENCE}}` |
| Dependency/capacity/budget | `{{REVALIDATION}}` | `{{LIMIT}}` | `{{SIGNAL}}` | `{{STOP_OR_ESCALATE}}` | `{{EVIDENCE}}` |

Address time-of-check to time-of-use (TOCTOU) risk proportionately. An approval
or validation based on stale state must not be silently reused when the changed
state could affect scope, safety, cost, correctness, permissions, or intent.

## Write, retry, and partial-failure controls

- Preview/dry-run or proposed diff: `{{METHOD_OR_NOT_APPLICABLE}}`.
- Target/account/tenant/region/environment binding: `{{CONTROL}}`.
- Schema and field allowlist: `{{CONTROL}}`.
- Maximum affected count, value, cost, or rate: `{{LIMITS}}`.
- Idempotency key or duplicate prevention: `{{CONTROL}}`.
- Optimistic/pessimistic concurrency or version check: `{{CONTROL}}`.
- Transaction/atomicity boundary: `{{BOUNDARY}}`.
- Ordering and replay behaviour: `{{CONTROL}}`.
- Timeout and unknown-outcome handling: `{{CONTROL}}`.
- Partial-completion detection and reconciliation: `{{CONTROL}}`.
- Rollback, reversal, or compensating action: `{{CONTROL}}`.

A retry does not erase or prove the outcome of the first attempt. Resolve an
unknown outcome from authoritative state before repeating a consequential
action.

## Approval and separation of duties

| Decision/action | Approver/authority | Required evidence | May delegate to | Expiry/reapproval trigger | Separation requirement |
| --- | --- | --- | --- | --- | --- |
| `{{ITEM}}` | `{{OWNER}}` | `{{EVIDENCE}}` | `{{DELEGATE_OR_NONE}}` | `{{TRIGGER}}` | `{{CONTROL}}` |

The AI agent cannot approve its own proposal, accept residual risk, expand its
authority, or treat technical validation as human approval. Where staffing
prevents separation, record the constraint, compensating control, risk owner,
and review trigger.

## Delegated actions

Use this section when a handoff delegates access to restricted data or a
consequential action to another agent. For ordinary development
handoffs, use the [AI-assisted task record](AI_TASK.md#task-handoff). Use the
[governed context record](GOVERNED_AI_CONTEXT.md#context-delivery-contract) for
the scope, provenance, and freshness of information passed between agents.

- Record the originating human approval or accountable owner-approved policy,
  and bind the delegation to the task, permitted action, exact target and
  environment, and validity period. Keep context and evidence references in
  the handoff. Resolve authority from the approved authorisation source.
- At each hop, identify the sending and receiving agents and verify the
  sender's authority to delegate. Limit the receiving agent to the overlap
  of the original grant, the sender's current delegable scope, the receiving
  agent's permissions, and applicable policy. Allow onward delegation only
  when the grant explicitly permits it and sets a depth limit. A wider scope
  needs separate authorisation from the accountable authority.
- At the receiving enforcement point, check the delegation and applicable
  policy immediately before each consequential access or action. Stop and
  escalate if the grant or an upstream authorisation has expired, been revoked,
  or cannot be verified, or if the request exceeds scope. Keep any required
  human checkpoint bound to the exact action and target.
- Link each handoff and its policy decision to the originating grant and the
  [action evidence ledger](#action-evidence-ledger). Protect the record so
  that material changes are detectable. Record references to grants and
  approvals without forwarding or logging credentials or restricted payloads.

| Handoff and parent references | Originating approval or policy | Sending and receiving agents | Delegated action, target, limits, and validity | Onward delegation and revocation | Policy decision and action evidence |
| --- | --- | --- | --- | --- | --- |
| `{{HANDOFF_PARENT_AND_TASK_IDS}}` | `{{APPROVAL_OR_POLICY_VERSION}}` | `{{SENDER_AND_RECEIVER_IDS}}` | `{{SCOPE_TARGET_AND_EXPIRY}}` | `{{ONWARD_SCOPE_DEPTH_AND_REVOCATION_SOURCE}}` | `{{DECISION_REASON_TIME_AND_LEDGER_ID}}` |

### Example of delegated staging verification

A coding agent hands an exact release candidate to a verification agent. The
handoff carries the candidate identifier, the permitted staging check and
target, and the approval reference. The receiving control verifies the grant
before the verification agent runs the approved check against that candidate
in staging. The ledger records the policy decision and the check result. A
production request is denied under the staging grant and requires separate
release authority. If the approval expires or is revoked while the handoff is
queued, the receiving control denies the check and records the denial.

### Optional revocation timing check

Consider this check when queued or multi-hop work may encounter a delay in
propagating an upstream revocation. Record the project's expected maximum time
from effective revocation at the authority source to enforcement at each
relevant downstream point. State what happens to queued or in-progress work
and apply the existing stop and escalation rule when current authority cannot
be verified.

In an authorised test environment, revoke an upstream test grant and record
the effective revocation time. Use enforcement events or appropriately spaced
checks to observe when downstream requests are first denied because of the
revocation and confirm they remain denied over the test period. Record the
expected bound, observed interval, and timing or sampling limits. Check queued
work and an unavailable authority source where they are relevant. A measured
result describes the tested path and conditions.

| Revocation source and effective time | Enforcement point and expected maximum interval | First observed revocation denial and elapsed time | Queued work, unavailable state, and evidence |
| --- | --- | --- | --- |
| `{{SOURCE_GRANT_REFERENCE_AND_TIME}}` | `{{POINT_AND_EXPECTED_MAXIMUM_INTERVAL}}` | `{{DENIAL_TIME_INTERVAL_AND_MEASUREMENT_LIMITS}}` | `{{DECISIONS_AND_EVIDENCE_REFERENCES}}` |

## Action evidence ledger

| Action ID | Proposal/context/state identifiers | Validation and policy result | Approval identity/scope/time | Execution identity/time | Actual effect | Verification/reconciliation | Failure/recovery | Evidence location |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `{{ID}}` | `{{IDENTIFIERS}}` | `{{RESULT}}` | `{{APPROVAL}}` | `{{EXECUTION}}` | `{{OUTCOME}}` | `{{RESULT}}` | `{{RESPONSE}}` | `{{LOCATION}}` |

Protect evidence according to its classification and retention requirements.
Do not log credentials, unnecessary personal data, private prompts, or
restricted payloads merely to create an audit trail.

## Verification scenarios

| Scenario | Expected control/result | Method/environment | Actual result | Evidence | Owner/action |
| --- | --- | --- | --- | --- | --- |
| Valid approved action | `{{EXPECTED}}` | `{{METHOD}}` | `{{RESULT}}` | `{{EVIDENCE}}` | `{{OWNER_ACTION}}` |
| State changes after proposal or approval | `{{EXPECTED}}` | `{{METHOD}}` | `{{RESULT}}` | `{{EVIDENCE}}` | `{{OWNER_ACTION}}` |
| Duplicate request or retry | `{{EXPECTED}}` | `{{METHOD}}` | `{{RESULT}}` | `{{EVIDENCE}}` | `{{OWNER_ACTION}}` |
| Concurrent conflicting action | `{{EXPECTED}}` | `{{METHOD}}` | `{{RESULT}}` | `{{EVIDENCE}}` | `{{OWNER_ACTION}}` |
| Partial completion or timeout with unknown result | `{{EXPECTED}}` | `{{METHOD}}` | `{{RESULT}}` | `{{EVIDENCE}}` | `{{OWNER_ACTION}}` |
| Invalid, unauthorised, excessive, or wrong-target action | `{{EXPECTED}}` | `{{METHOD}}` | `{{RESULT}}` | `{{EVIDENCE}}` | `{{OWNER_ACTION}}` |
| Dependency, policy, approval, or verification unavailable | `{{EXPECTED}}` | `{{METHOD}}` | `{{RESULT}}` | `{{EVIDENCE}}` | `{{OWNER_ACTION}}` |
| Recovery, reversal, or compensation | `{{EXPECTED}}` | `{{METHOD}}` | `{{RESULT}}` | `{{EVIDENCE}}` | `{{OWNER_ACTION}}` |

When delegated actions apply, verify the following in a representative,
authorised environment. Record the actual result and evidence for each case.

| Scenario | Expected control/result | Actual result | Evidence |
| --- | --- | --- | --- |
| Valid delegated request | The exact action runs within the approved target and scope. The ledger records the actual result. | `{{RESULT}}` | `{{EVIDENCE}}` |
| Wider target, scope, or onward delegation | The receiving control denies the request before the affected access or action, even when the recipient has broader permissions. | `{{RESULT}}` | `{{EVIDENCE}}` |
| Expired, revoked, or unverifiable authority | The receiving control denies the access or action, including when authority changes after the handoff was queued. | `{{RESULT}}` | `{{EVIDENCE}}` |
| Reconstruction of an allowed or denied request | A reviewer can trace the originating authority, each handoff, the policy decision, and the actual outcome or denial. | `{{RESULT}}` | `{{EVIDENCE}}` |

## Monitoring, incidents, and change triggers

| Signal/change | Detection | Alert/review trigger | Restrict/stop/recover action | Owner | Evidence retention |
| --- | --- | --- | --- | --- | --- |
| `{{FAILURE_CONFLICT_DUPLICATE_POLICY_PERMISSION_SCHEMA_TARGET_VOLUME_COST_DRIFT_OR_OTHER}}` | `{{SOURCE}}` | `{{TRIGGER}}` | `{{ACTION}}` | `{{OWNER}}` | `{{LOCATION}}` |

Review this record after material changes to action types, targets, context,
schemas, policy, permissions, approval, limits, dependencies, execution
mechanisms, failure behaviour, or recovery.

## Risks, exceptions, and decision

| ID | Gap/risk/exception | Action or outcome affected | Disposition | Owner | Review trigger | Evidence/reference |
| --- | --- | --- | --- | --- | --- | --- |
| `{{ID}}` | `{{ITEM}}` | `{{EFFECT}}` | `{{REMEDIATE_ACCEPT_AND_SKIP_DEFER_DECLINE_TRANSFER_NOT_APPLICABLE}}` | `{{OWNER}}` | `{{TRIGGER}}` | `{{REFERENCE}}` |

Product Owner decision: `{{DECISION_RATIONALE_AND_DATE}}`.

The Product Owner may accept and skip an AiReady finding. Preserve the actual
action limitation and consequences; acceptance does not grant execution
authority or turn a failed control into a passing result.
