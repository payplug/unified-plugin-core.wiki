# Namespace & autoloading

PSR-4 autoloaded under the `PayplugUnifiedCore\` namespace:

- `PayplugUnifiedCore\` → `src/` (library code)
- `PayplugUnifiedCore\Tests\` → `tests/` (dev-only, test code)

# `src/` layout

`src/` is organized into nine top-level categories. New code should land in the matching
category rather than introducing new top-level directories, unless there's a real, growing need
for one — the way `Dto/`/`Validators/` were split out of `Models/`/`Utilities/Helpers/`, and
`Models/` itself was later replaced entirely by `DataValues/` and `Output/`:

| Directory | Purpose |
|---|---|
| `Auth/` | OAuth2/PKCE + client-credentials authentication against the identity provider |
| `Contracts/` | Interfaces shared across consuming plugins |
| `DataValues/` | Durable, direction-agnostic value types with a life of their own |
| `Dto/` | Caller-built input to a payment-creation call |
| `Exceptions/` | Library-specific exception types |
| `Output/` | Value objects produced entirely internally by a UPC method |
| `Services/` | Clients against Payplug APIs (e.g. the Unified API) |
| `Utilities/Helpers/` | Stateless helper functions |
| `Validators/` | Validate a `Dto/` object before a `Services/` class uses it |

`Models/` no longer exists as a category — every class that lived there moved to `DataValues/` or
`Output/` (see those bullets below for which, and why).

## `Contracts/` conventions

The 8 interfaces defining the boundary between this library and each consuming CMS plugin (first
real consumer: UHF/Sylius) — designed around what a CMS needs to provide, not around the
not-yet-built Unified API's shape, so they survive that later transition intact. Pure interfaces,
no logic — PHPStan level 8 verifies signatures statically, so there's nothing for PHPUnit to
exercise. Each carries a class-level docblock sketching one Sylius and one WooCommerce
implementation (illustrative only, not shipped code) instead of the single-call-site `<code>`
example used by `Utilities/Helpers/` — see [Home](Home) for the current list and what each one is
for. `IUnifiedApiHttpClient` (`get()`/`postJson()`) is kept as its own contract rather than
extending `IOAuthHttpClient`, since token exchange (POST+form-encoded) and Unified API calls
(GET/POST+bearer token+JSON) are different enough shapes that sharing one would blur both;
`postJson()` is named distinctly from `IOAuthHttpClient::post()` so a class implementing both
contracts never has to guess which body encoding a shared method name should apply.

## `Exceptions/` conventions

`PayplugException` is the base type (extends `\Exception` directly). Every other exception is a
plain marker class extending `PayplugException` directly, with no custom constructor or
properties — see [Home](Home) for the current list of subtypes and usage. One class per file, no
PHP 7.1-incompatible syntax, and a matching test in `tests/Exceptions/` verifying the `instanceof`
chain and the inherited message/code/previous constructor contract. Because PHPStan level 8
includes the `phpstan-phpunit` extension, an `assertInstanceOf()` check against a
statically-provable `extends` relationship needs an inline
`// @phpstan-ignore-next-line staticMethod.alreadyNarrowedType` comment directly above it (see any
file in `tests/Exceptions/` for the exact pattern) — the assertion is kept as a regression guard,
not removed.

## `DataValues/` conventions

Durable, direction-agnostic value types — not the input to one specific call or the output of
another, but data with a life of its own. `PaymentOutcome` is a non-instantiable constants
container (`final class` + private `@codeCoverageIgnore`d constructor, same pattern as
`Utilities/Helpers/` below) holding 6 string constants — a PHP 7.1 stand-in for a PHP 8.1 `enum`
— plus `isValid(string $value): bool`. `OperationData` is a validating value object: construct it
only from data that has already crossed the library's external boundary (a Payplug API response,
a webhook payload) — the constructor validates the result, it does not sanitize raw untrusted
input itself, throwing `InvalidOperationDataException` on invalid values. It stays in
`DataValues/` rather than `Output/` even though `WebhookNotificationHelper::parse()` produces it
from a parsed webhook payload (which reads as `Output/`-shaped): it's also exactly what
`IPaymentRepository::save()`/`getByOrderId()`/`getByOperationId()` persist and re-fetch — durable
state with a life beyond any single call is `DataValues/`'s defining trait. Public properties only
(each with a `/** @var */` docblock — PHP 7.1 predates typed properties), no methods beyond the
constructor (`PaymentOutcome::isValid()` aside). Matching tests in `tests/DataValues/`.

