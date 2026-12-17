# Runs API

> Read any run by ID, list your runs with filters, and branch on a stable status and failure contract.

Source: https://dashboard.supergood.ai/api-reference/runs

Every request that executes an integration creates a run: sync, async, authentication, async authentication, validation, and each item of a bulk request. The Runs API reads them all the same way. Use it to poll a run you started, to find runs that failed and why, and to decide whether a failed run is safe to retry.

| Endpoint | Returns |
| --- | --- |
| `GET https://api.supergood.ai/v1/runs/{integrationRunId}` | One run, with its redacted input and result and its callback deliveries |
| `GET https://api.supergood.ai/v1/runs` | Your runs, newest first, with filters and a cursor |

## Authentication and access

Send your organization's **Basic Auth Token** from [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys), as on every other endpoint ([Quickstart](credentials.md#create-an-api-key)).

- An organization API key sees every run of the organization's integrations.
- A [service account](service-accounts.md) key sees only the runs started as its own service account, on integrations in that account's platform. A run counts as the account's when it was recorded under the account's ID, or under the account's current email if no other account in the project has that email and the run was created at or after the time the account took it. A run started with the account's phone number does not, because a phone number can be shared with another account or reassigned to one.

Runs started with a service account's own key, or through an MCP connection that acts as the account (such as `/mcp/sa`, `/mcp?service_account=`, or a connection approved with **Run as**), are recorded under its ID, so they stay the account's when its email changes. A run started with an organization credential is recorded under the `serviceAccount` value it sent. If that value was the account's email, the run counts only if it was created at or after the time the account took the email: its creation if it has had the email since then, otherwise the change that gave it the email. An email that passes from one account to another therefore does not bring the earlier account's runs with it, and runs recorded under an email the account has since replaced stop counting.

A run that your key cannot see answers `404`, exactly like a run that does not exist.

## The run contract

Four fields describe how a run ended. They are the contract: their values and meanings change only with a new API version.

| Field | Type | Meaning |
| --- | --- | --- |
| `status` | string | Where the run is, one of the seven statuses below |
| `failure_class` | string or `null` | Why a run that did not complete stopped; `null` while it is pending and once it is complete |
| `retryable` | boolean | `true` only when sending the same request again is safe and may succeed |
| `side_effect_committed` | boolean or `null` | Whether the integration may have changed anything in the platform |

### Status

