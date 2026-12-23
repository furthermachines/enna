---
title: Overview, status and terms
description: What Enna is and is not, the status of this specification and what changed in it, how to read its requirements, and the terms it uses.
order: 1
status: normative
---

# Overview, status and terms

## 1.1 What Enna is

Enna, the Business Agent Protocol, is a vendor-neutral specification for the record of agent work done for organizations. The record lets a person who was not there see what was wanted, who answered for it, how done was judged, and whether that person accepted it.

Five portable objects make up the record:

| Object | What it records | Section |
| --- | --- | --- |
| Work contract | What is to be done and why, who is accountable, how done is judged, and within which limits | [3](work-contract.md) |
| Evaluation result | Whether each acceptance criterion passed, on what evidence, and whether the accountable owner accepted the outcome | [7](evaluation-result.md) |
| Scoped context manifest | Which context the work may use, by reference, with its purpose, provenance, freshness and who may see it | [4](context-manifest.md) |
| Authority binding | Which actions an agent may take on which resources, within which limits, approved by whom and until when | [5](authority-binding.md) |
| Execution receipt | What was proposed or done, under which authority and context, the decision, the outcome and every change made | [6](execution-receipt.md) |

The work contract and the evaluation result come first. Together they say what the work was for and whether the owner accepted it, and they are enough to start with. The other three say which context the work used, by what authority each action ran, and what each action did. Authority and actions are often recorded already, by an identity provider, a payment system or an agent runtime. A record can hold Enna's own bindings and receipts, or an evaluation can refer to the record of an action in another format, by its address and its digest ([section 7.9](evaluation-result.md)). What that format says about authority stays in that format.

Around these objects the specification defines shared conventions ([section 2](conventions.md)), an envelope and an error format ([section 8](envelope-and-errors.md)), cross-object invariants ([section 9](invariants.md)), a business lifecycle ([section 10](lifecycle.md)), execution semantics for retries, failures and recovery ([section 11](execution-semantics.md)), a discovery document ([section 12](discovery.md)), conformance classes and assurance levels ([section 13](conformance.md)), one domain profile for software delivery ([section 14](software-delivery-profile.md)), and mappings to the standards and formats it meets ([section 15](relationships-and-mappings.md)).

Enna is not a transport, an identity system, a policy engine, a telemetry system or a token format. It describes business meaning that travels through those systems; [section 17](non-goals-and-open-questions.md) lists what it does not attempt.

## 1.2 The hypothesis

When agents work for an organization, the work is easier to hand off, inspect, evaluate and accept if five things travel with it in a portable form: the intent, the context, the authority, the evidence of what was done, and the accountable outcome. This specification makes that hypothesis testable. It does not claim that the five objects already make agent work portable across tools and runtimes; that is what implementations of this specification are meant to find out.

A two-person company and a global enterprise need the same five things. What differs is how strongly each is controlled, and that depends on the risk of the work more than on the size of the organization. [Section 13](conformance.md) defines three assurance levels chosen by risk.

## 1.3 Relationship to the Personal Agent Protocol

The Personal Agent Protocol (Poppy) covers one person's agent working with one company (personalagentprotocol.org, version 1.0, checked 2026-12-22). Enna covers the work that organizations' agents do, inside a business and between businesses. The two meet where a person's agent hands work to a business.

That meeting point is an optional bridge. It maps Poppy 1.0, with version 3 of its operations extension, to a work contract and an approval. Enna stands without it: every rule of this specification is stated in its own text, and an implementation that has nothing to do with Poppy loses nothing. The bridge consists of the `poppy` extension ([section 3.7](work-contract.md)), the approval method `poppy_approval` with its `external` member ([section 5.3](authority-binding.md)), the credential kind `poppy_account`, the trace member `poppy_operation_id` and the discovery member `poppy`. [Section 15.1](relationships-and-mappings.md) describes it step by step.

This specification is written independently of Poppy's authors and implies no affiliation with them or endorsement by them. It names Poppy only to say what the bridge maps.

## 1.4 Status of this document

