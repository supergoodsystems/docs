# Data handling and retention

> What a browser session keeps at each retention, what zero retention removes, and what it does not cover.

Source: https://dashboard.supergood.ai/api-reference/antibrowser-data-handling

Every browser session has a [retention](antibrowser-sessions.md#retention) that decides what Supergood keeps from it: `none` (zero retention), `private` (the default), or `development`. It is set when the session starts and never changes. This page sets out what each retention keeps, what zero retention removes, how to hold an environment to it, and what it does not cover.

## What a session keeps

| Data | Zero retention | Private (the default) | Development |
| --- | --- | --- | --- |
| Video | Not recorded. | Recorded, unless the session starts with `capture.recording` set to `false`. | Same as private. |
| Network capture | Off. | Follows `capture.network`: `metadata` (the default) keeps each request without its body, `full` keeps the bodies too, and `off` keeps nothing. Redacted before it leaves the browser's host: cookies, authorization headers, tokens, and secret-looking values are removed. | Follows `capture.network` in the same way. Kept as sent: URLs, headers, and cookies, and at `full` the bodies. Only the proxy's credentials and Supergood's own tokens for the session are removed. |
| Console output | Off. | Follows `capture.console`, which is off by default. Redacted like network capture. | Follows `capture.console`. Kept as the page wrote it, with the same credentials removed as for network capture. |
| Page interactions and snapshots | Not captured. | Not captured. | Captured: the page events the session's actions caused, with the values typed or chosen (a password or other sensitive field as a fingerprint, never its value), and snapshots of the pages. |
| Files | Not kept. An upload is never stored, or stored only until the browser has it. A download is deleted 15 minutes after the session ends, or earlier when you delete it. | Kept until you delete them. | Same as private. |
| Audit log | Kept, with only each event's listed fields: URLs cut to their origin, no file names. | Kept. Never includes typed text or form values. URLs lose any user name and password, and secret-looking query values are replaced. | Same as private. |
| Saved browser profile | Never saved: a zero-retention session cannot persist. | Kept on the session's identity when the session persists (`persist: true`, the default), until you purge the identity. | Same as private. |

A recording made from a session with **Generate from recording**, to build integrations from what the browser did, is kept in the [Project Workspace](https://dashboard.supergood.ai/project-workspace) until it is deleted there. One made from a `private` session is also deleted when you [delete the session](antibrowser-sessions.md#delete-a-session); one made from a `development` session belongs to the Project Workspace and stays. None can be made from a zero-retention session.

## How long data is kept

For a session that is not zero retention, what the table above says is kept stays until it is deleted. You can [delete a session](antibrowser-sessions.md#delete-a-session), which deletes everything it stored, delete one of its files at any time (see [Files](antibrowser-files.md)), delete a recording in the [Project Workspace](https://dashboard.supergood.ai/project-workspace), and [purge an identity](antibrowser-identities.md#purge-an-identity) to delete its saved profile.

A zero-retention session deletes its files on its own, as the table says. Its audit log and the session record are kept like any session's.

## Zero retention

A zero-retention session (`retention: "none"`) keeps nothing that could hold what was typed or shown in the browser, whether an agent entered it or a person did in the live view:

- **No capture.** Its `capture` is `{ "recording": false, "network": "off", "console": false }`, whatever the request asked for: no video, no network capture, and no console capture.
- **No saved browser profile.** Its `persist` is `false`, also when the request leaves `persist` out: the browser's state is not saved to its identity when the session ends. A saved profile holds the browser's open pages and the values typed into their forms. Without `identity_key`, the session runs on a throwaway identity, which is purged when the session ends: any other session still running on that identity is stopped, and its key answers `410 identity_gone` from then on.
- **Files are not kept.** A file you upload as multipart goes into the browser and is never stored. One uploaded from a URL, or chosen by a person in the live view, is stored only until the browser has it, also when the upload fails. From then on it is listed with `status` `deleted` (a failed one stays `failed`, with its error) and reading it answers `410 file_deleted`, but it keeps its name and `path` until 15 minutes after the session ends, so your agent can still set it into a page. A download is kept while the session runs, so you can read it, and is deleted 15 minutes after the session ends, or earlier when you delete it: read or delete a download within 15 minutes of the session's end. 15 minutes after the session ends, every file's name, `path`, source URL, hash, and any fetch error are cleared, and the file stays in the list with `status` `deleted`. Deleting a file yourself deletes every stored copy and clears it at once. See [Files](antibrowser-files.md).
- **The audit log keeps only listed fields.** Each event keeps only the fields listed for its type: URLs are cut to their origin, and file names are left out. See [Events](antibrowser-events.md).

With zero retention, these are not available:

- **The video.** `GET /v1/sessions/{session_key}/recording` answers with `status` `disabled`.
- **Network entries in the HAR.** The session's [HAR](antibrowser-recordings.md#download-a-har) has no `log.entries`. Its pages and actions come from the audit log, so pages show only each site's origin.
- **Generate from recording.** It is refused: the session kept nothing to generate from.

Everything else works as for any session: live links and handing control to a person, domain policies, proxies, timeouts, and usage. A zero-retention session can still resume an identity with `identity_key`: it reads the saved profile and saves nothing.

### Hold an environment to zero retention

Any caller can start one zero-retention session by sending `"retention": "none"`. To make it the only kind an environment can start, give that environment a [browser API key](antibrowser-api-overview.md#browser-api-keys) created with retention `none`. Every session the key starts is zero retention, and a request cannot ask it for more.

A caller held to zero retention also leaves no agent text in analytics: Supergood's usage analytics of its MCP tool calls record no text the agent writes about what it is doing. It applies to a browser API key created with retention `none` and to an organization held to zero retention (below). When a caller that is not held to zero retention starts one zero-retention session by sending `"retention": "none"`, the same holds for each tool call that starts or names that session. That caller's other tool calls, and any feedback its agent sends about the tools, are recorded as they are for any caller.

| Environment | Browser API key | What its sessions keep |
| --- | --- | --- |
| Production | Created with retention `none` | Only what zero retention keeps. |
| Staging and development | Created with retention `private`, or `development` for test accounts only | Video and redacted capture to debug with, or, at `development`, the full capture. |

1. On [**Antibrowser Sessions > API keys**](https://dashboard.supergood.ai/antibrowser-sessions/api-keys) in the Supergood Dashboard, an organization admin selects **Create key**, names it for production, and chooses **Zero retention** under **Retention**.
2. Create a separate key for each lower environment with retention `private`. Use `development` only where sessions sign in to test accounts: a development session's capture can hold live credentials.
3. Configure each environment with its own key only. A key's retention cannot be changed after it is created: to change one, create a new key and revoke the old one.
4. Leave `persist` out of production requests, or send `"persist": false`. A zero-retention session never saves a browser profile, and a request that sends `"persist": true` is refused.
5. Check a production session: `GET /v1/sessions/{session_key}` shows `"retention": "none"`, the capture above, and `"persist": false` on its `identity`.

Sessions started without a browser API key, with the organization Basic Auth Token or through the [Antibrowser MCP server](antibrowser-mcp.md) signed in with OAuth, can be held to zero retention too: ask Supergood to turn it on for your organization. It then applies to every session your organization starts without a key, including the sessions Supergood starts to sign in your service accounts, so start your lower environments' sessions with their own `private` keys.

For the sessions Supergood starts to sign in your service accounts, that means the session itself is zero retention, and the login it reads is still kept. When a service account takes its login from a [bound identity](antibrowser-identities.md#identities-and-service-accounts), Supergood keeps the one request it reads from that session (its URL, its request headers including the cookies sent to that site, and the response) as the account's login, for up to 30 days, as it does for any organization: that is what keeps the account signed in. A sign-in that would save a browser profile for a service account, where a person signs in through a browser that Supergood starts, is refused in such an organization, because a zero-retention session never saves a profile. Use password sign-in for those accounts.

### Requests that ask for more

A key or an organization held to zero retention refuses a request that asks for more than zero retention keeps. It never quietly records less than it was asked to:

| Request | Response |
| --- | --- |
| No `retention`, or `"retention": "none"`, no capture turned on, and no `"persist": true` | `201`: a zero-retention session. Capture fields you leave out are off, and `persist` is `false`. |
| `"retention": "private"` or `"development"` | `403 permission_denied`, `param` `retention` |
| `"capture": { "recording": true }` | `403 permission_denied`, `param` `capture.recording` |
| `"capture": { "network": "metadata" }` or `"full"` | `403 permission_denied`, `param` `capture.network` |
| `"capture": { "console": true }` | `403 permission_denied`, `param` `capture.console` |
| `"persist": true` | `403 permission_denied`, `param` `persist` |

```json
{
  "error": {
    "type": "permission_denied",
    "code": "permission_denied",
    "message": "This browser API key creates zero-retention sessions only, which cannot record video. Omit `capture.recording`, or set it off.",
    "param": "capture.recording",
    "request_id": "3f6c1a2e-9b4d-4e7a-8c21-5d0f7b9e2a14"
  }
}
```

Setting a capture field to off (`false`, or `"off"` for `network`) is always accepted, and so is `"persist": false`. From any key, a request that sends `"retention": "none"` and also turns capture on or sends `"persist": true` answers `400 invalid_request`, with `param` naming the field.

## What zero retention does not cover

Zero retention is about what Supergood keeps. It does not change what the browser handles while it works, or what is kept for other reasons:

- **Data passes through the browser's host while the session runs.** The pages the session loads, what is typed into them, and the files it handles pass through the Supergood host that runs the browser, and stream to anyone watching in a live view. An uploaded file stays in the browser's home directory, and in any page input it was set on, until the session ends, even once its stored copy is gone.
- **A profile saved earlier is kept.** A zero-retention session saves none, but it can resume an identity that another session saved, as a read-only run. That identity keeps what the other session saved (cookies, site storage, open pages and the values typed into their forms, and fingerprint) until you [purge the identity](antibrowser-identities.md#purge-an-identity). See [Read-only and throwaway sessions](antibrowser-identities.md#read-only-and-throwaway-sessions).
- **The audit log is kept.** It holds each event's type and time, who acted (the agent, a person, or Supergood), the origin of each page visited, where clicks landed, how many characters were typed (never which), the names of keys pressed (such as Enter or Tab), file ids and sizes, live link ids, the size of each identity save, and, for a proxied session, the proxy exit it used.
- **The session record is kept.** Its settings, labels, status, times, and usage stay readable, as for any session. Do not put values in labels that must not be kept.
- **Deleted data is recoverable for a short time.** Deleted files and purged profiles stay recoverable in Supergood's storage for up to 7 days after they are deleted, and are then gone for good. Nothing in the API or the dashboard reads or restores them.
- **A link already handed out keeps working.** A [live link](antibrowser-live-links.md) lets anyone with it watch the browser, or take it over, until it expires, is revoked, or the session ends.
- **What your agent receives is yours.** Page content, screenshots, and script results your agent reads over CDP or the MCP server go to your agent, and are kept wherever it keeps them.

## Related documentation

- [Browser Sessions](antibrowser-sessions.md)
- [Files](antibrowser-files.md)
- [Events](antibrowser-events.md)
- [Identity management](antibrowser-identities.md)
- [Antibrowser API overview](antibrowser-api-overview.md)
