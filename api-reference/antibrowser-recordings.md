# Recordings

> Get a session's video, line it up with the session's audit log, and download its network traffic as a HAR.

Source: https://dashboard.supergood.ai/api-reference/antibrowser-recordings

Sessions record a video of the browser window by default. The video covers every tab in one recording, and is delivered when the session ends. Turn it off for a session with `"capture": { "recording": false }` when you start it.

## Get the recording

```bash
curl "https://api.supergood.ai/v1/sessions/$SESSION_KEY/recording" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

```json
{
  "status": "ready",
  "dashboard_url": "https://dashboard.supergood.ai/antibrowser-sessions/sess_4f8k2m9q1x7c3v5b6n0p",
  "mp4_url": "https://storage.googleapis.com/…",
  "tabs": [
    {
      "tab": 1,
      "url": "https://storage.googleapis.com/…",
      "start_offset_ms": 0,
      "started_at": "2026-10-06T17:02:11.204Z",
      "ended_at": "2026-10-06T17:09:48.730Z",
      "bytes": 18420337
    }
  ],
  "expires_at": "2026-11-05T17:09:48.730Z"
}
```

| Status | Meaning |
| --- | --- |
| `disabled` | The session was started with `capture.recording: false`. |
| `recording` | The session is still running. The video is available after it ends. |
| `processing` | The session has ended and the video has not arrived yet. Check again shortly. |
| `ready` | `mp4_url` links to the video. |

- `mp4_url` is a signed link that works for about an hour. Request the recording again for a fresh link. `tabs[0].url` is the same link.
- When `status` is `ready`, `tabs` has one entry, `tab: 1`, because the recording captures the whole browser window. Otherwise it is empty. `bytes` is the video's size, and `start_offset_ms` is currently always `0`.
- `expires_at` is 30 days after the recording ended. Treat it as informational, and download the video if you need to keep it.
- [Deleting the session](antibrowser-sessions.md#delete-a-session) deletes its recording, and every private recording made from it with **Generate from recording**. A recording request for a deleted session answers `410 session_deleted`.
- `dashboard_url` opens the session in the dashboard, where the video plays next to the audit log.

A `recording.ready` event is logged when the video arrives.

## Line up events with the video

Every [event](antibrowser-events.md) has `recording_offset_ms`, its position in the video in milliseconds. To show the moment an action happened, seek the video to that offset. The dashboard works this way: as the video plays, the audit log highlights the latest event at or before the playhead, and clicking an event jumps the video to it.

Events written by Supergood itself, such as `session.running`, are timed from the session's `started_at`. The video starts while the browser is being set up, slightly before that, so compare `tabs[0].started_at` with the session's `started_at` when you need those events to line up exactly.

## Download a HAR

`GET /v1/sessions/{session_key}/har` returns the session's network traffic and browser activity as one HAR file, which HAR viewers and HTTP tools can open.

```bash
curl "https://api.supergood.ai/v1/sessions/$SESSION_KEY/har" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY" \
  -o session.har
```

The file is streamed as an attachment named after the session key, for example `sess_4f8k2m9q1x7c3v5b6n0p.har`.

| Field | What it holds |
| --- | --- |
| `log.entries` | One entry per request the browser made, each redirect hop included: method, URL, status, headers and timings. |
| `log._pages` | Every page a tab navigated to, with who navigated (`agent`, `human` or `system`). Pages the agent opened itself have `transitionType: "typed"`. |
| `log._interactions` | Every browser action, with who acted. Actions carry coordinates and character counts, never typed text. A session at `development` [retention](antibrowser-sessions.md#retention) also has the page events those actions caused, after the actions: focus, click, input, change and submit events with the element's selector, its label and field details, the options of a list, and the value typed or chosen (a password or other sensitive field as a fingerprint, never its value), and each page load with the page's title. The HAR does not carry the snapshots of the pages. |
| `log._antibrowser` | What was read: `session` (the session key), `segments`, `entries`, `unreadableRecords`, and `eventsTruncated`. `eventsTruncated` is `true` for a session with 50,000 events or more: `_pages` and `_interactions` then hold its first 50,000. A development session's also has `interactionSegments`, `domInteractions` (its page events in `_interactions`) and `unreadableInteractionRecords`. |

**Coming soon.** `log.entries` comes from the session's `capture.network` setting (see [Start a session](antibrowser-sessions.md#start-a-session)), which is not reported yet, so it may be empty. The HAR still has the pages and actions.

- A body the session measured but did not keep has a placeholder as its `text`, `[body not captured (<reason>): <type>, <bytes> bytes]`, and the reason in `_omittedReason`: `unavailable` (the browser no longer had the body when it was read, as when the page moves on right after a request), `over_cap` (larger than the size kept per body), `budget` (the session's capture budget was used up) or `credential` (withheld as a credential). A binary body that was not kept reads `[binary content omitted: <type>, <bytes> bytes]`.
- Entries are in the order the browser captured them, which is close to time order but not exactly it. Sort by `startedDateTime` if your tool needs them in order. A development session's page events are in time order within each part of the capture; sort `_interactions` by `timestamp` for one timeline.
- On the dashboard, the page of an ended session has **Download HAR**. A session with [retention](antibrowser-sessions.md#retention) `none` has no network capture, so its page does not offer it.
- An unknown session, or one your key cannot see, answers `404 session_not_found`.

## Limitations

- The recording is delivered when the session stops. There is no video of a session in progress; watch a running session through a [live link](antibrowser-live-links.md) instead.
- If the browser could not deliver its video, for example because it stopped responding before the session ended, the status stays `processing`. There is no failed state yet. On the dashboard, the Recording card says that the recording is processing.
- There is one video per session, not one per tab.

## Related documentation

- [Events](antibrowser-events.md)
- [Sessions](antibrowser-sessions.md)
- [Working with the Antibrowser](working-with-antibrowser.md)
