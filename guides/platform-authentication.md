# Authenticating into Platforms

> How Supergood signs in to a platform: service accounts, MFA, CAPTCHAs and sessions.

Source: https://dashboard.supergood.ai/guides/platform-authentication

Supergood signs in to a platform the way a person on your team would: as a dedicated user that you set up, called a service account. The service account inherits that user's permissions on the platform, so an integration can do exactly what the user can. Login and MFA are handled end to end, automatically. Supergood receives the codes sent by email or SMS directly and generates the codes for authenticator apps, so nobody has to copy a code by hand.

Once an account is signed in, Supergood keeps the session and reuses it, so your integrations stay signed in between calls.

## How it works

### How does Supergood authenticate into platforms?

If you need a Supergood account, [request access](README.md#request-access-to-supergood) first. After approval, sign in to the dashboard or authorize your MCP client. Your work email verifies your request. The service account below signs in to the application you connect.

Supergood signs in to your target platform, the software your integrations connect to, as a service account: a dedicated user, with a real email address and phone number, that you add to the target platform like any other member of your team. Supergood receives the messages sent to that email address and phone number, so it handles MFA automatically, and nobody has to copy a code by hand.

Setting one up takes three steps:

1. **Create the service account in Supergood.** Give it an email address on a domain you purchase or connect through Supergood, and buy a phone number if the target platform sends codes by SMS.
2. **Add it to the target platform.** Create or invite that email address as a user on the target platform, with the same password, and give the purchased number as the user's phone number.
3. **Grant permissions.** Give the user access to everything your integrations will do. An integration can do exactly what that user can.

From then on, the target platform's auth integration signs in with the stored login whenever it needs to, and every other integration on that target platform reuses the signed-in session. [Service accounts](#service-accounts) and [MFA](#mfa) below cover each step in detail.

## Service accounts

### What is a service account?

A service account is a dedicated user on the platform your integration connects to. It is the identity Supergood uses there: anything an integration does appears on the platform as done by that user.

### How do integrations use a service account?

An integration signs in to the platform as its service account and reuses that session, so your application only names the account and never sends its password. In detail:

- Each service account belongs to one platform.
- The platform's auth integration signs in with the account's stored credentials. The other integrations on that platform reuse the signed-in session.
- Your application names the account by its ID, or by a name, email address or phone number that no other account on the platform has.
- Your application never sends the password or TOTP secret with a request.

Two less common setups: an account can have no sign-in at all and exist only to keep a session, and several sessions can share one login through a parent account. See [Service accounts](../api-reference/service-accounts.md) and [Sessions that share one login](../api-reference/service-accounts.md#sessions-that-share-one-login).

### How do I set up a service account?

Create the service account in Supergood first, then create the matching user on the platform with the same email address, password and phone number.

**Step 1: Create the service account in Supergood**

Open [**Settings > Service Accounts**](https://dashboard.supergood.ai/settings?tab=serviceAccounts), or the [**Service accounts**](https://dashboard.supergood.ai/project-workspace/service-accounts) tab in [**Project Workspace**](https://dashboard.supergood.ai/project-workspace). Select the platform and create an account. Choose the email address and enter the password you intend to use for the user on the platform.

Creating the Supergood record first makes the address available before the platform sends an invitation, sign-in link or MFA challenge.

**Step 2: Buy a phone number if the platform uses SMS**

Select **Buy a number** on the service account before you create the user on the platform. Supergood provisions a number and receives the messages sent to it.

If the service account has not been saved yet, buying the number creates the account with the email and password you entered.

**Step 3: Create the user on the platform**

Create or invite the service-account email address as a team user on the platform, with the same password you saved in Supergood. If you bought a phone number, give that exact number when the platform asks for the user's phone or SMS verification number.

If the platform's activation flow makes you set a different password, update the service account with the final password before you authenticate.

**Step 4: Set up MFA**

Complete the platform's email, SMS or authenticator setup. Email and SMS challenges sent to the service-account address or the purchased number arrive in Supergood. If the platform uses TOTP, copy the setup secret from its authenticator setup and add it to the service account.

**Step 5: Grant permissions**

Give the user permission to perform every action your integrations will call. Include access to the right organizations, workspaces, locations or other data scopes.

**Step 6: Authenticate and test**

Run the platform's auth integration, then test each integration with the service account. A successful login proves the credentials work. It does not prove the account has permission for every operation.

### What permissions does a service account need?

Give the account every permission on the platform that your integrations need. Go through the Integration API Reference and match each integration to the action it performs on the platform.

For example:

- An integration that reads invoices may need access to all relevant business units.
- An integration that creates or updates invoices also needs write permission.
- Export, billing, user-management and administrative integrations may each need separate permissions.

Before going live:

- Test every integration you intend to use, including write operations.
- Confirm that the account can access every required workspace, location or customer record.
- Add permissions when you start using an integration with additional requirements.

If authentication succeeds but an integration returns a permission or access error, check the account's role and data scope on the platform first.

### When do I update a service account?

Update the service account whenever its password, TOTP secret, role or data access changes. After a password or MFA change, run a forced authentication so the cached session is replaced. See [Authentication](../api-reference/run-integrations.md#authentication) for the authentication lifecycle.

### When should I create separate service accounts?

Create separate service accounts when integrations need different tenants on the platform, permission sets, environments or audit boundaries. Do not reuse one account across data boundaries just to save setup work.

Accounts can share one login email. Give each a name that says which tenant or boundary it serves.

### Can I use my own login instead of a service account?

Yes. If the target platform doesn't ask for MFA, save your existing username and password as the service account, and Supergood signs in with them.

If it does ask for MFA, Supergood needs to receive the codes. Pick whichever fits the target platform:

- **SMS.** Buy a phone number in Supergood and change the login's phone number on the target platform to it.
- **Authenticator app.** Add the login's TOTP setup secret to the service account, and Supergood generates the codes. If you no longer have the secret, set up the authenticator again on the target platform to get a new one.
- **Codes you receive yourself.** Forward each code to Supergood as it arrives. See [Forward an MFA code](../api-reference/service-accounts.md#forwarding-mfa-codes).

A dedicated user is still the better choice where you can add one: a login that a person also uses means two sets of sign-ins and MFA codes on one account, and the person has to stay involved whenever the target platform asks for a code.

## MFA

### Which kinds of MFA does Supergood handle?

Supergood handles a platform's MFA for you. There are four ways a code can reach it:

- **Email.** Provision a custom domain for your service accounts' email addresses. Supergood receives the mail and reads the code or link.
- **SMS.** Provision a phone number for the service account. Supergood receives the text messages.
- **Authenticator apps.** For apps such as Google Authenticator, save the account's setup secret and Supergood generates the codes.
- **Codes you receive yourself.** If the code goes to an inbox or phone that you control, send it to Supergood with a webhook. See [Forward an MFA code](../api-reference/service-accounts.md#forwarding-mfa-codes) in the API reference.

Each is described below.

### How does Supergood get MFA codes sent by email?

Supergood receives mail sent to an address on a domain you buy or connect through it, and matches each message to the service account. Use the exact service-account email address when you create or invite the user on the platform. If the platform sends login messages to a different address, Supergood cannot match them to the account.

| Address | How its mail reaches Supergood |
| --- | --- |
| An address on a domain you purchase through Supergood, such as `acme-ops.com` | Directly. Select **Purchase a domain** in [**Settings > Service Accounts**](https://dashboard.supergood.ai/settings?tab=serviceAccounts). |
| An address on a domain you already own, connected and verified through Supergood, such as `ops.acme.com` | Directly. Select **Use your own domain** in [**Settings > Service Accounts**](https://dashboard.supergood.ai/settings?tab=serviceAccounts). |
| An inbox your organization controls that is not connected to Supergood | It does not, on its own. Your system must forward each complete MFA email or magic-link message to Supergood as soon as it arrives. |

When Supergood receives an MFA code, magic link or sign-in message directly, it matches the message to the service account by the recipient address. A waiting auth integration can then use it without anyone copying a code by hand.

After creating the account, send a test message to the address and confirm that it appears in the account's **MFA Logs** tab. This catches domain or recipient mistakes before an authentication run is waiting for a code.

### How does Supergood get MFA codes sent by SMS?

Supergood receives the texts sent to a number you buy on the service account. Texts to a number you supply have to be forwarded.

| Number | How its texts reach Supergood |
| --- | --- |
| A number you buy with **Buy a number** on the service account | Directly. Supergood provisions the number and receives its text messages. |
| A number your organization controls, set through the [Service accounts API](../api-reference/service-accounts.md) | They do not, on their own. Your system must forward them. |

A few things to know:

- Buy the number before you create the user on the platform, and give that exact number during the platform's account or MFA setup.
- Send a test text message and confirm that it appears in **MFA Logs** before relying on the number for a production login.
- A Supergood-provisioned number cannot be replaced on an existing service account. If the identity needs a different number, plan the change in both Supergood and the platform so they continue to match.

### How does Supergood handle authenticator apps?

Supergood generates the codes itself from the setup secret saved on the service account, so nobody has to read them off an app. The TOTP value saved on a service account is the long-lived setup secret used to generate authenticator codes. It is not the six-digit code an authenticator app is showing right now.

To find the secret:

1. Start enabling authenticator-based 2FA on the platform. Most platforms show a QR code.
2. Look for an option such as **Can't scan it?**, **Enter a setup key** or **Manual setup**. The Base32 value shown there is the TOTP secret to save in Supergood.
3. If the platform only shows a QR code, decode it to see its `otpauth://totp/...` URI, and copy the value of its `secret` parameter into the service account.

For example, from `otpauth://totp/Example?secret=JBSWY3DPEHPK3PXP&issuer=Example`, save `JBSWY3DPEHPK3PXP`, not the full URI or a six-digit code.

### What if the codes go to an inbox or phone Supergood doesn't receive?

Forward each message to Supergood as soon as it arrives. You only need this when you use an inbox or phone number that Supergood does not receive directly.

- Forward the complete message to the Platform API, with the original recipient, sender and message body. Keep the full body: the auth flow may need a magic link or the text around the code, not only a six-digit value.
- The recipient must match the email address or phone number saved on the service account.
- Forward messages immediately. Authentication flows wait for a challenge for a limited time.

See [Forward an MFA code](../api-reference/service-accounts.md#forwarding-mfa-codes) for the endpoint and request format.

## CAPTCHAs

### Does Supergood handle CAPTCHAs?

Yes. Supergood primarily tries to avoid CAPTCHAs rather than solve them. It intends to use a platform respectfully, the way a very efficient office worker might, so a CAPTCHA rarely needs to come up.

If a CAPTCHA is presented, Supergood will try to solve it if needed. Supergood runs on proprietary, in-house stealth infrastructure, in integrations and in [the Antibrowser](antibrowser.md).

## Sessions

### How does Supergood keep a service account signed in?

Each platform has an auth integration that signs the service account in. Supergood keeps the session it creates, and the platform's other integrations reuse it when you pass the same service account. You sign in once, not on every call.

A session does not last forever. When it is no longer usable, the next call returns an authentication error; it does not sign in again for you. Run the auth integration again, then retry the call if it is safe to repeat.

For the endpoints that sign in, check a session, force a fresh login and answer an MFA challenge, see [Authentication](../api-reference/run-integrations.md#authentication) in the API reference.
