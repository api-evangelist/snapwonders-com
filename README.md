# snapWONDERS

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

snapWONDERS is an Australian online service for photo and video forensic analysis. It starts from one stand: anything in a file can be forged, so no single check can prove a photo or video is real or fake. Instead, snapWONDERS accounts for every byte in the file and weighs many independent signals together (metadata, compression and device fingerprints, Content Credentials, a trained pixel analysis and the structure of the file itself) to tell the file's story and show how sure the evidence is. Each report gives two grades, Authenticity and Exposure, with evidence maps. The same team runs snapWONDERS Vaultify, a steganography service that hides an encrypted file inside a photo or video, and a file conversion service. Everything is also available to developers through a public API, SDKs for Python, JavaScript, PHP and Go, and an MCP server for AI assistants. snapWONDERS is a business name of Golden Software Engineers Pty Ltd and is based in Melbourne, Australia.

**Areas:** Forensics · Steganography · Media Conversion · Privacy · Open Source

## snapWONDERS on APIs.io

Everything profiled for snapWONDERS is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/snapwonders-com/](https://apis.io/providers/snapwonders-com/)** — or go straight to one of the APIs or properties below.

### APIs (8)

- [snapwonders-com Analyse API](https://apis.io/apis/snapwonders-com/snapwonders-com-analyse-api/) — **Analyse images and videos for forensic integrity.** Detects faces, text regions, watermarks, and manipulation artefacts. Returns a per-file forensic grade…
- [snapwonders-com Convert API](https://apis.io/apis/snapwonders-com/snapwonders-com-convert-api/) — **Convert images, videos, and PDFs to different formats.** Supports format conversion, quality control, image resize, video resolution cap, metadata…
- [snapwonders-com Hide API](https://apis.io/apis/snapwonders-com/snapwonders-com-hide-api/) — **Conceal content inside a cover image.** The output is a stego image visually identical to the original cover that carries an encrypted hidden payload. All…
- [snapwonders-com MCP API](https://apis.io/apis/snapwonders-com/snapwonders-com-mcp-api/) — Model Context Protocol endpoint for AI agent integration. 19 tools across steganography (`vaultify_*`), forensic analysis (`snapwonders_analyse_*`), and…
- [snapwonders-com Media Upload - Direct API](https://apis.io/apis/snapwonders-com/snapwonders-com-media-upload-direct-api/) — **Start here.** One request per file: `POST /api/upload` with the file as the request body and four plain headers (`X-Api-Key`, `X-Upload-Uid`,…
- [snapwonders-com Media Upload - TUS Resumable API](https://apis.io/apis/snapwonders-com/snapwonders-com-media-upload-tus-resumable-api/) — The [TUS](https://tus.io) resumable protocol at `/api/tus` — several requests per file: `POST` to create the upload, `PATCH` to send chunks, `HEAD` to query…
- [snapwonders-com Reveal API](https://apis.io/apis/snapwonders-com/snapwonders-com-reveal-api/) — **Extract hidden content from a stego image.** Requires the same password used when the content was originally hidden. All endpoints require `X-Api-Key`.…
- [snapwonders-com Status API](https://apis.io/apis/snapwonders-com/snapwonders-com-status-api/) — Service health endpoint. No authentication required.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (2)

Model Context Protocol servers that expose the API to agents.

- [Moved to /providers/snapwonders-com/](https://apis.io/servers/snapwonders-com/snapwonders-com-mcp-yml/)
- [snapWONDERS MCP server](https://apis.io/servers/snapwonders-com/snapwonders-mcp-server/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [snapWONDERS Agentic Access](https://apis.io/agentic-access/snapwonders-com/snapwonders-com-agentic-access/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Snapwonders Com Context](https://apis.io/jsonld/snapwonders-com/snapwonders-com-context/)

#### Overlays (9)

OpenAPI overlays, including conversational phrasing for each operation.

- [snapWONDERS Analyse Api Phrasing Overlay](https://apis.io/overlays/snapwonders-com/snapwonders-com-analyse-api-phrasing-overlay/)
- [snapWONDERS Convert Api Phrasing Overlay](https://apis.io/overlays/snapwonders-com/snapwonders-com-convert-api-phrasing-overlay/)
- [snapWONDERS Hide Api Phrasing Overlay](https://apis.io/overlays/snapwonders-com/snapwonders-com-hide-api-phrasing-overlay/)
- [snapWONDERS Mcp Api Phrasing Overlay](https://apis.io/overlays/snapwonders-com/snapwonders-com-mcp-api-phrasing-overlay/)
- [snapWONDERS Media Upload Direct Api Phrasing Overlay](https://apis.io/overlays/snapwonders-com/snapwonders-com-media-upload-direct-api-phrasing-overlay/)
- [snapWONDERS Media Upload Tus Resumable Api Phrasing Overlay](https://apis.io/overlays/snapwonders-com/snapwonders-com-media-upload-tus-resumable-api-phrasing-overlay/)
- [snapWONDERS Openapi Overlay](https://apis.io/overlays/snapwonders-com/snapwonders-com-openapi-overlay/)
- [snapWONDERS Reveal Api Phrasing Overlay](https://apis.io/overlays/snapwonders-com/snapwonders-com-reveal-api-phrasing-overlay/)
- [snapWONDERS Status Api Phrasing Overlay](https://apis.io/overlays/snapwonders-com/snapwonders-com-status-api-phrasing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [snapWONDERS API Rules](https://apis.io/rules/snapwonders-com/snapwonders-com-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [snapWONDERS Authentication](https://apis.io/security/snapwonders-com/snapwonders-com-authentication/)
- [snapWONDERS Domain Security](https://apis.io/security/snapwonders-com/snapwonders-com-domain-security/)
- [snapWONDERS Vulnerability Disclosure](https://apis.io/security/snapwonders-com/snapwonders-com-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [snapWONDERS Scopes](https://apis.io/scopes/snapwonders-com/snapwonders-com-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [snapWONDERS Plans Pricing](https://apis.io/plans/snapwonders-com/snapwonders-com-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [snapWONDERS Rate Limits](https://apis.io/rate-limits/snapwonders-com/snapwonders-com-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://snapwonders.com/)
- [Documentation](https://snapwonders.com/developers)
- [Getting started](https://snapwonders.com/developers#getting-started)
- [API reference](https://snapwonders.com/api)
- [Pricing](https://snapwonders.com/pricing)
- [Sign up](https://snapwonders.com/signup)
- [Changelog](https://snapwonders.com/developers/changelog)
- [Security](https://snapwonders.com/vulnerability-disclosure-policy)
- [Terms of service](https://snapwonders.com/terms-of-service)
- [Privacy policy](https://snapwonders.com/privacy-policy)
- [GitHub](https://github.com/snapWONDERS)
- [Status](https://snapwonders.com/developers/status)

## API Evangelist rating

**Kin Score 57.6** — strong · rubric 0.43.0 · scored 2026-12-26

| Facet | Score |
|---|---|
| Discoverability | 91.7 |
| Contract quality | 56.1 |
| Contract governance | 22.0 |
| Operational transparency | 54.8 |
| Developer ergonomics | 62.1 |
| Access clarity | 51.1 |

**Agent readiness 58.2** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | verified |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | — |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | conformant |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | yes |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | na |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | hosted |
| Model Metadata | na |
| Per Operation Cost Declared | na |
| Ratelimit Headers Declared | full |

**Regulatory alignment 33.1** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/snapwonders-com/](https://apis.io/providers/snapwonders-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for snapWONDERS: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/snapwonders-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
