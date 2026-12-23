# Supergood

Supergood turns actions behind a login into documented REST APIs and MCP tools. It automatically maintains them as the underlying SaaS application, web portal or Windows desktop app changes.

| Start here | Endpoint |
| --- | --- |
| **[MCP server](#connect-to-supergood-with-mcp)** · Check coverage without an account or sign in to use integrations | `https://mcp.supergood.ai/mcp` |
| **[Signup API](#request-access-with-the-signup-api)** · Request platform access for a person | `POST https://supergood.ai/api/v1/signup` |
| **[API Report Card](api-reference/api-report-card.md)** · Check a vendor's API and MCP support without a key | `GET https://supergood.ai/api/v1/platforms/search?q=ClickUp`<br>`GET https://supergood.ai/api/v1/platforms/{id}` |

[Dashboard](https://dashboard.supergood.ai) · [Signup form](https://supergood.ai/get-api) · [Agent signup guide](auth.md) · [API reference](api-reference/README.md) · [All docs](SUMMARY.md)

## Agent skills

[Agent skills](https://supergood.ai/skills) help you assess a task before connecting. Use `portal-to-api` to identify missing reads or writes and `supergood-mcp` for connection help. The [plugin](https://github.com/supergoodsystems/supergood-plugins) bundles the skills and the MCP configuration. Installing a skill grants no workspace access.

[Browse agent skills](https://supergood.ai/skills) · [Discovery index](https://supergood.ai/.well-known/agent-skills/index.json) · [Plugin and installation](https://github.com/supergoodsystems/supergood-plugins)

Run the installer from your project. In an agent session, this command can install all 15 skills without prompting. It doesn’t configure MCP.

```sh
npx skills add supergood.ai
```

To install only `portal-to-api`, run `npx skills add supergood.ai --skill portal-to-api`.

## Connect to Supergood with MCP

Add `https://mcp.supergood.ai/mcp` as a Streamable HTTP server. Leave the credentials blank. No Supergood account, key or approval is needed for public tools.

> Does ClickUp have an API or an MCP server?

Your agent can call [`check_api_coverage`](api-reference/mcp-server.md#public-api-report-card) with `{"platform":"ClickUp"}`. This reads the public [API Report Card](api-reference/api-report-card.md) and never submits an application.

If you want a workspace, [`request_supergood_access`](api-reference/mcp-server.md#request-access-through-mcp) works on the same connection. Review every field and give your agent explicit permission before it sends the application and verification email. Confirm your email yourself for human review.

**Claude Code**

```bash
claude mcp add --transport http supergood https://mcp.supergood.ai/mcp
```

**Codex**

Add this entry to `~/.codex/config.toml` and start a new session.

```toml
[mcp_servers.supergood]
url = "https://mcp.supergood.ai/mcp"
```

**Workspace access**

For your organization’s integrations, sign in with `/mcp` in Claude Code or `codex mcp login supergood` in Codex. After approval, try this question.

> Which integrations can my organization use? Show me the inputs for one that reads orders. Don’t run it yet.

See [client setup](api-reference/mcp-server.md#connect-a-client) for Cursor, VS Code, Claude and ChatGPT, or follow the [MCP quickstart](guides/README.md#mcp-quickstart) to build your first integration.

## Request access with the Signup API

You can [apply yourself](https://supergood.ai/get-api) or give your agent [auth.md](https://supergood.ai/auth.md). No Supergood account or API key is required to apply.

An agent needs the account owner's **work email**, the **application or portal**, and **what they want to read or write**. Show the person the exact request and get explicit permission before submitting. Never include passwords, MFA codes or customer records.

```http
POST /api/v1/signup HTTP/1.1
Host: supergood.ai
Content-Type: application/json
Idempotency-Key: <new UUID for this request>
```

```json
{
  "work_email": "owner@company.example",
  "use_case": "Read approved sales orders from Oracle JD Edwards and write shipment tracking numbers back to those orders.",
  "caller": {
    "kind": "agent",
    "client": "claude-code",
    "model": "unknown"
  },
  "on_behalf_confirmed": true,
  "source": "github-docs"
}
```

Use the actual client and model, or `"unknown"` if the model is unavailable. Reuse the UUID only for an identical retry. The [API Report Card](https://supergood.ai/api-report-card) is optional. An unlisted application may still be supported.

**HTTP 202 means the request was received.** Save the `application_id` and stop. The person confirms their work email so Supergood can review the request. After approval, they can sign in to the [dashboard](https://dashboard.supergood.ai) and use workspace tools over MCP.

[Signup instructions and retries](auth.md) · [Human and agent examples](https://supergood.ai/api-report-card/api#request-an-api) · [OpenAPI for signup](https://supergood.ai/api/v1/openapi.json)

## Build and run integrations

Use Supergood when the official API is missing or lacks a read or write you need. Each generated endpoint performs one operation. Developers can call it directly, operators can use it in an existing automation, and agents can use it as a tool.

| I want to… | Read |
| --- | --- |
| Build my first integration | [MCP quickstart](guides/README.md#mcp-quickstart) · [Dashboard quickstart](guides/README.md#ui-quickstart) |
| Set up a service account and MFA | [Platform authentication](guides/platform-authentication.md) · [Service accounts API](api-reference/service-accounts.md) |
| Record and deploy a specific action | [Generating integrations](guides/generating-integrations.md) · [Windows desktop apps](guides/desktop-apps.md) |
| Call an API from my code | [Credentials](api-reference/credentials.md) · [Run integrations](api-reference/run-integrations.md) · [Endpoint index](api-reference/README.md) |
| Track results and failures | [Runs](api-reference/runs.md) · [Callbacks](api-reference/callbacks.md) · [Webhooks](api-reference/webhooks.md) |
| Keep integrations working | [Maintenance](guides/maintaining-integrations.md) · [Issues](api-reference/issues.md) · [Rollback](api-reference/rolling-back-integrations.md) |
| Give an agent a hosted browser | [Antibrowser guide](guides/antibrowser.md) · [Browser API](api-reference/antibrowser-api.md) · [Browser MCP](api-reference/antibrowser-mcp.md) |

For agents, [llms.txt](llms.txt) lists the MCP servers and links to each guide. The [hosted docs](https://dashboard.supergood.ai/guides) are also available as [one Markdown file](https://dashboard.supergood.ai/llms-full.txt).

For the original API monitoring clients, see [legacy monitoring docs](SUMMARY.md#legacy-api-monitoring).
