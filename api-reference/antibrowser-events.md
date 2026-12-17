# Events

> Read a session's audit log: navigations, actions, control changes, files, and lifecycle.

Source: https://dashboard.supergood.ai/api-reference/antibrowser-events

Every session has an ordered audit log. Supergood writes the lifecycle events, such as the session starting, ending, and saving its identity, and the browser reports what happens in it: navigations, agent and human actions, control changes, and files. The same log appears as **Audit Log** on the session's page in the dashboard, synced to the recording.

## Read events

```bash
curl "https://api.supergood.ai/v1/sessions/$SESSION_KEY/events?types=navigation,control&limit=100" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

| Parameter | Description |
| --- | --- |
| `types` | Comma-separated event types or families. A family is the part before the first dot: `action` matches every `action.*` event. |
| `actors` | Comma-separated actors: `agent`, `human`, `system`. |
| `after` | An event id. Only events after it are returned. It must be an event of this session. |
| `limit` | Page size, 1 to 1,000 (default 100). |

Events come oldest first, as `{ "data": [...], "next_after": "..." }`:

```json
{
  "data": [
    {
      "id": "evt_5m2k9q4c1x8h3v7b6n0w",
      "seq": 7,
      "session": "sess_4f8k2m9q1x7c3v5b6n0p",
      "at": "2026-10-06T17:03:02.511Z",
      "type": "navigation.committed",
      "actor": "agent",
      "actor_ref": "cdp",
      "recording_offset_ms": 51307,
      "data": { "tab": 1, "url": "https://example.com/orders?page=2" }
    },
    {
      "id": "evt_6n3k9q4c1x8h3v7b6m0x",
      "seq": 9,
      "session": "sess_4f8k2m9q1x7c3v5b6n0p",
      "at": "2026-10-06T17:03:40.020Z",
      "type": "control.human",
      "actor": "human",
      "actor_ref": "live",
      "recording_offset_ms": 88816,
      "data": { "holder": "human" }
    }
  ],
  "next_after": null
}
```

`next_after` is the id to pass as `after` for the next page, or `null` when there are no more events right now. Events stay readable after the session ends.

## Follow a running session

To follow new events, keep the id of the last event you received and pass it as `after` on the next request:

```javascript
let after = null;

