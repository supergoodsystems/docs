# Antibrowser MCP server

> Connect an MCP client so an AI agent can start, drive, inspect, and stop hosted browsers.

Source: https://dashboard.supergood.ai/api-reference/antibrowser-mcp

The Antibrowser MCP Server gives an AI agent hosted browsers as tools. The agent starts a session, reads the page as an accessibility snapshot, clicks and types by element reference, hands the browser to a person when it needs help, and stops the session when it is done. No CDP code is needed, and the agent can work with sessions you start through the [Antibrowser API](antibrowser-api-overview.md).

| Setting | Value |
| --- | --- |
| URL | `https://mcp.supergood.ai/mcp/browser` |
| Transport | Streamable HTTP |
| Authentication | OAuth, a browser API key from [**Antibrowser Sessions > API keys**](https://dashboard.supergood.ai/antibrowser-sessions/api-keys), or the organization Basic Auth Token |
| Access | Every organization except a sandbox no person has claimed |

This is a separate endpoint from the integrations [MCP server](mcp-server.md). Service-account MCP keys are not accepted here, and an OAuth connection must be approved for this URL: a token for another Supergood MCP server is refused.

## Connect a client

A client that supports OAuth needs only the URL. Leave out the `Authorization` header, start the client's sign-in, and approve the connection in the dashboard, as in [Connect an MCP client with OAuth](mcp-server.md#connect-a-client).

Otherwise, send a browser API key as a bearer token. [**Antibrowser Sessions > API keys**](https://dashboard.supergood.ai/antibrowser-sessions/api-keys) shows this configuration, with the key filled in, when the key is created. The organization Basic Auth Token from [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys) also works: send `Authorization: Basic` followed by the token instead. See [Authenticate](antibrowser-api-overview.md#authenticate).

Session tools call the Antibrowser API with the credential the client sends, so a label-scoped key sees the same sessions here as through the API. See [Who can see a session](antibrowser-api-overview.md#who-can-see-a-session).

A browser API key sent to `https://mcp.supergood.ai/mcp` is served exactly as this server serves it, with these tools under their own names.

### Claude Code

```bash
claude mcp add --transport http supergood-browser \
  https://mcp.supergood.ai/mcp/browser \
  --header "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

### JSON configuration

Clients that read an `mcpServers` file, such as Claude Code's `.mcp.json`, take:

```json
{
  "mcpServers": {
    "supergood-browser": {
      "type": "http",
      "url": "https://mcp.supergood.ai/mcp/browser",
      "headers": {
        "Authorization": "Bearer sgbk_YOUR_KEY"
      }
    }
  }
}
```

| Response | Cause |
| --- | --- |
| `401` | The `Authorization` header is missing, the browser API key is invalid, revoked, or expired, the Basic Auth Token is invalid, or the OAuth token has expired, was revoked, or was issued for another Supergood MCP server. |
| `403` | Your organization was deleted, or is a sandbox no person has claimed. |
| `404` with `Session not found` | The client sent an `Mcp-Session-Id` from an older connection. Reconnect without it. |
| `429` | A request limit was reached. Wait for `Retry-After`. |

The server keeps no MCP transport session. Every tool except `session_start`, `session_list`, `usage`, and the identity tools takes a `session_key`, so clients that drop `Mcp-Session-Id` work, and one agent can drive several browsers at once.

## Tools

The server registers 30 tools. Session tools call the Antibrowser API with your credentials. Page tools act on the session's browser. Docs tools read these docs.

### Session tools

| Tool | What it does |
| --- | --- |
| `session_start` | Start a browser and return its `session_key`, `identity_key`, and `live_url`. Takes `identity_key`, `persist`, `region` and `proxy_type` (proxy exits are coming soon), `viewport`, `timeout`, `idle_timeout`, `recording`, `retention`, `labels`, `allow_domains`, `block_domains`, and `idempotency_key`, with the same meaning as [starting a session](antibrowser-sessions.md#start-a-session). `network_capture` is the API's `capture.network`: `off`, `metadata` (the default: requests without their bodies), or `full` (requests with their bodies; use it for a session you will run **Generate from recording** on). With a [zero-retention](antibrowser-sessions.md#zero-retention) key or organization, leave out `recording`, `network_capture` and `retention` (or send `none`), and do not send `persist: true`. `live_link` is `interact` (the default: `live_url` lets a person watch and take over), `view` (they can only watch), or `none`. |
| `session_get` | Status, identity, who holds control, timeouts, usage, and a fresh `live_url` with its `live_link_mode`. |
| `session_list` | Your organization's sessions, newest first. Takes `status`, `limit`, and `cursor`. |
| `session_stop` | Stop the browser. The identity is saved unless the session is read-only. Safe to call twice. |
| `live_link` | Create a live link for a person to watch (`view`) or drive (`interact`). Takes `mode` and `expires_in`. |
| `live_link_list` | The session's live links, newest first, without their URLs: mode, uploads, expiry, and whether each is revoked. Takes `limit` and `cursor`. |
| `live_link_revoke` | Revoke a live link by `link_id`. |
| `files` | List the session's uploads and downloads, or read one: text up to 100 KB and PNG, JPEG, WebP, or GIF images up to 2 MB come back inline. |
| `events` | The audit log, oldest first. Takes `types`, `actors`, `after`, and `limit`. |
| `recording` | Recording status, a signed `mp4_url` once it is ready, and the `dashboard_url`. |
| `identity_list` | Your organization's identities, newest first. Purged ones are left out; `purged: true` lists only those. Takes `limit` and `cursor`. |
| `identity_get` | An identity's active sessions, last save, viewport, and (coming soon) pinned proxy exit. |
| `identity_purge` | Permanently delete an identity and stop its sessions. Refuses unless `confirm: true`. |
| `usage` | Sessions, browser seconds, CAPTCHA solves, and proxy bytes for your organization, in total and per UTC day. Takes `since` and `until`; the default is this calendar month. See [Usage](antibrowser-api-overview.md#usage). |

### Page tools

| Tool | What it does |
| --- | --- |
| `tabs` | List, open (`new`, with `url`), switch to (`select`), or `close` tabs. Tab numbers stay the same for the whole session. |
| `navigate` | Load a URL, or `back` / `forward`, wait for the page to settle, and return the page with the first part of its snapshot. |
| `snapshot` | An accessibility snapshot of a tab with element refs, up to 20,000 characters per call with a `cursor` for the rest. |
| `find` | Snapshot lines that match `text` or a `regex`, with their refs. Cheaper than paging a large snapshot. |
| `screenshot` | A JPEG of the viewport, the `full_page`, or one element by `ref`, scaled to at most 1,568 pixels on the long edge. |
| `click` | Click an element by `ref`, optionally with `button` and `double`. |
| `type` | Fill a field by `ref` with `text`. `submit` presses Enter afterwards. |
| `press_key` | Press a key or chord, such as `Enter`, `Escape`, or `Control+A`. |
| `select_option` | Choose options of a select element by value or label. |
| `scroll` | Scroll an element into view by `ref`, or the page `up` or `down`. |
| `wait_for` | Wait until `text` appears, `text_gone` disappears, or the `url` matches, for up to `timeout_s` (at most 40) seconds. |
| `handle_dialog` | Accept or dismiss an open alert, confirm, or prompt. |
| `upload_file` | Set a file input, by `ref`, to files uploaded to the session with the [Files API](antibrowser-files.md#upload-a-file). Takes `file_id` or `file_ids`. |
| `evaluate_js` | Registered, but not available yet: the current browser fleet answers `invalid_request`. It is meant to run a JavaScript expression in the page and return its value as JSON. |

Page tools take an optional `tab`. Without it, they act on the tab used last.

### Docs tools

| Tool | What it does |
| --- | --- |
| `search_docs` | Search these docs and return the best-matching sections. |
| `get_docs_page` | Read a docs page, or one section of it, as markdown. |

## Element refs

`snapshot`, `navigate`, and `find` return elements with refs such as `t1.s4.e12`: tab 1, snapshot 4, element 12. Pass a ref to `click`, `type`, `select_option`, `scroll`, `screenshot`, or `upload_file`.

- A bare ref such as `e12` means that element in the latest snapshot of the tab the call acts on.
- Refs expire when that tab is snapshotted again. An old ref fails with `stale_ref`; take a new snapshot.
- Refs inside frames carry a frame part, such as `t1.s4.f1e3`. Pass them as returned.

## Example: from start to stop

A typical run, shown as tool calls and arguments:

| Step | Tool | Arguments |
| --- | --- | --- |
| 1. Start a browser | `session_start` | `{ "labels": { "task": "order-lookup" }, "idle_timeout": 600 }` |
| 2. Open the site | `navigate` | `{ "session_key": "sess_…", "url": "https://portal.example.com/login" }` |
| 3. Find the form | `find` | `{ "session_key": "sess_…", "text": "Email" }` |
| 4. Fill it in | `type` | `{ "session_key": "sess_…", "ref": "e14", "text": "ops@example.com" }` |
| 5. Ask a person to finish MFA | `live_link` | `{ "session_key": "sess_…", "mode": "interact", "expires_in": 900 }` |
| 6. Wait for the result | `wait_for` | `{ "session_key": "sess_…", "text": "Orders", "timeout_s": 40 }` |
| 7. Check the page | `screenshot` | `{ "session_key": "sess_…" }` |
| 8. Review what happened | `events` | `{ "session_key": "sess_…", "types": ["navigation", "control"] }` |
| 9. Finish | `session_stop` | `{ "session_key": "sess_…" }` |
| 10. Get the video | `recording` | `{ "session_key": "sess_…" }` |

`session_start` answers with a short summary the agent can act on, and the full session object as structured content:

```text
Started session sess_4f8k2m9q1x7c3v5b6n0p (running).
- Identity: idn_7h2k9m4q1x8c3v5b6n0r
- Retention: private (capture redacted)
- Network capture: metadata
- Live view (share with a person to watch or take over): https://dashboard.supergood.ai/live/lnk_…#…

Next: navigate to a URL, then snapshot.
```

Only page tools that change the page (`navigate`, `click`, `type`, `press_key`, `select_option`, `scroll`, `handle_dialog`, `upload_file`, and `tabs` with `new` or `close`) count as activity for the idle timeout. Reading the page, screenshots, and `wait_for` do not, so the example raises `idle_timeout` to 600 seconds to leave room for the person in step 5.

To continue later with the same cookies, call `session_start` with `identity_key` set to the identity from step 1. [Identity management](antibrowser-identities.md) explains saves, parallel sessions, and purging.

## Results and errors

Every tool returns a short text block for the agent and, where useful, `structuredContent` with the JSON. Screenshots return image content.

Errors are tool results with `isError: true`. The text reads `### Error` followed by `code: message`, and `structuredContent.error` uses the [Antibrowser API error envelope](antibrowser-api-overview.md#errors). The codes an agent most often needs to handle:

| Code | What to do |
| --- | --- |
| `browser_starting` | The browser is not ready yet. Call the tool again in a few seconds. |
| `human_in_control` | A person is driving through a live link. Reading the page and screenshots still work. Wait, then retry. |
| `stale_ref` | The ref is from an older snapshot. Take a new snapshot and use its refs. |
| `modal_state_blocking` | A dialog is open. Call `handle_dialog`. |
| `element_not_interactable`, `element_obscured` | The element cannot be clicked right now. Scroll, close what covers it, or wait. |
| `navigation_failed` | The page did not load. |
| `session_ended` | The session is over. Start a new one. |
| `file_pending` | An upload by URL is still being fetched. Retry with the same file id. |
| `rate_limited` | Too many calls. Wait `retry_after` seconds. |
| `unavailable`, `timeout` | The browser did not answer. Retry shortly; if the session has ended, the next call says so. |

`wait_for` that runs out of time is not an error. It returns `status: "still_waiting"`; call it again to keep waiting.

## Limits

| Limit | Value |
| --- | --- |
| Requests per IP address, before authentication | 3,000 per minute |
| Requests per organization | 1,000 per minute |
| Page-tool calls per session | 120 per minute |

Session limits, such as the concurrent-session limit and timeouts, are the same as in the [Antibrowser API](antibrowser-api-overview.md#rate-and-concurrency-limits).

## Limitations

- **Uploading bytes.** MCP clients cannot send file contents. Upload files with the [Files API](antibrowser-files.md#upload-a-file), then set them on a file input with `upload_file`. Downloads cannot be set on a file input.
- **Reading files.** `files` returns small text and image files inline. Fetch other files from the Files API.
- **CAPTCHAs.** The `click` tool's description tells agents not to click CAPTCHA widgets, but automatic CAPTCHA solving is not available yet. Create an interactive `live_link` and ask a person instead.
- **`evaluate_js`** is registered but not supported by the current browser fleet. Calls answer `invalid_request`.
- **Typed text** from `type` is never stored in the session's events.

## Recording for an integration

To build an integration from a session, start it with `network_capture: "full"` and `retention: "development"`. Full capture keeps request and response bodies, which the build needs; development retention keeps them as the site sent them. Label the session with what it shows (for example `flow=quote`): by default the labels become the recording's name, and the Project Workspace assistant reads them. Do one action per session. When the session has ended, import it with the builder MCP server's `import_sessions` (see [Builder MCP server](mcp-server.md#builder-mcp-server)) or with Generate from recording on the session's page.

## Related documentation

- [Working with the Antibrowser](working-with-antibrowser.md)
- [Sessions](antibrowser-sessions.md)
- [Live links](antibrowser-live-links.md)
- [Identity management](antibrowser-identities.md)
- [MCP server](mcp-server.md)
