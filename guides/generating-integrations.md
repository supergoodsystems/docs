# Generating integrations

> From a recording to a deployed integration you can run.

Source: https://dashboard.supergood.ai/guides/generating-integrations

You generate an integration by recording yourself doing the task once. Supergood's agents analyze the recording, work out the network calls behind it, and piece them together into a documented API. You test it against the real platform, then deploy it.

You can do all of this in the Supergood Dashboard, or from an AI client over MCP.

## How it works

### How do I generate an integration?

Need a Supergood account? [Get started](README.md#request-access-to-supergood).

You generate integrations from recordings of the tasks:

1. Set up a service account on the platform.
2. Record yourself doing the tasks on the platform. Do each task end to end with real clicks: actually submit the form, upload the file or save the record. Supergood learns from the network calls the platform makes, and those only happen when the task is really done. If you can, narrate what you're doing as you go. The assistant uses your narration when it plans, which makes the integrations more accurate.
3. Supergood analyzes the web pages, the JavaScript and the underlying network calls, then cuts up and pieces together the network calls behind each task into an API call.

Documentation for the API is generated as well. You then test the integration and deploy it.

You do this in [**Project Workspace**](https://dashboard.supergood.ai/project-workspace) in the Supergood Dashboard, or from an AI client over MCP. The [UI Quickstart](README.md#ui-quickstart) and the [MCP Quickstart](README.md#mcp-quickstart) walk through each.

## Recordings

### How do I make a recording?

Record the task yourself in the dashboard, ask someone else to record it, or record it in the Antibrowser. A recording is where an integration starts:

- **Record it yourself in the dashboard.** In [Project Workspace](https://dashboard.supergood.ai/project-workspace), describe what the integration does, select **Start recording**, do the task in the browser provided, and select **Finish recording**. It helps to talk through what you're doing as you go, because the assistant uses your narration when it plans.
- **Ask someone else to record.** Select **Ask someone else to record**, or **Send a setup link** when you create the platform, and send them the link. They don't need a Supergood account.
- **Record with the Antibrowser.** An agent, or a person through a live link, does the task in an [Antibrowser](antibrowser.md) session started with full network capture. Open the session under [**Antibrowser Sessions**](https://dashboard.supergood.ai/antibrowser-sessions) and select **Generate from recording** to save it to a platform.

When you're done recording, select **Review actions and build**. The assistant comes back with a plan that lists each integration with its **Input** and **Output**. Select **Approve and build**, or **Ask for changes** and say what to fix. Nothing is generated until you approve.

## Testing

### How do I test an integration?

Run it against the real platform before you deploy it, from the dashboard or from an agent.

- **In the dashboard:** open the integration and go to its **Try it** tab. Pick the service account under **Runs as**, fill in the inputs, and select **Run**. You'll see the result under **Response**.
- **From an agent:** the `run_test` tool runs the integration's code in a sandbox against the real platform, signed in as a test account. It checks the session, signs in if it needs to, then runs the integration.

A test sends real requests, so it may create or change records on the platform.

## Deploying

### How do I deploy an integration?

Deploying makes a draft live. Select **Review & deploy** in the dashboard, or have an agent call `request_review` or `deploy`.

- **In the dashboard:** select **Review & deploy**, look over the changed integrations, and select **Deploy**. Some code changes are reviewed by a Supergood engineer before they go live.
- **From an agent:** `request_review` asks a person in your organization to review the draft and deploy it, and returns a link for you to send them. The link opens **Review & deploy** on the request, where the person approves it, which deploys the draft, or declines it. Deploying the draft from the dashboard decides the request too: approved if the draft is as it was when review was requested, superseded if it has changed. `list_review_requests` shows the agent what was decided. `deploy` deploys the draft with no person approving it, which only works if your connection was given permission to deploy. Supergood runs an automatic check on the code first, and nothing goes live if the check finds problems.

Once it's deployed, the integration's **Docs** tab has its documentation, and **Full docs** opens it in the [Integration API Reference](https://dashboard.supergood.ai/docs/api), which has the docs for all your integrations.

### How do I roll back an integration?

If a new version breaks something you rely on, put an earlier one back. Open the integration's **History** tab, which lists every deployed version:

- **Try this version** runs that version's code with your **Try it** inputs. Nothing is saved.
- **Compare with current** shows what changed.
- **Restore this version** saves that version's code into a draft. Deploy the draft and the earlier version is live again.

To roll back from your own code, and to run an earlier version until the rollback is live, see [Roll back an integration](../api-reference/rolling-back-integrations.md) in the API reference.

## Running integrations

### How do I call a deployed integration?

Once it's deployed, an integration is a RESTful API you can call from your own code, and a tool an AI agent can call over MCP. Its **Docs** tab, and the [Integration API Reference](https://dashboard.supergood.ai/docs/api), have the exact request URL and inputs.

- **From your own code:** call it synchronously and the result comes back in the same response, or asynchronously and Supergood can send the result to a callback URL you give it. Use sync when the integration finishes within five minutes and your application can keep the request open. Use async when it can't.
- **From an AI agent:** connect the agent to the [Supergood MCP server](../api-reference/mcp-server.md), and your deployed integrations become tools it can call.

The API reference covers the details: [Sync and async calls](../api-reference/run-integrations.md#sync-and-async-calls) and [Running integrations in production](../api-reference/run-integrations.md#running-integrations-in-production).
