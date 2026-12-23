---
title: Conventions
description: Encoding, names, identifiers, revisions, references, time, money, scope, principals, extensions, versions, digests, external records, signed statements and sizes shared by every Enna document.
order: 2
status: normative
---

# Conventions

These conventions apply to the five objects (sections 3 to 7), the envelope ([section 8](envelope-and-errors.md)), the discovery document ([section 12](discovery.md)), signed statements ([2.18](conventions.md)) and the revocation status ([section 5.5](authority-binding.md)) unless a section says otherwise.

The JSON Schemas, published with this specification under `/spec/v0.2/schemas/`, express the parts of these rules that a schema can check. Where this text and a schema disagree, that is a defect in the specification, to be reported and fixed.

## 2.1 Encoding

An Enna document is JSON encoded in UTF-8. Its media type is `application/enna+json`, which is not registered with IANA.

- A Consumer MUST reject a document that is not well-formed JSON in UTF-8, with `invalid_json` at the path `""`. A byte order mark before the JSON text is not well-formed: RFC 8259, section 8.1, forbids a producer to add one, and decoding is strict, so a Consumer rejects it whether it checks the document as bytes or as text.
- A Consumer MUST reject a document in which a string or a member name holds a lone surrogate (a `\uD800` to `\uDFFF` escape that is not half of a surrogate pair), with `invalid_json` at `""`: I-JSON (RFC 7493) forbids it, and JCS cannot canonicalize it ([2.15](conventions.md)). A JSON parser may replace a lone surrogate silently, or drop it with the earlier of two repeated members, so a Consumer may need to look at the text itself.
- A Consumer MUST reject a document in which any object has two members with the same name, with `duplicate_member` at the pointer of the repeated member. Decoding reports one `duplicate_member`, at the first member, in text order, whose name repeats an earlier member of the same object, and nothing else. A JSON parser that silently keeps one of the two values is not enough on its own.
- These three checks come first, and run in the order listed. When one fails, no other check runs.

## 2.2 Names and vocabulary

- Member names and enumeration values defined by this specification are lowercase snake_case.
- Some values have their own syntax, defined where they appear: identifiers ([2.3](conventions.md)), action names ([2.4](conventions.md)), currency codes ([2.8](conventions.md)), domains ([2.10](conventions.md)), media types, extension names ([2.12](conventions.md)) and profile identifiers ([2.14](conventions.md)).
- A token is a vocabulary word chosen by whoever issues the object: a resource `type`, an item `kind`, an `approver_role`, a provenance `method` and the like. A token is a snake_case word of at most 128 characters, optionally prefixed by a domain ([2.10](conventions.md)) and a slash:

  ```text
  ^([a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?(\.[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?)+/)?[a-z][a-z0-9_]*$
  ```

  Tokens are meaningful within the organization that issues the object, unless this specification or a profile defines them. A Producer MAY prefix a token with a domain it controls to make the token's origin explicit.
- Unprefixed action names, extension names and profile identifiers are reserved for this specification and its profiles. Any other definer MUST prefix it with a domain they control. A validator cannot tell who defined a name, so this rule is not machine-checked.
- A profile may reserve the unprefixed tokens of a vocabulary it defines. The software-delivery profile reserves the unprefixed artifact and evidence kinds: in an object that follows it, any unprefixed kind it does not define is a `schema_violation` ([section 14.3](software-delivery-profile.md)).

## 2.3 Identifiers

Every object, and every approval, artifact and context item, has an identifier with a mandatory prefix that names its kind:

| Prefix | Kind |
| --- | --- |
| `wc_` | work contract |
| `ctx_` | context manifest |
| `auth_` | authority binding |
| `rcpt_` | execution receipt |
| `eval_` | evaluation result |
| `env_` | envelope |
| `apr_` | approval |
| `art_` | artifact |
| `item_` | context item |

