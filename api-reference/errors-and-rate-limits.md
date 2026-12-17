# Errors and rate limits

> Interpret platform failures, integration-specific errors, and request limits.

Source: https://dashboard.supergood.ai/api-reference/errors-and-rate-limits

There is no single error body shared by every integration. Each Integration API Reference documents the success and error responses produced by that integration. Use those schemas when you implement a caller.

## Platform errors

The Platform API can reject a request before the integration runs. Common cases include:

| Status | Meaning | What to do |
| --- | --- | --- |
| `400` | A required platform field is missing or invalid | Correct the request, such as sending a URL in place of an empty `callbackUrl` on an async call |
| `401` | The Basic Auth Token is missing or invalid | Copy the token again from [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys) |
| `404` | The integration slug does not resolve | Copy the current slug from Integration API Reference |
| `429` | The request bucket is exhausted | Wait for the reset time in the `RateLimit` header |
| `503` | A transient platform dependency is unavailable | Retry only when the operation is safe to repeat |

Once execution begins, interpret the body using the response schemas in that integration's reference. Error values may be strings, objects, or other integration-defined JSON.

## Execution rate limits

By default, execution limits use independent 60-second buckets for each organization, resolved integration, and endpoint tier:

| Tier | Limit | Endpoints |
| --- | --- | --- |
| Strict | 25/min | `/auth`, `/async-auth` |
| Standard | 300/min | `/sync`, `/validate` |
| Relaxed | 500/min | `/async` |

The slug is resolved before the request enters a bucket, so calls to different integrations do not consume one another's quota. Strict, Standard, and Relaxed traffic use separate counters when the default limits apply.

If Supergood configures a custom limit for an integration, that value replaces all three defaults. In that case, Strict, Standard, and Relaxed requests for the integration share one 60-second counter.

Successfully authenticated requests count whether they return a success or an error. A tight retry loop can therefore exhaust the remaining quota quickly.

## Other Platform API limits

- Service-account endpoints use the Standard limit. Routes for a specific platform are counted by organization and project.
- `GET /integration-projects` uses an organization-wide Standard bucket.
- `POST /webhooks/mfa` uses an organization-wide Standard bucket.
- The service-account MCP endpoint allows 60 requests a minute per credential.
- The organization, admin and builder MCP endpoints each allow 100 requests per 15 minutes per credential.

## Rate-limit response

A request over the limit returns:

```json
{
  "error": "Rate limit exceeded",
  "message": "Too many requests. Please try again later."
}
```

Responses include a draft-8 `RateLimit` header with the remaining quota and reset time. Use it to slow down before the bucket reaches zero.

## Retry safely

For `429`, wait for the reset time in the `RateLimit` header. A `503` represents a transient platform failure. Retry it only when repeating the integration is safe. The Platform API does not provide a general idempotency key, so retrying a write can repeat its effect in the platform.

Do not automatically retry `400`, `401`, or `404`. Those responses require a corrected request, credential, or slug. The one exception is a `404` from `runStatusUrl` in the first few seconds after an async or auth response, which is safe to re-poll a couple of times with a short backoff; see [Callbacks](runs.md#the-run-status-endpoint). Never re-submit the original async or auth request while its run may still be pending.
