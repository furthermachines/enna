---
title: Business lifecycle
description: The states of a work contract, the events that move it, the normative transition table, business blocks, how the state is derived from the records, and the mapping to A2A 1.0 task states.
order: 10
status: normative
---

# Business lifecycle

A work contract moves through a business lifecycle that is independent of any transport. A transport task can fail and be retried while the business work is unaffected; business work can be blocked while every transport is healthy. This section defines the lifecycle's states, its events and its transition table, says how the state is read from the records, and maps it to A2A 1.0.

The table is normative and is implemented as data in `@enna/protocol` (`STATES`, `EVENTS`, `TRANSITIONS`, `BLOCK_REASONS` and `transition`), with tests for every legal and illegal transition.

## 10.1 States

| State | Meaning | Terminal |
| --- | --- | --- |
| `proposed` | The contract revision exists, with its terms on offer, and has not been sent for approval. | No |
| `awaiting_approval` | The current revision waits for an approver in scope to approve or deny its authority. | No |
| `authorized` | The current revision is approved, and no effect is in progress. | No |
| `executing` | Effects are being performed. The state holds until the outcome of every effect that has started is known. | No |
| `execution_complete` | Every effect's outcome is known. | No |
| `evaluating` | An Evaluator is judging the criteria. | No |
| `awaiting_acceptance` | The evaluation is issued, and the owner's acceptance decision is awaited. | No |
| `accepted` | The owner, an acceptor or the owner's delegate accepted the outcome. | Yes |
| `rejected` | An approver in scope rejected the contract at approval, or the owner rejected the outcome at acceptance. | Yes |
| `cancelled` | The owner or the requester ended the work ([section 3.8](work-contract.md)). A2A spells it `canceled`. | Yes |
| `blocked` | A business reason stops the work, and the block records which one ([10.4](lifecycle.md)). | No |

There is no failed state. A failed action is a receipt outcome, and a failed criterion is an evaluation result; the contract still moves on to evaluation and acceptance, where people decide what the failure means.

## 10.2 Events

| Event | What happens | Evidence on record |
| --- | --- | --- |
| `request_approval` | The revision is sent to its approvers, or approval is asked for again after a block. | |
| `approve` | An approver in scope approves. | A current approval ([section 9.5](invariants.md)) |
| `reject` | At approval, an approver in scope denies; at acceptance, the owner, an acceptor or the owner's delegate rejects. | A denial, or an evaluation revision whose acceptance is `rejected` |
| `start` | The Enforcement point starts performing effects under this revision. | A receipt whose decision is `permit` |
| `complete_execution` | Every effect's outcome is known. | Receipts with known outcomes |
| `start_evaluation` | An Evaluator begins: after execution, or at once when this revision needs no new action under its own authority. | |
| `complete_evaluation` | The Evaluator issues its evaluation, with acceptance `pending`. | An evaluation result |
| `accept` | The owner, an acceptor or the owner's delegate accepts. | An evaluation revision whose acceptance is `accepted` |
| `revise` | A new revision of the contract is issued. | The new contract revision |
| `cancel` | The owner ends the work, or the requester does before its first effect. | A contract revision with a `cancellation` ([section 3.8](work-contract.md)) |
| `block` | The work stops for a business reason, which must be given. | Usually a receipt denied for that reason |
| `resume` | The cause of a block was removed without a new approval, for example by refreshing stale context. | For example, a new manifest revision |

## 10.3 Transitions

