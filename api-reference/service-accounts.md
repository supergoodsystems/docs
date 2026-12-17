# Service accounts API

> Create, list, update, rotate, and delete the accounts Supergood uses with platforms, and mint their API keys.

Source: https://dashboard.supergood.ai/api-reference/service-accounts

A service account is the login Supergood uses on a platform: the username, password and MFA details of a user you set up there. You save those details in Supergood once. After that, your code runs integrations by passing the account's ID, and never has to handle the password or MFA secret itself.

Supergood can also provide the account's phone number and email address, and receive the MFA codes sent to them, so the whole login is managed in Supergood.

For the account setup model, permission guidance, and managed MFA options, start with [Service Accounts](../guides/platform-authentication.md).

## Authentication

All endpoints use the Basic Auth Token from [**Settings > API Keys**](https://dashboard.supergood.ai/settings?tab=apiKeys):

```text
Authorization: Basic YOUR_BASIC_AUTH_TOKEN
```

## Before you create an account

For initial provisioning, work in this order:

1. Create the Supergood service account before creating the platform user.
2. If SMS verification is required, provision the phone number first.
3. Create the platform user with the email and password saved on the service account, and provide the returned phone number during the platform's account setup.

## Account names

- Each account has a `name`, its identifier in Supergood.
- Names are unique within your organization, ignoring case, and are never sent to the platform.
- Several accounts can share one email address or phone number, for example one login used on several platforms or with several tenants.
- Existing accounts are named after their email address, or their phone number, end-user ID or account ID when they have no email.

## The serviceAccount value

Wherever an endpoint takes a `serviceAccount` value, it is one of:

- the account's ID, which is the safest choice
- a value that is exactly one account's name, email address or phone number in the project

How it is matched:

- It is matched exactly, including letter case. The `name` query parameter on the account routes ignores letter case.
- A value that several accounts have, such as a shared email address or one account's name that is another's email, is refused, so prefer the ID.
- When a second account gets the same email, calls that pass that email, and the first account's name while it still equals the email, are refused from then on. Switch those callers to the account ID, or rename the first account.

## Where MFA email goes

Supergood routes the MFA email it receives by address.

| Address | Who receives the mail |
| --- | --- |
| An address at `mfa.getsupergood.ai` | Supergood receives this domain for every organization. The address belongs to one organization while a live account holds it. |
| An address on an inbox domain your organization bought or verified | Only your accounts. Another organization can't save an address on that domain, and an account that already had one stops receiving its mail. |
| Any other address | It may also be used by another organization's account. Mail Supergood receives directly for an address held in several organizations reaches none of them. |

Messages you forward through `POST /webhooks/mfa` still reach your accounts.

## List platforms

`GET /integration-projects` returns the platforms available to the authenticated organization.

```bash
curl "https://api.supergood.ai/integration-projects"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"
```

Use the returned `id` when calling the service-account endpoints.

## List service accounts

`GET /service-accounts/:integrationProjectId` returns the non-sensitive fields for accounts in one platform.

```bash
export INTEGRATION_PROJECT_ID="your-integration-project-id"

curl "https://api.supergood.ai/service-accounts/$INTEGRATION_PROJECT_ID"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"
```

```json
[
  {
    "id": "d290f1ee-6c54-4b01-90e6-d701748f0851",
    "name": "ops-account",
    "username": null,
    "email": "user@example.com",
    "phoneNumber": "+15551234567",
    "phoneNumberSource": "supergood",
    "browserIdentityKey": null,
    "parent": null
  }
]
```

`phoneNumberSource` is `supergood` for a number provisioned by Supergood, `custom` for a number you supplied, or `null` when the account has no phone number. `parent` is the `id` and `name` of the account whose login this one shares, or `null`; see [Sessions that share one login](#sessions-that-share-one-login).

To read the list a page at a time, newest first, pass `page_size` (1 to 200, default 50) or `page_cursor`:

```bash
curl "https://api.supergood.ai/service-accounts/$INTEGRATION_PROJECT_ID?page_size=50" \
  -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"
```

```json
{
  "data": [
    {
      "id": "d290f1ee-6c54-4b01-90e6-d701748f0851",
      "name": "ops-account",
      "username": null,
      "email": "user@example.com",
      "phoneNumber": "+15551234567",
      "phoneNumberSource": "supergood"
    }
  ],
  "next_cursor": "MjAyNi0xMC0xOVQxODowMDowMC4wMDBafGQyOTBmMWVl"
}
```

Send `next_cursor` back as `page_cursor` for the next page. It is `null` on the last page. Without `page_size` or `page_cursor`, the endpoint returns every account as a plain array, as above, even when the query has `limit` or `cursor`.

The paged list needs an organization key. A service-account key gets `403`.
## Suggest a name

`GET /service-accounts/:integrationProjectId/name` returns a name no account in your organization has.

```bash
curl "https://api.supergood.ai/service-accounts/$INTEGRATION_PROJECT_ID/name"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"
```

```json
{ "name": "brave-quiet-otter" }
```

Nothing is reserved; create the account with this `name` promptly. If another account takes it first, the create returns `409`.

## Create a service account

`POST /service-accounts/:integrationProjectId` creates an account. At least one of `email`, `username`, `phoneNumber: true`, `customPhoneNumber`, or `browserIdentityKey` is required. An account with no sign-in needs none of them: give it a `name`, or send `generateName: true`.

```bash
curl -X POST "https://api.supergood.ai/service-accounts/$INTEGRATION_PROJECT_ID"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"   -H "Content-Type: application/json"   -d '{
    "name": "ops-account",
    "email": "user@example.com",
    "password": "replace-with-the-target-account-password",
    "totpCode": "replace-with-the-totp-secret",
    "phoneNumber": true,
    "meta": { "region": "us-east" }
  }'
```

| Field | Type | Description |
| --- | --- | --- |
| `name` | string | How you refer to the account in Supergood. Optional, except that it is required to create a second account with an email your organization already uses. Defaults to the email, username or phone number, with `-2`, `-3` and so on added when another account in your organization already has that value as its name, email or phone number. A name shaped like an ID returns `400`. |
| `generateName` | boolean | Optional. `true` gives the account a generated three-word name such as `brave-quiet-otter` when `name` is not sent. |
| `email` | string | Target account email: the sign-in email, and where Supergood reads emailed MFA codes. |
| `username` | string | The platform's sign-in username. |
| `password` | string | Target account password. Encrypted at rest. |
| `totpCode` | string | TOTP secret, when the platform uses authenticator codes. Encrypted at rest. |
| `phoneNumber` | boolean | Set to `true` to provision a phone number for SMS MFA. |
| `customPhoneNumber` | string | Use a phone number you already control instead of provisioning one. |
| `meta` | object | Optional encrypted metadata, up to 10 KB. |
| `browserIdentityKey` | string | A browser identity (`idn_…`) the account takes its login from, instead of a password. See [Back an account with a browser identity](#back-an-account-with-a-browser-identity). |
| `parent` | string | Optional. The `id` or `name` of an account in the same project whose login this account shares. A session has no `email`, `username`, phone number, `password` or `totpCode` of its own; it carries its own `meta`. `name` may be omitted; a three-word name is generated. |

The TOTP secret is usually obtained while enabling authenticator-based 2FA in the platform. It can be added later with the update endpoint. See [How does Supergood handle authenticator apps?](../guides/platform-authentication.md#how-does-supergood-handle-authenticator-apps) for how to extract the secret from a manual setup key or QR code.

The `201` response contains identifiers and does not echo the submitted secrets:

```json
{
  "id": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "name": "ops-account",
  "username": null,
  "email": "user@example.com",
  "phoneNumber": "+15551234567",
  "phoneNumberSource": "supergood",
  "browserIdentityKey": null,
  "integrationProjectId": "a1b2c3d4-5678-40ab-9def-1234567890ab"
}
```

`meta.username` is still read at sign-in for an account with no `username`.

Accounts may share an email. A create with an email your organization already uses returns `409 Conflict` unless it includes a `name`. With a `name` it creates a second account, and naming either account by that email in `serviceAccount` or a lookup is then refused. Creating an account also returns `409 Conflict` when another account in your organization has the name, or has that value as its email or phone number. An email may also be shared across organizations, except an address at `mfa.getsupergood.ai`: Supergood receives that mail for every organization, so such an address belongs to one organization, and an account in another organization holding it returns `409 Conflict`. An address on another organization's inbox domain also returns `409 Conflict`. A phone number that a service account in another organization already uses, or one being released, also returns `409 Conflict`. Accounts in your own organization may share a number.

An account may have a name and nothing else, for products with no login where the account only keeps a session, proxy and browser profile. Such a create must set `name` or send `generateName: true`; a body with no sign-in field and neither of those is refused with `400`. An account that has a sign-in cannot be changed into one without.

## Sessions that share one login

One login is often used in several places at once: one billing-portal login for a clinic group with a clinic selected per session, or one property-management login across several properties. Model that as one parent account that holds the login and password, and one session per place. Each session is an account of its own, with a `parent`: it signs in as the parent, carries its own `meta` (such as a clinic id), and keeps its own cookie jar, proxy and browser profile. Changing the password is one call on the parent. The parent cannot be an identity-backed account, and an account that has sessions cannot be bound to a browser identity. A session cannot hold a `vault` reference, a browser identity or an `externalUserId`; a session reads vault-held credentials through its parent's reference.

```bash
curl -X POST "https://api.supergood.ai/service-accounts/$INTEGRATION_PROJECT_ID"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"   -H "Content-Type: application/json"   -d '{
    "parent": "billing@example.com",
    "meta": { "clinicId": "204" }
  }'
```

Run integrations with `serviceAccount` set to the session's `name` or `id`. A session's sign-in fields are read from its parent when the integration runs: the parent's `meta`, then the session's own `meta`, then the parent's `email`, `username`, phone number, `password` and `totpCode`, which nothing on the session replaces. A session never has its own `email`, `username`, phone number, `password` or `totpCode`; a create or update that sets one is refused with `400`. A callback for a run made as a session does not echo the fields its parent supplied. MFA codes reach the parent's email or phone number as before. A session reads the parent's proxy unless it has one of its own, and always keeps its own browser profile.

### Adopt an existing account

To turn an account that already exists into a session, `PATCH` it with `parent` set to the id or name of the account whose login it will share. Its email, username, phone number, password, TOTP secret and vault reference are cleared, and so is its cached platform session; its name, id, logs and API keys stay, so callers keep working. An account with a Supergood-provisioned phone number cannot be adopted, nor can an identity-backed account, a Connect connection or an account that has sessions of its own. A parent, once set, cannot be changed or cleared.

```bash
curl -X PATCH   "https://api.supergood.ai/service-accounts/$INTEGRATION_PROJECT_ID/account?id=$SERVICE_ACCOUNT_ID"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"   -H "Content-Type: application/json"   -d '{ "parent": "billing@example.com" }'
```

Deleting a parent deletes its sessions.

## Update a service account

`PATCH /service-accounts/:integrationProjectId/account` updates an existing account. Select the account with exactly one query parameter: `id`, `name`, `email`, or `phoneNumber`. An email or phone number that several accounts share returns `409 Conflict`; use the ID or name instead.

```bash
export SERVICE_ACCOUNT_ID="your-service-account-id"

curl -X PATCH   "https://api.supergood.ai/service-accounts/$INTEGRATION_PROJECT_ID/account?id=$SERVICE_ACCOUNT_ID"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"   -H "Content-Type: application/json"   -d '{
    "password": "replace-with-the-new-password",
    "totpCode": "replace-with-the-new-totp-secret"
  }'
```

At least one updatable field is required.

| Field | Behavior |
| --- | --- |
| `name` | Rename the account. Must be non-empty, not shaped like an ID, unused in your organization, and not another account's email or phone number. Callers that pass the old name must switch to the new one. |
| `username` | Replace the sign-in username, or set to `null` to clear it. |
| `email` | Replace the login email, or set to `null` to clear it. The `email` query parameter still selects the account by its current email. Refused on a session, and on a domain another organization receives mail on. Callers that look the account up by its old email must switch to the new one. Runs recorded under the old email stop counting as the account's for its key and MCP connections, and runs recorded under the new email count only from the change, so the account does not take over the runs of an account that had the email before. Runs recorded under its ID are not affected; see [Runs API](runs.md#authentication-and-access). |
| `password` | Replace with a non-empty string, or set to `null` to clear it. |
| `totpCode` | Replace with a non-empty string, or set to `null` to clear it. |
| `customPhoneNumber` | Add or replace a customer-provided phone number. A Supergood-provisioned number cannot be replaced through this endpoint, and a number another organization's service account uses returns `409 Conflict`. |
| `meta` | Shallow-merge keys into existing metadata. Set an individual key to `null` to remove it. |
| `browserIdentityKey` | Bind a browser identity (`idn_…`), or set to `null` to unbind it. |
| `parent` | Set once on an account that has none; see [Sessions that share one login](#sessions-that-share-one-login). |

An update that changes nothing returns `200` and writes nothing. A name already in use, or that is another account's email or phone number, returns `409 Conflict`, and so does an update that meets another change to the account while saving: send it again.

An update that changes the email, username, password, TOTP secret, vault reference, or bound identity deletes the account's stored login, so its next auth signs in (or captures) again with what the account holds now. Other updates keep the stored login.

## Rotate credentials

`POST /service-accounts/:integrationProjectId/account/rotate` replaces the account's password, TOTP secret, or both, and drops the platform session Supergood cached for it, so the next run signs in with the new credentials. Select the account as for an update. Naming a [session](#sessions-that-share-one-login) rotates its parent's credentials, the ones it signs in with: the response describes the parent, and the cached sessions of the parent and of all its sessions are dropped.

```bash
curl -X POST \
  "https://api.supergood.ai/service-accounts/$INTEGRATION_PROJECT_ID/account/rotate?id=$SERVICE_ACCOUNT_ID" \
  -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "password": "replace-with-the-new-password" }'
```

The body takes `password` and `totpCode` only, at least one of them, each a non-empty string. A secret you leave out is kept, and so is the metadata.

```json
{
  "id": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "name": "ops-account",
  "username": null,
  "email": "user@example.com",
  "phoneNumber": "+15551234567",
  "integrationProjectId": "a1b2c3d4-5678-40ab-9def-1234567890ab",
  "rotated": ["password"],
  "sessionPurged": true,
  "updatedAt": "2026-10-19T18:00:00.000Z"
}
```

`sessionPurged` is `false` when there was no cached session to drop. If the credentials changed but the session could not be dropped, the response is `503` with the code `session_purge_failed` and `"rotated": true`. Send the same request again.

## Delete a service account

`DELETE /service-accounts/:integrationProjectId/account` deletes the account selected by `id`, `name`, `email`, or `phoneNumber`. It also releases the account's egress proxy, revokes its API keys, and drops its cached platform session. The account's phone number is not released, because a platform may still send sign-in codes to it. Deleting an account also deletes the sessions that share its login.

```bash
curl -X DELETE \
  "https://api.supergood.ai/service-accounts/$INTEGRATION_PROJECT_ID/account?id=$SERVICE_ACCOUNT_ID" \
  -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"
```

```json
{
  "id": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "deleted": true
}
```

Integrations can no longer use the account, and your organization can create a new account with its email.

## Session health

`GET /service-accounts/:integrationProjectId/health` reports, for each account in the project, whether Supergood holds a signed-in session for it and how it has been used. It reads Supergood's own records and does not contact the platform. It returns a page at a time, newest first: pass `limit` (1 to 200, default 50), and send `next_cursor` back as `cursor`.

```bash
curl "https://api.supergood.ai/service-accounts/$INTEGRATION_PROJECT_ID/health?limit=100" \
  -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"
```

```json
{
  "data": [
    {
      "id": "d290f1ee-6c54-4b01-90e6-d701748f0851",
      "name": "ops-account",
      "username": null,
      "email": "user@example.com",
      "phoneNumber": null,
      "tokenActive": true,
      "lastAuthenticatedAt": "2026-10-19T17:42:10.000Z",
      "lastValidatedAt": "2026-10-19T17:58:03.000Z",
      "validationCount": 12,
      "lastUsedAt": "2026-10-19T17:58:03.000Z",
      "callCount": 140,
      "lastEvent": "validate"
    }
  ],
  "next_cursor": null
}
```

| Field | Description |
| --- | --- |
| `tokenActive` | `true` when a cached session exists, `false` when none does, `null` when the session store could not be read. |
| `lastAuthenticatedAt` | When the cached session last signed in. |
| `lastValidatedAt` | When the cached session was last checked against the platform. |
| `validationCount` | How many times the cached session has been checked. |
| `lastUsedAt`, `callCount` | The latest and total number of recorded sign-in events for the account. |
| `lastEvent` | The latest sign-in event, such as `new_auth`, `auth_cached`, `auth_failed`, or `validate`. |

To check one account against the platform now, run the integration's validate endpoint with that account.

## Service-account API keys

A service-account API key authenticates as one service account in one platform. Use it where a caller should act for that account only. Send it as Basic auth, `base64(clientId:clientSecret)`, like an organization key.

Create a key:

```bash
curl -X POST \
  "https://api.supergood.ai/service-accounts/$INTEGRATION_PROJECT_ID/account/keys?id=$SERVICE_ACCOUNT_ID" \
  -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"
```

```json
{
  "clientId": "6f1c2e0a-8f3b-4f8e-9a51-2b7d3c4e5f60",
  "clientSecret": "replace-with-the-returned-secret",
  "serviceAccountId": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "integrationProjectId": "a1b2c3d4-5678-40ab-9def-1234567890ab",
  "createdAt": "2026-10-19T18:00:00.000Z"
}
```

The secret is returned only once. A key that goes unused for 90 days expires.

`GET /service-accounts/:integrationProjectId/account/keys` lists the account's keys as `{ "data": [{ "clientId", "createdAt" }], "next_cursor": null }`, without secrets, all on one page. `DELETE /service-accounts/:integrationProjectId/account/keys/:clientId` revokes one key immediately and returns `{ "clientId": "…", "revoked": true }`. Both select the account with the same query parameter as above.

Deleting the account revokes all of its keys.

## Errors from these endpoints

Rotation, deletion, session health, API keys, and the paginated list return errors in this shape, with the same value in the `X-Request-Id` header:

```json
{
  "error": {
    "type": "not_found",
    "code": "service_account_not_found",
    "message": "Service account not found.",
    "request_id": "0b0e4b8c-2f6e-4d8a-9c1e-5f7a3b2d1e40"
  }
}
```

| Status | Code | Meaning |
| --- | --- | --- |
| 400 | `invalid_request` | A parameter or body field is missing or invalid. `param` names it when there is one. |
| 403 | `permission_denied` | The request used a service-account key. Managing service accounts needs an organization key. |
| 404 | `project_not_found`, `service_account_not_found`, `api_key_not_found` | Nothing with that ID in your organization. |
| 409 | `ambiguous_lookup` | More than one account matches the email or phone number. Use `id` or `name`. |
| 503 | `session_purge_failed` | Rotation changed the credentials but could not drop the cached session. Retry. |

## Back an account with a browser identity

If your organization uses the [Antibrowser](working-with-antibrowser.md), a service account can take its login from a [browser identity](antibrowser-identities.md) that a person or an agent already signed in, instead of from a password. Bind the identity when you create the account, or later with the update endpoint:

```bash
curl -X POST "https://api.supergood.ai/service-accounts/$INTEGRATION_PROJECT_ID" \
  -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "browserIdentityKey": "idn_7h2k9m4q1x8c3v5b6n0r" }'
```

```json
{
  "id": "5b0e3f62-2f43-4c5d-9a77-0f1e2d3c4b5a",
  "name": "Identity idn_7h2k9m4q1x8c3v5b6n0r",
  "username": null,
  "email": null,
  "phoneNumber": null,
  "phoneNumberSource": null,
  "browserIdentityKey": "idn_7h2k9m4q1x8c3v5b6n0r",
  "integrationProjectId": "a1b2c3d4-5678-40ab-9def-1234567890ab"
}
```

- An identity-backed account has no password or TOTP secret. `email` and a phone number are optional.
- Binding takes the organization Basic Auth Token. A service account's API key cannot bind an identity, and browser API keys do not work on these endpoints.
- An identity created with one project's API credentials can be bound only with that project's credentials.
- An identity backs at most one account in each platform.
- Binding is the opt-in to reading one captured request out of the identity. See [Identities and service accounts](antibrowser-identities.md#identities-and-service-accounts) for exactly what is read.

| Status | Code | When |
| --- | --- | --- |
| 400 | `invalid_request` | `browserIdentityKey` is not an identity key. |
| 403 | `permission_denied` | The request used a service account's API key, or the identity belongs to another project's credentials. |
| 404 | `identity_not_found` | Your organization has no such identity. |
| 409 | `identity_never_saved` | No session has saved the identity yet. Sign in during a persisting session and end it first. |
| 409 | `identity_already_bound` | Another account in this platform uses the identity. |
| 410 | `identity_gone` | The identity was purged. |

A binding answers with `warnings` when the identity has no proxy exit (`identity_unpinned_egress`). Runs on the account then leave from Supergood's default egress rather than from the IP the identity signed in from, and sites that tie a login to its IP may sign it out. Proxy exits for identities are coming soon.

### Run integrations as an identity-backed account

Name the account in `serviceAccount` by its ID or by the identity key. An identity key is never a session token: sent in place of one, it answers `400`.

```bash
curl -X POST "https://api.supergood.ai/integrations/acme/auth/sign-in/auth" \
  -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "serviceAccount": "idn_7h2k9m4q1x8c3v5b6n0r" }'
```

Auth works as for any service account, except that Supergood captures the login from the identity instead of signing in. Sync and async runs then reuse it until it expires. When the stored login no longer works, runs answer `401` "Authentication failed, please re-auth"; call auth again.

| Reason | Status | What to do |
| --- | --- | --- |
| `identity_login_required` | 401 from auth | The identity is no longer signed in to the site. Sign in again in a persisting session on the identity, end it, then call auth again. |
| `identity_gone` | 410 from auth, 401 from runs | The identity was purged. Bind another identity to the account. |
| `capture_not_supported` | 400 from auth | The integration cannot take its login from an identity yet. |
| `capture_navigation_failed` | 502 from auth | The identity's browser could not open the integration's page. Retry. |
| `identity_saving` | 409 from auth | A session on the identity is still saving. Retry after `retry_after` seconds. |
| `concurrency_limit` | 429 from auth | Your organization is at its concurrent-session limit. Retry after `retry_after` seconds. |

## Forwarding MFA codes

When a platform sends an MFA code or magic link to an inbox or phone number you control, forward the complete message to `POST /webhooks/mfa`. This allows a waiting auth integration to consume the challenge.

```bash
curl -X POST "https://api.supergood.ai/webhooks/mfa"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"   -H "Content-Type: application/json"   -d '{
    "to": "ops@example.com",
    "from": "no-reply@target.example",
    "body": "Your verification code is 123456"
  }'
```

| Field | Description |
| --- | --- |
| `to` | Required. The service-account email address or phone number that received the message. The message reaches every account in your organization with that address. |
| `from` | Required. The sender's email address or phone number. |
| `body` | Required. The complete message text. Do not extract the code yourself. |

A forwarded message is matched only to service accounts in the organization that owns the API key. If `to` is not one of your service accounts, the message is accepted but no integration receives it.

A successful request returns:

```json
{
  "success": true,
  "logId": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "status": "matched",
  "matchedServiceAccount": true
}
```

When `to` is not one of your service accounts, `status` is `unmatched_recipient` and `matchedServiceAccount` is `false`.

Forward the message as soon as it arrives. Auth integrations wait for MFA for a limited time, so batching or delaying messages can cause the login to time out.

## Request limits

Service-account endpoints use the Standard limit of 300 requests per minute. Endpoints that include a platform ID are counted by organization and project. `/integration-projects` and `/webhooks/mfa` use organization-wide Standard buckets.

Rotation, deletion, session health, and the API key endpoints are counted per API key instead. Rotating credentials and creating API keys use the Strict limit of 25 requests per minute; the others use the Standard limit.