- An identifier is 1 to 256 characters in total from the URL-safe base64 alphabet (`A` to `Z`, `a` to `z`, `0` to `9`, `-` and `_`). It starts with its kind's prefix and has at least one character after the prefix. A value without the right prefix is a `schema_violation`.
- The Producer of an object chooses its identifiers. A Producer MUST NOT give the same identifier to two different objects of the same kind, or to two different approvals, within one organization; the revisions of one object share its identifier, and an approval carried into a binding's later revisions keeps its own. Identifiers appear in references, logs and traces, so a Producer SHOULD NOT put personal data or secrets in them.
- Within one list, identifiers are unique. A Consumer MUST reject a repeated identifier within the criteria, constraints or outputs of a contract, the items of a manifest, the approvals of a binding, the artifacts of a receipt, or the criteria or receipts of an evaluation, with `schema_violation` at the repeated identifier, where it appears the second time: its `/<k>/id` in the list, or `/<k>/criterion_id` for a criterion of an evaluation.
- Acceptance criteria use stable identifiers of the form `AC-1`: `AC-` and a number from 1 to 999999999 without leading zeros. A Producer MUST NOT reuse a criterion identifier within a contract for a criterion with a different meaning, so that evaluations and later revisions can refer to it.
- Constraints, outputs, workspaces and projects use local identifiers: 1 to 64 characters from the same alphabet.
- Idempotency keys are 1 to 256 characters from the same alphabet ([section 11.2](execution-semantics.md)).

## 2.4 Action names

An action name is at least two snake_case segments joined by dots, optionally prefixed by a domain ([2.10](conventions.md)) and a slash, at most 256 characters:

```text
^([a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?(\.[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?)+/)?[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)+$
```

- This specification defines one action, `acceptance.decide`, which delegates the acceptance decision ([section 7.5](evaluation-result.md)).
- Profiles define the actions of their domain; `software-delivery/0.2` defines seven ([section 14](software-delivery-profile.md)).
- An organization names its own actions under its domain, for example `harborpine.example/provisioning.retry`.

Actions match by exact string equality. Prefixing keeps an organization's action from colliding with one a later profile defines.

## 2.5 Revisions

Work contracts, context manifests, authority bindings and evaluation results are revisable. Execution receipts and envelopes are immutable and have no revision.

- A revisable object carries `revision`, an integer from 1.
- `revision_author`, a principal reference, names who made the revision. It is required on every revision of a work contract and of an authority binding, the first included: the terms of the work and the authority for it can come from either side, so each revision says whose they are. On a context manifest and an evaluation result it is required from revision 2 on, and MAY appear on revision 1.
- `change_summary`, a text, says what changed. It is required from revision 2 on, and MAY appear on revision 1. A missing required member is a `schema_violation`.
- A revision is immutable once issued. A Producer MUST NOT issue different content under an `id` and `revision` it has issued. A change issues the next revision, numbered one higher than the latest, under the same `id`.
- A Consumer that holds a revision MUST NOT replace it with different content that arrives under the same `type`, `id` and `revision`. It reports the conflict as `revision_conflict`; over HTTP the answer is status 409 with the error `conflict` ([section 8.3](envelope-and-errors.md)). Receiving identical content again succeeds and changes nothing. Two revisions are identical when their RFC 8785 forms are ([2.15](conventions.md)), so white space and member order make no difference.
- A receipt and an envelope have no revision, so the last two rules hold for their `type` and `id` alone: neither is ever issued again with other content, and a conflict is `revision_conflict` at `/id` instead of `/revision`.

## 2.6 References

Objects refer to each other by reference, never by embedding:

| Reference | Members | Refers to |
| --- | --- | --- |
| Contract reference | `id` (`wc_`), `revision` | One revision of a work contract |
| Context reference | `id` (`ctx_`), `revision` | One revision of a context manifest |
| Authority reference | `id` (`auth_`), `revision` | One revision of an authority binding |
| Receipt reference | `id` (`rcpt_`), `digest` | One receipt, and the digest it must have |

A reference to a revisable object names exactly one revision. A receipt reference carries the receipt's digest, so a reader can tell whether the receipt it holds is the one that was cited. References are closed objects.

```jsonc
{
  "contract": { "id": "wc_brand_approvals", "revision": 1 },
  "receipts": [
    {
      "id": "rcpt_branch",
      "digest": "sha256:fda832bab0256735be97ea9eaf74f684d570dde615254907066877b73e40cd3d"
    }
  ]
}
```

## 2.7 Time

