---
title: Evaluation result
description: The object that records criterion-by-criterion evidence and who judged it, the derived technical result, the owner's acceptance and business impact, each kept apart.
order: 7
status: normative
---

# Evaluation result

An evaluation result (`evaluation_result`) records how a contract revision's acceptance criteria were judged, criterion by criterion, with evidence. It keeps three things apart that are easy to blur: whether execution finished, whether the technical criteria passed, and whether the accountable owner accepted the outcome. It records business impact separately again, because a passing test suite is not evidence of customer value. It is revisable, and acceptance is recorded as a new revision. Its schema is `evaluation-result.schema.json`.

## 7.1 Members

Besides the members every object carries ([section 2.16](conventions.md)):

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `contract` | contract reference | Yes | The contract revision evaluated. It is the same in every revision of the evaluation: judging another contract revision is another evaluation, with its own `id` ([section 9.3](invariants.md)). |
| `receipts` | array of receipt references | Yes | The Enna receipts the evaluation relied on, each by identifier and digest. They belong to the evaluated contract revision or an earlier one. The array may be empty. An Evaluator SHOULD cite each action's final receipt: where a later receipt under the same idempotency key settled an `unknown` outcome, it cites the later one ([section 9.13](invariants.md)). |
| `action_records` | array, at least one | No | Actions recorded in another format ([7.9](evaluation-result.md)). |
| `subject` | array, at least one | No, unless the profile requires it | The artifacts that were judged ([7.8](evaluation-result.md)). |
| `evaluator` | object | Yes | `principal` (who issued the evaluation, and who judged every criterion that names nobody else), `name` and `version` (of the evaluating method or tool), all required. |
| `execution` | object | Yes | `status`, required: `complete`, `partial` or `incomplete` ([7.3](evaluation-result.md)). |
| `criteria` | array | Yes | One entry per criterion evaluated ([7.2](evaluation-result.md)). |
| `technical_result` | enum | Yes | `pass`, `fail` or `unknown`, derived from the criteria ([7.4](evaluation-result.md)). |
| `acceptance` | object | Yes | The owner's decision ([7.5](evaluation-result.md)). |
| `business_impact` | object | Yes | Whether the outcome made a difference, and how that is being measured ([7.6](evaluation-result.md)). |
| `limitations` | array of text | No | What the evaluation could not establish. |

## 7.2 Criteria and evidence

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `criterion_id` | `AC-` and a number | Yes | A criterion of the contract. Unique within the evaluation. |
| `result` | enum | Yes | `pass`, `fail` or `unknown`. |
| `method` | enum | Yes | How it was judged: `automated_check`, `model_assessment`, `human_judgment` or `measurement_window`. An Evaluator SHOULD use the method the contract states for the criterion, and records the one it did use. |
| `judged_by` | principal reference | For a `pass` or `fail` by `human_judgment` or `model_assessment` | Who judged this criterion: a person for `human_judgment`, an agent or a service for `model_assessment`. When it is absent, the evaluator's `principal` judged. |
| `model` | text | For a `pass` or `fail` by `model_assessment` | The pinned version of the model that judged, never an alias that can move to another version. Absent for every other method. |
| `evidence` | array | Yes | What the result rests on, as described below. May be empty only when `result` is `unknown`. |
| `limitations` | array of text | When `result` is `unknown`, at least one | What this result does not show, or why it is not known. |

Each piece of evidence has:

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `kind` | token | Yes | What it is, such as `test_report` or `review`. Profiles define kinds ([section 14.3](software-delivery-profile.md)). |
| `ref` | text | Yes | Where it is. |
| `digest` | artifact digest | Yes | The digest of its content. |
| `summary` | text | Yes | What it shows, in plain language. |
| `counts` | object | No | For test reports: `passed` and `failed`, required, and `skipped`, optional, each a non-negative integer. |
| `measurements` | array, at least one | No | Quantities the evidence reports, such as a latency. Each has a `name` (a token), an integer `value` and its `unit` (a token such as `ms` or `s`), all required, and `illustrative`, which, when present, is `true`: the value was stated by a fixture or a simulation, not measured. A reader MUST NOT treat an illustrative value as a measurement. |

