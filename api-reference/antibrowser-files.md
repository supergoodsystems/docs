# Files

> Put files into a session for upload forms, and collect the files its browser downloads.

Source: https://dashboard.supergood.ai/api-reference/antibrowser-files

Every session keeps a list of files that went into or out of its browser:

- **Uploads** are files you put into the browser so a page can take them through a file input. You send them with this API, or a person picks them from their own computer in the live view.
- **Downloads** are files the browser downloaded. Supergood captures them automatically, whoever started the download.

Files stay available after the session ends, until you [delete them](#delete-a-file). A [zero-retention](#zero-retention) session deletes its files on its own.

## Upload a file

Send the file as multipart field `file`. The session must be running.

```bash
curl -X POST "https://api.supergood.ai/v1/sessions/$SESSION_KEY/files" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY" \
  -F "file=@./invoice-q3.pdf;type=application/pdf"
```

The response is `201` with the file object. `path` is where the browser sees the file:

```json
{
  "id": "file_9q2k4m7c1x8h3v5b6n0t",
  "direction": "upload",
  "status": "ready",
  "name": "invoice-q3.pdf",
  "content_type": "application/pdf",
  "bytes": 482113,
  "sha256": "9f2b6c0e4d1a8b7f3e5c2d9a6b1f0e8d7c4a3b2e1f9d8c7b6a5e4d3c2b1a0f9e",
  "actor": "agent",
  "vm_path": "/home/appuser/invoice-q3.pdf",
  "path": "/home/appuser/invoice-q3.pdf",
  "created_at": "2026-10-06T17:05:42.118Z"
}
```

Files are limited to 30 MiB. Path components and control characters are removed from the name. If a file with the same name is already in the browser, the upload can be stored under a different name, so always use the returned `path`.

## Upload a file from a URL

To put a larger file, or one you already host, into the browser, send JSON with a `url` and an optional `name`:

```bash
curl -X POST "https://api.supergood.ai/v1/sessions/$SESSION_KEY/files" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "url": "https://files.example.com/q3.pdf?signature=…", "name": "q3.pdf" }'
```

The session's browser machine fetches the URL itself, through the session's own network egress (its proxy exit, once proxy exits are released), so the server sees the same IP as the browser. Supergood's API never fetches it.

- If the file arrives within 25 seconds, the answer is `201` with the file at `status: "ready"`.
- Otherwise the answer is `202` with the file at `status: "pending"`, a `Location` header for the file, and `Retry-After: 2`. Poll [Download a file](#download-a-file) or [List files](#list-files) until it is `ready` or `failed`.
- In a [zero-retention](#zero-retention) session the file is never `ready`: once the browser has it, the answer and the list show it at `status: "deleted"` with its `path`, because no copy is kept. Poll [List files](#list-files) until it is `ready`, `deleted`, or `failed`, and treat `deleted` as arrived. [Download a file](#download-a-file) answers `410 file_deleted` once it has arrived, so it cannot tell you that it succeeded.

Only `http` and `https` URLs without credentials in them are fetched; use a signed URL for private files. The stored URL drops its query string, so a signature is not kept. A file is limited to 100 MiB, a fetch to 5 minutes (and 30 seconds without data), and a session to 4 fetches at a time.

The browser refuses private, loopback, link-local (including cloud metadata servers), shared, multicast, documentation, and reserved addresses, local names such as `localhost`, and Chrome's restricted ports. It checks the URL and every redirect (at most 5) after resolving DNS, and connects only to the address it checked.

A pending upload counts as activity, so the session does not end as idle while it is fetching. It fails with `session_ended` if the session stops first, and with `url_fetch_failed` (`reason: "abandoned"`) if it is still pending after 15 minutes.

| Status | Code | When |
| --- | --- | --- |
| `400` | `invalid_request` | The URL is not `http` or `https`, carries credentials, or is longer than 8,192 characters. |
| `400` | `url_not_allowed` | The address is not allowed. `reason` says why, such as `private`, `loopback`, `link_local`, `metadata`, or `restricted_port`. |
| `409` | `session_ended` | The session is not running. |
| `413` | `payload_too_large` | The file is over 100 MiB. `limit` gives the limit in bytes. |
| `422` | `url_fetch_failed` | The fetch failed. `reason` is `dns`, `connect`, `tls`, `timeout`, `http_status` (with `upstream_status`), `redirects`, `proxy`, or `abandoned`. |
| `429` | `rate_limited` | The session already has 4 fetches in progress. |
| `501` | `not_implemented` | The session's browser cannot fetch URLs. Send the file as multipart instead. |
| `503` | `browser_unavailable` | The session's browser could not be reached. Retry after `retry_after`. |

A fetch that fails after a `202` sets the file's `status` to `failed` and its `error` to `{ "code", "message", "reason" }` with the same codes.

## Use an upload in a page

An uploaded file sits in the browser's home directory until a page's file input takes it. Set the input to the file's `path`:

- **MCP.** Call `upload_file` with the file input's `ref` and the file's `file_id` (or `file_ids` for an input that takes several). See [Antibrowser MCP server](antibrowser-mcp.md).
- **CDP.** Send `DOM.setFileInputFiles` with `path`. The page receives its normal `input` and `change` events.

```javascript
// file is the object returned by POST /v1/sessions/{session_key}/files
const cdp = await context.newCDPSession(page);
const { root } = await cdp.send('DOM.getDocument');
const { nodeId } = await cdp.send('DOM.querySelector', {
  nodeId: root.nodeId,
  selector: 'input[type=file]'
});
await cdp.send('DOM.setFileInputFiles', { nodeId, files: [file.path] });
```

A path on your own machine does not exist in the hosted browser. Upload the file first, then use the `path` the API returns.

## Files from a person in the live view

When a page opens a file picker during an interactive live view with uploads on, the browser holds the picker and the person sees **The page is asking for a file** with a **Choose file** button. They choose files from their own computer (up to 20 files, 30 MiB in all), and the files are set on the page's input under their own names.

These files are listed as uploads with `actor: "human"` and logged as `file.uploaded` events. Live links created with `"uploads": false`, and view-only links, do not offer this. See [Live links](antibrowser-live-links.md).

## Downloads

When the browser downloads a file, from an agent action or a person in the live view, Supergood stores it and lists it with `direction: "download"` and a `file.downloaded` event. `actor` is `agent` or `human`. Downloads are captured whatever download behavior a CDP client sets. When a session stops, the browser delivers downloads that are still in progress before it is released, within the stop's time limit.

An MCP `navigate` that starts a download reports the download's `file_id` once it is ready.

## List files

```bash
curl "https://api.supergood.ai/v1/sessions/$SESSION_KEY/files?direction=download" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

Returns `{ "data": [...] }` with every file, oldest first. `direction` (`upload` or `download`) is optional.

| Field | Description |
| --- | --- |
| `id` | The file id (`file_…`). |
| `direction` | `upload` or `download`. |
| `status` | `ready`, `pending` (an upload by URL still fetching), `failed`, or `deleted` (its stored copy was deleted). |
| `name`, `content_type`, `bytes`, `sha256` | The file's name and contents. `bytes` is `0` and `sha256` is `null` until a pending upload is ready. A deleted file has no `sha256`, and an empty `name` once it is cleared. |
| `actor` | `agent` or `human`. |
| `path`, `vm_path` | Where the browser sees an upload. Both hold the same value. `null` once a deleted file is cleared. |
| `error` | On a failed file: `code`, `message`, and, where known, `reason`, `upstream_status`, or `limit`. |
| `created_at` | When the file was added. |

## Download a file

```bash
curl -o invoice-q3.pdf "https://api.supergood.ai/v1/sessions/$SESSION_KEY/files/$FILE_ID" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

Returns the file's bytes with its `Content-Type` and an attachment `Content-Disposition` carrying its name. Works for uploads and downloads, during and after the session.

- A pending upload answers `202` with the file object and `Retry-After: 2`.
- A failed upload answers with its error, such as `422 url_fetch_failed`.
- A deleted file answers `410 file_deleted`.
- An unknown file id answers `404 file_not_found`.

The session's page in the Supergood Dashboard also downloads files: the **Files** card has a **Download** button on every file that is ready, during the session and after it ends. Agents use this endpoint, or the MCP `files` tool for small text and image files.

## Delete a file

```bash
curl -X DELETE "https://api.supergood.ai/v1/sessions/$SESSION_KEY/files/$FILE_ID" \
  -H "Authorization: Bearer $SUPERGOOD_BROWSER_KEY"
```

Deletes every stored copy of the file, for an upload or a download, during or after the session. The answer is `204` with no body, also when the file was already deleted, so a retry is safe.

The file stays in the [list](#list-files) with `status: "deleted"`, and its name, `path`, `vm_path`, and `sha256` are cleared. Its `direction`, `bytes`, `actor`, and `created_at` stay, and so does its `content_type`, cut to the media type (any parameters, which can carry a file name, are dropped). Reading its bytes answers `410 file_deleted`. Its `file.uploaded` or `file.downloaded` [event](antibrowser-events.md) stays in the audit log.

Deleting an upload does not take it out of a running browser: the file stays in the browser's home directory, and in any page input it was set on, until the session ends.

| Status | Code | When |
| --- | --- | --- |
| `404` | `file_not_found` | No file with this id on the session. |
| `409` | `file_pending` | An upload by URL is still being fetched. Retry after `retry_after` seconds, once it is `ready` or `failed`. |

No API answer carries a link to a file's stored copy: its bytes are only read through this API and the Supergood Dashboard, so once it is deleted neither can serve it. Storage keeps a deleted copy for up to 7 days, readable by no one and recoverable only by Supergood's storage administrators, and then it is gone.

## Zero retention

A [zero-retention](antibrowser-sessions.md#zero-retention) session (`retention: "none"`) deletes its files on its own:

- **Uploads.** A file you upload with multipart is put into the browser and never stored. A file uploaded from a URL, or chosen by a person in the live view, is stored only until the browser has it, then deleted, including when the upload fails. The answer to the upload, and the list while the session runs, show it with `status: "deleted"` and no `sha256`, but with its name and `path`, so you can still [use it in a page](#use-an-upload-in-a-page).
- **Downloads.** Each download is kept while the session runs, so you can read it, and deleted 15 minutes after the session ends, or earlier when you delete it. A download the browser finishes later than that is deleted as soon as it arrives.
- **Anything else.** 15 minutes after the session ends, everything the browser stored for the session's uploads and downloads is deleted, including a file it never reported, and once more after the browser's last access to storage has expired.
- **Clearing.** 15 minutes after the session ends, every file's name and `path` are cleared too. The list then shows each file with `status: "deleted"` and `name: ""`.

An upload by URL that has failed keeps `status: "failed"` and its `error` until it is cleared. Deleting a file yourself always clears it at once.

Storage keeps a deleted copy for up to 7 days, readable by no one and recoverable only by Supergood's storage administrators, and then it is gone. A multipart upload was never stored, so nothing of it is kept at all.

## Related documentation

- [Sessions](antibrowser-sessions.md)
- [Live links](antibrowser-live-links.md)
- [Events](antibrowser-events.md)
