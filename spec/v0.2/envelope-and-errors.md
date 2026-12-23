---
title: Envelope and errors
description: The envelope that carries objects between parties, the order of validation, the error response format and the full catalog of error codes with their JSON Pointer paths.
order: 8
status: normative
---

# Envelope and errors

## 8.1 Envelope

An envelope (`envelope`) carries one or more Enna objects from one party to another. Its schema is `envelope.schema.json`.

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `protocol_version` | `"0.2"` | Yes | The version of this specification. |
| `type` | `"envelope"` | Yes | |
| `id` | identifier (`env_`) | Yes | |
| `sent_at` | timestamp | Yes | When the envelope was sent. |
| `sender` | principal reference | Yes | Who sent it. |
| `recipient` | principal reference | Yes | Who it is for. |
| `correlation` | object | No | `correlation_id` (text), required: the piece of work the envelope belongs to. `in_reply_to` (an envelope identifier), optional. |
| `objects` | array, at least one | Yes | The objects carried. Each is one of the five objects. |
| `extensions` | object | No | Extension data ([section 2.12](conventions.md)). An unsupported critical extension is `unsupported_critical_extension`. |

- The envelope is closed, like the five objects ([section 2.13](conventions.md)).
- A Consumer validates each carried object on its own, as [8.2](envelope-and-errors.md) describes, and reports its errors under `/objects/<index>`.
- An envelope assumes an open world. Its objects may refer to objects it does not carry, and it need not hold a complete record. The cross-object invariants of [section 9](invariants.md) apply when a party checks a complete record, not to each envelope.
- A Consumer accepts an envelope of at least 16 MiB and 10,000 objects ([section 2.19](conventions.md)).
- `sender` and `recipient` are claims. The transport authenticates the parties ([section 15](relationships-and-mappings.md)), and an object's authority comes from its records and their checks, never from the envelope that carried it.

The evaluator agent sends the pending evaluation to the owner:

```json
{
  "protocol_version": "0.2",
  "type": "envelope",
  "id": "env_brand_approvals_evaluation",
  "sent_at": "2026-10-14T10:01:00Z",
  "sender": {
    "kind": "agent",
    "id": "https://agents.harborpine.example/evaluator",
    "display": "Evaluator agent"
  },
  "recipient": {
    "kind": "person",
    "id": "dana.whitfield",
    "issuer": "https://id.harborpine.example",
    "display": "Dana Whitfield"
  },
  "correlation": {
    "correlation_id": "brand-approvals",
    "in_reply_to": "env_brand_approvals_handoff"
  },
  "objects": [
    {
      "protocol_version": "0.2",
      "type": "evaluation_result",
      "id": "eval_brand_approvals",
      "revision": 1,
      "created_at": "2026-10-14T10:00:00Z",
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
        "decision": "pending"
      },
      "business_impact": {
        "status": "unknown",
        "notes": "Pilot adoption has not been measured; the window starts on pilot approval."
      },
      "limitations": [
        "A passing test suite is not evidence of customer value."
      ]
    }
  ]
}
```

## 8.2 Order of validation

A Consumer validates a single object in this order, and stops at the first step that finds an error:

1. **Decoding.** Strict UTF-8 JSON, with no byte order mark, no lone surrogate in a string or a member name and no duplicate member names (`invalid_json`, `duplicate_member`; [section 2.1](conventions.md)).
2. **Shape.** The document is a JSON object (otherwise `schema_violation` at `""`).
3. **Version.** A `protocol_version` that is a string other than `"0.2"` is `unsupported_version` at `/protocol_version`, and nothing else is reported.
4. **Type.** `type` is one of the five object types (otherwise `schema_violation` at `/type`).
5. **Schema.** The object's schema: types, formats, patterns, enumerations, required and forbidden members, and closed objects (`schema_violation`, `unknown_member`).
6. **Profile.** If the object names a profile the Consumer knows, the profile's schema (`schema_violation`).
7. **Object rules.** All of these, reported together: unsupported critical extensions (`unsupported_critical_extension`); repeated identifiers within a list (`schema_violation`); for a contract, a cancellation by someone other than the owner or the requester (`schema_violation` at `/cancellation/by`; [section 3.8](work-contract.md)); for an evaluation, a `pass` or `fail` without evidence, a `pass` on a report in which nothing passed, a `pass` that leaves failures unexplained (each `evidence_missing`; [section 7.2](evaluation-result.md)) and a decided acceptance in revision 1 (`acceptance_premature`); for a receipt, a time earlier than the one before it (`schema_violation` at the later time; [section 6.3](execution-receipt.md)).

