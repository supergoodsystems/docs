# Roll back an integration

> Put an earlier version of an integration back on Live, and pin runs to it until the rollback is live.

Source: https://dashboard.supergood.ai/api-reference/rolling-back-integrations

Roll an integration back when a new version breaks something you rely on. Supergood copies the earlier version’s code into a new [Project Workspace](https://dashboard.supergood.ai/project-workspace) draft and deploys it. New runs use the restored code once the rollout finishes. Until then, name the version you need on each run ([Run an earlier version now](#run-an-earlier-version-now)).

## Authentication and access

Send your organization's **Basic Auth Token** from [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys) ([Quickstart](credentials.md#create-an-api-key)), or a Supergood API key (`sgk_…`) with the `manage` scope as `Authorization: Bearer` ([Credentials](credentials.md)).

- A [service account](service-accounts.md) key runs integrations but cannot change their code: it gets `403`.
- OAuth tokens from the MCP servers are refused with `401`, so an app someone connected to an MCP server cannot change your integrations' code.

## Choose the version

List the integration's versions, newest first. The entry with `"current": true` is the version it runs now.

```bash
curl "https://api.supergood.ai/v1/integrations/$INTEGRATION_ID/versions" \
  -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"
```

```json
{
  "data": [
    {
      "id": "6a1d0c4e-2b8f-4c3a-9e5d-7f6b8a9c0d1e",
      "version": "1.3.0",
      "current": true,
      "change_type": "code_update",
      "title": "Read the new invoice table",
      "description": null,
      "commit_sha": "4b9e2f7c1a6d3e8b0c5f9a2d7e1b4c8f6a3d0e9b",
      "created_at": "2026-10-28T16:40:02.118Z"
    },
    {
      "id": "3e2b9a7c-5d1f-4e8a-b6c0-9d2e4f6a8b1c",
      "version": "1.2.0",
      "current": false,
      "change_type": "code_update",
      "title": "Return invoices as a list",
      "description": null,
      "commit_sha": "9f1c2ab4e7d0c3b6a9f2e5d8c1b4a7e0d3c6b9f2",
      "created_at": "2026-10-14T09:12:45.530Z"
    }
  ],
  "next_cursor": null
}
```

The `version` (such as `1.2.0`) or the entry's `id` names the version to roll back to. Choose a version that previously ran on Live.

## Roll back

Roll the integration back to an earlier version.

**POST** `https://api.supergood.ai/v1/integrations/{integration_id}/rollback`

| Field | Type | Description |
| --- | --- | --- |
| `version` | string | The version to roll back to, such as `1.2.0` |
| `version_id` | string | Or that version's `id` from the versions list |

Send exactly one of the two. Any other field is refused with `400`, and `param` names it, so a misspelt field never rolls back as if it were absent.

To make the request safe to retry, send an `Idempotency-Key` header. A retry with the same key and body within 24 hours gets the first answer again, with `Idempotent-Replayed: true`. The same key with another body answers `409` `idempotency_mismatch`, and a retry while the first request is still running answers `409` `idempotency_in_progress` with `retry_after`.

```bash
curl --request POST \
  "https://api.supergood.ai/v1/integrations/$INTEGRATION_ID/rollback" \
  --header "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN" \
  --header "Content-Type: application/json" \
  --header "Idempotency-Key: rollback-invoices-1.2.0" \
  --data '{ "version": "1.2.0" }'
```

```javascript
// Run on your server; keep API credentials out of browser code.
async function rollBack(integrationId, version) {
  const response = await fetch(
    'https://api.supergood.ai/v1/integrations/' +
      encodeURIComponent(integrationId) + '/rollback',
    {
      method: 'POST',
      headers: {
        Authorization: 'Basic ' + process.env.SUPERGOOD_BASIC_AUTH_TOKEN,
        'Content-Type': 'application/json',
        'Idempotency-Key': 'rollback-' + integrationId + '-' + version
      },
      body: JSON.stringify({ version })
    }
  );
  const result = await response.json();
  if (!response.ok) {
    throw new Error('Rollback refused (' + response.status + '): ' + result.error.message);
  }
  return result;
}
```

The SDKs call it `rollbackIntegration`.

A rollback accepted for deployment returns `202`:

```json
{
  "object": "integration_rollback",
  "integration_id": "0d8c3b9e-5d43-4f5e-9c39-8f4b8b0e6a51",
  "version": "1.2.0",
  "version_id": "3e2b9a7c-5d1f-4e8a-b6c0-9d2e4f6a8b1c",
  "commit_sha": "9f1c2ab4e7d0c3b6a9f2e5d8c1b4a7e0d3c6b9f2",
  "draft_id": "b7c2e9f4-1a3d-4e6b-8c5f-0d9a2e7b4c1f",
  "publication": {
    "id": "f1e2d3c4-b5a6-4978-8a9b-0c1d2e3f4a5b",
    "status": "publishing",
    "error": null
  }
}
```

| Field | Description |
| --- | --- |
| `version`, `version_id`, `commit_sha` | The restored version, its ID and the source revision used for the restore |
| `draft_id` | The [Project Workspace](https://dashboard.supergood.ai/project-workspace) draft that holds the rollback |
| `publication` | Deploy status. `awaiting_review` if the deploy needs a Supergood engineer’s review, `publishing` while the deploy is in progress, `published` once accepted for rollout, or `failed` with `error` |

### Errors

Errors use the `/v1` envelope, `{ "error": { "type", "code", "message", "request_id" } }`:

| Status | Code | When |
| --- | --- | --- |
| `400` | `invalid_request` | The body names neither or both of `version` and `version_id`, or another field; `param` names it |
| `401` | `unauthenticated` | The credentials are missing or wrong, or they are an MCP OAuth token |
| `403` | `permission_denied` | A service account's key, or an API key without the `manage` scope |
| `404` | `not_found` | No such integration in your organization, or no such version of it |
| `409` | `conflict` | `reason` says why: `version_already_live` (it runs that code now), `version_not_merged` (that code never ran on Live), or `rollback_not_published` (the rollback is saved in `draft_id`, but the deploy was refused and `publish_refusal` says why) |
| `409` | `idempotency_mismatch`, `idempotency_in_progress` | See [Roll back](#roll-back) |
| `422` | `unprocessable` | That version's code cannot be read |
| `429` | `rate_limited` | More than 25 rollbacks a minute with one credential; wait `retry_after` seconds |

Every response carries an `X-Request-Id` header. Include it when you contact support.

## When it takes effect

The restored code can take a few minutes to reach Live after the deploy is accepted. Runs already in progress finish on the version they started with. Each run shows the version it used.

## Run an earlier version now

Until the rollback is live, send the version you need on each run request:

```bash
curl --request POST \
  "https://api.supergood.ai/integrations/acme/orders/get-order/sync" \
  --header "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN" \
  --header "Content-Type: application/json" \
  --header "Supergood-Integration-Version: 1.2.0" \
  --data '{ "serviceAccount": "d290f1ee-6c54-4b01-90e6-d701748f0851", "orderId": "12345" }'
```

That run loads version `1.2.0`'s code and is labeled `1.2.0`. The header works on sync, async, auth and async-auth runs, by slug or by ID. Validation, bulk requests and the platform key routes refuse it with `400` `integration_version_not_supported`. A version the integration never had answers `404` `integration_version_not_found`. Stop sending the header once the rollback is live.
