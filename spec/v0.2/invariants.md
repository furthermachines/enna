---
title: Cross-object invariants
description: The rules a complete record of one contract, in all its revisions, must satisfy beyond each object's shape, with the exact checks, error codes and paths, and what they leave unchecked.
order: 9
status: normative
---

# Cross-object invariants

Each object can be valid on its own and the work can still be wrong: an approval for another revision, an action in another client's workspace, a cost over the limit, an acceptance before the work finished. This section defines thirteen invariants over a complete record, plus rules about time, assurance levels and work that has ended. They are what turns valid objects into evidence that can be checked.

## 9.1 The record and who checks it

A record is every object of one work contract, in all its revisions: one or more revisions of exactly one contract, and any number of context manifests, authority bindings, execution receipts and evaluation results that serve them. A record may be as small as a contract and an evaluation. It may hold several revisions of one manifest, binding or evaluation. It never holds the same object twice, where the same object means the same `type`, `id` and `revision`.

Every object other than the contract names one contract revision, and is checked against that revision: its owner, requester, stakeholders, criteria, scope and limits. In this section, "the object's contract revision" means that one. Some rules run over the whole contract instead, because the work does: the receipt chain ([9.14](invariants.md)), idempotency keys ([9.11](invariants.md)), spending against the contract's limit ([9.9](invariants.md)), acceptance ([9.13](invariants.md)), and what may follow a rejection or a cancellation ([9.17](invariants.md)).

A record is checked as a closed world: it is assumed complete, so a reference that does not resolve inside it is an error. An envelope, by contrast, assumes an open world ([section 8.1](envelope-and-errors.md)).

The state of a contract is not a member of any object. It is derived from the record, as [section 10.5](lifecycle.md) describes.

Checking a record takes these inputs besides the objects:

| Input | Meaning |
| --- | --- |
| The current time | Used only to reject records that describe the future ([9.15](invariants.md)). |
| The clock tolerance | 0 to 60 seconds, optional; 0 when not given. It applies to [9.15](invariants.md) only. The reference package and the conformance kit call it `toleranceSeconds`. |
| The assurance level | `essential`, `controlled` or `assured` ([section 13](conformance.md)); `essential` when not given. Separation of duties ([9.6](invariants.md)) and the rules of [9.16](invariants.md) apply at `controlled` and `assured`. |
| The separation-of-duties threshold | Money, optional: the checking party's own. A binding's `policy.sod_threshold` applies instead only where it is lower ([section 5.7](authority-binding.md)). Without a threshold, every grant needs an approver other than the requester. |
| The live revocation status | The revoked binding and approval identifiers, each with the time it was revoked, fetched where each binding's `revocation.status_ref` points. |
| The contents of external records | Optional: the content behind each external record's `ref`, for the ones the checking party holds ([section 2.17](conventions.md)). |
| The supported extensions | Extensions the checking party supports, beyond the core `poppy` extension. |

A check proceeds in this order:

1. The record, one JSON document, passes decoding ([section 2.1](conventions.md)) and is an array; otherwise the decoding error, or `schema_violation` at `""`.
2. Every object is valid on its own ([section 8.2](envelope-and-errors.md)), with its errors reported under `/<i>`, its index in the record. If any object is invalid, the check stops there.
3. The record holds exactly one work contract, in one or more revisions: none is a `schema_violation` at `""`, and every contract object whose `id` is not that of the first contract object in the record is a `schema_violation` at `/<i>/type`. If there is not exactly one, the check stops there.
4. No object appears twice; a repetition is a `schema_violation` at `/<i>/id`, and the check stops there.
5. The invariants of [9.2](invariants.md) to [9.15](invariants.md), the rules of the level ([9.16](invariants.md)) and the rules about ended work ([9.17](invariants.md)) are checked, and all of their errors are reported together. Each invariant applies on its own: a stop inside an invariant, such as "nothing else is checked for this effect" or "the approvals are not examined", ends that invariant's checks for that object or effect only, and the other invariants still apply.

The result is the list of errors and a list named `unchecked`: the JSON Pointer of every external record whose content was not given, such as `/4/action_records/0/record`. An external record on that list is not an error. A party that reports the result MUST NOT present an external record on that list as checked, nor the content of any external record as verified.

A check that stopped at steps 1 to 4 has not checked any invariant, so its errors say nothing about the invariants; the reference implementation marks such a result (`stopped: "shape"`). An Enforcement point MUST refuse every action over a record that fails steps 1 to 4, whichever object fails them.

The reference implementation treats a current time that is not a UTC timestamp, a tolerance outside 0 to 60 seconds, or a threshold that is not valid money, as a mistake by the caller: it throws instead of reporting an error about the record.

Time-dependent invariants are checked at each action's own start time, never at the current time. A record of past work stays valid when it is checked again later.

