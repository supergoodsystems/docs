# Working with the Antibrowser

> Give your agents hosted browsers with the Antibrowser, hand them to a person when needed, and keep their identity between sessions.

Source: https://dashboard.supergood.ai/api-reference/working-with-antibrowser

The Antibrowser gives your agents hosted, isolated, headed browsers. Each browser runs as a **session** on its own machine, with a recording and an audit log of everything the agent and any person did in it. Every session runs on an **identity**, which carries the browser's cookies, site storage, and fingerprint to the next session that uses it.

You start and manage sessions with the [Antibrowser API](antibrowser-api-overview.md), drive them with the [Antibrowser MCP server](antibrowser-mcp.md) or any CDP client, and inspect them in the Supergood Dashboard under [**Antibrowser Sessions**](https://dashboard.supergood.ai/antibrowser-sessions).

## The Antibrowser or an integration

Use an integration when you know the task and want it to run the same way every time. Use the Antibrowser when your agent needs to work in a site that has no integration yet, when the task changes too much from run to run to be a fixed endpoint, or when a person needs to step in partway through. The Antibrowser gives your agent a hosted, isolated browser that keeps its identity between sessions, with a recording and an audit log of every session. When a task you run in the Antibrowser becomes routine, turn it into an integration.

## Core features

| Feature | What it does | Reference |
| --- | --- | --- |
| Sessions | Start a hosted browser, read its status and connection URLs, and stop it. Each session has a hard timeout and an idle timeout. | [Sessions](antibrowser-sessions.md) |
| MCP server | Give an AI agent tools to start a session, navigate, read the page, click, type, and stop, without writing CDP code. | [Antibrowser MCP server](antibrowser-mcp.md) |
| CDP connection | Drive the browser from Playwright, Puppeteer, or any Chrome DevTools Protocol client through the session's `cdp_url`. | [Connect over CDP](antibrowser-sessions.md#connect-over-cdp) |
| Live links | Let a person watch the browser or take over from the agent, with no Supergood login. | [Live links](antibrowser-live-links.md) |
| Files | Put files into the browser for upload forms, and collect what the browser downloads. | [Files](antibrowser-files.md) |
| Events | An ordered audit log of navigations, agent and human actions, control changes, files, and lifecycle changes. | [Events](antibrowser-events.md) |
| Recordings | A video of the session, synced to the audit log in the Supergood Dashboard. | [Recordings](antibrowser-recordings.md) |
| Identities | Keep logins and fingerprints across sessions, use one identity from several sessions at once, and purge it when you are done. | [Identity management](antibrowser-identities.md) |
| Proxy exits | **Coming soon.** Route a session through a static ISP exit in a country or region, pinned to its identity. | [Choose a proxy exit](antibrowser-sessions.md#choose-a-proxy-exit) |

## Choose how to connect

The three connection methods work on the same sessions, so you can mix them. A session started with the REST API can be driven over CDP and inspected through MCP.

| Method | Use it for | Address | Authentication |
| --- | --- | --- | --- |
| MCP | Letting an AI agent run the whole session through tool calls | `https://mcp.supergood.ai/mcp/browser` | Browser API key |
| REST API | Starting and stopping sessions, live links, files, events, recordings, and identities from your backend | `https://api.supergood.ai/v1` | Browser API key |
| CDP | Driving the page with Playwright, Puppeteer, or another CDP client | The session's `cdp_url` (`wss://`) | A short-lived token inside `cdp_url` |

The REST API and the MCP server both take a browser API key from [**Antibrowser Sessions > API keys**](https://dashboard.supergood.ai/antibrowser-sessions/api-keys), sent as `Authorization: Bearer sgbk_…`. A key can be limited with a label scope to the sessions one agent or team should see. The organization Basic Auth Token from [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys), the same token as the [Platform API](credentials.md#create-an-api-key), also works. Service-account MCP keys are not accepted. The [Antibrowser API Overview](antibrowser-api-overview.md#authenticate) covers authentication, errors, and limits.

## Quickstart: give your agent the Antibrowser

An agent needs four things to use the Antibrowser: credentials, a session, a way to drive the browser, and a way to hand off, inspect, and stop. If your agent runs in an MCP client such as Claude Code, the Antibrowser MCP Server is the fastest path: the agent gets every step below as a tool. If your agent brings its own browser automation (Playwright, Puppeteer, browser-use), it uses the REST API to manage sessions and connects to the browser over CDP. Both paths are shown.

**Step 1: Get credentials**

In the Supergood Dashboard, open [**Antibrowser Sessions > API keys**](https://dashboard.supergood.ai/antibrowser-sessions/api-keys) and select **Create key** (an organization admin can create keys). Name the key after the agent that will use it, and add a label scope if the agent should see only its own sessions. Keep its retention `private` unless the agent's sessions are meant for building integrations; see [Retention](antibrowser-sessions.md#retention). The key starts with `sgbk_` and is shown once, so copy it before closing the dialog. Both the REST API and the MCP server take it as `Authorization: Bearer` followed by the key.

```bash
export SUPERGOOD_BROWSER_KEY="sgbk_paste-the-key-from-the-dashboard"
```

The organization Basic Auth Token from [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys) also works, sent as `Authorization: Basic` followed by the token. See [Authenticate](antibrowser-api-overview.md#authenticate).

**Step 2: Connect the agent**

For an MCP client, add the [Antibrowser MCP server](antibrowser-mcp.md). Claude Code:

```bash
claude mcp add --transport http supergood-browser \
  https://mcp.supergood.ai/mcp/browser \
  --header "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

Other clients take the same server in their `mcpServers` configuration. See [Antibrowser MCP server](antibrowser-mcp.md#connect-a-client). An agent on the REST path needs nothing installed: it calls `https://api.supergood.ai/v1` with the key.

**Step 3: Start a session**

Over MCP, the agent calls `session_start`. With the REST API, it posts to `/v1/sessions`. Every field is optional; `{}` starts a fresh browser with the defaults.

```bash
SESSION=$(curl -s --max-time 150 -X POST https://api.supergood.ai/v1/sessions \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: quickstart-$(date +%s)" \
  -d '{ "labels": { "task": "quickstart" } }')

export SESSION_KEY=$(echo "$SESSION" | jq -r .session_key)
echo "$SESSION" | jq '{ session_key, cdp_url, live_url, identity_key }'
```

The response arrives once the browser is running, which can take more than a minute when no warm browser is available. The agent keeps four fields:

| Field | What the agent does with it |
| --- | --- |
| `session_key` | Names the session in every later call and tool. |
| `cdp_url` | The browser's Chrome DevTools Protocol endpoint. Its token is good for 10 minutes; `GET /v1/sessions/{session_key}` returns a fresh one. |
| `live_url` | A link a person can open to watch the browser or take over. Start the session with `"live_link": { "mode": "view" }` for a link that can only watch. Share it only with the person who needs it. |
| `identity_key` | The identity the session runs on. Pass it to a later session to continue with the same cookies. |

The `Idempotency-Key` header makes a retry after a lost response return the same session instead of starting a second browser. See [Start a session](antibrowser-sessions.md#start-a-session) for every field.

**Step 4: Drive the browser**

Over MCP, the agent works from accessibility snapshots instead of CDP: `navigate` to a URL, `snapshot` or `find` to read the page and get element refs, then `click`, `type`, `press_key`, and `wait_for`. The [Antibrowser MCP server](antibrowser-mcp.md#example-from-start-to-stop) page walks through a full run.

Over CDP, the agent's automation connects to `cdp_url` and uses the browser's existing context, whose cookies and storage belong to the identity:

```javascript
import { chromium } from 'playwright';

const browser = await chromium.connectOverCDP(session.cdp_url);
const context = browser.contexts()[0];
const page = context.pages()[0] ?? (await context.newPage());

await page.goto('https://example.com');
console.log(await page.title());

// Disconnects this client only. The session keeps running until it is stopped.
await browser.close();
```

Puppeteer and other CDP clients connect the same way. See [Connect over CDP](antibrowser-sessions.md#connect-over-cdp) for the differences from a local browser.

**Step 5: Hand off to a person**

When the agent needs a person to sign in, approve something, or get past a step it cannot handle, it shares `live_url` (or creates a link with the `live_link` tool or `POST /v1/sessions/{session_key}/live_links`). The person opens it in any browser, with no Supergood login. While a person is in control, the agent's page-changing actions fail with `human_in_control`: the agent waits, then retries. See [Hand control to a person](#hand-control-to-a-person).

**Step 6: Inspect and stop**

The audit log and the recording let the agent, or you, check what happened:

```bash
curl "https://api.supergood.ai/v1/sessions/$SESSION_KEY/events?types=navigation,action" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

The same audit log, with the recording, is on the session's page under [**Antibrowser Sessions**](https://dashboard.supergood.ai/antibrowser-sessions) in the Supergood Dashboard. When the agent is done, it stops the session with `session_stop` or:

```bash
curl -X POST "https://api.supergood.ai/v1/sessions/$SESSION_KEY/stop" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

Stopping saves the browser's state to its identity, delivers the recording and any downloads, and keeps the session's record. To continue later with the same cookies, the agent starts a new session with `"identity_key"` set to the identity it kept.

A session that is never stopped ends on its own after its idle timeout (5 minutes by default) or its hard timeout (30 minutes by default). Have the agent stop every session it starts: a live session counts toward your organization's concurrent-session limit.

### Give this to your agent

The steps above, condensed into instructions you can paste into an agent's skill, system prompt, or project notes:

```text
Skill: drive a hosted browser with the Supergood Antibrowser

Auth: header "Authorization: Bearer $SUPERGOOD_BROWSER_KEY", a browser API key
(sgbk_...) from Antibrowser Sessions > API keys in the Supergood Dashboard.
REST: https://api.supergood.ai/v1    MCP: https://mcp.supergood.ai/mcp/browser

1. Start a session: POST /v1/sessions with {} (or the MCP tool session_start).
   Send an Idempotency-Key header so a retry does not start a second browser.
   Allow up to 150 seconds. Keep session_key, cdp_url, live_url, identity_key.
2. Drive it. MCP: navigate, then snapshot or find for element refs, then click,
   type, press_key, wait_for. CDP: connect to cdp_url (Playwright
   chromium.connectOverCDP), use contexts()[0] and its first page. The token in
   cdp_url lasts 10 minutes; GET /v1/sessions/{session_key} returns a fresh one.
3. Need a person? Share live_url (or MCP live_link). While a person is in
   control, page-changing actions fail with human_in_control: wait, then retry.
4. Files: POST /v1/sessions/{session_key}/files puts a file into the browser;
   GET /v1/sessions/{session_key}/files lists uploads and downloads.
5. Inspect: GET /v1/sessions/{session_key}/events?types=navigation,action.
   GET /v1/sessions/{session_key}/recording once the session has ended.
6. Stop: POST /v1/sessions/{session_key}/stop (or MCP session_stop). To continue
   later with the same cookies, start the next session with "identity_key".

Rules: never log or share the key, cdp_url, or live_url. Stop every session
you start; an unstopped session ends after idle_timeout (300 s) or timeout
(1800 s).
```

## Use the Supergood Dashboard

[**Antibrowser Sessions**](https://dashboard.supergood.ai/antibrowser-sessions) in the Supergood Dashboard navigation lists your organization's sessions, newest first. The list shows each session's start time, key, identity, status, who is in control, duration, event count, and labels. Search by session key, identity key, or label text, filter by status, and change the date range (the last 7 days by default). Select a session key to open its page.

The session page has:

- **Header.** Status, session key, start time, duration, and identity. **Copy key** copies the session key. **Stop session** appears while the session is starting or running and asks for confirmation; the record, audit log, and recording are kept.
- **Metrics.** Status, duration, event count, and **In control**, which shows whether the agent or a person is driving.
- **Live View.** While the session is running, **Open live view** shows the browser in the page. The dashboard live view is always interactive: clicking or typing in it takes control from the agent, and your input is recorded as human actions.
- **Recording.** Plays the session's video after it ends. While a session is running, the card says the video becomes available after it ends. A session with [retention](antibrowser-sessions.md#retention) `none` never records, so its page has no Recording card.
- **Audit Log.** The session's events, filterable by **All**, **Agent**, **Human**, or **System**. When a recording exists, the highlighted event follows the video as it plays, and clicking an event jumps the video to it.
- **Session Details.** Timeouts, egress, viewport, capture settings, labels, warnings, and any error.
- **Identity.** The identity key, whether this session saves to it, when it was last saved, how many sessions have used it, which session or identity it resumed from, and other sessions running on it right now.
- **Usage, Files, and Live Links.** Browser time, the files that went in and out of the browser, and the live links created for the session with their state. **Download** saves a file that is ready, during the session or after it ends.

The **API keys** tab, next to **Sessions**, lists your organization's [browser API keys](antibrowser-api-overview.md#browser-api-keys). Organization admins create and revoke keys there.

The Supergood Dashboard is for watching, taking over, stopping, and reviewing sessions, downloading their files, and managing browser API keys. Starting sessions, creating or revoking live links, and purging identities are done through the [Antibrowser API](antibrowser-api-overview.md) or the [Antibrowser MCP server](antibrowser-mcp.md).

## Hand control to a person

A live link opens the browser in a page that needs no Supergood login. Use one when the agent needs a person to sign in, approve something, or get past a step it cannot handle.

- A link is **interactive** by default, including the one returned as `live_url`. Ask for `"mode": "view"` for a link that can only watch. When the person clicks or types on an interactive link, they take control: the session's `control.holder` becomes `human` and a `control.human` event is logged. Moving the mouse alone does not take control.
- After 20 seconds without a click or key press from the person, control returns to the agent (`control.agent`).
- While a person is in control, the agent can still read the page and take screenshots, but actions that change the page fail with `human_in_control`. Wait, then retry.
- Every live link expires, and you can revoke it. Revoking closes the link for anyone who has it open.

See [Live links](antibrowser-live-links.md) for creating, embedding, and revoking links.

## Keep an identity between sessions

An identity is the browser's saved state: its profile (cookies, site storage, and fingerprint) together with its viewport. Every session runs on one. Leave out `identity_key` to start with a new identity; pass a previous session's `identity_key` to continue where it left off, still signed in.

The rules that matter most:

- A session saves to its identity only when it ends, whether you stop it or it times out. There are no saves during a session.
- `"persist": false` makes a read-only run: it restores the identity but never saves it.
- Several sessions can use one identity at the same time. Each restores the latest save when it starts, nothing syncs between them while they run, and the session that ends last replaces the saved profile.
- Identities belong to your organization. The organization Basic Auth Token and browser API keys without a label scope can resume, inspect, or purge any of them. A label-scoped key sees an identity only through sessions it can see. See [Who can see a session](antibrowser-api-overview.md#who-can-see-a-session).
- Purging an identity stops every session using it and deletes its saved profile. It cannot be resumed afterwards.

[Identity management](antibrowser-identities.md) covers the full lifecycle, parallel use, purging, and when to reuse an identity or start a new one.

## Coming soon

These are part of the API, so requests that use them are accepted, but they are not available yet:

- **Proxy exits.** `meta.proxy` is accepted, but sessions are not routed through a chosen country or region yet. See [Choose a proxy exit](antibrowser-sessions.md#choose-a-proxy-exit).
- **CAPTCHA solving.** `solve_captchas` is accepted, but CAPTCHAs are not solved automatically yet. Hand CAPTCHAs to a person with an interactive live link.

## Current limitations

- **Identity saves happen only when a session ends.** If a browser is lost before its session stops, the identity keeps its previous save.
- **View-only enforcement.** View-only live links block input in the live view page, but the browser does not enforce view-only mode itself. Treat every live link as a credential that can control the browser.

## Related documentation

- [Antibrowser API Overview](antibrowser-api-overview.md)
- [Sessions](antibrowser-sessions.md)
- [Live links](antibrowser-live-links.md)
- [Files](antibrowser-files.md)
- [Events](antibrowser-events.md)
- [Recordings](antibrowser-recordings.md)
- [Identity management](antibrowser-identities.md)
- [Antibrowser MCP server](antibrowser-mcp.md)