| From | Event | To |
| --- | --- | --- |
| `proposed` | `request_approval` | `awaiting_approval` |
| `proposed` | `start_evaluation` | `evaluating` |
| `proposed` | `revise` | `awaiting_approval` |
| `proposed` | `cancel` | `cancelled` |
| `awaiting_approval` | `approve` | `authorized` |
| `awaiting_approval` | `reject` | `rejected` |
| `awaiting_approval` | `start_evaluation` | `evaluating` |
| `awaiting_approval` | `revise` | `awaiting_approval` |
| `awaiting_approval` | `cancel` | `cancelled` |
| `authorized` | `start` | `executing` |
| `authorized` | `start_evaluation` | `evaluating` |
| `authorized` | `block` | `blocked` |
| `authorized` | `revise` | `awaiting_approval` |
| `authorized` | `cancel` | `cancelled` |
| `executing` | `complete_execution` | `execution_complete` |
| `executing` | `block` | `blocked` |
| `execution_complete` | `start_evaluation` | `evaluating` |
| `execution_complete` | `revise` | `awaiting_approval` |
| `execution_complete` | `cancel` | `cancelled` |
| `evaluating` | `complete_evaluation` | `awaiting_acceptance` |
| `evaluating` | `revise` | `awaiting_approval` |
| `evaluating` | `cancel` | `cancelled` |
| `awaiting_acceptance` | `accept` | `accepted` |
| `awaiting_acceptance` | `reject` | `rejected` |
| `awaiting_acceptance` | `revise` | `awaiting_approval` |
| `awaiting_acceptance` | `cancel` | `cancelled` |
| `blocked` | `request_approval` | `awaiting_approval` |
| `blocked` | `resume` | `authorized` |
| `blocked` | `complete_execution` | `execution_complete` |
| `blocked` | `revise` | `awaiting_approval` |
| `blocked` | `cancel` | `cancelled` |

Rules:

- Any state and event pair not in the table is illegal, and so is any unknown state or event: the result is `illegal_transition`, and the state does not change. A terminal state accepts no event.
- `block` needs a reason from the business codes of [10.4](lifecycle.md); without one, it is `illegal_transition`.
- `revise` is allowed from every non-terminal state except `executing`, and always leads to `awaiting_approval`. An approval bound to the earlier revision authorizes nothing under the new one ([section 9.5](invariants.md)). A record check sees a revision issued after a rejection, and one issued while an outcome was unknown ([section 9.17](invariants.md)).
- `cancel` issues the contract's last revision, the one that carries the `cancellation` ([section 3.8](work-contract.md)). The owner may cancel from any state whose row allows it. The requester may do so only before the first effect of the contract, in any revision. From `cancellation.at` on, no effect may start under any revision, and every effect that started before it must have finished by then ([section 9.17](invariants.md)).
- `start_evaluation` from `proposed`, `awaiting_approval` or `authorized` is for a revision that needs no new action under its own authority. It MUST NOT be applied unless the work to judge already exists: an earlier revision had an effect ([section 3.6](work-contract.md)), or the actions are recorded in another format and the evaluation cites those records ([section 7.9](evaluation-result.md)). A contract with no authority binding, all of whose actions are recorded elsewhere, goes from `proposed` to `evaluating`. A revision that needs a new action goes through `approve` and `start` like any other.
- `executing` cannot be revised or cancelled. While any effect may still be in flight, the work can neither change its terms nor be reported as stopped. To stop work in progress, stop starting new effects (by revoking the authority or blocking the contract), wait until every outcome is known, then apply `complete_execution` and `cancel` ([section 11.6](execution-semantics.md)). A contract blocked while it was executing reaches `execution_complete` directly once every outcome is known: it need not `resume` and `start` again, which would claim that new work begins.
- While any effect of the contract has an `unknown` outcome, an Enforcement point, or any system that manages the lifecycle, MUST NOT apply `cancel` or `revise`, from `blocked` either, and MUST NOT apply `complete_execution`.
- `reject` at approval is an approver's last word: the state is terminal. A denial that is meant to be answered, by a new revision or by the approver withdrawing it, does not apply `reject`. The contract stays in `awaiting_approval`; if it was already authorized, it is blocked with the reason `approval_denied` ([section 11.9](execution-semantics.md)).
- When several candidates are evaluated ([section 7.10](evaluation-result.md)), `reject` at acceptance applies only once every evaluation of the revision is rejected. Rejecting one while another is pending changes no state.
- An acceptance decision is final. `accepted` and `rejected` are terminal, and a later revision of the same evaluation, such as one that records business impact, keeps the decision, who made it and when ([section 7.5](evaluation-result.md)).
- `request_approval` from `blocked` asks for approval of the same revision again, for example after an approval expired or was revoked. An Enforcement point MUST NOT apply `resume` while the cause of a block still holds. When the reason is one of the approval codes (`approval_missing`, `approval_expired`, `approval_revoked`, `approval_stale`, `approval_denied`, `approver_out_of_scope`, `separation_of_duties` or `quorum_not_met`), the contract leaves `blocked` through `request_approval` and a new approval, or through `revise`; never through `resume`. This is recovery after explicit reapproval.

