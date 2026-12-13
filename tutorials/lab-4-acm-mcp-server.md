# Lab 4 — Inspect a local ACM MCP server

**Experimental · Local SDK only · 10–15 minutes**

Learn what an MCP server advertises before connecting an assistant. This exercise reads metadata from the [ACM community fork](https://github.com/narendragandhi/acm/tree/2bfca7847827bad70e5b192171bccc41028975ce/mcp.server). It makes one HTTP GET request and calls no tools.

**Verification, December 13, 2026.** The endpoint and expected fields were checked against the fork’s [endpoint resource](https://github.com/narendragandhi/acm/blob/2bfca7847827bad70e5b192171bccc41028975ce/ui.apps/src/main/content/jcr_root/apps/acm/mcp/endpoint/.content.xml) and [HTTP servlet](https://github.com/narendragandhi/acm/blob/2bfca7847827bad70e5b192171bccc41028975ce/mcp.server/src/main/java/dev/vml/es/acm/mcp/transport/McpHttpServlet.java). Live client compatibility, permission enforcement and Groovy execution remain unverified.

## Before you start

The module can expose code execution and content changes. Use only a disposable AEM SDK author bound to loopback with sample content, ACM and the fork’s MCP module already installed. Keep the instance isolated from shared services. Skip this exercise on shared, cloud or production environments.

You need curl and a dedicated local test account. If you do not have this setup, try the [local SDK page read in Lab 1](lab-1-aem-mcp-server.md#path-b-community-mcp-for-a-local-aem-sdk).

## Read the server description

Replace `local-test-user` with your test account name. Enter its password at the prompt. Keep credentials out of shell history and assistant configuration files.

```bash
curl --noproxy '*' --fail --silent --show-error --max-time 10 \
  --user local-test-user \
  http://localhost:4502/apps/acm/mcp/endpoint.json
```

## Interpret the result

| Response                              | What to check                                                                                                                        |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| JSON with `status` set to `active`    | Look for `protocol` set to `MCP` and `transport` set to `HTTP JSON-RPC`. Compare `totalTools` with the number of entries in `tools`. |
| JSON with `status` set to `disabled`  | The servlet reports the server as unavailable. Stop here.                                                                            |
| Login page, HTTP error or no response | Confirm the local instance, module installation and test account with the SDK owner. Keep the existing permissions in place.         |

Record the server version and tool count. Pick one advertised tool and explain from its description whether it could change content. Leave all tools uncalled.

An active response confirms that the endpoint returned metadata. It cannot establish which operations your account may perform or whether an assistant can complete an MCP session. Stop the disposable instance when finished.
