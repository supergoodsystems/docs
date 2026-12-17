# Run integrations

> Prepare for production, sign in a service account with the auth integration, then call integrations synchronously or asynchronously.

Source: https://dashboard.supergood.ai/api-reference/run-integrations

Every call to an integration names a service account, and Supergood must be signed in as it first. Run the project's auth integration once; then call its other integrations synchronously, getting the result in the same response, or asynchronously, optionally getting it at your callback URL.

`acme/auth/sign-in` and `acme/orders/get-order` are made-up slugs: yours are built from your own platform, category and integration names, as [Endpoints and URLs](endpoints-and-urls.md) explains. Only the last part of each URL, `/auth`, `/sync` or `/async`, is the same for every integration. Each integration's page in the **Integration API Reference** shows its exact URL and fields.

## Running integrations in production

This section assumes you have made a successful integration call, as in [Get started](../guides/README.md). It covers the Supergood behavior your production caller needs to account for.

### Provision and onboard a service account

Create a dedicated service account in Supergood before creating the platform user. Then add its exact email address as a team user in the platform, use the password saved in Supergood, and give it every permission and data scope required by the integration endpoints you plan to call.

Authentication can succeed even when the account cannot read or modify the records an endpoint needs. Test each endpoint with the actual account role and access scope.

When the platform uses SMS MFA, purchase a phone number on the service account before creating the platform user and provide that number during account setup. Test email or SMS delivery in the account's **MFA Logs** before launch. [Service Accounts](../guides/platform-authentication.md) explains the complete setup order, domains, phone numbers, forwarding, and TOTP secrets.

### Run authentication first

For a project that requires login, run its auth integration before sending data-integration requests. The other integrations in the project reuse the cached session when called with the same service-account identifier. A data-integration request does not run the auth integration for you when the session is invalid: call the auth integration again.

