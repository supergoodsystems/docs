# Events

> Every event Supergood sends to a subscription: when it fires, who receives it, its payload and an example.

Source: https://dashboard.supergood.ai/api-reference/webhook-events

Each event arrives as a `POST` of the [event object](webhooks.md#the-event-object) to the URL of every subscription that takes it. Its type’s own fields are in `data`, listed under each type below.

## run.failed

An integration or authentication run finished with a failure.

A run moves into `FAILED`, `FAILED_CRASHED` or `VALIDATION_FAILED`. It fires once per transition, whichever part of Supergood ended the run: the worker that ran it, the queue reaper that found it lost, or a request that could not be queued. A run that a later write moves from one failed status to another fires again, with the earlier status in `previous_status`.

Cancellations are not failures and do not fire this event. A run whose callback could not be delivered fires [run.delivery_failed](#rundelivery_failed) instead.

### Who receives it

Subscriptions for your whole organization, for the integration’s project, and for the integration itself. Name `run.failed` in a subscription’s `events`, or use `"*"`. See [Webhook subscriptions](webhooks.md#subscriptions).

### Payload

The event’s `data` has these fields. Every event also has the [common fields](webhooks.md#the-event-object): `id`, `type`, `created_at` and its scope.

| Field | Type | Description |
| --- | --- | --- |
| `run_id` | string | The integration run, as `integrationRunId` elsewhere in the API. |
| `run_kind` | string or null | How the run was started: `sync`, `async`, `auth`, `async-auth` and so on. Null for a run recorded before it was created. |
| `previous_status` | string or null | The status the run left, usually `PENDING`. Null when the run was recorded already finished. |
| `run_start` | string or null | When the run started. |
| `run_end` | string or null | When the run finished. |
| `status` | `FAILED`, `FAILED_CRASHED`, `VALIDATION_FAILED` | The failed status. |
| `failure_class` | string or null | The class of the failure, the same value as `errorJson.name` on the run. Null when none was recorded. |

Fields can be added to `data` later, never removed or changed. Ignore fields you don’t know.

### Example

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

## run.succeeded

An integration or authentication run completed.

A run moves into `COMPLETE`. A run first marked failed by the reaper and then completed by its worker fires this event after [run.failed](#runfailed), with the failed status in `previous_status`.

This is the busiest event type, so a subscription gets it only by naming it: `"*"` does not include it. The payload has no result; read it from the run or your callback.

### Who receives it

Subscriptions for your whole organization, for the integration’s project, and for the integration itself. This type is opt-in: `"*"` does not include it, so name `run.succeeded` in a subscription’s `events` to receive it. See [Webhook subscriptions](webhooks.md#subscriptions).

### Payload

The event’s `data` has these fields. Every event also has the [common fields](webhooks.md#the-event-object): `id`, `type`, `created_at` and its scope.

| Field | Type | Description |
| --- | --- | --- |
| `run_id` | string | The integration run, as `integrationRunId` elsewhere in the API. |
| `run_kind` | string or null | How the run was started: `sync`, `async`, `auth`, `async-auth` and so on. Null for a run recorded before it was created. |
| `previous_status` | string or null | The status the run left, usually `PENDING`. Null when the run was recorded already finished. |
| `run_start` | string or null | When the run started. |
| `run_end` | string or null | When the run finished. |
| `status` | `COMPLETE` | Always `COMPLETE`. |

Fields can be added to `data` later, never removed or changed. Ignore fields you don’t know.

### Example

```json
{
  "id": "evt_0193f1a2b3c4d5e6f708192a3b4c5d6e",
  "type": "run.succeeded",
  "created_at": "2026-10-19T18:27:01.311Z",
  "organization_id": "4b0e8a2c-9d1f-4e3a-8b5c-6d7e8f9a0b1c",
  "project_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "integration_id": "c3d4e5f6-a7b8-4c9d-8e0f-1a2b3c4d5e6f",
  "data": {
    "run_id": "2b8d43a1-5f0e-4e57-9d3c-0c1d6f6b9a10",
    "run_kind": "sync",
    "previous_status": "PENDING",
    "status": "COMPLETE",
    "run_start": "2026-10-19T18:22:01.004Z",
    "run_end": "2026-10-19T18:22:04.870Z"
  }
}
```

## run.delivery_failed

A run finished but Supergood could not deliver its result to the callback URL.

An async run’s callback could not be delivered: every retry failed, or the receiving URL refused it for good. The run itself has its own outcome in `status`, often `COMPLETE`: fetch its result before running it again.

Where callbacks are retried, `attempts` counts them and `delivery_id` names the delivery to replay. A run recorded only as `WEBHOOK_FAILED` after a single attempt has `attempts: 1` and no `delivery_id`.

### Who receives it

Subscriptions for your whole organization, for the integration’s project, and for the integration itself. Name `run.delivery_failed` in a subscription’s `events`, or use `"*"`. See [Webhook subscriptions](webhooks.md#subscriptions).

### Payload

The event’s `data` has these fields. Every event also has the [common fields](webhooks.md#the-event-object): `id`, `type`, `created_at` and its scope.

| Field | Type | Description |
| --- | --- | --- |
| `run_id` | string | The integration run, as `integrationRunId` elsewhere in the API. |
| `run_kind` | string or null | How the run was started: `sync`, `async`, `auth`, `async-auth` and so on. Null for a run recorded before it was created. |
| `status` | string or null | The run’s own status, such as `COMPLETE` or `FAILED`. `WEBHOOK_FAILED` where the run was recorded as failed because of its callback. |
| `attempts` | integer or null | How many times the callback was sent. |
| `last_error` | string or null | Why the last attempt failed, such as an HTTP status or a timeout. |
| `delivery_id` | string or null | The delivery (`whd_…`) in the webhook delivery log, when there is one. |
| `run_end` | string or null | When the run finished. |

Fields can be added to `data` later, never removed or changed. Ignore fields you don’t know.

### Example

```json
{
  "id": "evt_0193f1a2b3c4d5e6f708192a3b4c5d6e",
  "type": "run.delivery_failed",
  "created_at": "2026-10-19T18:27:01.311Z",
  "organization_id": "4b0e8a2c-9d1f-4e3a-8b5c-6d7e8f9a0b1c",
  "project_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "integration_id": "c3d4e5f6-a7b8-4c9d-8e0f-1a2b3c4d5e6f",
  "data": {
    "run_id": "5c1f2e77-0d0b-4f8e-8b0c-6f3a9e2d1c44",
    "run_kind": "async",
    "status": "COMPLETE",
    "attempts": 8,
    "last_error": "HTTP 503",
    "delivery_id": "whd_7c2m9k4q1x8h3v5b6n0p",
    "run_end": "2026-10-19T18:24:03.512Z"
  }
}
```

## run.mfa_required

An authentication run is waiting for a verification code or magic link that you can submit.

An async authentication run reaches a sign-in step that needs a one-time code, an authenticator code or a magic link, and opens a challenge for it. Submit the value before `expires_at` with **POST** `https://api.supergood.ai/run-status/{run_id}/mfa/{challenge_id}`, as described in [Respond to an MFA challenge](run-integrations.md#respond-to-an-mfa-challenge-from-your-side). Where Supergood receives the message itself, the run can also continue without you: whichever value arrives first wins.

### Who receives it

Subscriptions for your whole organization, for the integration’s project, and for the integration itself. Name `run.mfa_required` in a subscription’s `events`, or use `"*"`. See [Webhook subscriptions](webhooks.md#subscriptions).

### Payload

The event’s `data` has these fields. Every event also has the [common fields](webhooks.md#the-event-object): `id`, `type`, `created_at` and its scope.

| Field | Type | Description |
| --- | --- | --- |
| `run_id` | string | The authentication run that is waiting. |
| `challenge_id` | string | The challenge to answer (`mfa_<uuid>`). |
| `value_type` | `code`, `magic_link`, `totp_code` | What the run is waiting for. |
| `requested_at` | string | When the challenge opened. |
| `expires_at` | string | The last moment a submitted value is accepted. |

Fields can be added to `data` later, never removed or changed. Ignore fields you don’t know.

### Example

```json
{
  "id": "evt_0193f1a2b3c4d5e6f708192a3b4c5d6e",
  "type": "run.mfa_required",
  "created_at": "2026-10-19T18:27:01.311Z",
  "organization_id": "4b0e8a2c-9d1f-4e3a-8b5c-6d7e8f9a0b1c",
  "project_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "integration_id": "c3d4e5f6-a7b8-4c9d-8e0f-1a2b3c4d5e6f",
  "data": {
    "run_id": "9a7c0d52-38f1-4a8e-b0a6-2f4d5e6c7b81",
    "challenge_id": "mfa_4f2c8a1e-6b3d-4e7a-9c05-1d8e2f6a7b30",
    "value_type": "code",
    "requested_at": "2026-10-19T18:22:10.000Z",
    "expires_at": "2026-10-19T18:27:10.000Z"
  }
}
```

## service_account.reauth_required

A service account can no longer be used until it signs in again.

A service account’s connection status moves to `needs_auth` or `locked`: its saved session expired, went missing or was refused and Supergood could not sign it back in on its own, a sign-in was rejected, or the vendor locked the account. It fires once per change of status, not once per failed run. Until the account signs in again, runs that use it fail with `401`.

Start an authentication run for the account to sign it in again, as described in [Integration Auth](run-integrations.md). `external_user_id` is the id you gave the account, so you can tell the right person.

### Who receives it

Subscriptions for your whole organization and for the project. A subscription scoped to one integration does not receive it. Name `service_account.reauth_required` in a subscription’s `events`, or use `"*"`. See [Webhook subscriptions](webhooks.md#subscriptions).

### Payload

The event’s `data` has these fields. Every event also has the [common fields](webhooks.md#the-event-object): `id`, `type`, `created_at` and its scope.

| Field | Type | Description |
| --- | --- | --- |
| `service_account_id` | string | The service account. |
| `external_user_id` | string or null | Your own id for the account’s user, when you set one. |
| `status` | `needs_auth`, `locked` | The account’s new connection status. |
| `reason` | string | Why, as a code: `session_expired`, `session_missing`, `egress_changed`, `credentials_rejected`, `mfa_not_completed`, `auto_reauth_failed`, `vault_misconfigured` or `account_locked`. New codes can be added. |
| `previous_status` | string or null | The status before, such as `authenticated`. |
| `previous_reason` | string or null | The reason before. |

Fields can be added to `data` later, never removed or changed. Ignore fields you don’t know.

### Example

```json
{
  "id": "evt_0193f1a2b3c4d5e6f708192a3b4c5d6e",
  "type": "service_account.reauth_required",
  "created_at": "2026-10-19T18:27:01.311Z",
  "organization_id": "4b0e8a2c-9d1f-4e3a-8b5c-6d7e8f9a0b1c",
  "project_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "integration_id": null,
  "data": {
    "service_account_id": "0e5d8c3b-7a2f-4e19-b6d4-8c1a2b3c4d5e",
    "external_user_id": "user_8841",
    "status": "needs_auth",
    "reason": "session_expired",
    "previous_status": "authenticated",
    "previous_reason": "session_valid"
  }
}
```

## integration.version_deployed

A new version of an integration went live.

A change to an integration ships and its version moves, whether Supergood made the change or you published it from the Project Workspace. Runs started after `created_at` use the new version. The event can arrive a few minutes after the deploy.

### Who receives it

Subscriptions for your whole organization, for the integration’s project, and for the integration itself. Name `integration.version_deployed` in a subscription’s `events`, or use `"*"`. See [Webhook subscriptions](webhooks.md#subscriptions).

### Payload

The event’s `data` has these fields. Every event also has the [common fields](webhooks.md#the-event-object): `id`, `type`, `created_at` and its scope.

| Field | Type | Description |
| --- | --- | --- |
| `version` | string | The integration version now live, such as `1.4.0`. |
| `previous_version` | string or null | The version it replaced. Null for a first deploy. |
| `change_type` | `code_update`, `config_change`, `schema_update`, `deployment`, `manual_entry`, `new_integration` | What kind of change shipped. |
| `title` | string | The changelog entry’s title. |
| `changelog_id` | string | The changelog entry that records this deploy. |

Fields can be added to `data` later, never removed or changed. Ignore fields you don’t know.

### Example

```json
{
  "id": "evt_0193f1a2b3c4d5e6f708192a3b4c5d6e",
  "type": "integration.version_deployed",
  "created_at": "2026-10-19T18:27:01.311Z",
  "organization_id": "4b0e8a2c-9d1f-4e3a-8b5c-6d7e8f9a0b1c",
  "project_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "integration_id": "c3d4e5f6-a7b8-4c9d-8e0f-1a2b3c4d5e6f",
  "data": {
    "version": "1.4.0",
    "previous_version": "1.3.2",
    "change_type": "code_update",
    "title": "Handle the new login page",
    "changelog_id": "3c9e1f20-6b7a-4d58-9e0f-1a2b3c4d5e6f"
  }
}
```

## integration.contract_changed

A deploy changed what an integration takes or returns.

A deploy is recorded as a schema change, or moves the integration to a new major version. It arrives alongside [integration.version_deployed](#integrationversion_deployed) for the same deploy. `breaking` is true for a new major version: check your inputs and your parsing of results before relying on the new version.

### Who receives it

Subscriptions for your whole organization, for the integration’s project, and for the integration itself. Name `integration.contract_changed` in a subscription’s `events`, or use `"*"`. See [Webhook subscriptions](webhooks.md#subscriptions).

### Payload

The event’s `data` has these fields. Every event also has the [common fields](webhooks.md#the-event-object): `id`, `type`, `created_at` and its scope.

| Field | Type | Description |
| --- | --- | --- |
| `version` | string or null | The integration version now live, such as `1.4.0`. |
| `previous_version` | string or null | The version it replaced. Null for a first deploy. |
| `change_type` | `code_update`, `config_change`, `schema_update`, `deployment`, `manual_entry`, `new_integration` | What kind of change shipped. |
| `title` | string | The changelog entry’s title. |
| `changelog_id` | string | The changelog entry that records this deploy. |
| `breaking` | boolean | True when the major version changed. |

Fields can be added to `data` later, never removed or changed. Ignore fields you don’t know.

### Example

```json
{
  "id": "evt_0193f1a2b3c4d5e6f708192a3b4c5d6e",
  "type": "integration.contract_changed",
  "created_at": "2026-10-19T18:27:01.311Z",
  "organization_id": "4b0e8a2c-9d1f-4e3a-8b5c-6d7e8f9a0b1c",
  "project_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "integration_id": "c3d4e5f6-a7b8-4c9d-8e0f-1a2b3c4d5e6f",
  "data": {
    "version": "2.0.0",
    "previous_version": "1.4.0",
    "change_type": "schema_update",
    "title": "Return invoices as a list",
    "changelog_id": "8d2a4b6c-1e3f-4a5b-9c7d-0e1f2a3b4c5d",
    "breaking": true
  }
}
```

## integration.degraded

An integration started failing more often than usual.

Supergood’s health check, which looks at your integrations about every 15 minutes, finds an integration `degraded` or `broken` where it last found another status: `healthy`, `fixing`, or the other of the two. `broken` is the worse, and `failure_rate` over `window_minutes` says how bad it is. You hear [integration.recovered](#integrationrecovered) when it is healthy again.

Each look is compared with the one before it, starting with the first look after your organization subscribes: an integration that is already degraded then is announced once it changes. The check looks at the integrations that ran in the last 48 hours and at the ones it last found unhealthy.

### Who receives it

Subscriptions for your whole organization, for the integration’s project, and for the integration itself. Name `integration.degraded` in a subscription’s `events`, or use `"*"`. See [Webhook subscriptions](webhooks.md#subscriptions).

### Payload

The event’s `data` has these fields. Every event also has the [common fields](webhooks.md#the-event-object): `id`, `type`, `created_at` and its scope.

| Field | Type | Description |
| --- | --- | --- |
| `status` | `degraded`, `broken` | The new health status. |
| `previous_status` | `healthy`, `degraded`, `broken`, `fixing` or null | The health status before this change. |
| `failure_rate` | number or null | The share of the integration’s runs that failed in the window, from 0 to 1. |
| `window_minutes` | integer or null | The window `failure_rate` covers, in minutes. |

Fields can be added to `data` later, never removed or changed. Ignore fields you don’t know.

### Example

```json
{
  "id": "evt_0193f1a2b3c4d5e6f708192a3b4c5d6e",
  "type": "integration.degraded",
  "created_at": "2026-10-19T18:27:01.311Z",
  "organization_id": "4b0e8a2c-9d1f-4e3a-8b5c-6d7e8f9a0b1c",
  "project_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "integration_id": "c3d4e5f6-a7b8-4c9d-8e0f-1a2b3c4d5e6f",
  "data": {
    "status": "degraded",
    "previous_status": "healthy",
    "failure_rate": 0.34,
    "window_minutes": 1440
  }
}
```

## integration.recovered

An integration that was degraded or broken is healthy again.

The health check finds an integration `healthy` again after it sent [integration.degraded](#integrationdegraded) for it. `previous_status` is what the check found the time before, which can be `fixing`: still failing, with a fix open.

### Who receives it

Subscriptions for your whole organization, for the integration’s project, and for the integration itself. Name `integration.recovered` in a subscription’s `events`, or use `"*"`. See [Webhook subscriptions](webhooks.md#subscriptions).

### Payload

The event’s `data` has these fields. Every event also has the [common fields](webhooks.md#the-event-object): `id`, `type`, `created_at` and its scope.

| Field | Type | Description |
| --- | --- | --- |
| `status` | `healthy` | Always `healthy`. |
| `previous_status` | `healthy`, `degraded`, `broken`, `fixing` or null | The health status before this change. |
| `failure_rate` | number or null | The share of the integration’s runs that failed in the window, from 0 to 1. |
| `window_minutes` | integer or null | The window `failure_rate` covers, in minutes. |

Fields can be added to `data` later, never removed or changed. Ignore fields you don’t know.

### Example

```json
{
  "id": "evt_0193f1a2b3c4d5e6f708192a3b4c5d6e",
  "type": "integration.recovered",
  "created_at": "2026-10-19T18:27:01.311Z",
  "organization_id": "4b0e8a2c-9d1f-4e3a-8b5c-6d7e8f9a0b1c",
  "project_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "integration_id": "c3d4e5f6-a7b8-4c9d-8e0f-1a2b3c4d5e6f",
  "data": {
    "status": "healthy",
    "previous_status": "degraded",
    "failure_rate": 0.02,
    "window_minutes": 1440
  }
}
```

## integration_request.updated

An integration you asked Supergood to build changed status.

A request moves between `received`, `scoping`, `building`, `testing`, `live` and `blocked`, or its `reasons` change while its status stays the same, such as a blocked request that now needs something else. At `live`, `integration_ids` lists the integrations you can run. At `blocked`, `reasons` says what Supergood needs from you, such as a sample account.

### Who receives it

Subscriptions for your whole organization and for the project. A subscription scoped to one integration does not receive it. Name `integration_request.updated` in a subscription’s `events`, or use `"*"`. See [Webhook subscriptions](webhooks.md#subscriptions).

### Payload

The event’s `data` has these fields. Every event also has the [common fields](webhooks.md#the-event-object): `id`, `type`, `created_at` and its scope.

| Field | Type | Description |
| --- | --- | --- |
| `integration_request_id` | string | The request. |
| `status` | `received`, `scoping`, `building`, `testing`, `live`, `blocked` | The new status. |
| `previous_status` | `received`, `scoping`, `building`, `testing`, `live`, `blocked` or null | The status before: the same as `status` when only `reasons` changed, and null for a new request. |
| `reasons` | array of strings | Why the request is in this status, most useful at `blocked`. Often empty. |
| `integration_ids` | array of strings | The integrations built for the request so far. |

Fields can be added to `data` later, never removed or changed. Ignore fields you don’t know.

### Example

```json
{
  "id": "evt_0193f1a2b3c4d5e6f708192a3b4c5d6e",
  "type": "integration_request.updated",
  "created_at": "2026-10-19T18:27:01.311Z",
  "organization_id": "4b0e8a2c-9d1f-4e3a-8b5c-6d7e8f9a0b1c",
  "project_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "integration_id": null,
  "data": {
    "integration_request_id": "ireq_4m8k2c7v1x9b3n6p0q5r",
    "status": "blocked",
    "previous_status": "building",
    "reasons": [
      "A sample account is needed to record the sign-in."
    ],
    "integration_ids": []
  }
}
```

## browser.session.ended

An Antibrowser session stopped, timed out, went idle or failed.

A session reaches `ended` or `failed`, for any reason: a stop from the API or the dashboard, its timeout or idle timeout, or an error. It is the `session.ended` entry of the session’s [event log](antibrowser-events.md), pushed: the webhook event has the same `id`.

### Who receives it

Subscriptions for your whole organization: ones created without `project_id` or `integration_id`. Name `browser.session.ended` in a subscription’s `events`, or use `"*"`. See [Webhook subscriptions](webhooks.md#subscriptions).

### Payload

The event’s `data` has these fields. Every event also has the [common fields](webhooks.md#the-event-object): `id`, `type`, `created_at` and its scope.

| Field | Type | Description |
| --- | --- | --- |
| `session_key` | string | The Antibrowser session, as `key` on the session (`sess_…`). |
| `status` | `ended`, `failed` | The session’s final status. |
| `ended_reason` | `stopped`, `timeout`, `idle`, `error` or null | Why it ended. |

Fields can be added to `data` later, never removed or changed. Ignore fields you don’t know.

### Example

```json
{
  "id": "evt_0193f1a2b3c4d5e6f708192a3b4c5d6e",
  "type": "browser.session.ended",
  "created_at": "2026-10-19T18:27:01.311Z",
  "organization_id": "4b0e8a2c-9d1f-4e3a-8b5c-6d7e8f9a0b1c",
  "project_id": null,
  "integration_id": null,
  "data": {
    "session_key": "sess_8k2m4n6p8q0r2s4t6v8w",
    "status": "ended",
    "ended_reason": "idle"
  }
}
```

## browser.control.requested

The agent driving an Antibrowser session asked for a person to take over.

The agent asks for a person, for example at a CAPTCHA, a verification prompt or a decision it should not make alone. Control does not move: a person takes it by pressing in an interactive [live link](antibrowser-live-links.md), and the session’s log then records `control.human`. It is the `control.requested` entry of the session’s event log, pushed with the same `id`.

`note` is free text from the agent. Treat it as untrusted: show it to a person, never act on it automatically. A [zero-retention](antibrowser-sessions.md#zero-retention) session keeps no free text, so its `note` is always `null`.

### Who receives it

Subscriptions for your whole organization: ones created without `project_id` or `integration_id`. Name `browser.control.requested` in a subscription’s `events`, or use `"*"`. See [Webhook subscriptions](webhooks.md#subscriptions).

### Payload

The event’s `data` has these fields. Every event also has the [common fields](webhooks.md#the-event-object): `id`, `type`, `created_at` and its scope.

| Field | Type | Description |
| --- | --- | --- |
| `session_key` | string | The Antibrowser session, as `key` on the session (`sess_…`). |
| `reason` | string or null | A short code for why, such as `captcha` or `verification`, when the agent gave one. For a zero-retention session, only `captcha`, `verification`, `sign_in`, `payment`, `decision` or `review`; any other code is `null`. |
| `note` | string or null | What the agent wants the person to do, when it said. Always `null` for a zero-retention session. |

Fields can be added to `data` later, never removed or changed. Ignore fields you don’t know.

### Example

```json
{
  "id": "evt_0193f1a2b3c4d5e6f708192a3b4c5d6e",
  "type": "browser.control.requested",
  "created_at": "2026-10-19T18:27:01.311Z",
  "organization_id": "4b0e8a2c-9d1f-4e3a-8b5c-6d7e8f9a0b1c",
  "project_id": null,
  "integration_id": null,
  "data": {
    "session_key": "sess_8k2m4n6p8q0r2s4t6v8w",
    "reason": "verification",
    "note": "The site sent a code to the account owner’s phone."
  }
}
```

## browser.recording.ready

An Antibrowser session’s recording can be downloaded.

The session’s MP4 is stored, after the session ends. `partial` means the recording has gaps, for example where the browser restarted. Get the file with **GET** `/v1/sessions/{session_key}/recording`, as described in [Recordings](antibrowser-recordings.md). It is the `recording.ready` entry of the session’s event log, pushed with the same `id`.

### Who receives it

Subscriptions for your whole organization: ones created without `project_id` or `integration_id`. Name `browser.recording.ready` in a subscription’s `events`, or use `"*"`. See [Webhook subscriptions](webhooks.md#subscriptions).

### Payload

The event’s `data` has these fields. Every event also has the [common fields](webhooks.md#the-event-object): `id`, `type`, `created_at` and its scope.

| Field | Type | Description |
| --- | --- | --- |
| `session_key` | string | The Antibrowser session, as `key` on the session (`sess_…`). |
| `status` | `ready`, `partial` | Whether the recording covers the whole session. |
| `bytes` | integer or null | The MP4’s size. |

Fields can be added to `data` later, never removed or changed. Ignore fields you don’t know.

### Example

```json
{
  "id": "evt_0193f1a2b3c4d5e6f708192a3b4c5d6e",
  "type": "browser.recording.ready",
  "created_at": "2026-10-19T18:27:01.311Z",
  "organization_id": "4b0e8a2c-9d1f-4e3a-8b5c-6d7e8f9a0b1c",
  "project_id": null,
  "integration_id": null,
  "data": {
    "session_key": "sess_8k2m4n6p8q0r2s4t6v8w",
    "status": "ready",
    "bytes": 48211337
  }
}
```

## workflow.run.completed

A Workflow Agents run finished, however it ended.

A workflow run started by a webhook trigger, a schedule, the API or the dashboard reaches `COMPLETE`, `FAILED`, `CANCELED` or `SKIPPED`. Dry runs from the editor do not fire it. `workflow_run_id` is the `taskRunId` a webhook trigger answered with.

### Who receives it

Subscriptions for your whole organization: ones created without `project_id` or `integration_id`. Name `workflow.run.completed` in a subscription’s `events`, or use `"*"`. See [Webhook subscriptions](webhooks.md#subscriptions).

### Payload

The event’s `data` has these fields. Every event also has the [common fields](webhooks.md#the-event-object): `id`, `type`, `created_at` and its scope.

| Field | Type | Description |
| --- | --- | --- |
| `workflow_run_id` | string | The run, as `taskRunId` in a webhook trigger’s response. |
| `workflow_id` | string | The workflow that ran. |
| `status` | `COMPLETE`, `FAILED`, `CANCELED`, `SKIPPED` | How it ended. |
| `kind` | string | What started it: `trigger`, `schedule`, `api` or `manual`. |
| `environment` | string | `PRODUCTION`, `STAGING` or `DEVELOPMENT`. |
| `failure_class` | string or null | The class of the failure, the same value as `errorJson.name` on the run. Null when none was recorded. |
| `run_start` | string or null | When it started. |
| `run_end` | string or null | When it ended. |

Fields can be added to `data` later, never removed or changed. Ignore fields you don’t know.

### Example

```json
{
  "id": "evt_0193f1a2b3c4d5e6f708192a3b4c5d6e",
  "type": "workflow.run.completed",
  "created_at": "2026-10-19T18:27:01.311Z",
  "organization_id": "4b0e8a2c-9d1f-4e3a-8b5c-6d7e8f9a0b1c",
  "project_id": null,
  "integration_id": null,
  "data": {
    "workflow_run_id": "1d2e3f4a-5b6c-4d7e-8f90-a1b2c3d4e5f6",
    "workflow_id": "6f5e4d3c-2b1a-4098-8f7e-6d5c4b3a2910",
    "status": "COMPLETE",
    "kind": "trigger",
    "environment": "PRODUCTION",
    "failure_class": null,
    "run_start": "2026-10-19T18:22:01.004Z",
    "run_end": "2026-10-19T18:23:12.640Z"
  }
}
```

## Related documentation

- [Webhooks](webhooks.md): how delivery works and every event type
- [Webhook subscriptions](webhooks.md#subscriptions): subscribe, list and delete
