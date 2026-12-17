# Overview

> Base URL, authentication, errors, IDs, and limits shared by every Antibrowser API endpoint.

Source: https://dashboard.supergood.ai/api-reference/antibrowser-api-overview

The Antibrowser API starts, inspects, and stops hosted browser sessions, and manages their live links, files, events, recordings, and identities. It is a JSON API at:

```text
https://api.supergood.ai/v1
```

Request and response fields use `snake_case`. Timestamps are RFC 3339 strings in UTC. [Working with the Antibrowser](working-with-antibrowser.md) introduces the concepts and walks through a first session.

## Authenticate

Send a browser API key as a bearer token:

```bash
curl "https://api.supergood.ai/v1/sessions?status=active" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

The API and the [Antibrowser MCP server](antibrowser-mcp.md) accept two kinds of credentials:

| Credential | Where to get it | Header |
| --- | --- | --- |
| Browser API key | [**Antibrowser Sessions > API keys**](https://dashboard.supergood.ai/antibrowser-sessions/api-keys) in the Supergood Dashboard. An organization admin creates it. | `Authorization: Bearer sgbk_…` |
| Organization Basic Auth Token | [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys), the same token the [Platform API](credentials.md#create-an-api-key) uses | `Authorization: Basic …` |

Browser API keys are made for the Antibrowser. Each one can expire, can be revoked without affecting anything else, and can be limited to some of your sessions with a label scope, so give each agent or deployment its own. The examples in these docs use a browser API key in `SUPERGOOD_BROWSER_KEY`.

| Situation | Response |
| --- | --- |
| Missing or invalid credentials, or a revoked or expired browser API key | `401 unauthenticated` |
| A service-account MCP key instead of an organization API key | `403 permission_denied` |
| The organization was deleted, or is a sandbox no person has claimed | `403 permission_denied` |
| A zero-retention key or organization asked for another `retention`, for capture, or for `persist: true` | `403 permission_denied`, with `param` naming the field. See [Zero retention](antibrowser-sessions.md#zero-retention). |

### Browser API keys

On [**Antibrowser Sessions > API keys**](https://dashboard.supergood.ai/antibrowser-sessions/api-keys), an organization admin selects **Create key**, names the key, optionally adds a label scope, chooses its retention, and chooses when it expires: never, or after 7, 30, or 90 days, or 1 year. The key starts with `sgbk_`. It is shown once, with curl, Playwright, and MCP examples ready to paste, and Supergood keeps only a hash of it, so copy it before closing the dialog.

A key's retention, `private` (the default), `development`, or `none`, is the [retention](antibrowser-sessions.md#retention) of every session it starts without sending `retention`. A key with `none` starts only [zero-retention](antibrowser-sessions.md#zero-retention) sessions: a request that asks it for another retention, for capture, or to save a browser profile (`persist: true`) is refused. Give production its own `none` key, and keep `private` or `development` keys for environments where sessions may keep data for debugging. A key's retention cannot be changed after the key is created: create another key instead.

Every member of the organization can see the list of keys, with each key's prefix, scope, retention, status, and when it was last used. Revoking a key takes effect on its next request. Sessions the key already started keep running until they are stopped or time out.

### Who can see a session

Sessions and identities belong to your organization, not to the credential that created them. The organization Basic Auth Token and browser API keys without a label scope can read, stop, and resume all of them.

A browser API key with a label scope, such as `{ "team": "growth" }`, sees only the sessions it started and the sessions whose labels include every pair in its scope. The same rules apply to its calls through the MCP server.

| With a label-scoped key | Behavior |
| --- | --- |
| Starting a session | The scope's labels are added to the session's labels. Setting a scoped label to another value answers `403 permission_denied`. |
| Listing sessions | Returns only the sessions the key can see. |
| Listing identities | Returns only the identities with at least one session the key can see. |
| Reading usage | Counts only the sessions the key can see. |
| Any other session | `404 session_not_found`, as if it did not exist. |
| Identities | The key sees an identity when it can see at least one session that used it. Any other identity answers `404 identity_not_found`, including when it is passed as `identity_key` to start a session. |
| Purging an identity | Allowed only when the key can see every session that used the identity. Otherwise `403 permission_denied`. |
| Reusing an `Idempotency-Key` that started a session the key cannot see | `409 idempotency_mismatch` |

A session or identity key from another organization answers `404` to every credential, as if it did not exist.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/v1/sessions` | [Start a session](antibrowser-sessions.md#start-a-session) |
| GET | `/v1/sessions` | [List sessions](antibrowser-sessions.md#list-sessions) |
| GET | `/v1/sessions/{session_key}` | [Get a session with fresh connection URLs](antibrowser-sessions.md#get-a-session) |
| POST | `/v1/sessions/{session_key}/stop` | [Stop a session](antibrowser-sessions.md#stop-a-session) |
| POST | `/v1/sessions/{session_key}/live_links` | [Create a live link](antibrowser-live-links.md#create-a-live-link) |
| GET | `/v1/sessions/{session_key}/live_links` | [List a session's live links](antibrowser-live-links.md#list-a-sessions-live-links) |
| DELETE | `/v1/sessions/{session_key}/live_links/{link_id}` | [Revoke a live link](antibrowser-live-links.md#revoke-a-live-link) |
| POST | `/v1/sessions/{session_key}/files` | [Upload a file into the browser](antibrowser-files.md#upload-a-file) |
| GET | `/v1/sessions/{session_key}/files` | [List uploads and downloads](antibrowser-files.md#list-files) |
| GET | `/v1/sessions/{session_key}/files/{file_id}` | [Download a file's bytes](antibrowser-files.md#download-a-file) |
| GET | `/v1/sessions/{session_key}/events` | [Read the audit log](antibrowser-events.md) |
| GET | `/v1/sessions/{session_key}/recording` | [Get the recording](antibrowser-recordings.md) |
| GET | `/v1/sessions/{session_key}/har` | [Download the network traffic as a HAR](antibrowser-recordings.md#download-a-har) |
| GET | `/v1/identities` | [List identities](antibrowser-identities.md#list-identities) |
| GET | `/v1/identities/{identity_key}` | [Inspect an identity](antibrowser-identities.md#inspect-an-identity) |
| DELETE | `/v1/identities/{identity_key}` | [Purge an identity](antibrowser-identities.md#purge-an-identity) |
| GET | `/v1/sessions/usage` | [Read your sessions' usage](#usage) |

## Pagination

List endpoints return the newest records first, as `{ "data": [...], "next_cursor": "..." }`. Pass `next_cursor` back as `cursor` to read the next page; it is `null` on the last page. `limit` sets the page size, 1 to 100 (default 20). Records created after you read the first page do not shift later pages. The audit log pages forward in time instead: see [Events](antibrowser-events.md).

## IDs

Every ID is a prefix followed by 20 lowercase letters and digits. The prefix tells you what the ID names:

| Prefix | Names | Example |
| --- | --- | --- |
| `sess_` | A session | `sess_4f8k2m9q1x7c3v5b6n0p` |
| `idn_` | An identity | `idn_7h2k9m4q1x8c3v5b6n0r` |
| `lnk_` | A live link | `lnk_2c9k4m7q1x8h3v5b6n0s` |
| `file_` | An uploaded or downloaded file | `file_9q2k4m7c1x8h3v5b6n0t` |
| `evt_` | An event in a session's audit log | `evt_5m2k9q4c1x8h3v7b6n0w` |

Session objects include the key twice, as `session_key` and `key`. Identity objects include `identity_key` and `id`. Each pair holds the same value.

## Errors

Every error uses one envelope:

```json
{
  "error": {
    "type": "conflict",
    "code": "session_ended",
    "message": "Session sess_4f8k2m9q1x7c3v5b6n0p has ended.",
    "request_id": "3f6c1a2e-9b4d-4e7a-8c21-5d0f7b9e2a14"
  }
}
```

Branch on `code`, which is stable. `type` groups related codes, and `message` is for people. Some errors add fields that help you recover:

- `param` names the request field that failed validation.
- `retry_after` gives the seconds to wait, and matches the `Retry-After` header.
- `reason`, `limit`, and `upstream_status` describe a failed upload by URL.

Include `request_id` (also sent as the `X-Request-Id` header) when you contact Supergood about a request.

| Status | Code | Meaning |
| --- | --- | --- |
| `400` | `invalid_request` | A field is missing, out of range, or unknown, or the body is not valid JSON. Session and live-link bodies reject fields they do not define, so a typo fails instead of being ignored. |
| `400` | `invalid_region` | `meta.proxy.region` is not an ISO 3166 country or subdivision. Proxy exits are coming soon. |
| `400` | `url_not_allowed` | An upload URL points somewhere the browser will not fetch. |
| `401` | `unauthenticated` | Credentials are missing or invalid, or the browser API key was revoked or has expired. |
| `403` | `permission_denied` | The credentials are a service-account key, the organization was deleted or is an unclaimed sandbox, or a label-scoped browser API key is not allowed the change. See [Who can see a session](#who-can-see-a-session). |
| `404` | `session_not_found`, `identity_not_found`, `file_not_found`, `live_link_not_found` | No such record in your organization. |
| `404` | `route_not_found` | No endpoint has this path. Check it against [Endpoints](#endpoints). |
| `405` | `method_not_allowed` | The endpoint does not take this HTTP method. The `Allow` header lists the ones it takes. |
| `409` | `session_ended` | The session has ended, so it cannot take files or live links. |
| `409` | `identity_saving` | A session that just ended is still saving the identity you asked to resume. Retry after `retry_after`. |
| `409` | `idempotency_mismatch` | An `Idempotency-Key` was reused with a different body, by a label-scoped key that cannot see the session it started, or by a credential whose sessions have a different retention than the session it started. |
| `410` | `identity_gone` | The identity was purged, or was a throwaway identity that was never saved. |
| `413` | `payload_too_large` | An upload or a request body is over its size limit. |
| `422` | `region_not_offered` | Supergood does not offer that proxy type in that region. Proxy exits are coming soon. |
| `422` | `url_fetch_failed` | The browser could not fetch an upload URL. |
| `429` | `rate_limited` | Too many requests. Retry after `retry_after`. |
| `429` | `concurrency_limit` | Your organization has the maximum number of live sessions. Stop one, or retry after `retry_after`. |
| `500` | `internal_error` | An unexpected failure on Supergood's side. |
| `501` | `not_implemented` | The session's browser does not support this feature yet. |
| `503` | `capacity_unavailable` | No browser became ready. Retry after `retry_after`. |
| `503` | `region_unavailable` | The browser could not exit through the requested region right now. Retry after `retry_after`. Proxy exits are coming soon. |
| `503` | `browser_unavailable` | The session's browser could not be reached. Retry after `retry_after`. |

## Rate and concurrency limits

| Limit | Value | Over the limit |
| --- | --- | --- |
| Requests per API key | 300 per minute | `429 rate_limited` with `Retry-After` |
| Live sessions per organization | 25 by default | `429 concurrency_limit` with `Retry-After: 30` |
| Session hard timeout | 60 to 21,600 seconds (default 1,800) | The session ends with `ended_reason: "timeout"` |
| Session idle timeout | 30 to 21,600 seconds (default 300) | The session ends with `ended_reason: "idle"` |
| Multipart upload | 30 MiB per file | `413 payload_too_large` |
| Upload by URL | 100 MiB per file | `413 payload_too_large`, or the file fails with that code |

The request limit is counted per set of credentials over a 60-second window, and responses carry a draft-8 `RateLimit` header. Sessions that are starting, running, or stopping count toward the concurrency limit. Ended and failed sessions do not.

## Usage

`GET /v1/sessions/usage` adds up what your organization's sessions recorded: how many sessions started, their browser seconds, and their CAPTCHA solves and proxy bytes (both coming soon, so `0` today). These are the same counters as each session's `usage`.

```bash
curl "https://api.supergood.ai/v1/sessions/usage?since=2026-10-01T00:00:00Z&label.customer=acme" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

| Parameter | Description |
| --- | --- |
| `since`, `until` | Count sessions created at or after `since` and before `until` (RFC 3339). The default is the current calendar month in UTC, up to now. At most 366 days apart. |
| `label.<key>` | Only sessions with this label value. Repeat for several labels. |

```json
{
  "since": "2026-10-01T00:00:00.000Z",
  "until": "2026-10-19T21:04:11.530Z",
  "total": {
    "sessions": 42,
    "browser_seconds": 61234,
    "captcha_solves": 0,
    "proxy_bytes": 0
  },
  "days": [
    {
      "date": "2026-10-14",
      "sessions": 4,
      "browser_seconds": 5310,
      "captcha_solves": 0,
      "proxy_bytes": 0
    }
  ]
}
```

A session counts once, on the UTC day it was created, with everything it has used so far: a session that is still running adds browser seconds until it ends. `days` lists the days that had sessions, oldest first.

## Retry safely

- `POST /v1/sessions` accepts an `Idempotency-Key` header, so a create can be retried after a lost response without starting a second browser. See [Retry a create safely](antibrowser-sessions.md#retry-a-create-safely).
- Stopping a session, revoking a live link, and purging an identity are idempotent. Repeating them returns the same result.
- Uploading a file is not idempotent. Repeating an upload puts a second copy into the browser.
- `429`, `409 identity_saving`, and the `503` codes are safe to retry after `retry_after` seconds. A `503` from `POST /v1/sessions` can leave a failed session behind, so retry it with a new `Idempotency-Key`: reusing the key returns the failed session.

Responses are sent with `Cache-Control: no-store`. Connection URLs such as `cdp_url` and `live_url` are credentials, so do not log or cache them.

## Related documentation

- [Working with the Antibrowser](working-with-antibrowser.md)
- [Sessions](antibrowser-sessions.md)
- [Identity management](antibrowser-identities.md)
- [Antibrowser MCP server](antibrowser-mcp.md)