An envelope is checked by decoding, shape and version first; then its own schema, its own critical extensions once its schema passes, and each carried object (steps 2 to 7) are checked, and all of their errors are reported together. A record (bundle) is decoded as one document, then checked object by object, and only when every object is valid on its own are the cross-object invariants checked ([section 9.1](invariants.md)). A discovery document is checked by decoding, shape, version and its schema, then by its critical extensions and the rules of [section 12](discovery.md), reported together. The payload of a signed statement is checked as [section 2.18](conventions.md) describes. A revocation status is checked by decoding, shape, version and its schema, then by the rules of [section 5.5](authority-binding.md).

Refusing early is deliberate: a document with the wrong version or the wrong shape is refused before any expensive or visible work is done for it.

## 8.3 Error response

An error response is a JSON object shaped like an OAuth error response (RFC 6749, section 5.2), with an `error` and an optional `error_description`, and with JSON Pointer details added. Its schema is `error.schema.json`.

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `error` | enum | Yes | The kind of failure: `invalid_object`, `invalid_bundle`, `denied`, `unsupported_version` or `conflict`. |
| `error_description` | text | No | A sentence for people to read. |
| `details` | array | Yes | Each entry has a `code` from the catalog ([8.4](envelope-and-errors.md)), a `path` and a `message`, all required. |

| `error` | Used when |
| --- | --- |
| `invalid_object` | A single object, an envelope, a discovery document, a signed statement or a revocation status failed validation. |
| `invalid_bundle` | A record failed validation as a whole, whether one of its objects is invalid on its own or the record breaks a cross-object invariant. |
| `denied` | An Enforcement point refused an action. The details are the decision's reasons, each with a path into the receipt that records the refusal. |
| `unsupported_version` | The document's `protocol_version` is not supported. The details hold that one `unsupported_version` entry. |
| `conflict` | The request conflicts with what is recorded: an object revision was submitted again with other content. The details hold one `revision_conflict` entry, at `/revision`, or at `/id` for a receipt or an envelope, which has none. |

Rules for details:

- `path` is an RFC 6901 JSON Pointer in its JSON string form, not the URI fragment form: `""` is the whole document, and `~` and `/` inside a member name are escaped as `~0` and `~1`. It points into the document that was validated: into the object itself, under `/objects/<index>` for an envelope, and under `/<index>` for a record, where `<index>` is the object's position in the record.
- A path points at the member the problem is about: a missing member's path is where it should be, an unknown member's path is that member.
- `message` is for people. It is not stable, and a Consumer MUST NOT parse it or depend on its wording.
- A Consumer that emits an error response SHOULD report each (code, path) pair once, and SHOULD sort the details by `path`, then by `code`, comparing strings by UTF-16 code units. The reference implementation always does both, so that the same input gives the same error list everywhere. Paths sort as strings, so `/10/action` comes before `/2/grants/0`.

This specification defines no HTTP endpoints. It names a status code in two cases only, for any party that receives Enna documents over HTTP:

| Status | When | Body |
| --- | --- | --- |
| 409 | An object with the same `type`, `id` and, where it has one, `revision` as one already held arrives with other content ([section 2.5](conventions.md)). An identical one succeeds and changes nothing. | `error` `conflict`, code `revision_conflict` |
| 413 | A document is larger than the receiver accepts ([section 2.19](conventions.md)). | None defined |

Errors of the transport stay with the transport: OAuth's `WWW-Authenticate` challenges, MCP's own authorization errors, A2A's errors. A party that limits request rates answers HTTP 429 with `Retry-After`; [section 11.4](execution-semantics.md) states how long the caller waits.