**Who checks.** A Consumer that verifies a record MUST apply every rule of this section. An Enforcement point MUST NOT start an effect that would make its record break [9.4](invariants.md) to [9.11](invariants.md) or [9.17](invariants.md), or the rules [9.16](invariants.md) adds at its level: it applies those rules before each action, as [section 11.1](execution-semantics.md) describes, rather than discovering the breach afterwards. It MUST refuse every action over a record that already breaks [9.15](invariants.md), or a rule [9.16](invariants.md) adds at its level, wherever in the record the break lies, as it does over a record that fails steps 1 to 4; the one exception is the rule that only `verified` approvals authorize an effect, which bears on the action it would authorize. An Evaluator MUST NOT issue an evaluation that breaks [9.12](invariants.md), [9.13](invariants.md) or [9.17](invariants.md), and a Producer of receipts MUST NOT issue a chain that breaks [9.14](invariants.md).

Three words have one meaning throughout this section:

- An **effect** is a receipt whose decision is `permit` and whose outcome is not `replayed`.
- **Creation order** is the order of receipts by `created_at`. Receipts created at the same instant are taken in the order of the record, and each is placed after the one its `previous_digest` names: if that one was created at the same instant and has no place yet, it goes right before it, after the one it names in turn, and so on back until a receipt that has a place, was created at another instant, is not in the record or was already met. A `previous_digest` names the receipt whose `integrity.digest` it is. When several receipts state that digest, which only one of them can do truthfully ([9.14](invariants.md)), it names the one created last, and of those created at the same instant the last in the record.
- The **last revision** is the contract revision in the record with the highest number.

## 9.2 Invariant 1: references resolve

- The `contract` of every manifest, binding, receipt and evaluation names the record's contract. Another `id` is `reference_unresolved` at `/<i>/contract`.
- A receipt's `authority` and `context`, and a binding's `delegation.parent`, resolve to an object in the record with that `id` and `revision`. If the `id` is present only at another revision, it is `revision_mismatch`; if it is absent, it is `reference_unresolved`. Either is reported at the reference.
- An external record whose content was given has the digest of that content; otherwise `digest_mismatch` at `/<i>/action_records/<j>/record/digest`. One whose content was not given is listed as unchecked ([9.1](invariants.md)).
- Every receipt an evaluation cites is in the record (`reference_unresolved` at `/<i>/receipts/<j>`) and has the cited digest in its own `integrity.digest` (`digest_mismatch` at the same path). One that is in the record can break both this rule and the one on later revisions ([9.3](invariants.md)); both are then reported.

## 9.3 Invariant 2: revisions match

- The `contract` of every manifest, binding, receipt and evaluation names a contract revision the record holds. Another revision is `revision_mismatch` at `/<i>/contract`.
- The binding and the manifest a receipt cites, when they are in the record, serve the same contract revision as the receipt. Otherwise it is `revision_mismatch` at `/<i>/authority` or `/<i>/context`.
- The parent of a delegated binding, when it is in the record, serves the same contract revision as the binding. Otherwise it is `revision_mismatch` at `/<i>/delegation/parent`.
- Every receipt an evaluation cites serves the evaluation's contract revision or an earlier one. A receipt of a later revision is `revision_mismatch` at `/<i>/receipts/<j>`.
- Every revision of an evaluation names the contract revision that the earliest revision of it in the record names. Otherwise it is `revision_mismatch` at the later one's `/<i>/contract`. When that earliest one names another contract, there is nothing to compare. A decision about one contract revision cannot be moved to another; judging another is another evaluation, with its own `id`.

These rules compare the revision numbers the objects state, and only between objects of the record's contract. An object of another contract is reported at its own `/<i>/contract` ([9.2](invariants.md)), and not again at the references to it or from it.

Where another rule needs an object's contract revision and the record does not hold it, because it holds no revision with that number or because the object names another contract, the last revision stands in for it in every respect: its number, scope, people, criteria and limits are the ones the object is checked against. An object of another contract therefore counts in every rule as one of the record's contract: its receipts share the chain, the idempotency keys and the spending, and its evaluations are among the contract's. The object is already reported, here or in [9.2](invariants.md), and a Consumer that did otherwise would report other errors beside it.

## 9.4 Invariant 3: tenant boundaries hold

The tenant boundary is the organization plus the workspace ([section 2.10](conventions.md)). Each contract revision has its own allowed scopes: the scope of that contract revision, and the resource scope of every grant, in any binding that serves it, that names the contract's organization and has approved, unrevoked authority behind it: its binding holds approvals that are current, approve, are in scope and count for that grant, by approver and by role ([section 5.4](authority-binding.md)), that carry no `external`, and that were not revoked, nor was the binding or any binding it was delegated from, when they were decided; and those approvals come from at least as many distinct people as the grant's `conditions.min_approvals`, or from one when it states none. A later revocation stops new effects, but does not shrink the boundary of work already recorded. Each allowed scope is reduced to its organization and workspace; projects do not count. A scope is inside the boundary when it lies within at least one allowed scope of its object's contract revision.