- A timestamp is an RFC 3339 `date-time` in UTC: `YYYY-MM-DDThh:mm:ssZ`, optionally with a fraction of a second after the seconds, with an uppercase `T` and `Z`, and with every field in range. A leap second is accepted only as `23:59:60`. Any other offset, a lowercase `t` or `z`, or missing seconds is a `schema_violation`.
- Members that hold a timestamp end in `_at`. Durations are non-negative integer seconds, in members that end in `_seconds`, within the bound of every integer ([2.15](conventions.md)). A Consumer compares a time plus a duration without forming a new timestamp, so a large duration or a time near the year 9999 is never an error.
- Timestamps compare by instant. Fractions of a second compare exactly, digit by digit, never as floating-point numbers. A leap second, `23:59:60`, is the same instant as `00:00:00` of the next day, fraction included, as in POSIX time: `2026-06-30T23:59:60.5Z` and `2026-07-01T00:00:00.5Z` are equal.
- A window from `a` to `b` includes `a` and excludes `b`: an instant `t` is inside it when `a <= t < b`. This applies to an authority binding's `valid_from` and `expires_at`, to an approval's `decided_at` and `expires_at`, and to the end of a revocation status, its `valid_until` ([section 5.5](authority-binding.md)). A revocation takes effect at its `revoked_at`: an action that starts at that instant or later is revoked. A context item is fresh at `t` while `t <= as_of + max_age_seconds` ([section 4.3](context-manifest.md)).
- Every time-dependent rule in this specification is stated relative to an explicit current time. The reference implementation takes the current time as an input and never reads a clock inside a check, so its results are reproducible; other implementations SHOULD do the same.
- A record describes the past. A Consumer that verifies a record MUST reject an event timestamp later than the current time with `timestamp_in_future` ([section 9.15](invariants.md)). Expiries, deadlines and window starts are not events and are exempt.
- **Clock tolerance.** Clocks differ between parties, so a Consumer or an Enforcement point MAY allow a tolerance of at most 60 seconds when it applies `timestamp_in_future`: a timestamp is then in the future only when it is later than the current time plus the tolerance. Without a stated tolerance it is 0. The party MUST state the value it uses in its conformance statement ([section 13.4](conformance.md)). Every other comparison stays exact.
- A timestamp that arrives from another format with an offset is converted to UTC with `Z` when it is mapped.

## 2.8 Money

```jsonc
{ "currency": "USD", "amount": "1250.00" }
```

- Money is a closed object with two members, both required.
- `currency` is three uppercase letters, an ISO 4217 alphabetic code. A Producer MUST use a code from the current ISO 4217 List One (the edition published 2026-09-17 was the latest on 2026-10-10). Validators in this specification check the shape only, not membership in the list, so that they do not carry a dated table.
- `amount` is a non-negative decimal string: digits with no leading zero unless the integer part is `0`, then optionally a point and 1 to 6 fraction digits. It has no sign, no exponent and no spaces:

  ```text
  ^(0|[1-9][0-9]*)(\.[0-9]{1,6})?$
  ```

  An amount is never negative. A refund or a credit is an action of its own, with its own receipt, and never reduces what was counted against a limit.
- A Consumer, Enforcement point or Evaluator that compares or adds amounts MUST do so exactly, using decimal or scaled-integer arithmetic, never binary floating point. Trailing zeros carry no meaning: `"400"` equals `"400.00"`. The number of fraction digits need not match the currency's minor unit, which ISO 4217 sets at 0, 2, 3 or 4 digits depending on the currency.
- Comparing or adding amounts in different currencies is an error, `currency_mismatch`. There is no implicit conversion.

Amounts are strings because RFC 8785 canonicalization and I-JSON treat numbers as IEEE 754 doubles, which cannot hold every decimal amount exactly. RFC 9396's payment example also writes its amount as a string.

## 2.9 Absent, null and unknown

- An absent member is not stated. A Consumer MUST NOT infer a value for it, except where this specification defines what absence means; the section that defines the member says so. For example, an authority binding with no `delegation` member allows no further delegation ([section 5.6](authority-binding.md)).
- `null` is never a valid value of a member this specification defines; it is a `schema_violation`. Inside extension data and inside the `terms` of the `poppy` extension ([section 3.7](work-contract.md)), which this specification does not define, the defining party's rules apply.
- `unknown` is an explicit value wherever a third state matters: a criterion result and the technical result (`pass`, `fail` or `unknown`), a receipt outcome (`unknown`), business impact (`unknown`), and the freshness of a context item, which is computed as `fresh`, `stale` or `unknown`.
- `unknown` never satisfies a requirement: no Consumer, Enforcement point or Evaluator may treat it as a pass, as fresh or as an approval. Nor is it a failure: a Producer MUST NOT report `failed` or `fail` for something whose result is not known.

## 2.10 Scope

