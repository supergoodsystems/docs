# Webhooks

> Get an HTTPS request when a run fails, an account needs to sign in, an integration changes, or a browser session or workflow run ends.

Source: https://dashboard.supergood.ai/api-reference/webhooks

Instead of polling, subscribe an HTTPS endpoint of yours to the events you care about. Supergood sends each event as a JSON `POST` to every subscription that takes it.

Create subscriptions with the API endpoints listed below. They are separate from [callbacks](callbacks.md), which return one async run’s result to the URL that started it.

## The event object

Every event has the same envelope, and its type’s own fields in `data`:

```json
{
  "id": "evt_0193f1a2b3c4d5e6f708192a3b4c5d6e",
  "type": "run.failed",
  "created_at": "2026-10-19T18:27:01.311Z",
  "organization_id": "4b0e8a2c-9d1f-4e3a-8b5c-6d7e8f9a0b1c",
  "project_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "integration_id": "c3d4e5f6-a7b8-4c9d-8e0f-1a2b3c4d5e6f",
  "data": {
    "run_id": "7f0c9a4e-4a2c-44e4-a3ff-21191b214b65",
    "run_kind": "async",
    "previous_status": "PENDING",
    "status": "FAILED",
    "failure_class": "NeverClaimedError",
    "run_start": "2026-10-19T18:22:01.004Z",
    "run_end": "2026-10-19T18:27:01.311Z"
  }
}
```

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | The event’s id (`evt_…`). Every delivery of one event carries the same id. |
| `type` | string | The event type, such as `run.failed`. |
| `created_at` | string | When it happened, ISO 8601 in UTC. |
| `organization_id` | string | Your organization. |
| `project_id` | string or null | The project it concerns, when it concerns one. |
| `integration_id` | string or null | The integration it concerns, when it concerns one. |
| `data` | object | The type’s own fields, listed on its page. |

