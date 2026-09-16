# How to implement Hosted Fields

The shopper types their card details into iframes hosted by the payment provider, on your own
checkout page. Your server never sees a PAN — the JavaScript SDK exchanges the card data for a
single-use **`hfToken`**, and that token is all your backend handles.

This guide covers the whole chain: the JS that produces the token, the handoff to your backend,
and the UPC call that turns it into a payment.

> **Prerequisite:** [How to wire the library](How-to-wire-the-library) — you need a
> constructed `UnifiedApiPaymentService` and a connected merchant before any of this works.

## The flow

```
NAVIGATEUR                        PLANET (back)                      PAYPLUG
    |                                  |                                |
    |  1. page checkout + lib HF       |                                |
    |<---------------------------------|                                |
    |  2. saisie carte dans iframes PayPlug --------------------------->|
    |  3. createToken() -> hfToken     |                                |
    |--------------------------------->|                                |
    |                                  |  4. OAuth2 client_credentials  |
    |                                  |------------------------------->|
    |                                  |  5. POST /payments             |
    |                                  |     capture=false + hfToken    |
    |                                  |------------------------------->|
    |                                  |  6a. execCode 0000 -> autorisé |
    |                                  |  6b. redirect.url/html -> 3DS  |
    |  7. challenge 3DS (si 6b)        |                                |
    |<---------------------------------|                                |
    |  8. retour successUrl / cancelUrl|                                |
    |--------------------------------->|                                |
    |                                  |  9. GET /payments/{id} pour    |
    |                                  |     confirmer l'issue          |
    |                                  |<------------------------------>|
    |                                  |                                |
    |            ... plus tard, à l'expédition ...                      |
    |                                  | 10. POST /payments/{id}/capture|
    |                                  |     amount optionnel           |
    |                                  |------------------------------->|
    |                                  | 11. POST /payments/{id}/void   |
    |                                  |     pour libérer le reliquat   |
    |                                  |------------------------------->|
```

Steps 1–3 are the front end. Steps 5–6 are UPC. Step 8 is
[How to handle webhooks](How-to-handle-webhooks) — **the payment is not finished until it arrives.**

---

## 1. Render the form

Four containers, one per hosted field, plus hidden inputs to carry the tokenization result back to
your server:

```html
<div id="card-container"></div>
<div id="brand-container"></div>
<div id="expiry-container"></div>
<div id="cvv-container"></div>

<div id="hf-error" hidden></div>
<button type="button" id="hf-submit">Pay</button>

<input type="hidden" name="hostedfields_token" />
<input type="hidden" name="hostedfields_selected_brand" />
<input type="hidden" name="hostedfields_save_card" />
```

The container ids are yours to choose — you pass them to the SDK in the next step. The names above
match a working integration, so they are a safe default.

## 2. Load and mount the SDK

```html
<script src="https://<provider-host>/hosted-fields/v2.2.0/hosted-fields.min.js"></script>
```

> **The host is environment-dependent** and this wiki deliberately does not publish one. A working
> integration loads v2.2.0 from an internal *staging* host; a sandbox build is also served from
> `js.sandbox.dalenys.com`. Confirm the correct sandbox and production URLs for your account rather
> than copying either — and make it a plugin setting, not a hardcoded string in a template.

Initialise, then **explicitly call `load()`** — construction alone mounts nothing:

```js
const hfields = window.dalenys.hostedFields({
  companyId: params.companyId,
  fields: {
    brand:      { id: 'brand-container', version: 2, style: FIELD_STYLE },
    card:       { id: 'card-container', placeholder: '•••• •••• •••• ••••', enableAutospacing: true, style: FIELD_STYLE },
    expiry:     { id: 'expiry-container', placeholder: 'MM/YY', style: FIELD_STYLE },
    cryptogram: { id: 'cvv-container', placeholder: 'CVV', style: FIELD_STYLE },
  },
  locale: params.locale,           // 2-letter language code, e.g. 'fr'
});

hfields.load();
```

### Where `companyId` comes from

It is the merchant account's **`company_ref`**, read from the account resource — *not* from
`IConfigurationRepository::getPublicKeyId()` / `getPublicKeyValue()`.

> Those two contract methods are described as "Hosted Fields public key material", but the working
> v2.2.0 integration authenticates the SDK with `companyId` alone and uses neither. If you are
> implementing `IConfigurationRepository` from scratch, implement them — they are on the interface —
> but do not expect the Hosted Fields front end to consume them. Treat the discrepancy as open.

Render `companyId` into the page server-side, escaped for a JS context, alongside the locale and
your translated error strings.

### Three mounting traps

These are each worth a bug you don't have to find yourself:

1. **Never mount into a hidden container.** The fields are cross-origin iframes; mounting them
   inside a `display: none` element breaks their rendering permanently — reopening the container
   does not fix it. Call `load()` only once the payment method is actually selected and visible.
2. **The style whitelist is tiny, and failure is total.** Only a small set of CSS properties is
   accepted inside the iframes (`font-size`, `color`, `background-color` and similar). Passing an
   unsupported one — `height`, for example — makes the SDK throw, which aborts **every** field, not
   just the one it complained about. Stick to the properties in your provider's documented example.
3. **Sizing and backgrounds are not controllable this way.** Style the *container* you own; the
   field's inner document is not yours to lay out.

```js
const FIELD_STYLE = {
  input:          { 'font-size': '14px', color: '#2B343D', 'background-color': 'transparent' },
  '::placeholder': { 'font-size': '14px', color: '#969a9f' },
};
```

## 3. Tokenize

`createToken()` takes a callback. **`execCode === '0000'` is the only success** — anything else is
a failed tokenization, and you must show the shopper an error rather than submitting:

```js
document.querySelector('#hf-submit').addEventListener('click', (event) => {
  event.preventDefault();

  hfields.createToken((result) => {
    if (result.execCode !== '0000') {
      showError(params.error.tokenization_failed);
      return;
    }

    const brand = (result.selectedBrand || '').toUpperCase();
    if (!ALLOWED_BRANDS.includes(brand)) {
      showError(params.error.unsupported_brand);
      return;
    }

    form.querySelector('[name=hostedfields_token]').value = result.hfToken;
    form.querySelector('[name=hostedfields_selected_brand]').value = brand;
    form.querySelector('[name=hostedfields_save_card]').value = saveCardChecked ? 'true' : 'false';
    form.submit();
  });
});
```

`ALLOWED_BRANDS` is **your** decision, not the SDK's — a working integration restricts to
`['CB', 'VISA', 'MASTERCARD']`. Filter to the brands your merchant's contract actually supports.

### What the callback gives you

| Field | Status | Use |
|---|---|---|
| `execCode` | verified | `'0000'` = success; anything else = show an error and stop |
| `hfToken` | verified | the single-use token — the only field your payment actually needs |
| `selectedBrand` | verified | goes into `paymentMethod.details.selectedBrand` |
| `last4`, `expirationMonth`, `expirationYear`, `country` | **unverified** | see below |

> **On the last four:** these names are not confirmed against any SDK documentation or type
> definitions. They are also entirely client-controlled — anyone can edit them before the form
> posts. Use them only as a display-only fallback for saved-card metadata, validate the format of
> each before persisting (4-digit `last4`, month 1–12, a plausible year, a 2-letter country), and
> discard anything that doesn't match. Never let them influence the payment itself.

## 4. Receive it on your backend

Your controller now has three strings: the token, the brand, and the save-card intent. Treat all
three as untrusted input.

The token is **single-use and short-lived**: create the payment in the same request. Do not queue
it, store it, or retry a failed payment with the same token — tokenize again instead.

## 5. Build the DTO

```php
use PayplugUnifiedCore\Dto\BrowserDto;
use PayplugUnifiedCore\Dto\CommonFieldsDto;
use PayplugUnifiedCore\Dto\CustomerDto;
use PayplugUnifiedCore\Dto\HostedFieldDto;
use PayplugUnifiedCore\Utilities\Helpers\AmountHelper;

$common = new CommonFieldsDto(
    $accountId,                                 // from your configuration
    AmountHelper::toCents($order->getTotal()),  // integer minor units
    'EUR',
    (string) $order->getId(),                   // your order reference
    $submerchantExternalId                      // optional; null when the MID owns none
);
$common->notificationUrl = 'https://shop.example.com/payplug/webhook';
$common->successUrl      = 'https://shop.example.com/checkout/confirm';
$common->cancelUrl       = 'https://shop.example.com/checkout/payment';
$common->description     = 'Order ' . $order->getId();

$paymentMethod = array('details' => array('selectedBrand' => $selectedBrand));

if ($saveCard) {
    $paymentMethod['details']['fullName'] = $fullName;  // required — see below
    $paymentMethod['saveFutureUsage']     = true;
}

$dto = new HostedFieldDto(
    $common,
    $hfToken,
    $saveCard ? 'ONE_CLICK' : null,                              // $recurringMode
    new BrowserDto($ip, $referrer, $userAgent),                  // $browser
    new CustomerDto((string) $customer->getId(), $customerEmail) // $customer
);
$dto->paymentMethod = $paymentMethod;
```

> **Constructor order trap:** `$recurringMode` sits *between* `$hfToken` and `$browser`. Passing
> browser data positionally in the third slot misaligns everything after it, silently. On PHP 8,
> use named arguments.