- A `pass` or a `fail` MUST carry at least one piece of evidence; a Consumer reports a missing one as `evidence_missing` at the criterion's `evidence`. An `unknown` result may carry none.
- An `unknown` result states at least one limitation: why the result is not known. A missing one is a `schema_violation` at the criterion's `limitations`.
- A `pass` cannot rest on a report in which nothing passed: evidence whose `counts.passed` is 0 is `evidence_missing` at `/criteria/<k>/evidence/<j>/counts/passed`. A `pass` with evidence whose `counts.failed` is greater than 0 explains the failures in the criterion's `limitations`; a missing explanation is `evidence_missing` at `/criteria/<k>/limitations`. A Consumer sees that a limitation is stated, not what it says.
- `automated_check` means that a program decided the result, by a rule and not by a model's judgment. An Evaluator MUST NOT record a model's judgment as `automated_check`: it is a `model_assessment`, whatever ran the model.
- An Evaluator that relied only on the executor's own account of what it did MUST say so in the criterion's `limitations`, and MUST NOT use `automated_check` for it.
- Work survives a contract revision, and so can evidence, but only for a criterion whose `statement` and `method` are the same in both revisions. An Evaluator MUST NOT carry evidence over for a criterion that changed; it judges the criterion again. The record check does not verify this ([section 9.18](invariants.md)).
- In a record, every criterion the evaluation names must exist in the contract revision it evaluates (`criterion_unknown`), and every required criterion must appear (`evidence_missing`) ([section 9.12](invariants.md)).
- Evidence shows what was checked, not that the check was the right one. An Evaluator SHOULD record in `limitations` what a criterion's evidence leaves open, such as cases a test suite skipped.

## 7.3 Execution status

`execution.status` describes whether the work was carried out, apart from whether it was any good:

| `status` | Meaning |
| --- | --- |
| `complete` | Every planned action has a known outcome, and the work was carried out. |
| `partial` | Every planned action has a known outcome, but some of the work was not done, failed or was cancelled. |
| `incomplete` | Execution has not finished, or some outcome is still unknown. |

An Evaluator MUST NOT report `complete` or `partial` while an outcome it relies on, in a receipt or in an action record, is `unknown`. Acceptance cannot follow an `incomplete` execution ([section 9.13](invariants.md)).

## 7.4 The technical result

`technical_result` is derived from the contract's required criteria, never asserted:

1. If any required criterion's result is `fail`, it is `fail`.
2. Otherwise, if the contract has at least one required criterion and every required criterion's result is `pass`, it is `pass`.
3. Otherwise it is `unknown`. A required criterion missing from the evaluation counts as `unknown`, and a contract with no required criterion derives `unknown`, never a vacuous `pass`.

Criteria that are not required are evaluated and reported, but do not change the technical result. A record whose `technical_result` differs from the derived value shows `technical_result_mismatch` ([section 9.12](invariants.md)).

## 7.5 Acceptance

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `decision` | enum | Yes | `pending`, `accepted` or `rejected`. |
| `by` | principal reference | Exactly when `decision` is not `pending` | Who decided. |
| `at` | timestamp | Exactly when `decision` is not `pending` | When they decided. |
| `scope` | token | No | What was accepted, such as `technical_preview`. |
| `notes` | text | No | Why, and on what conditions. |

