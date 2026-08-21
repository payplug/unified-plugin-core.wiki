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
├── DataValues/         durable, direction-agnostic value types (PaymentOutcome, OperationData)
├── Dto/                caller-built input to a payment-creation call
├── Exceptions/         exception types
├── Output/             value objects produced internally by a UPC method
├── Services/           clients against Payplug APIs (e.g. the Unified API)
├── Validators/         validate a Dto before it's used by a Services/ class
└── Utilities/
    └── Helpers/        stateless helper functions
```

Tests live under `tests/` (namespace `PayplugUnifiedCore\Tests\`), mirroring this same layout.

`Models/` no longer exists as a category — it was split into `DataValues/` and `Output/` once
distinguishing "durable value with its own lifecycle" from "caller-built input" from
"internally-produced output" stopped being a distinction worth blurring. `Dto/` and `Validators/`
were similarly split out of `Models/`/`Utilities/Helpers/` once more than one DTO/validator was
expected.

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
- `ITokenCache` — caches the OAuth2 JWT this library uses against the Unified API.
- `IOAuthHttpClient` — narrow HTTP contract for OAuth2 token exchange only (not a general-purpose
  Unified API HTTP client, which is separate).
- `IUnifiedApiHttpClient` — narrow HTTP contract for the Unified API: `get()` for reading
  resources (payment/operation retrieval) and `postJson()` for creating them (hosted-fields
  payment creation). Kept distinct from `IOAuthHttpClient` since token exchange (POST +
  form-encoded) and Unified API calls (GET/POST + bearer token + JSON) are different enough shapes
  that sharing one contract would blur both.

## Exceptions

`PayplugUnifiedCore\Exceptions\PayplugException` is the base type for every exception this
library throws — catch it instead of a generic `\Exception` to handle any error raised by this
package. Eleven domain-specific subtypes let callers catch more precisely:

- `RefundAmountException`
- `PaymentNotFoundException`
- `InvalidPhoneNumberException`
- `CardOperationException`
- `ApiException`
- `InvalidOperationDataException`
- `InvalidTokenException`
- `InvalidNotificationException` — thrown by `WebhookNotificationHelper` (see [Webhooks](#webhooks))
- `InvalidHostedFieldException` — thrown by `HostedFieldDtoValidator` (see [Validators](#validators))
- `InvalidCommonFieldsException` — thrown by `CommonFieldsDtoValidator` (see [Validators](#validators))
- `OperationNotFoundException` — thrown by `UnifiedApiOperationService` (see [Services](#services);
  that service is currently unverified in practice, see the caveat there)

Each behaves like a standard PHP exception: `new SomeException($message, $code, $previous)`.

## DataValues

`PayplugUnifiedCore\DataValues\` holds durable, direction-agnostic value types — not the input to
one specific call or the output of another, but data with a life of its own.

`PayplugUnifiedCore\DataValues\PaymentOutcome` expresses this library's payment result intent to
the CMS, decoupled from any CMS's native order-status vocabulary — a set of class constants (a PHP
7.1 stand-in for a PHP 8.1 `enum`):

```php
use PayplugUnifiedCore\DataValues\PaymentOutcome;

PaymentOutcome::PAID;             // 'paid'
PaymentOutcome::AUTHORIZED;       // 'authorized'
PaymentOutcome::CAPTURE_REQUIRED; // 'capture_required'
PaymentOutcome::THREE_DS_PENDING; // 'three_ds_pending'
PaymentOutcome::REFUNDED;         // 'refunded'
PaymentOutcome::FAILED;           // 'failed'

PaymentOutcome::isValid('paid');  // true
PaymentOutcome::isValid('bogus'); // false
```

`PayplugUnifiedCore\DataValues\OperationData` is the persistence value object built from a Payplug
API response or webhook payload — its constructor is this library's validation boundary for that
data, throwing `InvalidOperationDataException` on an empty `operationId`/`execCode`/`orderId`, a
negative `amount`, or an `outcome` that isn't a `PaymentOutcome` constant:

```php
use PayplugUnifiedCore\DataValues\OperationData;
use PayplugUnifiedCore\DataValues\PaymentOutcome;

