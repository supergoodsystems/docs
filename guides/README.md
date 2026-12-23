# Getting started

> What Supergood is, and two ways to build your first integration.

Source: https://dashboard.supergood.ai/guides

## Introduction

Supergood turns actions behind a login into fully documented APIs and MCP tools for enterprise SaaS, web portals and Windows desktop applications. It automatically maintains the APIs as those applications change.

Use Supergood when the official API is missing or lacks a read or write you need. Each endpoint performs one operation. Developers can call it directly, agents can use it as a tool and operators can use it as a node in an existing automation.

**Does the vendor already have an API?** [Search the API Report Card](../api-reference/api-report-card.md) by product name or domain and check the operations you need. Or ask your agent to call [`check_api_coverage`](../api-reference/mcp-server.md#public-api-report-card) with `{"platform":"ClickUp"}`. Both lookups work without an account or key.

### Request access to Supergood

**New to Supergood?** [Request access](https://supergood.ai/get-api) or have your agent follow our [signup guide](../auth.md).

**Already have access?** Open the [dashboard](https://dashboard.supergood.ai) or [sign in for MCP workspace tools](../api-reference/mcp-server.md#optional-workspace-access).

- **Apply yourself.** Enter your work email, name the application or portal and describe the actions you need. For example, read approved orders from Oracle JDE and write shipment tracking numbers back to those orders.
- **Apply through an agent.** Review every field and explicitly approve the application and verification email before the agent calls [`request_supergood_access`](../api-reference/mcp-server.md#request-access-through-mcp). Use one signup channel only. You can skip the API Report Card, even if your application is unlisted.

Confirm your work email yourself so Supergood can review the request. A receipt confirms submission only. After approval, sign in and choose the MCP or UI quick start below. Never share a verification link, password or MFA code with an agent.

### How does Supergood work?

You record yourself doing a task on a platform, and Supergood turns the network calls behind it into a documented RESTful API. It takes five steps:

1. **Set up a service account.** Create a user for Supergood on the platform and save its login as a [service account](platform-authentication.md#service-accounts). You can provision a phone number and custom email domains through Supergood, which reads the codes sent to them, so MFA is handled automatically.
2. **Record the task.** Use the recorder in the Supergood Dashboard, or the [Antibrowser](antibrowser.md) over MCP, to record signing in and performing the actions inside the platform.
3. **Supergood generates the API, fully instrumented.** Supergood analyzes the web pages, the JavaScript and the underlying network calls, then cuts up and pieces together the set of network calls into an API call, and generates its documentation. Every API is generated with instrumentation built in, so each run is fully observable in the [logs](maintaining-integrations.md#logs).
4. **Deploy anywhere.** Deploy each integration as a normal [RESTful API](../api-reference/run-integrations.md) you call from your own code or any REST client, or give it to your agents as a tool, served over the [MCP server](../api-reference/mcp-server.md). Integrations plug into the agent frameworks and workflow tools you already use, such as Claude, OpenAI, LangChain, CrewAI, Mastra, the Vercel AI SDK, n8n, Make and Zapier.
5. **Supergood maintains the API as it runs.** Because each integration is already instrumented, Supergood analyzes its runs as they happen, identifies [issues](maintaining-integrations.md#issue-triage) that arise and pushes fixes for them. Every run, issue and fix is auditable in the Supergood Dashboard or over MCP.

### Why is Supergood faster and more reliable than browser automation or RPA?

For recurring work behind a login, browser automation, computer-use agents and UI-based RPA can require navigating the portal on every run. Once deployed, a generated API reads and writes in real time at the network layer without a browser or an LLM in the production call. This keeps latency low for high-volume or high-value tasks. Supergood uses LLMs to maintain the integration code as the portal changes.

Supergood's agents work out the network calls behind each action in a platform, piece them together in the right order, and apply authentication and MFA, so each action becomes a fully documented and automatically maintained API.

### How are integrations maintained?

Supergood started as an observability platform for third-party APIs, so every generated integration is fully instrumented, monitored and maintained by default. Automated maintenance was built as a feature from inception. When a platform changes, the Supergood platform is designed to catch and identify the change and push updates to the APIs automatically.

### When should I use Supergood?

Use Supergood to build APIs for systems lacking APIs like:

- enterprise cloud applications (the portals and systems your team signs in to)
- [desktop applications](desktop-apps.md)
- some mobile applications

Examples include:

- EHRs and practice management systems
- insurance and payer portals
- legacy ERPs
- property management systems
- loan origination systems
- business banking accounts
- vertical CRMs
- freight carrier and logistics portals
- supplier and platform portals
- utility portals
- government websites

Supergood is not intended for use in consumer applications like Facebook or Instagram.

## MCP Quickstart

Start by checking public API coverage. To record, build, test, deploy or run an integration, sign in to your workspace.

If you'd rather work in the UI, the Supergood Dashboard, see [UI Quickstart](#ui-quickstart). To call integrations from your own code, see [your integrations' API reference](https://dashboard.supergood.ai/docs/api) in the Supergood Dashboard.

### How do I connect my agent to Supergood?

Add `https://mcp.supergood.ai/mcp` as a Streamable HTTP server. Leave credentials blank. Ask your agent, “Does ClickUp have an API or MCP server?” It can call `check_api_coverage` immediately. If you already have Supergood installed, use the existing connection.

For [workspace tools](../api-reference/mcp-server.md#optional-workspace-access), sign in when prompted or use the client’s authentication action. Your client may ask you to approve a server or tool separately.

**Claude**

**Step 1: Add a custom connector**

Open [**Customize > Connectors**](https://claude.ai/customize/connectors), select **Add**, then **Add custom connector**. On Team and Enterprise plans, an Owner adds it in [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors), and members then connect it from their own list.

**Step 2: Enter the server URL**

Use `https://mcp.supergood.ai/mcp`.

**Step 3: Connect and enable tools**

Enable the Supergood tools you want Claude to use. Sign in for workspace access.

**Claude Code**

Add the server from the command line:

```bash
claude mcp add --transport http supergood https://mcp.supergood.ai/mcp
```

For workspace tools, run `/mcp` in Claude Code, select `supergood` and authenticate in the browser.

**Cursor**

Add the server to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "supergood": {
      "url": "https://mcp.supergood.ai/mcp"
    }
  }
}
```

For workspace tools, start sign-in from Cursor’s MCP server list.

**Codex**

To connect without starting OAuth, add this entry to `~/.codex/config.toml` and start a new session.

```toml
[mcp_servers.supergood]
url = "https://mcp.supergood.ai/mcp"
```

For workspace tools, run `codex mcp login supergood`. For long integration runs, set `tool_timeout_sec = 310` in the same section.

**Continue with workspace access**

For the remaining steps, sign in with your dashboard account, choose your organization, review the permissions and approve the connection. Refresh your client’s tool list. For key-based setup, see [Connect with a key](../api-reference/mcp-server.md#connect-with-a-key).

### How does my agent create a service account?

Your agent can create the service account for you, so there's no need to open the dashboard. You do need to be an admin of your Supergood organization, which means **Admin** is turned on for you in [**Settings > Users**](https://dashboard.supergood.ai/settings?tab=users). If it isn't, ask another admin in your organization to turn it on.

Ask your agent to create a service account. The tools for it are on the admin MCP server, `https://mcp.supergood.ai/mcp/admin`, which only organization admins can connect. Add it to your client the same way you added the first server, as its own connection with its own sign-in. The organization server can help: its `list_mcp_servers` tool gives your agent the admin server's URL and the command or link to add it.

Your agent then uses two tools:

1. `list_integration_projects` to find the platform.
2. `create_service_account` with the email or username and the password that Supergood should sign in with. To receive text-message codes, it sets `phoneNumber` to `true`, which buys a Supergood phone number. For an authenticator app, it passes a `totpCode`.

Create the service account first, before the user exists on the platform. Then create or invite that user on the platform with the same email address, password and phone number, and give it permission to do what your integration needs.

To do this from your own code, see [Create a service account](../api-reference/service-accounts.md#create-a-service-account) in the API reference. For the full provisioning order, managed email domains and phone numbers, TOTP secrets, permissions and message forwarding, see [Service Accounts](platform-authentication.md#service-accounts).

### How do I record the task?

Describe the portal task to your agent in plain language. Include the inputs and the result you expect. Supergood needs a recording of the service account signing in for a new login API and a separate recording of each action. Your agent can record, import and describe these through MCP without a manual upload.

> “Check which appointments are open for a given location and date. Return the next three openings. Show me what you plan to record before you start.”

The session tools are on the Antibrowser MCP server, `https://mcp.supergood.ai/mcp/browser`. Add it to your client as its own connection, or ask your agent: `list_mcp_servers` gives the URL and the command or link to add it.

1. Confirm the account, task and data that the agent may record. For each session, the agent calls `session_start` with `network_capture: "full"` and `retention: "development"`. This retains request and response bodies, which can contain sensitive information. Use approved test data.
2. Have the agent capture the sign-in flow, including any MFA or authorization prompts. You can ask for a live link to take over any step. Keep passwords and codes out of chat.
3. End each session with `session_stop`. Record one action per session. Skip the sign-in recording if a working login API already covers that flow.

For the full list of session tools, see [Antibrowser MCP server](../api-reference/antibrowser-mcp.md).

### How do I build the integration?

This time your agent needs the builder MCP server, `https://mcp.supergood.ai/mcp/build`. Add it the same way, as its own connection.

Your agent can work in [Project Workspace](https://dashboard.supergood.ai/project-workspace) directly through MCP.

1. Select the platform with `list_projects` and find the completed sessions with `list_sessions`.
2. Call `import_sessions` with each session key, a descriptive label and the purpose `authentication` for sign-in or `endpoint` for a task. Check `list_recordings` for failed imports and capture issues before continuing.
3. Once the recordings are ready, start a draft with `create_draft`. Use `send_message` to give the workspace assistant each `recording_ref`, your task description, the inputs and the expected result. Ask for a plan covering login and the actions that reuse that session.
4. Review the proposed plan. When you approve it, your agent can use `build_plan` to start the build.

### How do I test the integration?

Your agent tests the integration with `run_test`. The test runs the integration's code in a sandbox against the real platform, signed in as a test account. It checks the session, signs in if it needs to, then runs the integration. Keep in mind that it sends real requests, so it may create or change records on the platform.

### How do I deploy the integration?

Your agent either asks a person in your organization to review and deploy it, or deploys it itself if your connection is allowed to. There are two ways to deploy:

- With `request_review`, your agent asks a person in your organization to review the draft and deploy it. The tool returns a link for you to send them.
- With `deploy`, your agent deploys the draft itself, with no person approving it. This only works if your connection was given permission to deploy. Supergood runs an automatic check on the code first, and nothing goes live if the check finds problems.

### How does my agent run the integration?

Once the integration is deployed, your agent runs it with `run_integration`, naming the service account to use. The Supergood MCP server isn't tied to one service account, so your agent says which account to use each time it signs in or runs an integration. It usually goes like this:

1. `list_integrations` to find the integration.
2. `get_api_spec` to read its request schema, response schema and examples.
3. `list_service_accounts` to get the `serviceAccount` value to pass.
4. `get_auth_status` to check the sign-in, then `run_auth` with the auth integration if the account isn't signed in or its session is no longer valid. When `get_auth_status` can't tell (`valid` is `null`), `run_auth` with `check: true` asks the platform without signing in.
5. `run_integration` with that `serviceAccount` and arguments that match the schema.

`run_integration` checks first that the service account is signed in. If the session is missing or no longer valid, it returns an error and does not sign in for you, so your agent needs to call `run_auth` and run it again.

### How do I monitor the integration?

Your agent reads the integration's logs and its issues through the Supergood MCP server:

- **Logs.** `search_runs` finds runs by integration, status and time. For a failed run, `get_run_explanation` says why it failed and what to do about it, and `get_run_evidence` returns the HTTP calls and browser actions the run left behind.
- **Issue tracker.** Supergood groups failed production runs into issues, one per cause, and analyses each one. `list_issues` and `get_issue` read the issues along with that analysis.

When an issue comes with a suggested fix or improvement, your agent can act on it. Using the builder tools from earlier, it starts a draft for the issue with `create_draft`, has the fix built, and asks for a review with `request_review`. The draft shows up in [Project Workspace](https://dashboard.supergood.ai/project-workspace) in the Supergood Dashboard, so a person can look it over and deploy it there. The same logs and issues are in the dashboard too, under [**API Logs**](https://dashboard.supergood.ai/integration-runs) and the **Issues** panel.

### What should I read next?

- [MCP server](../api-reference/mcp-server.md) lists every tool and explains how to connect with a key.
- [Service Accounts](platform-authentication.md#service-accounts) explains how to set up the user on the platform, assign permissions and handle MFA.

## UI Quickstart

This guide walks you through building your first integration in the UI, the [Supergood Dashboard](https://dashboard.supergood.ai). Everything happens in [**Project Workspace**](https://dashboard.supergood.ai/project-workspace), which is the dashboard's home page.

You'll record yourself doing a task on a platform, let the assistant plan and build the integration, then test and deploy it.

If you'd rather work from an AI client, see [MCP Quickstart](#mcp-quickstart).

### 1. Create a platform

Open [**Project Workspace**](https://dashboard.supergood.ai/project-workspace). If this is your organization's first platform, you'll see **Connect your first platform**. Select **Connect your own platform**, or **Take the tutorial** if you'd like to try the steps on a sample platform first. If you already have a platform, select **Create platform** instead.

If someone else will do the recording, choose **Send a setup link** instead. They don't need a Supergood account.

### 2. Sign in once

Use the browser provided on the right-hand side of the screen to authenticate all the way into the platform. When you're in, select **Finish login**.

### 3. Save the account

Next you'll see **Save the account you signed in with**. Supergood fills this in from the sign-in you just did, so check that the details are right and select **Save account**. This becomes the [service account](platform-authentication.md#service-accounts) that Supergood uses on the platform. If the platform already has an account, you won't see this step.

You can also add accounts yourself from the [**Service accounts**](https://dashboard.supergood.ai/project-workspace/service-accounts) tab in [Project Workspace](https://dashboard.supergood.ai/project-workspace), by selecting **New account**. From there you can **Buy a number** to receive text-message codes. To set up an email domain for your accounts, open [**Settings > Service Accounts**](https://dashboard.supergood.ai/settings?tab=serviceAccounts) and select **Purchase a domain** or **Use your own domain**.

### 4. Record the task

You can also ask your agent to [record the task through Supergood MCP](#how-do-i-record-the-task). With your approval, it can capture sign-in and each action separately, import the recordings and send your task description to the builder.

1. Describe what the integration does.
2. Select **Start recording**.
3. Do the task in the browser. It helps to talk through what you're doing as you go, because the assistant uses your narration when it plans.
4. Select **Finish recording**.

To record more tasks, select **Record another action**. If someone else knows the task better, select **Ask someone else to record** and send them the link.

### 5. Review the plan and build

When you're done recording, select **Review actions and build**. The assistant comes back with a plan that lists each integration with its **Input** and **Output**.

If the plan looks right, select **Approve and build**. If it doesn't, select **Ask for changes** and say what to fix. Nothing is built until you approve.

### 6. Test it

Open the integration and go to its **Try it** tab. Pick the service account under **Runs as**, fill in the inputs, and select **Run**. You'll see the result under **Response**.

### 7. Deploy

When you're happy with the test, select **Review & deploy**, look over the changed integrations, and select **Deploy**. Some code changes are reviewed by a Supergood engineer before they go live.

### 8. Call it

Once it's deployed, the integration's **Docs** tab has its documentation, and **Full docs** opens it in the [Integration API Reference](https://dashboard.supergood.ai/docs/api), which has the docs for all your integrations. From here you can:

- Call it from your own code, using [your integrations' API reference](https://dashboard.supergood.ai/docs/api) in the Supergood Dashboard.
- Run it from an AI client, following [MCP Quickstart](#mcp-quickstart).

### 9. Monitor it

Once your integration is running, you can keep an eye on it from two places in the dashboard:

- [**API Logs**](https://dashboard.supergood.ai/integration-runs) lists every run with its status. A failed run has a **Why it failed** card that explains the cause.
- The **Issues** panel in [Project Workspace](https://dashboard.supergood.ai/project-workspace) is your issue tracker. Supergood groups failed production runs into issues, one per cause, and analyses each one for you.

When Supergood's agent has a fix or an improvement to suggest for an issue, you can send it straight into a draft. Select **Fix in a new draft**, or **Improve in a draft** for a code improvement. From there, test and deploy the draft the same way as in steps 6 and 7.