- Acceptance is recorded as a new revision of the evaluation. A decided acceptance in revision 1 is `acceptance_premature` at `/acceptance/decision`. The evaluation is first issued with `pending`; the owner's decision is a later revision whose `revision_author` is normally the person who decided.
- A decision is final. A later revision of the same evaluation, such as one that records what was measured since, keeps `acceptance.decision`, `acceptance.by` and `acceptance.at` as they were; otherwise it is `illegal_transition` at `/<i>/acceptance/decision` ([section 9.13](invariants.md)). To judge the work again, an Evaluator issues another evaluation, with its own `id`, while the contract is still open. It MUST NOT issue one for a contract that is `accepted`, `rejected` or `cancelled` ([section 10.1](lifecycle.md)): a record in which it did is `illegal_transition` at the new evaluation's `/<i>/created_at` ([section 9.17](invariants.md)).
- A rejection can end the contract. When every evaluation of the last revision is rejected, the contract is `rejected`, and more work on it needs a new contract: a later revision of this one is `illegal_transition` ([section 9.17](invariants.md)). An owner who wants the work changed, or judged again, leaves the acceptance `pending` and revises the contract ([section 3.6](work-contract.md)) or asks for another evaluation.
- Acceptance comes last. It needs an execution status other than `incomplete`; no action, cited or not, whose final outcome is `unknown`; and a time no earlier than the end of every effect and than the evaluation revisions it follows. The actions and effects are those of the evaluated contract revision and of the ones before it. The same holds for the evaluation's own action records: none is `unknown`, and none finished after the acceptance. Otherwise it is `acceptance_premature` ([section 9.13](invariants.md)). Refusals and replays change nothing, so they never make acceptance premature.
- To accept, rather than reject, there must be work to accept: at least one effect in a receipt of the evaluated contract revision or an earlier one, or an action record of the evaluation whose outcome is `succeeded`. Otherwise it is `acceptance_premature`.
- Only an evaluation of the contract's last revision is accepted, at most one evaluation of a contract is accepted, and a cancelled revision is neither accepted nor rejected. A rejection may be of an earlier revision. Anything else is `illegal_transition` ([section 9.13](invariants.md), [section 9.17](invariants.md)).
- Acceptance comes from the owner, from a person the contract names as a stakeholder whose role is `acceptor`, or from an agent the owner delegated it to; otherwise it is `acceptance_not_owner`. The owner names a person by listing them as an acceptor in the contract, so naming one, or ceasing to, is a new contract revision ([section 3.6](work-contract.md)). The owner delegates acceptance to an agent with an authority binding for the contract revision the evaluation is of, whose grantor's `person` is the owner, whose grantee is the agent, and which has a grant of the action `acceptance.decide` on a resource of type `work_contract`, either naming the contract's `id` or naming none. A delegation is a decision like any other: at the time of acceptance the binding must hold the owner's own approval of it, current, decided, unexpired and unrevoked ([section 5.4](authority-binding.md)), and no such denial by an approver in scope may stand in any revision of the binding that has the same digest. It must also be inside its window, with neither it nor any binding it was delegated from revoked ([section 5.6](authority-binding.md)). Only the owner delegates acceptance; an acceptor cannot pass it on.
- Acceptance belongs to the owner even when the owner also asked for the work. The record shows when they are the same person, and a reader can weigh that.
- Accepting a technical preview is not accepting business success. `scope` and `notes` say what was accepted.

## 7.6 Business impact

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `status` | enum | Yes | `unknown`, `measuring` or `measured`. |
| `window` | object, at least one member | No | `starts_at` (timestamp) and `window_seconds` (an integer of at least 1): the measurement window in progress or done. |
| `notes` | text | No | What is being measured, what was found, and what is still open. |

Business impact stays `unknown` until something measures it. A technical `pass`, an accepted preview or a passing test suite does not move it. A criterion measured over a window stays `unknown` in the evaluation until the window has run, and a later revision records the result.

## 7.7 Evaluators and executors

Independence is judged criterion by criterion. Whoever judged a criterion is its `judged_by`, or the evaluator's `principal` when it names nobody.

At the Controlled level and above, a required criterion SHOULD be judged by a principal other than the ones that performed the actions under evaluation. Whoever judged a criterion also acted when they are the actor of an effect of the evaluated contract revision or an earlier one. When whoever judged a required criterion `pass` or `fail`, by any method, also acted, the Evaluator MUST say so in that criterion's `limitations` ([section 13.2](conformance.md)). A record check reports a missing statement as a `schema_violation` at `/<i>/criteria/<k>/limitations` ([section 9.16](invariants.md)). A check that an agent runs on its own work is still evidence, but a reader needs to know whose.

There is no separate role or record for a judge. The Evaluator issues the evaluation, and `judged_by` says who judged what.

## 7.8 The subject judged

`subject` names the artifacts that were judged, so that a reader can tell whether what was accepted is what was delivered:

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `kind` | token | Yes | What the artifact is, such as `commit` or `build`. |
| `ref` | URI | Yes | Where it is. |
| `digest` | artifact digest | Yes | The digest of its content ([section 2.15](conventions.md)). |