## 10.4 Business blocks and transport failures

A contract is blocked only for a business reason, one of these error codes:

`approval_missing`, `approval_expired`, `approval_revoked`, `approval_stale`, `approval_denied`, `approver_out_of_scope`, `separation_of_duties`, `quorum_not_met`, `authority_expired`, `authority_revoked`, `authority_insufficient`, `subdelegation_forbidden`, `attenuation_violated`, `context_stale`, `context_out_of_scope`, `tenant_mismatch`, `limit_exceeded`, `currency_mismatch`

A transport failure is never a block. A timeout, a lost connection, an HTTP 429 or a server error is retried at the transport, with the same idempotency key, and does not change the business state. An action whose outcome a failure has made unknown is not a block either: its receipt records `unknown` and the contract stays `executing` until the outcome is known ([section 11.3](execution-semantics.md)).

## 10.5 The state is derived from the records

No object has a member that holds the lifecycle state. Whoever holds the record of a contract ([section 9.1](invariants.md)) derives the state from it, so a stated status can never disagree with the evidence. It is derived from the whole record, whatever the times in it. Two things depend on when it is asked for: whether a denial has expired (line 5), and which denials and approvals are revoked (lines 5 and 7). The state is that of the contract's last revision, and it is the first line below that applies:

| # | What the record shows | State |
| --- | --- | --- |
| 1 | The revision has a `cancellation`. | `cancelled` |
| 2 | An evaluation of the revision is accepted. | `accepted` |
| 3 | An effect's outcome is unknown. | `executing` |
| 4 | The revision has evaluations. | `awaiting_acceptance` while the acceptance of one is pending; `rejected` when all of them are rejected |
| 5 | An approver in scope denied a binding of the revision, and the denial is current for that binding's last revision, whichever revision of it with that digest records the denial ([section 5.4](authority-binding.md)), unexpired and not revoked. | `rejected`, unless the holder knows that the denial is still to be answered, which is `awaiting_approval`, or `blocked` if the contract was already authorized |
| 6 | Effects have run under the revision, and every outcome is known. | `execution_complete`, unless the holder knows of more to do, which is `executing` |
| 7 | A binding of the revision, in its last revision, is approved: for at least one of its grants it holds as many approvals as the grant needs. | `authorized` |
| 8 | None of the above. | `proposed` when it is revision 1 and has no binding; `awaiting_approval` otherwise |

- An evaluation counts by its latest revision, and an effect by its action's final receipt ([section 9.13](invariants.md)).
- `blocked` and `evaluating` leave nothing in the record that a reader could derive them from. Only the party doing the work knows them, and it reports them through its transport. A reader without that report sees the state the table gives.
- On line 7, the approvals that count for a grant are current, `approved` and not revoked, by approvers in scope and in a role the grant asks for ([section 5.4](authority-binding.md)). They come from as many distinct people as its `conditions.min_approvals` states, or from one. Whether they have expired is left to the gate: an approval that expired makes the next action wait, and does not take the contract back.
- A denial on record does not say whether it was the approver's last word. Only the party that manages the contract knows, so a denial it means to answer reads as `rejected` to everyone else until the answer is on record. An approval by somebody else is not an answer: a current denial blocks every effect under the binding, whatever approvals it also holds ([section 5.4](authority-binding.md)). The answer is a later revision of the contract, a later revision of the binding with another digest, or the revocation of the denial, and a reader MUST NOT treat it as a fault in the record.
- A party that holds a contract and its evaluation, and no bindings or receipts, derives the state from those two alone ([section 7.9](evaluation-result.md)): line 1, 2 or 4 applies, or line 8.
- The state is only as complete as the record. A reader that needs the current state asks the party that manages the contract, through a transport of their choice; this specification defines no endpoint for it.

