# Identity management

> Carry logins and fingerprints between browser sessions: create, reuse, inspect, and purge identities.

Source: https://dashboard.supergood.ai/api-reference/antibrowser-identities

An identity is the state a browser carries from one session to the next: its cookies, site storage, and fingerprint, plus the viewport it uses and, once proxy exits are released (coming soon), its proxy exit. Reusing an identity lets a later session pick up where the last one stopped, still signed in to the sites it used and looking like the same device.

Every session runs on exactly one identity. You never create identities directly: a session started without `identity_key` creates a new one, and a session started with `identity_key` continues an existing one.

## Identity keys and session keys

| | Session key | Identity key |
| --- | --- | --- |
| Format | `sess_…` | `idn_…` |
| Names | One run of one browser | The browser state carried between runs |
| Lasts | Until the session ends (its record is kept) | Until you purge it |
| Use it to | Drive, watch, inspect, and stop that session | Start later sessions with the same state |
| As `identity_key` when starting a session | Continues the identity that session used | Continues that identity |

Store the `identity_key` from the response of the first session alongside the account or task it belongs to. Passing a previous session key also works, and resolves to that session's identity.

## What an identity keeps

| State | Saved when | Notes |
| --- | --- | --- |
| Browser profile: cookies, site storage, and fingerprint | A persisting session ends | Replaced as a whole by each save. Restored when a session starts. |
| Proxy exit: `region`, `type`, and the pinned `exit_ip` | A persisting proxied session starts | **Coming soon.** Later sessions will reuse the exit IP. See [Choose a proxy exit](antibrowser-sessions.md#choose-a-proxy-exit). |
| Viewport | The identity is created | A session can set its own viewport without changing the identity's. |

Files, recordings, events, live links, labels, and timeouts belong to each session, not to the identity.

## The identity lifecycle

This walkthrough starts a session with a new identity, saves it, reuses it, inspects it, and purges it.

**Step 1: Start with a new identity**

```bash
curl -X POST https://api.supergood.ai/v1/sessions \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "labels": { "account": "ops@example.com" } }'
```

The response's `identity_key` is the new identity. `identity.resumed_from` and `identity.saved_at` are `null`. Sign in to the site you need over CDP, with MCP tools, or through the `live_url`.

**Step 2: Stop the session to save the identity**

```bash
curl -X POST "https://api.supergood.ai/v1/sessions/$SESSION_KEY/stop" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

Stopping saves the browser profile before the response arrives. The session's audit log gets an `identity.saved` event, and the identity's `saved_at` is set to the moment the browser stopped. A session that ends by timeout saves the same way.

**Step 3: Reuse the identity in a later session**

```bash
curl -X POST https://api.supergood.ai/v1/sessions \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "identity_key": "idn_7h2k9m4q1x8c3v5b6n0r" }'
```

The new session restores the saved profile before it is handed out, so the site sees the same cookies and fingerprint. `identity.resumed_from` shows the key you passed. Once proxy exits are released (coming soon), a session will also use the identity's pinned proxy exit.

**Step 4: Inspect the identity**

```bash
curl "https://api.supergood.ai/v1/identities/idn_7h2k9m4q1x8c3v5b6n0r" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

See [Inspect an identity](#inspect-an-identity) for the fields.

**Step 5: Purge the identity when you are done with it**

```bash
curl -X DELETE "https://api.supergood.ai/v1/identities/idn_7h2k9m4q1x8c3v5b6n0r" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

Answers `204`. A later session that passes this identity answers `410 identity_gone`.

## When state is saved and restored

**Restored** when a session starts, from the identity's latest save. A new identity, or one that has never been saved, starts with a clean profile.

**Saved** when a persisting session ends, however it ends: `POST /stop`, **Stop session** in the dashboard, the MCP `session_stop` tool, the hard timeout, or the idle timeout. The stop request returns after the save has been delivered or has failed. To confirm a save, read the session's `identity.saved` event (`applied: true`) or compare the identity's `saved_at`.

**Not saved:**

- During a session. There are no checkpoints, so changes are saved only when the session ends.
- When a browser stops responding before its session ends. The identity keeps its previous save.
- By sessions started with `"persist": false`.
- By sessions that were stopped because their identity was purged.

If you resume an identity that a session that just ended is still saving, `POST /v1/sessions` waits up to 30 seconds for the save, then answers `409 identity_saving` with `retry_after`. A read-only resume (`"persist": false`) does not wait, and restores whichever save is held at that moment.

## Read-only and throwaway sessions

`"persist": false` turns a session into a read-only run:

- **With `identity_key`,** the session restores the identity but never saves it, and never changes its pinned proxy exit (proxy exits are coming soon). Changes it makes, such as signing out, are discarded when it ends.
- **Without `identity_key`,** the session gets a throwaway identity that is purged when the session ends. Like any [purge](#purge-an-identity), it stops every session still using the identity, so a session that resumed the throwaway identity while its first session ran is stopped too. Starting a session with its key answers `410 identity_gone`.

A [zero-retention](antibrowser-sessions.md#zero-retention) session is always a read-only run: its `persist` is `false`, also when the request leaves `persist` out, and a request that sends `"persist": true` for one is refused. So a zero-retention session started without `identity_key` always runs on a throwaway identity, and one started with `identity_key` reads that identity and leaves it as it was.

## Parallel sessions

Several sessions can run on one identity at the same time, up to your organization's concurrent-session limit.

- Each session restores the identity's latest save when it starts. Nothing syncs between sessions while they run: a cookie set in one is not visible in another.
- Each persisting session saves when it ends, and a save replaces the whole profile. A save is applied only if it was captured after the save the identity already holds, so the session that ends last wins, and a delayed save from a browser that was cut off cannot overwrite newer state.
- Saves are not merged. If two sessions sign in to different sites in parallel, only the profile of the session that ends last is kept.
- A save that arrives after a newer one is discarded, and its `identity.saved` event shows `applied: false`.
- **Coming soon.** Proxied sessions on the identity will share its pinned exit IP.
- The identity's `active_sessions` lists every session using it right now.

For parallel work, keep one writer. Run one persisting session that signs in and keeps the identity current, and run the parallel workers with `"persist": false` so they read the signed-in state without overwriting each other's saves.

## Inspect an identity

```bash
curl "https://api.supergood.ai/v1/identities/$IDENTITY_KEY" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

```json
{
  "id": "idn_7h2k9m4q1x8c3v5b6n0r",
  "identity_key": "idn_7h2k9m4q1x8c3v5b6n0r",
  "created_at": "2026-10-06T17:02:03.918Z",
  "last_used_at": "2026-10-07T09:14:22.031Z",
  "saved_at": "2026-10-06T17:09:47.112Z",
  "active_sessions": ["sess_3c8k2m9q1x7h4v5b6n0q"],
  "held_by": "sess_3c8k2m9q1x7h4v5b6n0q",
  "meta": {
    "proxy": null,
    "viewport": { "width": 1440, "height": 900 }
  },
  "sessions": 4,
  "service_accounts": [],
  "purged_at": null,
  "expires_at": "2026-11-06T09:14:22.031Z"
}
```

| Field | Description |
| --- | --- |
| `id`, `identity_key` | The identity key. Both fields hold the same value. |
| `created_at` | When the first session created it. |
| `last_used_at` | When a session on it last started. |
| `saved_at` | When the browser state it holds was captured. `null` if it has never been saved. |
| `active_sessions` | Keys of the sessions using it right now, newest first. |
| `held_by` | Deprecated. The newest entry of `active_sessions`, or `null`. |
| `meta.proxy` | **Coming soon.** The pinned proxy exit, or `null` for the default egress. Today it is `null`. |
| `meta.viewport` | The viewport sessions use unless they set their own. |
| `sessions` | How many sessions have used it. |
| `service_accounts` | IDs of the [service accounts it backs](#identities-and-service-accounts): purging the identity signs them out. `null` for a label-scoped browser API key. |
| `purged_at` | When it was purged, or `null`. |
| `expires_at` | 30 days after it was last used. Unused identities are not deleted automatically yet, so treat this as informational. `null` once purged. |

This endpoint takes identity keys only; a session key answers `404 identity_not_found`. To find the sessions that used an identity, list sessions with `GET /v1/sessions?identity=idn_…`.

## List identities

```bash
curl "https://api.supergood.ai/v1/identities?limit=50" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

| Parameter | Description |
| --- | --- |
| `purged` | Purged identities are left out by default. `true` lists only purged ones, including the throwaway identities of read-only sessions. |
| `limit` | Page size, 1 to 100 (default 20). |
| `cursor` | The `next_cursor` from the previous page. |

Identities come newest first, as `{ "data": [...], "next_cursor": "..." }`, each in the shape [Inspect an identity](#inspect-an-identity) returns. `next_cursor` is `null` on the last page. A label-scoped browser API key lists only the identities with at least one session it can see.

## Purge an identity

```bash
curl -X DELETE "https://api.supergood.ai/v1/identities/$IDENTITY_KEY" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

Purging is permanent. It answers `204`, in this order:

1. Marks the identity purged, so no save can land after this point.
2. Stops every session using it. Their final saves are refused, and their `session.ended` events have the `system` actor.
3. Deletes the saved browser profile.
4. Deletes the integration logins captured from it for the service accounts it backs.

| After a purge | Behavior |
| --- | --- |
| Starting a session with the identity key, or with a key of a session that used it | `410 identity_gone` |
| `GET /v1/identities/{identity_key}` | Still answers, with `purged_at` set |
| Sessions that used it | Their records, events, recordings, and files are kept |
| Integration runs on a service account it backs | `401` with `reason: "identity_gone"`. Bind another identity to the account. |
| Purging again | `204`, with no further effect |

A purge stops the identity's running sessions one at a time and each stop can take more than a minute, so allow a long client timeout when sessions may be running. If the request times out, the purge is usually already in effect: check `purged_at` with `GET /v1/identities/{identity_key}`.

## Organization scope and sensitive state

Identities belong to your organization, and credentials from another organization get `404`. The organization Basic Auth Token and browser API keys without a label scope can resume, inspect, or purge any of your identities. A label-scoped browser API key sees an identity only when it can see at least one session that used it, and can purge it only when it can see every session that used it; otherwise the purge answers `403 permission_denied`. See [Who can see a session](antibrowser-api-overview.md#who-can-see-a-session).

An identity's saved profile holds whatever the browser stored, including session cookies for accounts it signed in to. Anyone with an identity key and a credential that can see the identity can start a session that is signed in as those accounts, and integration runs on a service account the identity backs use one of those logins. Treat identity keys accordingly, and purge an identity when the account it holds is retired or its access should end.

- Supergood stores the saved profile under your organization and hands it only to the session's browser, through a short-lived link, when the session starts.
- The API never returns the saved profile, and there is no endpoint to download or edit it.
- Supergood reads nothing out of an identity unless you bind it to a service account. What a binding reads is described below.
- Session events never include typed text or form values. See [Events](antibrowser-events.md#what-events-do-not-contain).

### Identities and service accounts

Browser identities and [service accounts](../guides/platform-authentication.md) solve different problems:

| | Browser identity | Service account |
| --- | --- | --- |
| Holds | Browser state: cookies, storage, fingerprint, and (coming soon) proxy exit | Credentials: email address, password, MFA phone number or TOTP secret |
| Used by | Browser sessions you drive | Supergood integrations, which sign in on your behalf |
| Signing in | Your agent, or a person in a live view, signs in. The identity keeps the resulting session. | Supergood signs in with the stored credentials. |
| When a login expires | Sign in again in a new session | Run the auth integration again |

An identity never signs in by itself. You can let a service account take its integration login from an identity instead of a password: bind the identity to the account with `browserIdentityKey` (see [Back an account with a browser identity](service-accounts.md#back-an-account-with-a-browser-identity)). Binding is the opt-in, one account at a time. When a run on that account needs a login, Supergood:

1. Starts a read-only session on the identity (`"persist": false`, with the label `purpose: integration-auth`). It restores the newest save, counts toward your concurrent-session limit, is billed like any session, and records no video and no network traffic.
2. Opens the one page the integration names, and keeps one request that page sends: its URL, its request headers (including the cookies the browser sends to that site), and the response.
3. Stops the session without saving, so the identity itself is never changed.
4. Stores that one request as the account's login, as it stores a login made with a password, for up to 30 days.

Supergood does not read cookies or storage for other sites, and does not read the saved profile itself. Binding another identity, unbinding, changing the account's credentials, or deleting the account deletes its stored login, and so does purging the identity.

## Reuse an identity or start fresh

| Situation | Recommendation |
| --- | --- |
| The same account on the same site, over time | Reuse one identity per account, so the site keeps seeing the same device and IP and you avoid repeated sign-ins and MFA. |
| A different account, even on the same site | Use a separate identity. Signing a second account into one identity replaces or mixes its cookies. |
| A one-off task that does not sign in | Start without `identity_key`, and use `"persist": false` for a throwaway identity. |
| Many workers reading the same signed-in state | Keep one persisting writer and run the workers with `"persist": false`. |
| A site starts challenging or flagging the account | Purge the identity and start a new one, after checking why it was flagged. |
| The account was retired or its password changed | Purge the identity. |
| You need a different region (proxy exits, coming soon) | Keep each identity in one region. Moving it (`identity_region_changed`) changes its IP, and sites may ask it to sign in again. |

## Limitations

- An identity is saved only when a session ends; there are no mid-session saves.
- Saves from parallel sessions are not merged; the last to end wins.
- `expires_at` is reported, but unused identities are not deleted automatically.
- Purging an identity with many running sessions can take several minutes.

## Related documentation

- [Working with the Antibrowser](working-with-antibrowser.md)
- [Sessions](antibrowser-sessions.md)
- [Events](antibrowser-events.md)
- [Antibrowser MCP server](antibrowser-mcp.md)
