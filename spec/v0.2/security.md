---
title: Security and privacy
description: The security principles of the specification, its threat model for business agent work, what a signature, a revocation status and an external record do and do not show, and its rules on secrets and privacy.
order: 16
status: normative
---

# Security and privacy

## 16.1 Principles

- **JSON cannot grant authority.** An authority binding describes authority and records its approvals. Authority exists in identity providers, OAuth grants and policy decision points, and is enforced at Enforcement points and at the providers the agent touches ([section 5](authority-binding.md)).
- **Content never grants authority.** Text in a context item, a summary, a receipt, an extension or a message can inform an agent; it can never authorize an action or stand for an approval. An Enforcement point MUST decide from the checks of [section 11.1](execution-semantics.md) alone, and MUST NOT let text produced or retrieved during the work change that decision.
- **A digest shows a record is unchanged only against a digest you already trust** ([section 6.6](execution-receipt.md)). An edited record can be resealed, so a chain that checks shows only that its receipts are consistent with each other. A digest does not show authorization or an honest history.
- **A signature shows who stated something, not that it is true** ([16.6](security.md)). It is worth as much as the key behind it, and the key comes from a source the reader trusts, never from the signed statement.
- **Unknown never satisfies anything** ([section 2.9](conventions.md)): not a pass, not freshness, not an approval.
- **No answer is not a yes.** An Enforcement point that must ask whether authority is revoked, and gets no answer it may rely on, refuses ([section 5.5](authority-binding.md)).
- **Refuse first.** Checks run before effects, and the cheapest refusals come first ([section 11.1](execution-semantics.md)).
- **Records are evidence, not prevention.** A record that shows a violation means enforcement failed ([section 11.11](execution-semantics.md)).
- **Claims are self-declared** ([section 13.4](conformance.md)).

## 16.2 Threat model

The parties are organizations, the people who own, request, approve and accept work, the agents that do it, the Enforcement points that gate it, the systems that hold context and perform effects, and, through the optional bridge to the Personal Agent Protocol (Poppy), people's personal agents. The assets are the organization's authority, its clients' data, the integrity of its records, the people's privacy, and the decisions people are accountable for.

The attacker may be an outsider, a misbehaving or manipulated agent, a compromised tool or data source, a dishonest insider, or a counterparty. Enna assumes that transports authenticate their parties, that identity providers and policy decision points work as specified, and that the Enforcement point itself is trusted by the organization that runs it. It does not defend against a compromised Enforcement point, except by making its records checkable afterwards and, at the Assured level, attributable through attestation.

