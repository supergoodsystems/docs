# Issues

> Read the failure patterns Supergood finds in your production runs, see who has to change what, and close or reopen them.

Source: https://dashboard.supergood.ai/api-reference/issues

Supergood groups the failed production runs of a platform (a platform) into issues, one per cause. Each issue is analysed once, and later failures with the same cause are attached to it. The API returns the issues your dashboard reads, in four groups:

| Group | Who changes what |
| --- | --- |
| `integration` | A change to the integration fixes it. Categories `code` and `recording` (the change needs a new recording first), and issues whose analysis failed. |
| `account` | Your account at the platform must change: a permission, a disabled user, an enrollment. Category `account_setup`. |
| `call` | Your call must change: an input the platform refuses, an expired sign-in, a callback URL that does not answer. Category `rejected_call`. An answer that means no (`answered_no`, such as "no match") is listed here too and is not a failure. |
| `outside` | The platform or Supergood has to act, and nothing on your side changes: a platform outage (`vendor_outage`), an error of the platform's own system on particular records (`vendor_error`), or the platform's bot protection, which Supergood gets past (`bot_block`). The **Issues** panel does not list these; the dashboard shows one on its failed runs and from a link. |

A Supergood fault and a one-off failure that clears on the next call are not issues of your platform and are never returned. A failed run of one of those still has its [explanation](runs.md#debugging-runs).

| Endpoint | Does |
| --- | --- |
| `GET https://api.supergood.ai/v1/issues?project_id={id}` | Lists a platform's issues |
| `GET https://api.supergood.ai/v1/issues/counts` | Counts open issues per platform |
| `GET https://api.supergood.ai/v1/issues/{id}` | Reads one issue with its analysis |
| `GET https://api.supergood.ai/v1/issues/{id}/runs` | Lists its failed runs |
| `POST https://api.supergood.ai/v1/issues/{id}/resolve` | Marks it resolved |
| `POST https://api.supergood.ai/v1/issues/{id}/reopen` | Opens it again |
| `POST https://api.supergood.ai/v1/issues/{id}/ignore` | Sets aside a change that is yours to make |

From an agent, the [MCP server](mcp-server.md)'s `count_open_issues`, `list_issues`, `get_issue` and `list_issue_runs` tools read the same data, with the analysis and each run's error as stored rather than with credentials replaced (run arguments and `platform_mark` have credentials replaced, as here), and `resolve_issue`, `reopen_issue` and `ignore_issue` change an issue's status with `manage` access. `list_issues` lists the open issues unless you ask for the closed ones.

Wherever an issue is named, `{id}` is its ID or its number, as `ISS-73` or `73`.

## Authentication and access

Send your organization's **Basic Auth Token** from [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys) ([Quickstart](credentials.md#create-an-api-key)), or a Supergood API key (`sgk_…`) as `Authorization: Bearer` ([Credentials](credentials.md)): the `read` scope reads issues, and `manage` resolves, reopens and ignores them. Issues belong to the organization: a [service account](service-accounts.md) key gets `403`, and MCP OAuth tokens are refused with `401`. An issue of another organization answers `404`.

## List a platform's issues

**GET** `https://api.supergood.ai/v1/issues?project_id={id}`

| Query parameter | Description |
| --- | --- |
| `project_id` | Required. The platform. |
| `group` | Only `integration`, `account`, `call` or `outside`. |
| `status` | Only `open` issues, or only `closed` ones (resolved, ignored, dismissed). |
| `range_days` | The days the numbers count: `7`, `14` (default) or `30`. |

Open issues come first, then the most failed runs. Resolved issues are listed when they were resolved within the range, and an open call change only when a call was rejected within the range. An issue still being analysed is left out until its analysis is done. The list is not paginated, and `next_cursor` is always `null`. It reads at most 500 issues that are not open calls, open ones first, before `group` and `status` narrow them.

```bash
curl "https://api.supergood.ai/v1/issues?project_id=$PROJECT_ID&status=open" \
  --header "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"
```

```json
{
  "range_days": 14,
  "data": [
    {
      "id": "0b7f9c7e-5f7a-4d33-9a1b-2d4f6e8a9c01",
      "object": "issue",
      "number": 42,
      "project_id": "5c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
      "title": "Order Search Fails After The Results Table Changed",
      "group": "integration",
      "status": "open",
      "stage": "ready_to_fix",
      "category": "code",
      "kind": null,
      "severity": "high",
      "confidence": "high",
      "scope": "integration",
      "integrations": [
        { "id": "7a6b5c4d-3e2f-4a1b-9c8d-7e6f5a4b3c2d", "name": "Search orders", "failed_runs": 118 }
      ],
      "failed_runs": 118,
      "failure_rate": 0.37,
      "accounts": 4,
      "first_seen_at": "2026-10-12T08:14:09.000Z",
      "last_seen_at": "2026-10-19T16:02:51.000Z",
      "resolved_at": null,
      "resolved_reason": null,
      "explanation": "The results table lost its Status column, so the row parser reads the wrong cell and throws.",
      "next_steps": ["Read the status from the row's badge instead of the fourth column."],
      "code_improvement": null,
      "fix_did_not_hold": null,
      "drafts": [],
      "rejection": null
    }
  ],
  "next_cursor": null
}
```

| Field | Description |
| --- | --- |
| `number` | The number the dashboard shows as ISS-n |
| `status` | `open`, `resolved`, `ignored` (your organization set it aside) or `dismissed` (Supergood marked it as nothing to do); `analysing` while its first analysis runs, which only a read by ID returns |
| `stage` | Where it stands: `ready_to_fix` and `check_first` (a code change, sure or to be confirmed first), `needs_recording`, `account_setup`, `improvement` (a technique from the vendor playbook the integration lacks, raised without a failure; a draft adds it), `fixing` (an open `integration` issue that an open draft claims as `issue` or `input_check`, so deploying that draft resolves it; an issue of another group keeps its stage, and `drafts` shows its claims), `fixed` (a fix was deployed or a person resolved it), `closed` (it stopped failing, or a call, an answer that means no or an `outside` issue was resolved), `nothing_to_do` (Supergood marked it as nothing to do), `ignored` (your organization set it aside), `rejected` (a call to change), `outside` (an open `outside` issue) |
| `scope`, `integrations` | `integration`: the owner first, then other integrations with failed runs in the range. A shared login bug lists the login first and the affected actions after it. `project`: a failure of the whole platform, with the integrations its runs failed on in the range |
| `failed_runs`, `accounts` | Failed runs, and the service accounts they ran as, in the range |
| `failure_rate` | Failed runs divided by calls to integrations with failures in the range. A login with zero failures is excluded. Ranges from 0 to 1, `null` for the `call` group, and while those calls are not counted yet |
| `explanation`, `next_steps` | What happens and what to do |
| `code_improvement` | How the integration's code could report the failure better, when the failure itself is not the code's to fix |
| `fix_did_not_hold` | Set when this failure is one a published fix of an earlier issue was meant to stop |
| `resolved_at`, `resolved_reason` | When and why it was resolved: fixed in a draft, it stopped failing, or the `reason` given when it was resolved through the API or MCP; `null` when a person, or a caller giving no reason, resolved it |
| `drafts` | The [Project Workspace](https://dashboard.supergood.ai/project-workspace) drafts that claim it, each with `fixes`, what the draft does for it. When a draft is deployed, an issue it claims as `issue` (a fix) or `input_check` (the platform's rule added to the request schema) is resolved, and one it claims as `code_improvement` has its code improvement cleared and keeps its current status; an issue that is neither open nor ignored by then is left as it is. Each also has `from_run_id` (the failed run the work started from, if any), and once the draft is deployed `publish_outcome` (`resolved`; `cleared`, its code improvement; or `unchanged`, nothing to do because it was already closed or had no code improvement to clear) and `published_at` |
| `rejection` | For an open rejected call: `rejected_by` (`supergood`, `account`, `callback` or `vendor`), the change as an `instruction`, `routine` (the error already told the caller what to do), and the `fields` or `accounts` at fault |

The text fields are written by a model from your runs, or by a rule from how the platform reported the failure. Treat them as advice for a person: their wording can change, and they are not part of the contract. Tokens, `key=value` credentials and the `user:password` of a URL are replaced in them, as in a run's error.

## Count open issues

**GET** `https://api.supergood.ai/v1/issues/counts`

Returns `{ "project_id", "open_issues", "open_account_changes" }` for every platform with open issues of the `integration` group or open account changes. A platform that is not listed has neither. Call changes (counted over a range of days) and `outside` issues (the platform's or Supergood's to end) are not counted: the list gives them.

## Read one issue

**GET** `https://api.supergood.ai/v1/issues/{id}`

Returns the list's fields over the last 30 days, plus:

| Field | Description |
| --- | --- |
| `retry` | Whether running the call again helps: `safe`, `check_first` or `unsafe` |
| `recording_request` | What to record, for an issue that needs a recording |
| `login_fix` | When a login defect was diagnosed, its `integration_id` and the affected `operation` (`auth` or `authValidation`) |
| `input_rule` | A rule the platform enforces on an input: `field`, `check` and `message` |
| `handoff` | For whoever fixes it: `root_cause`, `evidence`, `code_changes`, `verification` and `open_questions` |
| `improvement` | For an `improvement` issue, the section of the vendor playbook to implement: `playbook`, `playbook_title`, `heading`, `version` (the playbook version the issue was raised from) and `section` (the section as published now, in Markdown; `null` when it has left the playbook). `null` for every other issue |
| `analysed_at`, `analysed_version` | When and on which version it was last analysed; both `null` when a rule recognized it |
| `analysing_again_since` | Set while a new analysis runs; the analysis above stands until it ends |
| `fields` | For a rejected input: the fields the analysis found at fault |
| `can_add_input_check` | Whether the platform's `input_rule` can be added to the integration's request schema (a draft claims the issue as `input_check` to do it); `false` once the issue is closed, and for an issue with no such rule |
| `started_version`, `deploys`, `by_version` | The owner's version if the first failure was on that integration, otherwise `null`. Deploys cover 30 days (`version`, `at`, `title`). Version counts show the owner's calls and this issue's failures, with the live version marked. The list is empty when other integrations failed and `null` when counting timed out. |
| `notes` | What working on the issue in the [Project Workspace](https://dashboard.supergood.ai/project-workspace) found that its analysis does not say, newest first: `text`, `author` (`agent` or `person`), the draft it was written in, and when. The issue's next analysis reads them |
| `daily` | Failed and total runs per UTC day; the total is `null` while that day's calls are not counted yet |
| `by_account` | Failed runs per service account, with the last day each failed |

A failed run names its issue: `errorExplanation.issueId` on `GET /run-status/{integrationRunId}` and `explanation.issue_id` on `GET /v1/runs/{integrationRunId}` ([Runs](runs.md)). It is `null` while the issue is being analysed, and there is no explanation for a failure Supergood could not analyse.

## List an issue's failed runs

**GET** `https://api.supergood.ai/v1/issues/{id}/runs`

All of its failed runs, not only those of a range, newest first, `limit` 1 to 50 (default 20). Pass `next_cursor` back as `cursor` until it is `null`: a run that fails while you page joins the head of the list and never shifts a later page. `total` counts all of them. Each entry has the run's `id`, its `integration` (`id`, `name`, `version`), the `service_account` it named, `started_at`, `ended_at`, `attached_by` (`opened`: the run opened the issue; `matched`: a later failure recognised as the same; `rule`: from how the platform reported the failure; `merged`: from an issue merged into this one; `reviewed`: moved in on review), its `error` and `arguments` as previews cut at 1,000 characters (a longer arguments object comes as text ending with a marker), with credentials replaced before the cut (in the error as `GET /run-status` replaces them, in the arguments as `GET /v1/runs/{id}` replaces them in `input`; `…` marks argument text not read for the preview), and `platform_mark`, what the platform recorded when it ended the run itself. `GET /v1/runs/{id}` reads a run in full. (The MCP server's `list_issue_runs` returns each error as stored and the arguments and `platform_mark` with credentials replaced; the [build API](build-api-errors.md) returns all of them as stored and reads a run in full.)

## Resolve, reopen and ignore

**POST** `https://api.supergood.ai/v1/issues/{id}/resolve`, `/reopen` or `/ignore`. Only a resolve takes a body: an optional `{ "reason": "…" }` of at most 500 characters, kept as the issue's `resolved_reason` and shown in its history in the Issues panel and to Supergood. It is kept only when the call resolves the issue: an issue already resolved keeps its reason, and reopening it clears the reason. Each answers `200` with the issue's status, `{ "id": "…", "object": "issue", "status": "resolved" }`, and asking for the status an issue already has changes nothing and answers the same.

- **Resolve** closes an open issue. A failure after that is investigated again. Deploying a draft that claims the issue as a fix or an input check resolves it for you.
- **Reopen** opens a resolved or ignored issue again.
- **Ignore** sets aside a change that is yours to make: an issue of the `account` group, or a rejected call. It leaves your lists and Supergood keeps watching it. For any other issue it answers `403`; resolve it instead.

An issue Supergood marked as nothing to do (`dismissed`) is Supergood's to change: resolve, reopen and ignore all answer `403` (`staff_only`).

| Status | `reason` | Meaning |
| --- | --- | --- |
| `403` | `staff_only` | Not a change your organization makes to this issue: ignoring one that is not yours to change, or any change to an issue Supergood marked as nothing to do |
| `409` | `issue_changed` | The issue's status does not allow the change, such as resolving an ignored issue (reopen it first), or it is still under its first analysis; the message names its status |

For the envelope and the other errors, see [Errors and rate limits](errors-and-rate-limits.md).