```jsonc
{ "organization": "harborpine.example", "workspace": "aster-foods", "project": "brand-approvals" }
```

- `organization` is a domain the organization controls. `workspace` and `project` are optional local identifiers.
- A domain is lowercase: two or more labels separated by dots, each label 1 to 63 characters from `a` to `z`, `0` to `9` and `-`, neither starting nor ending with `-`, and at most 253 characters in all. It is the syntax of a scope's `organization`, a grantor's `organization` ([section 5.1](authority-binding.md)), an `organization` principal's `id` ([2.11](conventions.md)) and a discovery document's `organization.domain` ([section 12.3](discovery.md)); any other value there is a `schema_violation`:

  ```text
  ^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?(\.[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?)+$
  ```
- The domain that may prefix a token ([2.2](conventions.md)), an action name ([2.4](conventions.md)), an extension name ([2.12](conventions.md)) or a profile identifier ([2.14](conventions.md)) is a domain as defined here, except that the 253-character limit is not applied to it: the length limit of the whole value, where it has one, bounds it.
- The organization plus the workspace is the tenant boundary. A scope with no `workspace` spans the whole organization.
- A project groups work and is not a tenant boundary. Grants can still be narrowed to a project ([section 5.2](authority-binding.md)).
- Scope A lies within scope B when both name the same organization, A names the same workspace wherever B names one, and A names the same project wherever B names one.

## 2.11 Principals

A principal reference names a person, agent, service or organization:

| `kind` | `id` | `issuer` |
| --- | --- | --- |
| `person` | The person's subject identifier at the issuer | Required: an HTTPS URL |
| `agent` | The agent's `client_id`, an HTTPS URL that serves its client metadata | Optional |
| `service` | Any identifier the organization uses for the service, 1 to 2048 characters | Optional |
| `organization` | The organization's domain ([2.10](conventions.md)) | Optional |

- `display` is an optional name for people to read. It is never used to match principals.
- Two references name the same principal when `kind`, `id` and `issuer` are all equal; an `issuer` absent from both counts as equal. The comparison is exact.
- An agent's `client_id` SHOULD have a path, since the formats that define client metadata documents require one. A validator does not check it.
- A principal reference identifies; it does not authenticate. Authentication belongs to the transport and the identity provider.

## 2.12 Extensions

```jsonc
{
  "extensions": {
    "example.com/notes": { "version": "1", "text": "Defined by example.com, ignorable." },
    "example.com/limits": { "version": "2", "critical": true }
  }
}
```

- Extension data lives only under `extensions`, an object keyed by extension name. A name is either plain, for an extension this specification defines, or a domain ([2.10](conventions.md)), a slash and a name: `^([a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?(\.[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?)+/)?[a-z][a-z0-9_.-]*$`.
- Each value is an object with a required `version` (a major version, optionally with a minor: `1` or `1.2`) and an optional boolean `critical`. The extension defines its other members. An incompatible change to an extension takes a new major version.
- This specification defines one extension, `poppy`, which links a work contract revision to an operation of the Personal Agent Protocol (Poppy) ([section 3.7](work-contract.md)). It is optional, and defined for work contracts only.
- The definer of an extension MAY add requirements with it, and MUST NOT relax a requirement of this specification.
- A Consumer MUST ignore an extension it does not support unless the extension is critical. A Consumer MUST reject an object, an envelope or a discovery document that carries a critical extension it does not support, with `unsupported_critical_extension` at `/extensions/<name>` (with `/` in the name escaped as `~1`). An envelope's own extensions are checked as the envelope's, and each carried object's as that object's ([section 8.2](envelope-and-errors.md)).
- In an authority binding, every extension counts as critical whatever its `critical` member says: a Consumer MUST reject an authority binding that carries any extension it does not support. Authority the Consumer does not understand never grants anything.

## 2.13 Closed objects

Every object this specification defines is closed. A Consumer MUST reject a member the schema does not define, at any depth, with `unknown_member` at that member's pointer, except inside the value of an extension this specification does not define, and inside the `terms` of the `poppy` extension. The schemas close every object with `additionalProperties: false`, and each object's own `properties` names every member it can carry, the shared members of [2.16](conventions.md) included; `extensions` names its members by the pattern of [2.12](conventions.md) instead. A member is unknown exactly when that list, or that pattern, does not name it, whatever a validator does with annotations.

A misspelled member therefore fails validation instead of being ignored, and new data has one explicit place to go: an extension.