[Authentication](#authentication) covers auth modes, async sign-in, MFA, recovery, and what to do after a password or MFA change.

### Configure execution timeouts

Use sync when your application can keep the request open and the integration can finish within five minutes. Configure the client timeout slightly above five minutes.

Use async when the caller needs an immediate acknowledgment and can optionally receive the result at a callback URL. Store the returned `integrationRunId` with the caller's job record.

[Sync and async calls](#sync-and-async-calls) compares the two contracts.

### Configure async delivery

If you use async execution, account for these guarantees:

- An accepted run does not guarantee a callback.
- Supergood retries a failed delivery up to seven times over about 22 hours, until your receiver answers `2xx`.
- Each attempt times out after 120 seconds.
- Delivery is at least once: the same callback can arrive more than once. Deduplicate on the `X-Supergood-Event-Id` header.
- Callback bodies use the integration-specific response schema.

The callback body does not guarantee that `integrationRunId` will be present. Put your own correlation value in the callback URL and store the run ID from the async acknowledgment.

Callbacks carry a Supergood HMAC signature in the `X-Supergood-Signature` header. Fetch your organization's signing secret and check the signature against the raw body before you trust a callback, as [Verify the signature](callbacks.md#verify-the-signature) shows. Only during an internal outage does Supergood send a callback unsigned, as a single attempt; a receiver that requires a signature rejects it, so poll the run's status when a callback has not arrived.

Read [Callbacks](callbacks.md) for the full delivery contract.

### Handle failures using the documented contract

Each integration's API reference defines its success and error bodies. Do not assume one error schema across integrations.

Interpret the final body using the integration's documented schemas instead of relying only on the status code.

The Platform API does not provide a general idempotency key for integration execution. A repeated write request can repeat its effect in the platform.

For `429`, wait for the reset time in the `RateLimit` header. A `503` identifies a transient platform failure, but the caller must still determine whether repeating the integration operation is safe.

Use [Request validation](#validate-a-request) to check an input against the integration schema without performing the third-party operation. See [Errors and rate limits](errors-and-rate-limits.md) for the shared platform responses.

### Inspect runs

The dashboard API Log shows a run's arguments, result, timing, authentication failures, and callback delivery details when available. Object responses may include `_sgRunUrl`, which opens the corresponding dashboard run directly. To inspect runs from your code or an MCP client instead, see [Debugging runs without the dashboard](runs.md#debugging-runs).

## Authentication

A service account stores the credentials Supergood needs to sign in to a platform. After provisioning the account, your application identifies it with `serviceAccount` instead of sending the password, TOTP secret, or session data on every request. The auth integration creates a cached session, and other integrations in the project use that session when you pass the same account identifier.

If you are setting up the platform user for the first time, read [Service Accounts](../guides/platform-authentication.md) before configuring authentication.

### One auth integration, many data integrations

A typical platform pairs an auth integration with one or more data integrations. Authenticate once with the auth integration, then call the data integrations with the same `serviceAccount`; they reuse the cached session.

```bash
curl -X POST "https://api.supergood.ai/integrations/acme/auth/sign-in/auth"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"   -H "Content-Type: application/json"   -d '{ "serviceAccount": "d290f1ee-6c54-4b01-90e6-d701748f0851" }'

curl -X POST "https://api.supergood.ai/integrations/acme/orders/get-order/sync"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"   -H "Content-Type: application/json"   -d '{ "serviceAccount": "d290f1ee-6c54-4b01-90e6-d701748f0851", "orderId": "12345" }'
```

You never need to construct these URLs yourself: each integration's page in the Integration API Reference shows its exact request URL, ready to copy.

`serviceAccount` can be the account's ID, name, email address or phone number. It must name exactly one account in the platform: a value that several accounts have, such as a shared email address or one account's name that is another's email, is refused. Prefer the ID.

Calls with no `serviceAccount` that pass an `email` argument still run. If several accounts in the platform have that email, Supergood can't tell which one is meant, so the login runs without an account's pinned proxy and may come from a different IP address. Pass `serviceAccount` in that case.

### Respond to an MFA challenge from your side

When an async auth run hits a multi-factor challenge on the platform, the run pauses and waits for the response. If the code or magic link is delivered somewhere only you can see, such as your user's inbox, phone, or authenticator app, submit it through the API while the run is live. This works with or without a service account: when no service account receives the code, the run waits for your submission alone. Runs where Supergood receives the MFA message directly still resolve automatically; whichever source produces the value first wins.

Only async auth takes a submitted value. A blocking `/auth` call that needs a code no service account receives fails at once, with a message pointing to async auth.

#### Detect the challenge

Poll the run's `runStatusUrl` using the authenticated `GET` request described in [Callbacks](runs.md#the-run-status-endpoint). While a challenge is open, the response carries a non-null `mfa` object:

```json
{
  "integrationRunId": "...",
  "status": "Pending",
  "mfa": {
    "type": "code",
    "expiresAt": "2026-07-20T18:25:00.000Z",
    "submitUrl": "https://api.supergood.ai/run-status/<runId>/mfa/<challengeId>",
    "received": false
  }
}
```

`mfa.type` tells you what to send:

- `code` - the numeric code from the message
- `magic_link` - the full sign-in URL from the message
- `totp_code` - the current code from your authenticator app; appears when no TOTP secret is available to the run

`mfa.received` flips to `true` once your submission is accepted and the run is consuming it.

#### Submit the value

POST the value to `mfa.submitUrl` exactly as provided: it is scoped to the currently active challenge, so a stale URL from an earlier poll is rejected rather than silently applied to a newer challenge.

```bash
curl -X POST "<mfa.submitUrl>" \
  -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "value": "928441" }'
```

| Status | Meaning |
| --- | --- |
| `202` | Accepted; resubmitting the same value is idempotent |
| `400` | Malformed value; `totp_code` submissions must be 6-10 digits |
| `409` | The run is not waiting for MFA, the challenge was superseded, or a different value was already accepted: re-poll run-status |
| `410` | The challenge expired (see `mfa.expiresAt`): re-poll for a fresh one |
| `503` | Submission temporarily unavailable: retry with backoff |

> **Warning: Treat run-status as the source of truth**
>
> The submitted value is held only for the live run and is never echoed back or persisted. If your client loses a `202` and a retry returns `409`, the run has already consumed the value; keep polling run-status instead of resubmitting. A challenge stays open for as long as the integration waits for the value (`mfa.expiresAt`), at most 10 minutes.

### Forward MFA messages you receive

MFA and magic-link messages must arrive while the login flow is waiting. Supergood-managed addresses and phone numbers receive them directly.

If the platform sends a code or magic link to an inbox or phone number you control, forward the message to `POST /webhooks/mfa`. See [Forwarding MFA Codes](service-accounts.md#forwarding-mfa-codes) for the request format.

### After a password or MFA change

After changing a password or MFA method in the platform:

1. Update the matching service-account record in Supergood.
2. Run the auth integration with `authMode=force`.
3. Test the integrations that use the account.

Changing a platform credential does not automatically clear the cached Supergood session. Forced authentication replaces it.

### Recommended recovery flow

Data integration calls return an auth failure when the cached session is no longer usable. They do not automatically run the auth integration for you.

1. Call the data integration with the service account.
2. If its documented response reports invalid authentication, call the auth integration again.
3. Retry the original operation only when it is safe to repeat.
4. Use `authMode=check` for monitoring when the auth integration supports validation.

### Stop an authentication run

If you cannot provide the requested MFA value or no longer need the login, [cancel the run](runs.md#cancel-a-run) using its `integrationRunId` and your organization's Basic Auth Token. Send `POST /run-status/{integrationRunId}/terminate` with no body. No administrator credentials are needed.

A pending `/auth` request for that run completes with HTTP `409` and `{ "error": "Run canceled by user" }`; tell it apart from the in-progress `409` by the `error` string. A `409` with `code: "BROWSER_PROFILE_BUSY"` means another run is using the account's browser profile; retry once that run finishes. Allow cleanup to finish before retrying authentication; cancellation does not instantly release a session that is still closing.

## Sync and async calls

Supergood supports synchronous and asynchronous execution. Start with sync when the integration can finish within five minutes and your application can keep the request open. Use async when your application needs an immediate acknowledgment and can receive the result at a callback URL.

### Comparison

| | Sync | Async |
| --- | --- | --- |
| Endpoint | `POST /integrations/acme/orders/get-order/sync` | `POST /integrations/acme/orders/get-order/async` |
| Initial response | The integration result | `{ message, integrationRunId, runStatusUrl }` |
| Result delivery | Same HTTP response | A signed POST to `callbackUrl`, retried for about 22 hours until it is accepted |
| Execution window | Up to five minutes | Intended for work that should not hold a client connection |
| Connection behavior | Held open until the result is ready | Returns after the job is accepted |
| Request limit | 300 per minute | 500 per minute |
| Request body | Up to 2 MB | Up to 2 MB |

Default limits are counted independently by organization, integration, and endpoint tier. A custom integration limit uses one shared execution bucket instead. See [Errors and rate limits](errors-and-rate-limits.md).

### Fields for one mode

An integration's OpenAPI document, copyable from its page in the **Integration API Reference**, can mark fields with two Supergood extensions:

- `x-supergood-mode` marks a field that applies only to sync or async execution.
- `x-supergood-source` describes where a caller should obtain a field value.

### Recommendation

Use sync when you need the result immediately and the integration fits within the five-minute window. Use async when holding a connection is a poor fit for your infrastructure, or when you want the result delivered to a durable receiver.

## Sign in

```bash
curl -X POST "https://api.supergood.ai/integrations/acme/auth/sign-in/auth" \
  -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "serviceAccount": "d290f1ee-6c54-4b01-90e6-d701748f0851"
  }'
```

```json
{ "success": true }
```

### Auth modes

The `authMode` query parameter controls how the auth endpoint uses the cache.

| Mode | Example | Behavior |
| --- | --- | --- |
| Default | `/auth` | Reuse a valid cached session; otherwise perform a fresh login |
| Check | `/auth?authMode=check` | Validate the cached session without logging in |
| Force | `/auth?authMode=force` | Ignore the cached session and perform a fresh login |

Both `check` and `force` require `serviceAccount` in the request body.

#### Default authentication

```bash
curl -X POST "https://api.supergood.ai/integrations/acme/auth/sign-in/auth"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"   -H "Content-Type: application/json"   -d '{ "serviceAccount": "d290f1ee-6c54-4b01-90e6-d701748f0851" }'
```

A successful login returns `{ "success": true }`. The sync auth endpoint has a supported execution window of five minutes.

#### Check the cached session

```bash
curl -X POST "https://api.supergood.ai/integrations/acme/auth/sign-in/auth?authMode=check"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"   -H "Content-Type: application/json"   -d '{ "serviceAccount": "d290f1ee-6c54-4b01-90e6-d701748f0851" }'
```

The response reports whether cached authentication exists and whether the integration's validation routine considers it valid:

- `{ "valid": true, "meta": { ... } }` means the session passed validation.
- `{ "valid": false, ... }` means you should authenticate again.
- `{ "valid": null, "hasAuthValidation": false, ... }` means the auth integration does not provide a validation routine.
- A `400` response with `valid: null` means there is no cached session for the service account.
- A `409` response with `code: "BROWSER_PROFILE_BUSY"` means another run is using the account's browser profile; retry once it finishes.
- A `503` response means Supergood could not run the check, for example because the account's network proxy did not answer. The session was not checked and is kept; retry.

#### Force a fresh login

```bash
curl -X POST "https://api.supergood.ai/integrations/acme/auth/sign-in/auth?authMode=force"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"   -H "Content-Type: application/json"   -d '{ "serviceAccount": "d290f1ee-6c54-4b01-90e6-d701748f0851" }'
```

Use force after changing the account's password or MFA configuration, or when you know the platform has revoked the session. For ordinary recovery from an auth failure, call the auth integration without forcing it. The default mode reuses the session when it is valid and logs in when it is not.

## Sign in asynchronously

Use async auth for login flows that can wait on email, SMS, or another slow challenge.

```bash
curl -X POST "https://api.supergood.ai/integrations/acme/auth/sign-in/async-auth"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"   -H "Content-Type: application/json"   -d '{
    "serviceAccount": "d290f1ee-6c54-4b01-90e6-d701748f0851",
    "callbackUrl": "https://example.com/hooks/supergood-auth?request=abc123"
  }'
```

The endpoint returns an acknowledgment immediately. `callbackUrl` is optional, and an empty string is refused with a `400`. With one, the outcome is delivered there as a signed callback, retried for about 22 hours until your receiver accepts it, as [Callbacks](callbacks.md) describes. Without one, nothing is sent: poll `GET /run-status/{integrationRunId}`, which also shows an MFA challenge while the run waits for a code. Async auth has a 15-minute execution window.

## Run synchronously

A sync request keeps the HTTP connection open until the integration finishes. Use the success and error bodies documented in that integration's API reference to interpret the final payload instead of depending only on the HTTP status.

```bash
curl -X POST "https://api.supergood.ai/integrations/acme/orders/get-order/sync" \
  -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  --max-time 330 \
  -d '{
    "serviceAccount": "d290f1ee-6c54-4b01-90e6-d701748f0851",
    "orderId": "12345"
  }'
```

The response is the integration's result, in the shape its API reference documents.

> **Warning: Allow slightly more than five minutes**
>
> The supported sync execution window is five minutes. Configure the client timeout slightly above that value so connection setup and response transfer do not consume the execution budget. Use async instead if the work should not be tied to an open request.

## Run asynchronously

Async uses the same integration slug and input fields, with an optional `callbackUrl` that receives the result:

```bash
curl -X POST "https://api.supergood.ai/integrations/acme/orders/get-order/async"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"   -H "Content-Type: application/json"   -d '{
    "serviceAccount": "d290f1ee-6c54-4b01-90e6-d701748f0851",
    "orderId": "12345",
    "callbackUrl": "https://example.com/hooks/supergood?request=abc123"
  }'
```

The immediate response identifies the accepted run:

```json
{
  "message": "Integration async job requested",
  "integrationRunId": "7f0c9a4e-4a2c-44e4-a3ff-21191b214b65",
  "runStatusUrl": "https://api.supergood.ai/run-status/7f0c9a4e-4a2c-44e4-a3ff-21191b214b65"
}
```

Store `integrationRunId` with your job record and use `runStatusUrl` to monitor the run. Without a `callbackUrl`, nothing is sent when the run finishes: read the run and its result with [`GET /v1/runs/{integrationRunId}`](runs.md#get-a-run). Credentials in the result are redacted, and a result over 1 MB is left out (`result_truncated`), so send a `callbackUrl` when results can be that large. The result can land a moment after the status: if a run is `complete` with `result` `null` and `result_truncated` `false`, read it again. For runs that reach delivery, Supergood sends a signed callback and retries a failed delivery for about 22 hours, with a 120-second timeout on each attempt. The same callback can arrive more than once. The [Callbacks](runs.md#the-run-status-endpoint) guide documents status polling, correlation, payload handling, and receiver design.

With a `callbackUrl`, the result arrives later as a POST to it.

## Validate a request

Use `POST /integrations/acme/orders/get-order/validate` to check a request body against the integration's documented input schema. Validation does not perform the third-party operation.

```bash
curl -X POST "https://api.supergood.ai/integrations/acme/orders/get-order/validate"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"   -H "Content-Type: application/json"   -d '{
    "serviceAccount": "d290f1ee-6c54-4b01-90e6-d701748f0851",
    "orderId": "12345"
  }'
```

The Integration API Reference defines the accepted fields. A valid request returns `200` with the normalized data:

```json
{
  "valid": true,
  "data": {
    "orderId": "12345"
  },
  "_sgRunUrl": "https://dashboard.supergood.ai/integration-runs/..."
}
```

An invalid request returns `400` with field-level details:

```json
{
  "valid": false,
  "errors": [
    {
      "path": "orderId",
      "message": "Required",
      "code": "invalid_type"
    }
  ],
  "_sgRunUrl": "https://dashboard.supergood.ai/integration-runs/..."
}
```

If `serviceAccount` is present, Supergood first verifies that it resolves within the platform. The normalized data returned by validation is the data the integration schema accepted; do not treat it as a cached authentication check.

Other platform outcomes include:

| Status | Meaning |
| --- | --- |
| `404` | When the slug is unknown. |
| `404` | With `{ "error": "No validation schema defined" }` when the integration has no request schema. |
| `503` | For a transient platform failure. |

Accepted validation attempts are visible in the dashboard. When the response is an object and a run link is available, `_sgRunUrl` opens that record.
