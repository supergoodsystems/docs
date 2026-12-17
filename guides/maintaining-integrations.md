# Maintaining integrations

> Logs, issue triage, automated maintenance, and what to do when something stops working.

Source: https://dashboard.supergood.ai/guides/maintaining-integrations

The integrations are automatically maintained by the Supergood platform. Every integration is fully instrumented, so when a platform changes, Supergood catches it and pushes an update to the API. Network calls are far more stable, and much easier to monitor and fix, than pixels on a screen.

Anything that needs you shows up in the logs and in the issue tracker, with an explanation of what went wrong.

## Logs

### Where can I see an integration's runs?

Every run of an integration is logged: in API Logs in the dashboard, with `search_runs` from an agent, and through the Runs API from your own code.

- **In the dashboard:** [**API Logs**](https://dashboard.supergood.ai/integration-runs) lists every run with its status. A failed run has a **Why it failed** card that explains the cause.
- **From an agent:** `search_runs` finds runs by integration, status and time. For a failed run, `get_run_explanation` says why it failed and what to do about it, and `get_run_evidence` returns the HTTP calls and browser actions the run left behind.
- **From your own code:** see [Runs](../api-reference/runs.md) in the API reference.

## Issue triage

### What is an issue?

Supergood groups the failed production runs of a platform into issues, one per cause, and analyses each one for you.

- **In the dashboard:** the **Issues** panel in [Project Workspace](https://dashboard.supergood.ai/project-workspace) is your issue tracker.
- **From an agent:** `list_issues` and `get_issue` read the issues along with that analysis.
- **From your own code:** see [Issues](../api-reference/issues.md) in the API reference.

When Supergood's agent has a fix or an improvement to suggest for an issue, you can send it straight into a draft. Select **Fix in a new draft**, or **Improve in a draft** for a code improvement, then test and deploy the draft. An agent can do the same with the builder tools: it starts a draft for the issue with `create_draft`, has the fix built, and asks for a review with `request_review`. The draft shows up in Project Workspace, so a person can look it over and deploy it there.

## Automated maintenance

### What happens when a platform changes?

When a platform changes, the Supergood platform is designed to catch and identify the change and push updates to the APIs automatically.

Supergood started as an observability platform for third-party APIs, so every generated integration is fully instrumented, monitored and maintained by default. Automated maintenance was built as a feature from inception. If a failure needs something from you, the failed run says why, and it appears under [Issue triage](#issue-triage).

## When something stops working

### What do I do when an integration fails?

Start from the run that failed. Its **Why it failed** card in [**API Logs**](https://dashboard.supergood.ai/integration-runs) explains the cause, and from an agent, `get_run_explanation` does the same. See [Logs](#logs).

- **The service account is no longer signed in.** Its session has expired. Run the platform's auth integration again, then retry the call. See [Sessions](platform-authentication.md#sessions).
- **The platform changed.** The failure shows up as an issue, with Supergood's analysis of the cause. See [Issue triage](#issue-triage).
- **A run is stuck or no longer needed.** An agent can stop it with `cancel_run`.

To debug or cancel runs from your own code, see [Debugging runs](../api-reference/runs.md#debugging-runs) and [Cancel a run](../api-reference/runs.md#cancel-a-run) in the API reference.
