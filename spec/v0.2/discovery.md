---
title: Discovery document
description: The proposed /.well-known/enna.json convention, which host it speaks for, its members, the issuer cross-check with enna_domains, the optional link with poppy.json, and how to list it in an AI Catalog.
order: 12
status: normative
---

# Discovery document

An organization that does agent work under this specification can say so in one public document: who it is, which of its agents accept work and through which transports, which issuer vouches for it, which approvals and delegation it supports, where the keys that sign its statements are, and what it claims about its conformance. Its schema is `discovery.schema.json`.

## 12.1 Status of the path

`/.well-known/enna.json` is a convention proposed by this specification. It is **not registered with IANA**, and neither is the media type `application/enna+json`. RFC 8615 requires that a new well-known URI be registered, under the Specification Required policy with expert review.

The registry's own guidance changed on 2026-12-15 (its repository's README and checklist, read 2026-12-22). In short:

- a commercial entity, a community or an open source project can ask for a registration, once its specification is public and in use or about to be; requests made in anticipation are discouraged and can be refused or delayed;
- the specification needs a stable reference: a version stays at its address, a change is published as a new version at a new address, and its publisher has a plan to keep it available;
- a reference that one person maintains, or a repository with one owner, is not eligible without significant deployment or support from a community;
- a name that is a single common word, or starts with `ai` or `agent`, is likely to be refused;
- a specification that is not a standard is registered as provisional.

This specification meets some of these and not others: no outside use of it is known, and it has one maintainer. The project will ask for a provisional registration once there is outside use and a second maintainer. Until then, an organization can make its document easy to find through an AI Catalog ([12.8](discovery.md)).

Using this path claims no recognition, no registered namespace and no interoperability. It is distinct from the paths of other protocols: A2A 1.0 publishes agent cards at `/.well-known/agent-card.json`, which is registered; the Personal Agent Protocol (Poppy) publishes `/.well-known/poppy.json`, which was not in the registry on 2026-12-22 (registry last updated 2026-12-10).

## 12.2 Publication

- A publisher MUST serve the document over HTTPS at `https://{domain}/.well-known/enna.json`, where the domain is its own or a subdomain it controls, and SHOULD serve it with the media type `application/enna+json` or `application/json`.
- **The document speaks for the host that serves it.** The URL MAY redirect, to another host too. A Consumer follows redirects only while every hop is HTTPS, and the host that counts is the one of the last URL, the one that answered with the document.
- The last URL MUST be exactly `https://{organization.domain}/.well-known/enna.json`, with no port, userinfo, query or fragment. The scheme and the host compare without regard to ASCII case, and everything else exactly. No URL parser is involved, so an address that a parser would silently repair, such as one with `:443` or a trailing dot on the host, fails. A Consumer MUST reject a document that fails this rule, with `domain_mismatch` at `/organization/domain`.
- `www.` gets no special treatment. `www.harborpine.example` and `harborpine.example` are two hosts. An organization that uses both serves the document at one and redirects the other to it.
- An organization that uses a hosting provider has the provider serve the document on the organization's own domain. A redirect to the provider's domain would make the document speak for the provider, and fail.
- A Consumer SHOULD cache the document as its HTTP caching headers allow. It SHOULD also bound the cache's lifetime, the number of redirects, the response size (100 KB is enough for any document the project has seen) and the time it waits; send no credentials when fetching; and refuse to fetch from loopback, private and link-local addresses, at every hop.
- The document is public. A publisher MUST NOT put in it anything that should not be public: internal policy decision points, private systems, credentials or personal data.