| Threat | What this specification requires | What remains, and who handles it |
| --- | --- | --- |
| An agent or a model writes itself a binding or an approval | Authority comes from the Enforcement point's own state, the live status and provider credentials, never from a document an agent presents. At the Assured level, only `verified` approvals authorize an effect, and a party that relies on one checks the evidence behind it. | At the Essential and Controlled levels, approvals are asserted: the record is only as trustworthy as the system that issued it. |
| Injected text gets something approved | An approval is an act of its approver, tied to the binding by the system that collected it; a model's reading of a message is not one ([16.7](security.md)). | A person who is shown a misleading account and approves it. |
| An old approval is reused for a changed contract or a changed binding | Approvals bind the contract revision and the binding digest, which covers the whole binding but its approvals and revision bookkeeping ([section 5.3](authority-binding.md)); a change makes them stale. Approvals can expire and be revoked by `id`. A grant can name the exact payload with `conditions.payload_digest`, and an action can be marked `irreversible`, which always calls for someone other than the requester at the Controlled level and above. | A binding revision that only records approvals keeps earlier approvals current, by design. |
| One person asks for and approves the same work | Separation of duties at the Controlled level and above ([section 9.6](invariants.md)). | Collusion between two people; where the threshold is declared. |
| Delegated authority grows along a chain | Each hop must narrow every grant, its window and its depth ([section 5.6](authority-binding.md)); unknown delegation rules forbid delegation. Each delegated binding names the agent that delegated it, and needs its own approval. Revoking a binding revokes every binding delegated from it. | The revocation of a chain is only as current as the live status the Enforcement point consults for each of its bindings. |
| An agent reaches another client's data | The tenant boundary is the organization plus the workspace; the gate refuses, and the refusal is recorded ([section 9.4](invariants.md)). | The systems that serve the data must enforce the same boundary; a record cannot. |
| A token is used where it was not meant to be, or passed through | Objects never carry tokens, only references; MCP's audience validation and its ban on token passthrough are kept; authority derived from a Poppy request is never broader than the scopes of its access token ([section 15](relationships-and-mappings.md)). | Token theft is countered by sender-constrained tokens and audience restriction in the transport and identity layers, not by Enna. |
| A retry, a replay or a race performs an effect twice | Idempotency keys with payload digests that the Enforcement point computes itself; one key space for the whole contract, so a new revision reopens nothing; durable keys, and one atomic step that reserves the key, the count and the cost, at the Controlled level ([section 11.2](execution-semantics.md)). | Downstream systems that do not deduplicate; no exactly-once promise ([section 11.12](execution-semantics.md)). |
| A failure is hidden, or reported before it is known | `unknown` outcomes, reconciliation, and no `failed` while unknown ([section 11.3](execution-semantics.md)). | A producer that lies about outcomes. |
| A receipt is edited, removed or reordered | Digests over the canonical form, in one chain for the whole contract ([section 9.14](invariants.md)). At the Assured level, the last receipt is attested, and the signed statement gives its position. | Without a trusted anchor, whoever holds the record can rewrite all of it, and the end of a chain can be cut. A receipt added after the last attested one is not covered. A transparency service can keep an independent copy ([section 15.15](relationships-and-mappings.md)). |
| A receipt describes something that did not happen, or omits something that did | Nothing in a digest can show this. | Attestation by the runtime's workload identity, judgment of each required criterion by someone who did not act, and audit. |
| An action recorded in another format is presented as proven | The record check lists every external record it was not given as unchecked, and a Consumer never reports one's content as verified ([16.8](security.md)). | The other format's own verification, and the Evaluator's reading of it. |
| A signature is forged, or checked with the wrong key | Two algorithms only, a fixed `typ`, no header member that brings or points to a key, and a key taken only from the signer's own published set ([16.6](security.md)). | A stolen signing key signs whatever its holder likes until it leaves the key set. |
| Context misleads an agent, or carries instructions | Provenance, freshness, minimal fields and classification are recorded; provenance is not proof of truth; content never grants authority ([16.1](security.md)). | An agent can still be manipulated into proposing a harmful action; the gate limits what it can do. |
| Context is stale | Freshness is checked before each effect; unknown age is never fresh ([section 4.3](context-manifest.md)). | Sources that misstate their own `as_of`. |
| Too much data is collected or disclosed | References instead of copies, `minimal`, disclosure, retention and residency ([section 4](context-manifest.md)). | Enforcement by the systems that hold the data; required at the Assured level. |
| A domain impersonates a business in discovery | HTTPS, the domain rule, the issuer cross-check with `enna_domains`, and the two-way link with `poppy.json` ([section 12](discovery.md)). | Control of a domain is weak evidence of identity. A stronger identity, such as a legal-entity credential, can be referred to beside it; this specification defines none ([section 12](discovery.md)). |
| A discovery fetch is turned against the fetcher | Fetch only HTTPS, bound redirects, size and time, send no credentials, and refuse loopback, private and link-local addresses ([section 12.2](discovery.md)). | |
| An old or unknown version, or an unknown extension, slips through | Unsupported versions are refused first; critical extensions are refused when unsupported, and every extension of a binding counts as critical; objects are closed ([section 2](conventions.md)). | |
| Timestamps are manipulated | Time is an explicit input; records that describe the future are refused, with a tolerance of at most 60 seconds that the party states; every other comparison is exact, and windows exclude their end ([section 2.7](conventions.md)). | A producer controls its own timestamps; attestation adds a signer's statement, not a trusted clock. |
| Revocation arrives late, or an old answer is replayed | The live status is checked before every effect at the Controlled level and above ([section 11.1](execution-semantics.md)). Each answer says until when it may be relied on, and from then on it is no answer. | Revoked authority still works until the answer in hand runs out ([16.6](security.md)). |
| A huge or deeply nested document exhausts a validator | Strict decoding and early refusal. A Consumer accepts at least the sizes of [section 2.19](conventions.md) and may refuse anything larger, so it can bound its work before it reads a document. | The schemas do not bound the number of items in an array; the size of the document does. |
| A conformance claim is overstated | Claims are self-declared, with a statement; no certification exists ([section 13.4](conformance.md)). | Readers must judge the statement. |