- This is version 0.2 of the specification, released 2026-12-22. It is open for discussion, contributions and implementation experiments. Versions before 1.0 may change incompatibly, in any part.
- Version 0.2 is incompatible with version 0.1: a document of one is refused by a Consumer that supports only the other ([section 2.14](conventions.md)). [Version 0.1](https://businessagentprotocol.org/spec/v0.1/) stays at its own address.
- Each published version stays at its own address. From 0.2 on, the text published at a versioned address never changes in a way that affects an implementer. A fix that does is a new version. One exception is on record: on 2026-12-23, the day after it was released, version 0.2 was reissued with the word "draft" replaced and one member of the conformance kit's files renamed (the document history below says which). Version 0.1 was reissued the same day, in the same way.
- The specification is founder-led. Further Machines started it and intends to implement it. The protocol is vendor-neutral: implementing it needs nothing from Further Machines, and no product is required to use it. The repository's `GOVERNANCE.md` describes how decisions are made.
- No standards body has reviewed or ratified it. The discovery document's path is not registered with IANA. Nothing is certified against it, and no adoption is claimed. The only implementation this specification knows of is the reference implementation, in the project's private build repository.
- This text is licensed under CC BY 4.0, and the schemas, the fixtures and the code under the Apache License 2.0; see `LICENSING.md` in the repository. The names Enna and Business Agent Protocol are not licensed.

### Document history

| Version | Date | Change |
| --- | --- | --- |
| 0.1 | 2026-10-10, revised 2026-10-11, reissued 2026-12-23 | First version. Its own history is in its [section 1.4](https://businessagentprotocol.org/spec/v0.1/overview/). |
| 0.2 | 2026-12-22 | Second version, incompatible with 0.1. The list below gives every rule that changed. |
| 0.2 | 2026-12-22, reissued 2026-12-23 | The word "draft" is replaced throughout, and in the conformance kit's vector, catalog and manifest files the member `draft` is renamed `version`. No rule changed, no schema validates differently, and no fixture's verdict changed. Version 0.1 was reissued the same day, in the same way, and this section was amended to say so. |

What changed from 0.1 to 0.2, by section:

- **Versions and names.** `protocol_version` is `"0.2"` and the software-delivery profile is `software-delivery/0.2`. The names that abbreviated the Personal Agent Protocol are now `poppy`: the extension `pap`, the approval method `pap_confirmation` (now `poppy_approval`), the credential kind `pap_account`, the trace member `pap_operation_id` and the discovery member `pap`. The abbreviation of Enna's own long name is dropped.
- **2, conventions.** 2.1: the media type `application/enna+json`. 2.5: `revision_author` is required on every revision of a contract and of a binding, the first included, and a conflicting re-submission of a revision is `revision_conflict`. 2.7: a checker may allow at most 60 seconds when it applies `timestamp_in_future`. 2.8: a refund is an action of its own. 2.11: an agent's `client_id` should have a path. 2.14: the compatibility rule after 1.0, and the form of an HTTPS URL. New: 2.17, external records; 2.18, signed statements, whose keys each speak for one principal; 2.19, the sizes every Consumer accepts.
- **3, work contract.** 3.2: the criterion method `model_assessment`. 3.4: `limits.cost` counts the costs receipts record and nothing else. 3.6: work survives a revision, and work that has ended, or has an unknown outcome, is not revised. 3.7: the `poppy` extension maps Poppy 1.0, its `revision` is an opaque string, `terms` and `expires_at` are required and do not change under one Poppy revision, and `user_approval_required` and `url` are gone. 3.8, new: `cancellation`.
- **5, authority binding.** 5.2: the caller names the binding; a grant can name one payload with `conditions.payload_digest`; a grant can be `irreversible`; a limit counts across the revisions of a binding that keep its digest, and across everything delegated from it; an action counts once, at its last stated cost. 5.3: an approval is an act of the approver; evidence has three named kinds, and a `verified` approval needs a signed approval or a step-up record; `external` has the members of a Poppy 1.0 approval, and an approval carrying it counts only from the requester, and only for the Poppy operation and revision the contract mirrors. 5.4: a denial stands in every revision of a binding that keeps its digest. 5.5: the format of the revocation status, and no answer means refuse. 5.6: `delegation.delegated_by`, and what a child grant keeps from its parent.
- **6, execution receipt.** 6.3: a permit receipt is issued only for an action that was gated. 6.6: one chain runs across all of a contract's revisions; an attestation is detached and signs a receipt statement; at the Assured level the last receipt of the chain is attested, which covers every one before it.
- **7, evaluation result.** 7.2: `model_assessment`, `judged_by` and `model`; an `unknown` states a limitation; a `pass` cannot rest on a report in which nothing passed, and explains failures. 7.5: acceptance needs an effect or a succeeded action record, at most one evaluation of a contract is accepted, a decision is final, every revision of an evaluation is of one contract revision, and a contract that is closed is not evaluated again. 7.7: independence applies to each criterion. New: 7.8, `subject`; 7.9, `action_records`; 7.10, choosing among candidates.
- **8, envelope and errors.** 8.3: the error `conflict`, and the two HTTP status codes this specification names. 8.4: the codes `revision_conflict` and `signature_invalid`, and changed meanings or places of `schema_violation`, `unsupported_version`, `timestamp_in_future`, `reference_unresolved`, `revision_mismatch`, `tenant_mismatch`, `approval_stale`, `separation_of_duties`, `authority_insufficient`, `attenuation_violated`, `idempotency_conflict`, `illegal_transition`, `digest_mismatch`, `chain_broken`, `evidence_missing`, `acceptance_premature` and `domain_mismatch`.
- **9, invariants.** A record is every object of one contract, in all its revisions. The receipt chain, idempotency keys, spending, acceptance and cancellation are checked across the whole contract, and everything else against the contract revision each object names. The result lists external records it did not check. 9.1: the order of receipts created at one instant. 9.3: the last revision stands in for a contract revision the record does not hold, and an evaluation stays with one contract revision. 9.4: the grantor's organization is the contract's. 9.7: revoking a binding also revokes what was delegated from it when the record does not hold it. 9.9: the limits of 5.2. 9.11: a replay needs an action to replay. New: 9.17, work that has ended stays ended, cancellation included; the sections after it move by one.
- **10, lifecycle.** The state of a contract is derived from its record and never carried. The owner may cancel until the work is accepted or rejected, and the requester until the first effect, and neither while an action is running or its outcome is unknown. Evaluation can start without a new action when an earlier revision had an effect, or when the actions are recorded in another format. A denial that is to be answered does not end the contract. The mapping of operation states (10.7) is removed, since Poppy 1.0 has no such states.
- **11, execution semantics.** At the Controlled level and above, checking a limit, reserving against it and reserving the idempotency key are one atomic step, and an unknown outcome keeps its reservation. A request under a key whose outcome is unknown gets no receipt until the outcome is known. The gate also refuses an action when the record shows an `illegal_transition` or a `revision_conflict` anywhere, or breaks any rule at the binding, at one it was delegated from or at the context the action cites.
- **12, discovery.** The document speaks for the host that serves it, after any redirects, with no `www.` rule. `jwks_uri` names the keys that sign the organization's statements, in place of `receipts.jwks_uri`. The link with `poppy.json` lists versions.
- **13, conformance.** 13.1: a work contract and an evaluation result are the smallest conforming set, so receipts, bindings and manifests are required only of a party that issues them. 13.4: a conformance statement gives the clock tolerance the implementation uses, and the Assured level asks for an attested last receipt instead of an attestation on every one.
- **14, software delivery.** An evaluation names the commit or the build it judged, and a grant of `production.deploy` should name the exact payload.
- **15, mappings.** The bridge to Poppy is rebuilt on version 1.0 and is optional, and mappings to more formats are added.
- **16, security.** New: 16.6, what a signature and a revocation answer show, and what to do with a leaked key; 16.7, prompt injection, and what an approver should be shown; 16.8, an external record is never presented as verified. The reference implementation moves to 16.9.
- **17, open questions.** The questions 0.1 left open are answered.

## 1.5 How to read the requirements

The words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as BCP 14 (RFC 2119 and RFC 8174) describes, and only when they appear in capitals. This specification uses no other keywords.

Every requirement has an explicit scope. It names the party it binds, which is one of the conformance classes defined in [section 13](conformance.md) (a Producer, a Consumer, an Enforcement point or an Evaluator), a publisher of a discovery document, or a definer: anyone who defines an action name, an extension or a profile. Requirements on the reference implementation are stated as such in [section 13.6](conformance.md).

A file whose front matter says `status: informative` contains no requirements. Examples, notes and the rationale paragraphs in normative sections are informative.

JSON examples use Harbor & Pine, a fictional software company at `harborpine.example`, and other fictional names under the reserved `.example` top-level domain. A fenced `json` example is one complete document (an object, an envelope, a signed statement's payload, a revocation status, a discovery document or an error response), and the reference implementation's test suite, in the project's private build repository, validates every one against the schemas. A fenced `jsonc` example is a partial document, or a document of another protocol, and may carry `//` comments; the tests check only that it parses.

## 1.6 Terms

| Term | Meaning |
| --- | --- |
| Organization | A business or other body that owns work and grants authority. It is identified by a domain it controls. |
| Workspace | A tenant area inside an organization, for example one client's area in a shared multi-tenant product. The organization plus the workspace is the tenant boundary. |
| Project | A grouping of work inside an organization or workspace. A project is not a tenant boundary. |
| Principal | A person, agent, service or organization, named by a principal reference ([section 2.11](conventions.md)). |
| Agent | Software that acts for an organization or a person. An agent is identified by its `client_id`, an HTTPS URL ([section 2.11](conventions.md)). |
| Owner | The person accountable for a work contract. The owner may approve the contract within its limits and decides acceptance, unless an acceptor or a delegate decides it. |
| Requester | The principal that asked for the work. |
| Stakeholder | A principal with a role in a contract: `approver`, `acceptor`, `consulted` or `informed`. |
| Approver in scope | A person who may approve or deny authority for a contract: its owner, a stakeholder whose role is `approver`, or, for an approval that arrives through the optional bridge to Poppy, its requester ([section 5.4](authority-binding.md)). |
| Acceptor | A person the owner names in a contract, as a stakeholder whose role is `acceptor`, to decide acceptance ([section 7.5](evaluation-result.md)). |
| Grantor | The organization, and the person acting for it, that grants authority. |
| Grantee | The agent that receives authority. |
| Grant | One permitted action on one kind of resource, with optional limits and conditions. |
| Approval | A recorded decision, `approved` or `denied`, by an approver about the grants of one authority binding for one contract revision. |
| Action | A named operation on a resource, such as `repo.commit`, that an agent proposes and an Enforcement point permits or denies. |
| Effect | A permitted action that is not a replay. An effect may change the world. |
| External record | A record kept in another format, referred to by its format, its address and its digest ([section 2.17](conventions.md)). |
| Action record | An external record of an action, with the outcome the Evaluator read from it ([section 7.9](evaluation-result.md)). |
| Producer | An implementation that creates Enna objects. |
| Consumer | An implementation that reads and validates Enna documents and acts on their meaning. |
| Enforcement point | A runtime that decides, before each action, whether it may proceed under the authority it holds, performs or forwards permitted actions, and issues receipts. |
| Evaluator | An implementation that judges a contract's criteria, or records who judged them, and issues evaluation results. |
| Record | Every object of one work contract, in all its revisions: the contract, its context manifests, authority bindings, receipts and evaluation results ([section 9.1](invariants.md)). A record checked as a whole is also called a bundle. |
| Idempotency key | A value that identifies one logical action across retries ([section 11](execution-semantics.md)). |
| Payload digest | The digest of the canonical form of an action's request payload. |
| Signed statement | A small signed document that ties a signer to one approval, one receipt or one revocation status ([section 2.18](conventions.md)). |
| Trusted anchor | A digest or signature the verifier obtained from a source it trusts independently of the record being checked, such as a counterparty's stored copy or a signed statement. |
| Profile | A named, versioned set of additional rules and vocabulary for one domain of work ([section 14](software-delivery-profile.md)). |
| Extension | Data under an `extensions` member, defined by this specification or by a party that controls a domain ([section 2.12](conventions.md)). |
| Operation | In the `poppy` extension and [section 15.1](relationships-and-mappings.md), an operation as Poppy defines it. |