$operation = new OperationData('op_123', '4001', PaymentOutcome::PAID, 4999, 'order_456');

$operation->operationId; // 'op_123'
$operation->execCode;    // '4001'
$operation->outcome;     // 'paid'
$operation->amount;      // 4999 (cents)
$operation->orderId;     // 'order_456'
```

It's produced both by `WebhookNotificationHelper::parse()` (see [Webhooks](#webhooks)) and by
whatever `IPaymentRepository` implementation a CMS plugin persists/re-fetches it with — durable
state with a life beyond any single call is what keeps it in `DataValues/` rather than `Output/`.

## Output

`PayplugUnifiedCore\Output\` holds value objects produced entirely internally by a UPC method —
the opposite direction from `Dto/` below, which the caller builds.

`PayplugUnifiedCore\Output\TokenOutput` is the validating value object for an OAuth2 token
response, constructed only from data that has already crossed the library's external boundary (an
OAuth2 token-endpoint response) — its constructor throws `InvalidTokenException` on an empty
`accessToken`/`tokenType` or a non-positive `expiresIn`:

```php
use PayplugUnifiedCore\Output\TokenOutput;

$token = new TokenOutput('jwt-access-token', 3600, 'Bearer');

$token->accessToken; // 'jwt-access-token'
$token->expiresIn;   // 3600
$token->tokenType;   // 'Bearer'
```

`PayplugUnifiedCore\Output\AuthorizationRequestOutput` is the output of
`OAuth2Client::buildAuthorizationUrl()` — the redirect URL plus the `state`/`codeVerifier` the
caller must persist (session) to complete the flow on callback. Unlike `TokenOutput`, its
constructor holds no validation, since it never crosses an external boundary itself:

```php
use PayplugUnifiedCore\Output\AuthorizationRequestOutput;

$request = new AuthorizationRequestOutput($url, $state, $codeVerifier);

$request->url;          // redirect the merchant's browser here
$request->state;        // persist in session, compare on callback
$request->codeVerifier; // persist in session, needed for the token exchange
```

`PayplugUnifiedCore\Output\HostedPaymentOutput` is the output of
`UnifiedApiHostedPaymentService::createHostedPayment()` (see [Services](#services)) — same
unvalidated-constructor reasoning as `AuthorizationRequestOutput`, since it's produced entirely
internally from a Unified API response already checked for a 2xx status:

```php
use PayplugUnifiedCore\Output\HostedPaymentOutput;

$output = $hostedPaymentService->createHostedPayment($hostedFieldDto);

$output->status;       // int HTTP status
$output->body;         // raw JSON string from the Unified API
$output->redirectUrl;  // string|null — set only in "raw" 3DS-pending mode
$output->redirectHtml; // string|null — decoded HTML to inject when 3DS is pending (the common case)
```

Both `redirectUrl` and `redirectHtml` are `null` when the payment was processed synchronously
(no 3DS challenge). `redirectHtml` is the "recommended for web" shape — a Base64-encoded
`redirect.html` block, already decoded here into the raw HTML the CMS plugin must inject into its
own page (it contains a form that auto-submits the end user to the bank's challenge page).
`redirectUrl` only appears when the request set `card.threeDSecure.displayMode=raw`. Neither field
maps to a `PaymentOutcome` — that happens later, via `WebhookNotificationHelper` (see
[Webhooks](#webhooks)), once the asynchronous confirmation arrives.

## Dto

`PayplugUnifiedCore\Dto\` holds objects assembled by the CMS plugin itself as input to a
payment-creation call. Like `Output/`, construction holds no validation of its own — that's a
separate step, see [Validators](#validators).

`BrowserDto` and `CustomerDto` hold end-user context reusable by any future payment-method DTO,
not just hosted-fields. All fields are required constructor parameters — the Unified API schema
requires them all-or-nothing whenever the parent object is sent at all, so a partial object simply
can't be constructed:

```php
use PayplugUnifiedCore\Dto\BrowserDto;
use PayplugUnifiedCore\Dto\CustomerDto;