## 2.14 Versions, profiles and schemas

- Every object, envelope, signed statement, revocation status and discovery document carries `protocol_version`, which is `"0.2"` for this version.
- A Consumer MUST reject a document whose `protocol_version` it does not support, with `unsupported_version` at `/protocol_version`. It checks this before anything except decoding ([2.1](conventions.md)) and reports nothing else for that document. A missing or non-string `protocol_version` is a `schema_violation`.
- Before version 1.0, any two minor versions may be incompatible, so a 0.2 Consumer supports exactly `"0.2"`.
- After version 1.0, a minor version may only add optional members. A Producer MUST state in `protocol_version` the lowest version that defines everything the document uses. A Consumer MUST refuse a higher minor version than it supports, as it refuses any other version it does not support: objects are closed, so it could not read a member added later.
- A profile identifier is a name, a slash and a `major.minor` version, optionally prefixed by a domain ([2.10](conventions.md)) and a slash: `^([a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?(\.[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?)+/)?[a-z][a-z0-9-]*/[0-9]+\.[0-9]+$`. An object names the profile it follows in `profile`, for example `"software-delivery/0.2"`.
- A Consumer that knows an object's profile MUST apply the profile's rules on top of the core rules. A Consumer that does not know it MUST still apply the core rules, and MAY otherwise ignore the profile. An Enforcement point, by contrast, MUST refuse every action under a contract, or a binding, whose profile it does not know, with `unsupported_profile` at that object's `/profile`: it cannot enforce rules it does not know.
- The schemas are JSON Schema 2020-12. Their `$id` values have the form `https://businessagentprotocol.org/spec/v0.2/schemas/<name>.schema.json`. An `$id` is an identifier, not a location to fetch: a Consumer MUST NOT fetch schemas over the network to validate a document, and SHOULD bundle them, as the reference implementation does by compiling them ahead of time. The schema files are `common`, `work-contract`, `context-manifest`, `authority-binding`, `execution-receipt`, `evaluation-result`, `envelope`, `error`, `discovery`, `statement`, `revocation-status` and `profiles/software-delivery-0.2`.
- In this specification `format` is an assertion, not an annotation: a Consumer MUST apply each format's rule as this specification states it, not whatever its validator's format check does. Two formats are used. `date-time` is the timestamp rule of [2.7](conventions.md). `uri` is the `URI` production of RFC 3986, Appendix A, without the `path-empty` alternative of its `hier-part`: a scheme, a colon and a hierarchical part that is not empty, then an optional query and fragment. The production allows ASCII characters only, each where it names it, so any other character is percent-encoded; a port is digits only, and a bracket appears only around an IP literal in the authority.
- An HTTPS URL, wherever this specification asks for one, is such a URI in a narrower form. It starts with `https://` in lowercase. A host follows: ASCII letters, digits, dots, hyphens and underscores, or an IPv6 address in brackets. A host in another script is written in its `xn--` form, never percent-encoded. A port, if there is one, has at least one digit, and there is no user information. So `https:///path`, `https://name@example.com`, `https://a%41.example/` and `https://example.com:/` are each a `schema_violation`. It is at most 2048 characters.
- Patterns use only the regular-expression subset that JSON Schema recommends for interoperability (no class escapes such as `\s` or `\d`, no lookaround, no backreferences), so ECMA-262, RE2 and PCRE engines agree on them, provided `$` matches only at the very end of the value, as in ECMA-262. PCRE's `$` also matches before a final line break unless it is told not to.

## 2.15 Canonical form and digests

- A digest in this specification is `sha256:` followed by 64 lowercase hexadecimal digits: the SHA-256 hash of the UTF-8 bytes of the value's canonical form under the JSON Canonicalization Scheme (JCS, RFC 8785).
- JCS requires I-JSON input. Every number in a member this specification defines is an integer (money is a string), and every such integer is at most 9007199254740991 (2^53 - 1), and at least -9007199254740991 where it may be negative: the range an IEEE 754 double holds exactly, so every platform reads it exactly and canonical forms are the same everywhere. An integer outside that range is a `schema_violation`. A number is read as such a double, so `1.0` and `1e0` are the integer 1, and their canonical form is `1`. A canonicalizer MUST fail on a lone surrogate, as RFC 8785 requires.
- Two digests are defined over Enna data: the receipt digest ([section 6.6](execution-receipt.md)) and the binding digest that an approval covers ([section 5.3](authority-binding.md)). A signed statement carries one of them, and is itself signed in canonical form ([2.18](conventions.md)).
- Artifacts and evidence carry digests of their own content as `<algorithm>:<lowercase hex>`, where the algorithm is `sha1`, `sha256`, `sha384` or `sha512`. What the digest is computed over depends on the artifact's kind. SHA-1 appears only where an external system names its objects by SHA-1, such as a git commit ([section 14](software-delivery-profile.md)).
- A digest shows that data is unchanged only against a digest the reader already trusts: whoever holds the data can change it and compute a new digest. It does not show that an action was authorized or that a history is honest ([section 6.6](execution-receipt.md)).

