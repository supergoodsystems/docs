# API reference

Connect to the [MCP server](mcp-server.md#public-api-report-card) at `https://mcp.supergood.ai/mcp` without an account or credentials. Try `check_api_coverage` with `{"platform":"ClickUp"}`. Sign in for workspace data and integrations.

To apply for a new workspace, use [`request_supergood_access`](mcp-server.md#request-access-through-mcp) or the [Signup API](../auth.md) at `POST https://supergood.ai/api/v1/signup`. Submit once, with explicit permission to send the application and verification email.

**Does the vendor already support the action you need?** Check the [API Report Card](api-report-card.md) without a key. Search by product name or domain with `GET https://supergood.ai/api/v1/platforms/search?q=ClickUp`, then fetch `GET https://supergood.ai/api/v1/platforms/{id}` using the matching ID.

The operations below use `https://api.supergood.ai`. Check [credentials](credentials.md), [endpoint URLs](endpoints-and-urls.md) and [errors and rate limits](errors-and-rate-limits.md) before your first call.

Select an operation for examples in this repository. The method and path link to that endpoint in the [hosted reference](https://dashboard.supergood.ai/api-reference/credentials).

[Service accounts](#service-accounts) · [Integration versions](#integration-versions) · [Run integrations](#run-integrations) · [Runs and logs](#runs-and-logs) · [Integration issues](#integration-issues) · [Webhook subscriptions](#webhook-subscriptions) · [Callbacks and delivery](#callbacks-and-delivery) · [Antibrowser](#antibrowser-usage)

## Service accounts

| Operation | Method and path |
| --- | --- |
| [List platforms](service-accounts.md#list-platforms) | [`GET /integration-projects`](https://dashboard.supergood.ai/api-reference/list-platforms) |
| [List service accounts](service-accounts.md#list-service-accounts) | [`GET /service-accounts/{integrationProjectId}`](https://dashboard.supergood.ai/api-reference/list-service-accounts) |
| [Suggest a name](service-accounts.md#suggest-a-name) | [`GET /service-accounts/{integrationProjectId}/name`](https://dashboard.supergood.ai/api-reference/suggest-a-service-account-name) |
| [Create a service account](service-accounts.md#create-a-service-account) | [`POST /service-accounts/{integrationProjectId}`](https://dashboard.supergood.ai/api-reference/create-a-service-account) |
| [Update a service account](service-accounts.md#update-a-service-account) | [`PATCH /service-accounts/{integrationProjectId}/account`](https://dashboard.supergood.ai/api-reference/update-a-service-account) |
| [Rotate credentials](service-accounts.md#rotate-credentials) | [`POST /service-accounts/{integrationProjectId}/account/rotate`](https://dashboard.supergood.ai/api-reference/rotate-service-account-credentials) |
| [Delete a service account](service-accounts.md#delete-a-service-account) | [`DELETE /service-accounts/{integrationProjectId}/account`](https://dashboard.supergood.ai/api-reference/delete-a-service-account) |
| [Session health](service-accounts.md#session-health) | [`GET /service-accounts/{integrationProjectId}/health`](https://dashboard.supergood.ai/api-reference/service-account-session-health) |
| [Forward an MFA code](service-accounts.md#forwarding-mfa-codes) | [`POST /webhooks/mfa`](https://dashboard.supergood.ai/api-reference/forward-an-mfa-code) |
| [Create a key](service-accounts.md#service-account-api-keys) | [`POST /service-accounts/{integrationProjectId}/account/keys`](https://dashboard.supergood.ai/api-reference/create-a-service-account-key) |
| [List keys](service-accounts.md#service-account-api-keys) | [`GET /service-accounts/{integrationProjectId}/account/keys`](https://dashboard.supergood.ai/api-reference/list-service-account-keys) |
| [Revoke a key](service-accounts.md#service-account-api-keys) | [`DELETE /service-accounts/{integrationProjectId}/account/keys/{clientId}`](https://dashboard.supergood.ai/api-reference/revoke-a-service-account-key) |

## Integration versions

| Operation | Method and path |
| --- | --- |
| [List versions](rolling-back-integrations.md#choose-the-version) | [`GET /v1/integrations/{integration_id}/versions`](https://dashboard.supergood.ai/api-reference/list-integration-versions) |
| [Roll back](rolling-back-integrations.md#roll-back) | [`POST /v1/integrations/{integration_id}/rollback`](https://dashboard.supergood.ai/api-reference/roll-back-an-integration) |

## Run integrations

| Operation | Method and path |
| --- | --- |
| [Auth](run-integrations.md#sign-in) | [`POST /integrations/{platform}/{category}/{integration}/auth`](https://dashboard.supergood.ai/api-reference/sign-in) |
| [Async auth](run-integrations.md#sign-in-asynchronously) | [`POST /integrations/{platform}/{category}/{integration}/async-auth`](https://dashboard.supergood.ai/api-reference/sign-in-asynchronously) |
| [Sync](run-integrations.md#run-synchronously) | [`POST /integrations/{platform}/{category}/{integration}/sync`](https://dashboard.supergood.ai/api-reference/run-synchronously) |
| [Async](run-integrations.md#run-asynchronously) | [`POST /integrations/{platform}/{category}/{integration}/async`](https://dashboard.supergood.ai/api-reference/run-asynchronously) |
| [Validate](run-integrations.md#validate-a-request) | [`POST /integrations/{platform}/{category}/{integration}/validate`](https://dashboard.supergood.ai/api-reference/validate-a-request) |

## Runs and logs

| Operation | Method and path |
| --- | --- |
| [Get a run](runs.md#get-a-run) | [`GET /v1/runs/{integrationRunId}`](https://dashboard.supergood.ai/api-reference/get-a-run) |
| [List runs](runs.md#list-runs) | [`GET /v1/runs`](https://dashboard.supergood.ai/api-reference/list-runs) |
| [Get run status](runs.md#the-run-status-endpoint) | [`GET /run-status/{integrationRunId}`](https://dashboard.supergood.ai/api-reference/get-run-status) |
| [Cancel a run](runs.md#cancel-a-run) | [`POST /run-status/{integrationRunId}/terminate`](https://dashboard.supergood.ai/api-reference/cancel-a-run) |

## Integration issues

| Operation | Method and path |
| --- | --- |
| [List issues](issues.md#list-a-platforms-issues) | [`GET /v1/issues`](https://dashboard.supergood.ai/api-reference/list-issues) |
| [Count open issues](issues.md#count-open-issues) | [`GET /v1/issues/counts`](https://dashboard.supergood.ai/api-reference/count-open-issues) |
| [Get an issue](issues.md#read-one-issue) | [`GET /v1/issues/{id}`](https://dashboard.supergood.ai/api-reference/get-an-issue) |
| [List an issue's failed runs](issues.md#list-an-issues-failed-runs) | [`GET /v1/issues/{id}/runs`](https://dashboard.supergood.ai/api-reference/list-an-issues-failed-runs) |
| [Resolve an issue](issues.md#resolve-reopen-and-ignore) | [`POST /v1/issues/{id}/resolve`](https://dashboard.supergood.ai/api-reference/resolve-an-issue) |
| [Reopen an issue](issues.md#resolve-reopen-and-ignore) | [`POST /v1/issues/{id}/reopen`](https://dashboard.supergood.ai/api-reference/reopen-an-issue) |
| [Ignore an issue](issues.md#resolve-reopen-and-ignore) | [`POST /v1/issues/{id}/ignore`](https://dashboard.supergood.ai/api-reference/ignore-an-issue) |

## Webhook subscriptions

See [webhook events](webhook-events.md) for payloads and subscription filters.

| Operation | Method and path |
| --- | --- |
| [Create a subscription](webhooks.md#create-a-subscription) | [`POST /v1/webhook_subscriptions`](https://dashboard.supergood.ai/api-reference/create-a-webhook-subscription) |
| [List subscriptions](webhooks.md#list-subscriptions) | [`GET /v1/webhook_subscriptions`](https://dashboard.supergood.ai/api-reference/list-webhook-subscriptions) |
| [Get a subscription](webhooks.md#get-a-subscription) | [`GET /v1/webhook_subscriptions/{id}`](https://dashboard.supergood.ai/api-reference/get-a-webhook-subscription) |
| [Update a subscription](webhooks.md#update-a-subscription) | [`PATCH /v1/webhook_subscriptions/{id}`](https://dashboard.supergood.ai/api-reference/update-a-webhook-subscription) |
| [Delete a subscription](webhooks.md#delete-a-subscription) | [`DELETE /v1/webhook_subscriptions/{id}`](https://dashboard.supergood.ai/api-reference/delete-a-webhook-subscription) |
| [Rotate a subscription’s secret](webhooks.md#rotate-a-subscriptions-secret) | [`POST /v1/webhook_subscriptions/{id}/rotate_secret`](https://dashboard.supergood.ai/api-reference/rotate-a-webhook-subscription-secret) |
| [List event types](webhooks.md#list-event-types) | [`GET /v1/event_types`](https://dashboard.supergood.ai/api-reference/list-event-types) |
| [Get an event type](webhooks.md#list-event-types) | [`GET /v1/event_types/{type}`](https://dashboard.supergood.ai/api-reference/get-an-event-type) |

## Callbacks and delivery

| Operation | Method and path |
| --- | --- |
| [Get the callback signing secret](callbacks.md#get-the-callback-signing-secret) | [`GET /v1/callbacks/signing_secret`](https://dashboard.supergood.ai/api-reference/get-callback-signing-secret) |
| [Rotate the callback signing secret](callbacks.md#rotate-the-callback-signing-secret) | [`POST /v1/callbacks/signing_secret/rotate`](https://dashboard.supergood.ai/api-reference/rotate-callback-signing-secret) |
| [List deliveries](callbacks.md#delivery-log-and-replay) | [`GET /v1/webhook_deliveries`](https://dashboard.supergood.ai/api-reference/list-webhook-deliveries) |
| [Replay a delivery](callbacks.md#delivery-log-and-replay) | [`POST /v1/webhook_deliveries/{id}/replay`](https://dashboard.supergood.ai/api-reference/replay-a-webhook-delivery) |

## Antibrowser usage

Use a [browser API key](antibrowser-api-overview.md#authenticate) for these operations. See [Antibrowser setup](antibrowser-api.md) for sessions, data handling and MCP.

| Operation | Method and path |
| --- | --- |
| [Get usage](antibrowser-api-overview.md#usage) | [`GET /v1/sessions/usage`](https://dashboard.supergood.ai/api-reference/antibrowser-get-usage) |

## Browser sessions

| Operation | Method and path |
| --- | --- |
| [Start a session](antibrowser-sessions.md#start-a-session) | [`POST /v1/sessions`](https://dashboard.supergood.ai/api-reference/antibrowser-start-a-session) |
| [Get a session](antibrowser-sessions.md#get-a-session) | [`GET /v1/sessions/{session_key}`](https://dashboard.supergood.ai/api-reference/antibrowser-get-a-session) |
| [List sessions](antibrowser-sessions.md#list-sessions) | [`GET /v1/sessions`](https://dashboard.supergood.ai/api-reference/antibrowser-list-sessions) |
| [Stop a session](antibrowser-sessions.md#stop-a-session) | [`POST /v1/sessions/{session_key}/stop`](https://dashboard.supergood.ai/api-reference/antibrowser-stop-a-session) |
| [Delete a session](antibrowser-sessions.md#delete-a-session) | [`DELETE /v1/sessions/{session_key}`](https://dashboard.supergood.ai/api-reference/antibrowser-delete-a-session) |

## Browser live links

| Operation | Method and path |
| --- | --- |
| [Create a live link](antibrowser-live-links.md#create-a-live-link) | [`POST /v1/sessions/{session_key}/live_links`](https://dashboard.supergood.ai/api-reference/antibrowser-create-a-live-link) |
| [List live links](antibrowser-live-links.md#list-a-sessions-live-links) | [`GET /v1/sessions/{session_key}/live_links`](https://dashboard.supergood.ai/api-reference/antibrowser-list-live-links) |
| [Revoke a live link](antibrowser-live-links.md#revoke-a-live-link) | [`DELETE /v1/sessions/{session_key}/live_links/{link_id}`](https://dashboard.supergood.ai/api-reference/antibrowser-revoke-a-live-link) |

## Browser files

| Operation | Method and path |
| --- | --- |
| [Upload a file](antibrowser-files.md#upload-a-file) | [`POST /v1/sessions/{session_key}/files`](https://dashboard.supergood.ai/api-reference/antibrowser-upload-a-file) |
| [List files](antibrowser-files.md#list-files) | [`GET /v1/sessions/{session_key}/files`](https://dashboard.supergood.ai/api-reference/antibrowser-list-files) |
| [Download a file](antibrowser-files.md#download-a-file) | [`GET /v1/sessions/{session_key}/files/{file_id}`](https://dashboard.supergood.ai/api-reference/antibrowser-download-a-file) |
| [Delete a file](antibrowser-files.md#delete-a-file) | [`DELETE /v1/sessions/{session_key}/files/{file_id}`](https://dashboard.supergood.ai/api-reference/antibrowser-delete-a-file) |

## Browser events

| Operation | Method and path |
| --- | --- |
| [Read events](antibrowser-events.md#read-events) | [`GET /v1/sessions/{session_key}/events`](https://dashboard.supergood.ai/api-reference/antibrowser-read-events) |

## Browser recordings

| Operation | Method and path |
| --- | --- |
| [Get the recording](antibrowser-recordings.md#get-the-recording) | [`GET /v1/sessions/{session_key}/recording`](https://dashboard.supergood.ai/api-reference/antibrowser-get-the-recording) |
| [Download a HAR](antibrowser-recordings.md#download-a-har) | [`GET /v1/sessions/{session_key}/har`](https://dashboard.supergood.ai/api-reference/antibrowser-download-a-har) |

## Browser identities

| Operation | Method and path |
| --- | --- |
| [Get an identity](antibrowser-identities.md#inspect-an-identity) | [`GET /v1/identities/{identity_key}`](https://dashboard.supergood.ai/api-reference/antibrowser-get-an-identity) |
| [List identities](antibrowser-identities.md#list-identities) | [`GET /v1/identities`](https://dashboard.supergood.ai/api-reference/antibrowser-list-identities) |
| [Purge an identity](antibrowser-identities.md#purge-an-identity) | [`DELETE /v1/identities/{identity_key}`](https://dashboard.supergood.ai/api-reference/antibrowser-purge-an-identity) |
