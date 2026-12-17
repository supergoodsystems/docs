# Endpoints and URLs

> How the URL of each integration you generate is built: your own platform, category and integration names, then an action Supergood defines.

Source: https://dashboard.supergood.ai/api-reference/endpoints-and-urls

Every integration you generate gets a URL of its own. Most of it comes from names in your organization; only the last part, the action, is the same for every integration.

```text
https://api.supergood.ai/integrations/{platform}/{category}/{integration}/{action}
```

The `{platform}/{category}/{integration}` part is the integration's **slug**. Each integration's page in the **Integration API Reference** shows its slug and full URLs, ready to copy.

> **Info: acme/orders/get-order is an example**
>
> These docs use `acme/orders/get-order`: a made-up integration named Get Order, in the Orders category, on a platform named Acme. Replace it with your own integration's slug.

## The slug: your names

| Part | Comes from | In the example |
| --- | --- | --- |
| `{platform}` | The platform's name in your organization | `acme` |
| `{category}` | The integration's category, or `general` when it has none | `orders` |
| `{integration}` | The integration's name | `get-order` |

Each name becomes a slug part: lowercase, spaces and underscores become hyphens, and other characters are dropped, so "Get Order" becomes `get-order`. When two integrations in your organization would get the same slug, the later one ends in `-2`, `-3` and so on.

A slug belongs to your organization, and is made when the integration is created. Moving the integration to another category gives it a new slug; the old URL then answers `404` with `Unknown integration slug`. Use the slug from the Integration API Reference rather than an internal integration ID.

## The action: Supergood's

The action is what you ask Supergood to do with the integration. It is the same for every integration.

| Action | Method | What it does | Query parameters |
| --- | --- | --- | --- |
| `/sync` | POST | Runs the integration and returns the result on the same connection | None |
| `/async` | POST | Accepts the run. With a `callbackUrl` in the body, the result is delivered there; without one, read it with `GET /v1/runs/{integrationRunId}`, which leaves out a result over 1 MB | None |
| `/validate` | POST | Checks the request body against the integration's schema without running it | None |
| `/auth` | POST | Signs the service account in, or inspects its cached session | `authMode=check` or `authMode=force` |
| `/async-auth` | POST | Signs in asynchronously. With a `callbackUrl` in the body, the outcome is delivered there; without one, read it with `GET /run-status/{integrationRunId}` | `authMode=force` |

For example, with the example slug:

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/integrations/acme/orders/get-order/sync` | Run Get Order and return the result on the same connection |
| POST | `/integrations/acme/orders/get-order/async` | Accept the run and, when a `callbackUrl` is sent, deliver its result there |
| POST | `/integrations/acme/orders/get-order/validate` | Validate the request body without running Get Order |
| POST | `/integrations/acme/auth/sign-in/auth` | Sign in with Acme's auth integration, Sign In in the Auth category |
| POST | `/integrations/acme/auth/sign-in/async-auth` | Sign in asynchronously and, when a `callbackUrl` is sent, deliver the outcome there |

The request fields and response schemas are specific to the integration. Open its API reference before writing a caller. A request body can be up to 2 MB, for every action.

Authentication normally has its own integration, and so its own slug. Use the auth slug for login and the data integration's slug for subsequent work, and pass the same `serviceAccount` value to both. [Authentication](run-integrations.md#authentication) covers the full sequence.

## Run management endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/run-status/{integrationRunId}` | [Poll an async run](runs.md#the-run-status-endpoint) |
| POST | `/run-status/{integrationRunId}/terminate` | [Cancel an integration or authentication run](runs.md#cancel-a-run) |

Authenticate with your organization's Basic Auth Token. Run IDs identify individual executions; they are different from integration slugs and integration IDs.

## Authentication header

Every request uses the Basic Auth Token copied from [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys):

```text
Authorization: Basic YOUR_BASIC_AUTH_TOKEN
```

The dashboard already provides the encoded token. Do not encode it a second time. [API keys and credentials](credentials.md) explains how to rotate or delete a key.

## Run IDs on execution responses

Every execution response for which a run exists names that run in the `Supergood-Run-Id` header. This includes sync, async, auth, async-auth and validate responses, array results, and errors. Use the ID to cancel the run or look it up later. A request refused before any run starts (an unknown integration, a missing field, a rate limit) has no run and no header. A bulk request starts many runs, so it has no `Supergood-Run-Id`. When a bulk response includes `bulkRunId`, the `Supergood-Bulk-Run-Id` header carries the same ID.

```text
HTTP/1.1 200 OK
Supergood-Run-Id: 1f0c9e2a-7b31-4c8e-9d2a-5e8f1b3c4d5e
```

When the result is a JSON object, Supergood also adds `_sgRunUrl`, a link to the run in the dashboard. The run ID is the last segment of the link:

```json
{
  "orderId": "12345",
  "status": "complete",
  "_sgRunUrl": "https://dashboard.supergood.ai/integration-runs/1f0c9e2a-7b31-4c8e-9d2a-5e8f1b3c4d5e"
}
```

The link opens the run's arguments, timing, logs, results, and callback delivery details. Array and primitive results are returned without modification; read the run ID from the header.

## Status of long sync and auth runs

Sync and auth requests hold the connection open until the run ends. To keep proxies from closing an idle connection, Supergood sends a space at intervals while a long run is in progress. The first space sends the response's status line, `200 OK`, before the outcome is known, with the header `Supergood-Trailing-Status: body`. A run that then fails still arrives as HTTP 200.

```text
HTTP/1.1 200 OK
Supergood-Trailing-Status: body
```

When its body is a JSON object, such a response adds `_sgHttpStatus`, the status the response would have had, as its last field. On a response with that header, treat it as the response status:

```json
{
  "error": "Integration failed",
  "_sgRunUrl": "https://dashboard.supergood.ai/integration-runs/1f0c9e2a-7b31-4c8e-9d2a-5e8f1b3c4d5e",
  "_sgHttpStatus": 500
}
```

`_sgHttpStatus` is the response status only on a response with the `Supergood-Trailing-Status: body` header. A response without it was sent before the first space: its status line is its real status, and its body is the run's result or error as it is. An `_sgHttpStatus` field in that body is the integration's own data, not a status. On a response with the header, Supergood's `_sgHttpStatus` replaces any field of that name in an object result.

A result or error that is not a JSON object, such as an array or a string, is returned unchanged, without the field. To have such an error carry it too, send `Prefer: trailing-status` with the request. A late error that is not a JSON object then arrives as an object, with the error in `error`:

```json
{
  "error": "Invalid credentials",
  "_sgRunUrl": "https://dashboard.supergood.ai/integration-runs/1f0c9e2a-7b31-4c8e-9d2a-5e8f1b3c4d5e",
  "_sgHttpStatus": 401
}
```

Results are never wrapped. Supergood's MCP tools send this preference when they run an integration or sign a service account in, and read `_sgHttpStatus` only on a response with the header. Without the preference, read how such a run ended with `GET /v1/runs/{integrationRunId}`. On a long run, the `Supergood-Run-Id` header can also be missing when the run was not yet recorded at the first space; an object result still carries `_sgRunUrl`.
