# How to handle webhooks

Every payment in this library is asynchronous. `createPayment()` returning 2xx means the payment
was **accepted**, not that the shopper paid. The authoritative outcome arrives as an HTTP call to
the `notificationUrl` you set on `CommonFieldsDto`.

**An integration without a working webhook has orders that never leave "pending."** This page is
not optional reading for any flow.

> **Prerequisite:** [How to wire the library](How-to-wire-the-library) — you need
> `IPaymentRepository`, `ILock` and `IOrderStateMutator`.

## The endpoint's obligations

Your controller must:

1. Be **publicly reachable** — not `localhost`, not behind basic auth, not IP-restricted to your
   office
2. Pass the **raw request body** to UPC, not a parsed array
3. Pass the request **headers** as an array
4. Respond **2xx quickly** — do the work, then answer; a timeout is treated as a failure and retried
5. Be **idempotent** — the same notification will arrive more than once

## Parsing

```php
use PayplugUnifiedCore\Exceptions\InvalidNotificationException;
use PayplugUnifiedCore\Utilities\Helpers\WebhookNotificationHelper;

$expected = $configuration->get('payplug_webhook_authorization_header');

try {
    $operation = WebhookNotificationHelper::parse($headers, $rawBody, $expected);
} catch (InvalidNotificationException $e) {
    // bad signature, malformed JSON, or missing/wrong-typed fields
    return new Response('', 400);
}
```

`parse()` verifies the signature, decodes the JSON, checks that `id`, `execCode`, `orderId` and
`amount` are all present with the right types, maps the exec code to an outcome, and returns an
`OperationData`:

| Property | Type | Meaning |
|---|---|---|
| `operationId` | `string` | the operation's own id — your idempotency key |
| `execCode` | `string` | raw platform code, e.g. `'0000'` |
| `outcome` | `string` | a `PaymentOutcome` constant |
| `amount` | `int` | minor units |
| `orderId` | `string` | the `orderId` you sent on `CommonFieldsDto` |

`amount` must be a real JSON integer — a quoted `"1000"` makes `parse()` throw.

### Why the raw body matters

Frameworks that eagerly parse request bodies will hand you an array. `parse()` needs the original
string. In Symfony that is `$request->getContent()`; in WordPress,
`file_get_contents('php://input')`. Read it before anything else consumes the stream.

## Signature verification

`verifySignature()` does a constant-time comparison of the `Authorization` header against your
configured secret (header lookup is case-insensitive). There is **no HMAC over the body** — the
platform only offers a shared secret set at webhook-creation time.

> **Important caveat:** when `$expectedAuthorizationHeader` is empty, verification is **skipped and
> the notification is accepted unverified**. This is deliberate but **known temporary** — no
> merchant currently has a way to configure a webhook secret at all. Do not treat it as settled
> behaviour, and do not build anything that depends on unverified notifications being accepted.
> Configure a secret as soon as the platform supports one.

## Idempotency

Notifications are retried, and can arrive concurrently. Two mechanisms, both yours to apply:

```php
$operationId = $operation->operationId;

if ($paymentRepository->isTreated($operationId)) {
    return new Response('', 200);          // already handled — 200, not an error
}

if (!$lock->acquire('payplug_op_' . $operationId, 30)) {
    return new Response('', 409);          // a concurrent delivery holds it; it will retry
}

try {
    $paymentRepository->save($operation);
    $orderStateMutator->apply($operation->orderId, $operation->outcome);
    $paymentRepository->markTreated($operationId);
} finally {
    $lock->release('payplug_op_' . $operationId);
}
```

Key on **operation id**, not order id — one order can produce several operations (a payment and
later a refund), and keying on the order would make the second one look like a duplicate.

Always `release()` in a `finally`. A lock leaked by an exception blocks that operation until its
TTL expires.

## The `THREE_DS_PENDING` trap

This is the single most damaging mistake available in this flow.

The notifier has been observed sending a notification with `execCode "0001"` — 3DS authentication
required — **before** the real, final notification for the same operation. `parse()` returns it
normally, with `outcome === PaymentOutcome::THREE_DS_PENDING`.

Treat it as **"no new information yet"**:

```php
use PayplugUnifiedCore\DataValues\PaymentOutcome;

if ($operation->outcome === PaymentOutcome::THREE_DS_PENDING) {
    return new Response('', 200);   // acknowledge; do NOT markTreated()
}
```

**Calling `markTreated()` on a pending notification permanently blocks the final one** from ever
being applied — the order stays pending forever, and no retry will fix it because your own
idempotency check now rejects the good notification. This failure is silent and looks like the
platform never sent anything.

The resolution needs no special handling: the later notification arrives, `parse()` returns the
final outcome, and your normal path applies it.

## Polling fallback

If a webhook is lost or delayed, fetch the operation directly:

```php
$response = $service->getOperation($operationId);   // public endpoint
$response['status'];  // 200
$response['body'];    // raw JSON, same shape a webhook delivers
```

`UnifiedApiPaymentService::getOperation()` hits the **public** endpoint and returns the same flat,
webhook-shaped payload. Use it to resolve an operation stuck in `THREE_DS_PENDING`.

Its 404 is **not** special-cased — it throws the generic `ApiException`, because a caller polling
as a fallback treats every failure the same way.

> Do not use `UnifiedApiOperationService` for this. It targets a private endpoint observed
> returning 403 for a merchant's own credentials. See [Services](Home#services).

## Exec codes

`ExecCodeMapper::toPaymentOutcome()` is the translation `parse()` uses:

| Exec code | Outcome |
|---|---|
| `'0000'` | `PaymentOutcome::PAID` |
| `'0001'` | `PaymentOutcome::THREE_DS_PENDING` |
| anything else | `PaymentOutcome::FAILED` |

## Checklist

- [ ] Endpoint publicly reachable, and excluded from CSRF protection
- [ ] Raw body read before any framework parsing
- [ ] `InvalidNotificationException` returns 4xx, not 500
- [ ] `isTreated()` checked before doing work; duplicates answered **200**
- [ ] `ILock` acquired per operation id, released in a `finally`
- [ ] `markTreated()` **never** called for `THREE_DS_PENDING`
- [ ] Webhook secret configured once the platform supports it

## Failure modes

| Symptom | Cause |
|---|---|
| Orders permanently pending after a 3DS payment | `markTreated()` called on a `THREE_DS_PENDING` notification |
| `InvalidNotificationException` "payload is malformed" | Body arrived parsed, or `amount` came as a string |
| `InvalidNotificationException` about the signature | Configured secret differs from the one set at webhook creation |
| Duplicate order transitions | No `isTreated()` check, or keyed on order id instead of operation id |
| Notifications stop after one failure | Non-2xx returned for a duplicate — answer 200 instead |
| Operation blocked until TTL | Lock not released in a `finally` |
