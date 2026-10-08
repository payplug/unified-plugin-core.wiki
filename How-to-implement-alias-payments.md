# How to implement alias payments (one-click)

The shopper pays with a card they saved during an earlier purchase. **No card data is involved** —
no hosted fields, no JavaScript, no token. You send an alias id your plugin stored previously.

> **Prerequisite:** [How to wire the library](How-to-wire-the-library). The alias itself is
> created during a [Hosted Fields payment](How-to-implement-Hosted-Fields#saving-a-card) —
> you cannot create one here.

## The flow

```
1. shopper picks a saved card at checkout
2. look up its aliasId against the customer
3. build PaymentDto  ──▶ createPayment()  ──▶ PaymentOutput
4. branch on the output (3DS may still be required)
5. webhook delivers the final outcome
```

Steps 3–5 are identical to Hosted Fields — same method, same output type, same webhook. Only the
DTO differs.

## 1. Getting an alias in the first place

During a Hosted Fields payment with `saveFutureUsage`, `PaymentOutput::$aliasId` carries the newly
created alias:

```php
if ($output->aliasId !== null) {
    $cardRepository->save($customerId, $output->aliasId);
}
```

**Persist it against the customer, not the order.** An alias outlives the order that created it —
that is the entire point.

The alias id is the only thing the Unified API's creation response returns; it carries **no card
metadata**. If you want to show "Visa •••• 4242" at checkout, fetch the operation separately
(`getOperation()`) or fall back to the client-supplied values from tokenization — which are
untrusted and must be format-validated before you store them. See
[Hosted Fields](How-to-implement-Hosted-Fields#what-the-callback-gives-you).

## 2. Build the DTO

```php
use PayplugUnifiedCore\Dto\BrowserDto;
use PayplugUnifiedCore\Dto\CommonFieldsDto;
use PayplugUnifiedCore\Dto\CustomerDto;
use PayplugUnifiedCore\Dto\PaymentDto;
use PayplugUnifiedCore\Utilities\Helpers\AmountHelper;

$common = new CommonFieldsDto(
    $accountId,
    AmountHelper::toCents($order->getTotal(), 'EUR'),
    'EUR',
    (string) $order->getId()
);
$common->notificationUrl = 'https://shop.example.com/payplug/webhook';
$common->successUrl      = 'https://shop.example.com/checkout/confirm';
$common->cancelUrl       = 'https://shop.example.com/checkout/payment';

$dto = new PaymentDto(
    $common,
    $aliasId,      // required
    'ONE_CLICK',   // required — 'ONE_CLICK' or 'SUBSCRIPTION'
    new BrowserDto($ip, $referrer, $userAgent),
    new CustomerDto((string) $customer->getId(), $customerEmail)
);
```

Three differences from `HostedFieldDto` worth internalising:

| | `HostedFieldDto` | `PaymentDto` |
|---|---|---|
| Card source | `hfToken` from the JS SDK | `aliasId` you stored |
| `recurringMode` | optional — only when creating an alias | **always required** |
| Alias creation | supported via `saveFutureUsage` | **rejected** |

`recurringMode` is required here because the platform needs to know *why* a stored card is being
charged: `'ONE_CLICK'` for a shopper-present purchase, `'SUBSCRIPTION'` for a recurring one.

### You cannot create an alias while using one

`PaymentDtoValidator` throws `InvalidPaymentException` if `paymentMethod` contains
`saveFutureUsage` at all — even `false`. Setting `paymentMethod['id']` or `paymentMethod['storedId']` directly is also rejected;
the alias travels as the constructor's `$aliasId` argument, and the DTO writes it into both
`paymentMethod.storedId` (current Unified API contract) and `paymentMethod.id` (previous contract,
kept during the transition) when building the payload.

`paymentMethod` is otherwise optional here, and useful for overriding the alias's saved metadata:

```php
$dto->paymentMethod = array('details' => array('selectedBrand' => 'VISA'));
```

## 3. Create and branch

```php
use PayplugUnifiedCore\Exceptions\ApiException;
use PayplugUnifiedCore\Exceptions\InvalidPaymentException;

try {
    $output = $service->createPayment($dto);
} catch (InvalidPaymentException $e) {
    // validation failed — nothing was sent
} catch (ApiException $e) {
    // $e->getCode() is the HTTP status
}
```

Validation runs before the network call, so `InvalidPaymentException` guarantees nothing was
attempted.

**A saved card does not mean no 3DS.** Issuers can and do challenge one-click payments, so handle
`redirectHtml` exactly as in the Hosted Fields flow:

```php
if ($output->redirectHtml !== null) {
    return $this->renderRaw($output->redirectHtml);
}
```

`$output->aliasId` comes back set to the alias you paid with — reused, not newly created. Don't
store it a second time.

As always: a 2xx is acceptance, not payment. Wait for the [webhook](How-to-handle-webhooks).

## Alias lifecycle — your responsibility

UPC holds no state, so everything here is your plugin's job:

- **Deletion.** Offer shoppers a way to remove a saved card, and delete your stored alias when they
  do.
- **Expiry.** An alias can stop working (card expired, revoked at the issuer, deleted merchant-side)
  with no notification to you. A payment failing on a stored alias should offer a fresh Hosted
  Fields payment rather than retrying.
- **Ownership.** Scope aliases to the customer account that created them. Never let an alias id be
  chosen by client input — look it up server-side from the authenticated customer. An alias id
  accepted from a form is an invitation to charge someone else's card.
- **Guest checkout.** No stable customer identity means nowhere sound to attach an alias. Don't
  offer saved cards to guests.

## Checklist

- [ ] Aliases persisted against the customer, never the order
- [ ] Alias resolved server-side from the authenticated customer — never from request input
- [ ] `recurringMode` always set
- [ ] `saveFutureUsage` never set on a `PaymentDto`
- [ ] `redirectHtml` handled — one-click can still trigger 3DS
- [ ] A failing alias falls back to a full card entry, not a retry
- [ ] Saved cards hidden from guest checkout

## Failure modes

| Symptom | Cause |
|---|---|
| `InvalidPaymentException` naming `aliasId` | Empty alias — your lookup returned nothing |
| `InvalidPaymentException` naming `recurringMode` | Not set; unlike Hosted Fields it is mandatory |
| `InvalidPaymentException` about `saveFutureUsage` | Present on `paymentMethod`; remove the key entirely |
| `InvalidPaymentException` about `paymentMethod.id` or `storedId` | Set directly; pass it as the `$aliasId` argument |
| `ApiException` on a previously working card | Alias likely dead — fall back to Hosted Fields |