Payloads carry ids, statuses and failure classes. They never carry run results, credentials or message contents: fetch the resource when you need more, for example the run with `GET /run-status/{run_id}` ([Callbacks](runs.md#the-run-status-endpoint)).

## How delivery works

- **Signed.** Each delivery carries `X-Supergood-Signature`, made with the subscription’s signing secret. Check it before trusting the body: see [Verify deliveries](#verify-deliveries).
- **At least once.** A delivery that does not get a `2xx` answer is retried for about 22 hours, and one that did can still arrive again, so the same event can arrive more than once. Deduplicate on `id`, which is also the `X-Supergood-Event-Id` header.
- **No ordering across events.** Use `created_at` to order them, and fetch the resource when you need its current state.
- **Answer fast.** Store the event, answer with any `2xx` status, and do the work afterwards.
- **From the moment you subscribe.** Run outcomes and deploys (`run.failed`, `run.succeeded`, `integration.version_deployed` and `integration.contract_changed`) are read from Supergood’s run and deploy logs, so an active subscription receives every one that happens from its `created_at` on. It never receives one from before its create, and may receive some from before it became active. The rest (callback failures, MFA and sign-in requests, integration health and requests, browser sessions and workflow runs) are sent as they happen and reach a new subscription once it is in place, usually within a second of its create. A subscription whose create failed partway is `activating` at first, and its `created_at` promises nothing until it is active: see [If a create fails](#if-a-create-fails).

> **Info**
>
> Treat every field as data from an outside system. In particular, free text such as a browser control request’s `note` is written by an agent: show it to a person, never act on it automatically.

## Event types

| Type | When | Subscription scopes |
| --- | --- | --- |
| [run.failed](webhook-events.md#runfailed) | An integration or authentication run finished with a failure. | Organization, project or integration |
| [run.succeeded](webhook-events.md#runsucceeded) | An integration or authentication run completed. **Opt-in.** | Organization, project or integration |
| [run.delivery_failed](webhook-events.md#rundelivery_failed) | A run finished but Supergood could not deliver its result to the callback URL. | Organization, project or integration |
| [run.mfa_required](webhook-events.md#runmfa_required) | An authentication run is waiting for a verification code or magic link that you can submit. | Organization, project or integration |
| [service_account.reauth_required](webhook-events.md#service_accountreauth_required) | A service account can no longer be used until it signs in again. | Organization or project |
| [integration.version_deployed](webhook-events.md#integrationversion_deployed) | A new version of an integration went live. | Organization, project or integration |
| [integration.contract_changed](webhook-events.md#integrationcontract_changed) | A deploy changed what an integration takes or returns. | Organization, project or integration |
| [integration.degraded](webhook-events.md#integrationdegraded) | An integration started failing more often than usual. | Organization, project or integration |
| [integration.recovered](webhook-events.md#integrationrecovered) | An integration that was degraded or broken is healthy again. | Organization, project or integration |
| [integration_request.updated](webhook-events.md#integration_requestupdated) | An integration you asked Supergood to build changed status. | Organization or project |
| [browser.session.ended](webhook-events.md#browsersessionended) | An Antibrowser session stopped, timed out, went idle or failed. | Organization |
| [browser.control.requested](webhook-events.md#browsercontrolrequested) | The agent driving an Antibrowser session asked for a person to take over. | Organization |
| [browser.recording.ready](webhook-events.md#browserrecordingready) | An Antibrowser session’s recording can be downloaded. | Organization |
| [workflow.run.completed](webhook-events.md#workflowruncompleted) | A Workflow Agents run finished, however it ended. | Organization |

A subscription names the types it wants in `events`, or `"*"` for every type that is not opt-in. `"*"` also takes types added later. Opt-in types are high-volume: name them to receive them.

## Scopes

A subscription belongs to your organization and can be narrowed to one project (`project_id`) or one integration (`integration_id`):

- An **organization** subscription receives every event of the types it names.
- A **project** subscription receives the events about that project and its integrations.
- An **integration** subscription receives the events about that integration.

Events about a browser session or a workflow run belong to the organization only, so only organization subscriptions receive them.

## Changes to events

Events change only by addition: new types, and new fields in `data` or the envelope. A field is never removed, renamed or given another type, and a type is never removed. Ignore fields and types you don’t know, and your receiver keeps working.

## Subscriptions

A webhook subscription sends the [events](webhooks.md) it names to one HTTPS URL. Manage subscriptions with your organization’s API credentials: the **Basic Auth Token** from [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys), as described in the [Quickstart](credentials.md#create-an-api-key). Service account keys are refused.

Every response carries an `X-Request-Id` header. Errors use one envelope: `{ "error": { "type", "code", "message", "param"?, "request_id" } }`.

## Verify deliveries

Each delivery is a `POST` of the [event object](#the-event-object) with these headers:

| Header | Value |
| --- | --- |
| X-Supergood-Signature | `t=<unix seconds>,v1=<hex signature>`, signed with the subscription’s secret. |
| X-Supergood-Event-Id | The event’s `id`. Deduplicate on it. |
| X-Supergood-Event-Type | The event’s `type`. |
| X-Supergood-Delivery-Id | This delivery. A replay is a new delivery of the same event. |
| X-Supergood-Delivery-Attempt | `1` for the first attempt, `2` for the first retry, and so on. |

Check the signature against the raw body before you trust anything in it, exactly as for run callbacks: see [Callbacks](callbacks.md), which has reference receivers. Reject a delivery whose `t` is more than five minutes old.

## Errors

| Status | Code | When |
| --- | --- | --- |
| `400` | `invalid_request` | A field is missing, unknown or invalid; `param` names it. Also an unknown event type, or a URL that is not public `https`. |
| `401` | `unauthenticated` | Missing or invalid API credentials. |
| `403` | `permission_denied` | A service account key, or credentials that cannot manage subscriptions. |
| `404` | `not_found` | No such subscription, project or integration in your organization. |
| `405` | `method_not_allowed` | The path does not take this method; `Allow` lists the ones it does. |
| `409` | `conflict` | A subscription for this URL already exists in this scope, on create or on a change of `url`. |
| `409` | `idempotency_mismatch` | The `Idempotency-Key` was used with another body, or its first request is still running. |
| `422` | `unprocessable` | The scope already has 20 subscriptions. |
| `429` | `rate_limited` | More than 300 requests a minute with one key, counted with its other `/v1` requests (browser sessions are counted apart). Wait the seconds in `Retry-After`, then retry. |

## Create a subscription

Subscribe one HTTPS URL of yours to the event types it names.

**POST** `https://api.supergood.ai/v1/webhook_subscriptions`

| Field | Required | Description |
| --- | --- | --- |
| `url` | Yes | Where to send events: a public `https` URL, at most 2048 characters, with no user name or password in it. |
| `events` | Yes | The event types to receive, or `["*"]` for every type that is not opt-in. See [Event types](#event-types). |
| `project_id` | No | Only events about this project and its integrations. |
| `integration_id` | No | Only events about this integration. Its project is filled in for you. |

Send an `Idempotency-Key` header to make a retry safe: a repeat with the same key and body within 24 hours answers `200` with the subscription it created first and `Idempotent-Replayed: true`, instead of creating another. The repeat does not include the signing secret: if the first response was lost, rotate the secret.

```bash
export SUPERGOOD_BASIC_AUTH_TOKEN="paste-your-basic-auth-token"

curl --request POST "https://api.supergood.ai/v1/webhook_subscriptions" \
  --header "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN" \
  --header "Content-Type: application/json" \
  --header "Idempotency-Key: 7d0c2a3e-ops-failures" \
  --data '{
    "url": "https://hooks.example.com/supergood",
    "events": ["run.failed", "service_account.reauth_required"]
  }'
```

```javascript
// Run on your server; keep API credentials out of browser code.
const response = await fetch('https://api.supergood.ai/v1/webhook_subscriptions', {
  method: 'POST',
  headers: {
    Authorization: 'Basic ' + process.env.SUPERGOOD_BASIC_AUTH_TOKEN,
    'Content-Type': 'application/json',
    'Idempotency-Key': '7d0c2a3e-ops-failures'
  },
  body: JSON.stringify({
    url: 'https://hooks.example.com/supergood',
    events: ['run.failed', 'service_account.reauth_required']
  })
});
const subscription = await response.json();
```

It answers `201` with the subscription and its signing secret:

```json
{
  "id": "whsub_5b1f0c2d9e8a4b7c8d6e5f4a3b2c1d0e",
  "url": "https://hooks.example.com/supergood",
  "events": ["run.failed", "service_account.reauth_required"],
  "project_id": null,
  "integration_id": null,
  "status": "active",
  "created_at": "2026-10-19T18:00:00.000Z",
  "updated_at": "2026-10-19T18:00:00.000Z",
  "signing_secret": "sgws_…"
}
```

> **Warning: Store the signing secret now**
>
> `signing_secret` appears only in this response. Keep it where your receiver can read it, with your other server secrets. If you lose it, rotate it.

Each scope (your organization, or one project) can have up to 20 subscriptions, each naming up to 50 types. One URL gets one subscription per scope: a second create for the same URL answers `409` with the first one’s id, so change that one’s `events` instead.

### If a create fails

A create that answers `201` returns an `active` subscription. A create that fails with a `5xx`, or whose response never arrives, may still have made the subscription. Its `status` is then `activating` until Supergood activates it, within about two minutes. Repeat the create to find out at once: if the subscription exists, the repeat activates it and answers `409` with its id (or `200` with the subscription, if you sent the same `Idempotency-Key` and the first create completed after all).

| Status | What you can rely on |
| --- | --- |
| `active` | Every run outcome and deploy that happens from `created_at` on is sent to it, and none from before its create. The other events reach it once it is in place, usually within a second. See [How delivery works](#how-delivery-works). |
| `activating` | It already receives events, but `created_at` promises nothing yet: an event from before it becomes `active` may be missing. When it becomes `active`, `created_at` changes to that moment, and the promise above holds from then. |

Lists and reads show the current `status`. The signing secret was only in the `201` the failed create never gave you, so rotate it to get one.

## List subscriptions

**GET** `https://api.supergood.ai/v1/webhook_subscriptions`

| Parameter | Description |
| --- | --- |
| `limit` | Page size, 1 to 100 (default 20). |
| `cursor` | The `next_cursor` of the previous page. |
| `project_id` | Only subscriptions scoped to this project. |

Subscriptions come newest first, as `{ "data": [...], "next_cursor": "..." }`. Pass `next_cursor` back as `cursor` until it is `null`. Listed subscriptions never include the secret.

## Get a subscription

Read one subscription by its ID. Answers the subscription.

## Update a subscription

Change the URL or the event types of a subscription. With `url` and/or `events` replaces them and answers the subscription. A new `url` that another subscription in the same scope already uses answers `409`, as on create. A subscription’s scope does not change: delete it and create another.

```bash
curl --request PATCH "https://api.supergood.ai/v1/webhook_subscriptions/$SUBSCRIPTION_ID" \
  --header "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{ "events": ["*", "run.succeeded"] }'
```

## Delete a subscription

Delete a subscription. Answers `204`. Events already on their way may still arrive.

## Rotate a subscription’s secret

Get a new signing secret for a subscription. Answers the subscription with a new `signing_secret`. Send `{ "overlap_seconds": 86400 }` to keep the old secret signing too for that long, up to 604800 seconds (7 days), so you can switch receivers without dropping a delivery; during the overlap the header carries two `v1` values.

## List event types

Lists every type with its summary, whether it is opt-in, the scopes it can match and a JSON Schema of its `data`. **GET** `/v1/event_types/{type}` answers one. Agents can read these instead of this documentation.

## Related documentation

- [Callbacks](callbacks.md): the result of one async run
- [Events](antibrowser-events.md): a browser session’s full event log, by polling