- The `scope` of every manifest, binding, receipt and evaluation is inside the boundary; otherwise `tenant_mismatch` at `/<i>/scope`.
- Every binding's `grantor.organization` is the contract's organization; otherwise `tenant_mismatch` at `/<i>/grantor/organization`. Nobody grants authority over another organization's work.
- Every grant's resource scope names the contract's organization; otherwise `tenant_mismatch` at `/<i>/grants/<k>/resource/scope`. A grant can never reach another organization.
- An effect uses only context its own authority reaches: every item of the manifest an effect cites lies within the contract's scope or the resource scope of a grant of the effect's own binding that has approved authority behind it, as above, each reduced to its organization and workspace; otherwise `context_out_of_scope` at the effect's `/<i>/context`. Another agent's grant does not let this effect read a workspace, and neither does a grant of its own binding that lacks the approvals it needs. An effect whose binding is not in the record reaches the contract's scope alone.
- Every item of a manifest that no effect cites is inside the boundary; otherwise `context_out_of_scope` at `/<i>/items/<k>/scope`.
- The resource scope of every effect is inside the boundary; otherwise `tenant_mismatch` at `/<i>/action/resource/scope`. A replay is not an effect: under a later revision it may name a workspace that only the earlier revision's grants reached.

A receipt whose decision is `deny` may name any scope. An attempt on another tenant that was refused is a valid record, and a useful one.

A grant that names another workspace of the same organization extends the boundary to that workspace, and a grant that names no workspace extends it to the whole organization, once approved authority stands behind it. Every such extension is therefore visible in a binding, next to the approvals that make it count, and a binding nobody approved extends nothing.

## 9.5 Invariant 4: approvals bind the revision and the binding

For every approval in every binding, whether it approves or denies:

- `covers.contract` is the binding's own `contract`, `id` and revision; otherwise `approval_stale` at `/<i>/approvals/<k>/covers/contract`.
- `covers.binding_digest` equals that binding's digest ([section 5.3](authority-binding.md)); otherwise `approval_stale` at `/<i>/approvals/<k>/covers/binding_digest`.
- An approval that carries `external` names the operation and the revision that the binding's contract revision mirrors in its `poppy` extension: `external.operation_id` and `external.revision` are the extension's `operation_id` and `revision` ([section 3.7](work-contract.md)). Otherwise, and when the contract revision has no `poppy` extension, it is `approval_stale` at `/<i>/approvals/<k>/external`.

An approval that passes these checks is current.

What was offered under one revision of a Poppy operation does not change: contract revisions that mirror the same `operation_id` and `revision` have the same `terms` and the same `expires_at`, compared in canonical form. Each later contract revision that differs from the first one is `revision_conflict` at its `/<i>/extensions/poppy/revision`.

## 9.6 Invariant 5: approvers are in scope

- Every approval's approver is in scope for the contract revision the binding serves: its owner or a stakeholder whose role is `approver`, or, for an approval that carries `external`, its requester and nobody else, not even an owner or a named approver who is not the requester. Otherwise `approver_out_of_scope` at `/<i>/approvals/<k>/approver`. An approval that carries `external` counts only for grants whose resource scope lies within the contract's own scope ([section 5.4](authority-binding.md)).
- **Separation of duties**, at the `controlled` and `assured` levels only. For each binding, take its approvals that are `approved`, current and in scope. If there are none, or if any of them, whatever its role, comes from someone other than the contract's requester, the binding passes. Otherwise every one of them is the requester's own, and each grant of the binding that is over the threshold, or that is `irreversible`, is `separation_of_duties` at `/<i>/grants/<k>`. The threshold is the one given to the check, or the binding's `policy.sod_threshold` where that is lower and in the same currency (another currency is `currency_mismatch` at `/<i>/policy/sod_threshold`, and the given threshold applies). A grant is over the threshold when its cost limit is greater than the threshold, or it has no cost limit, or there is no threshold. A cost limit equal to the threshold is not over. A cost limit in another currency than the threshold is `currency_mismatch` at `/<i>/grants/<k>/limits/cost` and is not counted as over. Both kinds of `currency_mismatch` are reported for every binding, whether or not it passes. An `irreversible` grant needs the other approver whatever its cost limit and whatever threshold applies.
- Separation of duties also holds when each effect starts ([9.7](invariants.md), step 4.2): once a binding holds an `approved`, current approval by an approver in scope for the contract, whatever its role, from someone other than the requester, the requester's own approvals no longer authorize effects under its grants that are over the threshold or `irreversible`, so they cannot stand in when that approval expires or is revoked.
- At the `essential` level the owner may approve their own contract within its limits, even when the owner is also the requester.

## 9.7 Invariant 6: no effect without authority

Each effect is checked at its `started_at`, written `t` below, against the binding its `authority` names. (If the binding is not in the record, [9.2](invariants.md) has already reported it.)