A misspelled member:

```json
{
  "error": "invalid_object",
  "error_description": "One or more objects failed validation.",
  "details": [
    {
      "code": "unknown_member",
      "path": "/objectiv",
      "message": "is not defined"
    }
  ]
}
```

A document from a later version:

```json
{
  "error": "unsupported_version",
  "error_description": "The protocol version is not supported.",
  "details": [
    {
      "code": "unsupported_version",
      "path": "/protocol_version",
      "message": "version 0.3 is not supported"
    }
  ]
}
```

A contract revision submitted a second time with another summary:

```json
{
  "error": "conflict",
  "error_description": "The request conflicts with what is recorded.",
  "details": [
    {
      "code": "revision_conflict",
      "path": "/revision",
      "message": "revision 1 is already recorded with other content"
    }
  ]
}
```

A record in which a commit landed in a client workspace that no grant names:

```json
{
  "error": "invalid_bundle",
  "error_description": "The bundle breaks a cross-object invariant.",
  "details": [
    {
      "code": "authority_insufficient",
      "path": "/5/action",
      "message": "no grant covers this action"
    },
    {
      "code": "tenant_mismatch",
      "path": "/5/action/resource/scope",
      "message": "outside the contract's tenant"
    }
  ]
}
```

An Enforcement point refusing a read in a workspace no grant names:

```json
{
  "error": "denied",
  "error_description": "The action was denied.",
  "details": [
    {
      "code": "authority_insufficient",
      "path": "/action",
      "message": "no grant covers this action"
    },
    {
      "code": "tenant_mismatch",
      "path": "/action/resource/scope",
      "message": "no grant names the lumen-beverages workspace"
    }
  ]
}
```

## 8.4 Error catalog

Detail codes are flat snake_case words from one catalog. A code is stable within 0.x and is never reused for another meaning. A later version may add codes. The schemas list the catalog in `common.schema.json` (`error_code`), and execution receipts use the same codes as decision reasons ([section 6.3](execution-receipt.md)).

In the "Raised at" column, `<i>` is an object's index in a record, `<k>` and `<j>` are indexes within a list, and paths without `<i>` belong to a single object or document.

### Shape and versions

| Code | Meaning | Raised at |
| --- | --- | --- |
| `invalid_json` | The document is not well-formed UTF-8 JSON, or a string in it holds a lone surrogate. | `""` |
| `duplicate_member` | An object has two members with the same name. | The first member, in text order, whose name repeats an earlier one |
| `schema_violation` | A value does not match its schema: a missing member, a wrong type, format, pattern or enumeration value, a `null`, a member that must be absent, or a repeated identifier. Also a record that is not an array, that holds no contract or more than one, or that holds an object twice, and a member that the record check's assurance level requires ([section 9.16](invariants.md)). | The member concerned; `/type`; `""`; `/<i>/type` for another contract; `/<i>/id` for an object that appears twice |
| `unknown_member` | A closed object carries a member its schema does not define. | The unknown member |
| `unsupported_version` | The `protocol_version` is not one this Consumer supports. | `/protocol_version`; `/poppy/poppy_json` when the linked `poppy.json` of the Personal Agent Protocol (Poppy) lists other Enna versions only ([section 12.5](discovery.md)) |
| `unsupported_profile` | The object follows a profile this Enforcement point does not know, so it cannot enforce the profile's rules ([section 2.14](conventions.md)). | `/profile` of the contract, or of the binding an action would run under |
| `timestamp_in_future` | A record states that something happened later than the current time, beyond the tolerance the checker allows ([section 2.7](conventions.md)). | The timestamp ([section 9.15](invariants.md)) |

### References and scope