`BrowserDto` needs no JavaScript — `ip`, `referrer` and `userAgent` all come from the server-side
request.

### Saving a card

Two things must be true together, or the request is rejected:

- `paymentMethod.saveFutureUsage = true`
- `paymentMethod.details.fullName` present and non-empty
- `recurringMode = 'ONE_CLICK'` (or `'SUBSCRIPTION'`)

`HostedFieldDtoValidator` enforces the `fullName` rule locally and throws
`InvalidHostedFieldException` before anything is sent — which is the point: the Unified API's own
rejection would have failed the **entire payment**, not merely skipped saving the card. If you have
no full name for the customer, omit `saveFutureUsage` and take the payment without creating an
alias.

The validator reads `saveFutureUsage` through `FILTER_VALIDATE_BOOLEAN`, so `"1"` or `1` from form
data counts as true and still requires the name.

## 6. Create the payment

```php
use PayplugUnifiedCore\Exceptions\ApiException;
use PayplugUnifiedCore\Exceptions\InvalidHostedFieldException;

try {
    $output = $service->createPayment($dto);   // PaymentOutput
} catch (InvalidHostedFieldException $e) {
    // nothing was sent — a field on your DTO is wrong. Log and show a generic checkout error.
} catch (ApiException $e) {
    // $e->getCode() is the HTTP status (0 if the response shape was unusable)
}
```

Validation runs **before** any network call, so catching `InvalidHostedFieldException` tells you
with certainty that no payment was attempted and the token is unused.

## 7. Branch on the result

`PaymentOutput` carries `status`, `body`, `redirectUrl`, `redirectHtml` and `aliasId`.

```php
if ($output->redirectHtml !== null) {
    // 3DS challenge required — inject this raw HTML into your page.
    // It is a form that auto-submits the shopper to their bank.
    return $this->renderRaw($output->redirectHtml);
}

if ($output->aliasId !== null) {
    $cardRepository->saveAlias($customer, $output->aliasId);  // for one-click later
}

// Both redirect fields null: processed synchronously. Still not "paid" — wait for the webhook.
```

| Output shape | Meaning | What you do |
|---|---|---|
| `redirectHtml` set | 3DS pending, recommended web mode | Inject the HTML; the shopper returns via `successUrl`/`cancelUrl` |
| `redirectUrl` set | 3DS pending, `raw` display mode | Only relevant if you requested raw mode; the response also carries `postParams` you must POST alongside it |
| both null | processed synchronously | Show a pending confirmation |
| `aliasId` set | an alias was created | Persist it against the customer — see [How to implement alias payments](How-to-implement-alias-payments) |

**Do not mark the order paid here.** A 2xx from `createPayment()` means the payment was *accepted*,
not that it succeeded. The authoritative outcome arrives at your webhook.

## 8. The webhook finishes it

Your `notificationUrl` receives the final outcome. See [How to handle webhooks](How-to-handle-webhooks) for the
full contract — including the `THREE_DS_PENDING` trap, where an early notification arrives *before*
the real one and must not be marked as treated.

---

## What your CMS must provide

- [ ] A checkout page that can render server-side values (`companyId`, locale, translated errors)
      into JS, and that keeps the field containers **visible** when `load()` runs
- [ ] A plugin setting for the SDK URL, per environment
- [ ] A controller that receives the posted token and creates the payment in the same request
- [ ] A publicly reachable `notificationUrl` — not `localhost`, not behind basic auth
- [ ] `successUrl` / `cancelUrl` routes that handle a shopper returning from a 3DS challenge
- [ ] Somewhere to persist `aliasId` against the customer, if you offer saved cards
- [ ] A full name for the customer, whenever you offer "save this card"

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Fields never appear | Mounted into a hidden container | Call `load()` only once visible |
| *All* fields fail to render | An unsupported CSS property in `style` | Reduce to the documented whitelist |
| `execCode` other than `'0000'` | Tokenization refused | Show an error; do not submit |
| `InvalidHostedFieldException` on `saveFutureUsage` | `details.fullName` missing | Supply a name, or drop the alias creation |
| `InvalidHostedFieldException` naming `amount`/`orderId`/`currency`/`accountId` | `CommonFieldsDto` incomplete | All four are required and checked locally |
| `ApiException` with code `0` | The HTTP client returned an unusable shape | Check your `IUnifiedApiHttpClient` implementation |
| Payment succeeds, order stays pending | No webhook, or `notificationUrl` unreachable | See [How to handle webhooks](How-to-handle-webhooks) |
| Second attempt after a failure is rejected | The `hfToken` was reused | Tokenize again |