## `Output/` conventions

Value objects produced entirely internally by some UPC method rather than built by the caller —
the opposite direction from `Dto/` below. Whether the constructor itself validates varies by
class: `TokenOutput` is the validating value object for a freshly-minted OAuth2 token response
(constructed only from data that has already crossed UPC's external boundary), throwing
`InvalidTokenException` on an empty `accessToken`/`tokenType` or a non-positive `expiresIn`.
`AuthorizationRequestOutput` (the output of `OAuth2Client::buildAuthorizationUrl()`) and
`HostedPaymentOutput` (the output of `UnifiedApiHostedPaymentService::createHostedPayment()`) both
hold no validation at all, since each is produced entirely internally and never itself reflects an
external response. `HostedPaymentOutput`'s `redirectUrl`/`redirectHtml` are the two derived
3DS-pending fields (both null on a direct success) — per the Unified API's own 3DS doc, a pending
challenge is signalled by `execCode=0001` alongside a `redirect` object shaped either
`redirect.html` (Base64-encoded, "recommended for web", decoded here into `redirectHtml`) or
`redirect.url` (only when the request set `card.threeDSecure.displayMode=raw`, extracted into
`redirectUrl`; `redirect.postParams` isn't extracted, since nothing requests raw mode yet).
Neither field maps to a `PaymentOutcome` constant — that mapping, for the asynchronous
webhook/3DS-return confirmation that comes later, is `WebhookNotificationHelper`'s job. Matching
tests in `tests/Output/`.

## `Dto/` conventions

Objects assembled by the CMS plugin itself as input to a payment-creation call, with the same
unvalidated-constructor reasoning as `Output/` above (validation is a separate step — see
`Validators/` below). `BrowserDto` (`ip`, `referrer`, `userAgent`) and `CustomerDto` (`id`,
`email`) hold end-user context reusable by any future payment-method DTO, not just hosted-fields
— real Unified API payloads for raw-card and Apple Pay payments both carry the identical
`browser`/`customer` shape. Requiring all their fields as constructor parameters (rather than a
loose array) is what enforces the Unified API schema's "all sub-fields present together or none"
rule: a partial `BrowserDto`/`CustomerDto` can't be constructed, so `HostedFieldDtoValidator` no
longer needs to check for that shape at runtime. Both expose `toArray(): array` for
`HostedFieldDto::createPayloadBody()` to call. `CommonFieldsDto` holds the payment-creation fields
common to every payment method — `accountId`/`amount`/`currency`/`orderId`/
`submerchantExternalId` as required constructor parameters, `description`/`capture` (default
`true`)/`descriptor`/`notificationUrl`/`extraData`/`successUrl`/`cancelUrl` as public properties
set by direct assignment after construction. `HostedFieldDto` composes all three
(`CommonFieldsDto $common`, `?BrowserDto $browser = null`, `?CustomerDto $customer = null`) plus
its own two payment-method-specific fields (`hfToken`, `?array $paymentMethod = null`) — a
5-parameter constructor, replacing what had grown to 13 parameters directly on `HostedFieldDto`
and tripped SonarCloud's `php:S107` ("too many parameters") check. `paymentMethod` stays a plain
array rather than its own DTO, since for hosted-fields it's only ever `details`
(`fullName`/`selectedBrand`/`validityDate`) and a real `PaymentMethodDto` would need to know what
a raw-card flow needs too — not yet known. `createPayloadBody(): array` builds the exact Unified
API request body this DTO describes — every field the body needs lives across these four DTOs, so
`UnifiedApiHostedPaymentService` has nothing left to construct itself. Matching tests in
`tests/Dto/`.

## `Validators/` conventions

Split out from `Utilities/Helpers/` once more than one validator was expected. Same `final class`
+ private-constructor pattern as `Utilities/Helpers/`. `CommonFieldsDtoValidator::validate(
CommonFieldsDto $dto): void` checks `accountId`/`orderId`/`currency` non-empty and `amount` not
negative, throwing `InvalidCommonFieldsException` on the first problem found — reusable by any
future payment-method DTO that composes a `CommonFieldsDto`, not just `HostedFieldDto`.
`HostedFieldDtoValidator::validate(HostedFieldDto $dto): void` delegates to it (catching
`InvalidCommonFieldsException` and wrapping it into `InvalidHostedFieldException`, reusing the
original message verbatim so callers see the same specificity regardless of which check failed),
then checks `hfToken` is non-empty — the one thing still genuinely hosted-fields-specific. The old
`browser`/`customer` "missing a required sub-field" checks are gone entirely: now that
`HostedFieldDto::$browser`/`$customer` are typed `BrowserDto`/`CustomerDto` objects rather than
loose arrays, a partial one can't be constructed in the first place. Matching tests in
`tests/Validators/`.

## `Utilities/Helpers/` conventions

Small static utility classes — no CMS calls, no network calls (most are also dependency-free, but
that's not a hard rule; `PhoneHelper` has a real Composer dependency). Pattern: `final class` with
a private, `@codeCoverageIgnore`d constructor (blocks instantiation without inflating the coverage
denominator) and public static methods only, each with a docblock `<code>` example; a matching
test in `tests/Utilities/Helpers/`. Six classes live here: `AmountHelper` (float↔centimes
conversion), `PhoneHelper` (E.164 normalization, backed by `giggsey/libphonenumber-for-php`),
`PkceHelper` (PKCE material for the authorization-code flow), `Assert` (shared
empty/negative/positive field checks, reused by `CommonFieldsDtoValidator`/`OperationData`/
`TokenOutput` — `$exceptionClass` is supplied by the caller as a `class-string<PayplugException>`
rather than `Assert` throwing one exception type of its own, since each existing call site needs
its own already-established exception type), `ExecCodeMapper` (maps a Payplug `execCode` to
`PaymentOutcome`: `"0000"` → `PAID`, `"0001"` → `THREE_DS_PENDING`, everything else → `FAILED`;
shared between the synchronous payment-creation flow and the asynchronous webhook confirmation
flow so this mapping decision lives in exactly one place — see [Home](Home) for the production
incident that added the `"0001"` case), and `WebhookNotificationHelper` (parses and validates an
asynchronous "Payment Operation" notification independently of the receiving CMS — see
[Home](Home) for `verifySignature()`/`parse()` behavior, including the deliberate fail-open
signature-verification trade-off and why `parse()` can return a non-terminal
`THREE_DS_PENDING` result that must not consume webhook idempotency tracking).

## `Auth/` conventions

The two classes with real OAuth2 logic. `OAuth2Client` is pure token mechanics against the
identity provider (authorization-code+PKCE and client-credentials grants), with no caching of its
own — `buildAuthorizationUrl()` never calls `header()` itself, the caller performs the actual
redirect; it returns `Output\AuthorizationRequestOutput`, and `exchangeAuthorizationCode()`/
`getClientCredentialsToken()` both return `Output\TokenOutput`. `$baseUrl` is a plain constructor
argument, not a hardcoded constant swapped via a CI `sed` command for the `-qa` environment
(unlike the legacy SDK's pattern), so switching environments is a constructor concern rather than
a build-time one. `TokenManager` wraps `OAuth2Client`'s client-credentials flow with `ITokenCache`
for background API calls, caching the access token with a TTL shortened by a fixed 60-second
renewal margin so a request never receives a token about to expire mid-flight; `refreshToken()` is
the escape hatch for a token the API rejected before that margin caught it (rotated secret,
revoked grant, clock skew) — it drops the cached entry before minting a replacement, not after, so
a failed mint doesn't leave a poisoned entry behind. Matching tests in `tests/Auth/`.

## `Services/` conventions

Concrete clients against Payplug APIs, composed from `Auth/`, `Contracts/`, `DataValues/`,
`Dto/`, `Output/`, and `Validators/` rather than duplicating any of it. `AbstractUnifiedApiService`
(`abstract class`) holds the mechanics shared by every concrete service below: resolving a
client-credentials JWT via the injected `TokenManager`/`IUnifiedApiHttpClient`/`baseUrl`/
`clientId`/`clientSecret` (all `protected` constructor-set properties), a protected `sendGet()`
and `sendPostJson()`, and the 401-retry-then-normalize logic shared by all three concrete
services — extracted once `UnifiedApiPaymentService` got a sibling
(`UnifiedApiHostedPaymentService`), per this file's own precedent not to duplicate the pattern a
third time.

`UnifiedApiPaymentService` (extends `AbstractUnifiedApiService`) exposes `getPayment(string
$paymentId)` (GETs `<baseUrl>/payments/<paymentId>`) and `getOperation(string $operationId)`
(GETs the *public* operation endpoint, `<baseUrl>/processing-operations/operations/public/
<operationId>` — the internal `/processing-operations/operations/<operationId>` resource that
`UnifiedApiOperationService` targets is not reachable with a merchant's own client credentials,
confirmed by a 403 in staging). Both return the raw HTTP response, unparsed — a parsed payment
data model is separate, future scope. `getPayment()`'s 404 throws `PaymentNotFoundException` (a
*sibling* of `ApiException`, not a subclass); `getOperation()`'s 404 is *not* special-cased, since
a caller polling it as a webhook fallback treats every failure the same way. `getOperation()`'s
response is a flat, webhook-shaped payload (`id`/`execCode`/`orderId`/`amount`) — the same shape
`WebhookNotificationHelper::parse()` already turns into an `OperationData`, making it a useful
polling fallback for a delayed or lost webhook (e.g. to resolve a stuck `THREE_DS_PENDING`).

`UnifiedApiOperationService` (extends `AbstractUnifiedApiService`) is `UnifiedApiPaymentService`'s
sibling for the *internal* operation resource rather than a method on it — an operation (one
processing event: payment, capture, refund) is a distinct resource from the payment it belongs to.
`getOperation(string $operationId)` GETs `<baseUrl>/processing-operations/operations/<operationId>`,
throwing `OperationNotFoundException` (sibling of `ApiException`) on a 404. **Caveat:** this
private-endpoint path returns HTTP 403 for a merchant's own client credentials in staging — i.e.
it does not currently work for the only credential type this library uses.
`UnifiedApiPaymentService::getOperation()` above, against the public endpoint, is the path
actually confirmed working end-to-end. Whether `UnifiedApiOperationService`/
`OperationNotFoundException` should be removed as dead code, or kept for a future case where the
private endpoint becomes reachable, is an open decision left for a follow-up ticket — treat this
class as unverified/likely non-functional until then.

`UnifiedApiHostedPaymentService` (extends `AbstractUnifiedApiService`) is the create-side sibling:
`createHostedPayment(HostedFieldDto $dto): HostedPaymentOutput` runs
`HostedFieldDtoValidator::validate($dto)` first (throwing `InvalidHostedFieldException` before any
network call — a client-side check, not an API response), then POSTs `<baseUrl>/payments` via
`sendPostJson($url, $dto->createPayloadBody())`. The request body is built entirely by
`HostedFieldDto::createPayloadBody()`, not by the service. `accountId` lives on `CommonFieldsDto`
(composed within `HostedFieldDto`) rather than the service's constructor, since it's data about
this specific payment request, not shared connection configuration — so
`UnifiedApiHostedPaymentService` has no constructor of its own, inheriting
`AbstractUnifiedApiService`'s five-argument one directly. The response is parsed only enough to
distinguish a direct success from a 3DS-pending outcome (`extractRedirectUrl()`/
`extractRedirectHtml()`, both private, both returning `null` on anything malformed rather than
throwing — these extract one derived field each, they don't validate the full payment
representation). Mapping the eventual outcome to a `PaymentOutcome` constant is explicitly not
this service's job — that's `WebhookNotificationHelper`'s.

First real user of `tests/Integration/` (`UnifiedApiPaymentServiceTest.php`/
`UnifiedApiHostedPaymentServiceTest.php`, requires VPN access — see [Home](Home) for
`make test-integration` setup); the hosted-payment integration test additionally needs
`UPC_IT_ACCOUNT_ID`/`UPC_IT_HF_TOKEN` (an hfToken is single-use and short-lived, so it must be
freshly minted via the hosted-fields JS SDK immediately before each local run).

# Design constraints

- **Runtime target: PHP 7.1+.** The shipped code is bundled directly into plugin marketplace
  ZIPs — there's no live `vendor/` install on the merchant's server, and that server may run an
  older PrestaShop/PHP stack. No PHP 7.2+ syntax (typed properties, arrow functions, constructor
  property promotion, `match`, `enum`, ...) is allowed in `src/` or `tests/`.
- **Tooling floor: PHP 7.4+.** `composer.json`'s `require.php` reflects what's needed to run
  Composer/static analysis/tests during development and CI — not the runtime constraint above.
  The two are intentionally different and enforced separately (see [Home](Home) for local
  commands).
  - `composer.json`'s `platform-check` is disabled (`"config": {"platform-check": false}`).
    Composer bakes its own `require.php` floor into the generated
    `vendor/composer/platform_check.php`, which `vendor/autoload.php` runs unconditionally — left
    enabled, that build-tooling floor (`>=7.4`) would fatal-error on a real PHP 7.1 merchant host
    even though every actual dependency is genuinely 7.1-compatible. `make verify-71` is the real
    replacement check (see Compatibility below).
  - Any new runtime dependency (`require`, not `require-dev`) needs its actual PHP floor verified
    against its own upstream `composer.json` — a caret range on a dependency's major version isn't
    sufficient proof, since a package can raise its floor mid-line without a major bump.

# Toolchain

| Tool | Purpose |
|---|---|
| PHPStan (level 8, targeting `phpVersion: 70100`) | Static analysis, reasoning about the code as PHP 7.1 |
| PHP-CS-Fixer (`@PSR12` + `@PHP71Migration`) | Code style |
| PHPUnit | Unit tests |
| CaptainHook | Git hooks (e.g. code style check on commit) |

# CI

`.github/workflows/ci.yml` runs on PRs/pushes targeting `develop`, `master`, or any
`release/**`/`patch/**` branch (patch branches merge into release branches, e.g.
`patch/0.0.2-rc0` → `release/0.0.2`, not just into `master` directly — the glob patterns need to
cover that hop). Four jobs:

- **`compatibility`** — lints every file in `src/` and `tests/` with `php -l` across PHP
  7.1/7.4/8.0/8.1/8.2, directly against the checked-out source (no Composer install involved).
  Proves the code parses on every supported runtime.
- **`quality`** — delegates to the reusable `payplug/template-ci` workflow
  `php-quality.yml` on PHP 7.4 (static analysis, code style, unit tests). This is the
  authoritative equivalent of local `make quality`.
- **`coverage`** — runs `composer test-coverage` on PHP 7.4 (PCOV), uploads
  `build/logs/clover.xml` as the `clover-coverage` artifact. Kept separate from `quality` (an
  external reusable workflow with no coverage support) so coverage generation stays this repo's
  own concern.
- **`sonarcloud`** — `needs: coverage`; delegates to the reusable `sonarcloud-coverage.yml`
  workflow, feeds it the `clover-coverage` artifact, `enforce-quality-gate: true` (a failed
  SonarCloud Quality Gate fails this job). Project key: `github-payplug-unified-plugin-core`
  (also used in the README coverage badge).

# Compatibility & PHP 7.1 verification

PHP 7.1 compatibility is enforced two ways:

- The CI `compatibility` job above — a parser-level check independent of Composer's own PHP
  version gate.
- `make verify-71` goes further: it builds a `--no-dev` vendor tree (what actually ships to
  merchants — dev tooling never bundles into the plugin ZIP) into a separate `vendor-nodev/` via
  `COMPOSER_VENDOR_DIR`, without touching the main dev `vendor/`, then boots it under a real
  `php:7.1-cli` container (`Dockerfile.php71-check`, no Composer needed there) and runs `php -l`
  on `src/`/`tests/` plus `scripts/verify-php71-smoke.php` (a plain 7.1-syntax script exercising
  `PhoneHelper`/`AmountHelper` end to end — it can't use PHPUnit, which itself needs PHP ≥7.3).
  Run this after touching `composer.json` or any dependency version — it's what actually caught a
  caret version range on `giggsey/libphonenumber-for-php` silently drifting past the PHP 7.1
  floor.