| Code | Meaning | Raised at |
| --- | --- | --- |
| `reference_unresolved` | A reference names an object or link that is not present, or a revocation status gives no answer that can be relied on. | `/<i>/contract`, `/<i>/authority`, `/<i>/context`, `/<i>/delegation/parent`, `/<i>/receipts/<j>`; `/poppy` and `/poppy/poppy_json` in discovery; `/valid_until` and `/subject/id` of a revocation status ([section 5.5](authority-binding.md)) |
| `revision_mismatch` | A reference names a revision other than the one present, or revisions that must match differ. | `/<i>/contract`, `/<i>/authority`, `/<i>/context`, `/<i>/delegation/parent`, `/<i>/receipts/<j>` |
| `revision_conflict` | An object revision was submitted again with other content, or two contract revisions offer other terms under one revision of a Poppy operation. | `/revision` of the object submitted, or `/id` when it has no revision ([section 2.5](conventions.md)); `/<i>/extensions/poppy/revision` ([section 9.5](invariants.md)) |
| `tenant_mismatch` | A scope lies outside the contract's organization and workspace, and no approved grant names that workspace, or another organization grants. | `/<i>/scope`, `/<i>/grantor/organization`, `/<i>/grants/<k>/resource/scope`, `/<i>/action/resource/scope` |

### Money and limits

| Code | Meaning | Raised at |
| --- | --- | --- |
| `currency_mismatch` | Two amounts that must be compared or added are in different currencies. | `/<i>/grants/<k>/limits/cost`, `/<i>/cost`, `/<i>/policy/sod_threshold` |
| `limit_exceeded` | A cost or a count exceeds its limit. | `/<i>/grants/<k>/limits/cost`, `/<i>/cost`, `/<i>/action` |

### Approvals

| Code | Meaning | Raised at |
| --- | --- | --- |
| `approval_missing` | No valid approval covers the action. | `/<i>/authority` |
| `approval_expired` | The approval had expired when the action started. | `/<i>/authority` |
| `approval_revoked` | The approval was revoked before the action started. | `/<i>/authority` |
| `approval_stale` | The approval covers another contract revision, another version of the binding, or other terms than the Poppy operation revision the contract mirrors. | `/<i>/approvals/<k>/covers/contract`, `/<i>/approvals/<k>/covers/binding_digest`, `/<i>/approvals/<k>/external`, `/<i>/authority` |
| `approval_denied` | An approver in scope denied the authority. | `/<i>/authority` |
| `approver_out_of_scope` | The approver may not approve this contract, or does not hold, by the contract's assignment, the role the grant requires. | `/<i>/approvals/<k>/approver`, `/<i>/authority` |
| `separation_of_duties` | At the Controlled level and above, a grant that is over the declared threshold, or irreversible, has no approval from someone other than the requester. | `/<i>/grants/<k>` |
| `quorum_not_met` | Fewer distinct people gave a valid approval for the action than its grant's `min_approvals` requires. | `/<i>/authority` |

### Authority

| Code | Meaning | Raised at |
| --- | --- | --- |
| `authority_expired` | The action falls outside the authority's `valid_from` to `expires_at` window. | `/<i>/started_at` |
| `authority_revoked` | The authority, or a binding it was delegated from, was revoked before the action started. | `/<i>/authority` |
| `authority_insufficient` | No grant covers the action, its resource and its payload, the agent that acted is not the binding's grantee, or the agent that delegated is not the parent's grantee. | `/<i>/action`, `/<i>/actor/principal`, `/<i>/delegation/delegated_by` |
| `subdelegation_forbidden` | The parent authority forbids further delegation, or the delegation is deeper than its parent allows. | `/<i>/delegation/parent`, `/<i>/delegation/depth` |
| `attenuation_violated` | Delegated authority is broader than its parent: another action, a wider resource, higher limits, fewer conditions, another payload, a lower quorum, an irreversible grant that no longer says so, a higher separation-of-duties threshold, a longer window or a wrong depth. | `/<i>/grants/<k>`, `/<i>/delegation/depth`, `/<i>/delegation/max_depth`, `/<i>/valid_from`, `/<i>/expires_at`, `/<i>/policy/sod_threshold` |

### Context

| Code | Meaning | Raised at |
| --- | --- | --- |
| `context_stale` | A context item was stale, or of unknown age, when an action that used it started. | `/<i>/context` |
| `context_out_of_scope` | A context item lies outside the tenant boundary, or an action cites context that neither the contract nor its own binding reaches. | `/<i>/items/<k>/scope`; `/<i>/context` of the action |

