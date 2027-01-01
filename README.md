# Admin By Request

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

Admin By Request is a Denmark-headquartered cybersecurity company whose zero-trust platform manages local administrator rights. Its products are Endpoint Privilege Management (just-in-time admin elevation, Run As Admin, AI and manual approval workflows, audit logging), Secure Remote Access and Web Access Management, all administered from a cloud portal. The company publishes a Public API, served from regional data-center hosts (dc1api through dc6api.adminbyrequest.com), with Auditlog, Events, Inventory and Requests APIs. It also offers webhooks and integrations such as ServiceNow, Microsoft Sentinel and MetaDefender.

**Areas:** Company · Cybersecurity · Privileged Access Management · Endpoint Privilege Management · Zero Trust · Remote Access · Compliance · Audit Logs

## Admin By Request on APIs.io

Everything profiled for Admin By Request is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/adminbyrequest-com/](https://apis.io/providers/adminbyrequest-com/)** — or go straight to one of the APIs or properties below.

### APIs (5)

- [Admin By Request Auditlog API](https://apis.io/apis/adminbyrequest-com/admin-by-request-auditlog-api/) — Reads the audit log of elevated sessions and Run As Admin activity, as a full list, a delta feed, a single entry, or filtered per computer or per user. All…
- [Admin By Request Events API](https://apis.io/apis/adminbyrequest-com/admin-by-request-events-api/) — Reads events recorded for security-relevant activities on endpoints, as a list, a single event, or filtered per computer or per user. All operations are…
- [Admin By Request Inventory API](https://apis.io/apis/adminbyrequest-com/admin-by-request-inventory-api/) — Reads the computer inventory, individual computers by id or computer name, their PIN codes, and sets or removes a computer's owner. All operations are…
- [Admin By Request Requests API](https://apis.io/apis/adminbyrequest-com/admin-by-request-requests-api/) — Reads the queue of pending elevation requests and approves (PUT) or denies (DELETE) a request by id. All operations are prefixed with the tenant's…
- [Admin By Request API](https://apis.io/apis/adminbyrequest-com/adminbyrequest-com-api/) — Admin By Request API as documented publicly. Contract generated from the documentation by API Evangelist (2026-12-31); not the provider's own document.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### JSON Schema (6)

The data models the API reads and writes.

- [GetAuditlogDeltaResponse](https://apis.io/schemas/adminbyrequest-com/adminbyrequest-com-get-auditlog-delta-response/)
- [GetAuditlogResponse](https://apis.io/schemas/adminbyrequest-com/adminbyrequest-com-get-auditlog-response/)
- [GetComputersWin0815AuditlogResponse](https://apis.io/schemas/adminbyrequest-com/adminbyrequest-com-get-computers-win0815-auditlog-response/)
- [GetInventoryResponse](https://apis.io/schemas/adminbyrequest-com/adminbyrequest-com-get-inventory-response/)
- [GetInventoryWin0815Response](https://apis.io/schemas/adminbyrequest-com/adminbyrequest-com-get-inventory-win0815-response/)
- [GetRequestsResponse](https://apis.io/schemas/adminbyrequest-com/adminbyrequest-com-get-requests-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Adminbyrequest Com Context](https://apis.io/jsonld/adminbyrequest-com/adminbyrequest-com-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Admin By Request API Rules](https://apis.io/rules/adminbyrequest-com/adminbyrequest-com-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Admin By Request Authentication](https://apis.io/security/adminbyrequest-com/adminbyrequest-com-authentication/)
- [Admin By Request Domain Security](https://apis.io/security/adminbyrequest-com/adminbyrequest-com-domain-security/)
- [Admin By Request Trust Center](https://apis.io/security/adminbyrequest-com/adminbyrequest-com-trust-center/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Admin By Request Plans Pricing](https://apis.io/plans/adminbyrequest-com/adminbyrequest-com-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Admin By Request Rate Limits](https://apis.io/rate-limits/adminbyrequest-com/adminbyrequest-com-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.adminbyrequest.com/en/)
- [Documentation](https://docs.adminbyrequest.com/)
- [Getting started](https://docs.adminbyrequest.com/secure-remote-access/unattended/setup.htm)
- [API reference](https://docs.adminbyrequest.com/api/public-api.htm)
- [Pricing](https://www.adminbyrequest.com/en/pricing)
- [Sign up](https://www.adminbyrequest.com/en/freeplandownload)
- [Support](https://docs.adminbyrequest.com/support/landing.htm)
- [Changelog](https://www.adminbyrequest.com/en/release-notes)
- [Blog](https://www.adminbyrequest.com/en/blogs)
- [Compliance](https://trust.adminbyrequest.com/)
- [Terms of service](https://www.adminbyrequest.com/en/terms-conditions)
- [Privacy policy](https://www.adminbyrequest.com/en/privacy)
- [Status](https://status.adminbyrequest.com/)

## API Evangelist rating

**Kin Score 61.4** — strong · rubric 0.42.1 · scored 2027-01-01

| Facet | Score |
|---|---|
| Discoverability | 71.4 |
| Contract quality | 53.5 |
| Contract governance | 79.1 |
| Operational transparency | 45.7 |
| Developer ergonomics | 46.5 |
| Access clarity | 71.9 |

**Agent readiness 23.5** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | documented (partial credit) |
| OpenAPI Examples | — |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | na |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | na |
| Model Metadata | na |

**Regulatory alignment 26.7** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/adminbyrequest-com/](https://apis.io/providers/adminbyrequest-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Admin By Request: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/adminbyrequest-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
