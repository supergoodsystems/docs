# Run callback

> Receive signed, retried asynchronous integration results and verify them.

Source: https://dashboard.supergood.ai/api-reference/callbacks

An async request may include a `callbackUrl`. Without one, nothing is sent: you follow the run by its ID with [`GET /v1/runs/{integrationRunId}`](runs.md#get-a-run). With one, when the run ends, Supergood sends its result to that URL as a signed HTTP POST, and retries until your receiver answers `2xx` or about 22 hours have passed. Delivery is at least once: the same callback can arrive more than once, so deduplicate on its event ID.

Read [Sync and async calls](run-integrations.md#sync-and-async-calls) first if you have not decided whether your caller should use sync or async execution.

## Callback body

The integration's API reference is the source of truth for its result and error fields. Static platform documentation cannot define one callback schema for every integration.

For object results, the callback body combines the normalized request fields with the integration result. Result fields take precedence when a key exists in both objects. Supergood may also add `_sgRunUrl` when a run link can be attached.

Credential fields in the echoed request, such as `password`, `totpCode`, API keys and any input the integration marks as sensitive, are replaced with `*REDACTED*`. Values Supergood supplies for a service account, such as its stored password, one-time-code seed, metadata or session key, are never echoed.

For array results, the callback body is the array itself. It does not include the request fields or `_sgRunUrl`.

> **Warning: Do not use the callback body as your only correlation mechanism**
>
> The callback body does not guarantee that `integrationRunId` or every original request field will be present. Put your own correlation value in the callback URL, store the acknowledgment's run ID, or use both.

For example:

```text
https://example.com/hooks/supergood?request=abc123
```

Your receiver can associate the delivery with `abc123` before it parses an integration-specific body.

## Headers

| Header | Value |
| --- | --- |
| Content-Type | `application/json` |
| X-Supergood-Signature | `t=<unix seconds>,v1=<hex signature>`. See [Verify the signature](#verify-the-signature). |
| X-Supergood-Event-Id | The callback's ID. It stays the same on every retry and on a replay, so use it to deduplicate. |
| X-Supergood-Event-Type | `run.callback` |
| X-Supergood-Delivery-Id | The delivery's `whd_` ID. A replay is a new delivery with a new ID. |
| X-Supergood-Delivery-Attempt | `1` for the first attempt, `2` for the first retry, and so on. |

Callbacks also send any custom headers configured on the platform. They are read again for every attempt, so a header you change applies to the retries that follow.

## Verify the signature

Each callback is signed with your organization's callback signing secret: [get it](#get-the-callback-signing-secret) or [rotate it](#rotate-the-callback-signing-secret) with your organization's Basic Auth Token.

The signature header has a timestamp and one or more signatures:

```text
X-Supergood-Signature: t=1760000000,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd
```

To verify a callback:

**Step 1: Read the raw body**

Use the request body exactly as received, before any JSON parsing. Parsing and serializing it again changes the bytes, and the signature no longer matches.

**Step 2: Compute the expected signature**

Compute HMAC-SHA256 of the timestamp, a period and the raw body (`<t>.<raw body>`), keyed with the whole `sgws_` secret, as lowercase hex.

**Step 3: Compare**

Accept the request when any `v1` value matches, compared in constant time. Reject it when the timestamp is more than five minutes from your clock, so a captured request cannot be replayed later.

A Node.js receiver:

```javascript
import crypto from 'node:crypto';

const TOLERANCE_SECONDS = 300;

// rawBody: the body exactly as received (a Buffer). header: the
// X-Supergood-Signature header. secret: your sgws_ signing secret.
function verifySupergoodSignature(rawBody, header, secret) {
  if (typeof header !== 'string') return false;
  let timestamp = null;
  const signatures = [];
  for (const part of header.split(',')) {
    const [name, value] = part.split('=');
    if (name === 't') timestamp = Number(value);
    if (name === 'v1' && value) signatures.push(value);
  }
  if (!Number.isInteger(timestamp) || signatures.length === 0) return false;
  if (Math.abs(Date.now() / 1000 - timestamp) > TOLERANCE_SECONDS) return false;
  const expected = crypto
    .createHmac('sha256', secret)
    .update(timestamp + '.')
    .update(rawBody)
    .digest();
  return signatures.some((signature) => {
    const given = Buffer.from(signature, 'hex');
    return (
      given.length === expected.length && crypto.timingSafeEqual(given, expected)
    );
  });
}
```

With Express, read the body raw on the callback route:

```js
app.post(
  '/hooks/supergood',
  express.raw({ type: 'application/json' }),
  (req, res) => {
    const valid = verifySupergoodSignature(
      req.body,
      req.get('X-Supergood-Signature'),
      process.env.SUPERGOOD_SIGNING_SECRET
    );
    if (!valid) return res.status(400).send('Invalid signature');
    // Store req.get('X-Supergood-Event-Id') with the body, and skip an
    // event ID you have already stored.
    res.sendStatus(200);
  }
);
```

A Python receiver:

```python
import hashlib
import hmac
import time

TOLERANCE_SECONDS = 300

def verify_supergood_signature(raw_body: bytes, header: str, secret: str) -> bool:
    timestamp = None
    signatures = []
    for part in (header or "").split(","):
        name, _, value = part.partition("=")
        if name == "t" and value.isascii() and value.isdigit():
            timestamp = int(value)
        elif name == "v1":
            signatures.append(value)
    if timestamp is None or not signatures:
        return False
    if abs(time.time() - timestamp) > TOLERANCE_SECONDS:
        return False
    expected = hmac.new(
        secret.encode(), str(timestamp).encode() + b"." + raw_body, hashlib.sha256
    ).hexdigest()
    return any(
        hmac.compare_digest(expected.encode(), signature.encode())
        for signature in signatures
    )
```

## Delivery behavior

- Supergood retries a failed delivery up to seven times, waiting about 30 seconds, 2 minutes, 10 minutes, 1 hour, 3 hours, 6 hours and 12 hours between attempts: eight attempts over about 22 hours.
- Any non-`2xx` response, a timeout or a connection error is a failed attempt. A `410` response stops the retries.
- Each attempt times out after 120 seconds.
- The callback URL must use `http` or `https` and resolve to a public address. Supergood does not deliver to private, loopback, link-local or cloud metadata addresses, and does not retry a URL it refuses.
- Supergood follows a redirect only to the same origin, or from `http` to `https` on the same host.
- A failed delivery does not change the run's status. Poll run status for the run's own outcome.
- If Supergood cannot record a callback for delivery, which happens only during an internal outage, it sends one attempt directly instead. That attempt has no `X-Supergood-Signature`, event or delivery headers, may follow a redirect to another public host, and is not retried. A receiver that requires a valid signature rejects it, so when a run's callback has not arrived, poll the run's status for its outcome.
- A run that a worker never picks up, or that stops before it finishes, still sends a callback with an `error`. A canceled run sends none.
- Each attempt, with the status your receiver returned, is recorded on the dashboard run.

## Receiver checklist

**Step 1: Verify the signature**

Check `X-Supergood-Signature` against the raw body before storing or processing anything.

**Step 2: Store first, once**

Save the event ID, headers and raw JSON body in a durable queue or table. Skip an event ID you have already stored.

**Step 3: Return 2xx**

Respond within a few seconds. Do not wait for downstream processing to finish.

**Step 4: Process using the integration reference**

Parse success and error fields according to that integration's documented response schemas.

If deliveries keep failing, list them with the [delivery log](#delivery-log-and-replay) or open the run in the dashboard's API Log to see each response.

## Get the callback signing secret

Each callback is signed with your organization's callback signing secret. Fetch it with your organization's Basic Auth Token:

```bash
curl -X GET "https://api.supergood.ai/v1/callbacks/signing_secret"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"
```

```json
{
  "object": "callback_signing_secret",
  "endpoint": "whe_4c9x0m2k7r8t1v5w3y6z",
  "secret": "sgws_…",
  "secret_hint": "sgws_…Qx7A",
  "previous_secret_expires_at": null
}
```

## Rotate the callback signing secret

```bash
curl -X POST "https://api.supergood.ai/v1/callbacks/signing_secret/rotate"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"   -H "Content-Type: application/json"   -d '{ "overlap_seconds": 86400 }'
```

The response has the new secret. For `overlap_seconds` (default one day, at most seven days), callbacks carry two `v1` signatures, one for each secret, so a receiver that still has the old secret keeps verifying. Deploy the new secret to your receivers within that window.

## Delivery log and replay

List a run's deliveries, with every attempt.

```bash
curl -X GET "https://api.supergood.ai/v1/webhook_deliveries?run=7f0c9a4e-4a2c-44e4-a3ff-21191b214b65"   -H "Authorization: Basic $SUPERGOOD_BASIC_AUTH_TOKEN"
```

A delivery's `state` is `pending` or `retrying` while attempts remain, then `succeeded` or `failed`. Send a finished delivery again with `POST /v1/webhook_deliveries/{id}/replay`. A replay keeps the event ID and the body, is signed again, and gets a new set of retries. Send an `Idempotency-Key` header to make a replay request safe to retry.
