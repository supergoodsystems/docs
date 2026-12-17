# Sessions

> Start a hosted browser, connect to it over CDP, read its state, and stop it.

Source: https://dashboard.supergood.ai/api-reference/antibrowser-sessions

A session is one hosted browser, from the moment you start it until it ends. Its record, audit log, files, and recording are kept after it ends, until you [delete the session](#delete-a-session). A file can be deleted sooner (see [Delete a file](antibrowser-files.md#delete-a-file)), and a [zero-retention](#zero-retention) session records nothing and deletes its files on its own. Every session runs on an [identity](antibrowser-identities.md) that carries cookies, storage, and fingerprint from one session to the next.

## Start a session

`POST /v1/sessions` starts a browser and answers once it is running. Every body field is optional, so `{}` starts a fresh browser with the defaults.

```bash
curl -X POST https://api.supergood.ai/v1/sessions \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: order-sync-2026-10-06" \
  -d '{
    "timeout": 3600,
    "idle_timeout": 600,
    "meta": { "viewport": { "width": 1440, "height": 900 } },
    "labels": { "customer": "acme", "job": "order-sync" }
  }'
```

Starting can take more than a minute when no warm browser is available (`cold_start` is `true` in the response) or a proxy exit is being set up. Use a client timeout of at least two minutes, and send an `Idempotency-Key` so a retry after a lost response does not start a second browser.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `identity_key` | string | New identity | An identity key (`idn_…`) to continue, or a previous session key (`sess_…`) to continue that session's identity. See [Identity management](antibrowser-identities.md). |
| `resume` | string | | Alias for `identity_key`. Send one or the other. |
| `persist` | boolean | `true` | Save the browser's state to the identity when the session ends. `false` makes a read-only run. Always `false` for a [zero-retention](#zero-retention) session. |
| `meta.proxy` | object or `null` | Inherited from the identity, otherwise none | **Coming soon.** `{ "region": "US-CA", "type": "isp" }`. `null` uses Supergood's default egress. See [Choose a proxy exit](#choose-a-proxy-exit). |
| `meta.viewport` | object | Inherited from the identity, otherwise 1280 x 800 | `{ "width", "height" }`. Width 320 to 3,840; height 240 to 2,160. |
| `timeout` | integer | `1800` | Hard limit in seconds, 60 to 21,600 (six hours). |
| `idle_timeout` | integer | `300` | Seconds without activity before the session ends, 30 to 21,600. |
| `capture.recording` | boolean | `true` | Record a video of the session. Always off for a [zero-retention](#zero-retention) session. |
| `capture.network` | string | `"metadata"` | **Coming soon.** `off`, `metadata`, or `full`. Accepted and stored, but network events are not reported yet. |
| `capture.console` | boolean | `false` | **Coming soon.** Accepted and stored, but console events are not reported yet. |
| `retention` | string | The browser API key's retention, otherwise `"private"` | `private`, `development`, or `none`: what the session's data is for, whether its capture is redacted, and whether anything is kept at all. See [Retention](#retention). |
| `solve_captchas` | boolean | `true` | **Coming soon.** Accepted and stored, but CAPTCHAs are not solved automatically yet. |
| `labels` | object | `{}` | Up to 16 string pairs (keys up to 64 characters, values up to 256) for filtering and search. |
| `live_link` | object or `false` | Interactive | The live link returned as `live_url`. By default it lets a person take over the browser and answer the page's file pickers. `{ "mode": "view" }` lets them only watch, and `{ "mode": "interact", "uploads": false }` turns uploads off. `expires_in` works as in [Live links](antibrowser-live-links.md#create-a-live-link). `false` starts the session without a link. |

Unknown fields are rejected with `400 invalid_request`, and the message names the field.

The response is `201` with the session object:

```json
{
  "key": "sess_4f8k2m9q1x7c3v5b6n0p",
  "session_key": "sess_4f8k2m9q1x7c3v5b6n0p",
  "status": "running",
  "cold_start": false,
  "cdp_url": "wss://…/cdp/devtools/browser/…?vnc_token=…",
  "live_url": "https://dashboard.supergood.ai/live/lnk_2c9k4m7q1x8h3v5b6n0s#…",
  "live_link_id": "lnk_2c9k4m7q1x8h3v5b6n0s",
  "live_link_mode": "interact",
  "identity_key": "idn_7h2k9m4q1x8c3v5b6n0r",
  "identity": {
    "id": "idn_7h2k9m4q1x8c3v5b6n0r",
    "resumed_from": null,
    "persist": true,
    "saved_at": null
  },
  "meta": {
    "proxy": null,
    "viewport": { "width": 1440, "height": 900 }
  },
  "control": {
    "holder": "agent",
    "link_id": null,
    "since": "2026-10-06T17:02:11.204Z"
  },
  "timeout": 3600,
  "idle_timeout": 600,
  "idle_expires_at": null,
  "capture": { "recording": true, "network": "metadata", "console": false },
  "retention": "private",
  "solve_captchas": true,
  "labels": { "customer": "acme", "job": "order-sync" },
  "warnings": [],
  "created_at": "2026-10-06T17:02:03.918Z",
  "started_at": "2026-10-06T17:02:11.204Z",
  "ended_at": null,
  "ended_reason": null,
  "usage": { "browser_seconds": 0, "captcha_solves": 0, "proxy_bytes": 0 }
}
```

## The session object

| Field | Description |
| --- | --- |
| `session_key`, `key` | The session's key. Both fields hold the same value. |
| `status` | `starting`, `running`, `stopping`, `ended`, or `failed`. See [Lifecycle](#lifecycle). |
| `cold_start` | `true` when no warm browser was available and the start took longer. |
| `cdp_url` | The Chrome DevTools Protocol WebSocket URL. Only on single-session reads, and only while the session is running. See [Connect over CDP](#connect-over-cdp). |
| `live_url`, `live_link_id`, `live_link_mode` | The live link created with the session, while it is still valid, and its mode: `interact` (the default) or `view`, as the create's `live_link` asked. Only on single-session reads. All three are `null` for a session started with `"live_link": false`. |
| `identity_key` | The identity the session runs on. |
| `identity` | `resumed_from` (the `identity_key` or session key you passed), `persist`, and `saved_at` (when the identity was last saved). |
| `meta` | The effective `proxy` and `viewport`. A proxied session (proxy exits are coming soon) adds `exit_ip` and `exit_region` to `proxy`. |
| `control` | Who is driving: `holder` is `agent` or `human`, and `since` is when that changed. `link_id` is reserved and currently `null`. `control` is `null` before the browser is running. |
| `timeout`, `idle_timeout` | The limits in seconds. |
| `idle_expires_at` | When the session will end if nothing happens before then. `null` until the browser reports its first action. |
| `capture`, `retention`, `solve_captchas`, `labels` | The settings the session started with. Sessions started before retention existed are `private`. |
| `warnings` | `{ "code", "message" }` entries about the start, such as a changed exit IP. See [Choose a proxy exit](#choose-a-proxy-exit). |
| `created_at`, `started_at`, `ended_at` | Lifecycle times. |
| `ended_reason` | `stopped`, `timeout`, `idle`, or `error` once the session has ended. |
| `usage` | `browser_seconds` from start to end, plus `captcha_solves` and `proxy_bytes`, which are coming soon and stay `0` today. |

## Lifecycle

| Status | Meaning |
| --- | --- |
| `starting` | A browser is being claimed and prepared. `POST /v1/sessions` has not answered yet. |
| `running` | The browser is ready. `cdp_url`, live links, uploads, and the MCP page tools work. |
| `stopping` | The browser is delivering its recording, downloads, and final identity save before it is released. |
| `ended` | The session is over. `ended_reason` is `stopped`, `timeout`, or `idle`. |
| `failed` | The session could not start: no browser became ready, or the browser failed its exit-region check. `ended_reason` is `error`. |

A running session ends when:

- You stop it with `POST /v1/sessions/{session_key}/stop`, from the dashboard, or with the MCP `session_stop` tool.
- It reaches `timeout`, counted from `started_at`.
- It goes `idle_timeout` seconds without activity. Activity is an action that changes the page: CDP input, navigation, and tab commands, MCP page tools that change the page (not `snapshot`, `find`, `screenshot`, or `wait_for`), and a person's input in a live view. An upload by URL that is still being fetched also keeps the session alive. The idle clock starts with the first action the browser reports, so a session that never reports one runs until its hard timeout.

Timeouts are enforced by a check that runs every minute, and stopping a session can itself take up to about 80 seconds, so a session can run a minute or two past its limit (longer when many sessions expire at once). A session that times out is stopped the same way as one you stop, including its identity save.

If a running browser stops responding, the session is not marked `failed`. It ends at its idle timeout (or its hard timeout, if it never reported activity), and its identity keeps the previous save.

## Connect over CDP

`cdp_url` is a WebSocket URL for the browser's Chrome DevTools Protocol endpoint. Playwright, Puppeteer, and other CDP clients connect to it directly.

- The token in `cdp_url` is only checked when a connection opens, and it expires 10 minutes after the URL was issued. A connection that is already open stays open.
- To reconnect later, read the session again with `GET /v1/sessions/{session_key}`. Every read returns a fresh `cdp_url`.
- `cdp_url` is a credential for the browser. Do not log it or pass it to anything you would not give control of the browser to.

```javascript
import { chromium } from 'playwright';

const browser = await chromium.connectOverCDP(session.cdp_url);
const context = browser.contexts()[0];
const page = context.pages()[0] ?? (await context.newPage());

await page.goto('https://example.com/login');
await page.getByLabel('Email').fill('ops@example.com');

// Disconnects this client. The browser keeps running.
await browser.close();
```

```javascript
import puppeteer from 'puppeteer-core';

const browser = await puppeteer.connect({
  browserWSEndpoint: session.cdp_url,
  defaultViewport: null
});
const [page] = await browser.pages();

await page.goto('https://example.com/login');

// Disconnects this client. The browser keeps running.
await browser.disconnect();
```

Work in the browser's existing context. Its cookies and storage are the identity's, and they are what the identity saves when the session ends. A new context, such as one from Playwright's `browser.newContext()`, starts without the identity's state.

The browser behaves like a local one, with these differences:

- `Browser.close` (Playwright's `browser.close()` on a CDP connection) disconnects your client only. The session keeps running and counts toward your limits until you stop it.
- Closing the last tab opens `about:blank` instead of shutting the browser down.
- The session's proxy exit cannot be changed from CDP. Proxy settings on a new browser context are ignored.
- Downloads are always captured, whatever download behavior a client sets. They appear in the session's [files](antibrowser-files.md).
- While a person holds control through a live link, input, navigation, tab, file-input, and dialog commands fail with the CDP error `-32000` and a message starting `human_in_control`. Reading the page still works. Retry after the person is done.

## Choose a proxy exit

> **Info: Coming soon**
>
> Proxy exits are not released yet. Leave `meta.proxy` out until they are: every session uses Supergood's default network egress, and a request for a region may answer `422 region_not_offered`. This section describes proxy exits as they will work.

By default a session uses Supergood's default network egress. To appear from a specific country or region, set `meta.proxy`:

```json
{
  "meta": { "proxy": { "region": "US-CA", "type": "isp" } }
}
```

- `region` is an ISO 3166 country (`US`) or subdivision (`US-CA`). With `type` alone, the region is the identity's pinned region, or `US` for a new identity.
- `type` is `isp`, a static IP registered to a consumer internet provider, so it reads as residential but does not rotate. `residential` and `datacenter` are not offered yet.
- The session exits through the region or fails. Before `POST /v1/sessions` answers, the browser checks its own public IP from inside the page, and a browser that does not exit through the expected IP is released.
- The browser's timezone and geolocation follow the exit IP.

A persisting session pins its exit IP to its identity, and later sessions on that identity (including ones running at the same time) reuse it, so sites that tie a login to an IP stay signed in. On a resumed identity, leaving out `meta.proxy` keeps the pinned exit. A different `region` exits there instead and, when the session persists, re-pins the identity to it. `"proxy": null` uses the default egress and, when the session persists, clears the identity's pinned exit. Read-only sessions (`"persist": false`) never change the pinned exit.

| Outcome | Response |
| --- | --- |
| Region is not an ISO 3166 code | `400 invalid_region` |
| Supergood does not offer that type in that region | `422 region_not_offered` |
| No IP is available in the region right now, or the browser did not exit through it | `503 region_unavailable` with `Retry-After` |
| The identity's pinned IP is no longer available, so a new one was pinned | `201` with warning `identity_exit_changed` |
| The requested region differs from the identity's pinned region (a persisting session re-pins it) | `201` with warning `identity_region_changed` |
| The browser's timezone disagrees with the exit IP's | `201` with warning `timezone_mismatch` |

A `422`, or a `503 region_unavailable` raised while picking the exit IP, creates no session. A browser that fails the exit check after it was claimed leaves a `failed` session behind.

A proxied session logs a `session.egress` event with the exit IP, its region, and the browser's timezone.

## Retention

Every session has a `retention` that says what its data is for. It is set when the session starts and never changes.

| Retention | What the browser captures | A recording made from the session |
| --- | --- | --- |
| `private` (the default) | Redacted before it leaves the browser's host: cookies, authorization headers, tokens, and secret-looking values are removed, and events never include typed text. See [What events do not contain](antibrowser-events.md#what-events-do-not-contain). | Stays in the [Project Workspace](https://dashboard.supergood.ai/project-workspace)'s recordings until it is deleted there, or until you [delete the session](#delete-a-session), which deletes it too. When the session recorded a video, the recording includes it, and the video shows the pages as they were displayed. |
| `development` | Everything a Project Workspace recording captures: requests with their headers, cookies, and bodies as sent (only the proxy's own credentials are removed), page interactions with the values typed into them, and snapshots of the pages. | Belongs to the Project Workspace, like a recording made there. |
| `none` (zero retention) | Nothing: no video, no network capture, and no console messages. Files are not kept: an upload is deleted once the browser has it, and a download 15 minutes after the session ends. Events keep only their listed fields. See [Zero retention](#zero-retention). | Cannot be made: the session kept nothing to generate from. |

A recording is made from a session with **Generate from recording** on the session's page in the Supergood Dashboard, to build integrations from what the browser did.

A session started without `retention` takes the retention of the [browser API key](antibrowser-api-overview.md#browser-api-keys) that starts it, and is `private` when started with the organization Basic Auth Token. Sending `retention` overrides a `private` or `development` key's. Use `development` only for sessions whose data may be kept, such as test accounts: a development session's capture can hold live credentials.

### Zero retention

A zero-retention session (`retention: "none"`) keeps nothing that could hold what was typed or shown in the browser, whether an agent entered it or a person did in the live view:

- Its `capture` is `{ "recording": false, "network": "off", "console": false }`, whatever the request asked for. There is no video, no network capture, and no console capture.
- It never saves a browser profile: its `persist` is `false`, also when the request leaves `persist` out. A saved profile holds the browser's open pages and the values typed into their forms, so a session that may keep nothing typed cannot save one. It can still resume an identity with `identity_key`, as a [read-only run](antibrowser-identities.md#read-only-and-throwaway-sessions): it reads the saved profile and saves nothing. Started without `identity_key`, it runs on a [throwaway identity](antibrowser-identities.md#read-only-and-throwaway-sessions), also when the request leaves `persist` out: the identity is purged when the session ends, any session still running on that identity is stopped, and starting a session with its key afterwards answers `410 identity_gone`.
- Its files are not kept. A file you upload with multipart goes into the browser and is never stored, and one uploaded from a URL or chosen by a person in the live view is stored only until the browser has it. Either shows with `status` `deleted` but keeps its name and `path` while the session runs, so you can still use it in a page. A download is kept while the session runs, so you can read it, and deleted 15 minutes after the session ends, or earlier when you delete it. 15 minutes after the session ends, every file's name and `path` are cleared as well. See [Zero retention in Files](antibrowser-files.md#zero-retention), which also says how long storage keeps a deleted copy.
- Its [events](antibrowser-events.md) keep only their listed fields: URLs are cut to their origin, and file names are left out.
- [Generate from recording](#retention) is refused for it.

Everything else works as for any session: live links, domain policies, proxies, timeouts, and usage.

Any caller can start a zero-retention session by sending `"retention": "none"`. To make it the only kind a deployment can start, create its [browser API key](antibrowser-api-overview.md#browser-api-keys) with retention `none`: every session the key starts is zero retention, and a request cannot ask for more. Sessions started without a browser API key (the organization Basic Auth Token, and the [Antibrowser MCP server](antibrowser-mcp.md) signed in with OAuth) can be held to zero retention the same way for your whole organization: ask Supergood to turn it on.

A key or organization held to zero retention answers a request that asks for more with an error, and never quietly records less than it was asked to:

| Request | Response |
| --- | --- |
| No `retention`, or `"retention": "none"`, no capture turned on, and no `"persist": true` | `201`: a zero-retention session. Capture fields you leave out are off, and `persist` is `false`. |
| `"retention": "private"` or `"development"` | `403 permission_denied`, `param` `retention` |
| `"capture": { "recording": true }` | `403 permission_denied`, `param` `capture.recording` |
| `"capture": { "network": "metadata" }` or `"full"` | `403 permission_denied`, `param` `capture.network` |
| `"capture": { "console": true }` | `403 permission_denied`, `param` `capture.console` |
| `"persist": true` | `403 permission_denied`, `param` `persist` |

Setting a capture field to off (`false`, or `"off"` for `network`) is always accepted, and so is `"persist": false`. From any key, a request that sends `"retention": "none"` and also turns capture on or sends `"persist": true` answers `400 invalid_request`, with `param` naming the field.

## Get a session

```bash
curl "https://api.supergood.ai/v1/sessions/$SESSION_KEY" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

Returns the session object with a fresh `cdp_url` while the session is running. `live_url` stays set while the link created with the session is valid: for one hour after the start by default (or until the hard timeout, if sooner), unless you revoke it. After that, create a new link with [Live links](antibrowser-live-links.md).

## List sessions

```bash
curl "https://api.supergood.ai/v1/sessions?status=active&label.customer=acme&limit=50" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

| Parameter | Description |
| --- | --- |
| `status` | `active` (starting, running, or stopping) or `ended` (ended or failed). |
| `identity` | Only sessions on this identity key. |
| `since`, `until` | Only sessions created at or after `since` and before `until` (RFC 3339). |
| `label.<key>` | Only sessions with this label value. Repeat for several labels. |
| `limit` | Page size, 1 to 100 (default 20). |
| `cursor` | The `next_cursor` from the previous page. |

Sessions come newest first, as `{ "data": [...], "next_cursor": "..." }`. `next_cursor` is `null` on the last page. Listed sessions do not include `cdp_url` or `live_url`; read a single session for those.

## Stop a session

```bash
curl -X POST "https://api.supergood.ai/v1/sessions/$SESSION_KEY/stop" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

Stopping closes the browser for the agent and anyone watching, and keeps the record. Before the browser is released it delivers its recording, captured downloads, and, for a persisting session, the identity save, so a stop can take more than a minute. Use a client timeout of at least 100 seconds.

The response is the session object without connection URLs, with `status` `ended` and `ended_reason` `stopped`. Stopping is idempotent: stopping an ended session returns it unchanged, and a stop that races another waits for it to finish.

## Delete a session

```bash
curl -X DELETE "https://api.supergood.ai/v1/sessions/$SESSION_KEY" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

Deletes everything the session stored: its video and recording segments, its captured requests, page interactions and page snapshots, its uploads and downloads, its event log, files and live links, and every private recording made from it with **Generate from recording**. Only an ended session can be deleted. A session that is still starting, running or stopping answers `409 session_active` and keeps running: stop it first.

| Status | Meaning |
| --- | --- |
| `204` | Deleted, and its storage was listed again and found empty. |
| `202` | Still being deleted. The body is the session with `deleted_at` and `deletion` (`status`, `reason`, `kept`). The delete finishes on its own, usually within minutes: it waits at least five minutes after the session ended, and after the delete, for anything the browser was still uploading. Repeating the `DELETE` is safe and shows where it stands. |

From the first `DELETE` on, every other request for the session answers `410 session_deleted`, `GET /v1/sessions` leaves it out, and anything its browser still sends is refused and deleted.

What stays:

- The session's record, reduced to what usage reads: its key, its times, its labels and its `usage` counters. `GET /v1/sessions/usage` still counts the session.
- Its [identity](antibrowser-identities.md). Purge the identity with `DELETE /v1/identities/{identity_key}`. An identity save that arrives after the delete is refused, so the identity keeps its previous save: delete a persisting session once its save has landed.
- A recording made at `development` [retention](#retention), which belongs to the [Project Workspace](https://dashboard.supergood.ai/project-workspace).
- A private recording that a platform's setup was built from. The delete stays at `202` with the recording in `deletion.kept` until the setup no longer uses it.

Links handed out before the delete keep a valid signature until they expire (`mp4_url` after about an hour), but serve nothing once the delete has removed the object, which its first pass does while the `DELETE` is answered. A download already under way can finish, and a HAR being streamed is cut off before it ends. Deleted data stays in Supergood's storage for 7 days, unreadable and restorable only by Supergood's storage administrators, and is then gone for good.

## Retry a create safely

Send an `Idempotency-Key` header (up to 255 characters) with `POST /v1/sessions`:

- A repeat with the same key and the same body answers `200` with the session the first request created, and the header `Idempotent-Replayed: true`. If that session is still starting, the repeat waits for it.
- A repeat with the same key and a different body answers `409 idempotency_mismatch`.
- Keys are shared across your organization's credentials, and a replay only returns a session your request would have created. A repeat from a credential whose sessions have a different [retention](#retention) than the first session, for example a zero-retention browser API key reusing a key that a `private` key sent, answers `409 idempotency_mismatch`. Give each credential its own keys.
- The replay returns the first session whatever became of it, including a `failed` one. After a `503`, retry with a **new** `Idempotency-Key`; reusing the key answers `200` with the failed session.
- Without the header, every request starts a new browser.
- A repeat after the session was [deleted](#delete-a-session) answers `410 session_deleted` and starts nothing.

## Errors

| Status | Code | When |
| --- | --- | --- |
| `400` | `invalid_request` | A field is out of range or unknown, `identity_key` and `resume` disagree, or `cursor` is not valid. |
| `400` | `invalid_region` | `meta.proxy.region` is not an ISO 3166 code. Proxy exits are coming soon. |
| `404` | `session_not_found` | No such session in your organization. |
| `404` | `identity_not_found` | The `identity_key` you passed does not exist in your organization. |
| `409` | `identity_saving` | The identity is still being saved by a session that just ended. Retry after `retry_after`. |
| `409` | `idempotency_mismatch` | The `Idempotency-Key` was used with a different body, or for a session with a different retention than this request would start. |
| `409` | `session_active` | `DELETE` of a session that is still starting, running or stopping. Stop it first. |
| `410` | `identity_gone` | The identity was purged, or it was a throwaway identity from a read-only session. |
| `410` | `session_deleted` | The session was [deleted](#delete-a-session): every request for it but the `DELETE` itself, a resume through its session key, and a repeat of the create that started it. |
| `422` | `region_not_offered` | The proxy type and region are not offered. Proxy exits are coming soon. |
| `429` | `concurrency_limit` | Your organization already has its maximum number of live sessions (25 by default). |
| `503` | `capacity_unavailable` | No browser became ready in time. Retry after `retry_after` with a new `Idempotency-Key`. |
| `503` | `region_unavailable` | The browser could not exit through the region. Retry after `retry_after` with a new `Idempotency-Key`. Proxy exits are coming soon. |

The [Antibrowser API Overview](antibrowser-api-overview.md#errors) describes the error envelope and the codes every endpoint shares.