## 12.3 Members

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `protocol_version` | `"0.2"` | Yes | The version of this specification. |
| `description` | text, 1 to 500 characters | No | What this document covers, in plain words: for example, which part of the organization it speaks for, or that it publishes a specification and runs no agents. It is for people and tools to read; nothing is decided from it. |
| `organization` | object | Yes | `name` and `domain` (a domain, [section 2.10](conventions.md)), required; `legal_name`, `jurisdiction` (a two-letter country code, optionally followed by a hyphen and a subdivision code of up to three characters, such as `GB` or `US-DE`) and `registration_ids` (each with a `scheme` token and a `value`), optional. |
| `auth` | object | When `agents` is present | `issuer`: the HTTPS URL of the OAuth authorization server that vouches for the organization ([12.4](discovery.md)). |
| `jwks_uri` | HTTPS URL | No | The JSON Web Key Set (RFC 7517) with the keys that sign the organization's statements: approvals it collected, receipts and revocation status ([section 2.18](conventions.md)). An organization that signs any of them MUST publish it. A key that is not the organization's own, such as an agent's, names whose it is in the member `businessagentprotocol.org/principal`, and no two keys have the same `kid`. |
| `agents` | array, at least one | No | The organization's agents that accept work. Each has a `client_id` (HTTPS URL), a `role` (token), `accepts` (at least one profile or action namespace, as text) and `transports`, described below. |
| `conformance` | object | No | The organization's self-declared conformance ([12.6](discovery.md)). |
| `approvals` | object | No | `modes`, required: the distinct approval methods it uses (`interactive`, `standing`, `poppy_approval`). `verifiable`, optional: whether it can produce verified approvals ([section 5.3](authority-binding.md)). |
| `delegation` | object | No | `max_depth`, required: the deepest delegation it allows. |
| `receipts` | object, at least one member | No | `retention_seconds`: how long it keeps receipts. |
| `contacts` | object, at least one member | No | `security`, `privacy` and `agent_operations`, each an `https:` or `mailto:` URI. |
| `policies` | object, at least one member | No | `terms`, `privacy` and `data_processing`, each an HTTPS URL. |
| `poppy` | object | No | `poppy_json`, required: the URL of the organization's `poppy.json`, for an organization that uses the optional bridge to Poppy ([12.5](discovery.md)). |
| `extensions` | object | No | Extension data ([section 2.12](conventions.md)). A Consumer refuses a document that carries a critical extension it does not support (`unsupported_critical_extension`). |

An agent's `transports` has at least one of:

| Transport | Member | Meaning |
| --- | --- | --- |
| `a2a` | `agent_card` (HTTPS URL) | The agent's A2A agent card. |
| `mcp` | `url` (HTTPS URL) | The MCP server through which the agent accepts work. |
| `poppy` | `endpoint` (HTTPS URL) | The Poppy endpoint, such as a conversation endpoint, through which a person's agent reaches it. |

An agent's `client_id` SHOULD have a path, as in `https://agents.harborpine.example/coding`, and not be a bare domain. Poppy 1.0 requires one, and so does the OAuth client ID metadata draft ([section 18.2](references.md)), so an identifier without one cannot be used with either. A Consumer does not check it.

The document is closed: a Consumer MUST reject a member the schema does not define, at any depth, with `unknown_member`. A Consumer MUST reject an unsupported `protocol_version` before anything except decoding.

## 12.4 The issuer cross-check

A domain must not be able to claim another organization's issuer and collect what is meant for it. The domain names its issuer in `enna.json`, and the issuer names its domains in return, in a member of its metadata called `enna_domains`:

- When `auth` is present and a Consumer relies on it, the Consumer MUST fetch the issuer's OAuth authorization server metadata (RFC 8414) and check that its `issuer` equals `auth.issuer` exactly and that its `enna_domains`, an array of domains, contains `organization.domain` exactly. Otherwise it reports `issuer_mismatch` at `/auth/issuer`, and MUST NOT trust that issuer for this domain.
- An issuer lists in `enna_domains` every domain whose `enna.json` names it. One issuer can serve other protocols too: Poppy 1.0 makes the same check with `protected_resources` (RFC 9728), which lists web origins and is not a substitute for `enna_domains`.
- `enna_domains` is a metadata member proposed by this specification. It is not registered in IANA's OAuth Authorization Server Metadata registry (registry last updated 2026-11-10, checked 2026-12-22).

