---
title: Relationships and mappings
description: How Enna relates to the Personal Agent Protocol (Poppy), MCP, A2A, OAuth, AuthZEN, in-toto, SCITT, AAuth, AP2, TRACE, agent action capsules, W3C PROV, OpenTelemetry and WIMSE, with what each mapping carries over, what it does not and which side is ahead.
order: 15
status: normative
---

# Relationships and mappings

Enna proposes portable business semantics and mappings to existing standards. It does not replace transports, discovery mechanisms, authentication, authorization systems or telemetry; it describes the business work that travels through them. This section says, for each standard, where the boundary lies and how the two map.

Every mapping carries one of two labels:

- **Implemented and tested**: the reference implementation, in the project's private build repository, implements the mapping as code in `@enna/protocol` and tests it against the version named. Only two mappings carry this label: the data mappings to and from operations and approvals of the Personal Agent Protocol (Poppy) 1.0, and the mapping of business states to A2A 1.0 task states. Neither has been run against another party's implementation.
- **Proposed**: a design for discussion. None of these has been tested with an implementation, and no interoperability is claimed.

Every mapping is optional. An implementation conforms without using any of them, except where [section 13.2](conformance.md) asks for one at the Assured level.

| Standard | Version (checked 2026-12-22) | Mapping | Status |
| --- | --- | --- | --- |
| Personal Agent Protocol (Poppy) | 1.0; operations extension version 3 | Operation to and from a contract revision; a Poppy approval to an Enna approval; the discovery link ([15.1](relationships-and-mappings.md)) | Implemented and tested |
| A2A | Protocol 1.0 (releases v1.0.0 and v1.0.1) | Business states to and from task states ([15.3](relationships-and-mappings.md)) | Implemented and tested |
| A2A | Protocol 1.0 | Enna objects as data parts under an extension URI ([15.3](relationships-and-mappings.md)) | Proposed |
| MCP | 2026-07-28 | Enna objects in tool results; acting tools gated by authority ([15.2](relationships-and-mappings.md)) | Proposed |
| OAuth resource indicators; rich authorization requests | RFC 8707; RFC 9396 | Audiences of the tokens behind a binding; grants as `authorization_details` ([15.4](relationships-and-mappings.md)) | Proposed |
| OAuth token exchange | RFC 8693 | Delegation hops and actor chains ([15.5](relationships-and-mappings.md)) | Proposed |
| AuthZEN Authorization API | 1.0, OpenID Final Specification | The gate's decision as an evaluation request ([15.6](relationships-and-mappings.md)) | Proposed |
| in-toto, DSSE, SLSA | Statement v1 (framework release v1.2.0), DSSE v1.0.2, SLSA v1.2 | Receipt attestations ([15.7](relationships-and-mappings.md)) | Proposed |
| W3C PROV-O; W3C Trace Context; OpenTelemetry GenAI conventions | Recommendation of 2013-04-30; Level 1, Recommendation of 2021-11-23; v0.1.0, in Development status | Records as provenance; span attributes for actions ([15.8](relationships-and-mappings.md)) | Proposed |
| AAuth Protocol | 1.0, draft 00 of 2026-12-06 | Missions, and reports of actions ([15.11](relationships-and-mappings.md)) | Proposed |
| Agent Payments Protocol (AP2) | v0.2.0 | Mandates and payment receipts ([15.12](relationships-and-mappings.md)) | Proposed |
| Agent Action Capsule | draft-mih-scitt-agent-action-capsule-07 | Capsules as action records ([15.13](relationships-and-mappings.md)) | Proposed |
| TRACE | v0.2, draft | Trust Records as action records ([15.14](relationships-and-mappings.md)) | Proposed |
| SCITT | RFC 9943, RFC 9942 | An independent anchor for signed statements ([15.15](relationships-and-mappings.md)) | Proposed |
| MCP Enterprise-Managed Authorization; ID-JAG | Stable extension; draft-ietf-oauth-identity-assertion-authz-grant-06 | The credential behind a binding ([15.16](relationships-and-mappings.md)) | Proposed |
| OAuth actor profile; identity chaining across domains | draft-ietf-oauth-actor-profile-00; RFC 10092 | The chain of agents in a token and in bindings ([15.17](relationships-and-mappings.md)) | Proposed |
| WIMSE AI agent authentication and authorization | draft-ietf-wimse-aims-01 | Its minimum audit fields ([15.18](relationships-and-mappings.md)) | Proposed |

## 15.1 Poppy: an optional bridge

Sources: Poppy 1.0, published 2026-11-14 (personalagentprotocol.org/docs/1.0/spec), and version 3 of its operations extension (personalagentprotocol.org/docs/1.0/extensions/operations), read on 2026-12-22. The field shapes below come from its field tables.

Poppy covers one person's agent working with one company. Enna covers the work inside and between organizations. They meet when a person's agent asks a business for something that the business carries out with Enna, and this bridge says how the two then fit together. It is optional: an implementation that never meets a personal agent ignores it, and no rule elsewhere in this specification depends on it.

### What the bridge maps

| Poppy | Enna |
| --- | --- |
| `poppy.json` | `enna.json`, linked both ways ([section 12.5](discovery.md)) |
| A User, known by the User ID the agent assigned for this company | The contract's `requester` |
| An operation: terms the business offers for approval | A work contract revision, with the `poppy` extension ([section 3.7](work-contract.md)) |
| An approval of one revision of an operation | An approval in an authority binding, with `external` ([section 5.3](authority-binding.md)) |
| Scopes on an access token | The outer limit of the grants derived from the request |

A Poppy operation has no lifecycle and carries no result: the business answers the approved request as it would have answered it without the approval step. Enna's lifecycle and receipts therefore stay on the business's side, and nothing is reported back through the operation.

### The bridge, step by step

