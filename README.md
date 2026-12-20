# Awesome AEM AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![Last Commit](https://img.shields.io/github/last-commit/narendragandhi/awesome-aem-ai?label=updated)](https://github.com/narendragandhi/awesome-aem-ai/commits/main) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/narendragandhi/awesome-aem-ai/pulls)

> A curated, opinionated list of AI tools, MCP servers, agents, skills, and field-tested workflows for Adobe Experience Manager (AEM) and Edge Delivery Services (EDS).

Adobe's AI ecosystem is spread across Experience League, aem.live, GitHub, npm, and monthly release notes. This list separates what actually works today from what is deprecated, beta, or SKU-gated — and avoids duplicating Adobe's documentation.

## Contents

- [Start Here](#start-here)
- [What's New (December 2026)](#whats-new-december-2026)
- [MCP Servers](#mcp-servers)
- [AI Agents & Coworker](#ai-agents--coworker)
- [Agent Skills](#agent-skills)
- [Edge Delivery Services & Experience Workspace](#edge-delivery-services--experience-workspace)
- [Adobe AI Products](#adobe-ai-products)
- [Community Tools & AI Packages](#community-tools--ai-packages)
- [Practical Workflow & Labs](#practical-workflow--labs)
- [Talks, Videos & Reading](#talks-videos--reading)
- [Related Awesome Lists](#related-awesome-lists)

## Start Here

### Which Tool Should I Pick?

| Scenario                             | Best starting point                                           | Licensing / access                                     | Status / caveat                                                                  |
| ------------------------------------ | ------------------------------------------------------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------- |
| **AEMaaCS authoring & ops via chat** | CX Enterprise Coworker (`Ask Coworker`)                       | Agentic SKU; AEM Cloud Service author                  | GA since Sep 2026; third-party AI platforms added Nov 2026                       |
| **External AI client -> AEMaaCS**    | Unified AEM MCP Server (`/adobe/mcp/aem`)                     | Adobe ID (OAuth) + existing AEM permissions            | Replaces all 5 deprecated domain-specific endpoints                              |
| **Local AEM SDK coding & debugging** | Community MCP (`aem-mcp-server` or `aem-dev-mcp`) + skills    | Local AEM SDK + Node.js; no Agentic SKU needed         | Prefer stdio on loopback; never point experimental Groovy servers at shared envs |
| **AEM 6.5 LTS / AMS**                | `aem-6-5-lts` plugin in `adobe/skills` + 6.5 community MCPs   | Existing IDE / AI assistant                            | Coworker/Governance rollout to 6.5 LTS on Managed Services is still planned      |
| **Edge Delivery Services (EDS)**     | `adobe/skills` EDS plugins + Experience Workspace / helix-mcp | GitHub + aem.live project (no AEMaaCS instance needed) | Experience Workspace is replacing Document Authoring (`ew_enabled: true`)        |
| **App Builder / UI extensions**      | Spectrum Design-System MCPs + `@adobe/aio-cli@12`             | Node.js 20.17+ (no auth for Spectrum MCPs)             | Runs locally via `npx`                                                           |

### Hands-on Entry Points

Verification status as of December 7, 2026.

| If you're working on…                      | Start with                                                                                                                      | Access you need                                                            | What was verified                                                   |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| **Authoring in AEM Cloud Service**         | [Update one test page in Coworker](tutorials/lab-2-experience-production-agent.md#step-2-update-one-sites-page)                 | Non-production author with Coworker enabled and edit rights on a test page | Checked against Adobe's instructions. Tenant run pending.           |
| **Connecting Claude to Cloud Service MCP** | [Adobe-hosted MCP walkthrough](tutorials/lab-1-aem-mcp-server.md#path-a-adobe-hosted-aem-mcp)                                   | Adobe ID with AEM read access and custom connector permission in Claude    | Checked against Adobe's instructions. Tenant run pending.           |
| **Developing against a local AEM SDK**     | [Read an AEM page through the community MCP server](tutorials/lab-1-aem-mcp-server.md#path-b-community-mcp-for-a-local-aem-sdk) | Local AEM SDK author, Node.js 22+, and Claude Code                         | Read the WKND sample page through MCP and matched its title to AEM. |
| **Building Edge Delivery Services blocks** | [Install the bundled EDS block skill](tutorials/lab-3-claude-code-skills.md#option-b-copy-skills-to-your-project)               | An EDS project checkout and Claude Code                                    | Installed and validated the skill in a fresh project.               |

## What's New (December 2026)

Adobe shipped [AEM as a Cloud Service 2026.12.0](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/release-notes/release-notes/release-notes-current) on December 10, 2026:

- The Content Advisor browser extension is GA and recommends AEM Assets content and Dynamic Media renditions inside supported web apps.
- Replication troubleshooting in CX Enterprise Coworker explains why a published page is still missing and suggests read-only next steps without mutating the environment.
- Platform notices relevant to AI tooling and migrations: Java 25 runtime upgrade timeline, 2027 removal of deprecated Java APIs, and built-in New Relic APM deprecation in favor of OpenTelemetry.

**Recent Oct–Nov 2026 shifts** ([2026.11.0 release notes](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/release-notes/release-notes/2026/2026-11-0)):

- CX Enterprise Coworker moved into third-party AI platforms on November 4: ChatGPT, Claude, Databricks Genie, Gemini for business, IBM watsonx Orchestrate, and Microsoft Copilot, with Amazon Quick and Snowflake planned ([announcement](https://news.adobe.com/news/2026/11/adobe-integrates-agentic-cx-enterprise-coworker-into-ai-platforms)).
- Adobe LLM Apps left beta and is now available to all AEM Sites Cloud Service customers (metering not yet announced).
- AEM Assets and Forms added Brand Aware Metadata (GA), Content Advisor in Figma (GA), Content Automation by Firefly Services (GA), background removal in Coworker (Beta), AI-powered DRM (LA), and Adaptive Form and Interactive Communications authoring in Coworker.
- The unified AEM MCP Server reached full parity in 2026.10.0 after absorbing Cloud Manager (`2026.9.0`) and Cloud Migration (`2026.10.0`); all five domain-specific endpoints are deprecated.

---

## MCP Servers

### Official Adobe MCP Servers

| Server                         | Endpoint / scope                                      | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ------------------------------ | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **AEM MCP Server (Unified)**   | `https://mcp.adobeaemcloud.com/adobe/mcp/aem`         | Recommended single endpoint covering Content CRUD/search/import, Experience Governance, Cloud Manager, and Cloud Migration. Backs the [Claude Connector](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/chat-applications/setup-claude) and [ChatGPT Plugin](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/chat-applications/setup-chatgpt). |
| **AEM Guides MCP Server**      | `https://mcp.adobeaemcloud.com/adobe/mcp/guides`      | Opt-in per IMS org (2026.08.0). Topics, maps, baselines, and reports. [Cloud](https://experienceleague.adobe.com/en/docs/experience-manager-guides/using/install-conf-guide/aemg-integrations/mcp/configure-aem-guides-mcp) / [On-prem SSE](https://experienceleague.adobe.com/en/docs/experience-manager-guides/using/install-conf-guide/aemg-integrations/mcp/configure-aem-guides-mcp-on-prem).                                                                  |
| **GenStudio MCP Server**       | `https://genstudio-services.adobe.io/mcp`             | GA. Insights, Express template drafts, and ad activation (**irreversible**, can incur spend). [Setup](https://experienceleague.adobe.com/en/docs/genstudio-for-performance-marketing/user-guide/ai-assistants/connect-ai-assistants).                                                                                                                                                                                                                               |
| **Experience Workspace MCP**   | Document Authoring / Experience Workspace             | Connect AI assistants to EDS content sources, edits, and version history. [Docs](https://www.aem.live/docs/ew/mcp).                                                                                                                                                                                                                                                                                                                                                 |
| **AEM Quickstart MCP (Local)** | `aem-logs`, `diagnose-osgi-bundle`, `recent-requests` | Live OSGi, log, and HTTP request inspection on local AEM SDK. See Local Development with AI Tools below.                                                                                                                                                                                                                                                                                                                                                            |
| **Dispatcher MCP (Local)**     | `validate`, `lint`, `trace_request`, `inspect_cache`  | Static/best-practice checks, request tracing, and cache analysis for local Dispatcher.                                                                                                                                                                                                                                                                                                                                                                              |
| **React Spectrum (S2) MCP**    | Local `npx` (no auth)                                 | S2 component docs, icons, and style macros for App Builder UI extensions. [Registry](https://github.com/AdobeDocs/ai-registry-docs/blob/main/mcp-servers/react-spectrum-mcp.md).                                                                                                                                                                                                                                                                                    |
| **Spectrum Design Data MCP**   | Local `npx` (no auth)                                 | Queryable Spectrum design tokens and component API schemas. [Registry](https://github.com/AdobeDocs/ai-registry-docs/blob/main/mcp-servers/spectrum-design-data-mcp.md).                                                                                                                                                                                                                                                                                            |
| **React Aria MCP**             | Local `npx` (no auth)                                 | Accessible primitives documentation. [Registry](https://github.com/AdobeDocs/ai-registry-docs/blob/main/mcp-servers/react-aria-mcp.md).                                                                                                                                                                                                                                                                                                                             |

**Deprecated endpoints:** `/content`, `/content-readonly`, `/cloudmanager`, `/experience-governance`, and `/cloud-migration` under `mcp.adobeaemcloud.com/adobe/mcp/` are deprecated — switch clients to `/adobe/mcp/aem`.

**Client setup:** [Using MCP with AEM as a Cloud Service](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/using-mcp-with-aem-as-a-cloud-service) covers Claude, ChatGPT, Cursor, JetBrains + GitHub Copilot, and [Microsoft Copilot Studio](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/enterprise-platforms/setup-microsoft-copilot-studio). For cross-product servers (Workfront, Analytics, CJA, AJO, RTCDP, `run-workflow`), check the auto-synced [Adobe AI Registry](https://github.com/AdobeDocs/ai-registry-docs).

### Open-Source & Community MCP Servers

| Server                      | Target             | What it does                                                                                       | Link                                                                                                           |
| --------------------------- | ------------------ | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Apache Sling MCP Server** | Apache Sling / JCR | Official experimental Java MCP server built on the Java MCP SDK with modular contribution bundles  | [GitHub](https://github.com/apache/sling-org-apache-sling-mcp-server)                                          |
| **aem-mcp-server**          | Local SDK / AEM    | Content, components, assets, QueryBuilder, and workflows over stdio or HTTP (`npx`)                | [GitHub](https://github.com/easingthemes/aem-mcp-server) / [npm](https://www.npmjs.com/package/aem-mcp-server) |
| **aem-dev-mcp**             | Dev / admin        | Multi-instance TypeScript server for OSGi bundles, config CRUD, health, logs, and Groovy execution | [GitHub](https://github.com/arkadiusz-rosiak/aem-dev-mcp)                                                      |
| **aemaacs-mcp-server**      | AEMaaCS            | Split read (50+ ops) and write (40+ ops) MCP servers using OAuth 2.0 Server-to-Server credentials  | [GitHub](https://github.com/indrasishbanerjee/aemaacs-mcp-server)                                              |
| **AEM 6.5 MCP Server**      | AEM 6.5            | Pre-production MCP implementation for standalone AEM 6.5 Author instances                          | [GitHub](https://github.com/indrasishbanerjee/aem-mcp-server)                                                  |
| **aem-sites-mcp**           | Local AEM Sites    | Sites-specific MCP server for local AEM instance management                                        | [GitHub](https://github.com/pradeep-moolemane/aem-mcp)                                                         |
| **acm-mcp-server**          | Local SDK only     | Experimental ACM integration with Groovy execution. Use only on an isolated, disposable local SDK  | [GitHub](https://github.com/narendragandhi/acm/tree/main/mcp.server)                                           |
| **helix-mcp**               | EDS / DA           | Docs search, page status, audit logs, and RUM/Core Web Vitals tools                                | [GitHub](https://github.com/cloudadoption/helix-mcp)                                                           |
| **aem-eds-mcp-server**      | EDS (Helix Admin)  | 10 consolidated tools for content management, config, jobs, and search via the Helix Admin API     | [npm](https://www.npmjs.com/package/@neerajgrg93/aem-eds-mcp-server)                                           |

*Also recommended on aem.live:* Context7 (API docs indexing), DA MCP Server (Document Authoring workflows), and Browser MCP (remote browser control and screenshots).

### Official Adobe MCP Tutorials

| Tutorial                                                                                                                                                                            | Covers                                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| [AEM MCP Server (hub)](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/mcp-servers/overview)                                                   | Capability list and client setup (caveat: still states Cloud Manager is outside `/aem`, which `2026.9.0` changed)                        |
| [Accelerate content operations](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/mcp-servers/accelerate-content-operations-with-aem-mcp-server) | Create and update AEM test content in natural language from an IDE                                                                       |
| [Manage your website with AI](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/mcp-servers/manage-your-website-with-ai)                         | Update a page and linked Content Fragment, publish, and roll back via prompt                                                             |
| [Run and debug AEM pipelines](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/mcp-servers/cloud-manager)                                       | Start Cloud Manager pipelines, debug failures, manage environments                                                                       |
| [Check content for brand compliance](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/mcp-servers/experience-governance-mcp-server)             | Evaluate pages, text, and images against brand governance rules                                                                          |
| [Content AI MCP Server](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/mcp-servers/content-ai-mcp-server)                                     | Keyword, semantic, hybrid, and generative search over Content AI sources (uses an expiring experimental URL — read it from the tutorial) |

---

## AI Agents & Coworker

Since September 2026, AEM's agentic capabilities run inside **CX Enterprise Coworker** (`Ask Coworker` in AEM Author), backed by the Adobe Experience Platform Agent Orchestrator. Production access requires the Agentic SKU; try workflows safely in [AEM Playground](https://www.aem.live/developer/aem-playground) (auto-deletes after 30 days).

**Product docs:** [Agentic capabilities overview](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/overview) / [CX Enterprise Coworker guide](https://experienceleague.adobe.com/en/docs/coworker/content/home) / [Coworker chat use cases](https://experienceleague.adobe.com/en/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/use-cases/overview)

| Capability / agent             | What it does                                                                                                  | Status / access                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Experience Production**      | Content Update, Content Create Job (LA), Figma to Visual CFs, Adaptive Forms, Interactive Communications      | GA (Content Create LA: `experience-production-agent@adobe.com`). [Use cases](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/use-cases).                                                                                                           |
| **Experience Modernization**   | Migrates legacy AEM, other CMSs, or Figma sites into EDS via `aemcoder.adobe.io`                              | GA. [Overview](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/modernization/overview).                                                                                                                                                                                  |
| **Experience Development**     | Pipeline troubleshooting, Workflow Inspection, Dispatcher Insights, Replication troubleshooting (`2026.12.0`) | GA (requires Cloud Manager role). [Use cases](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/development/use-cases).                                                                                                                                                    |
| **Content Advisor**            | Semantic asset/CF/form discovery, optimization, multi-variant generation, browser extension (`2026.12.0`)     | GA. [Discovery](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/content-advisor/discovery/use-cases) / [Optimization](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/content-advisor/content-optimization/use-cases). |
| **Governance Agent**           | Brand validation, effective ACL permission audits (`2026.8.0`), CVE vulnerability assessment (`2026.10.0`)    | GA via unified `aem` MCP & A2A. [Overview](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-governance/overview).                                                                                                                                                                    |
| **Content Supply Chain Agent** | CSC Blueprint + CSC Integration agents for governed content supply chain automation                           | Beta                                                                                                                                                                                                                                                                                                                                                         |
| **CX Coworker for Developers** | CDN troubleshooting and code modernization guidance                                                           | Request-only beta (`aem-devagent@adobe.com`)                                                                                                                                                                                                                                                                                                                 |

*Note:* Governance and Coworker availability is currently AEMaaCS + EDS; progressive rollout to AEM 6.5 LTS on Managed Services is planned.

---

## Agent Skills

### Official Adobe Skills (`adobe/skills`)

[adobe/skills](https://github.com/adobe/skills) is Adobe's production plugin marketplace for Claude Code, Cursor, GitHub Copilot, and compatible agents. AEM plugins: `aem-cloud-service`, `aem-6-5-lts`, `aem-edge-delivery-services`, `aem-eds-content-ops`, `aem-eds-personalization`, `aem-forms-edge-delivery-services`, and `aem-project-management`.

```bash
# Claude Code marketplace (recommended)
/plugin marketplace add adobe/skills
/plugin install aem-cloud-service@adobe-skills

# Vercel Skills CLI (works with Cursor, Copilot, Codex, Claude Code)
npx skills add adobe/skills --all

# gh-upskill
gh upskill adobe/skills --all
```

| Plugin                                 | Key skills                                                                                                                                                                                                                                                                                                                       |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`aem-cloud-service`**                | `code-assessment`, `migration`, `create-component`, `aem-cloud-service-dispatcher`, `aem-workflow`, `content-distribution`, `ensure-agents-md-cloud-service`, `aem-rde` (beta)                                                                                                                                                   |
| **`aem-6-5-lts`**                      | `aem-6-5-lts-dispatcher`, `aem-workflow`, `aem-replication`, `ensure-agents-md`, `tuning-oak-query-indexes`                                                                                                                                                                                                                      |
| **`aem-edge-delivery-services`**       | `catalog-site`, `aem-block-library`, `aem-layout-view`, `slicc-handoff`, `figma-to-content`, `ue-component-model`, `create-site`, `brand-setup`, `da-auth`, `da-content`, `migrate-header`, `aem-cli`, `find-test-content`, `snowflake`                                                                                          |
| **`aem-eds-content-ops`**              | 16 SEO & ops skills: `accessibility-fix`, `bulk-metadata`, `content-audit`, `content-diff`, `cwv-optimizer`, `geo-rewrite`, `heading-optimizer`, `image-seo`, `internal-linking`, `link-rot-scanner`, `optel-interpreter`, `performance-budget`, `product-page-seo`, `query-index-optimizer`, `sitemap-audit`, `structured-data` |
| **`aem-eds-personalization`**          | `personalize` (section-based rules, decision API, A/B split, Adobe Target)                                                                                                                                                                                                                                                       |
| **`aem-forms-edge-delivery-services`** | `style-form`, `create-custom-component`                                                                                                                                                                                                                                                                                          |
| **`aem-project-management`**           | `auth`, `handover`, `handover-admin`, `handover-author`, `handover-developer`, `ops`, `whitepaper`                                                                                                                                                                                                                               |

Docs: [Code Assessment Skill](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/local-development-with-ai/code-assessment-skill) / [Cloud Migration Agent Skill](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/migration-journey/cloud-migration-skill/overview-cloud-migration-skill) / [Agent Skills Setup](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/ai-assisted-development/setup/agent-skills).

### Official EDS Skills (`adobe/helix-website`)

Install the 15 block/import skills from [adobe/helix-website](https://github.com/adobe/helix-website/tree/main/.claude/skills) via `gh upskill adobe/helix-website --all`:

| Category          | Skills                                                                                                      |
| ----------------- | ----------------------------------------------------------------------------------------------------------- |
| **Orchestration** | `content-driven-development`, `page-import`                                                                 |
| **Functional**    | `building-blocks`, `content-modeling`, `testing-blocks`, `code-review`                                      |
| **Research**      | `docs-search`, `block-inventory`, `block-collection-and-party`, `authoring-analysis`                        |
| **Import**        | `page-decomposition`, `identify-page-structure`, `scrape-webpage`, `generate-import-html`, `preview-import` |

### Bundled Starter Skills (This Repo)

Prefer official `adobe/skills` above for Cloud Service and EDS projects. These 7 lightweight skills remain here as portable standalone references — most notably `aem-caching-strategy`, which pairs with the WKND Dispatcher review below:

| Skill                    | Scope                                                              | File                                                 |
| ------------------------ | ------------------------------------------------------------------ | ---------------------------------------------------- |
| **aem-caching-strategy** | Dispatcher/CDN caching, invalidation, permission-sensitive caching | [View](.claude/skills/aem-caching-strategy/SKILL.md) |
| **aem-htl**              | HTL/Sightly templating, data binding, contexts, i18n               | [View](.claude/skills/aem-htl/SKILL.md)              |
| **aem-sling-models**     | Sling Models, injectors, delegation, exporters                     | [View](.claude/skills/aem-sling-models/SKILL.md)     |
| **aem-osgi**             | OSGi services, configs, schedulers, events                         | [View](.claude/skills/aem-osgi/SKILL.md)             |
| **aem-clientlibs**       | Client libraries, dependencies, optimization                       | [View](.claude/skills/aem-clientlibs/SKILL.md)       |
| **aem-testing**          | Unit tests, AEM Mocks, integration tests                           | [View](.claude/skills/aem-testing/SKILL.md)          |
| **eds-blocks**           | EDS block development, patterns, utilities                         | [View](.claude/skills/eds-blocks/SKILL.md)           |

```bash
mkdir -p .claude/skills && cp -R /path/to/awesome-aem-ai/.claude/skills/* .claude/skills/
```

### Skill Loaders & Specs

- [gh-upskill](https://github.com/trieloff/gh-upskill) - GitHub CLI extension for installing agent skills from any repository.
- [openskills](https://www.npmjs.com/package/openskills) - Universal skills loader for AI coding agents.
- [claude-skills-cli](https://www.npmjs.com/package/claude-skills-cli) - CLI to scaffold and validate Claude skills.
- [Claude Code Skills Docs](https://code.claude.com/docs/en/skills) - Official skill authoring reference.
- [Agent Skills Repository](https://github.com/anthropics/skills) - Specification and example skills.

---

## Edge Delivery Services & Experience Workspace

| Resource                   | Why it matters                                                                                  | Link                                                                                       |
| -------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **Experience Workspace**   | Next-gen evolution of Document Authoring: WYSIWYG/split views, AI assistant, author memory, MCP | [Docs](https://www.aem.live/docs/ew/about)                                                 |
| **AI Coding Agents Guide** | Official aem.live setup for Claude Code, Cursor, Codex, Gemini, Copilot, and Zed                | [Guide](https://www.aem.live/developer/ai-coding-agents)                                   |
| **llms.txt**               | EDS documentation formatted directly for LLM consumption                                        | [llms.txt](https://www.aem.live/llms.txt)                                                  |
| **Developer Tutorial**     | Get an EDS site running locally in 10–20 minutes (`aem up`)                                     | [Tutorial](https://www.aem.live/developer/tutorial)                                        |
| **AEM Copilot (VS Code)**  | GitHub Copilot extension tailored for AEM Edge Delivery Services                                | [Marketplace](https://marketplace.visualstudio.com/items?itemName=neerajgrg93.aem-copilot) |

**Project grounding files:** Put `AGENTS.md` at the repo root (prevents agents from mixing up EDS vs Java/OSGi Cloud Service patterns) and `.aem-skills-config.yaml` for project conventions (Java package, group ID).

---

## Adobe AI Products

| Product                   | Role in the AEM AI stack                                                                            | Link                                                                                                                                         |
| ------------------------- | --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Adobe LLM Optimizer**   | Generative Engine Optimization (GEO) — citations, agentic traffic, CDN edge fixes, Analytics tie-in | [Docs](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/home)                                                                  |
| **Adobe LLM Apps**        | Brand-owned actions and interactive EDS widgets inside ChatGPT and Claude, deployed from AEM        | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/overview)                                                                   |
| **Adobe Brand Concierge** | Conversational onsite website companion grounded on AEM content                                     | [Docs](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home)                                                              |
| **AEM Content AI**        | Semantic search, grounded generation, and APIs turning governed AEM content into AI ground truth    | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-content-ai/using/introduction)                                          |
| **Adobe GenStudio**       | Content supply chain for performance marketing; ships GA MCP server and Experience REST API         | [API Docs](https://developer.adobe.com/genstudio-api/)                                                                                       |
| **Content Hub**           | AI Search, Smart Collections, and channel-ready Dynamic Media renditions for DAM consumers          | [Docs](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/assets/content-hub/product-overview.html)            |
| **AI Assistant in AEM**   | In-product assistant for Adobe product knowledge and troubleshooting                                | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/ai-assistant/ai-assistant-in-aem-admin) |

### Adobe LLM Apps — Practitioner Notes

Open at [experience.adobe.com/llm-apps](https://experience.adobe.com/llm-apps). Action handlers run on Adobe I/O Runtime via `@adobe/llm-apps-runtime` (see npm packages below) and render responses as EDS widgets inside ChatGPT and Claude. Starter repo: [llm-apps-boilerplate](https://github.com/adobe-rnd/llm-apps-boilerplate) (local MCP server on port 9080 + `llm-apps-action-author` skill; Adobe Technology License, not open source).

**Gotchas worth knowing before you build:**
- Available to all AEM Sites Cloud Service customers; metering against Content Requests is announced conceptually, with no rate or start date yet.
- Action metadata (descriptions/schemas) is owned by the LLM Apps UI and overwritten into `actions.json` on deploy — editing it in git has no effect.
- CJA skips Claude action calls because Claude does not send a user ID. Directory submission tooling currently covers ChatGPT only (Claude uses custom connectors).

### Product AI Quick Links

| Product           | Key AI features & docs                                                                                                                                                                                                                                                                                              |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sites**         | [Generate Variations](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/generate-variations/generate-variations-integrated-editor) · Visual Content Fragments (GA `2026.6.0`) · AI Translation (`2026.6.0`)                                                             |
| **Assets**        | [Smart Tags](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/manage/smart-tags) · Brand Aware Metadata (GA `2026.11.0`) · AI Search & Smart Collections (GA `2026.10.0`) · C2PA (GA `2026.8.0`) · Onboarding Agent (Beta)                                                |
| **Forms**         | [GenAI for Forms (early access)](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/forms/forms-overview/early-access-ea-features) · Adaptive Forms (`2026.10.0`) & Interactive Communications (`2026.11.0`) in Coworker                                                           |
| **Guides**        | [AI Assistant](https://experienceleague.adobe.com/en/docs/experience-manager-guides/using/user-guide/ai-assistant-aem/ai-assistant) · [Agentic smart tagging](https://experienceleague.adobe.com/en/docs/experience-manager-guides/using/user-guide/ai-assistant-aem/ai-assistant-agentic/ai-assistant-agentic)     |
| **Screens**       | No verified native AI authoring or testing features yet — prepare assets in AEM Assets first ([Screens docs](https://experienceleague.adobe.com/en/docs/experience-manager-screens/user-guide/aem-screens-introduction))                                                                                            |
| **LLM Optimizer** | [Quick Start](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/essentials/quick-start) · [Optimize at Edge](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/resources/optimize-at-edge) · [Interactive Tour](https://business.adobe.com/resources/llm-optimizer-interactive-tour.html) |

---

## Community Tools & AI Packages

- [SLICC](https://github.com/ai-ecoverse/slicc) - Browser-native AI agent that mounts da.live and Helix 6 AEM Source Bus content as a readable/writable filesystem.
- [@adobe/llm-apps-runtime](https://www.npmjs.com/package/@adobe/llm-apps-runtime) - Server runtime for Adobe LLM Apps action handlers (MCP TypeScript SDK + MCP Apps extension).
- [@adobe/aio-cli](https://www.npmjs.com/package/@adobe/aio-cli) - Adobe I/O CLI v12 for App Builder, Cloud Manager, and RDE (`npm i -g @adobe/aio-cli@12`, Node.js 20.17+).
- [@adobe/aio-cli-plugin-aem-rde](https://www.npmjs.com/package/@adobe/aio-cli-plugin-aem-rde) - Deploy to and inspect AEM Rapid Development Environments alongside the `aem-rde` skill.
- [@adobe/aem-cli](https://www.npmjs.com/package/@adobe/aem-cli) - Local AEM/EDS dev server (`aem up`) used with AI coding agents.
- [aem-import-builder](https://www.npmjs.com/package/aem-import-builder) - AI helpers for AEM site import scripts.

---

## Practical Workflow & Labs

### Standard AI-Enhanced Workflow

| Step             | Action                                                                                                                 |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **1. Bootstrap** | Run `ensure-agents-md-cloud-service` (or `ensure-agents-md` for 6.5 LTS) so the agent has exact module and SDK context |
| **2. Develop**   | Use `create-component` (Cloud Service) or `content-driven-development` (EDS) rather than open-ended chat prompts       |
| **3. Debug**     | Give the agent runtime evidence via Quickstart/Dispatcher MCP or `aem-dev-mcp` before letting it propose fixes         |
| **4. Harden**    | Audit configs and code with `aem-cloud-service-dispatcher` and `code-assessment`                                       |
| **5. Verify**    | Treat AI explanations as drafts — inspect cited files, headers, and tests directly                                     |

### WKND Dispatcher Review

Practice verifying an AI explanation on [adobe/aem-guides-wknd](https://github.com/adobe/aem-guides-wknd):

1. Record `git rev-parse HEAD` and `git status --short` in a clean WKND checkout.
2. Prompt your coding assistant:

   > Read the Dispatcher configuration for the WKND publish farm. Explain which files define cache invalidation and whether response headers affect expiry. Cite the file and line for each observation. List any runtime assumptions you cannot verify from the checkout. Leave the files unchanged.

3. Follow every cited include yourself and compare against [Adobe's Dispatcher configuration reference](https://experienceleague.adobe.com/en/docs/experience-manager-dispatcher/using/configuring/dispatcher-configuration) and the bundled `aem-caching-strategy` skill above. Mark any conclusion depending on live headers unverified until observed on a running publisher.

### Hands-on Labs

| Lab       | Topic                                                                         | Duration  | Description                                                                      |
| --------- | ----------------------------------------------------------------------------- | --------- | -------------------------------------------------------------------------------- |
| **Lab 1** | [AEM MCP Server](tutorials/lab-1-aem-mcp-server.md)                           | 20-30 min | Connect to Adobe-hosted AEM MCP or a community server on a local SDK             |
| **Lab 2** | [Experience Production Agent](tutorials/lab-2-experience-production-agent.md) | 25-35 min | Update Sites content and author Forms and Interactive Communications in Coworker |
| **Lab 3** | [Claude Code Skills](tutorials/lab-3-claude-code-skills.md)                   | 30-40 min | Install and apply AEM/EDS skills in a real project                               |
| **Lab 4** | [ACM MCP Server](tutorials/lab-4-acm-mcp-server.md)                           | 10-15 min | Inspect local ACM MCP metadata (experimental, isolated local SDK only)           |

### Experience League AI Recipes

Community-contributed workflows from the [AI Recipe Library](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224) ([guide](https://experienceleaguecommunities.adobe.com/ai-recipe-library-guides-227/what-is-the-ai-recipe-library-253662)). Links checked December 13, 2026; recipes have not been run by this list's maintainers.

| Area              | Recipe                                                                                                                                                                                      | What you can try                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| AEM Sites         | [Test authoring dialogs](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/ai-assisted-authoring-tests-for-aem-dialogs-253572)                                            | Claude Code + Playwright to insert a component, fill its dialog, and save in Touch UI |
| AEM backend       | [AEM Test Gate](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/aem-test-gate-a-claude-code-hook-skill-that-writes-runs-and-repairs-junit-tests-253768)                 | Claude Code hook and skill that writes, runs, and repairs JUnit tests                 |
| Content migration | [Migrate content into AEM](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/ai-powered-content-migration-accelerator-non-aem-to-aem-253564)                              | Extract content from an existing site and transform it into structured AEM content    |
| AEM Forms         | [Select a letter layout](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/letter-layout-selector-for-aem-forms-interactive-communications-rules-plus-optional-ai-254013) | Choose an Interactive Communications template using layout rules + optional AI        |
| EDS               | [Prototype to authorable blocks](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/from-ai-prototype-to-production-an-aem-edge-delivery-workflow-253180)                  | Adapt an AI prototype to your design system and content model for Universal Editor    |
| EDS               | [Check CSS design tokens](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/design-token-guardrails-for-eds-enforced-while-claude-code-writes-your-css-253632)            | Catch hard-coded style values as Claude Code writes block CSS                         |
| EDS               | [Review a pull request](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/ai-assisted-pr-review-skill-for-aem-edge-delivery-services-253764)                              | Claude Code + GitHub CLI to summarize a diff and flag changes for human review        |
| MCP               | [Connect Workfront, AEM and CJA](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/cross-product-mcp-orchestration-one-request-across-workfront-aem-and-cja-254014)       | Route one request across Workfront, AEM, and Customer Journey Analytics               |

---

## Talks, Videos & Reading

### Conference Talks & Recordings

- [adaptTo() 2026 Schedule & Recordings](https://adapt.to/2026/schedule/) - Key talks: *One AEM MCP Server to Rule Them All* (Tanju Erinmez & Jabran Asghar, collapsing 69 endpoint tools into 4 generic tools + recipes), *Rolling Out MCP on AEM: Lessons from Early Production* (Divanshu Goyal & Pranay Rajput), and *An Agentic Workflow with MCP and Adobe Migration Skills* (Himani Chauhan & Bharat Wadhwa).
- [Building the Agentic Web (ADL 2025 Keynote)](https://www.youtube.com/watch?v=wIJKwPBbuPk) - AEM Agents and Content AI foundations.
- [Bringing Intelligence to Content in AEM (ADL 2025)](https://www.youtube.com/watch?v=aGw1eCnHC7g) - Content AI deep dive.
- [AEM Agents (ADL 2025)](https://experienceleague.adobe.com/en/docs/events/adobe-developers-live-recordings/2025/aem-agents) - Session recording on Experience League.
- [Brand Concierge (ADL 2025)](https://experienceleague.adobe.com/en/docs/events/adobe-developers-live-recordings/2025/brand-concierge) - Onsite conversational experience session.
- [AEM Release 2026.03](https://experienceleague.adobe.com/en/docs/events/aemcs-release-update-recordings/2026/2026-3-0) - Release overview with AI updates.
- [AI Assistant in AEM Webinar](https://experienceleague.adobe.com/en/docs/events/adobe-customer-success-webinar-recordings/2025/aem2025/ai-assistant-in-aem) - Configuration and live demo.

### Core Documentation & Strategy Posts

- [AI in AEM Overview](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/overview) - Canonical map of AI capabilities in AEM Cloud Service.
- [Local Development with AI Tools](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/local-development-with-ai/local-development-with-ai-tools) - Official Quickstart and Dispatcher MCP guide.
- [AI-Assisted Development (Learn)](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/ai-assisted-development/overview) - Learn tutorials for skills, `AGENTS.md`, and [component development](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/ai-assisted-development/use-cases/component-development).
- [Agents in AEM (Learn)](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/agents/agents-in-aem) - Hands-on tutorial for AEM agents.
- [AEM MCP Modules for Workfront Fusion](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/references/apps-and-their-modules/adobe-connectors/aem-mcp-modules) - Call AEM MCP tools from Fusion scenarios.
- [Agent Orchestrator](https://experienceleague.adobe.com/en/docs/experience-cloud-ai/experience-cloud-ai/agents/agent-orchestrator) - Architecture of the layer powering Experience Cloud agents ([AI in Experience Cloud](https://experienceleague.adobe.com/en/docs/experience-cloud-ai/experience-cloud-ai/home)).
- [The Agentic Evolution of AEM (Feb 2026)](https://blog.developer.adobe.com/en/publish/2026/02/the-agentic-evolution-of-adobe-experience-manager) - MCP/A2A APIs, instructional authoring, and AEM Playground.
- [Adobe Brand Visibility Solution (Apr 2026)](https://news.adobe.com/news/2026/04/adobe-introduces-brand-visibility-solution) - Summit 2026 announcement introducing LLM Apps and AEM as the brand context layer.
- [Why We Created LLM Optimizer](https://experienceleaguecommunities.adobe.com/adobe-experience-manager-sites-8/why-we-created-llm-optimizer-227991) - Product vision and GEO use cases.
- [Adobe AI Agents GA (Sep 2025)](https://news.adobe.com/news/downloads/pdfs/2025/09/091025-general-availability-of-ai-agents.pdf) - Original GA press release.

### Channels

- [Adobe Experience League](https://www.youtube.com/channel/UCZmdiWfGGoTPBnyNkB8Il5w) - Official Adobe tutorials and release updates.
- [aem-live](https://www.youtube.com/@aem-live) - Official Edge Delivery Services channel.
- [AEM Geeks](https://www.youtube.com/@aemgeeks) - Community AEM tutorials.

---

## Related Awesome Lists

- [Awesome AEM](https://github.com/emincansumer/awesome-aem) - Curated list of general AEM/CQ5 resources.
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) - General MCP server ecosystem.
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) - Claude Code skills, hooks, and tools.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. Community-built tools, real-world case studies, and candid production write-ups are prioritized over duplicating official Adobe documentation.

<p align="center">
  <sub>Built with AI for the AEM Community · Licensed under <a href="https://creativecommons.org/publicdomain/zero/1.0/">CC0 1.0</a></sub>
</p>
