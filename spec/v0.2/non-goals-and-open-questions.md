---
title: Non-goals, limitations, open questions and alternatives
description: What Enna does not attempt, the known limitations of version 0.2 and its reference implementation, the questions only use can answer, and the alternatives it considered.
order: 17
status: informative
---

# Non-goals, limitations, open questions and alternatives

## 17.1 Non-goals

Enna does not attempt to be, and does not replace:

- a transport, a message bus or an agent framework (A2A, MCP and others carry the work);
- an identity system or a token format (OAuth, OpenID and the transports' own mechanisms authenticate);
- a policy engine or a policy language (organizations keep theirs; [section 15.6](relationships-and-mappings.md) proposes an interface);
- a telemetry system (OpenTelemetry is one);
- a payment protocol (receipts record costs; they move no money);
- a log format for everything an agent does (runtimes have their own; [section 7.9](evaluation-result.md) refers to them);
- a legal contract format: a work contract describes work for agents and people, and has no legal force of its own;
- a benchmark for models or agents.

Some things matter as much as the five objects and are outside what a portable JSON object can solve: business judgment about what is worth doing, organizational accountability for decisions, reliable source data, production enforcement of identity and authority, and the measurement of real outcomes. Enna can record each of them and make it visible; it cannot supply them.

Enna does not promise exactly-once execution ([section 11.12](execution-semantics.md)), does not certify anyone ([section 13.4](conformance.md)), and has registered nothing with IANA: not the discovery path, the media types or `enna_domains` ([section 12.1](discovery.md)).

## 17.2 Limitations

Of the specification:

- Records describe and bind; only implementations enforce. Everything an Enforcement point does not check is a claim.
- A digest shows a record is unchanged only against a digest the reader already trusts, and an edited record can be resealed. A signed receipt statement is such a digest, for the receipt it names and every one before it, and only for a reader who verifies it. A record check does not.
- A signature is checked with the keys its signer publishes now. Once a key is removed, what it signed verifies only for a party that kept the key set ([section 16.6](security.md)).
- What a step-up record looks like is not defined: a verifier checks it with the system that made it ([section 5.3](authority-binding.md)).
- A refund or a credit is an action of its own, and never gives back what was counted against a limit ([section 2.8](conventions.md)). Currency codes are checked for shape, not against ISO 4217 List One.
- A cost limit counts the costs receipts record. Model usage outside a receipt, and an action recorded only in another format, are not counted ([section 3.4](work-contract.md)).
- A contract's `constraints`, `limits.risk` and `deadline_at` are recorded, not enforced ([section 3.4](work-contract.md)).
- An external record's content is never checked beyond its digest ([section 2.17](conventions.md)).
- A record check cannot see that the caller named the best binding, that evidence carried over a revision was for an unchanged criterion, or that `judged_by`, `model` and `subject` say what really happened ([section 9.18](invariants.md)).
- Approvals do not pass down a delegation, so each delegated binding needs its own, which may be a standing one ([section 5.6](authority-binding.md)).
- A revocation goes unseen while an earlier answer is still valid ([section 5.5](authority-binding.md)).
- An organization is identified by its domain, and by nothing stronger.
- The schemas bound the length of identifiers and many strings, but not the number of items in arrays; the size of the whole document bounds those ([section 2.19](conventions.md)).
- There is one profile, for software delivery.
- No endpoints are defined: no way to submit an object, ask for a contract's state, or be notified when work completes. Two parties agree on those themselves, over the transport they already use.
- None of the proposed mappings of [section 15](relationships-and-mappings.md) has been tested with an implementation, and no implementation other than the reference is known.

Of the reference implementation:

- Its effects are simulated, its idempotency and revocation stores live in memory, it consults its own revocation registry rather than a live status, and it claims the Essential level only, though it applies the Controlled level's record rules by default ([section 13.6](conformance.md)).
- Its runtime signs nothing, so its receipts are unsigned. The protocol package can sign and verify statements, and the conformance kit's signature vectors test that.
- Its mapping for the Personal Agent Protocol (Poppy) is data only: no Poppy client, no Poppy server. Its A2A mapping covers states only.
- Its scenarios are fictional, labeled as simulations, and their business impact stays `unknown`.

## 17.3 Open questions

Version 0.1 left 23 questions open. Two were answered during 0.1, and this version answers the others. [Section 1.4](overview.md) lists the rules that changed.

What is left are questions that more design cannot settle. Each needs implementations and real work, and what would settle it is said beside it.

| Question | What would answer it |
| --- | --- |
| Do the five objects make work easier to hand over between organizations that did not build their systems together? | Two independent implementations that exchange records for real work. |
| Is the smallest record, a contract and an evaluation ([section 13](conformance.md)), worth keeping by itself, and does it lead people to add authority and receipts? | People who start there, and what they add next. |
| Do people write acceptance criteria that can be judged, before the work starts? | Contracts written for real work, and how many of their criteria end `unknown`. |
| Do approvers read what they are shown when there are many approvals, and which level of detail helps them? | Measurement in systems that collect approvals, with `shown_to_approver` as the record of what they saw. |
| Are the standing approvals and quorums of [section 5](authority-binding.md) how organizations really delegate decisions? | Bindings written by organizations, against their own approval rules. |
| Do action records from other formats give an Evaluator enough to judge by, without an Enna receipt? | Evaluations that rely on them, and the disputes they settle or do not. |
| Which members go unused, and which data ends up in extensions? | The extensions and the empty members of real records. |
| Are the sizes of [section 2.19](conventions.md) and the 60 seconds of [section 2.7](conventions.md) right? | Refused documents and refused timestamps. |
| Which profile comes after software delivery? | An implementer who needs one and brings the work it is for. |

An answer that changes a rule goes into a later version. Questions and experience are welcome in the public repository, `furthermachines/enna`.

## 17.4 Alternatives considered

| Alternative | Why this specification chose otherwise |
| --- | --- |
| Add Enna's members to `poppy.json` instead of publishing `enna.json` | `poppy.json` describes a company to personal agents and follows the versions of the Personal Agent Protocol (Poppy). A separate document, linked both ways, lets each evolve on its own while one fetcher can read both ([section 12](discovery.md)). |
| Use A2A's task states as the business lifecycle | Task states describe a transport exchange; approval, acceptance and business blocks have no task state of their own. Enna keeps its own lifecycle and maps it, saying where the match is approximate ([section 10.6](lifecycle.md)). |
| Open objects that ignore unknown members, as Poppy does | A misspelled member of an authority binding must fail, not be ignored. Enna closes its objects and gives new data one place to go: extensions ([section 2.13](conventions.md)). |
| Money as JSON numbers | Binary floating point cannot hold every decimal amount, and RFC 8785 serializes numbers as doubles. Amounts are decimal strings, compared exactly ([section 2.8](conventions.md)). |
| ISO 8601 durations | Integer seconds are unambiguous and compare directly. |
| camelCase members, as A2A writes them | OAuth, which Enna's error bodies and credentials follow, writes its members in snake_case. So does Poppy, so one client can read both without a second convention. |
| Approvals as separate objects | Approvals live in the binding they cover and bind a digest of it. A changed approval is a new binding revision. |
| Sign the objects themselves | An object is read, stored and mapped by parties that never check a signature. A detached statement that names it by digest keeps the object plain JSON, and lets a signature be added later without changing it ([section 2.18](conventions.md)). |
| A signature format of its own for each use | Approvals, receipts and revocation answers use one format, one set of algorithms and one way to find a key ([section 2.18](conventions.md)). |
| A lifecycle state carried in an object | A stated state can disagree with the evidence. The state is derived from the record, so it cannot ([section 10.5](lifecycle.md)). |
| Enna receipts as the only record of an action | Payment systems and agent runtimes already record actions. An evaluation refers to those records instead of asking for them again ([section 7.9](evaluation-result.md)). |
| A separate object for the judge | The evaluation already says who issued it, and `judged_by` says who judged each criterion ([section 7.2](evaluation-result.md)). |
| Require a signature on every receipt | One signature over the last receipt covers the whole chain before it, and an organization that starts at the Essential level needs no keys. Attestation is required at the Assured level ([section 6.6](execution-receipt.md)). |
| Assurance levels named after company sizes | Risk decides the controls, not headcount: a small regulated company needs strong controls, and an enterprise's low-risk work does not ([section 13.3](conformance.md)). |
| Promise exactly-once execution | No one can promise it across systems that fail independently. Enna promises at most one effect per key at a conforming Enforcement point, and reconciliation for the rest ([section 11.12](execution-semantics.md)). |
| RFC 9457 problem details for errors | Enna uses OAuth's error bodies, which its likely clients already read, and adds JSON Pointer details ([section 8.3](envelope-and-errors.md)). |
| The organization as the only tenant boundary | Multi-tenant products host many clients inside one organization; the workspace is the boundary that keeps them apart ([section 2.10](conventions.md)). |
| A W3C PROV or JSON-LD serialization as the native format | Plain JSON with closed schemas is simpler to validate and implement; PROV is a mapping for export ([section 15.8](relationships-and-mappings.md)). |

The project's decision records, in the project's private build repository, record these and the other design decisions, with their context and consequences.