1. **Discovery.** The business publishes `poppy.json` and `enna.json`, linked both ways ([section 12.5](discovery.md)). The agent may ignore the Enna entry; nothing about Enna is asked of it.
2. **Session and sign-in.** Unchanged Poppy.
3. **Intake.** The request arrives on any Poppy interface: a conversation, an API, an MCP tool or the website.
4. **Contract.** The business issues a work contract revision. Its requester is a person reference whose `id` is the User ID and whose `issuer` is the agent's `client_id`. The account the session is signed in to, when there is one, goes in the `poppy` extension's `account`. The owner is on the business side.
5. **Offer.** The business refuses the request for now with an operation: at an API, HTTP 403 with the error `approval_required` and the operation in the body. The operation's `operation_id`, `revision`, `terms` and `expires_at` are those of the contract's `poppy` extension, and its `summary` is the contract's. A later contract revision that the person must approve again is offered under a new Poppy revision. One that changes only the business's own work keeps the Poppy revision, with the same terms and the same `expires_at`, and is not offered again ([section 3.7](work-contract.md)).
6. **Approval.** The agent sends the same request again with an approval of that revision. The business records it in the authority binding as an approval with `external`, always `asserted` (the field mappings are below). It counts only when its approver is the contract's requester, and only for grants inside the contract's own scope: a customer's word never reaches another customer's workspace ([section 5.4](authority-binding.md)). When a later contract revision keeps the Poppy revision, the person is not asked again. The business records the approval they already gave in the binding of the new revision: a new entry with its own `id`, the `covers` of that binding, and the same `external`, `decided_at` and `expires_at`. An approval that names another operation or another revision than the contract mirrors is `approval_stale` ([section 9.5](invariants.md)).
7. **The business's own approval.** At the Controlled level and above, separation of duties applies ([section 9.6](invariants.md)). The person's approval is the requester's own, so every grant over the threshold, without a cost limit, or marked `irreversible` also needs a current approval in scope from someone else. Poppy has no answer that means "waiting for the business", so a business that needs its own approver is best placed to have that approval ready before it makes the offer.
8. **Authority.** The business's agents receive authority bindings derived at the edge from the verified request. A derived binding MUST NOT be broader than the scopes of the access token the request carried. It never carries the token: a `credential_refs` entry of the kind `poppy_account` names the account.
9. **Execution.** An Enforcement point that performs an action for a Poppy operation MUST set `trace.transport.poppy_operation_id` to the operation's `operation_id` on every receipt of that action, and MUST NOT set it on receipts of other work.
10. **Retries.** Poppy requires that an approved operation is performed at most once, and that a business still performing it, or not knowing whether it took effect, answers HTTP 503 with `Retry-After` rather than report a failure. That is Enna's `unknown` outcome ([section 11.3](execution-semantics.md)). A business SHOULD derive the action's idempotency key from the `operation_id`, so that a repeated request meets the same key.
11. **Sign-out.** When the person signs out, an Enforcement point MUST stop relying on authority derived from the session, except the authority an approved operation needs to finish that operation and nothing else.
12. **Declining.** A business may decline an approval, with HTTP 403 and the error `approval_declined`. When an action had been asked for, the refusal is a receipt whose decision is `deny`, and the contract moves on as [section 10](lifecycle.md) says.

The data mappings are implemented in `@enna/protocol` as `contractFromPoppyOperation`, `poppyOperationFromContract` and `approvalFromPoppy`. They are tested for round trips (operation to contract to operation) and for the refusals below. The reference implementation has no Poppy client or server, and makes no Poppy requests.

### Field mappings