```jsonc
{
  // Harbor & Pine's issuer metadata, served by the issuer under RFC 8414.
  "issuer": "https://id.harborpine.example",
  "token_endpoint": "https://id.harborpine.example/token",
  "revocation_endpoint": "https://id.harborpine.example/revoke",
  // Poppy 1.0 reads this member; Enna reads the next one.
  "protected_resources": ["https://harborpine.example"],
  "enna_domains": ["harborpine.example"]
}
```

## 12.5 The link with poppy.json

This link is part of the optional bridge of [section 15.1](relationships-and-mappings.md). An organization that serves both people's agents through Poppy and Enna work links the two documents both ways:

- In `poppy.json`, `extensions` has the key `businessagentprotocol.org/enna`. As for every Poppy extension, its value is a list with one entry for each version. The entry whose `version` is `"0.2"` has a `url`, the address of this document. An agent that does not know the extension ignores it, as Poppy requires, so nothing about Enna is asked of it.
- In `enna.json`, `poppy.poppy_json` is the URL of its `poppy.json`.

A Consumer that has fetched both MUST check the link. When the first check fails, none of the others is made. The last three are a ladder: each is made only when the one before it holds.

| Check | Otherwise |
| --- | --- |
| `enna.json` has a `poppy` member. | `reference_unresolved` at `/poppy` |
| `poppy.poppy_json` equals the URL `poppy.json` was fetched from. | `reference_unresolved` at `/poppy/poppy_json` |
| `poppy.json`'s `organization.domain` equals `enna.json`'s, without regard to ASCII case. | `domain_mismatch` at `/poppy/poppy_json` |
| `poppy.json`'s `businessagentprotocol.org/enna` is a list. | `reference_unresolved` at `/poppy/poppy_json` |
| The list has an entry whose `version` is `"0.2"`. | `unsupported_version` at `/poppy/poppy_json` |
| That entry's `url` is `https://{organization.domain}/.well-known/enna.json`, compared as in [12.2](discovery.md). | `reference_unresolved` at `/poppy/poppy_json` |

