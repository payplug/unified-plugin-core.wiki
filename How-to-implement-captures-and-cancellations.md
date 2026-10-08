# How to implement captures and cancellations

Hold funds now, settle or release them later. An **authorization** reserves an amount on the
shopper's card without collecting it; you then **capture** all or part of it, or **cancel** (void)
what you no longer need. Like refunds, the follow-up calls are back-office actions with no
shopper-facing flow.

> **Prerequisite:** [How to wire the library](How-to-wire-the-library).

## Step 1 — create an authorization

There is no separate authorization call. It is a normal `createPayment()` with `capture = false`
on `CommonFieldsDto`:

```php
use PayplugUnifiedCore\DataValues\AuthorizationType;

$common = new CommonFieldsDto($accountId, $amountInCents, 'EUR', (string) $order->getId());
$common->capture = false;
$common->authorizationType = AuthorizationType::FINAL_AUTHORIZATION; // optional
$common->partialAuthorization = true;                                 // optional

$output = $service->createPayment($dto);

$output->maxCaptureDate;            // deadline: capture before this or the hold expires
$output->remainingCapturableAmount; // cents still capturable
```

- `authorizationType` and `partialAuthorization` are only valid with `capture = false`; setting
  either on a direct payment throws `InvalidCommonFieldsException` before anything is sent.
- `PRE_AUTHORIZATION` is a hold needing a later final authorization/capture; `FINAL_AUTHORIZATION`
  is a hold on the definitive amount, awaiting only capture.
- With `partialAuthorization`, the issuer may approve less than you asked for.
  `remainingCapturableAmount` then reflects the approved amount.
- **Persist `maxCaptureDate`.** Past it, the call fails with `AuthorizationExpiredException`.

## Step 2 — capture

```php
try {
    $result = $service->capturePayment(
        $operationId,                  // the payment's own id
        $accountId,
        (string) $order->getId(),      // required
        'Capture for order ' . $order->getId(),  // required
        AmountHelper::toCents($amount, 'EUR'), // optional — null captures everything remaining
        null,                           // extraData, optional
        'EUR'                           // required by the API whenever an amount is given
    );
} catch (MultipleCaptureNotAllowedException $e) {
    // second+ capture refused: this account/processor allows one capture per authorization
} catch (AuthorizationExpiredException $e) {
    // past maxCaptureDate
} catch (PaymentAlreadyCapturedException $e) {
    // already settled — treat as a replay
} catch (OperationConflictException $e) {
    // 409 / duplicate: a concurrent or repeated request
} catch (CardOperationException $e) {
    // issuer refused the capture
}
```

Pass a `$currency` whenever you pass an `$amount`; this is checked locally and throws
`InvalidCaptureRequestException` otherwise, as does an empty `orderId`/`description`. A zero or
negative amount throws `CaptureAmountException`. Nothing is sent in any of these cases.

## Step 3 — or cancel

```php
$result = $service->cancelPayment(
    $operationId,
    $accountId,
    (string) $order->getId(),
    'Cancel order ' . $order->getId(),
    null,   // null cancels in full; an integer cancels part of it
    null,
    'EUR'
);
```

A partial cancellation needs the contract to have it enabled, else
`PartialCancellationNotAllowedException`. If anything was already captured, the API requires the
*exact* remaining authorized-but-uncaptured balance as the amount.

## Do not trust the derived "remaining" amounts

`CaptureOutput::$remainingCapturableAmount` and
`CancellationOutput::$remainingCancellableAmount` are `requestedAmount - amount`, nothing more.

- The cancellation figure ignores earlier captures: 1000 authorized, 600 captured, 400 cancelled
  reports 600 remaining while the truth is 0.
- The capture figure assumes `amount` is cumulative across partial captures and that
  `requestedAmount` is the authorized amount rather than the original request. Neither has been
  confirmed against a real success response.

Keep your own running balance and use these as hints only.

## Idempotency is yours

UPC holds no state, so it cannot stop a double capture. It does give you distinct types for "this
already happened" — `OperationConflictException`, `PaymentAlreadyCapturedException`,
`PaymentAlreadyCancelledException` — so your idempotency layer (`IPaymentRepository` + `ILock`, as
in [How to handle webhooks](How-to-handle-webhooks#idempotency)) can treat a replay as a no-op
rather than an error.

> **Known gap:** a 2xx with `execCode` `0002`/`0003` (non-terminal) falls through to a generic
> `ApiException`. If you retry after it, you risk a double operation once the first resolves.

## Checklist

- [ ] Authorization created with `capture = false`; `maxCaptureDate` stored
- [ ] `$operationId` is the payment's id, from `IPaymentRepository`
- [ ] `orderId` and `description` always non-empty
- [ ] `$currency` passed whenever `$amount` is
- [ ] Running captured/cancelled balance tracked on your side
- [ ] Replay exceptions treated as no-ops, not failures
- [ ] Capture attempted before `maxCaptureDate`

## Failure modes

| Symptom | Cause |
|---|---|
| `InvalidCommonFieldsException` on create | `authorizationType`/`partialAuthorization` set with `capture = true` |
| `InvalidCaptureRequestException` | Empty `orderId`/`description`, or an `$amount` without `$currency` |
| `CaptureAmountException` / `CancellationAmountException` | Amount zero or negative |
| `PaymentNotFoundException` | Unknown payment id (404) |
| `OperationConflictException` | 409, or a duplicate on cancel: concurrent/repeated request |
| `MultipleCaptureNotAllowedException` | A later capture on an authorization that allows only one |
| `AuthorizationExpiredException` | Captured after `maxCaptureDate` |
| `PaymentAlreadyCapturedException` / `PaymentAlreadyCancelledException` | Operation already applied |
| `PaymentNotCapturableException` / `PaymentNotVoidableException` | Payment no longer in a state that allows it |
| `AmountExceedsAvailableException` | Amount above what remains |
| `PartialCancellationNotAllowedException` | Partial cancel on a contract without it |
| `CardOperationException` | Issuer refused |

> The not-found and business-outcome exceptions are **siblings** of `ApiException`, not
> subclasses. See [Error handling](Home#error-handling).
