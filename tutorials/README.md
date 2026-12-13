# AEM AI Hands-on Labs

This directory contains hands-on tutorials for working with AI tools in Adobe Experience Manager.

## Labs Overview

| Lab | Topic | Duration | Prerequisites |
|-----|-------|----------|---------------|
| **Lab 1** | [Connect an MCP client to AEM](lab-1-aem-mcp-server.md) | 20-30 min | AEM Cloud Service and a supported client, or local AEM SDK, Node.js 22+, and Claude Code |
| **Lab 2** | [Experience Production in Coworker](lab-2-experience-production-agent.md) | 25-35 min | AEM Cloud Service with CX Enterprise Coworker enabled |
| **Lab 3** | [Claude Code skills for AEM](lab-3-claude-code-skills.md) | 30-40 min | Claude Code, AEM/EDS project |
| **Lab 4** | [Inspect ACM MCP metadata](lab-4-acm-mcp-server.md) (experimental) | 10-15 min | Isolated local AEM SDK with ACM and its MCP module already installed |

## Getting Started

### Prerequisites Checklist

- [ ] Node.js 22+ installed for the local SDK path in Lab 1
- [ ] AEM as a Cloud Service access (or local AEM SDK)
- [ ] Claude Code installed
- [ ] GitHub CLI installed (for EDS skills)
- [ ] For optional Lab 4 only, a disposable local SDK with sample data, the ACM MCP module, a dedicated test account and curl

### Recommended Order

1. **Lab 1** - Foundation: Learn to set up MCP server for AEM connectivity
2. **Lab 2** - Automation: Use AI agents for content operations
3. **Lab 3** - Development: Enhance coding with Claude Code skills

## Quick Start

```bash
# Clone this repository
git clone https://github.com/narendragandhi/awesome-aem-ai.git
cd awesome-aem-ai/tutorials

# Follow the lab that matches your needs
cat lab-1-aem-mcp-server.md
```

## Additional Resources

- [Experience League AI recipes](../README.md#experience-league-ai-recipes) - Community workflows for AEM, Forms and Edge Delivery Services
- [awesome-aem-ai README](../README.md) - Main resource list
- [Adobe Experience League](https://experienceleague.adobe.com/) - Official documentation
- [AEM Cloud Service Docs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service) - Technical documentation

## Contributing

Have a tutorial to share? See [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines.