- An Evaluator SHOULD state the subject whenever what it judged has a digest.
- Under `software-delivery/0.2`, the subject is required when a receipt the evaluation cites records a `commit` or `build` artifact. The rule applies when the contract, the evaluation or that receipt declares the profile. The subject then names the digest of at least one of those artifacts. Otherwise the record shows `evidence_missing` at `/<i>/subject` ([section 9.12](invariants.md)).

## 7.9 Action records in other formats

An action does not need an Enna receipt to count. When a payment system, an agent runtime or another company already records it in a format of its own, the evaluation refers to that record:

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `record` | external record | Yes | The record's format, address and digest ([section 2.17](conventions.md)). |
| `outcome` | enum | Yes | `succeeded`, `failed`, `denied`, `cancelled` or `unknown`, as the Evaluator read it from the record. |
| `finished_at` | timestamp | No | When the action finished. |

```jsonc
{
  "action_records": [
    {
      "record": {
        "format": "https://harborpine.example/formats/job-log/1",
        "ref": "https://jobs.harborpine.example/runs/4711/log.json",
        "digest": "sha256:c01ef83572fbe94be1e910879fa2c393ed9a146e1db3fbab6907d66c6f8c19f9",
        "media_type": "application/json"
      },
      "outcome": "succeeded",
      "finished_at": "2026-10-19T11:40:00Z"
    }
  ]
}
```

- `outcome` is the Evaluator's reading. An Evaluator that cannot tell from the record whether the action took effect MUST state `unknown`.
- A record can therefore be complete with a work contract and an evaluation alone, when every action is recorded elsewhere. It then shows what was wanted and what was accepted; what each action did, and by what authority, is only in the records it refers to.
- An action record is not a receipt. It is not part of the receipt chain, it uses none of a grant's count, and it adds nothing to the contract's cost.

## 7.10 Choosing among candidates

Several candidates can be produced for one contract, such as three versions of a page of which one will be used. Each gets an evaluation of its own, with its own `id` and a `subject` that names the candidate.

- At most one is accepted. A second evaluation accepted is `illegal_transition` at `/<i>/acceptance/decision` ([section 9.13](invariants.md)).
- Rejecting one candidate does not end the contract while an evaluation of another is pending. The contract is rejected when all of them are ([section 10.5](lifecycle.md)).

## 7.11 Example

The evaluator agent judged the experiment: the three automated criteria passed on test reports, Dana judged the preview usable, which the fourth criterion's `judged_by` records, and the adoption criterion stays `unknown` because its 30-day window starts only when a pilot client approves. The `subject` is the commit that was judged. Revision 1 of the evaluation was `pending`. In revision 2, shown here, Dana accepted the work as a technical preview. Business impact is still `unknown`.