## 10.6 Mapping to A2A 1.0 task states

Status: **implemented and tested**, as data mappings in `@enna/protocol` (`A2A_STATE_TABLE`, `toA2aTaskState`, `fromA2aTaskState`, `A2A_UNMAPPED`). The task state names are A2A 1.0's, as ProtoJSON writes them (protocol version 1.0; specification release v1.0.0 of 2026-03-12 and v1.0.1 of 2026-05-28, whose task state enumeration is unchanged; v1.0.1 was still the latest release on 2026-12-22).

The mapping is not one to one. Each row says whether the match is exact or approximate, and why.

| Business state | A2A 1.0 task state | Match | Why |
| --- | --- | --- | --- |
| `proposed` | `TASK_STATE_SUBMITTED` | approximate | A2A's submitted means acknowledged; an Enna proposal has its terms on offer but is not yet sent for approval. |
| `awaiting_approval` | `TASK_STATE_INPUT_REQUIRED` | approximate | Approval is a decision by an accountable person. TASK_STATE_AUTH_REQUIRED is about credentials and never stands for approval. |
| `authorized` | `TASK_STATE_WORKING` | approximate | A2A has no approved-but-not-started state. |
| `executing` | `TASK_STATE_WORKING` | exact | Same meaning. |
| `execution_complete` | `TASK_STATE_WORKING` | approximate | Execution has finished but evaluation and acceptance remain; TASK_STATE_COMPLETED would claim the business work is done. |
| `evaluating` | `TASK_STATE_WORKING` | approximate | Evaluation is still work on the contract. |
| `awaiting_acceptance` | `TASK_STATE_INPUT_REQUIRED` | approximate | Waits for the owner's acceptance decision. |
| `accepted` | `TASK_STATE_COMPLETED` | exact | Same meaning. |
| `rejected` | `TASK_STATE_REJECTED` | approximate | A2A's rejected means the agent declined the task; Enna's means an accountable person declined, at approval or at acceptance. |
| `cancelled` | `TASK_STATE_CANCELED` | exact | Same meaning; A2A spells it canceled, Enna spells it cancelled. |
| `blocked` | `TASK_STATE_INPUT_REQUIRED` | approximate | A business block waits for a person to fix authority, context or limits. It is neither a transport failure nor TASK_STATE_AUTH_REQUIRED. |

Three A2A states stand for no business state:

| A2A 1.0 task state | Business state | Why |
| --- | --- | --- |
| `TASK_STATE_FAILED` | None | Enna has no failed business state: a failed action is a receipt outcome and a failed criterion is an evaluation result, and the contract still moves to evaluation and acceptance. |
| `TASK_STATE_AUTH_REQUIRED` | None | Transport authentication stays at the transport. A missing approval is awaiting_approval or blocked, never this state. |
| `TASK_STATE_UNSPECIFIED` | None | Not a state Enna reports. |

In the other direction, one A2A state can stand for several business states. A party that receives an A2A task state needs the Enna objects to know which one applies:

| A2A 1.0 task state | Business states it can stand for |
| --- | --- |
| `TASK_STATE_UNSPECIFIED` | None |
| `TASK_STATE_SUBMITTED` | `proposed` |
| `TASK_STATE_WORKING` | `authorized`, `executing`, `execution_complete`, `evaluating` |
| `TASK_STATE_COMPLETED` | `accepted` |
| `TASK_STATE_FAILED` | None |
| `TASK_STATE_CANCELED` | `cancelled` |
| `TASK_STATE_INPUT_REQUIRED` | `awaiting_approval`, `awaiting_acceptance`, `blocked` |
| `TASK_STATE_REJECTED` | `rejected` |
| `TASK_STATE_AUTH_REQUIRED` | None |

`TASK_STATE_AUTH_REQUIRED` concerns credentials at the transport. An Enforcement point or Producer that reports business state over A2A MUST NOT report a missing approval as `TASK_STATE_AUTH_REQUIRED`, and MUST NOT treat a transition out of it as an approval.