$browser = new BrowserDto($ip, $referrer, $userAgent);
$customer = new CustomerDto($customerId, $email);
```

Sending `browser` is optional but strongly recommended whenever real end-user request data is
available: it's what lets the card network/issuer attempt a frictionless (challenge-free) 3DS flow
instead of always forcing one.

`CommonFieldsDto` holds the payment-creation fields common to every payment method:

```php
use PayplugUnifiedCore\Dto\CommonFieldsDto;

$common = new CommonFieldsDto($accountId, $amountInCents, $currency, $orderId, $submerchantExternalId);

$common->description = 'Order #456';
$common->capture = true;              // false for an authorization-only hold
$common->descriptor = 'MYSHOP';       // shown on the customer's bank statement
$common->notificationUrl = 'https://merchant.example.com/webhook';
$common->extraData = 'order_456';     // echoed back verbatim in the webhook
$common->successUrl = 'https://merchant.example.com/checkout/success'; // 3DS/SCA return URL
$common->cancelUrl = 'https://merchant.example.com/checkout/cancel';   // 3DS/SCA cancel URL
```

`HostedFieldDto` composes `CommonFieldsDto`/`BrowserDto`/`CustomerDto` plus the hosted-fields-
specific pieces (`hfToken`, `paymentMethod`), and builds the exact Unified API request body via
`createPayloadBody()`:

```php
use PayplugUnifiedCore\Dto\HostedFieldDto;

$dto = new HostedFieldDto($common, $hfToken, $browser, $customer, [
    'details' => ['fullName' => 'Jane Doe', 'selectedBrand' => 'visa'],
]);

$body = $dto->createPayloadBody(); // array — what UnifiedApiHostedPaymentService POSTs
```

## Validators

`PayplugUnifiedCore\Validators\` validates a `Dto/` object before a `Services/` class uses it —
validation is a deliberate separate step from construction, not folded into the DTO's constructor.

`CommonFieldsDtoValidator::validate(CommonFieldsDto $dto): void` checks `accountId`/`orderId`/
`currency` non-empty and `amount` not negative, throwing `InvalidCommonFieldsException` on the
first problem found. Reusable by any future payment-method DTO that composes a `CommonFieldsDto`.

`HostedFieldDtoValidator::validate(HostedFieldDto $dto): void` delegates to
`CommonFieldsDtoValidator` (wrapping any `InvalidCommonFieldsException` into
`InvalidHostedFieldException`, so callers only ever catch one exception type), then checks
`hfToken` is non-empty:

```php
use PayplugUnifiedCore\Exceptions\InvalidHostedFieldException;
use PayplugUnifiedCore\Validators\HostedFieldDtoValidator;

try {
    HostedFieldDtoValidator::validate($dto);
} catch (InvalidHostedFieldException $e) {
    // reject the request, log $e->getMessage()
}
```

In practice you don't need to call this yourself —
`UnifiedApiHostedPaymentService::createHostedPayment()` runs it as its first line.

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

`PayplugUnifiedCore\Utilities\Helpers\Assert` holds the shared "field must not be empty" / "must
not be negative" / "must be positive" checks used internally by `CommonFieldsDtoValidator`,
`OperationData`, and `TokenOutput` — each caller supplies its own exception class so the thrown
type still matches its existing contract:

```php
use PayplugUnifiedCore\Utilities\Helpers\Assert;