## 2.16 Members every object carries

Each of the five objects has these members, besides its own:

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `protocol_version` | `"0.2"` | Yes | The version of this specification ([2.14](conventions.md)). |
| `type` | string | Yes | `work_contract`, `context_manifest`, `authority_binding`, `execution_receipt` or `evaluation_result`. Any other value is a `schema_violation` at `/type`. |
| `id` | identifier | Yes | With the prefix of the object's kind ([2.3](conventions.md)). |
| `created_at` | timestamp | Yes | When this object, or this revision of it, was issued. |
| `scope` | scope | Yes | Where the object belongs. It lies within the contract's tenant boundary ([section 9.4](invariants.md)). |
| `profile` | profile identifier | No | The profile whose rules the object follows ([2.14](conventions.md)). |
| `extensions` | object | No | Extension data ([2.12](conventions.md)). |

The four revisable objects add `revision`, required; `revision_author`, required on every revision of a work contract and an authority binding, and from revision 2 on a context manifest and an evaluation result; and `change_summary`, required from revision 2 ([2.5](conventions.md)).

## 2.17 External records

A piece of work often leaves records in formats other than Enna's. An external record points at one:

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `format` | URI | Yes | Names the format the record is in. |
| `ref` | text | Yes | Where the record is. |
| `digest` | artifact digest | Yes | The digest of the record's bytes, exactly as they are, with the algorithm ([2.15](conventions.md)). |
| `media_type` | media type | No | The record's media type, such as `application/json`. |

```jsonc
{
  "format": "https://harborpine.example/formats/job-log/1",
  "ref": "https://jobs.harborpine.example/runs/4711/log.json",
  "digest": "sha256:c01ef83572fbe94be1e910879fa2c393ed9a146e1db3fbab6907d66c6f8c19f9",
  "media_type": "application/json"
}
```

- In this specification external records hold actions only: an evaluation refers to actions recorded elsewhere ([section 7.9](evaluation-result.md)). No other member takes one, so authority recorded in another format is not referred to on its own.
- A record check verifies the digest when it is given the content, and a difference is `digest_mismatch` at the external record's `digest`. When it is not given the content, it lists the external record as unchecked in its result ([section 9.1](invariants.md)).
- A Consumer MUST NOT report the content of an external record as verified. A matching digest shows that the content is the one the Enna object refers to. It does not show that the content is true, or that it is valid in its own format, and Enna never reads its meaning.
- `format` identifies a format; it is not an address to fetch.

## 2.18 Signed statements

One format covers every signature this specification uses: over an approval ([section 5.3](authority-binding.md)), over a receipt ([section 6.6](execution-receipt.md)) and, where a publisher signs it, over a revocation status ([section 5.5](authority-binding.md)). What is signed is not the object itself but a small statement that names it by identifier and digest.

A signed statement is a JWS in compact serialization (RFC 7515): the protected header, the payload and the signature, each base64url without padding, joined by dots. The signature is detached from the object it is about: the object says where the signed statement is. Its media type is `application/enna+jws`, which is not registered with IANA.

**The header.** The protected header has these members:

| Member | Value | Rule |
| --- | --- | --- |
| `alg` | `ES256` or `EdDSA` | `ES256` is mandatory to implement. `EdDSA` is allowed, with the curve Ed25519 only. |
| `kid` | text | The identifier of the signing key. Exactly one key of the key set has it. |
| `typ` | `enna+jws` | Keeps a signed statement from being taken for another kind of JWS, or another kind for a signed statement. |

A Consumer MUST refuse a signed statement whose header lacks one of these members, has any other `alg`, `none` and the symmetric algorithms included, or any other `typ`, or carries `crit`, `jwk`, `jku`, `x5u` or `x5c`. The refused members would let a statement choose the key it is checked with.