0. The receipt's `actor.principal` is the binding's `grantee`, compared as in [section 2.11](conventions.md); otherwise `authority_insufficient` at `/<i>/actor/principal`, and nothing else is checked for this effect. Authority belongs to the agent it was granted to, and a person who operates that agent acts as it (`performed_by` `human`).
1. `t` is inside the binding's window, `valid_from <= t < expires_at`; otherwise `authority_expired` at `/<i>/started_at`.
2. The live status shows neither the binding nor any binding it was delegated from revoked at or before `t`, following `delegation.parent` through the record; otherwise `authority_revoked` at `/<i>/authority`. A parent that a binding names and the record does not hold counts too, by its `id`. The chain ends there, and at a binding it has already met. Revoking a binding revokes every binding delegated from it ([section 5.6](authority-binding.md)).
3. A grant of the binding covers the action, its resource and its payload ([section 5.2](authority-binding.md)); otherwise `authority_insufficient` at `/<i>/action`, and the approvals are not examined.
4. Approvals, with every result reported at `/<i>/authority`:
   1. If a denial that is current, in scope, decided at or before `t`, unexpired at `t` and not revoked at `t` exists, in the binding or in another revision of it in the record that has the same binding digest, the result is `approval_denied`.
   2. Otherwise, take the approvals that approve and are in scope for this grant, by approver, by role (a role the grant requires counts only when the contract gives it to the approver, [section 5.4](authority-binding.md)) and, for an approval that carries `external`, by scope (the grant's resource scope lies within the contract's scope) (excluding `standing` ones for `production.deploy` when the contract, the binding or the receipt follows the software-delivery profile). Where separation of duties covers the grant ([9.6](invariants.md)) and the binding holds an `approved`, current approval by an approver in scope for the contract, whatever its role, from someone other than the requester, leave out the requester's own: separation of duties holds when each effect starts. Of the approvals left, the valid ones are current, decided at or before `t`, unexpired at `t` and not revoked at `t`. If the valid approvals come from at least the grant's `conditions.min_approvals` distinct people, or from at least one when the grant states none, the effect passes ([section 5.4](authority-binding.md)).
   3. Otherwise, if there are valid approvals, from fewer people, the result is `quorum_not_met`.
   4. Otherwise, if the binding holds approvals that approve but none of them is in scope for this grant, because of who gave it or the role it was given under, the result is `approver_out_of_scope`. An approval that step 2 leaves out by its kind, an approval with `external` for a grant whose resource scope lies outside the contract's scope or a standing approval for a production deploy, is not out of scope by who gave it, so step 5 applies.
   5. Otherwise, take the most recently decided of the approvals left in step 2; of several decided at the same instant, the first in the order of `approvals`. If there is none, or it was decided after `t`, the result is `approval_missing`. If it is not current, `approval_stale`. If it had expired at `t`, `approval_expired`. Otherwise it was revoked, and the result is `approval_revoked`.

A replay is not an effect: it needs no live authority, because nothing happens again ([section 11.2](execution-semantics.md)).

## 9.8 Invariant 7: context is fresh when used

For each effect that cites a context manifest, every item of that manifest is fresh at `t` ([section 4.3](context-manifest.md)). An item that is stale, or of unknown age, makes the effect `context_stale` at `/<i>/context`. An effect that cites no manifest is not checked for freshness.

## 9.9 Invariant 8: money is consistent

All amounts are compared exactly ([section 2.8](conventions.md)). Where two amounts are in different currencies, the result is `currency_mismatch` at the path given and the amount is left out of that comparison or sum.

- If a contract revision states `limits.cost`, no cost limit of a grant in a binding that serves it is greater; otherwise `limit_exceeded` at `/<i>/grants/<k>/limits/cost`.
- **What an action costs.** An action counts once, under its idempotency key, at the cost that the last of its effects to state one gives, in creation order. A later effect that states no cost leaves it as it was. So when a quote made while the outcome was unknown is settled by a lower bill, the total falls. An effect that is itself an error, such as one that conflicts under [9.11](invariants.md), counts here like any other: it states what was spent. A total adds only the costs in the currency of the limit it is compared with, and is compared with it only at an effect whose own cost is in that currency; what is in another currency is reported as below.
- **The contract's limit.** The effects are taken in creation order. After each one that states a cost, everything the contract has spent so far, in every revision, is compared with the `limits.cost` of the effect's own contract revision, if that revision states one:
  - when the total is over the limit, the result is `limit_exceeded` at `/<i>/cost`, reported once for each contract revision, at the first of its effects where that is so;
  - a cost in another currency than the limit of its own revision is `currency_mismatch` at `/<i>/cost`;
  - when an action whose cost was last stated under an earlier revision costs another currency than this revision's limit, the result is `currency_mismatch` at `/<i>/cost` of this revision's first effect that states a cost, since what was spent cannot be compared with the limit. A quote that a later cost replaced is not what the action costs.
- **A grant's limits.** Each effect is charged to the binding it names and to every binding that one was delegated from, following `delegation.parent` through the record: in each of them, to the first grant that covers the action ([section 5.2](authority-binding.md)). Revisions of a binding that have the same binding digest ([section 5.3](authority-binding.md)) keep one count between them; a revision with another digest starts from zero. The effects charged to a grant are taken in creation order:
  - when the number of distinct idempotency keys is over the grant's `count`, the result is `limit_exceeded` at `/<i>/action`, at each effect from the one that passes it;
  - when what those actions cost is over the grant's cost limit, the result is `limit_exceeded` at `/<i>/cost`, at each effect that states a cost while the total is over;
  - a cost in another currency than the grant's cost limit is `currency_mismatch` at `/<i>/cost`.

  An effect can pass the limits of several bindings of one chain. The errors are then the same (code, path) pair, reported once.

