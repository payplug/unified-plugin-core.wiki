# How to wire the library

UPC ships **no concrete implementations**. It is a set of contracts, DTOs and services that expects
your plugin to supply everything CMS-shaped: storage, logging, HTTP, locking, order transitions.
This page is the one-time setup every other guide assumes.

Three things to build, in order:

1. [The 8 contracts](#1-implement-the-contracts) — your plugin's side of the boundary
2. [Merchant connection](#2-connect-the-merchant) — OAuth2, so calls authenticate
3. [Service construction](#3-construct-the-services) — the object you actually call

---

## 1. Implement the contracts

All 8 live in `src/Contracts/`. Each ships a docblock sketching a Sylius and a WooCommerce
implementation — read those first; they are the fastest orientation in the codebase.

| Contract | Methods | Backed by |
|---|---|---|
| `ILogger` | `debug`, `info`, `error` — each `(string $message, array $context = [])` | Your CMS logger, or a PSR-3 adapter |
| `IConfigurationRepository` | `get`, `set`, `getClientId`, `getClientSecret`, `getPublicKeyId`, `getPublicKeyValue` | Settings storage (options table, config entity) |
| `IPaymentRepository` | `getByOrderId`, `getByOperationId`, `save`, `markTreated`, `isTreated` | A table keyed by operation id |
| `IOrderStateMutator` | `apply(string $orderId, string $outcome)` | Your order state machine |
| `ILock` | `acquire(string $key, int $ttlSeconds): bool`, `release(string $key)` | Redis, DB row lock, `flock` |
| `ITokenCache` | `get`, `set(string $key, string $value, int $ttlSeconds)`, `delete` | Any TTL cache |
| `IOAuthHttpClient` | `post(string $url, array $formParams, array $headers = [])` | Guzzle, `wp_remote_post`, cURL |
| `IUnifiedApiHttpClient` | `get(string $url, array $headers = [])`, `postJson(string $url, array $body, array $headers = [])` | Same |

### The two HTTP clients

They are deliberately separate: token exchange is `POST` + form-encoded, Unified API calls are
`GET`/`POST` + bearer + JSON. Both return **the same shape**, and getting it wrong is the single
most common wiring bug:

```php
return array('status' => 200, 'body' => '{"id":"..."}');
```

`status` is an `int`, `body` is the **raw response string** — not a decoded array. UPC parses the
body itself. A malformed shape here surfaces later as an `ApiException` with code `0`, which is
your signal to come back and look at this class.

Never throw on a non-2xx status — return it. UPC's services branch on `status`, and a client that
throws on 4xx turns a handled `PaymentNotFoundException` into an unhandled one from your own code.

### `IPaymentRepository` and idempotency

`markTreated()` / `isTreated()` exist because webhooks are retried. Key them on **operation id**,
not order id — one order can have several operations. See
[Webhooks](How-to-handle-webhooks#idempotency) for the trap that makes `markTreated()` dangerous
if called at the wrong moment.

### `IOrderStateMutator`

`apply()` takes an **order id string and a `PaymentOutcome` constant**, not a CMS order object —
Sylius and WooCommerce orders share no common type. Map the outcome to your own vocabulary inside
your implementation:

```php
use PayplugUnifiedCore\DataValues\PaymentOutcome;

public function apply(string $orderId, string $outcome): void
{
    switch ($outcome) {
        case PaymentOutcome::PAID:       /* transition to paid */       break;
        case PaymentOutcome::AUTHORIZED: /* transition to authorized */ break;
        case PaymentOutcome::REFUNDED:   /* … */                        break;
        case PaymentOutcome::FAILED:     /* … */                        break;
        // THREE_DS_PENDING and CAPTURE_REQUIRED: usually no transition
    }
}
```

The six constants are `PAID`, `AUTHORIZED`, `CAPTURE_REQUIRED`, `THREE_DS_PENDING`, `REFUNDED`,
`FAILED`.

## 2. Connect the merchant

`OAuth2Client` implements both flows. It **never redirects** — it hands you a URL and expects your
controller to do the redirecting.

```php
use PayplugUnifiedCore\Auth\OAuth2Client;

$client = new OAuth2Client(
    $oauthHttpClient,
    'https://api.payplug.com',                    // base URL
    'https://shop.example.com/payplug/callback',  // your redirect URI
    'payments',                                   // scope
    'https://www.payplug.com'                     // audience
);
```

### Interactive connection (merchant clicks "connect")

```php
$request = $client->buildAuthorizationUrl($clientId);   // AuthorizationRequestOutput

// Persist BOTH in the session before redirecting:
$session->set('payplug_oauth_state', $request->state);
$session->set('payplug_oauth_verifier', $request->codeVerifier);

// then redirect the merchant to $request->url
```

On the callback, **compare the returned `state` against the stored one before doing anything
else** — that check is yours to make; UPC cannot make it for you:

```php
if (!hash_equals($session->get('payplug_oauth_state'), $returnedState)) {
    // reject: possible CSRF
}

$token = $client->exchangeAuthorizationCode($clientId, $code, $session->get('payplug_oauth_verifier'));
// TokenOutput: ->accessToken, ->expiresIn, ->tokenType, ->idToken
```

Store the resulting client credentials through `IConfigurationRepository`. Clear the session state
and verifier once used.

### Background calls

Everything after onboarding uses client credentials, wrapped in caching:

```php
use PayplugUnifiedCore\Auth\TokenManager;

$tokenManager = new TokenManager($tokenCache, $client);
```

You rarely call `getValidToken()` yourself — the services do it. `refreshToken()` is the escape
hatch for a token the API rejected before its cache TTL expired (rotated secret, revoked grant,
clock skew); the services already retry a 401 once on their own.

## 3. Construct the services

Every service takes the same five arguments:

```php
use PayplugUnifiedCore\Services\UnifiedApiPaymentService;

$service = new UnifiedApiPaymentService(
    $unifiedApiHttpClient,
    $tokenManager,
    'https://api.payplug.com',
    $configuration->getClientId(),
    $configuration->getClientSecret()
);
```

`UnifiedApiPaymentService` covers every payment concern — read, create, refund. That is the only
service most integrations need.

> **`accountId` is not a constructor argument.** It goes on `CommonFieldsDto`, per payment request.
> It is unrelated to the OAuth `clientId`/`clientSecret` pair: those are connection configuration,
> `accountId` is data about a specific payment.

> **`UnifiedApiOperationService` is currently unverified.** It targets a private endpoint that has
> been observed returning 403 for a merchant's own client credentials. Use
> `UnifiedApiPaymentService::getOperation()` — the public endpoint — instead. See
> [Services](Home#services).

## Multi-store and multi-currency

Two things bite integrations that serve more than one shop:

- **Credentials are per payment method / per store.** Resolve them at call time rather than
  constructing one service at boot, or a multi-store merchant will pay through the wrong account.
- **`submerchantExternalId` belongs to the MID configuration for a *currency*.** Passing it for a
  currency whose configuration owns none fails, and omitting it where one exists also fails. See
  [Refund](How-to-implement-refunds#submerchantexternalid) for the confirmed behaviour.

## Checklist

- [ ] All 8 contracts implemented and registered in your DI container
- [ ] Both HTTP clients return `array('status' => int, 'body' => string)` and never throw on non-2xx
- [ ] `IPaymentRepository` keyed on operation id
- [ ] `IOrderStateMutator` maps all six `PaymentOutcome` constants
- [ ] OAuth callback verifies `state` with `hash_equals()` before exchanging the code
- [ ] Credentials stored via `IConfigurationRepository`, never in code
- [ ] `ITokenCache` actually honours its TTL