| Status | Meaning |
| --- | --- |
| `pending` | Waiting for a worker, running, or waiting for an MFA code |
| `complete` | Finished successfully |
| `failed` | The integration ran and returned an error, or a check before it ran failed |
| `failed_crashed` | Supergood stopped the run: it never started, timed out, lost its worker, or hit an unexpected error |
| `validation_failed` | The request body did not match the integration's input schema, so nothing ran |
| `webhook_failed` | Only on runs from before signed callbacks: the run finished, but delivering its callback failed. A failed delivery no longer changes a run's status; see `GET /v1/webhook_deliveries?run={integrationRunId}` |
| `canceled` | The run was [canceled](#cancel-a-run) |

`pending` is the only status that changes on its own. One exception: a run that Supergood marked `failed_crashed` because its worker stopped responding (`worker_lost` or `timeout`) can still move to `complete` or `failed` if that worker finishes later. Read the run again before acting on a `worker_lost` or `timeout` result that is less than an hour old.

### Failure class

| Failure class | Meaning | Retryable | Side effect committed | What to do |
| --- | --- | --- | --- | --- |
| `not_started` | Supergood stopped before the integration did anything in the platform: no worker picked the run up in time, the queue could not take it, the integration could not be loaded, the saved session could not be checked, or the service account's proxy could not be set up (`reason` `egress_unresolved`: Supergood is alerted and must fix it first) | `true` | `false` | Send the request again |
| `invalid_input` | The request was refused before it ran: the body failed the input schema, it named a service account Supergood could not find, or it sent a login method to `/sync` or `/async`, which runs only through `/auth` | `false` | `false` | Fix the request. `error.details` lists the schema errors |
| `auth_required` | The service account has no saved session, or the saved session no longer works | `false` | `false` | Run the auth integration, then send the request again ([Authentication](run-integrations.md#authentication)) |
| `auth_in_progress` | Another login for the same service account was already running | `true` | `false` | Wait for the other run to finish, then send the request again |
| `browser_profile_busy` | Another run was using the service account's browser profile when this run went to open its browser, or the run could not confirm it held the profile, so the run stopped there without using the browser | `true` | `false` | Wait for the other run to finish, then send the request again |
| `invalid_credentials` | The platform rejected the service account's login | `false` | `true` | Update the service account's credentials. Repeating the login can lock the account |
| `integration_error` | The integration ran and returned an error, for example because the platform refused a request | `false` | `null` | Read `error`. Check the platform before sending the request again |
| `timeout` | The run took longer than its time limit | `false` | `null` | Check the platform before sending the request again |
| `worker_lost` | The worker running the integration stopped responding | `false` | `null` | Read the run again later, then check the platform before sending the request again |
| `crashed` | An unexpected error stopped the run | `false` | `null` | Check the platform before sending the request again, and contact support if it repeats |
| `callback_failed` | Only on runs from before signed callbacks: the run finished, but your `callbackUrl` did not accept the result. A failed delivery now leaves the run alone and shows in the delivery log | `false` | `null` | Read the run's `result` here. For newer runs, check `GET /v1/webhook_deliveries?run={integrationRunId}` |
| `canceled` | The run was canceled | `false` | Depends | `false` when it was canceled before a worker picked it up, otherwise `null` |

### Retrying safely

`side_effect_committed` is `false` when the integration never ran, `true` when it finished (or, for a login, when the attempt reached the platform), and `null` when it is unknown: the integration started and did not finish cleanly, or it is still running.

Retry a failed run automatically only when `retryable` is `true`. It is never `true` unless `side_effect_committed` is `false`, so an automatic retry can never repeat a change in the platform. One case to know: `browser_profile_busy` is decided when the integration opens its browser, not before the integration starts, so an integration that changes the platform before it opens its browser may already have made that change. Every other failure needs a decision: if the integration writes to the platform and `side_effect_committed` is `null`, check whether the change happened before you send the request again.

A retry is a new request and creates a new run with a new ID.

### Explanation

A failed run can also carry `explanation`, Supergood's automated reading of the failure in plain language. It is filled in several minutes after the failure, it can stay `null`, and its wording can change. It is advice for a person, not part of the contract: branch your code on `failure_class`, never on `explanation`. Its `issue_id` and `issue_number` name the [issue](issues.md) the run belongs to, the failure pattern it repeats; both are `null` for a Supergood fault or a one-off failure that clears on the next call. There is no explanation while the issue is being analysed, and none for a failure Supergood could not analyse.

## Get a run

**GET** `https://api.supergood.ai/v1/runs/{integrationRunId}`

`integrationRunId` is the ID every execution request returns: `integrationRunId` from `/async` and `/async-auth`, or the last segment of `_sgRunUrl` in a sync response.

A sync, authentication, or validation request can answer before its run is recorded. A `404` for that run within the first few seconds after the response is safe to retry a couple of times with a short backoff (for example 500 ms, then 1 s) before treating the run as unknown.

```bash
curl "https://api.supergood.ai/v1/runs/7f0c9a4e-4a2c-44e4-a3ff-21191b214b65" \
  -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"
```

```json
{
  "id": "7f0c9a4e-4a2c-44e4-a3ff-21191b214b65",
  "object": "run",
  "kind": "async",
  "auth_mode": null,
  "status": "failed",
  "failure_class": "integration_error",
  "retryable": false,
  "side_effect_committed": null,
  "error": {
    "name": null,
    "message": "Vendor returned 503",
    "reason": null,
    "status_code": 502
  },
  "integration": {
    "id": "0d8c3b9e-5d43-4f5e-9c39-8f4b8b0e6a51",
    "project_id": "c1f8e0a2-7b6d-4a8e-9f3c-2d5e6a7b8c9d",
    "version": "14"
  },
  "service_account": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "bulk_run_id": null,
  "retried_from_run_id": null,
  "attempts": 1,
  "created_at": "2026-10-19T17:02:11.204Z",
  "started_at": "2026-10-19T17:02:11.981Z",
  "ended_at": "2026-10-19T17:02:40.512Z",
  "duration_ms": 28531,
  "updated_at": "2026-10-19T17:02:41.007Z",
  "explanation": null,
  "input": {
    "serviceAccount": "d290f1ee-6c54-4b01-90e6-d701748f0851",
    "startDate": "2026-10-01",
    "callbackUrl": "https://hooks.example.com"
  },
  "result": null,
  "result_truncated": false,
  "callback": {
    "url": "https://hooks.example.com",
    "deliveries": [
      {
        "attempted_at": "2026-10-19T17:02:40.611Z",
        "responded_at": "2026-10-19T17:02:40.802Z",
        "duration_ms": 191,
        "status_code": 200,
        "succeeded": true
      }
    ]
  }
}
```

| Field | Description |
| --- | --- |
| `kind` | How the run started: `sync`, `async`, `auth`, `async_auth`, or `validation`. Each item of a bulk request is an `async` run with `bulk_run_id` set |
| `auth_mode` | For `auth` and `async_auth` runs: `default`, `force`, or `check`. Otherwise `null` |
| `error` | For a run that did not complete: `name` (Supergood's internal name for the failure, for support), `message`, `reason` (set by some authentication failures and by runs that did not start, as in [Callbacks](#authentication-errors)), `status_code` (the HTTP status the integration chose), and for `invalid_input` the schema errors in `details` |
| `integration` | The integration's ID, its platform, and the integration version the run executed |
| `service_account` | The service account the run used, as the request named it (ID, name, email, or phone number). A run started with a key or connection tied to one account shows that account's ID |
| `created_at`, `started_at`, `ended_at`, `duration_ms` | When the run was created, when a worker started it, and when it ended. `started_at` is the request time for runs that execute immediately |
| `input` | The request the run executed, redacted |
| `result` | The run's result, redacted; `null` until it finishes. When the integration stores one result per fetched page, a list. It can land a moment after the status: a run that is `complete` with `result` `null` and `result_truncated` `false` is worth reading again |
| `result_truncated` | `true` when the result is larger than 1 MB and was left out. The full result went to your callback or sync response; an async run started without a `callbackUrl` has no other copy |
| `callback` | The origin of your `callbackUrl` and each delivery attempt, with the HTTP status your endpoint answered |

### Redaction

`input` and `result` are copies with credentials removed:

- Any field whose name names a credential (password, secret, token, API key, private key, cookie, authorization, PIN, one-time code), in any case and plural or not, has its value replaced with `*REDACTED*`. A few names that say what they are about a credential keep their value: `token_type`, a policy such as `password_policy`, `cookieConsent`, a next or previous page's token such as `nextPageToken`, `secretary`, an error such as `passwordError`, a token count or rate such as `input_tokens`, `token_count`, or `price_per_token` when it is a number or a string of digits (a count's details, such as `completion_tokens_details`, are read field by field; a name such as `text_token` is no count), and a rate limit's token header such as `x-ratelimit-remaining-tokens` or `anthropic-ratelimit-tokens-reset`.
- A name that says something about a credential without holding one keeps its value, such as `auth_method`, `otp_sent`, `pin_required`, or `credential_id`, unless it holds a word that always hides its value, such as password, secret, token, API key, cookie, authorization, or session ID. A name whose only credential word is `auth`, `pin`, `otp`, or `pwd`, such as `auth`, `db_auth`, or `card_pin` (but not `pin` or `otp` alone), has its value replaced unless the value is `true`, `false`, or `null`. In text, its value is replaced only in a pair written without spaces around its `=`, such as `Pwd=...;` or `sms_otp=482913`, or when it is a quoted string assigned with ` = ` or `: `.
- Header objects (`headers`, `responseHeaders`, `requestHeaders`, `rawHeaders`, `setCookie`) are left out entirely.
- A header, form field, or cookie held as an object of its own, such as `{"name": "Cookie", "value": "..."}` in a HAR entry, `{"key": "Authorization", "value": "..."}` in a Postman collection, or a cookie (one with `httpOnly`, `sameSite`, `maxAge`, `hostOnly`, or a `secure` that is true or false), has its `value` replaced when it is a cookie or its name is a credential's or a session cookie's, such as `JSESSIONID` or `connect.sid`, whatever the order of its fields. So does a `[name, value]` pair in a list, as `Array.from(headers)` gives.
- Text in `input` and `result`, an object's keys included, such as a platform's response kept as a string, has the same credentials in it replaced, as `error.message` does.
- `callbackUrl` is cut to its origin, because signed URLs carry tokens in their path and query.

`error.message` is the first line of the stored error, at most 1,000 characters, with tokens, `key=value` credentials, the content of an XML element named for a credential (such as `<password>`), and the `user:password` of a URL replaced. `error.name` and `error.reason` have the same credentials replaced. The stored request headers and body of a failed platform request never appear.

### Bulk requests

When a bulk request answers with `bulkRunId`, `GET /v1/runs/{bulkRunId}` returns the bulk run itself:

```json
{
  "id": "5b0c2f7e-1a9d-4c3b-8e6f-0a1b2c3d4e5f",
  "object": "bulk_run",
  "kind": "bulk",
  "status": "pending",
  "integration": {
    "id": "0d8c3b9e-5d43-4f5e-9c39-8f4b8b0e6a51",
    "project_id": "c1f8e0a2-7b6d-4a8e-9f3c-2d5e6a7b8c9d"
  },
  "items": { "total": 40, "started": 12, "succeeded": 11, "failed": 1 },
  "stop_on_error": true,
  "stopped_early": false,
  "created_at": "2026-10-19T17:02:11.204Z",
  "started_at": "2026-10-19T17:02:12.010Z",
  "ended_at": null,
  "updated_at": "2026-10-19T17:03:30.118Z"
}
```

Its `status` is `pending`, `complete`, or `canceled`; the outcome of each item is on the item's own run. List the items with `GET /v1/runs?bulk_run_id={bulkRunId}`. A bulk request that answers without `bulkRunId` runs its items as ordinary `async` runs with `bulk_run_id` set to `null`. Bulk runs belong to the organization, so a service account key does not see them.

## List runs

**GET** `https://api.supergood.ai/v1/runs`

Runs come newest first by `created_at`, including runs that are still pending. Every filter is optional, and filters combine with AND. A filter that takes several values takes them comma-separated and matches any of them.

| Parameter | Description |
| --- | --- |
| `integration_id` | Integration IDs |
| `project_id` | Platform IDs |
| `status` | Statuses, for example `pending` to poll in-flight runs |
| `failure_class` | Failure classes, for example `not_started,worker_lost` |
| `service_account` | One service account, by ID, name, email or phone number: the runs recorded under any of those values, which can include runs of another account that shares one. A value several accounts share is refused |
| `bulk_run_id` | One bulk run: its items |
| `since` | RFC 3339 time: runs created at or after it |
| `until` | RFC 3339 time: runs created before it |
| `limit` | Page size, 1 to 100, default 20 |
| `cursor` | `next_cursor` from the previous page |

```bash
curl "https://api.supergood.ai/v1/runs?status=failed,failed_crashed&since=2026-10-19T00:00:00Z&limit=50" \
  -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"
```

```json
{
  "data": [
    {
      "id": "7f0c9a4e-4a2c-44e4-a3ff-21191b214b65",
      "object": "run",
      "kind": "async",
      "auth_mode": null,
      "status": "failed",
      "failure_class": "integration_error",
      "retryable": false,
      "side_effect_committed": null,
      "error": { "name": null, "message": "Vendor returned 503", "reason": null, "status_code": 502 },
      "integration": { "id": "0d8c3b9e-5d43-4f5e-9c39-8f4b8b0e6a51", "project_id": "c1f8e0a2-7b6d-4a8e-9f3c-2d5e6a7b8c9d", "version": "14" },
      "service_account": "d290f1ee-6c54-4b01-90e6-d701748f0851",
      "bulk_run_id": null,
      "retried_from_run_id": null,
      "attempts": 1,
      "created_at": "2026-10-19T17:02:11.204Z",
      "started_at": "2026-10-19T17:02:11.981Z",
      "ended_at": "2026-10-19T17:02:40.512Z",
      "duration_ms": 28531,
      "updated_at": "2026-10-19T17:02:41.007Z"
    }
  ],
  "next_cursor": "MjAyNi0xMC0xOVQxNzowMjoxMS4yMDQwMDBafDdmMGM5YTRlLTRhMmMtNDRlNC1hM2ZmLTIxMTkxYjIxNGI2NQ"
}
```

List entries are the run object without `input`, `result`, `callback`, and `explanation`; read one run for those. Pass `next_cursor` back as `cursor` until it is `null`. A cursor names a position in the list, so runs created after you fetched the first page never shift later pages. The list has no text search; filter by integration, status, account, and time instead, or search runs' text with the `search_runs` tool on the organization MCP server.

To watch in-flight runs, poll `?status=pending` and read each run that leaves the list. Keep polling to a few requests a second at most.

## Errors

Errors use one envelope, the same as the [Antibrowser API](antibrowser-api-overview.md):

```json
{
  "error": {
    "type": "invalid_request",
    "code": "invalid_request",
    "message": "`status` must be one or more of: pending, complete, failed, failed_crashed, validation_failed, webhook_failed, canceled.",
    "param": "status",
    "request_id": "8d1f5b8e-3f0a-4c55-9a1e-2b7c6d9e0f1a"
  }
}
```

| Status | Code | When |
| --- | --- | --- |
| `400` | `invalid_request` | A parameter is not valid; `param` names it |
| `401` | `unauthenticated` | The credentials are missing or wrong, or their service account was deleted |
| `403` | `permission_denied` | The credentials cannot read runs, or a service account key was issued for a different platform than its account's |
| `404` | `not_found` | No run with this ID is visible to your key |
| `429` | `rate_limited` | More than 300 requests a minute with one key, counted with its other `/v1` requests (browser sessions are counted apart); wait `retry_after` seconds |
| `500` | `internal_error` | Something failed on Supergood's side; retry with a delay |

Every response carries an `X-Request-Id` header. Include it when you contact support.

## The run status endpoint

Send a `GET` request to the `runStatusUrl` returned in the acknowledgment. Authenticate with the same Basic Auth token you used to start the run. The request has no body.

```bash
curl -X GET "https://api.supergood.ai/run-status/7f0c9a4e-4a2c-44e4-a3ff-21191b214b65"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"
```

An existing run returns `200` even when the run itself has failed:

```json
{
  "integrationRunId": "7f0c9a4e-4a2c-44e4-a3ff-21191b214b65",
  "status": "Pending",
  "mfa": null,
  "error": null,
  "errorJson": null,
  "errorExplanation": null
}
```

Use `status` to decide whether to continue polling:

| Status | Meaning | Action |
| --- | --- | --- |
| `Pending` | The run is still active or waiting for an MFA response | Continue polling |
| `Complete` | The run finished successfully | Stop polling |
| `Failed` | Execution failed or the run was canceled. A callback that cannot be delivered never changes the run's status | Stop polling and inspect the error fields and dashboard API Log |

Poll every few seconds, back off for longer-running runs, and avoid overlapping status requests.

`mfa` is normally `null`. For an async-auth run that needs a customer-provided MFA value, it contains the active challenge described in [Integration authentication](run-integrations.md#respond-to-an-mfa-challenge-from-your-side).

`error`, `errorJson`, and `errorExplanation` are normally `null`, but may contain diagnostic details for a failed run. This endpoint does not return the integration result or trigger another callback attempt. For runs that reach delivery, the result is sent separately to `callbackUrl`.

Other responses include:

| Status | Meaning |
| --- | --- |
| `400` | When the integration run ID is not a valid UUID. |
| `401` | When the Basic authentication header is missing or invalid. |
| `404` | When the run ID is unknown to your organization. Note the retry guidance below. |
| `500` | For an internal platform error. |

> **Warning: A 404 in the first few seconds is not final**
>
> A `404` received within the first few seconds after the async or auth response is safe to retry a couple of times with a short backoff (for example 500 ms, then 1 s) before treating the run as unknown. Do not re-submit the original async or auth request while a run may still be pending: a second auth attempt for the same integration fails with `Auth run already in progress`, and a second async request starts a duplicate run.

`GET /run-status/{integrationRunId}` keeps its response fields for existing clients: `status` stays `Pending`, `Complete`, or `Failed`, and `error`, `errorJson`, `errorExplanation`, and `mfa` keep their names and shapes. `error` is the run's stored error, every line of it, up to 1.5 MiB, and `errorExplanation` keeps its `details`, as before, with tokens, `key=value` credentials, and the `user:password` of a URL replaced in both. `errorJson` and the explanation's raw result (`details.rawResult`) keep their fields, with credential fields and the same credentials in their text replaced, as in a run's `result`; a page's cursor in either, such as `pageToken` or `NextContinuationToken`, keeps its value, as before. One response reads at most 2 MiB of this text in all, in this order: `error`; the text of `errorExplanation` (its `summary`, `reason`, `errorType`, and its details' `explanation`, `notes`, `meta`, and `rawError`, which comes back as `error` does, at no cost, when it is a copy of the error); then `errorJson`; then `details.rawResult`. The text that reaches 2 MiB is cut between words and ends in `…`, and each text after it is `…`. It now answers for every kind of run, and adds `run`: the run object above, without `input`, `result`, `callback`, and `explanation`. New code should use `GET /v1/runs/{integrationRunId}`.

The MCP run tools (`get_run_status`, `list_integration_runs`, `search_runs`, and `get_run_explanation`) return a run's error and explanation as Supergood stored them, without these replacements.

### Cancel an active run

Use your organization's Basic Auth Token to [cancel the run](#cancel-a-run) with `POST /run-status/{integrationRunId}/terminate`. This works for authentication runs waiting for MFA as well as data integrations.

After cancellation, status polling returns `Failed` with `errorJson.name: "RunCanceledError"`. Do not wait for a callback to confirm cancellation; callbacks that have not started are skipped. Requests already sent may still finish.

### Authentication errors

For some `/async-auth` failures, `errorJson` includes a `message` describing the problem and a `reason` your application can use to handle it. The error callback includes the same reason in its `reason` field. Other runs report their own error format, with one exception: a `/sync`, `/async` or `/auth` run whose saved-session check could not reach the platform through the account's proxy stores the same shape, `{ message, reason: "cached_auth_failed", code }`, and its `/async` error callback carries the message in `SupergoodError`. So does any run made as a service account whose proxy Supergood could not set up: it stores `{ message, reason: "egress_unresolved", code: "EGRESS_UNRESOLVED", cause }`, where `cause` is an internal word for Supergood support. A `/sync` or `/auth` call gets that message with HTTP 503; an `/async` call gets it in its error callback's `SupergoodError`, and an `/async-auth` call in its error callback's `error`, with the same `reason`, `code` and `cause`.

| Reason | Meaning |
| --- | --- |
| `integration_load_failed` | Supergood could not start the authentication integration |
| `service_account_resolution_failed` | Supergood could not find or use the service account in your request |
| `cached_auth_failed` | Supergood could not check or reuse the account's saved session |
| `egress_unresolved` | Supergood could not set up the service account's proxy, so the run did not start and nothing was sent to the site. Supergood is alerted; retrying is safe once it is fixed |
| `auth_in_progress` | Another authentication request for this account is already running |
| `browser_profile_busy` | Another run is using this account's browser profile, or the run could not confirm it holds it; `code` is `BROWSER_PROFILE_BUSY` |
| `auth_token_rejected` | The session token in your request cannot be used by this integration. Authenticate without it, or with `serviceAccount` if the session belongs to a service account |
| `auth_token_check_failed` | Supergood could not check the session behind the session token in your request. The token was not rejected; retry the request |

For `auth_in_progress`, wait for the original request's result or [cancel that run](#cancel-a-run). Allow cleanup to finish before starting another login.

For example, a missing service account returns:

```json
{
  "integrationRunId": "7f0c9a4e-4a2c-44e4-a3ff-21191b214b65",
  "status": "Failed",
  "mfa": null,
  "error": "Service account not found",
  "errorJson": {
    "message": "Service account not found",
    "reason": "service_account_resolution_failed"
  },
  "errorExplanation": null
}
```

Other failures may use a different error format, so read `errorJson` for structured details.

### Browser profile in use

One run at a time uses a service account's browser profile. An `/async` or `/async-auth` run that finds the profile in use by another run, or cannot confirm it holds it, fails: status polling returns `errorJson` with `code: "BROWSER_PROFILE_BUSY"`, and the error callback includes `error` and `code` fields (and `reason: "browser_profile_busy"` for `/async-auth`). The request can be retried once the other run finishes; [`GET /v1/runs/{id}`](runs.md) reports the run with `failure_class: "browser_profile_busy"` and `retryable: true`. A `/sync` or `/auth` request answers the same case with HTTP `409` and `code: "BROWSER_PROFILE_BUSY"` (inside the `error` object for `/sync` integrations that run on Temporal). An integration whose code catches errors and returns its own reports that error instead.

## Debugging runs

When an integration fails, you can investigate from your own code or from an MCP client. Start from the run ID, read the run's status and error, then look at the requests the integration sent to the platform.

| Question | REST API | Service-account MCP | Organization MCP |
| --- | --- | --- | --- |
| Is my async run finished? | `GET /run-status/{integrationRunId}` | `get_run_status` | |
| What happened in a recent run? | `GET /v1/runs` | `search_runs`, `get_run_status` | `search_runs`, `list_integration_runs` |
| Is the service account signed in? | `/auth` with `authMode=check` (checks with the platform) | `run_auth` with `check` (checks with the platform), `get_auth_status` (the cached session and recorded status only) | `run_auth` with `check`, `get_auth_status` |
| Which requests failed in the platform? | | | `get_run_network_events` |
| Did the integration change recently? | | | `get_version_history` |
| Is my request body valid? | `POST .../validate` | | |

The service-account MCP server is `https://mcp.supergood.ai/mcp/sa`, and the organization MCP server is `https://mcp.supergood.ai/mcp`. [MCP server](mcp-server.md) and [Connect an MCP client with OAuth](mcp-server.md#connect-a-client) show how to connect to them.

### Find the run ID

Every execution creates a run with its own ID.

- **Async and async-auth requests** return `integrationRunId` and `runStatusUrl` in the immediate response. Store both.
- **Sync, auth, and validate requests** add `_sgRunUrl` when the response body is a JSON object. The run ID is the last segment of that URL. Array and string responses do not include it.
- **MCP list tools** return the IDs of recent runs: `search_runs` on both servers, and `list_integration_runs` on the organization server.

### Check an async run

For a run started with `/async` or `/async-auth`, send `GET` to its `runStatusUrl` with your Basic Auth Token. The response reports `Pending`, `Complete`, or `Failed`, with the `error` and `errorJson` fields for a failed run. [Callbacks](#the-run-status-endpoint) documents the full response and its error codes.

`errorExplanation` holds Supergood's analysis of a failed run. It is filled in several minutes after the failure, and it can stay `null`. Its `issueId` and `issueNumber` name the [issue](issues.md) the run belongs to, once its analysis is done; they are `null` for a Supergood fault or a one-off failure that clears on the next call. A failure Supergood could not analyse gets no explanation.

### Read a run over MCP

The run tools return a run's `error` as Supergood stored it. For a failed request to the platform, it can include the headers and body of that request, credentials included. `GET /run-status` returns the same error with tokens, `key=value` credentials, and the `user:password` of a URL replaced.

#### Service-account server

On `/mcp/sa`, the run tools see the runs made with the connection's service account, by the same rule as a service account key on the [Runs API](#authentication-and-access).

| Tool | Arguments | Returns |
| --- | --- | --- |
| `search_runs` | `integrationId`, `status`, `failureClass`, `type`, `durationGtMs`, `durationLtMs`, `bulkRunId`, `since`, `until` (all optional), `limit` (1 to 100, default 25), `cursor` | The account's runs newest first by creation time, the last 7 days unless you pass `since`, with `id`, `integration` (id, name and slug), `status`, `failureClass`, `kind`, `createdAt`, `runStart`, `runEnd`, `durationMs`, `serviceAccount`, `bulkRunId` and `error`, and `next_cursor` for the next page |
| `get_run_status` | `integrationRunId` | One run's `id`, `status`, `kind`, `runStart`, `runEnd`, `error` and `integration`, plus its `results` once it has finished |
| `get_auth_status` | none | Whether the account has a cached session, whether it is valid (false for a purged identity or a changed egress; null with reason `egress_unresolved` when it has a cached session and its proxy settings cannot be used, so its runs are refused until Supergood fixes them; otherwise true inside the validation window and null past it, where only a check with the platform can tell) and why, when it last authenticated, and the account's recorded connection status |
| `run_auth` | `integrationId`, `check: true` | Whether the platform still accepts the cached session (`valid`), without signing in, and the id of the check's run (`integrationRunId`). With no session cached, or one the cached status already shows cannot be used, it answers from the cache (`checked: false`) and makes no run |

`get_run_status` works for every kind of run, including sync runs.

#### Organization server

On `/mcp`, the run tools take an integration ID from `list_projects` or `list_api_specs`.

| Tool | Arguments | Returns |
| --- | --- | --- |
| `search_runs` | As on the service-account server, plus `projectId`, `serviceAccount` and `search` | The organization's runs, as on the service-account server, each with its `arguments` as stored. `search` matches words or whole values in a run's arguments, error and first 50 results (`memberId:A123`, `"john smith"`, `A12*` with 3 characters or more, `-word`, `a OR b`), reaches back 30 days when no `since` is given, and adds `search_horizon`, that earliest time, to the result |
| `list_integration_runs` | `integrationId`, `limit` (1 to 50, default 10) | Recent runs of every kind, newest first, with `id`, `status`, `kind`, `runStart`, `runEnd`, `durationMs`, `error`, and `arguments` |
| `get_run_network_events` | `integrationRunId`, `minStatus` and `maxStatus` (optional), `limit` (1 to 100, default 50) | The HTTP requests the run sent, and `total`, the number that match the filter |
| `get_version_history` | `integrationId`, `limit` (1 to 50, default 20) | The integration's current version and its changelog |

`arguments` is the run's input as stored. For sync and async runs, the input fields the integration marks as sensitive are masked when the run is stored.

#### Run status values

The MCP tools report the run's own status:

| Status | Meaning |
| --- | --- |
| `PENDING` | Waiting to start or running |
| `COMPLETE` | Finished successfully |
| `FAILED` | The integration returned or threw an error |
| `VALIDATION_FAILED` | The request did not match the integration's schema |
| `FAILED_CRASHED` | Supergood stopped the run because of a platform failure, for example a worker that stopped or a run that waited too long to start |
| `WEBHOOK_FAILED` | Only on runs from before signed callbacks: the integration finished, but the callback delivery failed. A failed delivery no longer changes a run's status; see `GET /v1/webhook_deliveries?run={integrationRunId}` |
| `CANCELED` | The run was canceled |

`kind` tells you how the run started, for example `sync`, `async`, `auth`, or `async-auth`.

### See the requests a run sent

`get_run_network_events` lists each HTTP request the integration sent during the run, oldest first. Each event has `method`, `url`, `status`, `durationMs`, `requestedAt`, `respondedAt`, `error`, and `context`.

- Set `minStatus` to `400` to see only the requests the platform rejected.
- `error` summarizes a failed response, using the platform's error message when there is one.
- A `status` of `502` with `error.kind` set to `transport` means no HTTP response arrived, for example because the connection failed.
- Request and response bodies and headers are not returned.

A `401` or `403` from the platform usually means the service account's session or permissions changed. A `429` means the platform is limiting requests. A `5xx` points to the platform itself.

### Recognize an expired session

When a run needs a service-account session that is missing or no longer valid, the response is `401` and its body contains `"Authentication failed, please re-auth"` with a `reason`:

| Reason | Meaning |
| --- | --- |
| `no cached auth` | The account has no stored session |
| `authValidation failed` | The stored session no longer works in the platform |
| `service account egress changed` | The account's proxy or egress settings changed after it signed in |

Run the project's auth integration, then retry the original request if it is safe to repeat. [Authentication](run-integrations.md#authentication) covers `authMode=check` and `authMode=force`. Over MCP, call `get_auth_status` and then `run_auth`. When `get_auth_status` answers `valid: null`, `run_auth` with `check: true` asks the platform whether the session still works without signing in, so the first run does not have to fail to find out.

### A debugging sequence

**Step 1: Get the run ID**

Take it from the async response, from `_sgRunUrl`, or from `search_runs` or `list_integration_runs`.

**Step 2: Read the status and error**

Poll `runStatusUrl` for an async run. Otherwise call `get_run_status` on the service-account server or `list_integration_runs` on the organization server.

**Step 3: Rule out authentication**

If the error says to re-authenticate, run the auth integration. `authMode=check`, or `run_auth` with `check: true` over MCP, checks the session with the platform without signing in; `get_auth_status` reports the cached session and the account's recorded connection status without contacting the platform.

**Step 4: Check the request body**

For `VALIDATION_FAILED` or a `400`, send the same body to the integration's [validate endpoint](run-integrations.md#validate-a-request) to see which fields are wrong.

**Step 5: Find the failing request**

Call `get_run_network_events` with `minStatus` set to `400` to see which request the platform rejected and why.

**Step 6: Look for a recent change**

Call `get_version_history` and compare the changelog dates with the first failure.

To stop a run that is still pending, [cancel it](#cancel-a-run) with `POST /run-status/{integrationRunId}/terminate`.

## Cancel a run

Cancel an in-progress integration or authentication run using its `integrationRunId`. Use this when you no longer need a result or an authentication run is waiting for an MFA code you cannot provide.

**POST** `https://api.supergood.ai/run-status/{integrationRunId}/terminate`

| Parameter | Location | Required | Description |
| --- | --- | --- | --- |
| `integrationRunId` | Path | Yes | The run ID, not an integration ID, service-account ID, or job ID |
| `Authorization` | Header | Yes | `Basic ` followed by your encoded Basic Auth Token |

The request has no body. Cancellation supports sync and async integration runs, authentication runs and checks, and registered sandbox runs whose IDs start with `run_`. An API key in your organization can cancel a run started with another key in the same organization.

```bash
export SUPERGOOD_BASIC_AUTH_TOKEN="paste-your-basic-auth-token"
export INTEGRATION_RUN_ID="7f0c9a4e-4a2c-44e4-a3ff-21191b214b65"

curl --request POST \
  "https://api.supergood.ai/run-status/$INTEGRATION_RUN_ID/terminate" \
  --header "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"
```

```javascript
// Run on your server; keep API credentials out of browser code.
async function cancelRun(integrationRunId) {
  const response = await fetch(
    'https://api.supergood.ai/run-status/' +
      encodeURIComponent(integrationRunId) + '/terminate',
    {
      method: 'POST',
      headers: {
        Authorization: 'Basic ' + process.env.SUPERGOOD_BASIC_AUTH_TOKEN
      }
    }
  );
  const result = await response.json();
  if (!response.ok) {
    throw new Error('Cancellation failed (' + response.status + '): ' + result.error);
  }
  return result;
}
```

### Find the run ID

For `/async` and `/async-auth`, save the `integrationRunId` returned when the request is accepted. If you saved `runStatusUrl`, append `/terminate` to that URL and send a POST request. See [Callbacks](run-integrations.md#run-asynchronously) for the acknowledgment format.

For a run already visible in the dashboard API Log, use the run ID from its detail page. If you need to cancel runs programmatically before they finish, prefer async execution so you receive the run ID immediately. Each retry creates a separate run; cancel the specific run you intend to stop.

In Generate, the **Stop** control on the running test requests cancellation of that test.

### Authentication and access

Use your organization's **Basic Auth Token** from [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys), as described in the [Quickstart](credentials.md#create-an-api-key). This is the same API authorization used to start integrations and poll their status. No administrator credentials or dashboard session are required.

Use your API credentials to cancel your organization's runs.

A successful request returns HTTP `200`:

```json
{
  "integrationRunId": "7f0c9a4e-4a2c-44e4-a3ff-21191b214b65",
  "status": "Canceled",
  "terminationRequested": true,
  "previousState": {
    "status": "PENDING"
  }
}
```

| Field | Meaning |
| --- | --- |
| `integrationRunId` | The run you requested |
| `status` | `Canceled`, `Complete`, or `Failed` after the request |
| `terminationRequested` | `true` when this request changed a pending run to canceled; otherwise `false` |
| `previousState.status` | The run's stored status before this request, such as `PENDING`, `CANCELED`, or `COMPLETE` |

### Repeated requests and finished runs

Repeating the request for a canceled run returns `status: "Canceled"` and `terminationRequested: false`. A completed or failed run keeps its existing state and also returns `terminationRequested: false`. Cancellation never restarts a run.

A run's final status is recorded shortly after its worker finishes. A cancellation accepted in that brief window records the run as canceled and discards the result stored on the run itself. A response or callback you already received is unaffected.

### What to expect after cancellation

#### Sync and auth callers

A pending `/sync` or `/auth` request completes with HTTP `409` and the body `{ "error": "Run canceled by user" }`. A long request may already have sent its status line as `200 OK`, with the header `Supergood-Trailing-Status: body`; when its body is a JSON object, which it always is for a request that sends `Prefer: trailing-status`, it then ends with `"_sgHttpStatus": 409`, which is the status to act on. See [Status of long sync and auth runs](endpoints-and-urls.md#status-of-long-sync-and-auth-runs). Because `/auth` also returns `409` when another login for the same credentials is in progress (`Auth run already in progress for this integration`), distinguish the two by the `error` string. `/sync` and `/auth` also return `409` when another run is using the service account's browser profile (or the run cannot confirm it holds it), with `code: "BROWSER_PROFILE_BUSY"` in the body (inside the `error` object for `/sync` integrations that run on Temporal); tell it apart from a cancellation by the `code` field, and retry once the other run finishes. An integration whose code catches errors and returns its own reports that error instead. Another API key in your organization, or a dashboard user, can cancel a run you started.

#### After the response

The response confirms the cancellation request. Worker shutdown and browser cleanup may still be in progress. Authentication ownership is released after cleanup, so a new login may briefly return `auth_in_progress`; back off rather than repeatedly starting new logins.

For async runs, [status polling](#the-run-status-endpoint) reports cancellation as `status: "Failed"`, with `errorJson.name: "RunCanceledError"` and the message `Run canceled by user`. The termination endpoint uses the distinct `Canceled` status. Status polling is available for async runs; do not use it to poll sandbox or sync runs.

Do not wait for a cancellation callback. A canceled run skips callbacks that have not started; a callback or platform request already sent may still complete.

> **Warning: Cancellation does not undo completed work**
>
> Cancellation cannot roll back changes already made in the target service. Shutdown is cooperative for published integrations, so a worker that is unreachable or running code that cannot be interrupted may not stop immediately. In that case, an authentication lock may remain until its timeout. Check the target service before retrying an operation that could create duplicates.

### Errors and retries

| HTTP status | Meaning | Action |
| --- | --- | --- |
| `400` | Invalid run ID format | Use the exact `integrationRunId` |
| `401` | Missing or invalid API credentials | Check your Basic Auth Token |
| `404` | Run not found | Check the run ID; sandbox run records expire after 24 hours |
| `429` | Too many cancellation requests for this API key | Retry after the `RateLimit` reset with backoff |
| `500` | An internal error while authenticating the request | Retry with backoff; contact support if it persists |
| `503` | Cancellation delivery could not be confirmed | Retry the same run ID with backoff |

A `503` or a lost response does not prove the run is still active: cancellation may already have been recorded. Repeating the same cancellation request is safe. A later response may therefore report `terminationRequested: false` and `status: "Canceled"`.