A denied attempt uses none of a grant's count. Replays cost nothing new, and neither does an action recorded only in another format.

A new contract revision does not reset the contract's budget: what the earlier revisions spent counts against its limit from its first effect on. It does start the grants of its bindings anew, because each of those bindings covers another contract revision and so has another digest. The contract's limit is the one that holds across the whole work.

## 9.10 Invariant 9: delegation attenuates

For each binding whose `delegation` names a parent present in the record:

- If the parent has no `delegation` member, or its `subdelegation` is `forbidden`: `subdelegation_forbidden` at `/<i>/delegation/parent`, and nothing else is checked for this binding.
- If the binding's `delegated_by` is not the parent's `grantee`, compared as in [section 2.11](conventions.md): `authority_insufficient` at `/<i>/delegation/delegated_by`.
- If the binding's `depth` is not the parent's `depth` plus one: `attenuation_violated` at `/<i>/delegation/depth`.
- If the binding's `depth` is greater than the parent's `max_depth`: `subdelegation_forbidden` at `/<i>/delegation/depth`.
- If the binding's `max_depth` is greater than the parent's: `attenuation_violated` at `/<i>/delegation/max_depth`.
- If the binding's `expires_at` is later than the parent's: `attenuation_violated` at `/<i>/expires_at`. If its `valid_from` is earlier than the parent's: `attenuation_violated` at `/<i>/valid_from`.
- If the parent declares `policy.sod_threshold` and the binding declares none, a higher one, or one in another currency: `attenuation_violated` at `/<i>/policy/sod_threshold`.
- Each grant that narrows no grant of the parent ([section 5.6](authority-binding.md)), including one that drops or changes the parent's `payload_digest`, or that drops its `irreversible`, is `attenuation_violated` at `/<i>/grants/<k>`.

## 9.11 Invariant 10: idempotency holds

Take the contract's receipts whose decision is `permit`, in every revision and in creation order, grouped by `action.idempotency_key`:

- The first of them under a key is an effect. A replay under a key that no action has used replays nothing: `idempotency_conflict` at `/<i>/action/idempotency_key`. It does not use the key either.
- Every receipt with a key carries the action name, resource and payload digest of the first receipt with that key. Otherwise the receipt is one `idempotency_conflict`, reported at the first member that differs, in the order name, resource, payload digest: at `/<i>/action/name` when the name differs, else at `/<i>/action/resource` when the resource differs, else at `/<i>/action/payload_digest`.
- While a key's last outcome is `unknown`, the only receipt that may follow under it is the one that records the known outcome (`succeeded`, `failed` or `cancelled`); that reconciles it, and is not a second effect ([section 11.3](execution-semantics.md)). Any other receipt under the key, another `unknown` attempt or a replay, is `idempotency_conflict` at `/<i>/action/idempotency_key`: the action was used again before anyone knew what it did.
- Once a key's outcome is known, only replays may follow under it. Another known or `unknown` outcome means the action took effect, or may have, a second time: `idempotency_conflict` at `/<i>/action/idempotency_key`.
- In this check, a receipt that conflicts changes nothing for the key: the receipts after it are checked as if it were not there. Elsewhere it counts for what it records: it can be the key's final receipt ([9.13](invariants.md)), and its cost is spent ([9.9](invariants.md)).
- Denied receipts are not part of this check: an attempt the Enforcement point refused, for reusing a key or for any other reason, is a valid record, and reserves nothing ([section 11.2](execution-semantics.md)).

A new contract revision does not reopen a key.

## 9.12 Invariant 11: evidence matches criteria

For each evaluation in the record:

- Every criterion it names exists in the evaluation's contract revision; otherwise `criterion_unknown` at `/<i>/criteria/<k>/criterion_id`.
- Every required criterion of that revision appears in it; otherwise `evidence_missing` at `/<i>/criteria`.
- Every `pass` or `fail` carries evidence; otherwise `evidence_missing` at `/<i>/criteria/<k>/evidence` (an object-level rule, [section 7.2](evaluation-result.md)).
- No `pass` rests on evidence whose `counts.passed` is 0; otherwise `evidence_missing` at `/<i>/criteria/<k>/evidence/<j>/counts/passed`. A `pass` with evidence whose `counts.failed` is greater than 0 states a limitation; otherwise `evidence_missing` at `/<i>/criteria/<k>/limitations`. Both are object-level rules ([section 7.2](evaluation-result.md)).
- When a receipt the evaluation cites records an artifact of the kind `commit` or `build`, and the evaluation's contract revision, the evaluation or that receipt declares `software-delivery/0.2`, the evaluation's `subject` holds the digest of at least one of those artifacts; otherwise `evidence_missing` at `/<i>/subject` ([section 7.8](evaluation-result.md)).
- `technical_result` equals the value derived from the required criteria of that contract revision ([section 7.4](evaluation-result.md)); otherwise `technical_result_mismatch` at `/<i>/technical_result`.

