---
title: References
description: The normative and informative references of version 0.2, each with the version cited and the date it was checked.
order: 18
status: normative
---

# References

Each reference gives the version this specification cites. A date in the Checked column is the day the source, or its publisher's record of its status and date, was read for this version. "Not rechecked" marks long-stable references cited without being read again for this version.

## 18.1 Normative references

| Reference | Version cited | Checked |
| --- | --- | --- |
| BCP 14: RFC 2119 and RFC 8174, key words for requirement levels | March 1997 and May 2017 | 2026-12-22 |
| RFC 8259, the JSON data interchange format | Internet Standard, December 2017 | 2026-12-22 |
| RFC 7493, the I-JSON message format | Proposed Standard, March 2015 | 2026-12-22 |
| RFC 3339, date and time on the internet | Proposed Standard, July 2002, as updated by RFC 9557 (April 2024) | 2026-12-22 |
| RFC 3986, URI generic syntax | Internet Standard, January 2005 | 2026-12-22 |
| RFC 6901, JSON Pointer | Proposed Standard, April 2013 | 2026-12-22 |
| RFC 8785, JSON Canonicalization Scheme | Informational (Independent Submission), June 2020 | 2026-12-22 |
| FIPS 180-4, Secure Hash Standard (SHA-256). csrc.nist.gov/pubs/fips/180-4/upd1/final | August 2015 | 2026-12-22 |
| RFC 4648, the Base16, Base32 and Base64 data encodings, for the base64url of section 2.18 and the conformance kit's `input_base64` | Proposed Standard, October 2006 | 2026-12-22 |
| RFC 7515, JSON Web Signature | Proposed Standard, May 2015 | 2026-12-22 |
| RFC 7517, JSON Web Key | Proposed Standard, May 2015 | 2026-12-22 |
| RFC 7518, JSON Web Algorithms, for `ES256` | Proposed Standard, May 2015, as updated by RFC 9864 | 2026-12-22 |
| RFC 8037, Ed25519 in JOSE, for `EdDSA` | Proposed Standard, January 2017, as updated by RFC 9864 (October 2025). RFC 9864 deprecates the name `EdDSA` in favor of `Ed25519`; this specification keeps `EdDSA`, limited to that curve | 2026-12-22 |
| RFC 9110, HTTP semantics, for the status codes this specification names | Internet Standard, June 2022 | 2026-12-22 |
| RFC 6749, the OAuth 2.0 authorization framework, for the shape of the error response | Proposed Standard, October 2012 | 2026-12-22 |
| JSON Schema 2020-12, Core and Validation | draft-bhutton-json-schema-01 and draft-bhutton-json-schema-validation-01, 2022-06-10 | 2026-10-10; its meta-schema was fetched on 2026-12-22 |
| ECMA-262, ECMAScript language specification, for the regular expressions of section 2.14, in which `$` matches only at the end of the input when the `m` flag is not set. 262.ecma-international.org/17.0 | 17th edition, June 2026 | 2026-12-22 |
| ISO 4217, currency codes | List One as published by SIX on 2026-09-17; the standard's edition could not be confirmed on iso.org | 2026-12-22 |
| ISO 3166, country and subdivision codes (for `jurisdiction`) | | Not rechecked |
| RFC 8615, well-known URIs | Proposed Standard, May 2019 | 2026-12-22 |
| RFC 8414, OAuth 2.0 authorization server metadata | Proposed Standard, June 2018 | 2026-12-22 |
| W3C Trace Context Level 1 | Recommendation, 2021-11-23 | 2026-12-22 |
| A2A (Agent2Agent) protocol. a2a-protocol.org/latest/specification | Protocol version 1.0: release v1.0.0 (2026-03-12) and v1.0.1 (2026-05-28); task states from `specification/a2a.proto` at v1.0.1 | 2026-12-22 |
| Personal Agent Protocol (Poppy), specification, for the optional bridge of section 15.1 only. personalagentprotocol.org/docs/1.0/spec | Version 1.0, published 2026-11-14 | 2026-12-22 |
| Poppy, operations extension, for the same bridge only. personalagentprotocol.org/docs/1.0/extensions/operations | Version 3, with Poppy 1.0 | 2026-12-22 |

Poppy publishes each version at its own address and keeps a changelog. These are the SHA-256 digests of the Markdown form of its pages, as served on 2026-12-22, so that a reader can tell whether the text this specification read has changed:

| Page | Bytes | SHA-256 |
| --- | --- | --- |
| personalagentprotocol.org/docs/1.0/spec.md | 165333 | `137f02164167026443fb2c29b699e6bfb97f3a292f40d1abeee7924c10e1dd53` |
| personalagentprotocol.org/docs/1.0/extensions/operations.md | 38581 | `01c861db59f3693ff1a798558b0fb75347c3d6adbed18a6f254c7cd66fdf5221` |
| personalagentprotocol.org/docs/changelog.md | 134998 | `c7cf07a58b1a60d563f051fe00294d56be7d2e7458d7b9ddc40b9e0405c87464` |

Every rule of this specification is stated in its own text. Only the bridge of [section 15.1](relationships-and-mappings.md) depends on Poppy's.

## 18.2 Informative references

