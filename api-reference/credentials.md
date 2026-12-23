# API keys and credentials

> Which credential each endpoint takes, how long it lasts, and how to rotate or revoke it.

Source: https://dashboard.supergood.ai/api-reference/credentials

**Using public MCP tools?** Add [`https://mcp.supergood.ai/mcp`](mcp-server.md#public-api-report-card) without an `Authorization` header. Use `check_api_coverage` to read a Report Card and `request_supergood_access` only with explicit permission to apply. An invalid credential is rejected even for public tools.

**Need access to Supergood?** The [public signup API](https://supergood.ai/api-report-card/api#request-an-api) takes `POST https://supergood.ai/api/v1/signup`. You can apply without a Supergood account or API key. Send no credentials. After approval, sign in to manage your keys.

For workspace access, choose the credential that matches your client. An API key works with the Platform API and the organization MCP server. For interactive MCP clients, use OAuth.

| Credential | Use it with | Where it comes from | How long it lasts |
| --- | --- | --- | --- |
| API key | The Platform API at `https://api.supergood.ai` and the organization MCP server, `/mcp` | [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys) | Until you regenerate it or delete it |
| Scoped key (`sgk_`) | The Platform API at `https://api.supergood.ai` | **Scoped keys** in [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys) | Until it expires, is rotated, or is revoked |
| Service-account MCP key | The service-account MCP server, `/mcp/sa`, and `/mcp` as the same account, and the Platform API at `https://api.supergood.ai` for that account's integration runs, run status and `/v1/runs` | **Keys** beside the account in **Project Workspace > Service accounts** | 90 days after its last successful use |
| OAuth connection | Every Supergood MCP server (`/mcp`, `/mcp/sa`, `/mcp/admin`, `/mcp/browser`, `/mcp/build`) from an MCP client that supports OAuth | Approved in the dashboard when the client connects | Up to 90 days after you approve it |
| Browser API key | The Antibrowser API, `/mcp/browser`, and `/mcp` for the Antibrowser tools | [**Antibrowser Sessions > API keys**](https://dashboard.supergood.ai/antibrowser-sessions/api-keys) | Never, or the expiry chosen when it is created |

None of these credentials is a service account. A service account is the user Supergood signs in as inside the platform. See [Service Accounts](../guides/platform-authentication.md).

## API keys

An API key identifies your organization to the Platform API. It has a Client ID and a Client Secret, and the dashboard combines them into a **Basic Auth Token** that you send as:

```text
Authorization: Basic YOUR_BASIC_AUTH_TOKEN
```

Every API key acts for the whole organization. The name and environment you give a key are labels for your own use.

### Create an API key

**Step 1: Add the key**

Open [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys), select **Create API Key**, and enter a name and environment. This adds the key to the list without a secret.

**Step 2: Generate the secret**

Open the key and select **Generate API Key**.

**Step 3: Copy the token**

Copy the **Basic Auth Token**. It stays on the key's page, and the dashboard's code samples use it.

An API key does not expire.

### Rotate an API key

Open the key, select **Regenerate API Key**, then **Save Changes**, and confirm. The Client ID stays the same, and the Client Secret and Basic Auth Token change. The old token stops working immediately, so every caller that uses it fails until it has the new token. To keep it working for 24 hours while you move callers over, select **Keep the current secret working for 24 hours** before you save.

To rotate without an interruption, use a second key:

1. Create a new API key and generate its secret.
2. Deploy the new Basic Auth Token to every caller.
3. Delete the old key.

### Delete an API key

Open the key and select **Delete Project**. The key stops working immediately. This cannot be undone.

## Scoped keys

A scoped key starts with `sgk_` and works with the Platform API, sent as:

```text
Authorization: Bearer sgk_YOUR_KEY
```

Each key has a scope: `read`, `run`, or `manage`, and each includes the ones before it. `read` reads results, run status and [issues](issues.md), `run` also runs integrations, and `manage` covers everything else, such as creating keys, resolving issues, and reading usage, invoices, and audit logs. Scoped keys do not work with the MCP servers.

- Organization admins create scoped keys under **Scoped keys** in [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys). A `manage` key can also create them with `POST /v1/api_keys`.
- A scoped key is shown once, when it is created or rotated. Copy it then: it is stored hashed and cannot be shown again.
- A scoped key can expire. Choose an expiry when you create it. An expired key gets `401`.
- Rotating a scoped key keeps the old one working for 24 hours by default, so callers can move over. Cut it off at once when the key has leaked. Revoking a key ends it immediately.

## Service-account MCP keys

A service-account key connects an MCP client to `https://mcp.supergood.ai/mcp/sa`, or to `https://mcp.supergood.ai/mcp`, as one service account. [MCP server](mcp-server.md#get-a-key) shows how to configure a client with it.

The same key also works on the Platform API, as `Basic base64(clientId:clientSecret)`, for that account only: it runs integrations as the account, reads the status of the runs the account started, and reads those runs with `/v1/runs`. Every other Platform API route refuses it.

To create one, open [**Project Workspace**](https://dashboard.supergood.ai/project-workspace), select **Service accounts**, choose the platform, select **Keys** beside the service account, and select **Generate API Key**. The dialog shows the Client ID, the Client Secret, and the Basic authorization value once. Copy them before closing it.

A service account can have several keys at a time. Generating a key never revokes an existing one.

You can also create, list and revoke these keys over REST, with `POST`, `GET` and `DELETE` on `/service-accounts/{integrationProjectId}/account/keys`. [Service-account API keys](service-accounts.md#service-account-api-keys) has the requests.

### Expiry

A key expires 90 days after its last successful use. Every successful request with the key restarts the 90 days, so a key in regular use does not expire. An expired key gets `401`, and you generate a new one.

### Rotate or revoke a key

1. Generate a new key for the same service account.
2. Update the MCP client with the new credentials.
3. Revoke the old key with the delete icon in the **Active Keys** list.

Revoking takes effect on the next request and does not ask for confirmation. Deleting a service account deletes all of its keys.

## OAuth connections

An MCP client that supports OAuth gets its own tokens when you approve it in the dashboard. You never handle those tokens. [Connect an MCP client with OAuth](mcp-server.md#connect-a-client) shows the setup.

- The client refreshes its tokens on its own.
- A connection ends 90 days after you approve it, or sooner if the client goes 30 days without refreshing its token. Connect again from the client to continue.
- [**Settings > Connected Apps**](https://dashboard.supergood.ai/settings?tab=connectedApps) lists the connections you approved. **Disconnect** ends a connection on its next request.
- A connection to `/mcp/sa` stops when its service account is deleted.

## Browser API keys

Browser API keys start with `sgbk_` and work with the Antibrowser API and its MCP server. Organization admins create and revoke them on [**Antibrowser Sessions > API keys**](https://dashboard.supergood.ai/antibrowser-sessions/api-keys). A key is shown once, can be limited to sessions with certain labels, and can expire after a set time. [Antibrowser API Overview](antibrowser-api-overview.md) covers creating, scoping, and revoking them.

## When a credential stops working

| Endpoint | Response to a missing, wrong, revoked, or expired credential |
| --- | --- |
| Platform API | `401` with `{ "error": "Unauthorized" }` |
| Protected calls on `/mcp` and `/mcp/sa` | Usually `401` with a `WWW-Authenticate` header for OAuth. ChatGPT can receive the challenge in a `list_projects` tool error. See [workspace sign-in](mcp-server.md#optional-workspace-access). |
| Antibrowser API | `401` with the `unauthenticated` error code |

If you are signed out and even `tools/list` on `/mcp` requests authentication, check [guest limits](mcp-server.md#limits-and-connection-checks).

For workspace access, a `401` does not say which of these happened. Check the credential in the dashboard, then generate or copy a new one. An OAuth client handles a `401` by asking you to approve the connection again.