## 9.13 Invariant 12: acceptance comes last and from the owner

For each evaluation whose acceptance is decided (`accepted` or `rejected`):

- It is not in revision 1; otherwise `acceptance_premature` at `/<i>/acceptance/decision` (an object-level rule, [section 7.5](evaluation-result.md)).
- It comes after the work. Take the receipts of the evaluation's contract revision and of the revisions before it, whether the evaluation cites them or not. Each of these holds; otherwise `acceptance_premature` at `/<i>/acceptance`:
  - the evaluation's `execution.status` is not `incomplete`;
  - no idempotency key among those receipts has a final outcome of `unknown`;
  - `acceptance.at` is no earlier than the end of every effect among them (its `finished_at`, or its `started_at` when it has none), nor than the `created_at` of any earlier revision of the same evaluation in the record whose acceptance is `pending`: a decision comes after the evaluation it decides. A revision that already holds the decision is not compared, since it is issued once the decision is made;
  - none of the evaluation's own `action_records` has the outcome `unknown`, or a `finished_at` later than `acceptance.at`;
  - an `accepted` decision has something to accept: at least one effect among those receipts, or an action record of the evaluation whose outcome is `succeeded`. A rejection needs neither.
- A key's final receipt is, in creation order ([9.1](invariants.md)), its last receipt that records the outcome of an effect (`succeeded`, `failed`, `cancelled` or `unknown`); for a key with none, its last replay; otherwise its last denial. A later known outcome therefore settles an earlier `unknown` under the same key, and a later `unknown` reopens it. Refusals and replays change nothing, so neither makes acceptance premature, however late they come.
- `acceptance.by` is the owner of the evaluation's contract revision, a stakeholder of that revision whose role is `acceptor`, or a principal the owner delegated acceptance to at `acceptance.at`: the grantee of a binding that serves that revision, whose grantor's `person` is the owner, which grants `acceptance.decide` on a resource of type `work_contract` with the contract's `id` or no `id`, which holds an approval by the owner that is current, `approved` and live at that time ([section 5.4](authority-binding.md), conditions 1 to 4), with no such denial by an approver in scope in any revision of the binding that has the same digest, and which is inside its window at that time, with neither it nor any binding it was delegated from revoked. A binding of another contract revision delegates nothing here, even one the owner approved. Otherwise `acceptance_not_owner` at `/<i>/acceptance/by`.
- An `accepted` evaluation is of the contract's last revision in the record; otherwise `illegal_transition` at `/<i>/acceptance/decision`.
- At most one evaluation of the contract is accepted. When evaluations with different identifiers are accepted, each one after the first, by `acceptance.at` with ties in record order, is `illegal_transition` at `/<i>/acceptance/decision`. A later revision of the evaluation that was accepted is not a second acceptance, and each accepted revision of a second evaluation is reported.
- A decision is final: take the earliest revision of an evaluation in the record whose acceptance is decided. Every later revision of the evaluation has the same `acceptance.decision`, `acceptance.by` (compared as in [section 2.11](conventions.md)) and `acceptance.at` as that one; otherwise `illegal_transition` at the later revision's `/<i>/acceptance/decision`.
- A rejection may be of any contract revision that is not cancelled ([9.17](invariants.md)), and is judged by the receipts of that revision and the ones before it. What may follow it is in [9.17](invariants.md).

## 9.14 Invariant 13: receipts chain

- Every receipt's `integrity.digest` equals the digest recomputed from the receipt ([section 6.6](execution-receipt.md)); otherwise `digest_mismatch` at `/<i>/integrity/digest`.
- The receipts form one chain, across every revision of the contract, using the digests the receipts state ([section 6.6](execution-receipt.md)). The receipts are taken in creation order ([9.1](invariants.md)), whatever order the record lists them in, so "a second receipt", "already names" and "the first receipt" below follow that order. "Later" compares `created_at` alone, so a receipt may name one created at the same instant:
  - a second receipt with no `previous_digest` is `chain_broken` at `/<i>/integrity`;
  - a `previous_digest` that is no receipt's digest, one that another receipt already names (a fork), one naming a receipt created later than this one (a link backwards in time), or one naming a receipt of a later contract revision (a step back to an earlier revision), is `chain_broken` at `/<i>/integrity/previous_digest`;
  - receipts with no first receipt among them are `chain_broken` at the first receipt's `/<i>/integrity`.

A receipt that was changed and given a recomputed digest passes the first check, but the next receipt's `previous_digest` no longer names it, so the chain shows the change. A record edited and resealed from the change onwards, every later digest and link recomputed, is consistent again: the change then shows only against a digest the verifier already trusts, and so does a change to the last receipt ([section 6.6](execution-receipt.md)).

## 9.15 Records describe the past

Each of these timestamps is no later than the current time, plus the tolerance if the checker allows one ([section 2.7](conventions.md)); otherwise `timestamp_in_future` at its path:

- every object's `created_at`;
- a contract's `cancellation.at`;
- each context item's `provenance.retrieved_at` and `freshness.as_of`;
- each approval's `decided_at` and `external.approved_at`;
- each receipt's `action.requested_at`, `decision.evaluated_at`, `started_at` and `finished_at`;
- each evaluation's `acceptance.at`, and the `finished_at` of each of its `action_records`.