| Reference | Version cited | Checked |
| --- | --- | --- |
| Model Context Protocol. modelcontextprotocol.io/specification | Revision 2026-07-28, including its authorization pages and security best practices; tasks extension v0.2.3 (2026-11-04, a prerelease) | 2026-12-22 |
| MCP authorization extensions. github.com/modelcontextprotocol/ext-auth | Enterprise-Managed Authorization, stable; DPoP Profile, experimental | 2026-12-22 |
| Identity Assertion JWT Authorization Grant (ID-JAG) | draft-ietf-oauth-identity-assertion-authz-grant-06, 2026-10-31 | 2026-12-22 |
| OAuth Client ID Metadata Document | draft-ietf-oauth-client-id-metadata-document-03, 2026-11-02 | 2026-12-22 |
| OAuth actor profile | draft-ietf-oauth-actor-profile-00, 2026-12-18 | 2026-12-22 |
| RFC 10092, OAuth Identity and Authorization Chaining Across Domains | Proposed Standard, December 2026 | 2026-12-22 |
| RFC 8693, OAuth 2.0 Token Exchange | Proposed Standard, January 2020 | 2026-12-22 |
| RFC 9396, OAuth 2.0 Rich Authorization Requests | Proposed Standard, May 2023 | 2026-12-22 |
| RFC 8707, Resource Indicators for OAuth 2.0 | Proposed Standard, February 2020 | 2026-12-22 |
| RFC 9449, OAuth 2.0 Demonstrating Proof of Possession (DPoP) | Proposed Standard, September 2023 | 2026-12-22 |
| RFC 6750, OAuth 2.0 Bearer Token Usage | Proposed Standard, October 2012 | 2026-12-22 |
| RFC 7009, OAuth 2.0 Token Revocation | Proposed Standard, August 2013 | 2026-12-22 |
| RFC 9728, OAuth 2.0 Protected Resource Metadata | Proposed Standard, April 2025 | 2026-12-22 |
| RFC 8725, JSON Web Token best current practices, a source for the header rules of section 2.18 | Best Current Practice, February 2020 | 2026-12-22 |
| Token Status List | draft-ietf-oauth-status-list-22, 2026-12-15; not yet an RFC | 2026-12-22 |
| RFC 9651, Structured Field Values for HTTP, for the header in the example of section 15.1 | Proposed Standard, September 2024 | 2026-12-22 |
| RFC 9457, Problem Details for HTTP APIs | Proposed Standard, August 2023 | 2026-12-22 |
| RFC 6902, JSON Patch, for the conformance kit's patches | Proposed Standard, April 2013 | 2026-12-22 |
| POSIX, base definitions, section 4.19, "Seconds Since the Epoch", in which every day is exactly 86400 seconds, for the leap second of section 2.7. pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap04.html | IEEE Std 1003.1-2024, The Open Group Base Specifications Issue 8 | 2026-10-11 |
| RE2 regular expression syntax, for section 2.14: `$` matches at the end of the text, like `\z`, and `\Z` is not supported. github.com/google/re2/wiki/Syntax | The wiki page as last edited on 2023-08-11 | 2026-12-22 |
| PCRE2, the pcre2pattern documentation, for section 2.14: `$` also matches before a newline at the end of the subject unless `PCRE2_DOLLAR_ENDONLY` is set. pcre.org/current/doc/html/pcre2pattern.html | Release 10.50 (2026-12-15) | 2026-12-22 |
| OpenID AuthZEN Authorization API | 1.0, OpenID Final Specification, approved January 2026 | 2026-12-22 |
| AuthZEN profile drafts, among them the binding for rich authorization requests. github.com/openid/authzen | Working-group drafts, none final | 2026-12-22 |
| AAuth Protocol. openid.net/specs/aauth-protocol-1_0.html | 1.0, draft 00, 2026-12-06 | 2026-12-22 |
| Agent Payments Protocol (AP2) | v0.2.0, 2026-04-28 | 2026-12-22 |
| Agent Action Capsule | draft-mih-scitt-agent-action-capsule-07, 2026-12-19, an individual Internet-Draft | 2026-12-22 |
| TRACE. github.com/agentrust-io/trace-spec | v0.2, a draft in developer preview | 2026-12-22 |
| RFC 9943, An Architecture for Trustworthy and Transparent Digital Supply Chains (SCITT) | Proposed Standard, June 2026 | 2026-12-22 |
| RFC 9942, COSE Receipts | Proposed Standard, June 2026 | 2026-12-22 |
| WIMSE, AI agent authentication and authorization | draft-ietf-wimse-aims-01, 2026-11-02 | 2026-12-22 |
| W3C PROV-O | Recommendation, 2013-04-30 | 2026-12-22 |
| PROV-JSON | W3C Member Submission, 2013-04-24 | 2026-12-22 |
| in-toto Attestation Framework | Spec v1, repository release v1.2.0 (2026-03-18); Statement `https://in-toto.io/Statement/v1` | 2026-12-22 |
| DSSE, Dead Simple Signing Envelope | v1.0.2 (2024-05-10) | 2026-12-22 |
| SLSA | Specification v1.2; provenance predicate `https://slsa.dev/provenance/v1` | 2026-12-22 |
| OpenTelemetry semantic conventions | v1.46.0 (2026-12-14); GenAI conventions v0.1.0 (2026-11-21), in Development status, from `open-telemetry/semantic-conventions-genai` | 2026-12-22 |
| AI Catalog. github.com/Agent-Card/ai-catalog | v0.9 (2026-11-22), a release candidate for 1.0 | 2026-12-22 |
| IANA Well-Known URIs registry | Last updated 2026-12-10 | 2026-12-22 |
| IANA OAuth parameters and media types registries | Last updated 2026-11-10 and 2026-12-17 | 2026-12-22 |
| Well-known URI registry guidance, github.com/protocol-registries/well-known-uris | README and checklist, last changed 2026-12-15 | 2026-12-22 |

The project's research notes, in the project's private build repository, record what each source said on the date it was checked, with the URLs read.