Poppy requires an extension that is not defined with the protocol to be named after a domain its definer controls. This specification uses its canonical domain, `businessagentprotocol.org`, and the project controls that domain (decision 5 of the repository's `GOVERNANCE.md`).

Harbor & Pine's `poppy.json`, with the link to its `enna.json`:

```jsonc
{
  "protocol_version": "1.0",
  "organization": { "name": "Harbor & Pine", "domain": "harborpine.example" },
  "auth": { "issuer": "https://id.harborpine.example" },
  "agent": {
    "protocols": [
      {
        "type": "poppy",
        "endpoint": "https://harborpine.example/poppy/conversations",
        "description": "Your workspaces, plan and access"
      }
    ]
  },
  "extensions": {
    "operations": [{ "version": "3" }],
    "businessagentprotocol.org/enna": [
      { "version": "0.2", "url": "https://harborpine.example/.well-known/enna.json" }
    ]
  }
}
```

## 12.6 Conformance claims

`conformance` states what the organization claims under [section 13](conformance.md):

| Member | Type | Required | Meaning |
| --- | --- | --- | --- |
| `classes` | array, at least one, distinct | Yes | `producer`, `consumer`, `enforcement_point` and `evaluator`. |
| `level` | enum | Yes | `essential`, `controlled` or `assured`. |
| `profiles` | array of distinct profile identifiers | No | The profiles it implements. |
| `self_declared` | `true` | Yes | Always `true`: every claim is the organization's own. |
| `statement_url` | HTTPS URL | Yes | A statement that explains the claim, its scope and its evidence. |

Enna has no certification, no certifying body and no registry of conforming implementations. A claim in `enna.json` is the publisher's statement and nothing more. The statement gives the values this specification asks an implementation to state, such as its clock tolerance ([section 13.4](conformance.md)). A Consumer SHOULD read the statement before relying on a claim, and MUST NOT treat a claim as proof that any particular action was authorized.

## 12.7 Order of checks

A Consumer checks a discovery document in this order: decoding ([section 2.1](conventions.md)), the shape (a JSON object, otherwise `schema_violation` at `""`), the version, the schema, then its critical extensions, the domain rule, then, when it has them, the issuer cross-check and the link with `poppy.json`. It stops after a failing schema check; the later checks are reported together.

## 12.8 Listing the document in an AI Catalog

An AI Catalog is a JSON list of an organization's AI resources, each with an identifier, a type and a URL (AI Catalog 0.9, a release candidate for 1.0, checked 2026-12-22). An organization that publishes one can list its `enna.json` in it, under the type `application/enna+json`:

```jsonc
{
  "specVersion": "0.9",
  "entries": [
    {
      "identifier": "urn:air:harborpine.example:enna",
      "type": "application/enna+json",
      "displayName": "Harbor & Pine: how our agents take on work",
      "url": "https://harborpine.example/.well-known/enna.json"
    }
  ]
}
```

- The entry's `url` is the well-known address of [12.2](discovery.md). A catalog can list any address, so a Consumer that finds `enna.json` through one MUST still apply the domain rule to it. An entry in someone else's catalog says nothing about who controls the domain.
- AI Catalog lets an entry use any type, and names a few known ones. `application/enna+json` is not among them. A reader that does not know the type skips the entry.

## 12.9 Examples

Harbor & Pine's document. It lists a coding agent reachable over A2A and a support agent reachable through Poppy, names the keys that sign its statements, claims all four classes at the Essential level with the software-delivery profile, and links to its `poppy.json`.

```json
{
  "protocol_version": "0.2",
  "organization": {
    "name": "Harbor & Pine",
    "domain": "harborpine.example",
    "legal_name": "Harbor & Pine Software Ltd. (fictional)",
    "jurisdiction": "GB"
  },
  "auth": {
    "issuer": "https://id.harborpine.example"
  },
  "jwks_uri": "https://id.harborpine.example/enna/jwks.json",
  "agents": [
    {
      "client_id": "https://agents.harborpine.example/coding",
      "role": "coding",
      "accepts": [
        "software-delivery/0.2"
      ],
      "transports": {
        "a2a": {
          "agent_card": "https://agents.harborpine.example/coding/agent-card.json"
        }
      }
    },
    {
      "client_id": "https://agents.harborpine.example/support",
      "role": "support",
      "accepts": [
        "harborpine.example/provisioning"
      ],
      "transports": {
        "poppy": {
          "endpoint": "https://harborpine.example/poppy/conversations"
        }
      }
    }
  ],
  "conformance": {
    "classes": [
      "producer",
      "consumer",
      "enforcement_point",
      "evaluator"
    ],
    "level": "essential",
    "profiles": [
      "software-delivery/0.2"
    ],
    "self_declared": true,
    "statement_url": "https://harborpine.example/enna/conformance"
  },
  "approvals": {
    "modes": [
      "interactive",
      "poppy_approval"
    ],
    "verifiable": false
  },
  "delegation": {
    "max_depth": 1
  },
  "receipts": {
    "retention_seconds": 31536000
  },
  "contacts": {
    "security": "mailto:security@harborpine.example"
  },
  "policies": {
    "privacy": "https://harborpine.example/privacy"
  },
  "poppy": {
    "poppy_json": "https://harborpine.example/.well-known/poppy.json"
  }
}
```

The specification's own site serves a discovery document about itself. It publishes the specification, runs no agents and claims no conformance, so its document says who it is, in `description` what it covers, and in `contacts` where to report a security problem: GitHub's private vulnerability reporting on the specification's public repository.

```json
{
  "protocol_version": "0.2",
  "description": "Publishes the Enna specification, version 0.2. Runs no agents and claims no conformance.",
  "organization": {
    "name": "Enna: the Business Agent Protocol",
    "domain": "businessagentprotocol.org"
  },
  "contacts": {
    "security": "https://github.com/furthermachines/enna/security/advisories/new"
  }
}
```