## 16.3 Secrets

- A Producer MUST NOT put a token, key, password, credential or other secret in any member of any Enna object, envelope or discovery document. `credential_refs` holds references to where credentials are kept ([section 5.7](authority-binding.md)); the schema refuses a reference shaped like a JSON Web Token, as a guard against accidents, not as a guarantee.
- Implementations SHOULD keep tokens, keys, assertions and proofs out of logs, telemetry, error messages, model context and URLs.
- A key set at `jwks_uri` holds public keys only.
- Examples, fixtures and demonstrations use obvious, inert placeholders and fictional organizations.

## 16.4 Privacy

- A person who arrives through Poppy is identified by the User ID their agent assigned for this business alone, which Poppy forbids deriving from personal information; Enna keeps that identifier and adds no other ([section 15.1](relationships-and-mappings.md)).
- Identifiers appear in references, logs and traces, so a Producer SHOULD NOT put personal data in them ([section 2.3](conventions.md)).
- Context is referenced, never copied, and `minimal` names what the work needs ([section 4.2](context-manifest.md)). Summaries in receipts and evaluations are read by many parties, so a Producer SHOULD write them without personal data the reader does not need.
- Retention and residency are recorded in manifests and, for receipts, in the discovery document. Keeping data no longer than stated is the duty of the systems that store it.
- A discovery document is public, so it names no private systems and carries no personal data, as [section 12.2](discovery.md) requires of its publisher.

## 16.5 Authorization boundaries at MCP and Poppy

These requirements apply to every Enforcement point that uses MCP or Poppy, whether or not the mappings of [section 15](relationships-and-mappings.md) are normative:

- **Audience validation.** MCP requires an MCP server to validate that a token was issued for it and to reject any other. An Enforcement point that serves MCP MUST do the same. An Enna object never carries a token, and an authority binding never stands in for this check.
- **No token passthrough.** MCP forbids an MCP server to accept or pass on tokens issued for other resources. An Enforcement point MUST NOT do either: when it calls another service, it uses its own credential for that service, recorded by reference in `credential_refs`.
- **Bound tokens and Bearer tokens stay separate.** Whether a business binds its Poppy access tokens to a key with DPoP is its own choice, as in OAuth, and its MCP server may accept only Bearer tokens. As read on 2026-12-22, MCP 2026-07-28's core authorization pages describe the Bearer scheme, and DPoP is an experimental extension. An Enforcement point MUST NOT accept a Bearer token where it requires DPoP, MUST NOT present a DPoP-bound token as a Bearer token, and MUST NOT treat the two schemes as interchangeable.
- **A session is not authority.** Poppy's session header says which agent and person a request is for, and never grants access to an account. An Enforcement point derives authority from the access token's scopes and the business's own rules, not from the session.

## 16.6 Signatures and revocation answers

[Section 2.18](conventions.md) defines one signed statement for approvals, receipts and revocation answers. What it adds depends on how it is used:

- **`signed_by` is a claim until the signature is checked.** So are an attestation's `kind` and `ref`, and an approval's `verified`. A record check sees that they are there and does not verify a signature, so passing one says nothing about signatures. A party that relies on one MUST verify it as section 2.18 describes.
- **The key decides what a signature is worth.** A verifier takes it from the key set the signer publishes: at `jwks_uri` in the organization's `enna.json`, or at the person's issuer. **A key also says whose it is.** An issuer's set holds the keys of everyone who signs in there, and an organization's can hold the keys of all its agents. A verifier that accepted any key in the set would let each of them sign for the others: an agent could approve its own work in its owner's name, or state that its own authority was never revoked. So a key that is not the organization's own names its principal, and signs for that principal alone. Whoever controls that address controls the signatures, so an organization SHOULD protect it, and its signing keys, as it protects its sign-in. A signer MUST remove a key that has leaked from the set.
- **Removing a key also stops old signatures from verifying** ([section 2.18](conventions.md)). A signer that retires a key that has not leaked SHOULD stop signing with it and leave it in the set for as long as the statements it signed may need checking. A verifier that must show later what it verified SHOULD keep the key set it used, and when it did, or register the statement with a transparency service ([section 15.15](relationships-and-mappings.md)). An approval that rested on a leaked key is given again before anything new relies on it.
- **Who signed matters.** An approval statement signed by the approver shows that the holder of that person's key made the decision. One signed by the organization shows that the organization says so.
- **A person's approval is only as good as what they saw.** A signature does not show that the approver read or understood what they signed. Evidence of the kind `shown_to_approver` records what was put in front of them ([section 5.3](authority-binding.md)).

A revocation answer is a snapshot. An Enforcement point MAY keep one until its `valid_until`, and a revocation published in the meantime goes unseen. A publisher SHOULD keep that time short, and a party that keeps answers SHOULD say how long in its conformance statement. HTTPS shows that an answer came from the address in `status_ref`; a signed answer also shows whose it is when it arrives by another route.

## 16.7 Prompt injection and approvals

Text that an agent reads can carry instructions: a ticket, a page, a file, a message, a tool's description, or a summary written by another agent. No filter removes them all, so this specification keeps them from having effect:

- An Enforcement point decides from its own checks, never from text produced or retrieved during the work ([16.1](security.md)). Injected text can make an agent ask for something; it cannot widen a grant.
- A Producer MUST NOT record an approval that its approver did not make ([section 5.3](authority-binding.md)). A sentence that says "approved" in a message, a comment or a document is not an approval, and neither is a model's conclusion that someone agreed.
- The system that collects approvals SHOULD show the approver the binding's grants, limits and window from the binding itself, not an agent's description of them, and SHOULD record what it showed. Otherwise injected text can reach the approver through the agent's summary.
- For an action that cannot be undone, the grant SHOULD be marked `irreversible` and SHOULD name the exact payload with `conditions.payload_digest`, so that the approval covers one action and nothing an agent could turn it into.
- An approval that arrives over the bridge to Poppy is the personal agent's own statement ([section 15.1](relationships-and-mappings.md)). If that agent was misled, so is the approval. It is therefore always `asserted`, and never reaches beyond the contract's own scope.
- A model that judges work reads the work, and the work can carry instructions to the judge. `judged_by` and `model` say which model judged, and an Evaluator SHOULD state in `limitations` when the material it judged came from outside the organization.

## 16.8 What an external record shows

An evaluation can cite an action that another system recorded in its own format ([section 7.9](evaluation-result.md)). The digest shows that the content a reader holds is the content the Evaluator cited. It does not show that:

- the content is true, complete or valid in its own format;
- the action was authorized, by an Enna binding or by anything else;
- the outcome the Evaluator read from it is right.

Enna never reads the content. A Consumer that shows such a record to people MUST NOT present it as verified, and one that relies on it checks it with that format's own rules, signature included. A record made only of a contract and an evaluation shows what was wanted and what was accepted. How the work was authorized is then outside it.

The content at `ref` can also be large, hostile or hidden behind a private address. A Consumer that fetches it follows the fetching rules of [section 12.2](discovery.md), and treats what it gets as data.

## 16.9 The reference implementation

The project's [threat model](https://businessagentprotocol.org/security/threat-model/) covers the reference implementation, its deterministic demonstration and the specification site: what they protect, what they assume, and which of the owner's decisions are still open.
