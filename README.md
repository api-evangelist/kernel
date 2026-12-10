# Kernel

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

Kernel is browser infrastructure for AI agents and automations. It runs sandboxed cloud Chromium browsers that spin up in under 30ms, with Playwright execution, computer-use controls, managed authentication into third-party sites, reusable browser profiles, proxies, pre-warmed browser pools, session replays, live telemetry, and a serverless App platform for deploying and invoking agent actions. Kernel exposes a REST API (OpenAPI 3.1, 135 operations across 22 tags), first-party TypeScript, Python and Go SDKs, a CLI, and a centrally hosted MCP server so agents can drive real browsers. Backed by General Catalyst.

**Areas:** Company · Browser Automation · Web Agents · Browser Infrastructure · AI Agents · Playwright · Cloud Browser · Computer Use · MCP · Managed Auth

## Kernel on APIs.io

Everything profiled for Kernel is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/kernel/](https://apis.io/providers/kernel/)** — or go straight to one of the APIs or properties below.

### APIs (31)

- [Kernel API Keys API](https://apis.io/apis/kernel/kernel-api-keys-api/) — Create and manage API keys for organization and project-scoped access.
- [Kernel Apps API](https://apis.io/apis/kernel/kernel-apps-api/) — List applications and versions.
- [Kernel Audit Logs API](https://apis.io/apis/kernel/kernel-audit-logs-api/) — Read audit log records for the authenticated organization.
- [Kernel Browser Computer Controls API](https://apis.io/apis/kernel/kernel-browser-computer-controls-api/) — Control mouse, keyboard, and screen on the browser instance.
- [Kernel Browser Filesystem API](https://apis.io/apis/kernel/kernel-browser-filesystem-api/) — Read, write, and manage files on the browser instance.
- [Kernel Browser Logs API](https://apis.io/apis/kernel/kernel-browser-logs-api/) — Stream logs from the browser instance.
- [Kernel Browser Playwright API](https://apis.io/apis/kernel/kernel-browser-playwright-api/) — Execute Playwright code against the browser instance.
- [Kernel Browser Pools API](https://apis.io/apis/kernel/kernel-browser-pools-api/) — Create and manage browser pools for acquiring and releasing browsers.
- [Kernel Browser Processes API](https://apis.io/apis/kernel/kernel-browser-processes-api/) — Execute and manage processes on the browser instance.
- [Kernel Browser Replays API](https://apis.io/apis/kernel/kernel-browser-replays-api/) — Record and manage browser session video replays.
- [Kernel Browser Telemetry API](https://apis.io/apis/kernel/kernel-browser-telemetry-api/) — Stream live telemetry events from a browser session.
- [Kernel Browsers API](https://apis.io/apis/kernel/kernel-browsers-api/) — Create and manage browser sessions.
- [Kernel Credential Providers API](https://apis.io/apis/kernel/kernel-credential-providers-api/) — Configure external credential providers like 1Password.
- [Kernel Credentials API](https://apis.io/apis/kernel/kernel-credentials-api/) — Create and manage credentials for authentication.
- [Kernel Deployments API](https://apis.io/apis/kernel/kernel-deployments-api/) — Create and manage app deployments and stream deployment events.
- [Kernel Extensions API](https://apis.io/apis/kernel/kernel-extensions-api/) — Create, list, retrieve, and delete browser extensions.
- [Kernel Invocations API](https://apis.io/apis/kernel/kernel-invocations-api/) — Invoke actions and stream or query invocation status and events.
- [Kernel Managed Auth API](https://apis.io/apis/kernel/kernel-managed-auth-api/) — Create and manage auth connections for automated credential capture and login.
- [Kernel Organization API](https://apis.io/apis/kernel/kernel-organization-api/) — Read and manage organization-level limits.
- [Kernel Profiles API](https://apis.io/apis/kernel/kernel-profiles-api/) — Create, list, retrieve, and delete browser profiles.
- [Kernel Projects API](https://apis.io/apis/kernel/kernel-projects-api/) — Create and manage projects for resource isolation within an organization.
- [Kernel Proxies API](https://apis.io/apis/kernel/kernel-proxies-api/) — Create and manage proxy configurations for routing browser traffic.
- [Kernel Authentication API](https://apis.io/apis/kernel/kernel-authentication-api/) — Inspect the identity and authorization context for the current request.
- [Kernel Browser REPL API](https://apis.io/apis/kernel/kernel-browser-repl-api/) — Execute JavaScript in the browser instance's persistent Browser REPL.
- [Kernel Browser WebMCP API](https://apis.io/apis/kernel/kernel-browser-webmcp-api/) — Discover and invoke native page tools across the browser instance.
- [Kernel Config Registry API](https://apis.io/apis/kernel/kernel-config-registry-api/) — Resolve browser and proxy recommendations for bot-protected sites.
- [Kernel Search API](https://apis.io/apis/kernel/kernel-search-api/) — Search the web and retrieve content for selected results.
- [Kernel Vaults API](https://apis.io/apis/kernel/kernel-vaults-api/) — The Vaults API from Kernel — 9 operation(s) for vaults.
- [Kernel Reports API](https://apis.io/apis/kernel/kernel-reports-api/) — Discover report types and submit typed reports against tasks.
- [Kernel Tasks API](https://apis.io/apis/kernel/kernel-tasks-api/) — Define tasks that agents work toward and link the browsers they use.
- [Kernel Workload Identity API](https://apis.io/apis/kernel/kernel-workload-identity-api/) — The Workload Identity API from Kernel, for workload identity.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Arazzo workflows (1)

Multi-step workflows that chain operations into a business task.

- [Kernel - create a browser, run Playwright, screenshot, tear down](https://apis.io/arazzos/kernel/kernel-browser-automate/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [kernel](https://apis.io/servers/kernel/kernel/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Kernel Agentic Access](https://apis.io/agentic-access/kernel/kernel-agentic-access/)

#### JSON Schema (125)

The data models the API reads and writes.

- [AddCustomWebMCPToolsRequest](https://apis.io/schemas/kernel/kernel-add-custom-web-mcptools-request/)
- [ApiKey](https://apis.io/schemas/kernel/kernel-api-key/)
- [AppVersionSummary](https://apis.io/schemas/kernel/kernel-app-version-summary/)
- [AuditLogEntry](https://apis.io/schemas/kernel/kernel-audit-log-entry/)
- [AuditLogExportDestination](https://apis.io/schemas/kernel/kernel-audit-log-export-destination/)
- [AuditLogExportDestinationTestResult](https://apis.io/schemas/kernel/kernel-audit-log-export-destination-test-result/)
- [AuthContext](https://apis.io/schemas/kernel/kernel-auth-context/)
- [BatchComputerActionRequest](https://apis.io/schemas/kernel/kernel-batch-computer-action-request/)
- [Browser](https://apis.io/schemas/kernel/kernel-browser/)
- [BrowserCurlRequest](https://apis.io/schemas/kernel/kernel-browser-curl-request/)
- [BrowserCurlResult](https://apis.io/schemas/kernel/kernel-browser-curl-result/)
- [BrowserPool](https://apis.io/schemas/kernel/kernel-browser-pool/)
- [BrowserPoolAcquireRequest](https://apis.io/schemas/kernel/kernel-browser-pool-acquire-request/)
- [BrowserPoolCreateRequest](https://apis.io/schemas/kernel/kernel-browser-pool-create-request/)
- [BrowserPoolReleaseRequest](https://apis.io/schemas/kernel/kernel-browser-pool-release-request/)
- [BrowserPoolUpdateRequest](https://apis.io/schemas/kernel/kernel-browser-pool-update-request/)
- [BrowserReplRequest](https://apis.io/schemas/kernel/kernel-browser-repl-request/)
- [BrowserReplResult](https://apis.io/schemas/kernel/kernel-browser-repl-result/)
- [BrowserReplay](https://apis.io/schemas/kernel/kernel-browser-replay/)
- [BrowserRequest](https://apis.io/schemas/kernel/kernel-browser-request/)
- [BrowserTelemetryEventEnvelope](https://apis.io/schemas/kernel/kernel-browser-telemetry-event-envelope/)
- [BrowserUpdateRequest](https://apis.io/schemas/kernel/kernel-browser-update-request/)
- [ClickMouseRequest](https://apis.io/schemas/kernel/kernel-click-mouse-request/)
- [ConfigRegistryAnalysisSummary](https://apis.io/schemas/kernel/kernel-config-registry-analysis-summary/)
- [ConfigRegistryLookupRequest](https://apis.io/schemas/kernel/kernel-config-registry-lookup-request/)
- …and 100 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Kernel Context](https://apis.io/jsonld/kernel/kernel-context/)

#### Collections (22)

Postman and Open Collection request collections.

- [Kernel API Keys API](https://apis.io/collections/kernel/open-kernel-api-keys-api/)
- [Kernel API Keys Apps API](https://apis.io/collections/kernel/open-kernel-apps-api/)
- [Kernel API Keys Audit Logs API](https://apis.io/collections/kernel/open-kernel-audit-logs-api/)
- [Kernel API Keys Browser Computer Controls API](https://apis.io/collections/kernel/open-kernel-browser-computer-controls-api/)
- [Kernel API Keys Browser Filesystem API](https://apis.io/collections/kernel/open-kernel-browser-filesystem-api/)
- [Kernel API Keys Browser Logs API](https://apis.io/collections/kernel/open-kernel-browser-logs-api/)
- [Kernel API Keys Browser Playwright API](https://apis.io/collections/kernel/open-kernel-browser-playwright-api/)
- [Kernel API Keys Browser Pools API](https://apis.io/collections/kernel/open-kernel-browser-pools-api/)
- [Kernel API Keys Browser Processes API](https://apis.io/collections/kernel/open-kernel-browser-processes-api/)
- [Kernel API Keys Browser Replays API](https://apis.io/collections/kernel/open-kernel-browser-replays-api/)
- [Kernel API Keys Browser Telemetry API](https://apis.io/collections/kernel/open-kernel-browser-telemetry-api/)
- [Kernel API Keys Browsers API](https://apis.io/collections/kernel/open-kernel-browsers-api/)
- [Kernel API Keys Credential Providers API](https://apis.io/collections/kernel/open-kernel-credential-providers-api/)
- [Kernel API Keys Credentials API](https://apis.io/collections/kernel/open-kernel-credentials-api/)
- [Kernel API Keys Deployments API](https://apis.io/collections/kernel/open-kernel-deployments-api/)
- [Kernel API Keys Extensions API](https://apis.io/collections/kernel/open-kernel-extensions-api/)
- [Kernel API Keys Invocations API](https://apis.io/collections/kernel/open-kernel-invocations-api/)
- [Kernel API Keys Managed Auth API](https://apis.io/collections/kernel/open-kernel-managed-auth-api/)
- [Kernel API Keys Organization API](https://apis.io/collections/kernel/open-kernel-organization-api/)
- [Kernel API Keys Profiles API](https://apis.io/collections/kernel/open-kernel-profiles-api/)
- [Kernel API Keys Projects API](https://apis.io/collections/kernel/open-kernel-projects-api/)
- [Kernel API Keys Proxies API](https://apis.io/collections/kernel/open-kernel-proxies-api/)

#### Overlays (29)

OpenAPI overlays, including conversational phrasing for each operation.

- [Kernel Api Keys Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-api-keys-api-phrasing-overlay/)
- [Kernel Apps Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-apps-api-phrasing-overlay/)
- [Kernel Audit Logs Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-audit-logs-api-phrasing-overlay/)
- [Kernel Authentication Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-authentication-api-phrasing-overlay/)
- [Kernel Browser Computer Controls Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-browser-computer-controls-api-phrasing-overlay/)
- [Kernel Browser Filesystem Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-browser-filesystem-api-phrasing-overlay/)
- [Kernel Browser Logs Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-browser-logs-api-phrasing-overlay/)
- [Kernel Browser Playwright Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-browser-playwright-api-phrasing-overlay/)
- [Kernel Browser Pools Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-browser-pools-api-phrasing-overlay/)
- [Kernel Browser Processes Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-browser-processes-api-phrasing-overlay/)
- [Kernel Browser Repl Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-browser-repl-api-phrasing-overlay/)
- [Kernel Browser Replays Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-browser-replays-api-phrasing-overlay/)
- [Kernel Browser Telemetry Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-browser-telemetry-api-phrasing-overlay/)
- [Kernel Browser Webmcp Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-browser-webmcp-api-phrasing-overlay/)
- [Kernel Browsers Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-browsers-api-phrasing-overlay/)
- [Kernel Config Registry Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-config-registry-api-phrasing-overlay/)
- [Kernel Credential Providers Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-credential-providers-api-phrasing-overlay/)
- [Kernel Credentials Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-credentials-api-phrasing-overlay/)
- [Kernel Deployments Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-deployments-api-phrasing-overlay/)
- [Kernel Extensions Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-extensions-api-phrasing-overlay/)
- [Kernel Invocations Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-invocations-api-phrasing-overlay/)
- [Kernel Managed Auth Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-managed-auth-api-phrasing-overlay/)
- [Kernel Openapi Overlay](https://apis.io/overlays/kernel/kernel-openapi-overlay/)
- [Kernel Organization Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-organization-api-phrasing-overlay/)
- [Kernel Profiles Api Phrasing Overlay](https://apis.io/overlays/kernel/kernel-profiles-api-phrasing-overlay/)
- …and 4 more published on APIs.io

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Kernel API Rules](https://apis.io/rules/kernel/kernel-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Kernel Authentication](https://apis.io/security/kernel/kernel-authentication/)
- [Kernel Domain Security](https://apis.io/security/kernel/kernel-domain-security/)
- [Kernel Trust Center](https://apis.io/security/kernel/kernel-trust-center/)
- [Kernel Vulnerability Disclosure](https://apis.io/security/kernel/kernel-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Kernel Scopes](https://apis.io/scopes/kernel/kernel-scopes/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [Kernel Plans Pricing](https://apis.io/plans/kernel/kernel-plans-pricing/)
- [Kernel Price Estimates](https://apis.io/plans/kernel/kernel-price-estimates/)

#### FinOps (1)

What the API costs to run, by operation.

- [Kernel Finops](https://apis.io/finops/kernel/kernel-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.kernel.sh)
- [Documentation](https://kernel.sh/docs/)
- [Getting started](https://kernel.sh/docs/introduction/)
- [API reference](https://kernel.sh/docs/api-reference/)
- [Pricing](https://www.kernel.sh/pricing)
- [Sign up](https://dashboard.onkernel.com)
- [Support](https://kernel.sh/docs/info/support)
- [Blog](https://www.kernel.sh/blog)
- [Compliance](https://www.kernel.sh/security)
- [Trust centre](https://trust.kernel.sh)
- [Terms of service](https://www.kernel.sh/docs/tos)
- [Privacy policy](https://www.kernel.sh/docs/privacy)
- [GitHub](https://github.com/kernel)
- [Status](https://status.kernel.sh)

## API Evangelist rating

**Kin Score 63.9** — strong · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 75.0 |
| Contract quality | 66.5 |
| Contract governance | 31.8 |
| Operational transparency | 40.5 |
| Developer ergonomics | 73.2 |
| Access clarity | 51.1 |

**Agent readiness 45.0** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | — |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | deployed |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | mostly (partial credit) |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 25.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/kernel/](https://apis.io/providers/kernel/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Kernel: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/kernel/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