Assert::notEmpty($value, 'fieldName', SomeException::class);    // throws if $value === ''
Assert::notNegative($value, 'fieldName', SomeException::class); // throws if $value < 0
Assert::positive($value, 'fieldName', SomeException::class);    // throws if $value <= 0
```

## Auth

`PayplugUnifiedCore\Auth\OAuth2Client` implements the OAuth2/PKCE and client-credentials flows
against the identity provider. It has no caching of its own and never calls `header()` — the
caller performs the actual redirect:

```php
use PayplugUnifiedCore\Auth\OAuth2Client;

$client = new OAuth2Client($httpClient, 'https://api.payplug.com', 'https://merchant.example.com/callback', 'payments', 'https://www.payplug.com');

// Interactive merchant connection:
$authorizationRequest = $client->buildAuthorizationUrl($clientId); // AuthorizationRequestOutput
// redirect to $authorizationRequest->url; persist ->state and ->codeVerifier in session

// On the callback, after checking the returned state matches:
$token = $client->exchangeAuthorizationCode($clientId, $code, $codeVerifier); // TokenOutput

// Background API calls:
$token = $client->getClientCredentialsToken($clientId, $clientSecret); // TokenOutput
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

`PayplugUnifiedCore\Services\AbstractUnifiedApiService` holds the mechanics shared by every
concrete service below: resolving a client-credentials JWT via `TokenManager`, retrying a request
exactly once on a 401 with a freshly minted token, and normalizing `IUnifiedApiHttpClient`'s
response shape. Every service takes the same five constructor arguments
(`IUnifiedApiHttpClient $httpClient, TokenManager $tokenManager, string $baseUrl, string $clientId, string $clientSecret`)
and shares its error-handling conventions — you don't use this class directly, but its behavior
applies to all three services below.

`PayplugUnifiedCore\Services\UnifiedApiPaymentService` fetches a payment or a payment operation
from the Unified API. It returns the raw HTTP response — a parsed payment data model is separate,
future scope:

```php
use PayplugUnifiedCore\Services\UnifiedApiPaymentService;

$service = new UnifiedApiPaymentService($httpClient, $tokenManager, 'https://api.payplug.com', $clientId, $clientSecret);

$response = $service->getPayment('5298ff38-883a-465f-b759-aec78cee203e');

$response['status']; // 200
$response['body'];   // raw JSON string from the Unified API

$response = $service->getOperation($operationId); // the public operation endpoint
```

