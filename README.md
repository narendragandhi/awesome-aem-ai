# Awesome AEM AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![Last Commit](https://img.shields.io/github/last-commit/narendragandhi/awesome-aem-ai?label=updated)](https://github.com/narendragandhi/awesome-aem-ai/commits/main) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/narendragandhi/awesome-aem-ai/pulls)

> A curated list of AI resources, tools, MCP servers, agents, and skills for Adobe Experience Manager (AEM) and Edge Delivery Services (EDS).

The AEM AI landscape moves fast — agents, MCP servers, and skills ship monthly across Experience League, aem.live, developer blogs, and press releases. This list is the single map, refreshed as things change.

## Contents

- [Start Here](#start-here)
- [What's New (December 2026)](#whats-new-december-2026)
- [Official Resources](#official-resources)
- [Architecture](#architecture)
- [MCP Servers](#mcp-servers)
- [AI Agents](#ai-agents)
- [Claude Code Skills](#claude-code-skills)
- [IDE Extensions & Plugins](#ide-extensions--plugins)
- [AI Features by AEM Product](#ai-features-by-aem-product)
- [Adobe LLM Optimizer](#adobe-llm-optimizer)
- [Adobe LLM Apps](#adobe-llm-apps)
- [Edge Delivery Services AI](#edge-delivery-services-ai)
- [Development Tools](#development-tools)
- [WKND Dispatcher Review](#wknd-dispatcher-review)
- [Best Practices & AI Workflow](#best-practices--ai-workflow)
- [Tutorials & Learning](#tutorials--learning)
- [Community Projects](#community-projects)
- [Videos & Presentations](#videos--presentations)
- [Related Awesome Lists](#related-awesome-lists)

## Start Here

### Choose your path

Verification as of December 7, 2026.

| If you're working on…                      | Start with                                                                                                                      | Access you need                                                                  | What was verified                                                   |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| **Authoring in AEM Cloud Service**         | [Update one test page in Coworker](tutorials/lab-2-experience-production-agent.md#step-2-update-one-sites-page)                 | A non-production author with Coworker enabled and permission to edit a test page | Checked against Adobe's instructions. Tenant run pending.           |
| **Developing against a local AEM SDK**     | [Read an AEM page through the community MCP server](tutorials/lab-1-aem-mcp-server.md#path-b-community-mcp-for-a-local-aem-sdk) | Local AEM SDK author, Node.js 22+, and Claude Code                               | Read the WKND sample page through MCP and matched its title to AEM. |
| **Building Edge Delivery Services blocks** | [Install the bundled EDS block skill](tutorials/lab-3-claude-code-skills.md#option-b-copy-skills-to-your-project)               | An EDS project checkout and Claude Code                                          | Installed and validated the skill in a fresh project.               |

To connect directly from Claude to your Cloud Service tenant, use the [Adobe-hosted MCP walkthrough](tutorials/lab-1-aem-mcp-server.md#path-a-adobe-hosted-aem-mcp). It requires an Adobe ID with AEM read access and permission to add a custom connector in Claude. The setup was checked against Adobe's instructions on December 7, 2026. A tenant run is pending.

Explore the [Experience League AI recipes](#experience-league-ai-recipes), try the [hands-on labs](#hands-on-labs), or browse the [bundled Claude Code skills](#aem-core-skills-this-repository).

## What's New (December 2026)

Adobe released [AEM as a Cloud Service 2026.12.0](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/release-notes/release-notes/release-notes-current) on December 10, 2026.

- The **Content Advisor browser extension** is generally available. It recommends AEM Assets content and offers Dynamic Media renditions in supported web applications.
- In **CX Enterprise Coworker**, you can investigate publishing and replication failures. Coworker explains the likely cause and suggests next steps without changing the environment. Try asking “Why is the page I published still missing?”

### November highlights

[Adobe’s November release notes](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/release-notes/release-notes/2026/2026-11-0) describe the Assets, Forms and Sites updates below.

- Brand Aware Metadata is generally available in AEM Assets. Teams can use their own prompts to generate metadata when assets are uploaded or reprocessed.
- AEM Assets adds Content Advisor inside the Figma connector and Content Automation by Firefly Services. Background removal through Coworker is in beta, and AI-powered digital rights management is in Limited Availability.
- AEM Forms authors can create and refine Interactive Communications in CX Enterprise Coworker, including creating from a brief or template and editing documents in the Interactive Communication Editor.
- Adobe LLM Apps left beta. Adobe's documentation now states it is available to all AEM Sites Cloud Service customers, and the beta onboarding pages are gone. It lets a brand ship actions and interactive widgets inside ChatGPT and Claude - see the Adobe LLM Apps section below.
- CX Enterprise Coworker, where AEM's agentic capabilities run, moved into third-party AI platforms on November 4: ChatGPT (as a plugin), Claude, Databricks Genie, Gemini for business, IBM watsonx Orchestrate, and Microsoft Copilot, with Amazon Quick and Snowflake expected soon. Adobe also launched pre-built MCP connectors for Coworker (announcement linked under Official Resources below).

### October highlights

- The unified AEM MCP Server gained Cloud Migration capabilities in 2026.10.0 and now has full parity with the domain-specific servers. All five domain-specific endpoints are deprecated; configure the single `aem` endpoint.
- Two developer capabilities went GA in Coworker Chat: [AEM Workflow Inspection and AEM Dispatcher Insights](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/development/use-cases). Ask in plain language why a workflow failed, what the Dispatcher cache hit ratio is, or why a page is still stale after publication.
- The AEM Governance Agent added [vulnerability assessment](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-governance/use-cases): it lists known vulnerabilities across AEM instances, filterable by CVE, severity, environment, or component.
- AEM Forms: Adaptive Form authoring arrived in CX Coworker - import a PDF or XDP as a starting point, create REST API integrations, and write or edit form rules in natural language, with a code mode for rule authoring.
- Content Hub AI Search, Smart Collections, and AI-generated video captions for Dynamic Media with OpenAPI moved from Limited Availability to GA in 2026.10.0.
- The [Cloud Migration Agent Skill](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/migration-journey/cloud-migration-skill/overview-cloud-migration-skill) added InputStream triage, plus two beta features: Oak index conversion and migration validation against a local SDK.
- adobe/skills grew: new `aem-eds-personalization` and `aem-forms-edge-delivery-services` plugins, two new EDS skills (`aem-block-library`, `aem-layout-view`), and three more content-ops skills (see Claude Code Skills below).
- October beta programs included the Content Supply Chain Agent and Dynamic Media Auto Translate.

---

## Official Resources

### Adobe Documentation

- [AI in AEM Overview](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/overview) - All AI capabilities in AEM.
- [Using MCP with AEM as a Cloud Service](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/using-mcp-with-aem-as-a-cloud-service) - Official MCP integration guide.
- [Local Development with AI Tools](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/local-development-with-ai/local-development-with-ai-tools) - Official guide for local AI-enhanced development.
- [AI-Assisted Development](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/ai-assisted-development/overview) - Learn tutorials for agent skills, AGENTS.md, and MCP setup.
- [Adobe AI Registry](https://github.com/AdobeDocs/ai-registry-docs) - Adobe's official MCP server registry (hosted at ai.adobe.io, mirrored daily to this repo) - the authoritative, auto-synced list of official MCP servers with capability and setup docs.
- [Agents in AEM (Learn)](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/agents/agents-in-aem) - Hands-on tutorial for AEM agents.
- [AEM MCP Modules for Workfront Fusion](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/references/apps-and-their-modules/adobe-connectors/aem-mcp-modules) - Call AEM MCP tools from Fusion automation scenarios.

### Adobe AI Products

- [Adobe LLM Optimizer](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/home) - Generative Engine Optimization (GEO) for AI search visibility.
- [Adobe LLM Apps](https://experienceleague.adobe.com/en/docs/llm-apps/using/overview) - Build brand-owned actions and interactive widgets that run inside ChatGPT and Claude, managed from AEM.
- [Adobe Brand Concierge](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home) - AI-powered conversational companion for websites, with AEM as a content source.
- [AEM Content AI](https://experienceleague.adobe.com/en/docs/experience-manager-content-ai/using/introduction) - Semantic search, grounded generation, and APIs that make governed AEM content the ground truth for AI experiences.
- [Adobe GenStudio](https://business.adobe.com/products/genstudio.html) - AI-powered content supply chain for performance marketing.
- [Content Hub](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/assets/content-hub/product-overview.html) - AI-enhanced asset management.
- [AI Assistant in AEM](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/ai-assistant/ai-assistant-in-aem-admin) - Integrated AI assistant for product knowledge and support.

### Announcements

- [CX Enterprise Coworker in Third-Party AI Platforms (November 2026)](https://news.adobe.com/news/2026/11/adobe-integrates-agentic-cx-enterprise-coworker-into-ai-platforms) - Coworker available inside ChatGPT, Claude, Databricks Genie, Gemini for business, IBM watsonx Orchestrate, and Microsoft Copilot, plus new pre-built MCP connectors.
- [Adobe Brand Visibility Solution (April 2026)](https://news.adobe.com/news/2026/04/adobe-introduces-brand-visibility-solution) - Summit 2026 introduced AEM as the "brand context layer," LLM Apps for building experiences inside LLM interfaces, and agentic authoring.
- [The Agentic Evolution of Adobe Experience Manager (February 2026)](https://blog.developer.adobe.com/en/publish/2026/02/the-agentic-evolution-of-adobe-experience-manager) - MCP/A2A APIs, instructional authoring, in-product agent, and AEM Playground.
- [Adobe AI Agents GA (September 2025)](https://news.adobe.com/news/downloads/pdfs/2025/09/091025-general-availability-of-ai-agents.pdf) - General availability of AI agents for customer experience orchestration.

---

## Architecture

### Adobe Experience Platform Agent Orchestrator

The [Agent Orchestrator](https://experienceleague.adobe.com/en/docs/experience-cloud-ai/experience-cloud-ai/agents/agent-orchestrator) is the agentic layer powering AEM AI agents. It coordinates specialized agents across workflows and applications.

```
┌─────────────────────────────────────────────────────────────────────┐
│                    AI Assistant (Conversational UI)                  │
├─────────────────────────────────────────────────────────────────────┤
│                         Reasoning Engine                             │
│   • Interprets natural language prompts                              │
│   • Creates step-by-step execution plans                             │
│   • Adjusts dynamically, retries alternative approaches              │
├─────────────────────────────────────────────────────────────────────┤
│                    Adobe Experience Platform Agents                  │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌─────────────┐ │
│  │  Discovery   │ │   Content    │ │  Experience  │ │ Development │ │
│  │    Agent     │ │ Optimization │ │  Production  │ │   Support   │ │
│  └──────────────┘ └──────────────┘ └──────────────┘ └─────────────┘ │
├─────────────────────────────────────────────────────────────────────┤
│                         Knowledge Base                               │
│   • Adobe product documentation                                      │
│   • Customer metadata & business objects                             │
│   • Analytics data                                                   │
└─────────────────────────────────────────────────────────────────────┘
```

**Documentation:** [Platform Learn Tutorial](https://experienceleague.adobe.com/en/docs/platform-learn/tutorials/ai-assistant/agent-orchestrator-overview)

### Key Components

| Component                    | Description                                          |
| ---------------------------- | ---------------------------------------------------- |
| **Conversational Interface** | Natural language interaction via AI Assistant        |
| **Reasoning Engine**         | Interprets goals, creates plans, adjusts dynamically |
| **Knowledge Base**           | Secure access to documentation, metadata, analytics  |
| **LLM Service**              | Azure OpenAI or Meta LLaMA models                    |

### Built-in Functional Agents

| Agent                          | Purpose                                                   | Scope                 |
| ------------------------------ | --------------------------------------------------------- | --------------------- |
| **Product Knowledge Agent**    | Retrieves and answers from Adobe documentation            | Documentation queries |
| **Operational Insights Agent** | Translates questions to queries against data stores       | Analytics & reporting |
| **Product Support Agent**      | Troubleshooting for AEM, Platform, CJA, Journey Optimizer | Support tickets       |

### Experience Modernization Agent Architecture

The Experience Modernization Agent (documented in the AI Agents section below) automates migration to Edge Delivery Services:

```
┌─────────────────────────────────────────────────────────────────────┐
│                   Experience Modernization Console                   │
│                      (Web Interface)                                 │
├─────────────────────────────────────────────────────────────────────┤
│                        AI Coding Agent                               │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    Migration Skills                           │   │
│  │  • Page decomposition & section identification                │   │
│  │  • Block mapping against library                              │   │
│  │  • Design system extraction (colors, fonts, CSS)              │   │
│  │  • Bulk content import                                        │   │
│  └──────────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────────┤
│                      Integration Layer                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────────┐  │
│  │   GitHub    │  │    Figma    │  │  Live AEM   │  │   Source   │  │
│  │ Integration │  │ MCP Server  │  │   Preview   │  │  Website   │  │
│  └─────────────┘  └─────────────┘  └─────────────┘  └────────────┘  │
├─────────────────────────────────────────────────────────────────────┤
│                    Edge Delivery Services                            │
│              (Production-ready output)                               │
└─────────────────────────────────────────────────────────────────────┘
```

**Workflow:**

1. Analyze source pages → Identify visual sections
2. Map sections → Match against block library
3. Extract design system → Generate CSS (colors, fonts, styles)
4. Create PRs → GitHub integration for review
5. Deploy → Direct to Edge Delivery Services

### Security & Governance

| Safeguard                        | Description                                                |
| -------------------------------- | ---------------------------------------------------------- |
| **Enterprise-grade trust layer** | Built-in data access controls                              |
| **Consent management**           | Respects data-usage policies                               |
| **Human oversight**              | Agents follow user input and product-level access controls |
| **Transparent workflow**         | Exposes reasoning logic, queries, and conversation history |
| **Audit trail**                  | All agent actions are logged and explainable               |

**Documentation:** [AI in Experience Cloud](https://experienceleague.adobe.com/en/docs/experience-cloud-ai/experience-cloud-ai/home)

### Core AI Services & Trust

Foundational AI technologies and ethics powering the AEM ecosystem.

| Service                          | Role                    | Key Feature                                                               |
| -------------------------------- | ----------------------- | ------------------------------------------------------------------------- |
| **Adobe Firefly**                | Generative Engine       | Commercially safe image generation and creative editing.                  |
| **Adobe Sensei GenAI**           | Experience Intelligence | Powers copy variations, content discovery, and intelligent automation.    |
| **Responsible AI**               | Ethical Framework       | Framework focusing on accountability, responsibility, and transparency.   |
| **Experience Cloud Performance** | Contextual Intelligence | Real-time performance insights to tailor AI outputs to customer personas. |

### Architecture Resources

| Resource                           | Description                      | Link                                                                                                              |
| ---------------------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **AEM Cloud Service Architecture** | Core AEM architecture overview   | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/overview/architecture) |
| **EDS Architecture**               | Edge Delivery Services deep dive | [Docs](https://www.aem.live/docs/architecture)                                                                    |
| **Adobe Developers Live 2025**     | AEM Agents session recording     | [Video](https://experienceleague.adobe.com/en/docs/events/adobe-developers-live-recordings/2025/aem-agents)       |
| **Experience Cloud Blueprints**    | Reference architecture diagrams  | [Docs](https://experienceleague.adobe.com/en/docs/blueprints-learn/architecture/overview)                         |

---

## MCP Servers

Model Context Protocol (MCP) servers that integrate with AEM and EDS.

### AEM MCP Server (Unified, Recommended)

Adobe recommends a single endpoint over configuring the domain-specific servers individually. It absorbed Cloud Manager operations in 2026.9.0 and Cloud Migration capabilities in 2026.10.0, reaching full parity with the domain-specific servers:

| Server             | Endpoint                                      | Description                                                                                                                                                                                                                                                                                                                  |
| ------------------ | --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **AEM MCP Server** | `https://mcp.adobeaemcloud.com/adobe/mcp/aem` | Four toolsets in one endpoint: Content (CRUD for pages, fragments, and assets, plus asset search and import), Experience Governance (brand rule checks), Cloud Manager (programs, environments, repositories, pipelines), and Cloud Migration (the capabilities behind the Cloud Migration Agent Skill, added in 2026.10.0). |

This same endpoint backs the [AEM Claude Connector](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/chat-applications/setup-claude) (install from Claude's connector directory on claude.ai) and the [AEM ChatGPT Plugin](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/chat-applications/setup-chatgpt) (one-click install from OpenAI's plugin marketplace).

**Connecting a client:** Adobe documents setup per tool in the [Setup Overview](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/using-mcp-with-aem-as-a-cloud-service#setup-overview) - Claude and ChatGPT as above, plus Cursor, JetBrains with GitHub Copilot, and [Microsoft Copilot Studio](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/enterprise-platforms/setup-microsoft-copilot-studio).

### Official Adobe MCP Servers (Domain-Specific, Deprecated)

Deprecated. As of 2026.10.0 the unified AEM MCP Server above has reached parity with all of them, Cloud Migration included, and Adobe's release notes tell you to switch your MCP clients to it. Hosted at `https://mcp.adobeaemcloud.com/adobe/mcp/`:

| Server                    | Endpoint                 | Description                                                      | Status     |
| ------------------------- | ------------------------ | ---------------------------------------------------------------- | ---------- |
| **Content Server**        | `/content`               | Full CRUD operations for pages, fragments, and assets            | Deprecated |
| **Content Read-Only**     | `/content-readonly`      | Read-only access for retrieval operations                        | Deprecated |
| **Cloud Manager**         | `/cloudmanager`          | Manage programs, environments, repositories, and pipelines       | Deprecated |
| **Experience Governance** | `/experience-governance` | Assess content compliance against brand governance standards     | Deprecated |
| **Cloud Migration**       | `/cloud-migration`       | Migration analysis data for AEM 6.x to Cloud Service transitions | Deprecated |

**Key Features:**

- Natural language interaction with AEM content
- OAuth authentication via Adobe ID
- Respects user's AEM permissions
- Supports Claude, ChatGPT, Cursor, VS Code, JetBrains, GitHub Copilot, Claude Code, Cline, Windsurf, and Microsoft Copilot Studio

See the official MCP documentation linked under Official Resources above.

### AEM Guides MCP Server

Separate from the unified AEM endpoint - Guides-specific operations shipped in the 2026.08.0 release. Cloud access is opt-in per organization (your IMS org must be allow-listed by the Adobe Guides team):

| Server                    | Endpoint                                         | Description                                                                                                 |
| ------------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| **AEM Guides MCP Server** | `https://mcp.adobeaemcloud.com/adobe/mcp/guides` | Work with topics and maps, create and export baselines, and generate reports under existing AEM permissions |

On-prem AEM Guides instances expose an SSE endpoint instead: `http(s)://<author-host>/bin/guides/v1/mcp/sse` (ChatGPT additionally requires a publicly trusted TLS certificate).

**Docs:** [Configure the AEM Guides MCP Server](https://experienceleague.adobe.com/en/docs/experience-manager-guides/using/install-conf-guide/aemg-integrations/mcp/configure-aem-guides-mcp) (Cloud) / [On-Premise setup](https://experienceleague.adobe.com/en/docs/experience-manager-guides/using/install-conf-guide/aemg-integrations/mcp/configure-aem-guides-mcp-on-prem)

### Local Runtime MCP Servers

Model Context Protocol (MCP) servers that connect AI tools to local running environments (AEM SDK and Dispatcher).

| Server                        | Components                                            | Description                                                      |
| ----------------------------- | ----------------------------------------------------- | ---------------------------------------------------------------- |
| **AEM Quickstart MCP Server** | `aem-logs`, `diagnose-osgi-bundle`, `recent-requests` | Full inspection of local OSGi, logs, and HTTP request traces     |
| **Dispatcher MCP Server**     | `validate`, `lint`, `trace_request`, `inspect_cache`  | Static and best-practice checks, request tracing, cache analysis |

See the Local Development with AI Tools guide linked under Official Resources above.

### Community MCP Servers

| Name                   | Description                                                                                  | Links                                                                                                          |
| ---------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **aem-mcp-server**     | Community MCP for content, components, assets, and workflows, with stdio and HTTP transports | [npm](https://www.npmjs.com/package/aem-mcp-server) / [GitHub](https://github.com/easingthemes/aem-mcp-server) |
| **AEM 6.5 MCP Server** | Pre-production MCP implementation for AEM 6.5                                                | [GitHub](https://github.com/indrasishbanerjee/aem-mcp-server)                                                  |
| **aem-sites-mcp**      | Sites-specific MCP server for local AEM instance management                                  | [GitHub](https://github.com/pradeep-moolemane/aem-mcp)                                                         |
| **acm-mcp-server**     | Experimental ACM integration with Groovy execution. Use only on an isolated local SDK.       | [GitHub](https://github.com/narendragandhi/acm/tree/main/mcp.server)                                           |

### Edge Delivery Services MCP Servers

| Name                   | Description                                                                                              | Links                                                                |
| ---------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **helix-mcp**          | Docs search, page status, audit logs, and RUM/Core Web Vitals tools for EDS and Document Authoring sites | [GitHub](https://github.com/cloudadoption/helix-mcp)                 |
| **aem-eds-mcp-server** | 10 consolidated tools for EDS via the Helix Admin API - content management, config, jobs, search         | [npm](https://www.npmjs.com/package/@neerajgrg93/aem-eds-mcp-server) |

**Also recommended by the aem.live AI coding agents guide:** Context7 (API docs indexing including AEM), DA MCP Server (Document Authoring content workflows), and Browser MCP (remote browser control and screenshots).

### Official Adobe MCP Tutorials

Adobe's own end-to-end walkthroughs for the AEM MCP Server on Experience League.

| Tutorial                                                                                                                                                                                           | What it walks through                                                                                                                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [AEM MCP Server (hub)](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/mcp-servers/overview)                                                                  | Capability list and per-client connection steps. Treat its scope note with care: the page still says Cloud Manager sits outside the `aem` endpoint, which 2026.9.0 changed.                                                                                  |
| [Create test content without leaving your IDE](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/mcp-servers/accelerate-content-operations-with-aem-mcp-server) | Create and update AEM test content in natural language from the IDE                                                                                                                                                                                          |
| [Manage your website with the help of AI](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/mcp-servers/manage-your-website-with-ai)                            | Update a page and its linked content fragment, publish, then roll back - all by prompt                                                                                                                                                                       |
| [Run and debug AEM pipelines from your IDE](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/mcp-servers/cloud-manager)                                        | Start pipelines, debug failures, and manage programs and environments                                                                                                                                                                                        |
| [Check AEM content for brand compliance](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/mcp-servers/experience-governance-mcp-server)                        | Evaluate pages, text, and images against brand governance rules                                                                                                                                                                                              |
| [Search and analyze content with natural language](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/mcp-servers/content-ai-mcp-server)                         | Keyword, semantic, hybrid, and generative search over AEM Content AI sources, driven from CX Coworker through a companion Content AI MCP Server. Its endpoint is still an expiring experimental URL - read it from the tutorial rather than pinning it here. |

---

## AI Agents

### Official Adobe Agents

Adobe groups AEM capabilities in CX Enterprise Coworker into three areas. [Overview](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/overview)

| Agent                      | Purpose                                                                                                     | Status |
| -------------------------- | ----------------------------------------------------------------------------------------------------------- | ------ |
| **Brand Experience Agent** | Automates high-effort operational tasks via specialized sub-agents (Modernization, Production, Development) | GA     |
| **Content Advisor Agent**  | Discover, refine, and adapt assets via natural language for channel-ready variations                        | GA     |
| **Governance Agent**       | Enforces security, regulatory, and brand policies to protect brand integrity                                | GA     |

**Try before you buy:** [AEM Playground](https://www.aem.live/developer/aem-playground) - isolated sandbox for agentic workflows (auto-deletes after 30 days). Production access via the Agentic SKU - contact your Adobe CSM/TAM.

#### Where the Agents Run: CX Enterprise Coworker

Since early September 2026, AEM's agentic capabilities are generally available inside Adobe CX Enterprise Coworker, an AI teammate for marketing and CX teams. Authors reach them through the **Ask Coworker** entry point, and the capabilities collaborate with Coworker Chat rather than running as standalone agents inside AEM.

As of November 4, 2026, Coworker is also available inside third-party AI platforms - ChatGPT (as a plugin), Claude, Databricks Genie, Gemini for business, IBM watsonx Orchestrate, and Microsoft Copilot - with Amazon Quick and Snowflake expected soon (see Announcements above).

The [AEM access guide](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/overview#access-coworker-from-aem) shows the in-product panel and the entry points from the experience.adobe.com homepage.

| Resource                                                                                                                                        | What it covers                                                                      |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| [CX Enterprise Coworker Guide](https://experienceleague.adobe.com/en/docs/coworker/content/home)                                                | Product documentation for Coworker itself - chat, skills execution, human oversight |
| [Agentic AI in CX Enterprise Applications](https://experienceleague.adobe.com/en/docs/cx-enterprise-ai/experience-cloud-ai/overview/agentic-ai) | How agentic AI is structured across Experience Cloud                                |
| [Coworker Chat Use Cases](https://experienceleague.adobe.com/en/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/use-cases/overview)     | Worked examples of driving CX workflows from chat                                   |

Use the following groups to find a workflow in Adobe’s **Agentic Capabilities** documentation.

| Group                | Sub-capabilities                                                                                                                                                                                                                                                                                                                                               |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Brand Experience** | Experience Production (Content Create, Content Update, Figma to Visual Content Fragments, Forms), Development, Modernization, Onboarding                                                                                                                                                                                                                       |
| **Content Advisor**  | [Discovery](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/content-advisor/discovery/use-cases), [Content Optimization](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/content-advisor/content-optimization/use-cases) |
| **Brand Governance** | Brand governance plus permissions management                                                                                                                                                                                                                                                                                                                   |

#### Brand Experience Agent

Umbrella agent for operational automation. [Overview](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/overview)

##### Experience Production Agent

Automates content tasks across Sites and Forms. [Experience Production use cases](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/use-cases)

| Skill                                 | Description                                                                                                        | Documentation                                                                                                                                                                                         |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Content Update**                    | Update content in pages, Content Fragments, and assets from prompts or briefs                                      | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/content-update)                      |
| **Content Create Job**                | Create net-new content via natural language (Limited Availability - email `experience-production-agent@adobe.com`) | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/content-create)                      |
| **Figma to Visual Content Fragments** | Turn Figma designs into Visual Content Fragments                                                                   | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/figma-to-visual-content-fragments)   |
| **Adaptive Forms Authoring**          | Create and update Adaptive Forms through natural language                                                          | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/forms-use-cases)                     |
| **Interactive Communications**        | Create and refine statements, notices, and service records through Coworker                                        | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/interactive-communication-use-cases) |

**Content Update Skill Technical Details:**

| Aspect            | Details                                                       |
| ----------------- | ------------------------------------------------------------- |
| **Content Types** | Pages, Content Fragments, Assets                              |
| **Operations**    | Update, remove, replace, add content elements                 |
| **Input Methods** | Natural-language prompts, briefs, and annotated visual inputs |
| **Integration**   | Direct AEM author instance connectivity                       |

##### Experience Modernization Agent

AI-powered website migration to Edge Delivery Services. [Overview](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/modernization/overview)

| Skill                 | Description                                                             |
| --------------------- | ----------------------------------------------------------------------- |
| **Site Migration**    | Transform websites from any CMS, legacy AEM, or Figma into EDS projects |
| **Block Development** | Content-Driven Development methodology with Block Collection/Party      |
| **Design Extraction** | Extract colors, fonts, styles into CSS from source sites                |

**Console:** Available at `aemcoder.adobe.io` - no local setup required

##### Experience Development Agent

AI-assisted troubleshooting and build automation for AEM Cloud Service. See the [October highlights](#october-highlights) for Adobe’s development use cases.

| Capability                       | Description                                                                         |
| -------------------------------- | ----------------------------------------------------------------------------------- |
| **Pipeline Troubleshooting**     | Analyze logs and suggest fixes for failing Full Stack and Web Tier Config pipelines |
| **Conversational Cloud Manager** | Ask questions about programs, environments, and pipelines in natural language       |
| **Maintenance Windows**          | AI-assisted management of Quiet Hours and Update Free Periods                       |

**Access:** Requires Cloud Manager Developer or Program Manager role

#### Content Advisor Agent

Discover, refine, and adapt assets through natural language.

| Capability                     | Description                                                                          |
| ------------------------------ | ------------------------------------------------------------------------------------ |
| **Semantic Discovery**         | Find assets, Content Fragments, and Adaptive Forms using conversational prompts      |
| **Advanced Filtering**         | Format, orientation, dimensions, metadata, tags, folders, creation dates             |
| **Image Optimization**         | Format conversion, resolution, cropping, sharpening, background changes              |
| **Multi-Variant Production**   | Generate channel-ready renditions from single prompts (Instagram, web banners, etc.) |
| **Dynamic Variant Generation** | Create optimized variants as dynamic URLs for different channels                     |

#### Governance Agent

Brand integrity and compliance enforcement. [Overview](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-governance/overview)

| Capability                   | Description                                                                                                     |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Compliance Monitoring**    | Detect policy violations in real-time                                                                           |
| **Metadata Enforcement**     | Ensure assets have required metadata                                                                            |
| **Vulnerability Assessment** | List known vulnerabilities across AEM instances; filter by CVE, severity, environment, or component (2026.10.0) |
| **Brand Validation**         | Check content against tone, claims, logo, typography, imagery rules                                             |

**Integration:** Works with ChatGPT, Claude, and other AI systems via A2A and MCP protocols, including the unified AEM MCP Server (`aem` endpoint, which replaced the deprecated `/experience-governance` endpoint)

**Availability:** AEM as a Cloud Service and Edge Delivery Services (GA via Agentic SKU); progressive rollout to AEM 6.5 LTS on Managed Services is planned

#### Other Agentic Capabilities

Availability varies by capability and release.

| Capability                              | Description                                                                                                                                                                                  | Status |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| **Permission Management**               | Ask in plain language who can do what on a content path; the Governance Agent audits effective ACLs on author in real time, explaining access decisions and their source policies (2026.8.0) | GA     |
| **Content Supply Chain Agent**          | Two cooperating agents - CSC Blueprint maps the supply chain, CSC Integration implements governed data movement                                                                              | Beta   |
| **Workflow Inspection**                 | Ask Coworker which workflows are running or suspended, what is in the workflow inbox, or why a workflow failed (2026.10.0)                                                                   | GA     |
| **Dispatcher Insights**                 | Coworker analyzes Dispatcher caching and performance, traffic and request handling, and security configuration (2026.10.0)                                                                   | GA     |
| **Adaptive Form Authoring in Coworker** | Import PDF or XDP into an Adaptive Form, create REST API integrations, and write or edit form rules in natural language (2026.10.0)                                                          | GA     |
| **CX Coworker for Developers**          | CDN troubleshooting and code modernization guidance. Beta program is request-only: email `aem-devagent@adobe.com`                                                                            | Beta   |
| **Content Advisor Browser Extension**   | Recommends assets and offers Dynamic Media renditions in supported web applications (2026.12.0)                                                                                              | GA     |
| **GenAI Extension Generation**          | Accelerates extension development for Assets View (internal early adoption)                                                                                                                  | Beta   |

---

## Claude Code Skills

### Official Adobe Skills (adobe/skills)

The [adobe/skills](https://github.com/adobe/skills) repository is production-ready (main branch) and ships as a plugin marketplace. The AEM plugins are `aem-cloud-service`, `aem-6-5-lts`, `aem-edge-delivery-services`, `aem-eds-content-ops`, `aem-eds-personalization`, `aem-forms-edge-delivery-services`, and `aem-project-management`; the repo also carries App Builder, Commerce, Analytics/CJA, Workfront, and Creative Cloud plugins.

```bash
# Add the marketplace, then install the plugin you want (recommended)
/plugin marketplace add adobe/skills
/plugin install aem-cloud-service@adobe-skills

# Install via npx (Vercel Skills)
npx skills add adobe/skills --all

# Install via gh-upskill
gh upskill adobe/skills --all
```

AEM Cloud Service skills (`aem-cloud-service`):

| Skill                                | Description                                                                                                                                                     |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`code-assessment`**                | Detects and fixes Cloud Service code-quality issues locally - unbounded queries, deprecated API patterns, scheduler constraints, JCR/Oak index misconfiguration |
| **`migration`**                      | Migrates legacy AEM (6.x, AMS, on-prem) to Cloud Service using BPA/CAM data - scheduler, replication, HTL lint, dialog modernization                            |
| **`create-component`**               | Scaffolds dialogs, HTL, Sling Models, tests, and clientlibs                                                                                                     |
| **`aem-cloud-service-dispatcher`**   | Cloud config authoring, performance tuning, and security hardening                                                                                              |
| **`aem-workflow`**                   | Granite Workflow Engine design, process steps, and failure diagnosis                                                                                            |
| **`content-distribution`**           | Programmatic content publishing via the Replication API                                                                                                         |
| **`ensure-agents-md-cloud-service`** | Bootstraps `AGENTS.md` by detecting modules from `pom.xml`                                                                                                      |
| **`aem-rde`**                        | Rapid Development Environment assistance (beta)                                                                                                                 |

AEM 6.5 LTS skills (`aem-6-5-lts`): `aem-6-5-lts-dispatcher`, `aem-workflow`, `aem-replication`, `ensure-agents-md`, and `tuning-oak-query-indexes`.

EDS content operations (`aem-eds-content-ops`) adds 16 content and SEO skills: `accessibility-fix`, `bulk-metadata`, `content-audit`, `content-diff`, `cwv-optimizer`, `geo-rewrite`, `heading-optimizer`, `image-seo`, `internal-linking`, `link-rot-scanner`, `optel-interpreter`, `performance-budget`, `product-page-seo`, `query-index-optimizer`, `sitemap-audit`, `structured-data`.

Recent Adobe plugin skills (November and December 2026)

| Plugin                             | Skill                                                                                                                         | Description                                                                                                                            |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `aem-edge-delivery-services`       | [`catalog-site`](https://github.com/adobe/skills/blob/main/plugins/aem/edge-delivery-services/skills/catalog-site/SKILL.md)   | Build a searchable catalog from a list or spreadsheet, with item pages, filters and featured items                                     |
| `aem-forms-edge-delivery-services` | [`style-form`](https://github.com/adobe/skills/blob/main/plugins/aem/forms/edge-delivery-services/skills/style-form/SKILL.md) | Style Form block fields with CSS and package themes that authors can select per form                                                   |
| `aem-eds-personalization`          | **`personalize`**                                                                                                             | Section-based personalization for EDS pages - rules, a decision API, an A/B split, or Adobe Target choose the fragment a section shows |
| `aem-forms-edge-delivery-services` | **`create-custom-component`**                                                                                                 | Build custom components for AEM Forms on Edge Delivery Services with the Form block                                                    |
| `aem-edge-delivery-services`       | **`aem-block-library`**                                                                                                       | Add a new or changed block to the block library authors insert from                                                                    |
| `aem-edge-delivery-services`       | **`aem-layout-view`**                                                                                                         | Keep block and site code editable in the layout view WYSIWYG editor                                                                    |

### Official Adobe EDS Skills

Install official Adobe skills from [adobe/helix-website](https://github.com/adobe/helix-website/tree/main/.claude/skills):

```bash
# Install via gh-upskill
gh extension install trieloff/gh-upskill
gh upskill adobe/helix-website --all
```

15 skills available: `content-driven-development`, `page-import`, `building-blocks`, `content-modeling`, `testing-blocks`, `code-review`, `docs-search`, `block-inventory`, `block-collection-and-party`, `page-decomposition`, `identify-page-structure`, `scrape-webpage`, `generate-import-html`, `preview-import`, `authoring-analysis`

### AEM Core Skills (This Repository)

Each bundled skill has a `SKILL.md` in its own directory under `.claude/skills/`.

| Skill                    | Description                                                        | File                                                 |
| ------------------------ | ------------------------------------------------------------------ | ---------------------------------------------------- |
| **aem-htl**              | HTL/Sightly templating, data binding, contexts, i18n               | [View](.claude/skills/aem-htl/SKILL.md)              |
| **aem-sling-models**     | Sling Models, injectors, delegation, exporters                     | [View](.claude/skills/aem-sling-models/SKILL.md)     |
| **aem-osgi**             | OSGi services, configs, schedulers, events                         | [View](.claude/skills/aem-osgi/SKILL.md)             |
| **aem-clientlibs**       | Client libraries, dependencies, optimization                       | [View](.claude/skills/aem-clientlibs/SKILL.md)       |
| **aem-testing**          | Unit tests, AEM Mocks, integration tests                           | [View](.claude/skills/aem-testing/SKILL.md)          |
| **eds-blocks**           | EDS block development, patterns, utilities                         | [View](.claude/skills/eds-blocks/SKILL.md)           |
| **aem-caching-strategy** | Dispatcher/CDN caching, invalidation, permission-sensitive caching | [View](.claude/skills/aem-caching-strategy/SKILL.md) |

### Installation

```bash
# Run this from your AEM project and substitute the path to your clone.
mkdir -p .claude/skills
cp -R /path/to/awesome-aem-ai/.claude/skills/* .claude/skills/
```

Start Claude Code in the project root and type `/` to find the installed skills, for example `/aem-htl`.

### Skills Tools

| Tool                                                                 | Description                           | Install                                    |
| -------------------------------------------------------------------- | ------------------------------------- | ------------------------------------------ |
| [gh-upskill](https://github.com/trieloff/gh-upskill)                 | Install skills from any GitHub repo   | `gh extension install trieloff/gh-upskill` |
| [openskills](https://www.npmjs.com/package/openskills)               | Universal skills loader for AI agents | `npx openskills install`                   |
| [claude-skills-cli](https://www.npmjs.com/package/claude-skills-cli) | Create and validate Claude skills     | `npx claude-skills-cli init`               |

### Documentation

- [Claude Code Skills Docs](https://code.claude.com/docs/en/skills) - Official skill creation guide.
- [Agent Skills Repository](https://github.com/anthropics/skills) - Example skills and the skill specification.

---

## IDE Extensions & Plugins

### VS Code Extensions

| Extension           | Description                                   | Marketplace                                                                            |
| ------------------- | --------------------------------------------- | -------------------------------------------------------------------------------------- |
| **AEM Sync**        | Sync file changes to AEM automatically        | [Link](https://marketplace.visualstudio.com/items?itemName=Yinkai15.aemsync)           |
| **VSCode AEM Sync** | Sync files, folders, nodes to AEM             | [Link](https://marketplace.visualstudio.com/items?itemName=yamato-ltd.vscode-aem-sync) |
| **AEM Copilot**     | GitHub Copilot for AEM Edge Delivery Services | [Link](https://marketplace.visualstudio.com/items?itemName=neerajgrg93.aem-copilot)    |
| **AEM Explorer**    | Integrates AEM to VS Code for development     | [Link](https://marketplace.visualstudio.com/items?itemName=misonou.aemexplorer)        |

### IntelliJ Plugins

| Plugin      | Description                         | Marketplace                                               |
| ----------- | ----------------------------------- | --------------------------------------------------------- |
| **AEM IDE** | Comprehensive AEM development tools | [Link](https://plugins.jetbrains.com/plugin/9269-aem-ide) |

---

## AI Features by AEM Product

### Adobe GenStudio

GenStudio now also ships its own GA MCP server and a public REST API:

| Resource                      | Description                                                                                                                             | Link / Endpoint                                    |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **GenStudio MCP Server** (GA) | Insights (Meta/LinkedIn/Innovid performance + recommendations), Create (drafts from Express templates), Activate (publish approved ads) | `https://genstudio-services.adobe.io/mcp`          |
| **GenStudio Experience API**  | Public REST API to read approved Experiences and download assets via pre-signed URLs (OAuth Server-to-Server)                           | [Docs](https://developer.adobe.com/genstudio-api/) |

Works in Adobe CX Enterprise Coworker, Claude, ChatGPT, Codex, Writer, and Microsoft Copilot. Connection guide: [Connect AI assistants](https://experienceleague.adobe.com/en/docs/genstudio-for-performance-marketing/user-guide/ai-assistants/connect-ai-assistants). Note: Activate publishes live ads (irreversible) and can incur ad spend.

Product overview - see the GenStudio product page linked under Official Resources above:

| Feature                    | Description                                                                             |
| -------------------------- | --------------------------------------------------------------------------------------- |
| **Performance Marketing**  | AI-powered content supply chain for creating, managing, and measuring marketing content |
| **Content Generation**     | Generate on-brand content variations across channels                                    |
| **Brand Compliance**       | Ensure content meets brand guidelines using AI                                          |
| **Multi-Channel Delivery** | Optimize and deliver content to web, social, email, and ads                             |

### AEM Sites

| Feature                         | Description                                                                                                 | Documentation                                                                                                                                                   |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Visual Content Fragments**    | Render structured content as formatted HTML experiences for visual preview before publication (GA 2026.6.0) | Release notes 2026.6.0                                                                                                                                          |
| **AI Translation**              | LLM-powered content translation (Azure OpenAI as provider, more LLMs planned)                               | Release notes 2026.6.0                                                                                                                                          |
| **Generate Variations**         | AI-powered content variations for Content Fragments and EDS                                                 | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/generate-variations/generate-variations-integrated-editor) |
| **Generative AI Overview**      | GenAI for content creation and personalization                                                              | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/generative-ai/generative-ai-in-aem)                                  |
| **Replication troubleshooting** | CX Enterprise Coworker investigates publishing failures and recommends next steps in read-only mode         | Release notes 2026.12.0                                                                                                                                         |

### AEM Assets

| Feature                                  | Description                                                                                                                                                       | Documentation                                                                                                                             |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **AI Search**                            | Natural language asset search ("a family at the beach") without exact metadata matches; multilingual, typo-tolerant intent matching in Content Hub (GA 2026.10.0) | Release notes 2026.10.0                                                                                                                   |
| **Brand Aware Metadata**                 | AI-generated custom metadata on upload or reprocessing using prompt libraries (GA in 2026.11.0)                                                                   | November release notes above                                                                                                              |
| **AI-Generated Video Captions**          | Automatic caption generation for Dynamic Media with OpenAPI videos, with multi-caption and multi-audio track support (GA 2026.10.0)                               | Release notes 2026.10.0                                                                                                                   |
| **Assets Onboarding Agent**              | AI-guided DAM setup for new orgs - conversational planning plus auto-created folder hierarchies, tag taxonomies, and metadata forms (Beta)                        | Release notes 2026.7.0                                                                                                                    |
| **Generate Renditions from Content Hub** | Create channel-specific asset variants (resize, crop, compress, reformat) directly from the search bar                                                            | Release notes 2026.7.0                                                                                                                    |
| **Smart Collections**                    | Collections that stay current automatically from defined search criteria, storing the query instead of individual assets (GA 2026.10.0)                           | Release notes 2026.10.0                                                                                                                   |
| **C2PA Metadata**                        | Renditions carry C2PA provenance metadata for labeling GenAI content, extended to Dynamic Media (GA 2026.8.0)                                                     | Release notes 2026.8.0                                                                                                                    |
| **Auto Translate & Auto Reflow**         | Dynamic Media templates: AI translates text across locales and adapts one template to other formats (Beta)                                                        | Release notes 2026.9.0                                                                                                                    |
| **Content Advisor Browser Extension**    | Asset recommendations in supported web applications (GA)                                                                                                          | Release notes 2026.12.0                                                                                                                   |
| **Smart Tags**                           | Automatic AI tagging for images and videos                                                                                                                        | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/manage/smart-tags)                      |
| **Smart Crop**                           | AI-powered focal point detection and cropping                                                                                                                     | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-learn/assets/dynamic-media/images/smart-crop-feature-video-use)      |
| **Dynamic Media AI**                     | Smart imaging and video optimization                                                                                                                              | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-learn/assets/dynamic-media/dynamic-media-overview-feature-video-use) |
| **Content Advisor Agent**                | Natural language asset discovery and refinement                                                                                                                   | See AI Agents above                                                                                                                       |

### AEM Forms

| Feature                                    | Description                                                                                 | Documentation                                                                                                                             |
| ------------------------------------------ | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Generative AI for Forms**                | AI-powered form generation and panel creation                                               | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/forms/forms-overview/early-access-ea-features) |
| **AI Assistant**                           | Product knowledge and authoring assistance                                                  | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/ai-assistant/ai-assistant-in-aem)    |
| **Content Advisor Agent**                  | Intelligent search across Adaptive Forms                                                    | See AI Agents above                                                                                                                       |
| **Adaptive Form Authoring in Coworker**    | Chat-driven PDF/XDP import, REST API integrations, and rule authoring (2026.10.0)           | See AI Agents above                                                                                                                       |
| **Interactive Communications in Coworker** | Create and refine customer communications from a brief, template, image, or PDF (2026.11.0) | See Experience Production above                                                                                                           |

### AEM Guides

| Feature                  | Description                                                             | Documentation                                                                                                                                                 |
| ------------------------ | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **AI Assistant**         | Smart help and authoring features                                       | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-guides/using/user-guide/ai-assistant-aem/ai-assistant)                                   |
| **Smart Suggestions**    | Semantically similar existing topics surfaced for reuse while authoring | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-guides/using/user-guide/ai-assistant-aem/ai-assistant-standard/ai-assistant-right-panel) |
| **Agentic AI Assistant** | Agentic smart tagging for DITA content                                  | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-guides/using/user-guide/ai-assistant-aem/ai-assistant-agentic/ai-assistant-agentic)      |

### AEM Screens

For digital signage, distinguish asset preparation from playback. An author can prepare images using [AEM Assets tools](#aem-assets). Check the [AEM Screens documentation](https://experienceleague.adobe.com/en/docs/experience-manager-screens/user-guide/aem-screens-introduction) for the capabilities of your channel and player. This guide has not verified native AI cropping or AI-assisted A/B testing in Screens.

### Migration & Modernization

| Feature                                | Description                                                                                                                                                                                   | Documentation                                                                                                                                                |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Experience Modernization Agent**     | AI-assisted migration to Edge Delivery Services                                                                                                                                               | See AI Agents above                                                                                                                                          |
| **Cloud Migration via AEM MCP Server** | Cloud Migration capabilities are part of the unified AEM MCP Server as of 2026.10.0                                                                                                           | See MCP Servers above                                                                                                                                        |
| **Cloud Migration Agent Skill**        | AI-assisted code migration in the IDE - pattern detection across scheduler, replication, HTL, dialog, and InputStream code; Oak index conversion and migration validation in beta (2026.10.0) | See Claude Code Skills above                                                                                                                                 |
| **AEM Modernization Tools**            | Convert legacy AEM to modern patterns                                                                                                                                                         | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/migration/moving-to-aem-as-a-cloud-service/aem-modernization-tools) |

---

## Adobe LLM Optimizer

Generative Engine Optimization (GEO) for AI search visibility in ChatGPT, Perplexity, Copilot, Gemini, and other LLM-driven assistants.

### Overview

Adobe LLM Optimizer is a generative AI-first application designed to help brands enhance their visibility, accuracy, and influence in AI-driven search environments. It provides insights into brand presence in AI-generated answers, offers prescriptive content recommendations, and automates optimization fixes.

### Key Features

| Feature                         | Description                                                                                          | Documentation                                                                                            |
| ------------------------------- | ---------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Brand Presence Dashboard**    | Command center for brand mentions, citations, and sentiment in AI responses                          | [Docs](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/essentials/overview)               |
| **Optimization Opportunities**  | Auto-detected insights for site and content improvements                                             | [Docs](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/dashboards/opportunities)          |
| **Customer Configuration**      | Configure categories, topics, prompts, brand aliases                                                 | [Docs](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/dashboards/customer-configuration) |
| **Optimize at Edge**            | CDN-layer optimizations without CMS authoring changes; Claude model support for content optimization | [Docs](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/resources/optimize-at-edge)        |
| **Agentic Traffic Dashboard**   | Monitor traffic from AI assistants and agents hitting your properties                                | New in 2026                                                                                              |
| **Referral Traffic Insights**   | Track user clicks from AI citations, with model/platform change markers on charts                    | New in 2026                                                                                              |
| **Adobe Analytics Integration** | Connect Adobe Analytics to measure referral traffic and business impact (GA)                         | New in 2026                                                                                              |

LLM Optimizer is part of Adobe's Brand Visibility solution (Summit 2026, linked under Announcements above) alongside Brand Concierge and LLM Apps (see the next section).

### Tutorials & Guides

| Resource                         | Description                                                      | Link                                                                                                                       |
| -------------------------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Quick Start**                  | Onboarding and initial setup guide                               | [Docs](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/essentials/quick-start)                              |
| **Best Practices**               | Strategic planning, onsite/offsite optimization, agentic traffic | [Docs](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/essentials/best-practices)                           |
| **Interactive Tour**             | Hands-on tour of Adobe LLM Optimizer                             | [Demo](https://business.adobe.com/resources/llm-optimizer-interactive-tour.html)                                           |
| **Why We Created LLM Optimizer** | Product vision and use cases                                     | [Blog](https://experienceleaguecommunities.adobe.com/adobe-experience-manager-sites-8/why-we-created-llm-optimizer-227991) |

### Integration

- Native integration with AEM as a Cloud Service
- Optimize EDS sites for LLM visibility
- Configure CDN for AI agent traffic targeting

**Use Cases:**

- Improve brand citations in AI-generated answers
- Optimize content structure for LLM readability
- Track performance across ChatGPT, Google AI Overviews, Copilot, Gemini, Perplexity
- Automated optimization fixes via CDN edge deployments

### Getting Started

1. Complete domain onboarding
2. Configure categories, topics, and prompts
3. Set up CDN log forwarding
4. Monitor brand presence dashboard
5. Apply optimization recommendations

The official documentation home is linked under Official Resources above.

## Adobe LLM Apps

Brand-owned actions and interactive widgets that run inside AI assistants - ChatGPT and Claude today - built, governed, and deployed from AEM.

### What It Is

LLM Optimizer gets a brand mentioned in AI answers; LLM Apps makes the brand actionable there. An app groups actions such as "find a store", "compare products", or "book a service". When a user's request matches an action, the assistant calls it and renders the result as a branded widget in the conversation. Open it from AEM Experience Hub or directly at [experience.adobe.com/llm-apps](https://experience.adobe.com/llm-apps).

**Availability (November 2026):** Adobe's documentation states that LLM Apps is available to all AEM Sites Cloud Service customers to develop and manage their own apps. App invocations will count toward AEM Sites Content Requests once metering begins; Adobe has not yet announced the rate or the start date. The earlier beta onboarding pages have been removed.

### Building Blocks

| Concept            | What it is                                                                                                                   |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| **LLM App**        | The branded unit users add to an assistant; groups all actions and deploys as one                                            |
| **Action**         | A capability the assistant can invoke; its name, description, and input schema are managed in the LLM Apps UI, not in code   |
| **Action handler** | Server-side function that validates input, calls your APIs, and returns text plus structured data; runs on Adobe I/O Runtime |
| **Widget**         | The visual response (card, carousel, table, form), built as an Edge Delivery Services block and served from an EDS site      |
| **MCP server**     | The endpoint each deployment exposes; ChatGPT and Claude connect to it to discover and invoke the actions                    |

Handlers and widgets live in two separate repositories. Adobe can create and host both (managed infrastructure), or you bring your own through Cloud Manager - GitHub, GitHub Enterprise, GitLab, Bitbucket, or Azure DevOps.

### Documentation

| Topic                       | What it covers                                                                     | Link                                                                                                         |
| --------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Architecture**            | How UI-managed action settings, handler code, and widget code fit together         | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/build-first-app/app-architecture)           |
| **Set Up Infrastructure**   | Setup wizard, managed versus own repositories, Cloud Manager prerequisites         | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/build-first-app/create-app)                 |
| **Generate Actions**        | Have the platform analyze your website and generate actions, handlers, and widgets | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/build-first-app/creating-actions)           |
| **Create an Action**        | Build an action from scratch and connect an EDS widget                             | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/add-new-action/create-action)               |
| **Customize Handlers**      | Replace generated sample behavior with calls to your own systems                   | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/customize-generated-app/customize-handler)  |
| **Customize Widgets**       | Edit the generated EDS blocks, styling, and interactive controls                   | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/customize-generated-app/widgets)            |
| **Variables & Secrets**     | App-level configuration and secrets for handlers                                   | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/customize-generated-app/app-variables)      |
| **ChatGPT Extensions**      | Extra ChatGPT entry points and display modes for widgets                           | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/customize-generated-app/chatgpt-extensions) |
| **End-User Authentication** | Sign users in with your own identity provider; mark actions public or protected    | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/authenticate-end-users/authentication)      |
| **Deploy**                  | Deploy to Stage, review, and promote to Production                                 | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/deploy-and-test/deploy-your-app)            |
| **Test in ChatGPT**         | Add the staging MCP server URL as a ChatGPT plugin                                 | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/deploy-and-test/test-in-chatgpt)            |
| **Test in Claude**          | Add the staging MCP server URL as a Claude custom connector                        | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/deploy-and-test/test-in-claude)             |
| **Submit to ChatGPT**       | Generate and verify the submission package for OpenAI's plugin directory           | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/submit-your-app/prepare-submission)         |
| **Analytics**               | Report on action calls in Adobe Analytics and Customer Journey Analytics           | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/measure-your-app/analytics-setup)           |
| **Local Development**       | Run and test handlers locally                                                      | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/reference/development)                      |
| **Troubleshooting**         | Common deployment, connection, and widget problems                                 | [Docs](https://experienceleague.adobe.com/en/docs/llm-apps/using/reference/troubleshooting)                  |

### Developer Resources

- [llm-apps-boilerplate](https://github.com/adobe-rnd/llm-apps-boilerplate) - Adobe's starter repository for action handlers, with a local MCP server on port 9080 and a bundled `llm-apps-action-author` agent skill that scaffolds and validates handlers (Adobe Technology License, not open source).

The server runtime is published separately as `@adobe/llm-apps-runtime` (listed under npm Packages below). It builds on the MCP TypeScript SDK and the MCP Apps extension.

### Things to Know

- Generated actions ship with sample behavior. Connect the handlers to real systems and review the widgets before exposing an app to customers.
- Action metadata is owned by the LLM Apps UI. The deploy pipeline writes it into `actions.json`, so editing descriptions or schemas in the repository has no effect.
- Analytics is uneven across platforms: ChatGPT sends full platform details, while Claude sends only the platform name and no user ID, so Customer Journey Analytics skips Claude action calls.
- Directory submission tooling covers ChatGPT only. Claude is reached by adding the MCP server URL as a custom connector.

---

## Edge Delivery Services AI

### Official Documentation (aem.live)

| Resource                    | Description                                                                  | Link                                                                |
| --------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| **Developer Tutorial**      | Get started with EDS in 10-20 minutes                                        | [Tutorial](https://www.aem.live/developer/tutorial)                 |
| **AI Coding Agents**        | Guide to using Claude Code, Cursor, Codex, Gemini, Copilot, and Zed with EDS | [Guide](https://www.aem.live/developer/ai-coding-agents)            |
| **llms.txt**                | AEM documentation optimized for AI consumption                               | [llms.txt](https://www.aem.live/llms.txt)                           |
| **Block Collection**        | Curated production-ready blocks                                              | [Blocks](https://www.aem.live/developer/block-collection)           |
| **CLI Reference**           | aem up, aem import commands                                                  | [CLI](https://www.aem.live/developer/cli-reference)                 |
| **Block Party**             | Community-built blocks showcase                                              | [Block Party](https://www.aem.live/developer/block-party/)          |
| **Universal Editor Blocks** | Blocks for UE authoring                                                      | [UE Blocks](https://www.aem.live/developer/universal-editor-blocks) |

### Adobe Helix Claude Skills

Official skills from the `adobe/helix-website` repository (linked under Claude Code Skills above):

| Category          | Skill                        | Description                                     |
| ----------------- | ---------------------------- | ----------------------------------------------- |
| **Orchestration** | `content-driven-development` | Complete workflow for building/modifying blocks |
| **Orchestration** | `page-import`                | Orchestrates migrating webpages to AEM EDS      |
| **Functional**    | `building-blocks`            | Core block development                          |
| **Functional**    | `content-modeling`           | Content schema definitions                      |
| **Functional**    | `testing-blocks`             | Block testing and validation                    |
| **Functional**    | `code-review`                | Code review workflows                           |
| **Research**      | `docs-search`                | Search AEM documentation                        |
| **Research**      | `block-inventory`            | Track available blocks                          |
| **Research**      | `block-collection-and-party` | Find existing blocks                            |
| **Research**      | `authoring-analysis`         | Analyze authoring patterns                      |
| **Import**        | `page-decomposition`         | Break pages into components                     |
| **Import**        | `identify-page-structure`    | Detect page layout                              |
| **Import**        | `scrape-webpage`             | Web scraping utilities                          |
| **Import**        | `generate-import-html`       | HTML import generation                          |
| **Import**        | `preview-import`             | Preview imports                                 |

### Installing Adobe Skills

```bash
# Install gh-upskill extension
gh extension install trieloff/gh-upskill

# Add Adobe EDS skills to your project
gh upskill adobe/helix-website

# Or install standalone
curl -fsSL https://raw.githubusercontent.com/trieloff/gh-upskill/main/install.sh | bash
upskill adobe/helix-website --all
```

---

## Development Tools

### AI Grounding & Configuration

Essential files for grounding AI agents (Claude, Cursor, Copilot) in AEM Cloud Service project context.

| File                          | Purpose          | Description                                                                                                               |
| ----------------------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **`AGENTS.md`**               | AI Grounding     | Markdown file at project root providing AEM/OSGi context to AI agents. Prevents hallucinations of legacy patterns.        |
| **`.aem-skills-config.yaml`** | Metadata Storage | Config file for project-specific metadata (Java package, group ID) to ensure AI-generated code follows local conventions. |
| **`llms.txt`**                | AI Documentation | AEM documentation formatted for AI consumption (linked under Edge Delivery Services AI above).                            |

### AEM Code Assessment Skill

Use Adobe’s [Code Assessment Skill](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/local-development-with-ai/code-assessment-skill) to review AEM Cloud Service code in your IDE. It checks for issues such as deprecated APIs, unbounded queries and missing HTTP timeouts. Review proposed changes and run your project’s tests before merging.

### Spectrum Design-System MCP Servers

Official local MCP servers for the design system behind all Adobe UIs - useful when building App Builder UI extensions for AEM and Cloud Manager with React Spectrum:

| Server                       | Scope                                                                                | Links                                                                                                                                                                      |
| ---------------------------- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **React Spectrum (S2) MCP**  | Component docs, S2 icon/illustration search, style macro values (npx, no auth)       | [Registry record](https://github.com/AdobeDocs/ai-registry-docs/blob/main/mcp-servers/react-spectrum-mcp.md) / [Repo](https://github.com/adobe/react-spectrum)             |
| **Spectrum Design Data MCP** | Design tokens and component API schemas, queryable by name, type, category, or value | [Registry record](https://github.com/AdobeDocs/ai-registry-docs/blob/main/mcp-servers/spectrum-design-data-mcp.md) / [Repo](https://github.com/adobe/spectrum-design-data) |
| **React Aria MCP**           | Accessible primitives documentation                                                  | [Registry record](https://github.com/AdobeDocs/ai-registry-docs/blob/main/mcp-servers/react-aria-mcp.md)                                                                   |

### npm Packages

#### Official Adobe Packages

| Package                                                                                              | Description                                                                                 | Install                                             |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| [@adobe/aio-cli](https://www.npmjs.com/package/@adobe/aio-cli)                                       | Adobe I/O CLI v12 for App Builder, Cloud Manager and RDE. Requires Node.js 20.17.0 or later | `npm i -g @adobe/aio-cli@12`                        |
| [@adobe/aio-cli-plugin-aem-rde](https://www.npmjs.com/package/@adobe/aio-cli-plugin-aem-rde)         | Deploy to and manage AEM Rapid Development Environments                                     | `aio plugins:install @adobe/aio-cli-plugin-aem-rde` |
| [@adobe/llm-apps-runtime](https://www.npmjs.com/package/@adobe/llm-apps-runtime)                     | Server runtime for Adobe LLM Apps action handlers                                           | `npm i @adobe/llm-apps-runtime`                     |
| [@adobe/aem-cli](https://www.npmjs.com/package/@adobe/aem-cli)                                       | AEM/EDS CLI for local development                                                           | `npm i -g @adobe/aem-cli`                           |
| [@adobe/aem-headless-client-js](https://www.npmjs.com/package/@adobe/aem-headless-client-js)         | AEM Headless SDK Client                                                                     | `npm i @adobe/aem-headless-client-js`               |
| [@adobe/aem-import-helper](https://www.npmjs.com/package/@adobe/aem-import-helper)                   | Helper tool for importing sites to AEM                                                      | `npm i @adobe/aem-import-helper`                    |
| [@adobe/aem-upload](https://www.npmjs.com/package/@adobe/aem-upload)                                 | AEM Assets direct binary uploading                                                          | `npm i @adobe/aem-upload`                           |
| [@adobe/aem-spa-page-model-manager](https://www.npmjs.com/package/@adobe/aem-spa-page-model-manager) | SPA Editor page model manager                                                               | `npm i @adobe/aem-spa-page-model-manager`           |

#### Development Tools

| Package                                                                          | Description                            | Install                         |
| -------------------------------------------------------------------------------- | -------------------------------------- | ------------------------------- |
| [aemsync](https://www.npmjs.com/package/aemsync)                                 | Code sync for Sling/AEM                | `npm i -g aemsync`              |
| [aem-clientlib-generator](https://www.npmjs.com/package/aem-clientlib-generator) | Creates AEM ClientLibs config files    | `npm i aem-clientlib-generator` |
| [aem-import-builder](https://www.npmjs.com/package/aem-import-builder)           | AI capabilities for AEM import scripts | `npm i aem-import-builder`      |

### CLI Commands

```bash
# AEM CLI - local development server with AI coding agents support
aem up

# AEM Project Archetype
mvn archetype:generate -DarchetypeGroupId=com.adobe.aem -DarchetypeArtifactId=aem-project-archetype
```

---

## WKND Dispatcher Review

Use the [WKND reference project](#open-source) to practice checking an AI-generated explanation of Dispatcher caching.

1. In a WKND checkout, record the revision with `git rev-parse HEAD` and note any local changes with `git status --short`.
2. Open the project in your coding assistant and try this prompt.

   > Read the Dispatcher configuration for the WKND publish farm. Explain which files define cache invalidation and whether response headers affect expiry. Cite the file and line for each observation. List any runtime assumptions you cannot verify from the checkout. Leave the files unchanged.

3. Follow the cited includes yourself. Compare the explanation with [Adobe’s Dispatcher configuration reference](https://experienceleague.adobe.com/en/docs/experience-manager-dispatcher/using/configuring/dispatcher-configuration) and the bundled `aem-caching-strategy` skill (linked under Claude Code Skills above).
4. Record each conclusion alongside its source. If a conclusion depends on headers returned by a running publisher, mark it unverified until you have observed those headers locally.

---

## Best Practices & AI Workflow

Guidelines for successfully integrating AI into your AEM development lifecycle.

### Core Principles

| Principle                                    | Guidance                                                                                                                                                                                      |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Ground the Agent First**                   | Always ensure `AGENTS.md` is present at the root of your project so AI agents (Claude, Cursor, Copilot) understand they are working on an AEM Cloud Service Java/OSGi project                 |
| **Use Specialized Skills Over General Chat** | Prefer specialized instruction sets like `create-component` or `aem-cloud-service-dispatcher` over general prompts; they encode multi-step Adobe best practices and mandatory file structures |
| **Connect to the Runtime**                   | Use MCP servers (AEM Quickstart and Dispatcher) to give your AI "eyes" into the running environment for debugging OSGi failures and request traces in real time                               |
| **Iterative Component Creation**             | Provide a detailed dialog specification (field names, types, labels) to the `create-component` skill for a high-fidelity first draft                                                          |
| **Verify Locally Before Deployment**         | Use the `aem-cloud-service-dispatcher` skill and MCP server to validate configurations against your local Docker container before committing to Cloud Manager                                 |

### Standard AI-Enhanced Workflow

| Step             | Action                                                                         |
| ---------------- | ------------------------------------------------------------------------------ |
| **1. Bootstrap** | Run `ensure-agents-md-cloud-service` to initialize project context             |
| **2. Develop**   | Use `create-component` to scaffold backend and frontend code                   |
| **3. Debug**     | Use `aem-logs` and `diagnose-osgi-bundle` via MCP to fix runtime issues        |
| **4. Harden**    | Use the `aem-cloud-service-dispatcher` skill to audit security and performance |
| **5. Refine**    | Use `Generate Variations` in the AEM Editor to polish copy and images          |

---

## Tutorials & Learning

### Official Adobe Learning

| Resource                       | Description                             | Link                                                                                                                                                            |
| ------------------------------ | --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Generative AI in AEM Sites** | Video tutorial on GenAI features        | [Video](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/expert-resources/cloud-5/season-3/cloud5-generative-ai-for-aem-sites) |
| **Agent Skills Setup**         | Configure agent skills for AEM projects | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/ai-assisted-development/setup/agent-skills)                         |
| **AI Component Development**   | Build AEM components with AI assistance | [Docs](https://experienceleague.adobe.com/en/docs/experience-manager-learn/cloud-service/ai/ai-assisted-development/use-cases/component-development)            |

### Experience League AI Recipes

Browse the [AI Recipe Library](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224) for [workflows shared by the Adobe Experience League Community](https://experienceleaguecommunities.adobe.com/ai-recipe-library-guides-227/what-is-the-ai-recipe-library-253662). These examples come from community contributors. We checked the links on December 13, 2026. We have not run the recipes.

| Area              | Recipe                                                                                                                                                                                      | What you can try                                                                                              |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| AEM Sites         | [Test authoring dialogs](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/ai-assisted-authoring-tests-for-aem-dialogs-253572)                                            | Use Claude Code and Playwright to insert a component, fill out its dialog and save it in the Touch UI editor. |
| AEM backend       | [AEM Test Gate](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/aem-test-gate-a-claude-code-hook-skill-that-writes-runs-and-repairs-junit-tests-253768)                 | Use a Claude Code hook and skill to generate JUnit tests, run them and repair failures.                       |
| Content migration | [Migrate content into AEM](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/ai-powered-content-migration-accelerator-non-aem-to-aem-253564)                              | Extract content from an existing site and transform it into structured content for AEM.                       |
| AEM Forms         | [Select a letter layout](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/letter-layout-selector-for-aem-forms-interactive-communications-rules-plus-optional-ai-254013) | Choose an Interactive Communications template using layout rules and optional AI assistance.                  |
| EDS               | [Turn a prototype into authorable blocks](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/from-ai-prototype-to-production-an-aem-edge-delivery-workflow-253180)         | Adapt an AI prototype to your design system and content model for use in Universal Editor.                    |
| EDS               | [Check CSS design tokens](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/design-token-guardrails-for-eds-enforced-while-claude-code-writes-your-css-253632)            | Catch hard-coded style values as Claude Code writes block CSS.                                                |
| EDS               | [Review a pull request](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/ai-assisted-pr-review-skill-for-aem-edge-delivery-services-253764)                              | Use Claude Code and the GitHub CLI to summarize a diff and flag changes for human review.                     |
| MCP               | [Connect Workfront, AEM and CJA](https://experienceleaguecommunities.adobe.com/ai-recipe-library-224/cross-product-mcp-orchestration-one-request-across-workfront-aem-and-cja-254014)       | Route a question across Workfront, AEM and Customer Journey Analytics and combine the results.                |

### Hands-on Labs

Step-by-step tutorials for practical AI implementation in AEM.

| Lab       | Topic                                                                         | Duration  | Description                                                                      |
| --------- | ----------------------------------------------------------------------------- | --------- | -------------------------------------------------------------------------------- |
| **Lab 1** | [AEM MCP Server](tutorials/lab-1-aem-mcp-server.md)                           | 20-30 min | Connect to Adobe-hosted AEM MCP or a community server on a local SDK             |
| **Lab 2** | [Experience Production Agent](tutorials/lab-2-experience-production-agent.md) | 25-35 min | Update Sites content and author Forms and Interactive Communications in Coworker |
| **Lab 3** | [Claude Code Skills](tutorials/lab-3-claude-code-skills.md)                   | 30-40 min | Enhance AEM/EDS development with AI skills                                       |
| **Lab 4** | [ACM MCP Server](tutorials/lab-4-acm-mcp-server.md)                           | 10-15 min | Inspect local ACM server metadata (experimental, local SDK only)                 |

**Quick Start:**

```bash
git clone https://github.com/narendragandhi/awesome-aem-ai.git
cd awesome-aem-ai/tutorials
```

### Certifications

- [Adobe Certification Program](https://certification.adobe.com/) - AEM Sites, Assets, and Developer certifications.

---

## Community Projects

### Open Source

| Project                                                                         | Description                 | Stars                                                                                          |
| ------------------------------------------------------------------------------- | --------------------------- | ---------------------------------------------------------------------------------------------- |
| [ACS AEM Commons](https://github.com/Adobe-Consulting-Services/acs-aem-commons) | Community utilities for AEM | ![GitHub stars](https://img.shields.io/github/stars/Adobe-Consulting-Services/acs-aem-commons) |
| [AEM Guides WKND](https://github.com/adobe/aem-guides-wknd)                     | Sample AEM project          | ![GitHub stars](https://img.shields.io/github/stars/adobe/aem-guides-wknd)                     |
| [AEM Boilerplate](https://github.com/adobe/aem-boilerplate)                     | EDS starter template        | ![GitHub stars](https://img.shields.io/github/stars/adobe/aem-boilerplate)                     |

### Community Tools

| Tool                     | Description                                                                                                              | Link                                                     |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------- |
| **AEM Groovy Console**   | Script execution for AEM                                                                                                 | [GitHub](https://github.com/orbinson/aem-groovy-console) |
| **AEM Block Collection** | Curated EDS blocks                                                                                                       | [GitHub](https://github.com/adobe/aem-block-collection)  |
| **SLICC**                | Browser-native AI agent that mounts da.live and Helix 6 AEM Source Bus content as a filesystem agents can read and write | [GitHub](https://github.com/ai-ecoverse/slicc)           |

---

## Videos & Presentations

### Adobe Developers Live

| Video                                       | Description                                            | Link                                                                                                             |
| ------------------------------------------- | ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| **Building the Agentic Web**                | AEM Agents, Content AI Foundational - ADL 2025 Keynote | [YouTube](https://www.youtube.com/watch?v=wIJKwPBbuPk)                                                           |
| **Bringing Intelligence to Content in AEM** | Content AI in AEM - ADL 2025                           | [YouTube](https://www.youtube.com/watch?v=aGw1eCnHC7g)                                                           |
| **Accelerate your Edge Delivery Tutorial**  | EDS Tutorial with AEM trial                            | [YouTube](https://www.youtube.com/watch?v=RlXJ3zZgpgk)                                                           |
| **AEM Release 2026.03**                     | Release overview with latest AI features               | [Video](https://experienceleague.adobe.com/en/docs/events/aemcs-release-update-recordings/2026/2026-3-0)         |
| **AEM Release 2026.01**                     | Release overview with latest AI features               | [Video](https://experienceleague.adobe.com/en/docs/events/aemcs-release-update-recordings/2026/2026-1-0)         |
| **Brand Concierge at Developers Live**      | Enhance onsite experience with Brand Concierge         | [Video](https://experienceleague.adobe.com/en/docs/events/adobe-developers-live-recordings/2025/brand-concierge) |
| **AEM Release 2025.01**                     | New AI features in AEM 2025.01                         | [YouTube](https://www.youtube.com/watch?v=IFrwcUGMFQI)                                                           |
| **AEM Release 2025.02**                     | Content Fragment Auto Tagging, EDS features            | [YouTube](https://www.youtube.com/watch?v=kX5dWW5kJ_0)                                                           |

### AI & MCP Tutorials

| Video                                 | Description                                          | Link                                                                                                                                    |
| ------------------------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Unlocking AEM's Potential with AI** | AI integration in AEM - Agentic, GenAI, AI Assistant | [YouTube](https://www.youtube.com/watch?v=2J5doCFH4TQ)                                                                                  |
| **AI Assistant in AEM**               | Configuration and live demo                          | [YouTube](https://experienceleague.adobe.com/en/docs/events/adobe-customer-success-webinar-recordings/2025/aem2025/ai-assistant-in-aem) |

### YouTube Channels

- [Adobe Experience League](https://www.youtube.com/channel/UCZmdiWfGGoTPBnyNkB8Il5w) - Official Adobe tutorials and release updates.
- [AEM Geeks](https://www.youtube.com/@aemgeeks) - Community AEM tutorials.
- [aem-live](https://www.youtube.com/@aem-live) - Official Adobe AEM channel.

### Webinars

- [Monthly AEM Community Webinars](https://experienceleaguecommunities.adobe.com/) - Recurring community sessions on Experience League.

---

## Related Awesome Lists

- [Awesome AEM](https://github.com/emincansumer/awesome-aem) - Curated list of AEM/CQ5 resources.
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) - MCP server collection.
- [Awesome LangChain](https://github.com/kyrolabs/awesome-langchain) - LangChain resources.
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) - Claude Code skills, hooks, and tools.

---

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

### How to Contribute

1. Fork this repository
2. Create a new branch (`git checkout -b feature/add-resource`)
3. Add your resource to the appropriate section
4. Commit your changes (`git commit -am 'Add awesome resource'`)
5. Push to the branch (`git push origin feature/add-resource`)
6. Create a Pull Request

### Contribution Guidelines

- Ensure the resource is relevant to AEM and AI
- Provide accurate descriptions
- Include working links
- Follow the existing format

---

<p align="center">
  <sub>Built with AI for the AEM Community · Licensed under <a href="https://creativecommons.org/publicdomain/zero/1.0/">CC0 1.0</a></sub>
</p>
