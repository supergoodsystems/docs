# Live links

> Let a person watch a session or take over from the agent, without a Supergood login.

Source: https://dashboard.supergood.ai/api-reference/antibrowser-live-links

A live link opens a running session's browser in a web page that needs no Supergood login. Use one to let a person watch an agent work, sign in, approve a step, or get past something the agent cannot handle, and then hand the browser back.

Every session starts with one live link, returned as `live_url`, `live_link_id`, and `live_link_mode` by `POST /v1/sessions` and `GET /v1/sessions/{session_key}`. Create more links when you need a different mode, a different expiry, or a link you can revoke separately.

> **Warning: A live link is a credential**
>
> Anyone with the URL can open the session until the link expires or is revoked. Share each link only with the person who needs it, and revoke it when they are done.

## The session's own link

By default the link created with the session is **interactive**: a person can watch the browser, take it over, and answer the page's file pickers. Choose another link with `live_link` when you start the session:

| You send | The session's link |
| --- | --- |
| Left out | Lets the person take over and answer the page's file pickers. Expires in one hour. |
| `{ "mode": "view" }` | View only: the person can watch the browser but not click, type, or upload files. |
| `{ "mode": "interact", "uploads": false }` | Lets the person take over, with uploads off. |
| `false` | No link: `live_url`, `live_link_id`, and `live_link_mode` are `null`. |

`live_link` also takes `expires_in`, as below. `uploads` needs `"mode": "interact"`. A view-only link is created only on a browser that enforces view-only viewers. If the browser cannot confirm that when the session starts, the session starts without a link (`live_url` is `null`) and you can create one with the endpoint below.

## Create a live link

```bash
curl -X POST "https://api.supergood.ai/v1/sessions/$SESSION_KEY/live_links" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "view", "expires_in": 900 }'
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | string | `"interact"` | `interact` lets the person click and type. `view` shows the browser without input. |
| `expires_in` | integer | `3600` | Seconds until the link expires, 60 to 21,600. A link never outlives the session's hard timeout. |
| `uploads` | boolean | `true` | On an interactive link, lets the person answer the page's file pickers with files from their own computer. |

The response is `201`:

```json
{
  "id": "lnk_8m2k9q4c1x7h3v5b6n0d",
  "url": "https://dashboard.supergood.ai/live/lnk_8m2k9q4c1x7h3v5b6n0d#…",
  "mode": "view",
  "uploads": true,
  "created_with_session": false,
  "created_at": "2026-10-06T17:02:11.204Z",
  "expires_at": "2026-10-06T17:17:11.204Z",
  "revoked_at": null
}
```

`url` is `null` once a link is revoked or expired. `uploads` has no effect on a view-only link. The session must be running; a session that has ended answers `409 session_ended`. A `view` link answers `501 not_implemented` on a browser that cannot enforce view-only viewers.

The secret that opens the link is in the URL fragment (after `#`). Browsers do not send the fragment to servers, so it stays out of request logs. Pass the URL on whole.

## What the person sees

The live view shows the browser at the session's viewport size, scaled to fit the window, with a header showing **View only** or **Interactive** and whether a person or the agent is in control.

- **Taking control.** On an interactive link, a click or key press takes control from the agent. The session's `control.holder` becomes `human` and a `control.human` event is logged. Moving the mouse alone does not take control. The browser cannot tell which viewer took control, so `control.link_id` stays `null`.
- **Handing back.** After 20 seconds without a click or key press, control returns to the agent and a `control.agent` event is logged. There is no button to hand back early.
- **While a person is in control**, the agent can still read the page and take screenshots, but actions that change the page fail: MCP page tools return `human_in_control`, and CDP input and navigation commands fail with `-32000 human_in_control`. Retry after the person is done.
- **Files.** When the page opens a file picker on an interactive link with `uploads` on, the person sees **The page is asking for a file** with a **Choose file** button. The file comes from their own computer (up to 20 files, 30 MiB in all) and is set on the page's file input. It is logged as an upload by the person. See [Files](antibrowser-files.md#files-from-a-person-in-the-live-view).
- **Audit log.** A person's input is recorded like the agent's: their clicks and key presses appear as `action.input` events from the `human` actor, grouped every 10 seconds.

Opening a link logs a `control.viewer_joined` event with `actor_ref` `link:` followed by the link id, so the audit log shows which link was opened and when.

## List a session's live links

```bash
curl "https://api.supergood.ai/v1/sessions/$SESSION_KEY/live_links?limit=50" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

Every link of the session, including revoked and expired ones, newest first, as `{ "data": [...], "next_cursor": "..." }`. Pass `next_cursor` back as `cursor` for the next page; it is `null` on the last page. `limit` is 1 to 100 (default 20). `created_with_session` marks the link returned as `live_url`.

Listed links have no `url`, because a link's URL is a credential. It is returned once, when the link is created, and the session's own link is `live_url` on every read of the session. To find the links to revoke, look for ones with `revoked_at` `null` and `expires_at` in the future.

## Revoke a live link

```bash
curl -X DELETE "https://api.supergood.ai/v1/sessions/$SESSION_KEY/live_links/$LINK_ID" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

Answers `204`, and logs a `live_link.revoked` event. Revoking an already revoked link also answers `204`. A link id that is not on this session answers `404 live_link_not_found`.

Revoking stops the link from opening and closes it for anyone who has it open, right away. If the browser cannot be reached at that moment, it closes the link's viewers at its next check, within about 10 seconds. An expired link closes the same way, and stopping the session closes every viewer. The page then shows **Live view unavailable**.

Revoking the link created with the session removes `live_url` from the session for good. Create another link if you need one.

## Embed the live view

The live view can run in an `iframe` in your own application. Add `ui=minimal` as a query parameter, before the fragment, to hide the header:

```text
https://dashboard.supergood.ai/live/lnk_8m2k9q4c1x7h3v5b6n0d?ui=minimal#…
```

The embedded page posts messages to its parent window. Every message has `source: "supergood-live"`:

| Type | Other fields | Sent when |
| --- | --- | --- |
| `ready` | `mode`: `view` or `interact` | The viewer has connected. |
| `control_changed` | `holder`: `agent`, `human`, or `null` | On connect, and when a later access check sees a different holder. It is not sent at the moment control changes. |
| `ended` | `reason`: an error code such as `session_ended` or `live_link_not_found` | The link was revoked or expired, or the session ended. |

```javascript
window.addEventListener('message', (event) => {
  if (event.data?.source !== 'supergood-live') return;
  if (event.data.type === 'ended') closeLiveViewPanel();
});
```

`ui=minimal` only hides the header. It does not change what the link allows.

## Limitations

- **View-only is enforced by the browser.** The browser drops every input from a `view` link's viewer, whatever the client sends, and its access token cannot reach CDP, the MCP page tools, or uploads. Anyone with the URL can still watch everything the browser shows, so treat a view link as a credential too.
- **Dashboard viewers are always interactive.** **Open live view** on the session's page in the dashboard opens an interactive view for the signed-in member, logged as a `control.viewer_joined` event.

## Related documentation

- [Sessions](antibrowser-sessions.md)
- [Events](antibrowser-events.md)
- [Antibrowser MCP server](antibrowser-mcp.md)