**The payload.** The payload is the RFC 8785 form of the statement, in UTF-8. A Consumer MUST refuse a payload in any other form. A statement is a closed object, and its schema is `statement.schema.json`. Both kinds of statement have these members:

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `protocol_version` | `"0.2"` | Yes | The version of this specification. |
| `type` | string | Yes | `approval_statement` or `receipt_statement`. |
| `signed_by` | principal reference | Yes | Who signed. |
| `signed_at` | timestamp | Yes | When they signed. |
| `contract` | contract reference | Yes | The contract revision the approval or the receipt serves. |
| `subject` | object | Yes | `id` and `digest`, both required: what the statement is about. For an approval, the authority binding and its binding digest. For a receipt, the receipt and its `integrity.digest`. |

An `approval_statement` adds one member:

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `approval` | object | Yes | The approval as the binding holds it, without `evidence` and without `assurance`. Both are set once the signature exists, so the signature cannot cover them. |

A `receipt_statement` adds two:

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `position` | integer, at least 1 | Yes | The receipt's place in the contract's chain, across every revision. The contract's first receipt is 1. |
| `previous_digest` | digest | Exactly when `position` is greater than 1 | The receipt's own `integrity.previous_digest`. |

A signed revocation status is the same JWS with the document of [section 5.5](authority-binding.md) as its payload, instead of a statement. Its signer is the `organization` of the binding's `grantor`.

**The key.** The key comes from a key set, a JWK Set (RFC 7517) that the verifier gets by a route it trusts independently, and never from the statement:

| The signer is | The key set is |
| --- | --- |
| An organization | The one at `jwks_uri` in the organization's `enna.json` ([section 12.3](discovery.md)) |
| An agent or a service | The one at `jwks_uri` in the `enna.json` of the organization it acts for. For a receipt, that is the organization in the receipt's `scope`. |
| A person | The one that the person's `issuer` publishes |

**Whose key it is.** One key set can hold the keys of many signers: an organization's holds its own and those of its agents and services, and an issuer's those of many people. So each key says whom it speaks for, in one JWK member this specification defines:

| JWK member | Type | Meaning |
| --- | --- | --- |
| `businessagentprotocol.org/principal` | principal reference | The one principal whose statements this key signs, compared as in [section 2.11](conventions.md). |

- A key that names a principal verifies that principal's statements and nobody else's, the organization's included.
- A key that names none speaks for the organization that publishes the set, and for nobody else. An issuer that publishes the keys of people, or an organization that publishes the key of an agent or a service, MUST therefore name the principal in each of those keys.
- Only the member's `kind`, `id` and `issuer` are compared, as in [section 2.11](conventions.md), and anything else in it, such as `display`, is ignored. A key that has the member speaks for nobody else: when it holds `null`, a string or an object without a `kind` and an `id`, the key speaks for nobody at all, and not for the organization.
- A key set MUST NOT hold two keys with the same `kid`. A Consumer that finds two MUST NOT use either.

A person's key looks like this in the set their issuer publishes (the coordinates are shortened):

```jsonc
{
  "kty": "EC",
  "crv": "P-256",
  "kid": "priya-2026",
  "x": "...",
  "y": "...",
  "businessagentprotocol.org/principal": {
    "kind": "person",
    "id": "priya.raman",
    "issuer": "https://id.harborpine.example"
  }
}
```

The verifier takes the one key in the set whose `kid` is the header's, and MUST NOT use a key that speaks for another principal than the signer, or whose type does not fit the `alg`: an elliptic curve key on P-256 for `ES256`, an Ed25519 key for `EdDSA`. Nor does it use a key that says it is for something else (RFC 7517, section 4): one that states a `use` other than `sig`, a `key_ops` that lacks `verify` or repeats a value, or an `alg` other than the header's. For a header that says `EdDSA`, a key may also say `Ed25519`, the newer name for the same algorithm (RFC 9864). A `signed_by` is a claim until the signature verifies with a key that speaks for that principal.

**Verification.** A Consumer that verifies a signed statement MUST make every one of these checks. Any failure is `signature_invalid`, at `""` of the signed statement:

1. The serialization has three parts, each of them exactly the base64url form, without padding, of the bytes it holds; the header decodes as JSON with no repeated member, and the header follows the rules above.
2. The key set is the one the table above gives for the signer. It holds exactly one key with that `kid`, and the key speaks for the signer.
3. The signature verifies with that key.
4. The payload decodes ([2.1](conventions.md)), is its own RFC 8785 form byte for byte, and is valid against its schema.
5. The statement is about the object at hand:
   - for an approval, `contract` and `subject.digest` are those the approval `covers`, `subject.id` is the binding's `id`, and `approval` has the same RFC 8785 form as the binding's approval without its `evidence` and `assurance`. `signed_by` is the signer: the approver, or the binding's grantor organization for a decision its own system collected;
   - for a receipt, `contract` is the receipt's, `subject` names the receipt and the digest recomputed from it, `previous_digest` is the receipt's own, and `position` is the receipt's place in the chain when the verifier holds the whole chain. `signed_by` is the signer: the organization in the receipt's `scope`, an agent or a service whose key that organization publishes, or the receipt's own `actor.principal`;
   - for a revocation status, there is no `signed_by`. The signer is the `organization` of the binding's `grantor`, so only a key that speaks for that organization signs one, never an agent's or a person's. The status is then read as [section 5.5](authority-binding.md) says, and what it gets wrong is reported with the codes given there.

A statement the approver signed shows that the holder of the approver's key made the decision. A statement the organization signed shows only that the organization states the approver made it. A Consumer that needs the first MUST NOT accept the second in its place.

A statement verifies only while its key is in the key set. Once the key is gone, a Consumer that checks the statement gets `signature_invalid`. That says nothing about whether the approval was given or the receipt was issued: the record is unchanged, and an effect that was authorized when it started stays authorized. It does mean that nothing new may rest on the statement: an Enforcement point that relies on a signed approval, and can no longer verify it, MUST refuse the action until the approval is given again ([section 16.6](security.md)).

The record check of [section 9](invariants.md) does not verify signatures: it is given objects, and no keys.

Priya Raman's approval of the coding agent's binding ([section 5.8](authority-binding.md)), had she signed it, has this payload. It is shown with line breaks; the bytes that are signed are its RFC 8785 form.

```json
{
  "protocol_version": "0.2",
  "type": "approval_statement",
  "signed_by": {
    "kind": "person",
    "id": "priya.raman",
    "issuer": "https://id.harborpine.example",
    "display": "Priya Raman"
  },
  "signed_at": "2026-10-12T10:15:00Z",
  "contract": {
    "id": "wc_brand_approvals",
    "revision": 1
  },
  "subject": {
    "id": "auth_coding_agent",
    "digest": "sha256:a32a284598e5fcbf294c32ac86c89b576bd8f1edc80cbaa4367b7c0785d67771"
  },
  "approval": {
    "id": "apr_priya_brand_approvals",
    "approver": {
      "kind": "person",
      "id": "priya.raman",
      "issuer": "https://id.harborpine.example",
      "display": "Priya Raman"
    },
    "approver_role": "product_manager",
    "decision": "approved",
    "decided_at": "2026-10-12T10:15:00Z",
    "expires_at": "2026-10-19T10:15:00Z",
    "covers": {
      "contract": {
        "id": "wc_brand_approvals",
        "revision": 1
      },
      "binding_digest": "sha256:a32a284598e5fcbf294c32ac86c89b576bd8f1edc80cbaa4367b7c0785d67771"
    },
    "method": "interactive"
  }
}
```

The protected header of that signed statement would be:

```jsonc
{ "alg": "ES256", "kid": "priya-2026", "typ": "enna+jws" }
```

The binding's approval then has the assurance `verified`, and an `evidence` entry that says where the signed statement is:

```jsonc
{
  "assurance": "verified",
  "evidence": [
    { "kind": "signed_approval", "ref": "https://id.harborpine.example/enna/approvals/apr_priya_brand_approvals" }
  ]
}
```

## 2.19 Sizes

A Consumer MUST accept documents up to these sizes, and MAY refuse a larger one:

| What | Accepted at least |
| --- | --- |
| One object | 1 MiB (1,048,576 bytes) |
| An envelope or a record | 16 MiB (16,777,216 bytes) and 10,000 objects |
| Nesting | 64 levels of objects and arrays, the document itself being the first |

- Sizes are those of the JSON text in UTF-8, as it is sent.
- A Consumer that refuses a document for its size answers with HTTP status 413, or its own transport's equivalent. The refusal has no code of the error catalog, because nothing in the document was found to be wrong.
- A Producer MUST stay inside these sizes.