```json
{
  "protocol_version": "0.2",
  "type": "evaluation_result",
  "id": "eval_brand_approvals",
  "revision": 2,
  "created_at": "2026-10-16T15:05:00Z",
  "scope": {
    "organization": "harborpine.example",
    "workspace": "internal",
    "project": "brand-approvals"
  },
  "profile": "software-delivery/0.2",
  "contract": {
    "id": "wc_brand_approvals",
    "revision": 1
  },
  "receipts": [
    {
      "id": "rcpt_branch",
      "digest": "sha256:fda832bab0256735be97ea9eaf74f684d570dde615254907066877b73e40cd3d"
    },
    {
      "id": "rcpt_lumen_read_denied",
      "digest": "sha256:0fa714694e309da34697ffb156162a18a802a566c342820a30119a99290e19a9"
    },
    {
      "id": "rcpt_commit",
      "digest": "sha256:a99dc66fc9697d62ad54553d741a6b7e39c30e9f48ead9bfc5f6c940eccb1f1f"
    },
    {
      "id": "rcpt_ci",
      "digest": "sha256:868431f4fcb4c8d0a9f667a98fe78b55beaef6608ac80a665cd8cbc99c07a344"
    },
    {
      "id": "rcpt_pull_request",
      "digest": "sha256:4bb2c6ae51babdadff34610f5eb0e93e576462e9dab9ee5abd8df4e5fb06eea1"
    },
    {
      "id": "rcpt_preview",
      "digest": "sha256:49bdbc683572cc72498437d178bde2a7314f5a05d436b66e70e35cc0e1a6f557"
    }
  ],
  "subject": [
    {
      "kind": "commit",
      "ref": "https://git.harborpine.example/collab-app/commit/9c1185a5c5e9fc54612808977ee8f548b2258d31",
      "digest": "sha1:9c1185a5c5e9fc54612808977ee8f548b2258d31"
    }
  ],
  "evaluator": {
    "principal": {
      "kind": "agent",
      "id": "https://agents.harborpine.example/evaluator",
      "display": "Evaluator agent"
    },
    "name": "harborpine-evaluator",
    "version": "0.1.0"
  },
  "execution": {
    "status": "complete"
  },
  "criteria": [
    {
      "criterion_id": "AC-1",
      "result": "pass",
      "method": "automated_check",
      "evidence": [
        {
          "kind": "test_report",
          "ref": "https://ci.harborpine.example/collab-app/runs/812/approval-gate.json",
          "digest": "sha256:97ab49ed582226109b4f03bf24a7a457ef7afc80e169700fe96fcd6205125965",
          "summary": "Unapproved publishing is blocked.",
          "counts": {
            "passed": 18,
            "failed": 0
          }
        }
      ]
    },
    {
      "criterion_id": "AC-2",
      "result": "pass",
      "method": "automated_check",
      "evidence": [
        {
          "kind": "test_report",
          "ref": "https://ci.harborpine.example/collab-app/runs/812/approval-records.json",
          "digest": "sha256:0d85ea6c0293a60fa7a8dd6bdad6ac999f883285179a4b1900e892872dbfc916",
          "summary": "Each approval is recorded.",
          "counts": {
            "passed": 9,
            "failed": 0
          }
        }
      ]
    },
    {
      "criterion_id": "AC-3",
      "result": "pass",
      "method": "automated_check",
      "evidence": [
        {
          "kind": "test_report",
          "ref": "https://ci.harborpine.example/collab-app/runs/812/tenant-isolation.json",
          "digest": "sha256:b154122e627f8df5df4ea965aba0ebff8ee3f3e09d906428950108300233b97a",
          "summary": "No cross-workspace reads.",
          "counts": {
            "passed": 24,
            "failed": 0,
            "skipped": 1
          }
        }
      ],
      "limitations": [
        "One cross-region case is skipped in the preview environment."
      ]
    },
    {
      "criterion_id": "AC-4",
      "result": "pass",
      "method": "human_judgment",
      "judged_by": {
        "kind": "person",
        "id": "dana.whitfield",
        "issuer": "https://id.harborpine.example",
        "display": "Dana Whitfield"
      },
      "evidence": [
        {
          "kind": "review",
          "ref": "https://git.harborpine.example/collab-app/pull/318#review-1",
          "digest": "sha256:71c43f40b31947dbf52e012b1a31e991368a27bc880aafcd43dce397901b278a",
          "summary": "Dana tried the preview and found the flow usable."
        }
      ]
    },
    {
      "criterion_id": "AC-5",
      "result": "unknown",
      "method": "measurement_window",
      "evidence": [],
      "limitations": [
        "The 30-day window starts only when a pilot client approves."
      ]
    }
  ],
  "technical_result": "pass",
  "acceptance": {
    "decision": "accepted",
    "by": {
      "kind": "person",
      "id": "dana.whitfield",
      "issuer": "https://id.harborpine.example",
      "display": "Dana Whitfield"
    },
    "at": "2026-10-16T15:00:00Z",
    "scope": "technical_preview",
    "notes": "Accepted as a technical preview. Nothing goes to production."
  },
  "business_impact": {
    "status": "unknown",
    "notes": "Pilot adoption has not been measured; the window starts on pilot approval."
  },
  "limitations": [
    "A passing test suite is not evidence of customer value."
  ],
  "revision_author": {
    "kind": "person",
    "id": "dana.whitfield",
    "issuer": "https://id.harborpine.example",
    "display": "Dana Whitfield"
  },
  "change_summary": "Recorded the owner's acceptance of the technical preview."
}
```