### Execution and integrity

| Code | Meaning | Raised at |
| --- | --- | --- |
| `idempotency_conflict` | An idempotency key was reused for another action, resource or payload, an action took effect twice under one key, or a replay names a key that no action used. | `/<i>/action/name`, `/<i>/action/resource`, `/<i>/action/payload_digest`, `/<i>/action/idempotency_key` |
| `illegal_transition` | The lifecycle does not allow this event in this state, such as an effect after a cancellation, a second acceptance, or a contract revision after a rejection or while an action's outcome is unknown. Also a refused action's reason when the contract is neither `authorized` nor `executing` ([section 11.1](execution-semantics.md)). | `/<i>/created_at`, `/<i>/started_at`, `/<i>/cancellation`, `/<i>/cancellation/by`, `/<i>/acceptance/decision` ([section 9.13](invariants.md), [section 9.17](invariants.md)); `""` when raised by the lifecycle, not by a document ([section 10](lifecycle.md)) |
| `digest_mismatch` | A digest does not match the content it covers. | `/<i>/integrity/digest`, `/<i>/receipts/<j>`, `/<i>/action_records/<j>/record/digest` |
| `chain_broken` | The receipt chain is missing a link, forks, runs backwards in time, or goes back to an earlier contract revision. | `/<i>/integrity`, `/<i>/integrity/previous_digest` |
| `signature_invalid` | A signature does not verify, uses a refused algorithm or header, was made with a key that speaks for another principal, or covers another statement. | `""` of the signed statement ([section 2.18](conventions.md)) |

### Evaluation and acceptance

| Code | Meaning | Raised at |
| --- | --- | --- |
| `evidence_missing` | A required criterion is not evaluated, a pass or a fail carries no evidence, a pass rests on a report in which nothing passed or leaves its failures unexplained, or the subject the profile requires is missing. | `/criteria/<k>/evidence`, `/criteria/<k>/evidence/<j>/counts/passed` and `/criteria/<k>/limitations`, each under `/<i>` in a record; `/<i>/criteria`; `/<i>/subject` |
| `criterion_unknown` | The evaluation names a criterion the contract does not define. | `/<i>/criteria/<k>/criterion_id` |
| `technical_result_mismatch` | `technical_result` differs from the result derived from the required criteria. | `/<i>/technical_result` |
| `acceptance_premature` | Acceptance was decided before execution and evaluation finished (while an action's final outcome was unknown, cited or not, before an effect or a recorded action ended, or before the evaluation existed), for work with no effect and no succeeded action record, or in the evaluation's first revision. | `/acceptance/decision`, and `/<i>/acceptance/decision` in a record; `/<i>/acceptance` |
| `acceptance_not_owner` | Acceptance came from someone other than the contract's owner, an acceptor the contract names, or the owner's delegate. | `/<i>/acceptance/by` |

### Extensions

| Code | Meaning | Raised at |
| --- | --- | --- |
| `unsupported_critical_extension` | The object, envelope or discovery document carries a critical extension this Consumer does not support. In an authority binding every extension counts as critical. | `/extensions/<name>` |

### Discovery

| Code | Meaning | Raised at |
| --- | --- | --- |
| `domain_mismatch` | `organization.domain` is not the host that served the document at the well-known path, or a linked document names another domain. | `/organization/domain`, `/poppy/poppy_json` |
| `issuer_mismatch` | The issuer metadata does not name `auth.issuer` exactly, or its `enna_domains` omits the domain. | `/auth/issuer` |

### Codes that may block a contract

A contract is blocked for a business reason, never for a transport failure ([section 10.4](lifecycle.md)). These codes are the reasons a contract may be blocked for: `approval_missing`, `approval_expired`, `approval_revoked`, `approval_stale`, `approval_denied`, `approver_out_of_scope`, `separation_of_duties`, `quorum_not_met`, `authority_expired`, `authority_revoked`, `authority_insufficient`, `subdelegation_forbidden`, `attenuation_violated`, `context_stale`, `context_out_of_scope`, `tenant_mismatch`, `limit_exceeded` and `currency_mismatch`.