async function poll(sessionKey) {
  const params = new URLSearchParams({ limit: '500' });
  if (after) params.set('after', after);
  const res = await fetch(
    `https://api.supergood.ai/v1/sessions/${sessionKey}/events?${params}`,
    { headers: { Authorization: 'Bearer ' + process.env.SUPERGOOD_BROWSER_KEY } }
  );
  const page = await res.json();
  for (const event of page.data) handle(event);
  if (page.data.length) after = page.data[page.data.length - 1].id;
}
```

The browser reports events in batches about once a second, so a new event can take a few seconds to appear. There is no streaming endpoint; poll at a pace that fits within the [request limit](antibrowser-api-overview.md#rate-and-concurrency-limits).

## The event object

| Field | Description |
| --- | --- |
| `id` | The event id (`evt_…`). Use it with `after`. |
| `seq` | The event's position in the session's log. Sequence numbers start at 1 and have no gaps, even when events are written concurrently. |
| `session` | The session key. |
| `at` | When it happened. |
| `type` | What happened. See [Event types](#event-types). |
| `actor` | `agent`, `human`, or `system`. |
| `actor_ref` | More detail about the actor, when known. See [Actors](#actors). |
| `recording_offset_ms` | The event's position in the session's [recording](antibrowser-recordings.md), in milliseconds. |
| `data` | Type-specific details. |

## Actors

| Actor | Actor ref | Who |
| --- | --- | --- |
| `agent` | `api:` followed by the API client id | A request to the Antibrowser API, such as a stop or a new live link. |
| `agent` | `key:` followed by the browser API key id | The same, made with a [browser API key](antibrowser-api-overview.md#browser-api-keys). |
| `agent` | `cdp` or `mcp` | An action through the CDP connection or an MCP page tool. |
| `human` | `live` | Input from a person in a live view. |
| `human` | `link:` followed by the live link id | A person who opened a live link. |
| `human` | `user:` followed by the user id | A dashboard member who opened the live view or stopped the session. |
| `system` | Usually `null`. When a purge stops a session, its `session.ended` event has the purging client's `api:` ref. | Supergood itself: lifecycle changes, timeouts, identity saves, control returning to the agent. |

## Event types

Written by Supergood:

| Type | Actor | Data |
| --- | --- | --- |
| `session.starting` | system | `status` |
| `session.running` | system | `status`, `cold_start` |
| `session.egress` | system | `region`, `type`, `exit_ip`, `exit_region`, `timezone` for a proxied session (proxy exits are coming soon) |
| `session.ended` | whoever ended it | `status`, `ended_reason` |
| `identity.saved` | system | `identity`, `kind`, `bytes`, and `applied`: whether the save replaced the identity's saved profile. See [Identity management](antibrowser-identities.md#parallel-sessions). |
| `live_link.created` | agent or system | `link_id`, `mode`, `expires_at` |
| `live_link.revoked` | agent | `link_id` |
| `control.viewer_joined` | human | `mode`, and `link_id` for a live link or `via: "dashboard"` for the dashboard's live view |
| `file.uploaded` | agent or human | `file_id`, `name`, `bytes` |

Reported by the browser:

| Type | Actor | When |
| --- | --- | --- |
| `navigation.committed` | Whoever acted on the tab in the previous 2 seconds, otherwise system | A tab's main frame navigated. `data` has `tab` and `url`. |
| `action.navigate`, `action.click`, `action.type`, `action.key`, `action.scroll`, `action.select`, `action.tab_open`, `action.tab_close`, `action.dialog` | agent | A CDP command or MCP page tool acted on the page. |
| `action.upload` | agent or human | Files were set on a file input, by the agent or by a person through the live view's file picker. |
| `action.script` | agent | A CDP client ran script in the page. Grouped every 10 seconds. |
| `action.input` | human | A person clicked or typed in a live view. Grouped every 10 seconds. |
| `control.human`, `control.agent` | human, system | Control passed to a person, or back to the agent. |
| `file.downloaded` | agent or human | The browser finished a download. `data` has `file_id`, `name`, and `bytes`. |
| `recording.ready` | system | The session's video was delivered. |

Any `action.*` event counts as activity for the session's idle timeout.

## What events do not contain

Event `data` never includes typed text or form values. URLs lose any user name and password, and the values of query parameters whose names suggest a secret (such as `token`, `code`, `key`, `password`, `sig`, or `session`) are replaced with `•`.

A [zero-retention](antibrowser-sessions.md#zero-retention) session (`retention: "none"`) keeps less. Each of its events keeps its `id`, `seq`, `at`, `type`, `actor`, and `recording_offset_ms`, and only the `data` fields below, each checked for its kind of value: a number, `true` or `false`, a known value (such as a `status`, a `kind`, or a mouse `button`), or an id (`file_…`, `lnk_…`, `idn_…`). A field that does not pass is left out, whoever wrote the event: Supergood or the browser.

| Events | Data kept |
| --- | --- |
| `navigation.committed`, `action.navigate`, `action.tab_open` | `tab`, `url` cut to its origin, and `kind` |
| `action.click`, `action.scroll`, `action.drag` | `tab`, `x`, `y`, `button`, `double`, `direction`, `to`, `count` |
| `action.type`, `action.script` | `tab`, `chars`, `submit`, `count` |
| `action.key` | `tab`, and `key` when it is a named key or a shortcut (below) |
| `action.select`, `action.upload`, `action.dialog`, `action.tab_close`, `action.input` | `tab`, `count`, `accept`, `via`, `kind` |
| `file.uploaded`, `file.downloaded` | `file_id` and `bytes`, never the file's name |
| `control.human`, `control.agent`, `control.viewer_joined`, `live_link.created`, `live_link.revoked` | `holder`, `link_id`, `mode`, `via`, `expires_at`, `viewers_closed` |
| `control.requested` | `reason` when it is `captcha`, `verification`, `sign_in`, `payment`, `decision`, or `review`, never a `note` |
| `session.*`, `identity.saved` | The fields listed in [Event types](#event-types) |

- A URL keeps only its scheme, host, and port: `https://shop.example.com/cart?item=4` is kept as `https://shop.example.com`. A value that is not an `http`, `https`, `ws`, or `wss` URL is left out.
- `action.key` keeps a key only when it types nothing, such as `Enter`, `Shift+Tab`, `ArrowLeft`, or `F5`, or when it is a letter, digit, or Space pressed with Control, Alt, or Meta, such as `Control+a`. A key that types a character, and anything that is not the name of a key, is left out.
- `actor_ref` is kept only in the forms Supergood and the browser write, such as those listed under [Actors](#actors). Anything else reads as `null`.
- Other event types keep only fields of the same kinds, such as a tab, a count, a duration, a known reason, a host name, or a URL's origin. `network.request` and `console.message` keep no `data`, and neither does a new event type until Supergood lists its fields.

A session at `development` [retention](antibrowser-sessions.md#retention) captures more than its events: its HTTP traffic is kept with headers, cookies, and bodies as sent (only the proxy's own credentials removed), along with page interactions, the values typed into them, and snapshots of the pages. Its [HAR](antibrowser-recordings.md#download-a-har) and the recordings made from it hold that traffic unredacted.

These types are defined but not reported by the current browser fleet: `captcha.detected`, `captcha.solved`, `captcha.failed`, `network.request`, `console.message`, `control.requested`, and `control.viewer_left`. Filtering on them returns no events.

## Errors

| Status | Code | When |
| --- | --- | --- |
| `400` | `invalid_request` | `after` is not an event of this session. |
| `404` | `session_not_found` | No such session in your organization. |

## Related documentation

- [Recordings](antibrowser-recordings.md)
- [Live links](antibrowser-live-links.md)
- [Antibrowser MCP server](antibrowser-mcp.md)