| Poppy operation | Work contract revision |
| --- | --- |
| `operation_id` | `extensions.poppy.operation_id` |
| `revision` | `extensions.poppy.revision`, an opaque string. The contract's own `revision` is a number and may run ahead of it ([section 3.7](work-contract.md)) |
| `summary` | `summary`. Poppy makes it optional and Enna requires it, so the business supplies one when the operation has none |
| `terms` | `extensions.poppy.terms` |
| `expires_at` | `extensions.poppy.expires_at`, converted to UTC with `Z` |
| (The User ID and the agent's `client_id`) | `requester`: `kind` `person`, `id` the User ID, `issuer` the `client_id` |
| (The signed-in account) | `extensions.poppy.account` |

Everything else in the contract, such as the owner, objective, criteria and limits, comes from the business, since an operation does not carry it.

| Poppy approval | Enna approval |
| --- | --- |
| `operation_id` | `external.operation_id` |
| `revision` | `external.revision`; `covers.contract.revision` is the revision of the contract that mirrors it |
| `approver` | `external.approver`, and `method`: `user` gives `poppy_approval`, `agent` gives `standing` |
| `approved_at`, in Unix seconds | `external.approved_at` and `decided_at`, as a timestamp. When it is absent, later than the time the business received the approval, or a number that no timestamp can hold, `decided_at` is the time of receipt and `external.approved_at` is left out |
| `reference` | `external.reference` |
| `input_type` | Not carried |
| (The operation's `expires_at`) | `expires_at` |
| (The contract's requester) | `approver`, with `approver_role` `requester` unless the business names another role |
| (The binding) | `covers.binding_digest` |
| | `assurance` `asserted`, `decision` `approved` |

An approval by the agent rests on an instruction the person gave it earlier. Enna records it as `standing`, never as the person's own decision, so it does not authorize a production deploy under the software-delivery profile ([section 14.4](software-delivery-profile.md)).

The mapping refuses an approval of another operation (`reference_unresolved`), an approval of another revision than the one the contract mirrors (`approval_stale`), an approval received after the operation's `expires_at` (`approval_expired`), and a contract whose requester is not a person (`approver_out_of_scope`).

### Example: a paid customer who cannot get in

An admin at Kestrel Media tells their personal agent that they paid but cannot get into their workspace. This example is illustrative: it shows the shapes of the mapping, not an exchange with a real Poppy implementation. The agent asks Harbor & Pine's API to restore the workspace, and Harbor & Pine answers with an operation:

```jsonc
{
  // Business to agent: HTTP 403. Nothing has been done yet.
  "error": "approval_required",
  "operation": {
    "operation_id": "op_kestrel_restore",
    "revision": "1792515600-k3Jd9Qx2mW8v",
    "summary": "Restore access to the Kestrel Media workspace on the paid plan by re-running provisioning. No charge.",
    "terms": { "workspace": "kestrel-media", "charge": { "currency": "USD", "amount": "0.00" } },
    "expires_at": "2026-10-20T13:00:00-04:00"
  }
}
```

The contract revision behind it, with the requester as Poppy identifies them and the operation in the `poppy` extension:

```json
{
  "protocol_version": "0.2",
  "type": "work_contract",
  "id": "wc_kestrel_access",
  "revision": 1,
  "revision_author": {
    "kind": "person",
    "id": "theo.okafor",
    "issuer": "https://id.harborpine.example",
    "display": "Theo Okafor"
  },
  "created_at": "2026-10-18T09:00:00Z",
  "scope": {
    "organization": "harborpine.example",
    "workspace": "kestrel-media"
  },
  "summary": "Restore access to the Kestrel Media workspace on the paid plan by re-running provisioning. No charge.",
  "requester": {
    "kind": "person",
    "id": "u_8f3a2c91",
    "issuer": "https://pa.example/agent"
  },
  "owner": {
    "kind": "person",
    "id": "theo.okafor",
    "issuer": "https://id.harborpine.example",
    "display": "Theo Okafor"
  },
  "objective": {
    "outcome": "The Kestrel Media admin can use the workspace they paid for."
  },
  "criteria": [
    {
      "id": "AC-1",
      "statement": "The admin can sign in to the sandbox workspace.",
      "required": true,
      "method": "automated_check"
    }
  ],
  "limits": {
    "cost": {
      "currency": "USD",
      "amount": "0.00"
    },
    "risk": {
      "max_level": "low"
    }
  },
  "extensions": {
    "poppy": {
      "version": "1",
      "operation_id": "op_kestrel_restore",
      "revision": "1792515600-k3Jd9Qx2mW8v",
      "terms": {
        "workspace": "kestrel-media",
        "charge": {
          "currency": "USD",
          "amount": "0.00"
        }
      },
      "expires_at": "2026-10-20T17:00:00Z",
      "account": "acct_kestrel_admin"
    }
  }
}
```

The agent shows the User the summary, the User approves, and the agent sends the same request again with the approval in a header:

```text
Poppy-Approval: operation_id="op_kestrel_restore", revision="1792515600-k3Jd9Qx2mW8v", approver="user", approved_at=1792333800
```

The business records it as an asserted approval in the support agent's binding, with its time as a timestamp and the operation's expiry, beside the owner's own approval, which the Controlled level requires. With the receipt below, the three objects are a record that holds at the Controlled level:

```json
{
  "protocol_version": "0.2",
  "type": "authority_binding",
  "id": "auth_support_kestrel",
  "revision": 1,
  "revision_author": {
    "kind": "person",
    "id": "theo.okafor",
    "issuer": "https://id.harborpine.example",
    "display": "Theo Okafor"
  },
  "created_at": "2026-10-18T14:31:00Z",
  "scope": {
    "organization": "harborpine.example",
    "workspace": "kestrel-media"
  },
  "contract": {
    "id": "wc_kestrel_access",
    "revision": 1
  },
  "grantor": {
    "organization": "harborpine.example",
    "person": {
      "kind": "person",
      "id": "theo.okafor",
      "issuer": "https://id.harborpine.example",
      "display": "Theo Okafor"
    }
  },
  "grantee": {
    "kind": "agent",
    "id": "https://agents.harborpine.example/support",
    "display": "Support agent"
  },
  "grants": [
    {
      "action": "harborpine.example/provisioning.retry",
      "resource": {
        "type": "workspace",
        "id": "kestrel-media",
        "scope": {
          "organization": "harborpine.example",
          "workspace": "kestrel-media"
        }
      },
      "limits": {
        "count": 1
      }
    }
  ],
  "approvals": [
    {
      "id": "apr_kestrel_user",
      "approver": {
        "kind": "person",
        "id": "u_8f3a2c91",
        "issuer": "https://pa.example/agent"
      },
      "approver_role": "requester",
      "decision": "approved",
      "decided_at": "2026-10-18T14:30:00Z",
      "expires_at": "2026-10-20T17:00:00Z",
      "covers": {
        "contract": {
          "id": "wc_kestrel_access",
          "revision": 1
        },
        "binding_digest": "sha256:f53f68cec77791f66d7baef003a33b514c887d4a6e88b650ba8e30224324d58c"
      },
      "method": "poppy_approval",
      "assurance": "asserted",
      "external": {
        "operation_id": "op_kestrel_restore",
        "revision": "1792515600-k3Jd9Qx2mW8v",
        "approver": "user",
        "approved_at": "2026-10-18T14:30:00Z"
      }
    },
    {
      "id": "apr_theo_kestrel",
      "approver": {
        "kind": "person",
        "id": "theo.okafor",
        "issuer": "https://id.harborpine.example",
        "display": "Theo Okafor"
      },
      "approver_role": "owner",
      "decision": "approved",
      "decided_at": "2026-10-18T14:31:00Z",
      "expires_at": "2026-10-20T17:00:00Z",
      "covers": {
        "contract": {
          "id": "wc_kestrel_access",
          "revision": 1
        },
        "binding_digest": "sha256:f53f68cec77791f66d7baef003a33b514c887d4a6e88b650ba8e30224324d58c"
      },
      "method": "interactive",
      "assurance": "asserted"
    }
  ],
  "valid_from": "2026-10-18T14:30:00Z",
  "expires_at": "2026-10-20T17:00:00Z",
  "revocation": {
    "status_ref": "https://id.harborpine.example/enna/status/auth_support_kestrel"
  },
  "credential_refs": [
    {
      "kind": "poppy_account",
      "ref": "acct_kestrel_admin"
    }
  ]
}
```

The support agent re-runs provisioning, and the receipt names the Poppy operation:

```json
{
  "protocol_version": "0.2",
  "type": "execution_receipt",
  "id": "rcpt_kestrel_provisioning",
  "created_at": "2026-10-18T14:32:05Z",
  "scope": {
    "organization": "harborpine.example",
    "workspace": "kestrel-media"
  },
  "contract": {
    "id": "wc_kestrel_access",
    "revision": 1
  },
  "authority": {
    "id": "auth_support_kestrel",
    "revision": 1
  },
  "action": {
    "name": "harborpine.example/provisioning.retry",
    "resource": {
      "type": "workspace",
      "id": "kestrel-media",
      "scope": {
        "organization": "harborpine.example",
        "workspace": "kestrel-media"
      }
    },
    "requested_at": "2026-10-18T14:32:00Z",
    "idempotency_key": "op_kestrel_restore-provisioning-1",
    "payload_digest": "sha256:4d1424400489128068897b38c5b09081481d259f515ca78725485fb7f201933c"
  },
  "actor": {
    "principal": {
      "kind": "agent",
      "id": "https://agents.harborpine.example/support",
      "display": "Support agent"
    },
    "performed_by": "agent",
    "runtime": {
      "name": "example-runtime",
      "version": "0.1.0"
    }
  },
  "decision": {
    "result": "permit",
    "reasons": [],
    "evaluated_at": "2026-10-18T14:32:01Z",
    "policy_ref": "harborpine-agent-work@2"
  },
  "outcome": {
    "status": "succeeded",
    "summary": "Re-ran provisioning for the Kestrel Media workspace; the sandbox is active and the admin's seat is assigned."
  },
  "started_at": "2026-10-18T14:32:02Z",
  "finished_at": "2026-10-18T14:32:05Z",
  "effects": [
    {
      "description": "Provisioning job completed for kestrel-media.",
      "external_ref": "provisioning-job:kestrel-media:2"
    }
  ],
  "trace": {
    "correlation_id": "kestrel-access",
    "transport": {
      "poppy_operation_id": "op_kestrel_restore"
    }
  },
  "integrity": {
    "canonicalization": "rfc8785",
    "attestation": {
      "kind": "none"
    },
    "digest": "sha256:bf6aa5c6d360281bc6bcd67913622fe69ff45f0695706b188ac71f13c270fd10"
  }
}
```

Harbor & Pine then answers the agent's second request as its API always answers it, with the restored workspace.

### Limits of the bridge

- The mapping is for Poppy 1.0 and version 3 of its operations extension. Poppy publishes each version at its own address, and the digests in [section 18.1](references.md) identify the text this specification read. A new Poppy version gets a new mapping, and this one stays as it is.
- A Poppy approval is the agent's own statement. Poppy says that a company relies on the agent for how the approval was given, and that a company which wants to see the person approve asks them on its own website or in its app. Enna therefore records every such approval as `asserted`, and at the Assured level it does not authorize an effect alone ([section 13.2](conformance.md)).
- Poppy is ahead of Enna on everything between a person and a company: sessions, sign-in, browsers and conversations. Enna adds the business side that Poppy leaves open: who owns the work, which agent may do what, who else had to approve, what was done and how it was judged.
- Enna's text is original. It adapts no Poppy text, so neither of the project's repositories carries a NOTICE for Poppy. It names Poppy only to describe the bridge, uses none of Poppy's logo or site design, and implies no affiliation or endorsement.

## 15.2 MCP

Source: the Model Context Protocol specification, revision 2026-07-28, still the latest release on 2026-12-22. Status: **proposed**.

MCP supplies tool and context access; Enna describes the business contract, authority and evidence around their use.

- An MCP tool that acts SHOULD report the Enna object that records the action, such as its receipt or an envelope of objects, in the tool result's `structuredContent` under the member `enna`, with its serialized JSON also given as text content, as MCP recommends. Poppy puts its operations in the same place, under `operation`, so the two do not collide.
- A server whose tools act is an Enforcement point, or sits in front of one: it gates every acting `tools/call` with the checks of [section 11.1](execution-semantics.md). Tool annotations such as `readOnlyHint` and `destructiveHint` are untrusted hints, and never stand in for a grant.
- A receipt records the JSON-RPC request identifier in `trace.transport.mcp_request_id`, and its `traceparent` matches the `traceparent` key that MCP reserves in `_meta`.
- MCP's task statuses (`working`, `input_required`, `completed`, `failed`, `cancelled`, in the official tasks extension) are transport states, like A2A's. A business block is not a failed task.

Whatever this mapping's status, an Enforcement point that uses MCP or Poppy keeps the authorization boundaries of [section 16.5](security.md): audience validation, no token passthrough, and DPoP and Bearer kept apart.

```jsonc
{
  // An MCP tool result from a server that gates actions (proposed shape).
  "resultType": "complete",
  "content": [
    { "type": "text", "text": "Refused before any read: no grant names the Lumen Beverages workspace." }
  ],
  "structuredContent": {
    "enna": {
      // The receipt that records the refusal; its other members are as in section 6.7.
      "protocol_version": "0.2",
      "type": "execution_receipt",
      "id": "rcpt_lumen_read_denied"
    }
  },
  "isError": true
}
```

## 15.3 A2A

Source: the Agent2Agent protocol, version 1.0 (specification release v1.0.0 of 2026-03-12 and v1.0.1 of 2026-05-28, still the latest on 2026-12-22).

A2A supplies agent discovery and task, message and artifact exchange; Enna proposes the business meaning carried through them.

- **Task states: implemented and tested.** [Section 10.6](lifecycle.md) maps business states to A2A 1.0 task states and back, and says where they differ. `TASK_STATE_AUTH_REQUIRED` is about credentials and never stands for approval.
- **Objects in messages and artifacts: proposed.** An Enna object or envelope travels as a `Part` whose `data` is the document and whose `mediaType` is `application/enna+json`, or `application/json` for a receiver that does not know the first. Contracts, manifests and bindings travel in messages; receipts and evaluations, which are the task's outputs, travel as artifacts, since A2A says outputs belong in artifacts. The parts are marked with an extension URI, proposed here as `https://businessagentprotocol.org/spec/v0.2/a2a`, which an agent declares in its card's `capabilities.extensions` and a client activates with the `A2A-Extensions` header. Following A2A's extension rules, an incompatible change would take a new URI. The URI is a proposal; nothing is published at it.
- Receipts record `trace.transport.a2a_task_id` and `a2a_context_id`.
- An agent's card is published where `enna.json` points (`agents[].transports.a2a.agent_card`). Enna does not change agent cards, and an A2A card's own signature, a JWS over its RFC 8785 canonical form, is unaffected.

```jsonc
{
  // An A2A 1.0 message carrying an Enna envelope as a data part (proposed).
  "messageId": "msg-7c1e",
  "role": "ROLE_AGENT",
  "contextId": "a2a-context-7f2",
  "extensions": ["https://businessagentprotocol.org/spec/v0.2/a2a"],
  "parts": [
    {
      // The envelope of section 8.1, shortened here.
      "data": { "protocol_version": "0.2", "type": "envelope", "id": "env_brand_approvals_handoff" },
      "mediaType": "application/enna+json"
    }
  ]
}
```

## 15.4 OAuth resource indicators and rich authorization requests

Sources: RFC 8707 (Resource Indicators for OAuth 2.0, Proposed Standard, February 2020) and RFC 9396 (OAuth 2.0 Rich Authorization Requests, Proposed Standard, May 2023), checked 2026-12-22. Status: **proposed**. Referring to these building blocks is not a complete authorization design; it shows where Enna's records meet them.

- **Audience (RFC 8707).** A grant's resource is a business resource, not a token audience. When an Enforcement point obtains a token to reach a service, it SHOULD request it with `resource` naming that service, so the token works there and nowhere else. MCP requires its clients to send `resource`, naming the MCP server, in every authorization and token request.
- **Grants as authorization details (RFC 9396).** A grant can be requested as one `authorization_details` entry of a type this specification proposes, `https://businessagentprotocol.org/spec/v0.2/grant`: `actions` holds the action name, `identifier` the resource `id`, and the type-specific members `resource_type`, `scope`, `limits`, `conditions` and `irreversible` hold the rest. RFC 9396 requires an authorization server to reject unknown types and unknown members, which fits Enna's closed objects, and its payment example writes amounts as strings, as Enna does.

```jsonc
{
  // One grant as an RFC 9396 authorization_details entry (proposed type).
  "authorization_details": [
    {
      "type": "https://businessagentprotocol.org/spec/v0.2/grant",
      "actions": ["ci.run"],
      "identifier": "collab-app-ci",
      "resource_type": "pipeline",
      "scope": { "organization": "harborpine.example", "workspace": "internal", "project": "brand-approvals" },
      "limits": { "cost": { "currency": "USD", "amount": "150.00" }, "count": 10 }
    }
  ]
}
```

## 15.5 OAuth token exchange

Source: RFC 8693 (OAuth 2.0 Token Exchange, Proposed Standard, January 2020), checked 2026-12-22. Status: **proposed**; required at the Assured level ([section 13.2](conformance.md)).

- Enna delegation is delegation, not impersonation: the delegate keeps its own identity and acts for the delegator. In a token exchange, the `subject_token` stands for the party on whose behalf the delegate acts and the `actor_token` for the delegate; the issued token's `act` claim names the current actor, with earlier actors nested inside it.
- Each delegated binding corresponds to one exchange: the exchange narrows the token's scope or authorization details as the child binding narrows the grants, and names the target service in `resource` or `audience`. The child binding records the issued token by reference, as a `credential_refs` entry of the kind `token_exchange`; the token itself is never in the binding. The current actor in `act` is the child binding's grantee, and the actor before it is the binding's `delegation.delegated_by` ([section 5.6](authority-binding.md)); [15.17](relationships-and-mappings.md) covers how the chain is written.
- The token is what a provider enforces; the binding is the record. RFC 8693 says access control considers only the top-level claims and the current actor, with earlier actors for information. Where the token and the binding disagree, the narrower authority applies: a binding never widens a token.

## 15.6 AuthZEN

Source: the OpenID AuthZEN Authorization API 1.0, an OpenID Final Specification approved in January 2026, checked 2026-12-22. Status: **proposed**.

AuthZEN defines how a policy enforcement point asks a policy decision point for a decision. At the Assured level, decisions come from an external decision point ([section 13.2](conformance.md)), and this is the interface proposed for it:

- The gate's question for one action becomes an evaluation request: `subject` is the agent (`type` `agent`, `id` its `client_id`), `action` is the action (`name`), `resource` is the action's resource (`type`, `id`, and the scope in `properties`), and `context` carries the contract and authority references, the idempotency key, the payload digest and the time.
- The decision, `true` or `false`, becomes the receipt's `decision.result`, and the receipt's `decision.policy_ref` identifies the decision.

Two conventions close the gaps between the two:

- **A resource with no `id`.** AuthZEN requires a resource `id`. When a grant names none, the request asks about the collection: `type` names the collection, and `id` is the identifier the organization gives it, such as the address of its pipelines. A yes about the collection does not decide each member: the gate asks again for each action, about the resource that action names. The AuthZEN working group's draft binding for rich authorization requests treats a standing grant the same way.
- **Enna's codes.** AuthZEN leaves the form of a decision's `context` to implementations. A decision point that refuses for a reason of the error catalog puts the code in `context.reason`, and the gate copies it into the receipt's `decision.reasons`. A refusal that carries no catalog code is recorded as `authority_insufficient`. The gate's own checks apply whatever the answer is: a `true` never overrides a refusal of [section 11.1](execution-semantics.md).

Also relevant:

- AuthZEN's examples write times without seconds, which RFC 3339 `date-time` does not allow, so times need care at the boundary.
- Its Evaluations API, with `deny_on_first_deny`, could evaluate several checks in one call. Working-group drafts on MCP tools, on requests for access and their approval, and on obligations might fit approvals and conditions; none is final.
- Its metadata lives at `/.well-known/authzen-configuration`, which was not in IANA's registry on 2026-12-22.
- AuthZEN is ahead on where decisions are made and policies live; Enna defines neither. Enna adds the contract the decision belongs to and the record of what followed from it.

```jsonc
{
  // An AuthZEN 1.0 evaluation request for one action (proposed mapping).
  "subject": { "type": "agent", "id": "https://agents.harborpine.example/coding" },
  "action": { "name": "ci.run" },
  "resource": {
    "type": "pipeline",
    "id": "collab-app-ci",
    "properties": {
      "scope": { "organization": "harborpine.example", "workspace": "internal", "project": "brand-approvals" }
    }
  },
  "context": {
    "contract": { "id": "wc_brand_approvals", "revision": 1 },
    "authority": { "id": "auth_coding_agent", "revision": 1 },
    "idempotency_key": "brand-approvals-ci-1",
    "payload_digest": "sha256:f877baea3633b43df2d10f966e172cf53d9e38dc1a1f7396a1d4bf41c0f2371d",
    "time": "2026-10-13T11:05:01Z"
  }
}
```

## 15.7 Attestations with in-toto

Sources: the in-toto Attestation Framework v1 (repository release v1.2.0 of 2026-03-18, Statement type `https://in-toto.io/Statement/v1`), DSSE v1.0.2 and SLSA v1.2 (provenance predicate `https://slsa.dev/provenance/v1`), each still the latest release on 2026-12-22. Status: **proposed**.

A receipt's `integrity.attestation` says where a signature by the runtime's workload identity is ([section 6.6](execution-receipt.md)). For the kind `jws`, the signature is a signed receipt statement, which [section 2.18](conventions.md) defines in full and which needs no mapping. For the kind `in_toto`, the same statement travels in the form that software supply-chain tools read:

- The attestation is an in-toto Statement in a DSSE envelope, with the payload type `application/vnd.in-toto+json`, and `attestation.ref` says where the envelope is.
- `subject` names the receipt: `name` is its `id`, and `digest.sha256` is its `integrity.digest` without the `sha256:` prefix. It MAY also name the receipt's artifacts by their digests, so that a tool that looks up a build finds the receipt.
- `predicateType` is a type this specification proposes, `https://businessagentprotocol.org/spec/v0.2/receipt`, and `predicate` is the `receipt_statement` of [section 2.18](conventions.md).
- A verifier checks the DSSE signature with a key found as section 2.18 says, taking the envelope's `keyid` for the `kid`, and then makes that section's checks on the statement. DSSE signs the payload bytes as they are, so the rule that a payload is in its RFC 8785 form does not apply.
- In the software-delivery profile, a Producer MAY attach SLSA provenance for the build to a `build` artifact.

An attestation shows who signed a receipt, relative to a trusted key. Like a digest, it does not show that the action was authorized or that the receipt is true. in-toto is ahead in tools that verify build steps; Enna adds the contract, the authority and the judgment around them.

```jsonc
{
  // An in-toto Statement for one receipt (proposed predicate type).
  "_type": "https://in-toto.io/Statement/v1",
  "subject": [
    { "name": "rcpt_branch", "digest": { "sha256": "fda832bab0256735be97ea9eaf74f684d570dde615254907066877b73e40cd3d" } },
    { "name": "art_branch", "digest": { "sha1": "3f786850e387550fdab836ed7e6dc881de23001b" } }
  ],
  "predicateType": "https://businessagentprotocol.org/spec/v0.2/receipt",
  "predicate": {
    "protocol_version": "0.2",
    "type": "receipt_statement",
    "signed_by": { "kind": "service", "id": "https://agents.harborpine.example/runtime" },
    "signed_at": "2026-10-13T09:00:04Z",
    "contract": { "id": "wc_brand_approvals", "revision": 1 },
    "subject": {
      "id": "rcpt_branch",
      "digest": "sha256:fda832bab0256735be97ea9eaf74f684d570dde615254907066877b73e40cd3d"
    },
    "position": 1
  }
}
```

## 15.8 Provenance and telemetry: W3C PROV and OpenTelemetry

Sources: W3C PROV-O, a Recommendation of 2013-04-30 (PROV-JSON is only a Member Submission); W3C Trace Context Level 1, a Recommendation of 2021-11-23; and the OpenTelemetry GenAI semantic conventions v0.1.0 of 2026-11-21, in Development status, from the `semantic-conventions-genai` repository. Checked 2026-12-22.

**W3C PROV (proposed).** A record maps onto provenance terms, for audit export at the Assured level:

| Enna | PROV-O |
| --- | --- |
| Work contract | `prov:Plan` |
| Execution receipt | `prov:Activity`, with `prov:startedAtTime` and `prov:endedAtTime` |
| Artifact | `prov:Entity` that `prov:wasGeneratedBy` the receipt's activity |
| Context item | `prov:Entity` that the activity `prov:used` |
| Actor, owner, approver | `prov:Agent` (`prov:Person`, `prov:SoftwareAgent` or `prov:Organization`); the activity `prov:wasAssociatedWith` the actor, with `prov:hadPlan` the contract |
| Grantee and grantor | The grantee `prov:actedOnBehalfOf` the grantor |
| Evaluation result | `prov:Entity` generated by an evaluation activity that `prov:used` the receipts, the external records and the artifacts in `subject`, and that `prov:wasAssociatedWith` each `judged_by` |
| Grantee and `delegation.delegated_by` | The grantee `prov:actedOnBehalfOf` the agent that delegated |

**OpenTelemetry (proposed).** A receipt's `trace.traceparent` member carries the W3C Trace Context of the action ([section 6.5](execution-receipt.md)); that member is part of the schema, not a mapping. The proposal: an Enforcement point emits a span for each action, beside the GenAI `execute_tool` and `invoke_agent` spans, with the attributes `enna.contract.id`, `enna.contract.revision`, `enna.receipt.id`, `enna.action.name`, `enna.decision.result` and `enna.outcome.status`, and the receipt's `traceparent` names that span. These attribute names are not registered with OpenTelemetry. The GenAI conventions may change in any release while they are in Development status, so a mapping to them names the release it was written for, here v0.1.0. OpenTelemetry is ahead in tools that collect, sample and query. Its spans can be sampled or dropped, so they are not a complete record, and they do not say who approved what.

## 15.9 Boundaries

| Concern | What Enna defines | What it leaves to others |
| --- | --- | --- |
| Discovering a business | `enna.json`, a proposed convention, with an optional link to `poppy.json` | Poppy's `poppy.json`; AI Catalog; A2A agent cards at the registered `/.well-known/agent-card.json` |
| Carrying messages and tasks | The envelope, as data | A2A, MCP, and Poppy's conversations and operations |
| Authenticating parties | Principal references that identify, never authenticate | OAuth 2.0 and its profiles, AAuth, Poppy's sessions, MCP authorization, A2A security schemes, workload identity (WIMSE) |
| Sender-constrained tokens | Nothing | DPoP (RFC 9449), AAuth's signed requests |
| Deciding whether an action is allowed | Grants, approvals and the gate's checks, recorded in receipts | Policy decision points (AuthZEN-shaped at the Assured level) and providers' own authorization |
| Token audiences | Nothing | RFC 8707 resource indicators; MCP audience validation |
| Delegating authority | The binding chain, with attenuation, depth and who delegated | RFC 8693 token exchange, the OAuth actor profile, RFC 10092 |
| Showing who signed a record | Signed statements about approvals, receipts and revocation status ([section 2.18](conventions.md)) | Keys and their custody; in-toto with DSSE; SCITT for an independent log |
| Recording an action in full technical detail | The receipt's summary, effects and digests | Agent Action Capsule, TRACE, AAuth's audit reports and payment receipts, cited as external records ([section 2.17](conventions.md)) |
| Judging the outcome and accepting it | Criteria, evidence, who judged, the subject judged, acceptance | The tests, reviews and models that do the judging |
| Provenance | References between records | W3C PROV-O for export |
| Telemetry | `traceparent` in receipts | W3C Trace Context, OpenTelemetry |
| Payments | Costs in receipts, and limits on them | AP2 and the payment systems behind it |
| Policy languages, model behavior | Nothing | The organization's chosen systems |

## 15.10 A sequence in text

The Kestrel Media request of [15.1](relationships-and-mappings.md), end to end. Each step names the standard that carries it.

| Step | From | To | What happens | Carried by |
| --- | --- | --- | --- | --- |
| 1 | Personal agent | Business | Fetches `poppy.json`; may note the link to `enna.json`. | Poppy 1.0 discovery |
| 2 | Personal agent | Business | Starts a session, signed in to the customer's account, and asks for the workspace to be restored. | Poppy 1.0 |
| 3 | Business | Business | Issues work contract `wc_kestrel_access`, revision 1: requester the User ID at the agent's `client_id`; owner Theo Okafor. | Enna |
| 4 | Business | Personal agent | Refuses the request for now, with operation `op_kestrel_restore` and the contract's summary. | Poppy operations v3 |
| 5 | Personal agent | Business | After showing the summary to the User, who approves, sends the same request again with an approval of that revision. | Poppy operations v3 |
| 6 | Business | Business | Records it as an asserted approval in binding `auth_support_kestrel`, which grants the support agent one provisioning retry in the Kestrel Media workspace, beside Theo Okafor's own approval. | Enna |
| 7 | Business | Support agent | Hands over the contract and binding as an A2A task, which is now `TASK_STATE_WORKING`. | A2A 1.0 (data parts proposed) |
| 8 | Support agent | Enforcement point | Asks to perform `harborpine.example/provisioning.retry` under that binding, which it names, with an idempotency key. The gate checks window, revocation, grant, approvals, tenant, freshness, limits and key, and reserves the action. | Enna; an AuthZEN request at the Assured level (proposed) |
| 9 | Enforcement point | Provisioning service | Calls the provisioning tool with its own credential, issued for that service only; no token is passed through. | MCP 2026-07-28, RFC 8707 |
| 10 | Enforcement point | Business | Issues receipt `rcpt_kestrel_provisioning` with the outcome `succeeded`, naming the Poppy operation and the trace. | Enna; W3C Trace Context |
| 11 | Business | Personal agent | Answers the second request with its ordinary response: the workspace, restored. Had the outcome been unknown, it would have answered HTTP 503 with `Retry-After`. | Poppy 1.0 |
| 12 | Evaluator | Owner | Issues an evaluation of criterion `AC-1`, the admin can sign in, with evidence and acceptance pending. | Enna |
| 13 | Owner | Business | Accepts in a second revision of the evaluation. | Enna |

Read as a list: the personal agent discovers the business and signs in through Poppy; the business turns the request into a contract and offers it as an operation; the User approves and the agent says so; the business records that approval beside its own and hands the work to its support agent over A2A; the Enforcement point checks the support agent's request against the binding it names, calls the provisioning service with its own narrowly issued credential over MCP, and records a receipt; the business answers the personal agent; and an evaluator judges the result and the owner accepts it.

## 15.11 AAuth: missions

Source: the AAuth Protocol 1.0, draft 00 of 2026-12-06, from the OpenID Foundation's AAuth working group, read 2026-12-22. Status: **proposed**.

AAuth gives each agent its own identity and signs its requests. A person's server can govern an agent through a mission: a description of what the agent intends to do, which the person approves and which is named by its hash. Agents can report actions under the mission to that server.

- **Carries over.** A mission's `description` informs the contract's `summary` and `objective`. Its `agent` is the binding's grantee, and its `expires_at` bounds the binding's window. The person's approval becomes an approval whose `decided_at` is the mission's `approved_at`, with the mission itself as evidence of the kind `shown_to_approver`: its address, and its SHA-256 written in hexadecimal. An action the agent reported can be cited as an action record ([section 7.9](evaluation-result.md)).
- **Does not.** `approved_tools` and `approved_resources` are not grants: the draft does not enforce the list of tools, and neither carries limits. The owner writes the grants. A mission has no acceptance criteria and no cost limit. An action report is the agent's own account, so an evaluation that relies on one says so in `limitations` ([section 7.7](evaluation-result.md)).
- **Which side is ahead.** AAuth, on live identity, on tokens bound to a mission, and on asking a person during the work. Enna, on what the work must achieve, who judged it, and limits that a record can be checked against.

## 15.12 AP2: payment mandates

Source: the Agent Payments Protocol (AP2) v0.2.0 of 2026-04-28, read 2026-12-22. Status: **proposed**.

AP2 covers a purchase by an agent: a Checkout Mandate for what is bought, a Payment Mandate for the payment, a receipt for each, and a way for a person to set constraints in advance when they will not be present.

- **Carries over.** A purchase inside a larger piece of work is one action. Its grant has the payment's limit in `limits.cost`, `irreversible` where the payment cannot be undone, and `conditions.payload_digest` when one exact purchase is approved. A mandate the person signed is evidence behind an approval. The Payment Receipt is an external record that the evaluation cites as an action record.
- **Does not.** Constraints on merchants or items have no place in a grant, so they stay in the mandate. A signed mandate does not make an Enna approval `verified` by itself: [section 5.3](authority-binding.md) names the evidence that does. A payment that only an AP2 receipt records adds nothing to the contract's spending ([section 3.4](work-contract.md)).
- **Which side is ahead.** AP2, on payments: signed mandates, the roles of merchants and payment providers, and evidence for disputes. Enna, on work that is more than a purchase.

## 15.13 Agent Action Capsule

Source: draft-mih-scitt-agent-action-capsule-07 of 2026-12-19, an individual Internet-Draft, read 2026-12-22. Status: **proposed**.

A capsule is a record of one agent action, which its producer can sign: the verdict on it, whether it took effect, and digests of what was sent and received. Capsules link to each other and can be registered with a transparency service.

- **Carries over.** A capsule is an external record that an evaluation cites as an action record. Its effect status informs the `outcome`, and one that cannot be read as done or not done is `unknown`. A runtime that issues both keeps the capsule for the technical detail and the receipt for the authority and the contract.
- **Does not.** A capsule's identifier and links are its own. They are not `integrity.digest`, and a capsule is not in the receipt chain. Its classes of irreversibility are finer than the one mark a grant has.
- **Which side is ahead.** The capsule, on evidence of a single action, with signatures and several verifiers, and on registering it with an independent log. Enna, on the contract the action serves, delegated limits and acceptance.

## 15.14 TRACE

Source: the TRACE specification v0.2, a draft in developer preview (github.com/agentrust-io/trace-spec), read 2026-12-22. Status: **proposed**.

A TRACE Trust Record is a signed statement about one run: the model, the runtime and its attestation, the policy in force, the class of data and a digest of the tool calls.

- **Carries over.** A Trust Record is an external record: an evaluation cites it for a run whose actions have no Enna receipts. Where the run's model did the judging, the record supports what the evaluation states in `model` ([section 7.2](evaluation-result.md)).
- **Does not.** The hardware evidence, the policy's hash and the build provenance have no members in Enna. A Trust Record covers a run, which may hold many actions or none, so it does not stand in for a receipt of each.
- **Which side is ahead.** TRACE, on evidence of which model and code ran, and where. A valid Trust Record shows who made it and that it is unchanged, not that what it says is true, and TRACE makes no judgment on whether the output was right. That judgment is what an evaluation result records.

## 15.15 SCITT: an independent anchor

Sources: RFC 9943 (the SCITT architecture) and RFC 9942 (COSE Receipts), both Proposed Standards of June 2026, checked 2026-12-22. Status: **proposed**.

A digest shows that a record is unchanged only against a copy the reader already trusts ([section 6.6](execution-receipt.md)). SCITT offers one: a transparency service that registers signed statements in an append-only log and returns a proof of registration.

- **Carries over.** A Producer registers the signed statement about a contract's last receipt. The proof then shows that the statement was in the log, with that digest and position, so a record rewritten or cut short afterwards no longer matches it. One registration covers the whole chain before it.
- **Does not.** SCITT signs with COSE, and Enna's statements are JWS, so the JWS is registered as the payload of a COSE Signed Statement, and a reader checks both signatures. Registration says nothing about whether the statement is true, and what a service accepts is its own policy.
- **Which side is ahead.** SCITT, on independence: Enna defines no log and no witness, and a reader without one relies on whoever keeps the record.

## 15.16 MCP Enterprise-Managed Authorization and ID-JAG

Sources: MCP's Enterprise-Managed Authorization extension, listed as stable in MCP's `ext-auth` repository, and draft-ietf-oauth-identity-assertion-authz-grant-06 of 2026-10-31, the identity assertion grant (ID-JAG) it uses, both read 2026-12-22. Status: **proposed**.

With this extension an organization's identity provider decides which MCP servers an employee's agent may use. The agent exchanges its sign-in for an ID-JAG, and the ID-JAG for an access token at the server, without asking the employee to consent at each one.

- **Carries over.** The credential behind a binding is the grant obtained this way, held by reference in `credential_refs`, with the kind `token_exchange`.
- **Does not.** An administrator's policy is not an approval of a piece of work, so it is never recorded as one: an approval is a person's decision about one binding ([section 5.3](authority-binding.md)). Scopes say what can be reached, not for which contract or up to what amount.
- **Which side is ahead.** The extension, on giving agents access across an organization and taking it away in one place. Enna, on limiting that access to one piece of work and recording what was done with it.

## 15.17 The OAuth actor profile and RFC 10092

Sources: draft-ietf-oauth-actor-profile-00 of 2026-12-18, and RFC 10092 (OAuth Identity and Authorization Chaining Across Domains, Proposed Standard, December 2026), read 2026-12-22. Status: **proposed**.

The actor profile says how a token names the chain of parties acting: each `act` claim has a `sub` and an `iss`, with the current actor outermost. RFC 10092 says how identity and authorization cross from one trust domain into another.

- **Carries over.** The chain in `act`, read from the outside in, is the chain of bindings read from the child to its parents: the current actor is the grantee, and each earlier one is the `delegation.delegated_by` of the binding after it. A Consumer that holds both can compare them. When work crosses to another organization, that organization issues its own contract and bindings, and RFC 10092 carries the token between the two domains.
- **Does not.** An `act` chain has no depth limit, no amounts and no approvals; the profile leaves trust in the chain, and approval, to deployments. A binding does not show that a token was issued.
- **Which side is ahead.** The OAuth work, on what a provider can enforce on each request. Enna, on why the delegation was made, within what limits, and who is accountable.

## 15.18 WIMSE minimum audit fields

Source: draft-ietf-wimse-aims-01 of 2026-11-02, which lists what an audit record of an agent's action holds at least, read 2026-12-22. Status: **proposed**.

| The audit record holds | In an Enna record |
| --- | --- |
| The agent's identifier | Receipt `actor.principal` |
| The subject it acts for, when delegated | Contract `requester`; binding `grantor` and `delegation.delegated_by` |
| The resource or tool | Receipt `action.resource` and `action.name` |
| The action requested, and the authorization decision | Receipt `action` and `decision`, refusals included |
| The time, and an identifier that correlates events | Receipt times, `trace.correlation_id` and `trace.traceparent` |
| The posture or risk state behind the decision | No member. `decision.policy_ref` names the decision, whose own record can hold it |
| Remediation and revocation events | The revocation status ([section 5.5](authority-binding.md)) and a contract's `cancellation`; other remediation is new work, with receipts of its own |
| Protection against tampering | The receipt chain, and the attestation of its last receipt at the Assured level |

- **Does not carry over.** Posture and risk at the time of the action, which a policy system knows and Enna does not. The revocation status is kept beside the record, not in it.
- **Which side is ahead.** WIMSE, on the identity and attestation of the workload itself. Enna, on tying each entry to an approval, a contract and its evaluation.