Expiries, deadlines and window starts (`expires_at`, `valid_from`, `deadline_at`, a business impact window's `starts_at`) may lie in the future.

## 9.16 What the assurance levels add

At the `controlled` and `assured` levels a record check also applies the rules below, which [section 13.2](conformance.md) states for those levels; at `essential` it applies none of them. They are the parts of a level that a record can show. The rest of a level, such as durable idempotency, a live revocation status, an external policy decision point or enforced residency, is a property of the systems that produced the record, and no record check can verify it.

At `controlled` and `assured`:

- Every approval carries an `expires_at`; otherwise `schema_violation` at `/<i>/approvals/<k>/expires_at`.
- Whoever judged a required criterion `pass` or `fail`, its `judged_by` or, when it names nobody, the evaluation's `evaluator.principal`, is not the `actor.principal` of an effect of the evaluation's contract revision or an earlier one, or that criterion's entry states a limitation in its own `limitations` ([section 7.7](evaluation-result.md)); otherwise `schema_violation` at `/<i>/criteria/<k>/limitations`. This holds for every method. The check sees that a limitation is stated, not what it says.

At `assured` only:

- Every receipt that no other receipt names in its `previous_digest` is attested: its `integrity.attestation.kind` is not `none`; otherwise `schema_violation` at that receipt's `/<i>/integrity/attestation/kind`. In an unbroken chain that is the last receipt alone, and it covers every receipt before it. The check sees the attestation's kind and reference; it does not verify a signature ([section 6.6](execution-receipt.md)).
- Every receipt names the policy decision it rests on in `decision.policy_ref`; otherwise `schema_violation` at `/<i>/decision/policy_ref`.
- Only `verified` approvals authorize an effect ([9.7](invariants.md), step 4.2). An effect that only `asserted` approvals cover is `approval_missing` at `/<i>/authority`. An approval that carries `external` is always asserted, so at this level it never authorizes an effect alone.
- Every binding with a `delegation.parent` records the token exchange behind its hop: a `credential_refs` entry whose `kind` is `token_exchange`; otherwise `schema_violation` at `/<i>/credential_refs`.

A record that passes these rules carries what the level asks of a record. It does not show that the systems behind it meet the level, and a Consumer MUST NOT describe a passing record check as a conformance claim ([section 13.4](conformance.md)).

## 9.17 Work that has ended stays ended

An acceptance, a rejection and a cancellation each end the work on a contract ([section 10.1](lifecycle.md)), and a revision is issued only while the work is open ([section 3.6](work-contract.md)). Each breach below is `illegal_transition`. Times are compared strictly: something created at the very instant the work ended does not follow it.

Below, an evaluation was first created at the earliest `created_at` among its revisions in the record, and was rejected at the earliest `acceptance.at` among those whose decision is `rejected`. It is an evaluation of the contract revision that the earliest of its revisions names ([9.3](invariants.md)).

**Nothing follows a rejection, and nothing is revised while an outcome is unknown.** For each contract revision after the first in the record, a cancellation included:

- It does not follow a rejected revision. Take the evaluations of the contract revision before it in the record that were first created before its `created_at`. If there are any, at least one of them had not been rejected by then: a rejection counts when its `acceptance.at` is before that `created_at`. Otherwise at the later contract revision's `/<i>/created_at`.
- No action's outcome was unknown when it was created. Going by the receipts created at its `created_at` or before, no idempotency key's last effect has the outcome `unknown` and was created before it; otherwise at the later contract revision's `/<i>/created_at`.

A contract revision that follows an acceptance is reported at the acceptance: the accepted evaluation is no longer of the contract's last revision ([9.13](invariants.md)). An effect that runs after an acceptance or a rejection is reported there too, as `acceptance_premature`: the decision was made before the work it decides had ended.

**No new evaluation of ended work.** For each evaluation in revision 1, none of these happened before its `created_at`; otherwise at its `/<i>/created_at`:

- the contract was cancelled: a `cancellation.at` in the record is earlier;
- another evaluation of the contract was accepted: its `acceptance.at` is earlier;
- the contract was rejected: take the contract revisions created before it, and of those the one with the highest number. At least one other evaluation of that revision had been created, and all of those had been rejected.

A later revision of an evaluation is not a new evaluation, so one that records an impact measured after the acceptance is in order. An evaluation whose revision 1 the record does not hold is not checked by this rule, since nothing says when it was new.

**Cancellation.** A contract revision that carries a `cancellation` ([section 3.8](work-contract.md)) also keeps these rules:

- It is the contract's last revision in the record; otherwise at its `/<i>/cancellation`.
- No idempotency key of the contract has a final outcome of `unknown` ([9.13](invariants.md)), and none had one at `cancellation.at`, going by the receipts created then or before in the way described above for `created_at`; otherwise at `/<i>/cancellation`. A cancellation dated to a moment when nobody knew what an action had done could not have been decided then.
- No effect, under any revision, starts at `cancellation.at` or later; otherwise at the effect's `/<i>/started_at`.
- Every effect that started before `cancellation.at` had finished by then: its `finished_at`, or its `started_at` when it has none, is no later than `cancellation.at`; otherwise at `/<i>/cancellation`.
- A cancellation by a requester who is not also the owner comes before the contract's first effect: no effect, under any revision, started before `cancellation.at`; otherwise at `/<i>/cancellation/by`.
- No evaluation of the cancelled revision is accepted or rejected; otherwise at the evaluation's `/<i>/acceptance/decision`.

## 9.18 What the invariants do not check

This section is informative. The invariants check consistency and authority on record; they do not check that the record is true or complete. In particular, they do not check:

- that the actions a receipt describes happened as described, or that every action was recorded;
- signatures, of an approval, a receipt or a revocation status: a party that relies on one verifies it ([section 2.18](conventions.md));
- what an external record says, or that the outcome an Evaluator read from it is right ([section 7.9](evaluation-result.md));
- that the record holds every contract revision: a gap in the revision numbers is not reported, but an object of a missing revision is ([9.3](invariants.md)), and so is a chain that a missing receipt breaks ([9.14](invariants.md));
- that evidence carried over from an earlier contract revision was for a criterion that did not change ([section 7.2](evaluation-result.md));
- that `judged_by` and `model` name who and what really judged, or that `subject` is what was judged;
- the contract's `constraints`, `limits.risk` or `deadline_at` ([section 3.4](work-contract.md));
- disclosure, redactions, classification, residency or retention ([section 4.5](context-manifest.md));
- that one approval `id` is not used for two different approvals, in two bindings of the record or in two revisions of one ([section 2.3](conventions.md)): a revocation of that `id` then revokes both;
- that an approval recorded again for a later contract revision was given to the first one ([section 15.1](relationships-and-mappings.md));
- that an evaluation cites each action's final receipt ([section 7.1](evaluation-result.md)): acceptance is checked against every receipt of its revision and the ones before it, whatever the evaluation cites;
- that an effect cites a context manifest at all;
- that the caller named the right binding, when another would also have covered the action ([section 5.2](authority-binding.md)).

[Section 17](non-goals-and-open-questions.md) lists the limitations of this specification.

## 9.19 Examples

At the Controlled level with a threshold of USD 120.00, a record in which the requester, Dana, approved her own grants fails separation of duties. Five grants are over the threshold: four have no cost limit, and CI may cost up to USD 150.00. The preview grant, capped at USD 100.00, is not over.

```json
{
  "error": "invalid_bundle",
  "error_description": "The bundle breaks a cross-object invariant.",
  "details": [
    {
      "code": "separation_of_duties",
      "path": "/2/grants/0",
      "message": "needs an approver other than the requester"
    },
    {
      "code": "separation_of_duties",
      "path": "/2/grants/1",
      "message": "needs an approver other than the requester"
    },
    {
      "code": "separation_of_duties",
      "path": "/2/grants/2",
      "message": "needs an approver other than the requester"
    },
    {
      "code": "separation_of_duties",
      "path": "/2/grants/3",
      "message": "needs an approver other than the requester"
    },
    {
      "code": "separation_of_duties",
      "path": "/2/grants/4",
      "message": "needs an approver other than the requester"
    }
  ]
}
```

A record in which a grant changed after Priya approved the binding: the approval covers the old binding digest, so it is stale. No effect under the binding is authorized any more. The context goes with it: each effect cites a manifest with items from the Aster Foods workspace, which only an approved grant opens ([9.4](invariants.md)), so each effect is reported twice.

```json
{
  "error": "invalid_bundle",
  "error_description": "The bundle breaks a cross-object invariant.",
  "details": [
    {
      "code": "approval_stale",
      "path": "/2/approvals/0/covers/binding_digest",
      "message": "covers another binding"
    },
    {
      "code": "approval_stale",
      "path": "/3/authority",
      "message": "no valid approval covered this action when it started"
    },
    {
      "code": "context_out_of_scope",
      "path": "/3/context",
      "message": "cites context its authority does not reach"
    },
    {
      "code": "approval_stale",
      "path": "/5/authority",
      "message": "no valid approval covered this action when it started"
    },
    {
      "code": "context_out_of_scope",
      "path": "/5/context",
      "message": "cites context its authority does not reach"
    },
    {
      "code": "approval_stale",
      "path": "/6/authority",
      "message": "no valid approval covered this action when it started"
    },
    {
      "code": "context_out_of_scope",
      "path": "/6/context",
      "message": "cites context its authority does not reach"
    },
    {
      "code": "approval_stale",
      "path": "/7/authority",
      "message": "no valid approval covered this action when it started"
    },
    {
      "code": "context_out_of_scope",
      "path": "/7/context",
      "message": "cites context its authority does not reach"
    },
    {
      "code": "approval_stale",
      "path": "/8/authority",
      "message": "no valid approval covered this action when it started"
    },
    {
      "code": "context_out_of_scope",
      "path": "/8/context",
      "message": "cites context its authority does not reach"
    }
  ]
}
```
