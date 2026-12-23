# Enna: the Business Agent Protocol

**Version 0.2, released 2026-12-22. Open for discussion and contributions.** This repository holds the specification as its site, https://businessagentprotocol.org, publishes it: the text, the JSON Schemas and the conformance kit. New here? [Start with one page](https://businessagentprotocol.org/start/), then read [the overview](spec/v0.2/overview.md).

## What Enna is

Enna, the Business Agent Protocol, is an open specification for recording agent work done for organizations: what was wanted, who answers for it, what the agents were allowed to do and did, how the result was judged, and whether the owner accepted it. It is vendor-neutral, and proposes five JSON objects that can travel with the work across tools and companies: a work contract, a scoped context manifest, an authority binding, an execution receipt and an evaluation result.

The hypothesis is that these five objects make agent work easier to hand off, inspect, evaluate and accept. This specification makes the hypothesis testable; it does not prove it. A work contract and an evaluation result are enough to start, and actions recorded in other formats can be cited. The specification says how Enna relates to the Personal Agent Protocol (Poppy), MCP, A2A, OAuth, AAuth, AP2 and others without replacing them.

Enna is a founder-led specification started by [Further Machines](https://furthermachines.ai), which intends to implement it. It is not ratified, registered or certified, it claims no adopters, and implementing it needs nothing from Further Machines. [`GOVERNANCE.md`](GOVERNANCE.md) says who decides and how that could change.

## What is in this repository

| Path | What it holds |
| --- | --- |
| `spec/v0.2/*.md` | The specification text, one file per page: the same Markdown the site serves beside each page, whose links to other pages work here too |
| `spec/v0.2/schemas/` | The JSON Schemas (2020-12) |
| `spec/v0.2/fixtures/` | The conformance fixtures, in `valid/` and `invalid/`, and the test vectors for canonical forms, digests and signatures, in `vectors/` |
| `spec/v0.2/catalogs/` | The specification's tables in JSON: the error codes, the lifecycle, the identifiers, the profiles and the extensions |
| `spec/v0.2/manifest.json` | Every other file under `spec/v0.2/`, with its SHA-256, media type and license |
| `spec/v0.1/` | The first version, laid out the same way. Version 0.2 supersedes it |
| [`CHANGELOG.md`](CHANGELOG.md) | Every change to the specification, its schemas, the reference implementation and the site |
| [`AGENTS.md`](AGENTS.md) | Instructions for coding agents that read, implement or check Enna. The site serves the same file |

The schemas, fixtures, vectors and catalogs are the specification's machine-readable parts. The conformance kit's section, [`spec/v0.2/conformance-kit.md`](spec/v0.2/conformance-kit.md), says how to use them: what each file holds, how to run the fixtures against an implementation in any language, and how to check a download against the manifest.

## How this repository is made

It is generated from the project's build at each release. Its files under `spec/` are the site's, byte for byte: `spec/v0.2/<path>` here is `https://businessagentprotocol.org/spec/v0.2/<path>` there, and each version's `manifest.json` gives the SHA-256 of every file, so anyone can check either copy against it. Its `.gitattributes` keeps git from changing line ends, so a clone holds the same bytes on any system. The TypeScript reference implementation and the site's code are not here; they stay in the project's private build repository.

## Taking part

- **Questions and proposals** go in [issues](https://github.com/furthermachines/enna/issues). [`CONTRIBUTING.md`](CONTRIBUTING.md) says what makes a good one.
- **Pull requests are not merged here.** The repository is regenerated from the project's build at each release, and whether contributors to the specification text make a patent commitment is undecided ([`GOVERNANCE.md`](GOVERNANCE.md), "How governance could evolve").
- **Security problems** are reported privately, through GitHub's private vulnerability reporting or by email to <security@businessagentprotocol.org>, as [`SECURITY.md`](SECURITY.md) says, never in a public issue.
- **Conduct** in the project's spaces, this repository's issues included, follows [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md). Report a conduct problem by email, to <conduct@businessagentprotocol.org>.

## License

The JSON files under `spec/` (the schemas, fixtures, vectors, catalogs and manifest) are under the [Apache License 2.0](LICENSE). The specification text, the Markdown files under `spec/`, and this repository's documents are under [CC BY 4.0](LICENSE-CC-BY-4.0). `manifest.json` names the license of each file, and [`LICENSING.md`](LICENSING.md) says which license covers what, and how patents and the specification's examples are handled.

The names Enna and Business Agent Protocol are not licensed, and are not claimed to be cleared or registered.
