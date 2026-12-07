# Hands-on Lab 1: Connect an MCP Client to AEM

Choose the path that matches your environment. Both exercises verify the connection by reading content.

| Path | AEM environment | Client | Authentication |
| --- | --- | --- | --- |
| A. Adobe-hosted AEM MCP | AEM as a Cloud Service | Claude web | Adobe ID via OAuth |
| B. Community AEM MCP | Local AEM SDK author | Claude Code and Node.js 22+ | Local AEM credentials |

## Path A: Adobe-hosted AEM MCP

**Verification, December 7, 2026.** Setup checked against Adobe's Claude connector instructions. Authenticated tenant run pending.

You need an Adobe ID with read access to an AEM Cloud Service author environment and permission to add a custom connector in Claude.

1. In Claude web, open **Settings > Connectors > Add custom connector**.
2. Name the connector **AEM Cloud** and enter the unified endpoint `https://mcp.adobeaemcloud.com/adobe/mcp/aem`.
3. Select **Connect** and sign in with your Adobe ID. Review the connector's tool permissions and enable it in a new conversation.
4. Ask Claude to list the AEM capabilities it can access. Then try the following prompt with a page you can open yourself.

> Read the page at <AEM author page URL>. Return its title and path. Make no changes.

Compare the title and path to the page in AEM. If the page is missing, confirm that you signed in to the correct Adobe organization and have access to the author environment and page. Available tools depend on your organization's configuration and your AEM permissions.

## Path B: Community MCP for a local AEM SDK

**Verification, December 7, 2026.** Version 1.7.3 initialized over stdio, listed `getPageProperties`, and returned the same title as the local AEM author for `/content/wknd/us/en`. This check used a direct MCP client.

Start a local AEM SDK author instance at `http://localhost:4502` and sign in to verify that your example page exists. The commands use the default credentials of a disposable local SDK. The client stores these arguments in its configuration.

Use `aem-mcp-server` from the `easingthemes/aem-mcp-server` project. Version 1.7.3 exposes the `aem-mcp` binary. The package defaults to HTTP, so specify stdio for the child process that Claude Code starts.

```bash
npx --yes --package=aem-mcp-server@1.7.3 aem-mcp --help

claude mcp add --transport stdio --scope local aem-sdk -- \
  npx --yes --package=aem-mcp-server@1.7.3 aem-mcp \
  --transport stdio -H http://localhost:4502 -u admin -p admin
```

1. Start Claude Code from the same project and open `/mcp`. Select `aem-sdk` to check its connection and look for `getPageProperties`.
2. Try the following prompt with a page path that exists on your SDK.

> Use the aem-sdk getPageProperties tool for /content/my-site/en/home. Return the page title and path. Make no changes.

Compare the response to the local author. If the server fails to start, rerun the help command and check that Claude Code can find `npx`. If the server connects but the read fails, check the local author URL, credentials, and page path.

## Resources

- [Adobe AEM MCP documentation](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/using-mcp-with-aem-as-a-cloud-service)
- [Adobe's Claude connector setup](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/chat-applications/setup-claude)
- [Community server source and CLI reference](https://github.com/easingthemes/aem-mcp-server)
- [Claude Code MCP setup](https://code.claude.com/docs/en/mcp)
- [Lab 2: Experience Production in Coworker](lab-2-experience-production-agent.md)
