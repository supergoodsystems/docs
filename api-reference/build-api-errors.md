# Errors

> What each error code from the build API and its jobs means, and what to do about it.

Source: https://dashboard.supergood.ai/api-reference/build-api-errors

The build API, `/v1/build`, lets a coding agent draft, test and deploy integrations in [Project Workspace](https://dashboard.supergood.ai/project-workspace). It signs in as a builder: an OAuth access token for the `/mcp/build` resource, which a person in your organization approves. When its draft is ready, a builder either deploys it with a `deploy` job or asks for review, and a person in your organization approves the request in the dashboard.

A builder deploys only if its connection was granted `build:deploy`. `build:deploy` covers everything `build:workspace` does, plus deploying any open draft of a platform, including one a person made. The person approving a connection grants it by ticking **Deploy drafts to Live without a person approving them** on the approval page, which starts unticked, or the client asks for it by name. Any person in your organization can approve it, as any of them can deploy in the dashboard. A connection is one person's approval of one client, and that person's latest approval of it decides: once they connect the same client again with deploying left off, no token of that connection deploys. A client that asks for `build:deploy` by name is not shown that choice, and approving it grants deploying each time: disconnect it to stop it deploying. A client that registers itself anew each time it connects starts a new connection instead, and the earlier one keeps what it was granted until you disconnect it in [**Settings > Connected Apps**](https://dashboard.supergood.ai/settings?tab=connectedApps). Approving again with deploying ticked gives it to the token that approval issues, and back to an earlier token that was issued with it. A token issued without it stays without it. [Approve a client again](mcp-server.md#approve-a-client-again) has the rule for every server. A builder's deploy is a person's Deploy in Project Workspace: the same checks, and Supergood's automatic deploy check on the code before anything goes live. Deploy history shows it as the builder's, deployed for the person who approved the connection.

## Where an error appears

A request the API refuses answers with an HTTP error status and this body:

```json
{
  "error": {
    "type": "conflict",
    "code": "review_pending",
    "message": "This draft is waiting for review and cannot change. A person decides it in the dashboard; if you asked for the review, withdraw it to keep working.",
    "review_request_id": "brev_…",
    "job_id": "bjob_…",
    "request_id": "…"
  }
}
```

`code` names the case, and the tables below list every code. `type` groups codes by HTTP status:

| Status | Type |
| --- | --- |
| 400, 405, 413 | `invalid_request` |
| 401 | `unauthenticated` |
| 403 | `permission_denied` |
| 404 | `not_found` |
| 409 | `conflict` |
| 412 | `precondition_failed` |
| 429 | `rate_limited` |
| 500 | `internal` |
| 503 | `unavailable` |

The other fields are the details each code lists below, such as `param` for the field to correct. Every response also carries an `X-Request-Id` header with the same value as `request_id`.

Every change is a job. Draft writes, plan decisions, review requests and deploys run within their request, so a refused one answers with the error above, and `job_id` names the job that recorded the failure. Assistant turns, plan builds and tests start after their request answers `202`. When one of those fails, the job records the error:

```json
{
  "id": "bjob_…",
  "object": "build_job",
  "type": "test",
  "status": "failed",
  "error": {
    "code": "base_changed",
    "message": "…",
    "status": 409,
    "details": {
      "expected_hash": "…",
      "current_hash": "…"
    }
  }
}
```

A job's `error.code` is the code a request would answer with, `error.status` is its HTTP status, and `error.details` holds its other fields. Read the job with `GET /v1/build/jobs/{job_id}`. Add `?wait=30` to wait up to 30 seconds for it to finish, or follow it with `GET /v1/build/jobs/{job_id}/events`.

## Access

| Code | Status | Meaning | What to do |
| --- | --- | --- | --- |
| `unauthenticated` | 401 | No valid access token for the `/mcp/build` resource. The header is missing, or the token is unknown, expired, revoked, issued for another resource or without a build scope, or the person who approved the connection is no longer in your organization. Organization API keys and service-account keys are not accepted. | Connect again through the `/mcp/build` OAuth flow, then send the new token as `Authorization: Bearer`. |
| `unavailable` | 503 | The token store could not answer. | Retry after `retry_after` seconds. |
| `builder_not_enabled` | 403 | Your organization does not exist or was deleted. A job queued before it was deleted fails with this code. | Contact Supergood if your organization should still exist. |
| `build_scope_missing` | 403 | The connection was not granted the scope this needs, which `scope` names. Drafts, plans and assistant turns need `build:draft`. Tests, turns with `allow_agent_tests`, and setting a platform's default service account need `build:test`. Review requests need `build:review`. Deploys need `build:deploy`, which only the OAuth scope `build:deploy` grants, and the connection's latest approval has to hold it still. | Connect again and grant the scope. For `build:deploy`, tick **Deploy drafts to Live without a person approving them** on the approval page, or have the client ask for the `build:deploy` scope by name. Until then, ask for a review with a `request_review` job. |
| `builder_revoked` | 403 | Before a queued job ran, the connection that submitted it was disconnected, or the person who approved it lost access. | Connect again, then submit the job again. |
| `rate_limited` | 429 | More than 300 requests in a minute with this token. | Wait `retry_after` seconds, also sent as the `Retry-After` header. |
| `too_many_streams` | 429 | Too many event streams are open for this job or for your organization. | Close a stream, or poll the job with `?wait=30` instead. |

## Requests and jobs

| Code | Status | Meaning | What to do |
| --- | --- | --- | --- |
| `invalid_request` | 400 | A parameter or field is missing or not valid, and `param` names it. It is also the answer to a field the job type does not take, a body that is not a JSON object or not valid JSON, an `Idempotency-Key` that is not 1 to 255 visible ASCII characters, a malformed path, an unknown `status` filter and a `cursor` the API did not issue. | Correct the request. |
| `payload_too_large` | 413 | The request body is too large. | Send a smaller body. Code and doc content are limited to 512 KB each. |
| `route_not_found` | 404 | No route answers this path. | Check the path. |
| `method_not_allowed` | 405 | The path takes other methods, which the `Allow` header lists. | Send one of the methods in `Allow`. |
| `not_found` | 404 | The platform, draft, endpoint, doc, plan, version, review request or job does not exist in your organization. Another organization's look the same. A queued job whose draft a person deleted fails with this code too. | Check the id. List the platform's drafts or the draft's plans to find current ones. |
| `publish_not_allowed` | 403 | This job type cannot deploy changes. | Deploy with a `deploy` job, or submit a `request_review` job for a person to approve in the dashboard. |
| `idempotency_mismatch` | 409 | This `Idempotency-Key` was already used for a different request. | Use a new key for a new request. |
| `idempotency_in_progress` | 409 | The request with this `Idempotency-Key` is still running. | Retry after `retry_after` seconds to get its job. |
| `job_not_cancelable` | 409 | The job already finished, or it ran within its request. | Read the job instead. |
| `internal_error` | 500 | Something failed on Supergood's side. For a turn, the assistant's run failed. | Retry. If it fails again, contact Supergood with the `request_id` or the job id. |
| `job_interrupted` | 500 | The job stopped before it finished, or was never started. A job reports this once it is well past the longest it can run: 2 hours 15 minutes for a turn, 30 minutes for a test, and 6 hours waiting to start. | Read the draft to see what changed, then submit the job again. |

## Sessions, recordings and platforms

| Code | Status | Meaning | What to do |
| --- | --- | --- | --- |
| `antibrowser_not_enabled` | 403 | Your organization does not exist or was deleted, so there are no sessions to list or import. | Contact Supergood if your organization should still exist. |
| `project_name_taken` | 409 | Your organization already has a platform with this name. `project_id` is that platform. | Use that platform, or choose another name. |

An `import_sessions` job succeeds even when some or all of its sessions were refused. Its result lists them in `refused`, each with one of these codes and `retry`, whether importing the session again can work later. A retry is a new job, so send it with a new `Idempotency-Key`: the same key returns this job and its old refusals.

| Code | Meaning | Retry |
| --- | --- | --- |
| `session_not_found` | No such session in your organization, or it was deleted. | No |
| `session_running` | The session has not ended. | Yes, once it has ended |
| `video_processing` | The session ended and its video is still being saved. | Yes, shortly |
| `nothing_captured` | The session kept no video and no network capture. | No |
| `zero_retention` | The session was zero retention and kept nothing. | No |
| `not_queued` | The import could not be queued. | Yes |

## Drafts and code

| Code | Status | Meaning | What to do |
| --- | --- | --- | --- |
| `draft_closed` | 409 | The draft was deployed or deleted. | Start a new draft. |
| `draft_publishing` | 409 | The draft is being deployed. | Wait for the deploy to finish, then start a new draft. |
| `review_pending` | 409 | The draft has a pending review request, named by `review_request_id`, so it cannot change. A `request_review` job gets this when another builder's request is pending. | Wait for the person to decide. If you filed the request, you can withdraw it with a `withdraw_review` job. |
| `base_changed` | 409 | The code or doc changed since you read it. The `expected_code_hash` or `expected_hash` you sent is not its current hash, which `current_hash` holds. A test that sends `expected_code_hash` gets this when the code moved. | Read it again, apply your change to the current version, and send its new hash. |
| `precondition_failed` | 412 | The same conflict as `base_changed`, when the hash came in an `If-Match` header. | Read the endpoint again and send its new `ETag`. |
| `draft_write_refused` | 400 | The code cannot be saved or run as sent. The code is blank, or the endpoint has no code yet: a first version comes from the assistant building an approved plan. | Send the endpoint's full code. For a new endpoint, ask the assistant for a plan with a turn, then build it with a `build_plan` job. |
| `context_invalid` | 400 | The code's top-level `const context` block is missing or not valid. Its `integrationId` must be written once, as a literal equal to the endpoint's id, and never reassigned. | Restore the block as `read_endpoint` returned it, then save again. |
| `doc_refused` | 400 | The doc cannot be saved or deleted as sent. A skill needs a slug, a name and a description, the content and title cannot be empty, and an API spec or a skill cannot be deleted. | Correct the request. Change an API spec or a skill by saving new content. |
| `doc_invalid` | 400 | The API spec does not pass validation, or the customer guide does not match the spec. `errors` lists the problems. | Fix what `errors` lists, then save again. |

## Issues

`GET /v1/build/projects/{project_id}/issues` lists a platform's [issues](issues.md), `GET /v1/build/projects/{project_id}/issues/{issue_id}` reads one and `.../issues/{issue_id}/runs` lists its failed runs, each with its error and arguments as stored (previews cut at 1,000 characters) and its platform record. `{issue_id}`, and each entry of `issue_ids` below, is an issue's ID or its number, as `ISS-73` or `73`. `GET /v1/build/projects/{project_id}/runs/{run_id}` (the `read_run` tool) reads one production run in full, as the [Project Workspace](https://dashboard.supergood.ai/project-workspace) assistant reads it: `part` `overview` (default), `results`, `logs`, `network`, `browser` (what the code did in a browser, with typed values hidden and a short failure reason for steps with inputs), `request` (one request by `event_id`, with headers and bodies) or `entry` (one field whole), every other value as stored, its fields named as the assistant reads them, which can change with the assistant's reader. When a browser step has `actionsTruncated` set, read the full action list with `part=entry`, `field=actions` and the step ID as `event_id`. While `entry.text.truncated` is true, advance `offset` by the length of `entry.text.text` for the next window.

A draft claims the issues it does something for, and the claim's `fixes` says what: `issue` (the draft fixes the failure), `input_check` (it adds the platform's rule to the request schema) or `code_improvement` (it changes how the code reports the failure). When the draft is deployed (by a `deploy` job or a person), an issue claimed as `issue` or `input_check` is resolved, and one claimed as `code_improvement` has its code improvement cleared and keeps its current status. An issue that is neither open nor ignored by then is left as it is; `resolves_on_publish` on each claim says which, and after the deploy each of the issue's `drafts` records its `publish_outcome`. A claim also carries `from_run_id`, the failed run the work started from, and `changed`, whether the draft has changed the integration the issue fails on since Live.

- A `create_draft` job with `issue_ids` (1 to 10 issues, instead of `name`), an optional `fixes` (default `issue`) and an optional `from_run_id` (one of their failed runs, kept on its issue's claim; a run that is none of theirs is refused with `not_found`) starts a draft named after those issues that claims them. Its result is the draft; read its claims with the draft's read.
- A `claim_issues` job (`draft_id`, `issue_ids`, optional `fixes` and `from_run_id`) claims issues for a draft, or changes what it does for one it already claims; a `from_run_id` that is none of their failed runs is refused with `not_found`. A `release_issues` job (`draft_id`, `issue_ids`) takes its claims back; another draft's claim stays. Both are draft writes, refused while the draft waits for review.
- Several drafts may claim one issue. A draft's read (`GET /v1/build/projects/{project_id}/drafts/{draft_id}`, the `get_draft` tool) lists what it claims in `claimed_issues`, with the other open drafts that claim each.

| Code | Status | Meaning | What to do |
| --- | --- | --- | --- |
| `issue_analysing` | 409 | An issue in `issue_ids` is still under its first analysis, which may merge it into another issue. | Submit the job again once its analysis is done. |
| `not_found` | 404 | An issue in `issue_ids` is not one of this platform, it was merged into another issue, it was analysed again as a Supergood fault, or it was removed because its first analysis failed. | List the platform's issues and use a current ID or number. |

## Plans and assistant turns

| Code | Status | Meaning | What to do |
| --- | --- | --- | --- |
| `plan_state_conflict` | 400 | The plan is not on this draft, or its state does not allow this. Approving needs a proposed plan, building needs a proposed plan or its approved revision, and cancelling needs a plan that has not been built, failed or been cancelled. | List the draft's plans and act on the plan's current state. |
| `plan_stale` | 400 | The revision you named is not the plan's latest, or code the plan was written against has changed since. | Read the plan again and approve its latest revision. |
| `model_not_offered` | 400 | `model_id` names a model this workspace does not offer. | Leave out `model_id`, or name an offered model. |
| `focus_not_found` | 400 | `focus_endpoint_id` is not an endpoint of this draft. | Send the id of one of the draft's endpoints. |
| `account_not_found` | 400 | `service_account_id` is not a test account of this platform. | Send the id of one of the platform's test accounts. |
| `build_budget_exceeded` | 429 | Your organization has used its monthly budget for assistant turns or sandbox runs. `budget`, `limit`, `used`, `resets_at` and `retry_after_seconds` describe it. | Wait until `resets_at`, or ask Supergood to raise the budget. |
| `build_budget_unavailable` | 503 | Your organization's build budget could not be checked, so the turn or sandbox run did not start. | Submit the job again after `retry_after_seconds`. |

## Tests

A test, an assistant turn or a plan build runs as the account in `service_account_id`, or as none. The platform's default, the account your organization tests it with, is `default_service_account` on `GET /v1/build/projects/{project_id}`. `GET /v1/build/projects/{project_id}/service_accounts` lists the accounts, and a `set_default_service_account` job sets the default to its `service_account_id`, or clears it when that is `null`.

| Code | Status | Meaning | What to do |
| --- | --- | --- | --- |
| `test_run_refused` | 400 | The test cannot run as asked. `args` may not name `serviceAccount`; use `service_account_id`. `auth_method_id` must be a login method. The step must fit the endpoint: `login_mode` `check` needs an endpoint that is a login method with a session check, and a test account. | Correct the request. |
| `account_not_found` | 400 | `service_account_id` is not a test account of this platform. | Send the id of one of the platform's test accounts. |
| `base_changed` | 409 | The endpoint's code is no longer the `expected_code_hash` you sent. | Read the endpoint again and test the code it has now. |
| `draft_write_refused` | 400 | The endpoint, or the login method it signs in with, has no code. | Write the code first. |

## Review requests

| Code | Status | Meaning | What to do |
| --- | --- | --- | --- |
| `write_in_progress` | 409 | A job that may change the draft has not finished, and `blocking_job_id` names it. | Wait for that job, then ask again. Reading a job that stopped marks it failed, which releases the draft. |
| `nothing_to_review` | 409 | The draft does not change anything on Live yet. | Change the draft first. |
| `review_not_pending` | 409 | The review request was already approved, declined, withdrawn or replaced. | List the draft's review requests to see where it stands. |
| `not_review_requester` | 403 | Another builder filed this review request, under another person's consent. A request can be withdrawn only by a builder acting under the consent of the person it was filed under. | Wait for a person to decide it, or ask them to decline it in the dashboard. |

A person's approval deploys the draft exactly as you submitted it. If the draft changed after you asked, the request becomes `superseded` and nothing is deployed, so ask again. A newer request from you replaces your older pending one. A builder can work in any open draft of your organization's platforms, including one a person started, so a person may also change a draft while its request waits.

## Deploys

A `deploy` job takes only `draft_id`. It finishes once the deploy has started, and its `result.publication` is the deploy. Follow it with `GET /v1/build/projects/{project_id}/publications/{publication_id}`, using that publication's `id`, until its `status` is `published` or `failed`. `GET /v1/build/projects/{project_id}/publications` lists deploys accepted for rollout. New runs may take a few minutes to pick up the changes. A deploy that the automatic deploy check stopped is `failed` with nothing live, its `error` says why, and its `findings` list what to fix. A deploy the check could not run on is `failed` too; deploy again in a few minutes. Either way the draft stays open.

| Code | Status | Meaning | What to do |
| --- | --- | --- | --- |
| `review_pending` | 409 | The draft has a pending review request, named by `review_request_id`. | Wait for the person to decide. If you filed the request, you can withdraw it with a `withdraw_review` job, then deploy. |
| `write_in_progress` | 409 | A job that may change the draft has not finished, and `blocking_job_id` names it. | Wait for that job, then deploy. |
| `turn_in_progress` | 409 | An assistant turn is running in a conversation on the draft, a person's in the dashboard included, and `conversation_id` names it. Its changes so far would deploy without the rest. | Deploy once the turn has finished. |
| `unavailable` | 503 | Whether an assistant turn is running on the draft could not be checked, so nothing was deployed. | Deploy again in a moment. |
| `publish_refused` | 400 | The draft cannot be deployed as it is, for the reason `message` gives. Live changed an endpoint or doc since the draft changed it (`endpoints` and `docs` name them), an endpoint has no code or a code context that is not valid (`context_problems`), a doc is not valid, the draft changes nothing, or the draft is already being deployed. | Fix what the message names, then deploy again. Take in Live's changes by reading the endpoint or doc on Live and saving your change onto it. |

To undo a deploy, a person rolls the endpoint back from Deploy history in the dashboard, or the builder deploys a draft that restores the earlier code, which it can read with `GET /v1/build/projects/{project_id}/endpoints/{endpoint_id}/versions/{version_id}`.

## Event streams

`GET /v1/build/jobs/{job_id}/events` sends the job as it is, then each progress event, then the finished job, and closes. A comment line arrives every 15 seconds while the job runs. The stream also closes when the token is revoked or building is turned off. If the progress feed is unavailable, the stream sends an `error` event with code `unavailable` and closes. In every case, read the job with `GET /v1/build/jobs/{job_id}` for its state.

For the Platform API's other errors and limits, see [Errors and rate limits](errors-and-rate-limits.md).
