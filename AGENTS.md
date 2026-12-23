# AGENTS.md

Instructions for coding agents that read, implement or check Enna, the Business Agent Protocol. This file is at the root of the public repository, [furthermachines/enna](https://github.com/furthermachines/enna), and at [businessagentprotocol.org/AGENTS.md](https://businessagentprotocol.org/AGENTS.md).

## What Enna is

Enna is an open specification of a record for agent work done for organizations: what was wanted, who answers for it, what the agents were allowed to do and did, how the result was judged, and whether the owner accepted it. The record is five JSON objects: a work contract, a scoped context manifest, an authority binding, an execution receipt and an evaluation result.

Version 0.2 is the current version. Version 0.1 is superseded and incompatible with it: do not implement version 0.1, and do not mix its rules with those of 0.2.

## Where things are

Every path is the same in the repository and on the site: `spec/v0.2/overview.md` in a checkout is `https://businessagentprotocol.org/spec/v0.2/overview.md`.

| Path | What it holds |
| --- | --- |
| `spec/v0.2/overview.md` | What Enna is and is not, its status, and the terms it uses. Start here |
| `spec/v0.2/` | The specification, one Markdown file per section |
| `spec/v0.2/schemas/` | The JSON Schemas (2020-12) |
| `spec/v0.2/fixtures/valid/` | Documents that pass, and `index.json`, which says how to check each |
| `spec/v0.2/fixtures/invalid/` | Cases that fail, each with the (code, path) pairs its check reports |
| `spec/v0.2/fixtures/vectors/` | Test vectors for canonical forms, digests and signatures |
| `spec/v0.2/catalogs/` | The specification's tables in JSON: error codes, lifecycle, identifiers, profiles and extensions |
| `spec/v0.2/manifest.json` | Every other file of the version, with its SHA-256, media type and license |
| `spec/v0.2/conformance-kit.md` | How to run the fixtures and the vectors against an implementation in any language |
| `spec/v0.2/conformance-checklist.md` | Every requirement, by conformance class and assurance level |
| `spec/v0.1/` | The superseded first version, kept as a record |

Two more files are on the site only: [llms.txt](https://businessagentprotocol.org/llms.txt), an index of the site for agents, and [llms-full.txt](https://businessagentprotocol.org/llms-full.txt), the whole specification in one file.

## Implementing Enna

There is no package to install. The TypeScript reference implementation is not published, and nothing in the specification needs it: implement from the files above, in any language. The site's guide is [Implement Enna](https://businessagentprotocol.org/implement/).

1. Read `spec/v0.2/overview.md` and `spec/v0.2/conventions.md`, then the section of each object you will produce or read. A work contract and an evaluation result are the smallest conforming set; the other three objects are needed only by a party that issues them.
2. Choose the conformance classes (one or more of Producer, Consumer, Enforcement point and Evaluator) and the assurance level (Essential, Controlled or Assured) before writing code. `spec/v0.2/conformance.md` defines them, and `spec/v0.2/conformance-checklist.md` lists what each requires.
3. Validate each document against its schema in `spec/v0.2/schemas/`. A document that passes its schema is not yet a valid record: the rules across a whole record are in `spec/v0.2/invariants.md`, and the order of validation in `spec/v0.2/envelope-and-errors.md`.
4. Run the conformance kit as `spec/v0.2/conformance-kit.md` describes. A Consumer that claims conformance reports no (code, path) pair for a valid fixture, and at least every expected pair for an invalid one, for the kinds of document it validates.
5. Check canonical forms, digests and signatures against the test vectors in `spec/v0.2/fixtures/vectors/`.
6. Read error codes, lifecycle states, identifier prefixes, profiles and extensions from `spec/v0.2/catalogs/`, not from a copy of the text.

Rules that are easy to get wrong:

- Reject unsupported versions, unknown members and unsupported critical extensions.
- Report `unknown`, never `failed`, while an outcome is not known, and never treat `unknown` as satisfying anything.
- Never treat a digest or a conformance claim as proof that an action was authorized.
- Never replace an issued revision.
- MUST, SHOULD and MAY mean what BCP 14 says, and only in capitals. A file whose front matter says `status: informative` contains no requirements.

When the text is unclear or two parts disagree, say so and [open an issue](https://github.com/furthermachines/enna/issues). Do not guess a rule, and do not invent a member, an error code or an extension.

## Checking a copy

`spec/v0.2/manifest.json` gives the SHA-256 of every other file of the version. To check a download or a checkout, compute the SHA-256 of each file's bytes as they are, before parsing them or changing their line ends, and compare it with the manifest's. A hash shows that a file is unchanged only against a manifest you already trust.

## Working in the public repository

- The repository is generated from the project's build at each release. Do not edit a file under `spec/v0.2/` or `spec/v0.1/`: an edited file no longer matches the manifest or the site.
- Pull requests are not merged. Propose a change or ask a question in [an issue](https://github.com/furthermachines/enna/issues); [CONTRIBUTING.md](https://github.com/furthermachines/enna/blob/main/CONTRIBUTING.md) says what makes a good one.
- Report a security problem privately, as [SECURITY.md](https://github.com/furthermachines/enna/blob/main/SECURITY.md) says, never in a public issue.
- From version 0.2 on, a published version does not change in a way that affects an implementer; section 1.4 records the one exception. A change to a rule is a new version, at a new address.

## Writing about Enna

- Call it Enna, or Enna, the Business Agent Protocol. Do not abbreviate the long name.
- Enna 0.2 is a released version of an open specification, published by [Further Machines](https://furthermachines.ai). No standards body has reviewed or ratified it, and no adoption is claimed.
- A conformance claim is the claimant's own statement. There is no certification, no registry of conforming implementations and no badge: never describe an implementation as certified, endorsed or approved.
- Enna is not affiliated with the Personal Agent Protocol (Poppy) or with any other project it points to.

## License

The specification's text is under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The schemas, fixtures, vectors, catalogs and manifests are under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). The names Enna and Business Agent Protocol are not licensed.