`getOperation()` hits the *public* operation endpoint (`/processing-operations/operations/public/{id}`).
Its response is a flat, webhook-shaped payload (`id`/`execCode`/`orderId`/`amount`) — the same
shape `WebhookNotificationHelper::parse()` turns into an `OperationData` (see
[Webhooks](#webhooks)) — which makes it useful as a polling fallback for a delayed or lost webhook,
e.g. to resolve a stuck `PaymentOutcome::THREE_DS_PENDING`.

`PayplugUnifiedCore\Services\UnifiedApiHostedPaymentService` creates/confirms a payment from a
hosted-fields token:

```php
use PayplugUnifiedCore\Services\UnifiedApiHostedPaymentService;

$service = new UnifiedApiHostedPaymentService($httpClient, $tokenManager, 'https://api.payplug.com', $clientId, $clientSecret);

$output = $service->createHostedPayment($hostedFieldDto); // HostedPaymentOutput, see Output above
```

`createHostedPayment(HostedFieldDto $dto): HostedPaymentOutput` runs `HostedFieldDtoValidator`
first (throwing `InvalidHostedFieldException` before any network call), then POSTs the DTO's own
`createPayloadBody()` — every field the request needs already lives on the DTO, so this service
has nothing left to construct itself.

`PayplugUnifiedCore\Services\UnifiedApiOperationService` fetches a single operation from the
*internal* operation endpoint (`/processing-operations/operations/{id}`), throwing
`OperationNotFoundException` on a 404:

```php
use PayplugUnifiedCore\Services\UnifiedApiOperationService;

$service = new UnifiedApiOperationService($httpClient, $tokenManager, 'https://api.payplug.com', $clientId, $clientSecret);

$response = $service->getOperation($operationId);
```

> **Caveat:** this private-endpoint path has been observed returning HTTP 403 for a merchant's own
> client credentials in staging — i.e. it does not currently work for the only credential type this
> library uses. `UnifiedApiPaymentService::getOperation()` above, against the *public* endpoint, is
> the path actually confirmed working end-to-end. Treat `UnifiedApiOperationService` as
> unverified/likely non-functional until a follow-up resolves this.

Error handling shared across all three services:

- **404** on `getPayment()` throws `PaymentNotFoundException`; on `UnifiedApiOperationService::getOperation()`
  throws `OperationNotFoundException`. Both are *siblings* of `ApiException`, not subclasses, so
  catching `ApiException` alone will not catch them. `UnifiedApiPaymentService::getOperation()`'s
  404 is *not* special-cased — it throws the generic `ApiException`, since a caller polling it as a
  webhook fallback treats every failure the same way.
- **401** is retried once with a freshly minted JWT (the cached one is discarded first); only a
  second 401 throws.
- Any other non-2xx status, or a malformed `IUnifiedApiHttpClient` response, throws `ApiException`.

Every exception type here carries the HTTP status as its exception code, so you can branch without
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

## Webhooks

`PayplugUnifiedCore\Utilities\Helpers\WebhookNotificationHelper` parses and validates an
asynchronous "Payment Operation" notification (webhook/3DS confirmation), independently of the CMS
that receives the HTTP request:

```php
use PayplugUnifiedCore\DataValues\PaymentOutcome;
use PayplugUnifiedCore\Utilities\Helpers\WebhookNotificationHelper;

$expectedHeader = $configurationRepository->get('payplug_webhook_authorization_header');
$operationData = WebhookNotificationHelper::parse($headers, $rawBody, $expectedHeader);

if ($operationData->outcome !== PaymentOutcome::THREE_DS_PENDING) {
    $paymentRepository->save($operationData);
    $orderStateMutator->apply($operationData->orderId, $operationData->outcome);
}
```

`verifySignature()` does a constant-time comparison of the notification's `Authorization` header
against `$expectedAuthorizationHeader`, throwing `InvalidNotificationException` when it's absent
or doesn't match — the platform has no HMAC/signature-over-body scheme, only a shared secret
configured at webhook-creation time. When `$expectedAuthorizationHeader` is empty, verification is
skipped and the notification is accepted unverified rather than rejected — a deliberate, **known
temporary** trade-off, since no merchant/account currently has a way to configure a webhook secret
at all. Revisit once that product decision lands; don't treat it as settled behavior.

`parse()` **can** return an `OperationData` with `outcome === PaymentOutcome::THREE_DS_PENDING`:
PayPlug's notifier has been observed firing a notification carrying `execCode "0001"` (3DS
authentication required) *before* the real, final notification for the same operation. Treat a
`THREE_DS_PENDING` result as "no new information yet" — **do not** call
`IPaymentRepository::markTreated()` for it, or the later, final notification will be permanently
blocked from ever applying. A CMS controller resolves a previously-pending `OperationData` to its
final state simply by calling `parse()` again on a later webhook.

`PayplugUnifiedCore\Utilities\Helpers\ExecCodeMapper::toPaymentOutcome(string $execCode): string`
is what `WebhookNotificationHelper::parse()` (and the synchronous hosted-payment creation flow) use
to translate a Payplug `execCode` into the `PaymentOutcome` vocabulary above — `"0000"` → `PAID`,
`"0001"` → `THREE_DS_PENDING`, everything else → `FAILED`:

```php
use PayplugUnifiedCore\Utilities\Helpers\ExecCodeMapper;

ExecCodeMapper::toPaymentOutcome('0000'); // PaymentOutcome::PAID
ExecCodeMapper::toPaymentOutcome('0001'); // PaymentOutcome::THREE_DS_PENDING
ExecCodeMapper::toPaymentOutcome('5NN3'); // PaymentOutcome::FAILED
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
