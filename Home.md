# unified-plugin-core

Core foundations shared library for Payplug e-commerce plugins (e.g. PrestaShop).

This is a PHP library that provides shared building blocks — contracts, exceptions, models, and
helper utilities — used across Payplug's e-commerce plugins. It is distributed via Composer for
plugin development, but the shipped code is bundled directly into plugin ZIPs (no live `vendor/`
install on the merchant's server).

## Requirements

- Docker — the only local requirement; PHP and Composer run inside a dev container, no local PHP
  install needed.
- The library targets **PHP 7.1+ at runtime**. `composer.json`'s `require.php` (`>=7.4`) reflects
  the build-tooling floor for consuming plugins, not the runtime the shipped code executes on.

## Getting started

```
make install
```

Builds the dev Docker image (PHP 7.4-cli + Composer) and runs `composer install` inside it.

| Command | Description |
|---|---|
| `make install` | Install dependencies + git hooks |
| `make test` | Run the unit PHPUnit suite |
| `make test-integration` | Run the integration PHPUnit suite; requires VPN access plus `UPC_IT_*` credentials in a local `.env` (copy `.env.example`) — tests skip themselves when unset |
| `make coverage` | Run tests with a Clover coverage report at `build/logs/clover.xml` (feeds SonarCloud) |
| `make stan` | PHPStan static analysis (level 8) |
| `make cs-lint` | Code style check (dry-run) |
| `make cs-fix` | Code style auto-fix |
| `make quality` | `cs-lint` + `stan` + `test` |
| `make shell` | Interactive shell in the dev container |
| `make verify-71` | Proves the PHP 7.1 runtime floor actually holds — see [Compatibility](Architecture#compatibility--php-71-verification) |

## Project structure

PSR-4 autoloaded under the `PayplugUnifiedCore\` namespace, rooted at `src/`:

```
src/
├── Auth/               OAuth2/PKCE + client-credentials authentication
├── Contracts/          interfaces defining the boundary with each consuming CMS plugin
├── Exceptions/         exception types
├── Models/             data/domain models
├── Services/           clients against Payplug APIs (e.g. the Unified API)
└── Utilities/
    └── Helpers/        stateless helper functions
```

Tests live under `tests/` (namespace `PayplugUnifiedCore\Tests\`).

## Contracts

`src/Contracts/` holds the 8 interfaces that define the boundary between this library and each
consuming CMS plugin (first real consumer: UHF/Sylius) — designed around what a CMS needs to
provide, not the not-yet-built Unified API's shape. Each ships with a docblock sketching a Sylius
and a WooCommerce implementation; this library itself contains no concrete implementations.

- `ILogger` — structured logging sink (`debug`/`info`/`error`), decoupled from any CMS's native
  logger.
- `IConfigurationRepository` — OAuth2 client credentials and Hosted Fields public key material,
  sourced from each CMS's own settings storage.
- `IPaymentRepository` — persists `OperationData` and tracks webhook processing state for
  idempotency.
- `IOrderStateMutator` — applies a `PaymentOutcome` to the CMS-native order, identified by order
  ID (not a CMS-native object, since Sylius and WooCommerce orders share no common type).
- `ILock` — per-operation mutex preventing a retried webhook from being processed concurrently
  with itself.
- `ITokenCache` — caches the OAuth2 JWT this library will use against the future Unified API.
- `IOAuthHttpClient` — narrow HTTP contract for OAuth2 token exchange only (not a general-purpose
  Unified API HTTP client, which is separate future scope).
- `IUnifiedApiHttpClient` — narrow, GET-only HTTP contract for reading Unified API resources
  (currently just payment retrieval).

## Exceptions

`PayplugUnifiedCore\Exceptions\PayplugException` is the base type for every exception this
library throws — catch it instead of a generic `\Exception` to handle any error raised by this
package. Seven domain-specific subtypes let callers catch more precisely:

- `RefundAmountException`
- `PaymentNotFoundException`
- `InvalidPhoneNumberException`
- `CardOperationException`
- `ApiException`
- `InvalidOperationDataException`
- `InvalidTokenException`

Each behaves like a standard PHP exception: `new SomeException($message, $code, $previous)`.

## Models

`PayplugUnifiedCore\Models\PaymentOutcome` expresses this library's payment result intent to the
CMS, decoupled from any CMS's native order-status vocabulary — a set of class constants (a PHP 7.1
stand-in for a PHP 8.1 `enum`):

```php
use PayplugUnifiedCore\Models\PaymentOutcome;

PaymentOutcome::PAID;             // 'paid'
PaymentOutcome::AUTHORIZED;       // 'authorized'
PaymentOutcome::CAPTURE_REQUIRED; // 'capture_required'
PaymentOutcome::THREE_DS_PENDING; // 'three_ds_pending'
PaymentOutcome::REFUNDED;         // 'refunded'
PaymentOutcome::FAILED;           // 'failed'

PaymentOutcome::isValid('paid');  // true
PaymentOutcome::isValid('bogus'); // false
```

`PayplugUnifiedCore\Models\OperationData` is the persistence value object built from a Payplug API
response or webhook payload — its constructor is this library's validation boundary for that data,
throwing `InvalidOperationDataException` on an empty `operationId`/`execCode`/`orderId`, a negative
`amount`, or an `outcome` that isn't a `PaymentOutcome` constant:

```php
use PayplugUnifiedCore\Models\OperationData;
use PayplugUnifiedCore\Models\PaymentOutcome;

$operation = new OperationData('op_123', '4001', PaymentOutcome::PAID, 4999, 'order_456');

$operation->operationId; // 'op_123'
$operation->execCode;    // '4001'
$operation->outcome;     // 'paid'
$operation->amount;      // 4999 (cents)
$operation->orderId;     // 'order_456'
```

`PayplugUnifiedCore\Models\Token` is the validating value object for an OAuth2 token response,
constructed only from data that has already crossed the library's external boundary (an OAuth2
token-endpoint response) — its constructor throws `InvalidTokenException` on an empty
`accessToken`/`tokenType` or a non-positive `expiresIn`:

```php
use PayplugUnifiedCore\Models\Token;

$token = new Token('jwt-access-token', 3600, 'Bearer');

$token->accessToken; // 'jwt-access-token'
$token->expiresIn;   // 3600
$token->tokenType;   // 'Bearer'
```

`PayplugUnifiedCore\Models\AuthorizationRequest` is the output of
`OAuth2Client::buildAuthorizationUrl()` — the redirect URL plus the `state`/`codeVerifier` the
caller must persist (session) to complete the flow on callback:

```php
use PayplugUnifiedCore\Models\AuthorizationRequest;

$request = new AuthorizationRequest($url, $state, $codeVerifier);

$request->url;          // redirect the merchant's browser here
$request->state;        // persist in session, compare on callback
$request->codeVerifier; // persist in session, needed for the token exchange
```

## Utilities

`PayplugUnifiedCore\Utilities\Helpers\AmountHelper` converts amounts between a major-unit float
(e.g. a plugin's cart or order total) and the integer number of cents the Payplug API expects:

```php
use PayplugUnifiedCore\Utilities\Helpers\AmountHelper;

AmountHelper::toCents(49.99);   // 4999
AmountHelper::fromCents(4999);  // 49.99
```

`toCents()` corrects the classic floating-point imprecision (`19.99 * 100` evaluates to
`1998.9999999999998` in raw PHP) by rounding before casting to `int`. For CMS platforms where the
merchant can configure their own rounding algorithm (e.g. PrestaShop's `PS_ROUND_MODE`), pass the
resolved mode explicitly — it only changes the result for amounts landing exactly on a half-cent
boundary:

```php
AmountHelper::toCents(19.995, PHP_ROUND_HALF_EVEN); // 2000
AmountHelper::toCents(19.995, PHP_ROUND_HALF_DOWN); // 1999
```

`PayplugUnifiedCore\Utilities\Helpers\PhoneHelper` normalizes a customer-entered phone number to
E.164 (the format the Payplug API expects) and determines whether it's a mobile line, backed by
`giggsey/libphonenumber-for-php`:

```php
use PayplugUnifiedCore\Utilities\Helpers\PhoneHelper;

PhoneHelper::toE164('06 12 34 56 78', 'FR');  // "+33612345678"
PhoneHelper::isMobile('06 12 34 56 78', 'FR'); // true
```

`$countryCode` is a 2-letter ISO 3166-1 alpha-2 region code (the UK's is `GB`, not `UK`). Invalid
or unparseable input throws `InvalidPhoneNumberException` from both methods.

`PayplugUnifiedCore\Utilities\Helpers\PkceHelper` generates the PKCE material for the
authorization-code flow:

```php
use PayplugUnifiedCore\Utilities\Helpers\PkceHelper;

$codeVerifier = PkceHelper::generateCodeVerifier();
$codeChallenge = PkceHelper::deriveCodeChallenge($codeVerifier); // S256 only
$state = PkceHelper::generateState();
```

## Auth

`PayplugUnifiedCore\Auth\OAuth2Client` implements the OAuth2/PKCE and client-credentials flows
against the identity provider. It has no caching of its own and never calls `header()` — the
caller performs the actual redirect:

```php
use PayplugUnifiedCore\Auth\OAuth2Client;

$client = new OAuth2Client($httpClient, 'https://api.payplug.com', 'https://merchant.example.com/callback', 'payments', 'https://www.payplug.com');

// Interactive merchant connection:
$authorizationRequest = $client->buildAuthorizationUrl($clientId);
// redirect to $authorizationRequest->url; persist ->state and ->codeVerifier in session

// On the callback, after checking the returned state matches:
$token = $client->exchangeAuthorizationCode($clientId, $code, $codeVerifier);

// Background API calls:
$token = $client->getClientCredentialsToken($clientId, $clientSecret);
```

`PayplugUnifiedCore\Auth\TokenManager` wraps the client-credentials flow with caching, for
background API calls that shouldn't hit the identity provider on every request:

```php
use PayplugUnifiedCore\Auth\TokenManager;

$tokenManager = new TokenManager($tokenCache, $client);

$accessToken = $tokenManager->getValidToken($clientId, $clientSecret); // string JWT, ready for an Authorization header
```

`refreshToken()` is the escape hatch for a caller holding a token the API just rejected — it drops
the cached entry and mints a replacement, so a token invalidated before its cache TTL expires
(rotated secret, revoked grant, clock skew) doesn't keep failing every call:

```php
$accessToken = $tokenManager->refreshToken($clientId, $clientSecret); // bypasses the cache
```

## Services

`PayplugUnifiedCore\Services\UnifiedApiPaymentService` fetches a payment from the Unified API,
authenticated via `TokenManager`'s client-credentials JWT. It returns the raw HTTP response — a
parsed payment data model is separate, future scope:

```php
use PayplugUnifiedCore\Services\UnifiedApiPaymentService;

$service = new UnifiedApiPaymentService($httpClient, $tokenManager, 'https://api.payplug.com', $clientId, $clientSecret);

$response = $service->getPayment('5298ff38-883a-465f-b759-aec78cee203e');

$response['status']; // 200
$response['body'];   // raw JSON string from the Unified API
```

Error handling:

- **404** throws `PaymentNotFoundException` — a *sibling* of `ApiException`, not a subclass, so
  catching `ApiException` alone will not catch a missing payment.
- **401** is retried once with a freshly minted JWT (the cached one is discarded first); only a
  second 401 throws.
- Any other non-2xx status, or a malformed `IUnifiedApiHttpClient` response, throws `ApiException`.

Both exception types carry the HTTP status as their exception code, so you can branch without
parsing the message. The code is `0` only when the response shape was unusable and no status was
received:

```php
try {
    $response = $service->getPayment($paymentId);
} catch (PaymentNotFoundException $e) {
    // $e->getCode() === 404
} catch (ApiException $e) {
    // $e->getCode() === 503, 500, … or 0 if the HTTP client returned an unusable shape
}
```

## Compatibility

Code under `src/` and `tests/` must not use PHP syntax newer than **7.1** (no typed properties,
arrow functions, constructor property promotion, `match`, `enum`, etc.), since the shipped code
must run on older PHP hosts. This is enforced two ways: a CI job lints every file directly with
`php -l` across PHP 7.1–8.2, and `make verify-71` goes further by booting a real `--no-dev`
vendor tree under an actual PHP 7.1 interpreter and smoke-testing `PhoneHelper`/`AmountHelper` end
to end — run it after touching any dependency version. See [Architecture](Architecture) for
details, including why `composer.json`'s own `platform-check` is disabled.

## License

MIT
