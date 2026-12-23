# MCP server

> Check API coverage and request access without an account. Sign in to work with your organization’s integrations.

Source: https://dashboard.supergood.ai/api-reference/mcp-server

| What you want to do | Tool | What you need |
| --- | --- | --- |
| [Check a vendor’s API](#public-api-report-card) | `check_api_coverage` | A public product name |
| [Apply for Supergood access](#request-access-through-mcp) | `request_supergood_access` | Explicit permission to send the application and verification email |
| [Work with your organization](#optional-workspace-access) | `list_projects`, `list_integrations`, `search_docs` and other workspace tools | Sign-in or an authorized key |

[Agent skills](https://supergood.ai/skills) help you assess a task before connecting. In an agent session, `npx skills add supergood.ai` can install the entire catalog without prompting. Add `--skill portal-to-api` to install only that skill. Installing a skill grants no workspace access. Use `portal-to-api` to identify missing reads or writes and `supergood-mcp` for connection help. The [plugin](https://github.com/supergoodsystems/supergood-plugins) bundles the skills and the MCP configuration.

## Public API Report Card

Add `https://mcp.supergood.ai/mcp` as a Streamable HTTP server with no `Authorization` header. If it’s already installed, use the existing connection. No Supergood account, key or approval is required. Your client may still ask you to confirm a server or tool.

Try asking “Does ClickUp have an API or an MCP server?” The same `check_api_coverage` tool works before and after sign-in.

For **Claude Code**, run this command in your project directory.

```bash
claude mcp add --transport http supergood https://mcp.supergood.ai/mcp
```

For **Codex**, add this entry to `~/.codex/config.toml` and start a new session. The `codex mcp add` command can start OAuth automatically. With this entry, the Report Card works even when Codex shows **Not logged in**.

```toml
[mcp_servers.supergood]
url = "https://mcp.supergood.ai/mcp"
```

For other clients, see [Connect a client](#connect-a-client). Leave optional credentials blank for public lookups.

Call `check_api_coverage` with `{"platform":"ClickUp"}` and [read the result](#report-card-results). This lookup searches Supergood's public directory without contacting the vendor or accessing your account. Leave out credentials, URLs, private domains, account data and task details.

If the user names a public product and asks about its API or MCP support, you may send just that name without asking again. Respect any limits on sharing. If you inferred the product, ask before sharing its name.

## Request access through MCP

Apply on the same `/mcp` connection without a Supergood account or a Report Card lookup. If you already have access, [sign in](#connect-a-client) instead. A missing API operation or a sign-in error is never permission to apply.

Try asking your agent, “I want to request Supergood access to download monthly invoices from Acme Energy. Show me the application before sending it.”

1. Collect the applicant’s `work_email` and a `use_case` naming the portal and the reads or writes they need (10 to 2,000 characters). Leave out credentials, verification codes, customer records and chat history.
2. Show all fields. Include the required agent `client` and optional `model`. Use `unknown` when unavailable. Include `platform` only for a known Report Card slug. Supergood records the caller as an agent and the source as `mcp`.
3. Explain that Supergood will send a verification email and review the application. Wait for explicit permission. Then call `request_supergood_access` once with `on_behalf_confirmed: true` and a fresh random UUID v4 as `idempotency_key`. Read-only connections cannot submit applications.
4. Use a single channel for the application. Never repeat an MCP submission through the signup API. On `received`, save the `application_id` and stop. The applicant opens the email themselves. Never ask for the link or code. The receipt grants no credentials or workspace access.

Signup has a separate limit of five attempts per incoming IP every 15 minutes by default. Clients sharing an IP can also reach the [signup API limits](https://supergood.ai/api-report-card/api#request-an-api). For `rate_limited`, wait `retry_after` seconds. For HTTP 429, follow `Retry-After`. On `unconfirmed`, check for the email first. For an identical retry, reuse every field and the key. On `conflict` or `invalid_request`, check the original request and get approval for any changes before using a fresh key.

For clients without MCP, the [signup guide](../auth.md) covers the web form and the public API.

## Report Card results

For `check_api_coverage`, the [API Report Card](api-report-card.md) describes the vendor’s official API, MCP support and documented operations.

Read `status` in `structuredContent`. Every lookup result includes `guidance` and a link to the REST guide in `api_reference`.

| Status | What to do |
| --- | --- |
| `found` | Open `api_url` for JSON or `source` for the readable card. Check `operations.can` and `operations.cannot`. If `operations` is null or the action is absent, coverage is unknown. A null `vendor_mcp` means MCP support is unknown. This includes a vendor MCP rating of `NONE` with no MCP verification date. |
| `clarify` | Ask the user to choose from `candidates`, even if there is only one. Keep `platform` unchanged and pass the confirmed entry’s `id` as `candidate_id`. |
| `unknown` | No assessment matched. Check the vendor's documentation before drawing conclusions. |
| `rate_limited` | Wait `retry_after` seconds. If the connection itself returns HTTP 429, follow its `Retry-After` header. |
| `inconclusive` | The lookup failed or returned no usable records. API availability remains unknown. |

The last two statuses set `isError`. Cards may be cached for up to five minutes. A vendor's API grade does not establish Supergood integration availability.

For example, if a search for `Monday.com` returns Monday Sales CRM and the user confirms that product, retry with `{"platform":"Monday.com","candidate_id":"monday-sales-crm"}`. The ID must match a result for the original search.

See [guest quotas](#limits-and-connection-checks) if your client asks you to sign in during discovery.

### Optional workspace access

Call `list_projects` only if you need workspace data. It starts sign-in and returns no projects until you authorize the connection. A client typically receives a 401 Bearer challenge. ChatGPT can receive the same challenge in a tool error with `mcp/www_authenticate`.

The standard `/mcp` connection can read projects and run integrations. Review the permissions before approving. After approval, refresh the tool list. For the whole organization, call `list_projects` again. If you chose a [service account](#service-account-tools) under **Run as**, call `list_integrations` for that account.

The Report Card stays available on `/mcp` with organization credentials, a service account or a browser API key. A read-only connection keeps the lookup and excludes `request_supergood_access`. The dedicated `/mcp/sa` and `/mcp/browser` endpoints keep their own tool lists.

If you need read-only workspace authorization, skip the `list_projects` sign-in prompt. Use a separate OAuth client registration that requests only `mcp:org:read` on `/mcp`. Reapproving the same client with less access can [limit its existing connections](#approve-a-client-again).

## Connect a client

Use the same URL for public tools and workspace access. Your client can show **Connected** while you’re signed out.

For workspace tools, choose OAuth. If there’s no sign-in prompt, use your client’s **Authenticate** action or ask your agent to call `list_projects`. After approval, refresh the tools. Use `list_integrations` if you chose a service account under **Run as**.

For Cursor, open the linked setup page and select Cursor for your server. The VS Code links open the installer directly.

| Server | URL | Who can connect | Add it |
| --- | --- | --- | --- |
| Supergood MCP (start here) | `https://mcp.supergood.ai/mcp` | Anyone for public tools. Sign in for workspace access. | [Cursor](https://dashboard.supergood.ai/api-reference/mcp-server#connect-a-client) · [VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522supergood%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.supergood.ai%252Fmcp%2522%257D) |
| Supergood service account MCP | `https://mcp.supergood.ai/mcp/sa` | Any member of the organization. You choose the service account when you sign in. | [Cursor](https://dashboard.supergood.ai/api-reference/mcp-server#connect-a-client) · [VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522supergood-sa%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.supergood.ai%252Fmcp%252Fsa%2522%257D) |
| Supergood admin MCP | `https://mcp.supergood.ai/mcp/admin` | Organization admins only. | [Cursor](https://dashboard.supergood.ai/api-reference/mcp-server#connect-a-client) · [VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522supergood-admin%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.supergood.ai%252Fmcp%252Fadmin%2522%257D) |
| Supergood Antibrowser MCP | `https://mcp.supergood.ai/mcp/browser` | Any member of the organization. | [Cursor](https://dashboard.supergood.ai/api-reference/mcp-server#connect-a-client) · [VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522supergood-browser%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.supergood.ai%252Fmcp%252Fbrowser%2522%257D) |
| Supergood builder MCP | `https://mcp.supergood.ai/mcp/build` | Any member of the organization. Deploying without review also needs the build:deploy scope. | [Cursor](https://dashboard.supergood.ai/api-reference/mcp-server#connect-a-client) · [VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522supergood-build%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.supergood.ai%252Fmcp%252Fbuild%2522%257D) |

In Claude Code, run just the command for the server you need. For workspace access, open `/mcp` and choose the server to sign in.

```bash
claude mcp add --transport http supergood https://mcp.supergood.ai/mcp
claude mcp add --transport http supergood-sa https://mcp.supergood.ai/mcp/sa
claude mcp add --transport http supergood-admin https://mcp.supergood.ai/mcp/admin
claude mcp add --transport http supergood-browser https://mcp.supergood.ai/mcp/browser
claude mcp add --transport http supergood-build https://mcp.supergood.ai/mcp/build
```

For signed-in access in Codex, run only the matching command. For public tools alone, use the [configuration above](#public-api-report-card) to avoid starting OAuth.

```bash
codex mcp add supergood --url https://mcp.supergood.ai/mcp
codex mcp add supergood-sa --url https://mcp.supergood.ai/mcp/sa
codex mcp add supergood-admin --url https://mcp.supergood.ai/mcp/admin
codex mcp add supergood-browser --url https://mcp.supergood.ai/mcp/browser
codex mcp add supergood-build --url https://mcp.supergood.ai/mcp/build
```

Use `https://mcp.supergood.ai/mcp/sa` instead for an agent that should act as one service account only: every run uses that account, and the agent sees only that account's runs. [MCP Server](mcp-server.md) describes each server, and [Antibrowser MCP Server](antibrowser-mcp.md) the Antibrowser one.

Every Supergood MCP server supports OAuth, and `/mcp/admin` and `/mcp/build` take nothing else. Clients that implement MCP authorization, such as Claude, ChatGPT, Claude Code, Codex and Cursor, need only the server URL. Leave out the `Authorization` header. A static header stops the client from starting the OAuth flow.

**Claude**

Claude and Claude Desktop do not load remote servers from `claude_desktop_config.json`. Add Supergood as a remote connector instead:

**Step 1: Add a custom connector**

Open [**Customize > Connectors**](https://claude.ai/customize/connectors), select **Add**, then **Add custom connector**. On Team and Enterprise plans, an Owner adds it in [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors), and members then connect it from their own list.

**Step 2: Enter the server URL**

Use `https://mcp.supergood.ai/mcp` or `https://mcp.supergood.ai/mcp/sa`.

**Step 3: Connect and enable tools**

Enable the Supergood tools you want Claude to use. Complete sign-in for workspace access.

On `/mcp/sa` you can instead skip the approval page with a pre-issued service-account key. Open the connector's advanced OAuth settings and enter the Client ID and Client Secret from the Supergood MCP key dialog.

See Anthropic's [remote connector setup](https://support.anthropic.com/en/articles/11175166-about-custom-integrations-using-remote-mcp) for the current Claude interface.

**ChatGPT**

**ChatGPT desktop** shares its MCP settings with Codex on the same machine. Open **Settings > MCP servers** and check for Supergood first. If needed, choose **Add server**, name it `supergood`, select **Streamable HTTP**, enter `https://mcp.supergood.ai/mcp`, save and select **Restart**. Check the connection with `/mcp` in a local chat. Use **Authenticate** for workspace access.

**ChatGPT on the web** can use a custom MCP server. For a workspace connection, follow these steps.

**Step 1: Add the server**

Open [**Plugins**](https://chatgpt.com/plugins) in ChatGPT, select the plus button, then **Add custom MCP server**. Name it **Supergood** and enter `https://mcp.supergood.ai/mcp` as the URL.

**Step 2: Choose OAuth and create it**

Choose OAuth for authentication, review the warning, select **I understand and want to continue**, then **Create as a plugin**.

**Step 3: Install and connect**

Install the plugin and connect it. Approve the Supergood sign-in when prompted for workspace access.

In a new chat, type `@` and select Supergood. If **Add custom MCP server** is missing, your plan or your workspace's settings don't allow custom MCP servers; ask your workspace admin.

**Claude Code**

Add the server without a header:

```bash
claude mcp add --transport http supergood https://mcp.supergood.ai/mcp
```

Try `check_api_coverage` while signed out. For workspace tools, run `/mcp`, select `supergood` and authenticate in the browser.

**Codex**

Add the following entry to `~/.codex/config.toml` and start a new session. For workspace access, run `codex mcp login supergood`. The longer timeout gives integration runs time to return a run ID.

```toml
[mcp_servers.supergood]
url = "https://mcp.supergood.ai/mcp"
tool_timeout_sec = 310
```

Check the connection with `/mcp` in Codex or the **MCP servers** panel in the IDE extension. See the [Codex MCP documentation](https://learn.chatgpt.com/docs/extend/mcp).

**Cursor**

The links in the table write this configuration for you. To write it yourself, give the server its URL only. Cursor reads `.cursor/mcp.json`, or `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "supergood": {
      "url": "https://mcp.supergood.ai/mcp"
    }
  }
}
```

VS Code reads `.vscode/mcp.json`:

```json
{
  "servers": {
    "supergood": {
      "type": "http",
      "url": "https://mcp.supergood.ai/mcp"
    }
  }
}
```

For workspace access, sign in when prompted or open the MCP server list and authenticate.

### Approve the connection

Only workspace access needs this approval. You can skip these steps for the two [public tools](#public-api-report-card).

**Step 1: Start the sign-in**

Choose the client's connect or authenticate action. The client opens a Supergood page in your browser.

**Step 2: Sign in to the dashboard**

Sign in with your Supergood account if you are not signed in already. You return to the approval page afterward.

**Step 3: Review and approve**

Check the client name and where you will be sent back. Choose the organization. For the service-account URL, also choose the service account the connection will use. For `/mcp`, **Run as** is optional. **The whole organization (all tools)** grants what `/mcp` always has. Choose a service account instead and the connection runs integrations and sign-ins as that account only, sees only its Integration Project and the runs it started, and has no project or issue tools; the docs tools stay. To change the choice later, disconnect the client and connect again. For the builder URL, **Deploy drafts to Live without a person approving them** is optional and starts unticked. Tick it and the connection can deploy any open draft of a platform, including one a person made. Leave it and the connection asks a person to review each draft. To take it away later, connect the client again and leave it unticked, as [Approve a client again](#approve-a-client-again) explains, or disconnect the client. A client that asks for deploying by name shows no box: the page lists deploying among what you are approving, so to take it away, disconnect the client. If the client is already connected for the organization you chose, the page says so above **Allow access** and marks each choice under **Also allow** that the connection has now: leave one of those unticked and the connection loses it on every computer that uses it. Then select **Allow access**.

**Step 4: Use the tools**

The browser returns to the client, and the client lists the Supergood tools.

Any signed-in member of an organization can approve a connection for that organization, except to the admin URL, which only an organization admin can approve. The approval page lists every service account in the organization, with its Integration Project.

> **Warning: Check the client before you approve**
>
> A client that registered itself shows the warning "This client registered itself, so its name is unverified." Approve it only if you started the connection yourself just now. Select **Deny** otherwise.

### How long a connection lasts

The client refreshes its token on its own. Each refresh replaces both the access token and the refresh token, and a refresh token works once.

A connection ends 90 days after you approve it, or sooner if the client goes 30 days without refreshing its token. Connect again from the client to start a new one.

A connection also stops working when you disconnect it. A service-account connection, or a `/mcp` connection that acts as one service account, stops when its service account is deleted.

### Approve a client again

A connection is your approval of one client for one organization on one server URL. Approving the same client again for the same organization and URL does not add a second connection. The new approval replaces what the connection holds, and [**Settings > Connected Apps**](https://dashboard.supergood.ai/settings?tab=connectedApps) keeps listing it once.

The new approval counts once the client has finished connecting. An approval the client never finishes, because the browser tab was closed for example, changes nothing. From then on, no token of that connection does more than that approval allows. That covers the tokens issued before it and the tokens a client gets by refreshing them, so every copy of the client that you signed in, on another computer for example, is held to it too. If it grants less than an earlier approval did, such as read only where the connection had read and run, or the builder's deploy choice left unticked, the earlier tokens lose the difference on their next request. No copy is signed out.

The connection keeps the approval you gave last, in whatever order the client finishes connecting. If you approve the client twice and the second approval finishes connecting first, the first changes nothing when it finishes. The copy of the client that it connects still gets its token, and is held to the second approval like every other copy.

A token never does more than it was issued with. Approving with more gives the wider access to the client that just connected, with its new token. A token that was issued with less stays at that until its copy of the client connects again. A token that an approval for less had held back gets back what it was issued with, because the connection allows that much again. To end a copy's access for good, disconnect the connection, which ends every copy's.

Two choices start a separate connection instead, and leave the earlier one as it was until you disconnect it: a different service account, or a different **Run as** choice. So does a client that registers itself again each time it connects, because each registration is a new client.

### See and disconnect your connections

Open [**Settings > Connected Apps**](https://dashboard.supergood.ai/settings?tab=connectedApps) in the dashboard. It lists the connections you approved that have not been disconnected, with the client name, the MCP server, the organization, when you connected, and when the client last refreshed its token. You see only your own connections.

Select **Disconnect** to end one. Every token from that approval stops working on its next request, and the client has to ask for approval again. That holds for an approval you gave before disconnecting that the client had not used yet: it ends too, and only an approval you give afterwards connects the client again.

## Connect with a key

Clients that only support fixed headers can use a Basic key from the dashboard for workspace access. For public calls, omit the header entirely. An invalid or expired credential is rejected.

### Get a key

For the organization server, `https://mcp.supergood.ai/mcp`, use your organization's Basic Auth Token from [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys). For the service-account server, `https://mcp.supergood.ai/mcp/sa`, create a service-account MCP key:

**Step 1: Open the service accounts**

Open [**Project Workspace**](https://dashboard.supergood.ai/project-workspace), select **Service accounts**, and choose the platform.

**Step 2: Choose the account**

Select **Keys** beside the service account the agent should use, then select **Generate API Key**.

**Step 3: Copy the credentials**

The dialog shows the MCP URL, Client ID, Client Secret, a copyable Basic authorization value, and a JSON MCP configuration.

> **Warning: Copy the secret before closing**
>
> The Client Secret is shown once and cannot be retrieved later. Copy it before closing the dialog. You can revoke the key from the same screen.

Service-account MCP keys expire after 90 days without credential use. Every successful use of the key, as a Basic header or as the Client ID and Client Secret in a connector's OAuth settings, restarts that window. See [API keys and credentials](credentials.md#service-account-mcp-keys) for rotation.

### Add the key to your client

The copied authorization value starts with `Basic`. Use it as the value of the `Authorization` header:

```text
Authorization: Basic YOUR_ENCODED_SERVICE_ACCOUNT_KEY
```

Use the complete value, including the word `Basic`. Do not send a service-account key or the Basic Auth Token as a `Bearer` token: the server reads every `Bearer` value other than a browser API key as an OAuth access token and answers `401` when it is not one.

The organization endpoint takes the organization's Basic Auth Token from [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys) the same way. Use `https://mcp.supergood.ai/mcp` as the URL and `Basic` followed by that token as the header value. The organization token works only on `/mcp`.

On `https://mcp.supergood.ai/mcp`, credentials determine which workspace tools are available alongside the public tools.

| Credential on `/mcp` | Tools |
| --- | --- |
| No credential | `check_api_coverage` and, on writable connections, `request_supergood_access`. `list_projects` can prompt for sign-in. |
| Organization Basic Auth Token, or OAuth | The organization tools. They take the service account as an argument. |
| Service-account MCP key, as `Basic` | The service-account tools, the same as on `/mcp/sa`, bound to the key's account. It counts against the same request limit as on `/mcp/sa`. |
| Browser API key (`sgbk_`), as `Bearer` | The Antibrowser tools, the same as on `/mcp/browser`. |

The tabs below use the organization endpoint and its Basic Auth Token. For service-account mode, change the URL to `https://mcp.supergood.ai/mcp/sa` and use the service-account MCP key.

**Claude Code**

Add the remote HTTP server from the command line:

```bash
claude mcp add --transport http supergood   https://mcp.supergood.ai/mcp   --header "Authorization: Basic YOUR_BASIC_AUTH_TOKEN"
```

For project configuration, Claude Code reads `.mcp.json` from the project root:

```json
{
  "mcpServers": {
    "supergood": {
      "type": "http",
      "url": "https://mcp.supergood.ai/mcp",
      "headers": {
        "Authorization": "Basic YOUR_BASIC_AUTH_TOKEN"
      }
    }
  }
}
```

See the [Claude Code MCP documentation](https://docs.anthropic.com/en/docs/claude-code/mcp) for configuration scopes and the `/mcp` connection screen.

**Cursor**

Cursor uses this configuration:

```json
{
  "mcpServers": {
    "supergood": {
      "url": "https://mcp.supergood.ai/mcp",
      "headers": {
        "Authorization": "Basic YOUR_BASIC_AUTH_TOKEN"
      }
    }
  }
}
```

Save it in:

- `.cursor/mcp.json` for one project.
- `~/.cursor/mcp.json` for all projects.

Cursor supports remote Streamable HTTP servers and static headers. See [Cursor's MCP documentation](https://docs.cursor.com/context/model-context-protocol).

**Codex**

Codex uses `~/.codex/config.toml` for user-level MCP configuration or `.codex/config.toml` for a trusted project:

```toml
[mcp_servers.supergood]
url = "https://mcp.supergood.ai/mcp"
http_headers = { Authorization = "Basic YOUR_BASIC_AUTH_TOKEN" }
tool_timeout_sec = 310
```

The tool timeout is set well above two minutes, the longest a call to the server stays open, so Codex never stops waiting before Supergood answers. Restart the Codex client after editing the file, then open its MCP server list to verify the connection. See the [Codex MCP documentation](https://learn.chatgpt.com/docs/extend/mcp).

## Organization tools

These tools require workspace access. On `/mcp`, the public tools remain available after sign-in.

| Tool | Purpose |
| --- | --- |
| `list_projects` | List platforms with their integrations and default service account |
| `list_integrations` | List integrations, optionally within one platform |
| `list_service_accounts` | List service accounts and the `serviceAccount` value to pass for each, optionally within one platform. No credentials are returned |
| `set_default_service_account` | Set or clear a platform's default service account; needs `run` access |
| `get_api_spec` | Return the request schema, response schema, examples, caller guidance, and the integration's REST endpoints (`restApi`) |
| `list_api_specs` | List every API specification in the organization |
| `get_api_docs` | Return one integration's API Docs as Markdown (guide, endpoints, schemas, errors), or every integration's as one SKILL.md, the same as the dashboard's Export as skill |
| `request_integration` | Ask Supergood to build an integration, or new actions on a platform you already have; needs `manage` access |
| `get_integration_request` | Read an integration request's status and history, and its integrations once they are live; without an id, list your organization's requests |
| `get_auth_status` | Report a service account's cached session and recorded sign-in status, without checking with the platform |
| `run_auth` | Run an auth integration for a service account; `force` requests a fresh login, and `check` only asks the platform whether the cached session still works, without signing in |
| `start_async_auth` | Start a service account's sign-in in the background and return its run id at once |
| `get_mfa_challenge` | Show whether a background sign-in is waiting for a one-time code, or for something else, and what to do next |
| `answer_mfa_challenge` | Send the one-time code a background sign-in is waiting for |
| `answer_run_input` | Answer what a background sign-in asks for beyond a one-time code: typed fields, such as a password or member ID, or a choice |
| `wait_for_run` | Follow a run until it finishes or asks for something, and return what it asks for. It answers within two minutes of the call, with the run's state as it then is, however long `waitSeconds` asks for |
| `run_integration` | Run an integration synchronously; pass `serviceAccount` to run as that account. A run still going after about two minutes comes back with its `run_id` and status `IN_PROGRESS`: follow it with `wait_for_run` |
| `start_async_run` | Start a run in the background and return its run id at once; an optional `callbackUrl` receives the result, or follow the run with `wait_for_run` or `get_run_status` |
| `start_bulk_run` | Start up to 1,000 runs of one integration from a list of requests; they run one after another, and each result is sent to its callback URL |
| `cancel_run` | Cancel a pending run; a run that already finished is reported with its final status |
| `get_run_status` | Read one run |
| `search_runs` | Find runs across every integration, newest first, by integration, platform, status, failure class, type, duration, service account, bulk run, time and the text of their arguments, error and results |
| `get_run_explanation` | Read why a failed run failed and what to do about it, as Supergood's triage wrote it |
| `list_integration_runs` | List recent runs for one integration |
| `get_run_network_events` | List the HTTP calls a run made |
| `get_run_evidence` | Read what a run left behind: its HTTP calls with credentials redacted, its browser action log, and links to its recording and final screenshot that expire after 10 minutes |
| `get_integration_health` | Report whether an integration is healthy, degraded, broken or being fixed, judged from its recent production runs |
| `list_integration_anomalies` | List an integration's classified failures, newest first: failed production runs, the call or browser action that failed in one, and requests that failed validation |
| `get_version_history` | Read an integration's changelog |
| `count_open_issues` | Count each platform's open [issues](issues.md) |
| `list_issues` | List a platform's issues: what a change to the integration fixes, what your account or your calls must change, and what the platform or Supergood must end |
| `get_issue` | Read one issue with its analysis, by its ID or its number (`ISS-73`) |
| `list_issue_runs` | List an issue's failed runs |
| `resolve_issue`, `reopen_issue`, `ignore_issue` | Change an issue's status; needs `manage` access |
| `list_mcp_servers` | List Supergood's MCP servers and your organization's MCP bundles: whether your organization and this connection can use each server, and how to add each one |
| `search_docs` | Search these docs: the best-matching sections, each with a score from 0 to 1 and, for the top three, the part of the section that matches. `category` limits it to one part of the docs; `language` returns code samples in that language instead. Query words that no page uses come back in `unmatchedTerms` |
| `get_docs_page` | Read a docs page, or one section of it, as markdown. Takes a slug or a URL from `search_docs` (its `#anchor` picks the section); `max_chars` returns a long page's outline and its start instead |

Organization mode does not bind a service account. Pass `serviceAccount` (the account's `serviceAccount` value, its id, from `list_service_accounts`) to `run_integration`, `run_auth`, `start_async_auth`, and `get_auth_status`. `start_async_run` takes it inside `args`, and `start_bulk_run` inside each request; a run that names no service account runs without one. An platform's default service account, `defaultServiceAccount` in `list_projects`, is the one your organization tests it with in Project Workspace; a run uses it only if you pass its id. The account must belong to the integration's platform. When `run_integration` gets a `serviceAccount`, the run checks the account's cached authentication first, as in service-account mode.

A sign-in that needs the user goes through `start_async_auth`: `get_mfa_challenge` shows what it waits for, `answer_mfa_challenge` sends a one-time code, and `answer_run_input` answers anything else, such as typed fields or a choice. `wait_for_run` then follows the run.

`restApi` in the `get_api_spec` result gives the REST calls for code that runs integrations directly: the base URL, the integration's slug, the method and path for each endpoint, and the `Authorization` header format. See [Endpoints and URLs](endpoints-and-urls.md).

## Search mode: a shorter tool list

By default the organization server lists every tool above. In search mode it lists the 15 most-used ones (`list_projects`, `list_integrations`, `get_api_spec`, `run_integration`, `get_run_status`, `search_runs`, `list_integration_runs`, `get_run_network_events`, `get_run_explanation`, `list_service_accounts`, `get_auth_status`, `run_auth`, `search_docs`, `get_docs_page`, `list_mcp_servers`), plus these:

| Tool | Purpose |
| --- | --- |
| `search_supergood_tools` | Search every tool this connection can use. Each match comes with its description, its input schema and the execute tool that runs it. With no query, it lists every tool by name |
| `execute_read` | Run a tool that only reads |
| `execute_write` | Run a tool that changes Supergood's records or signs in at a vendor, and deletes nothing |
| `execute_destructive` | Run a tool that runs integrations against vendor accounts, cancels runs, or may otherwise change or delete data |

Each search result names the execute tool that runs it (`runWith`). Each execute tool takes the tool's `name` and its `arguments`, and returns that tool's own result. The split lets a client approve reads once and still ask before anything that changes data: `execute_read` is marked read-only, and `execute_destructive` destructive. An execute tool refuses a tool that can change more than it is marked for, and says which one to use. Arguments that don't match the tool's schema come back with the schema.

Every tool can still be called by name in either mode, with the same arguments and results, so programs that call tools directly keep working.

To use search mode, add `?tools=search` to the server URL (`https://mcp.supergood.ai/mcp?tools=search`) with Basic auth, or send the header `X-MCP-Tools: search`. `?tools=all` always gives the full list.

## Service-account tools

These tools act as the bound account. Runs they start are recorded under its ID, and the run tools see the account's runs by the same rule as a service account key on the [Runs API](runs.md#authentication-and-access): an email the account took over from another account does not bring that account's runs with it.

| Tool | Purpose |
| --- | --- |
| `list_integrations` | List integrations in the bound platform |
| `get_api_spec` | Return the integration's request schema, response schema, examples, and caller guidance |
| `get_auth_status` | Report the bound account's cached session and recorded sign-in status, without checking with the platform |
| `run_auth` | Run the selected auth integration for the bound account; `force` requests a fresh login, `interactive` returns as soon as the sign-in needs something from the user, and `check` only asks the platform whether the cached session still works, without signing in |
| `answer_run_input` | Answer what an interactive sign-in asks the user for: a verification or authenticator code, typed fields, or a choice |
| `wait_for_run` | Follow a run until it finishes or asks for something, and return what it asks for. It answers within two minutes of the call, with the run's state as it then is, however long `waitSeconds` asks for |
| `start_async_auth` | Start the bound account's sign-in in the background and return its run id at once |
| `get_mfa_challenge` | Show whether a background sign-in is waiting for a one-time code, or for something else, and what to do next |
| `answer_mfa_challenge` | Send the one-time code a background sign-in is waiting for |
| `get_mfa_logs` | List the verification emails and text messages Supergood received for the bound account, with codes and links masked |
| `run_integration` | Run an integration synchronously with the bound account injected by the server. A run still going after about two minutes comes back with its `run_id` and status `IN_PROGRESS`: follow it with `wait_for_run` |
| `start_async_run` | Start a run as the bound account in the background and return its run id at once; an optional `callbackUrl` receives the result, or follow the run with `wait_for_run` or `get_run_status` |
| `start_bulk_run` | Start up to 1,000 runs of one integration as the bound account; they run one after another, and each result is sent to its callback URL |
| `cancel_run` | Cancel a pending run the bound account started; a run that already finished is reported with its final status |
| `get_run_status` | Read one run that belongs to the bound account |
| `search_runs` | Find the bound account's runs across its platform, newest first, by integration, status, failure class, type, duration, bulk run and time (the last 7 days by default) |
| `get_run_explanation` | Read why one of the bound account's failed runs failed and what to do about it, as Supergood's triage wrote it |
| `get_run_evidence` | Read what one of the bound account's runs left behind: its HTTP calls with credentials redacted, its browser action log, and links to its recording and final screenshot that expire after 10 minutes |
| `search_docs` | Search these docs and return the best-matching sections |
| `get_docs_page` | Read a docs page, or one section of it, as markdown |

`get_api_spec` removes server-managed authentication fields from the request schema. The agent should send only the business arguments described by the returned schema.

The normal service-account tool sequence is:

1. Call `list_integrations`.
2. Call `get_api_spec` for the selected integration.
3. Call `get_auth_status`.
4. Call `run_auth` with the auth integration's UUID when authentication is missing or invalid. When `valid` is `null`, call `run_auth` with `check: true` first: it asks the platform whether the session still works, without signing in.
5. Call `run_integration` with a JSON-encoded `args` object that matches the schema.

Every `run_integration` run checks the service account's cached authentication first and returns an MCP error, with the run's id, when the session is missing or invalid; it does not start the auth integration automatically. `get_auth_status` reads the cached session and the account's recorded connection status; it never checks with the platform. Past the validation window it answers `valid: null`, and a platform may have ended the session since: `run_auth` with `check: true` asks the platform without signing in, so the first run does not have to fail to find out. The check is a run, listed and counted like any run. With no session cached, it answers from the cache and makes no run. A call to `mcp.supergood.ai` is cut off after about two minutes (125 seconds). `run_integration` waits for the run until shortly before then. A run still going at that point keeps running and comes back with its `run_id` and status `IN_PROGRESS` in place of the results: follow it with `wait_for_run`, then read its results with `get_run_status`. When the run has no id yet, `run_id` is null and the answer carries `started_at`, the time the call began: `search_runs` with `integrationId` and `since` set to that time, and no status filter, lists it, even once it has finished. Runs are listed newest first, so follow `next_cursor` to the last page. For `run_integration` on the organization MCP server, pick the run whose arguments match the call's. On `/mcp/sa`, where runs are listed without their arguments, and for a check, the earliest run since that time is most likely the call's, and a run another call started at the same moment cannot be told apart from it. `run_auth` with `check: true` answers a check still going the same way, with `startedAt`. `run_auth` waits for the sign-in to finish, so start a sign-in that can take longer than about two minutes with `start_async_auth`. An interactive `run_auth` returns early when the sign-in needs the user. Configure the MCP client's tool timeout above two minutes when the client exposes that setting. The Codex example above does this with `tool_timeout_sec`.

When a sign-in needs something only the user can give, such as a verification code sent to them, call `run_auth` with `interactive: true`. It returns as soon as the sign-in asks, with what it asks for: get the answer from the user, send it with `answer_run_input`, then call `wait_for_run`. A code the service account receives itself is read by Supergood and never asked for; `get_mfa_logs` lists the emails and text messages it received. `start_async_auth` signs in in the background instead: `get_mfa_challenge` shows what the sign-in waits for, and `answer_mfa_challenge` sends a one-time code.

For an action that can take longer than about 100 seconds, call `start_async_run` in place of `run_integration`, or `start_bulk_run` for many runs of one integration. Follow it with `wait_for_run`, `get_run_status` or `search_runs`, stop it with `cancel_run`, and read `get_run_explanation` when it fails. `get_run_evidence` shows the calls and browser actions behind any of the account's runs.

## Choose an access mode

| Mode | URL | Access | Authentication |
| --- | --- | --- | --- |
| Public | `https://mcp.supergood.ai/mcp` | API Report Card and confirmed access requests | None |
| Organization | `https://mcp.supergood.ai/mcp` | Every platform in the organization, and the Supergood docs | Basic Auth Token from [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys), a service-account MCP key, a browser API key, or OAuth |
| Service account | `https://mcp.supergood.ai/mcp/sa` | One service account and the integrations in its platform | Service-account MCP key with Basic auth, or OAuth |
| Admin | `https://mcp.supergood.ai/mcp/admin` | Members, service accounts and their API keys, platforms, and one run. Organization admins only | OAuth |
| Antibrowser | `https://mcp.supergood.ai/mcp/browser` | Hosted browser sessions | Browser API key, the Basic Auth Token, or OAuth |
| Builder | `https://mcp.supergood.ai/mcp/build` | Drafts, tests and deploys in [Project Workspace](https://dashboard.supergood.ai/project-workspace) | OAuth |

For organization-wide access, sign in to the standard server. It covers every project and service account in the organization, and its tools take the service account as an argument. Service-account mode binds the MCP connection to one account, and `run_integration` injects that account automatically. The admin, Antibrowser and builder servers are described in [Admin MCP server](#admin-mcp-server), [Antibrowser MCP server](antibrowser-mcp.md) and [Builder MCP server](#builder-mcp-server).

Public tools and your workspace use the same URL. After you sign in, the organization server’s `list_mcp_servers` tool tells an agent which of the others your organization can use and how to add each one. See [Find the other servers from an agent](#find-the-other-servers-from-an-agent).

If the platform user has not been provisioned yet, follow [Service Accounts](../guides/platform-authentication.md) before creating its MCP key.

## Narrow a connection with its URL

For a signed-out connection limited to lookups, use `https://mcp.supergood.ai/mcp?read_only=true`. It keeps `check_api_coverage` and excludes `request_supergood_access`, even after sign-in. The `service_account` parameter narrows workspace access and leaves the public directory unchanged.

| URL | The connection |
| --- | --- |
| `https://mcp.supergood.ai/mcp?service_account=SERVICE_ACCOUNT_ID` | Acts as that service account only. It gets the service-account tools in place of the organization tools, so the project and issue tools are not listed; the docs tools stay. Every run uses that account and is recorded under its ID, and it sees only that account's runs, by the same rule as a service account key on the [Runs API](runs.md#authentication-and-access). |
| `https://mcp.supergood.ai/mcp?read_only=true` | Lists and calls only the tools that read. Tools that run integrations, sign in, cancel runs or change records are left out. A call to one by name is refused, with an error that names the access the tool needs or says the connection is read-only. |
| `https://mcp.supergood.ai/mcp?service_account=SERVICE_ACCOUNT_ID&read_only=true` | Both. |

`SERVICE_ACCOUNT_ID` is the service account's id, the `serviceAccount` value that the organization tool `list_service_accounts` returns. The organization Basic Auth Token and an organization OAuth connection may name any service account in the organization. A service-account MCP key may name only its own account. A browser API key takes neither parameter. An organization OAuth connection narrowed this way does not get `get_mfa_logs`: the account's verification messages are read with an organization Basic Auth Token or with the account's own credentials, not with an organization sign-in. To read them over OAuth, choose the account under **Run as** when you approve the connection.

The URL narrows the connection that uses it. It does not limit the credential: an organization token or OAuth connection still works on `/mcp` without the parameters. To hand an agent access that cannot reach other accounts, give it the account's service-account MCP key.

For workspace tools, a narrowed URL signs in the same way as `/mcp` and uses the same approval. Most clients treat each URL as a separate server with its own sign-in, so give each one its own name in the client. A value the server cannot read, such as `read_only=maybe`, is refused with `400` rather than ignored. The server answers `403` with `service_account_not_found` when the organization has no service account with that id, and `service_account_mismatch` when a service-account key names another account.

## Find the other servers from an agent

After sign-in, use the organization connection to discover the other servers.

- `list_mcp_servers` lists every Supergood MCP server with what it is for and its URL, and says whether you can connect it: yes, only as an organization admin, or, for the Antibrowser server, not while your organization is a sandbox no person has claimed. For each server you can connect, it gives the `claude mcp add` command and install links for Cursor and VS Code.
- `list_mcp_servers` also lists your organization's active MCP bundles under `bundleServers`: each bundle's name, description and URL (or where to copy it), and a `claude mcp add` command with a placeholder for the bundle token. A bundle signs in with its own token, not with the organization server's credential.
- `search_docs` and `get_docs_page` read the pages on this site, the same ones listed in [llms.txt](https://dashboard.supergood.ai/llms.txt). The search runs inside the server on the published pages, so it answers as the docs read now. If they lack an answer or say something wrong, an agent can report it with `send_feedback` where the server lists it.

The server's instructions tell agents to call `list_mcp_servers` when a request needs another server, for example to add a member or open a hosted browser. A client adds each server as its own connection and signs in to it separately.

Clients and tools that look for servers before connecting can read `https://mcp.supergood.ai/.well-known/ai-catalog.json`. It lists each server's MCP Server Card, at the server's URL followed by `/server-card`. `https://mcp.supergood.ai` itself lists the servers for people and agents.

## Admin MCP server

`https://mcp.supergood.ai/mcp/admin` gives an agent your organization's administration: members (list, invite, change a role, remove), service accounts (create, update, delete, session health) and their API keys (list, create, revoke, rotate), platforms, and one run (read or cancel). Each tool calls the matching Platform API route, with the same checks.

A few listed tools are not available yet: organization API keys (`list_api_keys`, `create_api_key`, `revoke_api_key`), `list_integrations`, `get_integration_openapi`, `list_integration_versions`, `list_runs` and `get_usage`. Each one's description starts with "Not available yet" and names what to use instead, and a call does nothing.

`rotate_service_account_key` makes a new key, then revokes the old one, as the dashboard's Keys dialog does; it returns the new secret once. To change an account's name, email, password or TOTP secret, use `update_service_account` (`newName`, `newEmail`, `password`, `totpCode`). A new email, username, password or TOTP secret drops the account's cached sign-in, so its next run signs in again.

Only an organization admin can connect it, and only with OAuth. The approval page refuses anyone else, and a connection stops working if the admin who approved it loses the role.

Like every Supergood MCP server, it also has `search_docs` and `get_docs_page` for reading these docs.

## Builder MCP server

`https://mcp.supergood.ai/mcp/build` lets a coding agent work in [Project Workspace](https://dashboard.supergood.ai/project-workspace) as a builder: read platforms, drafts, endpoint code and docs, write drafts, run tests, ask a person to review a draft for deploying, and, where deploying was granted, deploy it.

The `read_run` overview and the `last_run` overview in a `run_test` result show which service account the run resolved in `run.auth.serviceAccountId`. When a run looked up a session, `sessionFound` says whether it found one, even if the vendor rejected it, and `sessionSignInRunId` names the sign-in that created it when known. A sign-in that saved a new session also shows `sessionSaved: true`. Older runs can lack these fields.

`read_run` reads a production run. On sign-ins, the overview’s optional `run.auth.signInSource.kind` is `fresh` if the login code ran, `reused` if a check accepted a saved session, or `captured` for a browser login. For reuse, `run.auth.signInSource.lastAuthenticatedAt` gives the original login or capture time when known.

It also takes recorded sessions into a platform. `list_sessions` lists your organization's Antibrowser sessions, `import_sessions` imports up to 50 of them into a platform as recordings in one call, `list_recordings` shows each recording's status and what its capture lost, and `create_project` creates a platform. An agent that recorded sessions with the [Antibrowser MCP Server](antibrowser-mcp.md) can build from them without the dashboard. Its session and recording tools return a session's key, labels, times and capture settings, and nothing a session captured. Once a session is imported, the Project Workspace assistant reads the recording, as it does one a person imported, and what the assistant writes back to the builder can quote it.

`list_projects` shows each platform's default service account. A test or an assistant turn runs as the account the agent names, this one or another from `list_service_accounts`, and as none when it names none. `set_default_service_account` sets or clears the default for everyone who tests the platform, in the dashboard too.

`read_run` reads a production run. Its `browser` part lists the browser steps without typed values. For a step with inputs, it shows a short failure reason because browser errors can repeat those inputs. For a step with `actionsTruncated`, the `entry` part reads the full list with the step ID as `event_id` and `actions` as the field.

`request_review` asks a person to review a draft, and `list_review_requests` shows what became of each of the draft's requests: pending, approved with the `publication_id` of the deploy, declined with any note the person left, withdrawn, or superseded by a newer request or a change to the draft, with the reason. It names who decided and when, and which MCP client filed each request (`builder_name`), as the dashboard does. Only a person approves or declines a request, in the dashboard. A person who deploys the draft there decides its pending request too: approved if the draft is as it was when review was requested, superseded if it has changed.

Any person in your organization can connect it, with OAuth only. Organization API keys and service-account keys are not accepted. A connection gets `build:workspace`, which cannot deploy: the agent asks a person to review each draft. To let it deploy, tick **Deploy drafts to Live without a person approving them** on the approval page when you connect it. That grants `build:deploy`, which a client can also ask for by name. With it the connection can deploy any open draft of a platform, including one a person made. The choice starts unticked each time you approve. [**Settings > Connected Apps**](https://dashboard.supergood.ai/settings?tab=connectedApps) shows whether a connection can deploy. To stop one deploying, connect the same client again with the choice left off, or disconnect it there. A client that asks for `build:deploy` by name is shown no choice: its approval page lists deploying among what you are approving, and approving it again grants deploying again, so disconnect that client to stop it deploying. The choice belongs to the connection, so it covers every copy of the client that you connected, and ticking it again later gives deploying back to the copies whose tokens were issued with it. [Approve a client again](#approve-a-client-again) has the rule. [Build API Errors](build-api-errors.md) lists what its calls can answer.

It also has `search_docs` and `get_docs_page` for reading these docs, as every Supergood MCP server does.

## Limits and connection checks

The rate limit for each MCP endpoint depends on how you connect. Guests share an IP allowance. Each organization or service-account credential has its own budget.

- Guest discovery and public tool calls on `/mcp` share a default allowance of 100 requests per IP every 15 minutes. Stream probes and notifications do not count. When the allowance runs out, discovery can prompt for sign-in. To continue as a guest, wait for the allowance to reset. Public calls return HTTP 429 with `Retry-After`.
- Guest lookups also share 80 Report Card API reads per minute across the MCP service. A new lookup uses one read for the search and a second to fetch a matching card. Cached results use no API reads.
- A [request for access](#request-access-through-mcp) has its own default limit of five attempts per IP every 15 minutes.
- A service-account MCP key or `/mcp/sa` connection allows 60 requests a minute per credential, counted across `/mcp/sa` and `/mcp` together.
- The organization Basic Auth Token and `/mcp` OAuth connections, the admin server and the builder server each allow 100 requests per 15 minutes per credential.
- A server answers `429` with `Retry-After` when a credential has spent its budget. Failed sign-ins from one IP address are limited separately.
- A client should initialize a new MCP session if the server returns `404 Session not found` after a deployment or restart.
- To check setup while signed out, call `check_api_coverage` with `{"platform":"ClickUp"}`. For workspace access, list integrations and read an API spec before running anything.

## For client developers

Send `initialize` and `tools/list` to `/mcp` without credentials. The standard signed-out list includes two public tools and `list_projects`. Calling `list_projects` prompts for authorization and returns no workspace data while signed out. The guest connection is stateless. Omit `Mcp-Session-Id` and `Authorization` on public requests.

**Step 1: Read the challenge**

Both `check_api_coverage` and `request_supergood_access` work without a token on `/mcp`. An access request sends an email, so show the exact application and ask for permission before calling it. A protected request without credentials normally returns `401` with a `WWW-Authenticate: Bearer` header whose `resource_metadata` value points to the protected resource metadata, for example `https://mcp.supergood.ai/.well-known/oauth-protected-resource/mcp/sa`. For ChatGPT, the `list_projects` sign-in prompt can return the challenge in `_meta["mcp/www_authenticate"]` instead.

**Step 2: Find the authorization server**

The protected resource metadata names `https://mcp.supergood.ai` as the authorization server. Its metadata is at `https://mcp.supergood.ai/.well-known/oauth-authorization-server`.

**Step 3: Identify the client**

Register with Dynamic Client Registration at `POST https://mcp.supergood.ai/register`, or use the HTTPS URL of a Client ID Metadata Document as the `client_id`.

**Step 4: Send the user to authorize**

Open `https://mcp.supergood.ai/authorize` with PKCE (`S256`) and the `resource` parameter set to the exact server URL. The user approves the request in the dashboard.

**Step 5: Exchange the code**

Exchange the code at `https://mcp.supergood.ai/token`. Send the access token as `Authorization: Bearer` on every MCP request.

The protected resource metadata for the service-account URL is:

```json
{
  "resource": "https://mcp.supergood.ai/mcp/sa",
  "resource_name": "Supergood service account MCP",
  "authorization_servers": ["https://mcp.supergood.ai"],
  "scopes_supported": ["mcp:service-account"],
  "bearer_methods_supported": ["header"]
}
```

| Server URL | Scope |
| --- | --- |
| `https://mcp.supergood.ai/mcp` | `mcp:org` (read and run, the default), `mcp:org:read` (read only), or `mcp:org:manage` (asked for by name) |
| `https://mcp.supergood.ai/mcp/sa` | `mcp:service-account` |
| `https://mcp.supergood.ai/mcp/admin` | `mcp:admin` |
| `https://mcp.supergood.ai/mcp/browser` | `mcp:browser` |
| `https://mcp.supergood.ai/mcp/build` | `build:workspace` (the default), and `build:deploy` when asked for by name or ticked on the approval page |

On `/mcp`, a connection granted read or run is not shown the tools above its level, and a call to one is refused with an error that names the access it needs.

A token works only on the URL it was issued for. A token for `/mcp` is refused on `/mcp/sa`, and the reverse.

### Redirect URIs

Dynamic Client Registration accepts these redirect URIs:

- Loopback addresses over HTTP on any port: `http://localhost`, `http://127.0.0.1`, and `http://[::1]`.
- The OAuth callbacks of Claude, ChatGPT, VS Code for the Web, and Cursor.

Other redirect URIs are refused at registration. To use your own HTTPS redirect URI, publish a Client ID Metadata Document instead. Its redirect URIs may also use the hostname that serves the document.

### Client ID Metadata Documents

A Client ID Metadata Document is a JSON file served over public HTTPS. Its URL is the `client_id`, and its `client_id` field must equal that URL exactly. Supergood fetches it with a 5 second timeout, accepts up to 16 KB, and caches it for the `Cache-Control` max-age, up to one hour, or for five minutes when the response sets no max-age. The document describes a public client: leave out `client_secret`, and set `token_endpoint_auth_method` to `none` or leave it out. The approval page shows the document's `client_name` and the host that published it.

### Revoke a token

A client can end its own connection with `POST https://mcp.supergood.ai/revoke`. Revoking the refresh token ends the whole connection. Revoking an access token ends only that token.

### Limits

- `/authorize`, `/token`, and `/revoke` allow 100 requests per 15 minutes from one IP address.
- `/register` allows 20 registrations per hour from one IP address.
- An authorization request waits 10 minutes for the user to approve it, and the authorization code must be exchanged within 5 minutes.
