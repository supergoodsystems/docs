# auth.md

Use this guide to **request access to the Supergood platform** on someone’s behalf. You need their permission to apply. No account or key is required to apply or to [connect to Supergood MCP](https://mcp.supergood.ai/llms.txt). Sign in after approval to use the [dashboard](https://dashboard.supergood.ai) and workspace tools.

Supergood generates **atomic, fully documented REST APIs** and MCP tools for tasks you perform **behind a login** in enterprise SaaS applications, web portals and Windows desktop software. Supergood [monitors and automatically maintains the APIs](https://dashboard.supergood.ai/guides/maintaining-integrations.md) as those applications change.

Use Supergood when an application has no official API or its API doesn’t support an operation you need. Operators, developers and AI agents can describe what they need in plain English. Each endpoint performs one operation.

Once deployed, the APIs perform **reads and writes in real time at the network layer**. They’re designed for **high-volume or high-value tasks** that require ultra-low latency, scale or high reliability.

For **recurring portal tasks**, Supergood can be a much better fit than browser automation, computer-use agents or UI-based RPA. Production API calls go directly to the portal **without running a browser or an LLM**, keeping latency low. Supergood uses LLMs only to manage and automatically maintain the integration code as the portal changes.

- **Reads** retrieve data, such as approved orders or outstanding invoices.
- **Writes** change data, for example by creating an invoice or updating an order’s fulfillment status.

**Agents can use the APIs as tools** through MCP. Developers can call the APIs directly, and operators can use them as nodes in existing automations.

**Examples of Supergood-generated APIs and agent tools**

- **Utility portals** — retrieve monthly bills or submit meter readings.
- **Government portals** — check permit status or upload supporting documents.
- **Business banking portals** — download statements or retrieve posted transactions for reconciliation.
- **Cloud-based ERP portals** — read approved sales orders from Oracle JDE and write shipment tracking numbers back to those orders.
- **Windows desktop applications** — retrieve open invoices from a desktop accounting system and update their payment status.

**Before you build an integration**

Supergood is an independent tool for building integrations. It has no affiliation or association with the platforms you decide to connect to.

**How Supergood signs in to applications and portals**

After you get access, your team configures a **service account in Supergood** with the sign-in methods the application or portal requires.

- **A custom email address** on a domain your organization connects or purchases through Supergood, for invitations, sign-in links and verification codes.
- **A real, dedicated phone number** for receiving SMS verification codes.
- **A built-in authenticator** that generates time-based one-time passwords (TOTP) for the account.

Your team then adds the service account as a user on the target platform. The permissions you grant there determine what the integration can read or write.

Supergood handles [sign-in and MFA](https://dashboard.supergood.ai/guides/platform-authentication.md) natively. It automatically retrieves email and SMS codes, generates authenticator codes and reuses signed-in sessions across API calls. It also handles supported CAPTCHAs and other anti-bot challenges automatically. Some challenges still require a person to confirm directly on the platform.

Only request actions the person is authorized to automate. Never ask for service account credentials or MFA codes in chat.

For [Windows desktop applications](https://dashboard.supergood.ai/guides/desktop-apps.md), including those running on an internal server, mention the desktop app in the request. The Supergood team enables desktop deployments on a setup call.

Optional [agent skills](https://supergood.ai/skills) can help before and after signup. Use [portal-to-api](https://supergood.ai/.well-known/agent-skills/portal-to-api/SKILL.md) to assess a task and [supergood-mcp](https://supergood.ai/.well-known/agent-skills/supergood-mcp/SKILL.md) for workspace setup. To install one skill, use `npx skills add supergood.ai --skill <name>`. To apply, use the steps below or the [signup form](https://supergood.ai/get-api). No skill installation is required. A skill never grants permission to submit a request or connect an account.

## 1. Choose the right action

- **Checking API coverage?** Add `https://mcp.supergood.ai/mcp` as a Streamable HTTP server without credentials. Call `check_api_coverage` with a public name like `{"platform":"ClickUp"}`. Respect sharing limits and ask before sharing an inferred name. A lookup never submits an application.
- **Need access to Supergood?** Apply once through `request_supergood_access` on that connection or `POST https://supergood.ai/api/v1/signup` with the person’s permission. They can also use the [signup form](https://supergood.ai/get-api).
- **Already using Supergood?** Open the [dashboard](https://dashboard.supergood.ai) or [connect an agent through MCP](#6-use-supergood-after-approval). Check the organization’s available integrations first.

**Optional research.** If you’re deciding whether the vendor’s own API can do the job, the [API Report Card](https://supergood.ai/api-report-card/api.md) can help. It covers a non-exhaustive list of applications and grades their official APIs. You can skip this lookup and go straight to signup.

- **C or worse** — Consider Supergood for the requested operation.
- **Above C** — Consider Supergood if the official API is missing a read or write operation the person needs.
- **Unlisted** — Supergood may still support the application. You can request access without submitting the platform for research or waiting for a grade.

## 2. Confirm the platform access request

Ask only for missing details. What’s the person’s work email? What’s the name of the portal or application they’re authorized to use? What do they want to read, create or update there?

Show every field and ask, “May I request access to Supergood on your behalf? Supergood will email you to confirm your work address.” Stop without explicit agreement. Exclude passwords, MFA codes, authenticator setup secrets, tokens, customer records and conversation history.

## 3. Submit once

In `use_case`, **name the specific portal or application** and describe what the person wants to read, create or update in 10–2,000 characters. If you only know a category like “cloud-based ERP,” ask which ERP they use. Include the name even when you also send a Report Card slug.

### Through MCP

Show the person `work_email`, `use_case`, `client` (agent name), `model` and any known Report Card slug in `platform`. Use `unknown` for an unavailable client or model. Explain that Supergood records an agent request from `mcp`, sends a verification email and reviews applications manually.

After explicit confirmation, call `request_supergood_access` with those fields, `on_behalf_confirmed: true` and a new random UUID v4 as `idempotency_key`. Skip the HTTP example below. Read-only connections cannot apply. For `unconfirmed`, check for the email first. For `rate_limited`, wait `retry_after` seconds. Reuse the same tool, key and fields for an identical retry. Confirm any changes before using a fresh key.

### Through the signup API

Replace the sample with confirmed details. Include the client name and actual model or `unknown`. Omit `platform` unless you already know the Report Card slug. Use `source` only if accurate. Set top-level `on_behalf_confirmed` to `true` only after consent.

Generate a UUID once. Save it for identical retries.

```http
POST /api/v1/signup HTTP/1.1
Host: supergood.ai
Content-Type: application/json
Idempotency-Key: <new UUID for this request>
```

```json
{
  "work_email": "owner@company.example",
  "use_case": "We want to read approved sales orders from our cloud-based Oracle JDE (JD Edwards) ERP portal and write each shipment’s tracking number back to the corresponding order.",
  "caller": { "kind": "agent", "client": "claude-code", "model": "unknown" },
  "on_behalf_confirmed": true,
  "source": "auth-md"
}
```

## 4. Hand back to the person

MCP status `received` or HTTP 202 means Supergood received the platform access request. Keep the `application_id` for reference. These are the relevant fields from the response.

```json
{
  "application_id": "60763a04-22b2-4880-8c77-8ef47337ab34",
  "status": "received"
}
```

Say “I’ve submitted your request for access to Supergood. Please check your work email and confirm your address so Supergood can review your request.”

Stop here. Permission to submit a request does not authorize any reads or writes in the application. The person opens the link themselves. Never ask for a verification link or code. There’s no application polling endpoint. A receipt grants no account, key or workspace access.

## 5. Recover safely

For the HTTP API, use the status code to decide what to do next.

| Result | Action |
| --- | --- |
| Timeout or 503 | Back off and retry the identical body with the same key. Limit retries. |
| 409 | Check the earlier request. Confirm revised answers and use a fresh key. |
| 413 or 422 | Correct the header or body. Reconfirm changes. Keep the body under 16 KB. |
| 429 | Wait for `Retry-After`. Retain the original key for an identical retry. |

## 6. Use Supergood after approval

Once Supergood approves the request, the person can sign in and use both interfaces with the same account.

- **Web dashboard** — Sign in at [https://dashboard.supergood.ai](https://dashboard.supergood.ai) to build and manage APIs, configure service accounts and review integration logs.
- **MCP workspace tools** — Add [https://mcp.supergood.ai/mcp](https://mcp.supergood.ai/mcp) as a remote server in an OAuth-capable MCP client. The person signs in and authorizes the connection. The agent can then discover and run the organization’s integrations as tools. See the [MCP setup guide](https://mcp.supergood.ai/llms.txt) for client-specific instructions.

Keep credentials out of chat. A 401 alone is never a reason to reapply.

For OAuth discovery, follow `WWW-Authenticate` to the [organization MCP metadata](https://mcp.supergood.ai/.well-known/oauth-protected-resource/mcp) and [authorization server metadata](https://mcp.supergood.ai/.well-known/oauth-authorization-server). OAuth client registration is separate from signup.
