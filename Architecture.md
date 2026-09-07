# Namespace & autoloading

PSR-4 autoloaded under the `PayplugUnifiedCore\` namespace:

- `PayplugUnifiedCore\` → `src/` (library code)
- `PayplugUnifiedCore\Tests\` → `tests/` (dev-only, test code)

# `src/` layout

`src/` is organized into ten top-level categories. New code should land in the matching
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
| `Traits/` | Behaviour composed into `Dto/` classes rather than duplicated across them |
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

`PaymentRequestPayload` is the one contract here that isn't a CMS boundary: it's the internal type
`UnifiedApiPaymentService::createPayment()` depends on rather than a concrete DTO, implemented by
`HostedFieldDto` and `PaymentDto` (single method, `createPayloadBody(): array`). It lives in
`Contracts/` because that's what it is — an interface decoupling a `Services/` class from the
`Dto/` classes it accepts — and it's what lets one method take either DTO without a native PHP
union type or a docblock-only union, neither of which is available at the 7.1 floor. No CMS plugin
implements it, so it carries no Sylius/WooCommerce sketch; the distinction to keep in mind when
adding to this directory is "who implements this", not "is it an interface".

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
`PaymentOutput` (the output of `UnifiedApiPaymentService::createPayment()`) both
hold no validation at all, since each is produced entirely internally and never itself reflects an
external response. `PaymentOutput`'s `redirectUrl`/`redirectHtml` are the two derived
3DS-pending fields (both null on a direct success) — per the Unified API's own 3DS doc, a pending
challenge is signalled by `execCode=0001` alongside a `redirect` object shaped either
`redirect.html` (Base64-encoded, "recommended for web", decoded here into `redirectHtml`) or
`redirect.url` (only when the request set `card.threeDSecure.displayMode=raw`, extracted into
`redirectUrl`; `redirect.postParams` isn't extracted, since nothing requests raw mode yet).
Neither field maps to a `PaymentOutcome` constant — that mapping, for the asynchronous
webhook/3DS-return confirmation that comes later, is `WebhookNotificationHelper`'s job. Its fifth
field, `aliasId`, carries the response's `paymentMethod.id` — the alias just created (`hfToken` +
`paymentMethod.saveFutureUsage`) or reused (a `PaymentDto` payment), null when no alias was
involved. It was named `HostedPaymentOutput` until PRE-3590, renamed alongside
`createHostedPayment()` → `createPayment()` once a `PaymentDto` payment (no hosted field at all)
became a caller. Matching tests in `tests/Output/`.

## `Dto/` conventions

Objects assembled by the CMS plugin itself as input to a payment-creation call, with the same
unvalidated-constructor reasoning as `Output/` above (validation is a separate step — see
`Validators/` below). Two shapes of DTO live here: the two top-level payment payloads
(`HostedFieldDto`, `PaymentDto`, both implementing `Contracts\PaymentRequestPayload`), and the
sub-objects they compose.

`BrowserDto` (`ip`, `referrer`, `userAgent`) and `CustomerDto` (`id`, `email`) hold end-user
context reusable by any future payment-method DTO, not just hosted-fields — real Unified API
payloads for raw-card and Apple Pay payments both carry the identical `browser`/`customer` shape.
Requiring all their fields as constructor parameters (rather than a loose array) is what enforces
the Unified API schema's "all sub-fields present together or none" rule: a partial
`BrowserDto`/`CustomerDto` can't be constructed, so the validators no longer need to check for that
shape at runtime. Both expose `toArray(): array` for the payload builder to call.

`CommonFieldsDto` holds the payment-creation fields common to every payment method —
`accountId`/`amount`/`currency`/`orderId` as required constructor parameters,
`submerchantExternalId` as an optional fifth one, and
`description`/`capture` (default `true`)/`descriptor`/`notificationUrl`/`extraData`/`successUrl`/
`cancelUrl`/`billing`/`shipping` as public properties set by direct assignment after construction.
`submerchantExternalId` became optional at PRE-3645: it's a routing identifier owned by the MID
configuration for the payment's *currency*, and the configurations used for non-EUR currencies have
none at all, so a required parameter forced multi-currency callers to send a value the API would
reject. `''` is treated as `null` throughout, since a CMS reading an unset value out of its own
settings storage yields `''` far more often than a real `null`.

`HostedFieldDto` composes `CommonFieldsDto`/`BrowserDto`/`CustomerDto` plus its own
payment-method-specific fields — `hfToken` (mandatory), `?string $recurringMode = null`, and
`?array $paymentMethod = null` — a 6-parameter constructor, replacing what had grown to 13
parameters directly on the class and tripped SonarCloud's `php:S107` ("too many parameters") check.
`recurringMode` was inserted as the *third* parameter at PRE-3590, which silently changes the
meaning of an existing 5-argument call site; it's only sent alongside
`paymentMethod.saveFutureUsage = true`, to create an alias from this payment.

`PaymentDto` (PRE-3590) is the sibling for paying with an already-created alias — no `hfToken`, no
card data at all. It composes the same three DTOs and takes `aliasId`/`recurringMode` as required
parameters, merging `aliasId` into `paymentMethod.id` inside `createPayloadBody()`. It's a separate
DTO rather than a nullable `hfToken`/`aliasId` pair on `HostedFieldDto` because the two never
coexist on one request: mutual exclusivity enforced by construction beats a runtime check, and the
old class name became actively misleading for a flow involving no hosted field. Both DTOs implement
`PaymentRequestPayload` so `UnifiedApiPaymentService::createPayment()` can accept either.

`paymentMethod` stays a plain array on both rather than its own DTO, since it's only ever `details`
(`fullName`/`selectedBrand`/`validityDate`) plus `saveFutureUsage`, and a real `PaymentMethodDto`
would need to know what a raw-card flow needs too — not yet known. Its array-shape docblock
deliberately omits the `id` key on both DTOs; the runtime guard for a caller setting it anyway is
`Assert::paymentMethodIdNotSet()`, typed against a plain `array<string, mixed>` precisely so
checking for an undeclared key doesn't need a PHPStan suppression at every call site.

The billing/shipping sub-objects (PRE-3590, per the Unified API's aliasing documentation) are
`AddressDto` (`line`/`city`/`country`/`state`/`zipCode`), `ContactDto`
(`firstName`/`lastName`/`phone`/`mobilePhone`), `ShippingScheduleDto`
(`addressType`/`timeFrame`/`addressDate`), and their two parents `BillingDto` (`address`,
`contact`, `title`) and `ShippingDto` (`address`, `contact`, `email`, `companyName`, `schedule`).
Unlike `BrowserDto`/`CustomerDto`, the schema has no all-or-none rule for any of these, so every
constructor parameter defaults to `null` and each `toArray()` omits whichever are still unset.

Two conventions matter here and are easy to get backwards:

- **`AddressDto` nests, everything else flattens.** `BillingDto`/`ShippingDto` put
  `AddressDto::toArray()` under an `"address"` key, but merge `ContactDto`'s and
  `ShippingScheduleDto`'s results directly into their own array — the Unified API has no `contact`
  or `schedule` sub-object; those are flat sibling fields of `billing`/`shipping` on the wire.
  Nesting them by analogy with `AddressDto` sends a shape the API doesn't expect.
- **`ContactDto` is not `CustomerDto`.** `CustomerDto` (`id`/`email`, required together)
  identifies the payer for the risk/3DS context at the body's top level; `ContactDto` is
  billing/shipping contact detail nested only inside those two optional blocks. A new payment
  method needing "who is paying" composes `CustomerDto`.

`ContactDto` was extracted once `ShippingDto`'s constructor reached 10 parameters and tripped
`php:S107`; `ShippingScheduleDto` followed because that extraction alone left `ShippingDto` landing
exactly on the limit rather than below it with margin. `BillingDto` composes `ContactDto` even
though its own 6-parameter constructor never tripped the check — deliberately, so the two sibling
blocks share one shape for their one truly identical field group instead of each hand-rolling it.
`createPayloadBody(): array` on the two top-level DTOs builds the exact Unified API request body,
so `UnifiedApiPaymentService` constructs nothing itself. Matching tests in `tests/Dto/`, with
per-DTO builders in `tests/Support/`.

## `Traits/` conventions

Behaviour composed into `Dto/` classes rather than duplicated across them, or hoisted into a shared
abstract base class — both current users are otherwise unrelated `final class`es with no other
reason to share a type hierarchy, which is what makes a trait the right tool rather than
inheritance. Both members expose a single `private` method, so nothing here is part of the public
API; a trait is where a request body's exact shape is decided, not a place to put anything a caller
touches.

`BuildsCommonPayloadBody` holds the request-body skeleton shared by every payment method that
composes `CommonFieldsDto`/`BrowserDto`/`CustomerDto`:
`account`/`submerchantExternalId`/`amount`/`currency`/`orderId`/`description`/`capture`, then the
using class's own payment-method-specific fields spliced in (preserving that caller's key order),
then the optional `browser`/`customer`/`descriptor`/`notificationUrl`/`extraData`/`billing`/
`shipping` fields and a `redirect` object carrying whichever of `successUrl`/`cancelUrl` was set (a
partial `redirect` is valid — a merchant-level default may already cover the other). It assumes the
using class declares `CommonFieldsDto $common`, `?BrowserDto $browser` and `?CustomerDto $customer`
properties under exactly those names. Two asymmetries in it are deliberate and load-bearing:
`description` is sent unconditionally, `null` included (the Unified API rejects a request missing
the key, despite its own docs calling the field optional), while `submerchantExternalId` keeps its
position in the key order but is omitted entirely when `null` or `''`.

`OmitsNullPropertiesFromArray` is the shared `toArray()` body for value objects whose fields are
plain public scalars keyed by their own property name with no renaming or nesting —
`AddressDto`/`ContactDto`/`ShippingScheduleDto`, each of which had independently hand-written the
identical `if ($this->x !== null) { $arr['x'] = $this->x; }` block. `get_object_vars($this)`, called
from inside the using class's own scope, returns exactly that class's declared public properties in
declaration order, so factoring it out changed no existing output, key order included. It's
explicitly *not* usable by `BuildsCommonPayloadBody`, which renames and nests keys and splices in
payment-method-specific fields — a straight property dump doesn't apply there. Tests live with the
using classes rather than in a `tests/Traits/` of their own, since a `private` method has no
call site outside them.

## `Validators/` conventions

Split out from `Utilities/Helpers/` once more than one validator was expected. Same `final class`
+ private-constructor pattern as `Utilities/Helpers/`. One validator per top-level `Dto/` payload,
plus the shared one they both delegate to.

`CommonFieldsDtoValidator::validate(CommonFieldsDto $dto): void` checks `accountId`/`orderId`/
`currency` non-empty and `amount` not negative, throwing `InvalidCommonFieldsException` on the
first problem found — reusable by any future payment-method DTO that composes a `CommonFieldsDto`.
Its `validateOrWrap(CommonFieldsDto $dto, string $exceptionClass): void` variant runs the same
checks and re-throws as `$exceptionClass` (a `class-string<PayplugException>`), preserving the
original message verbatim and the original exception as `$previous`. That's the extension point
every payment-method validator uses, so callers of `createPayment()` only ever need to catch one
exception type per DTO rather than also knowing about `InvalidCommonFieldsException`.

`HostedFieldDtoValidator::validate(HostedFieldDto $dto): void` delegates via `validateOrWrap(...,
InvalidHostedFieldException::class)`, then checks `hfToken` non-empty, `paymentMethod` not setting
an `id` key (via `Assert::paymentMethodIdNotSet()`), and — conditionally —
`paymentMethod.details.fullName` non-empty whenever `paymentMethod.saveFutureUsage` is true. That
last one is the only `paymentMethod` sub-field this validator enforces, and it exists because the
Unified API *silently* rejects an alias-creation request missing it (confirmed against a real
staging failure) rather than returning a useful error. `saveFutureUsage` is read through
`filter_var(..., FILTER_VALIDATE_BOOLEAN)` rather than a strict `=== true`, deliberately: a CMS
building this array from form data may hand back `"1"` or `1`, and a strict check would skip the
`fullName` requirement in exactly the case it exists to catch.

`PaymentDtoValidator::validate(PaymentDto $dto): void` (PRE-3590) is the sibling for the
alias-payment flow — `validateOrWrap(..., InvalidPaymentException::class)`, then `aliasId` and
`recurringMode` non-empty, `paymentMethod` not setting an `id` key (`createPayloadBody()` merges
`aliasId` in itself), and `paymentMethod` not setting a `saveFutureUsage` key at all, since
creating an alias while paying with one isn't supported. Both key checks use `array_key_exists()`
rather than a truthy check: the key itself is disallowed regardless of its value.

The old `browser`/`customer` "missing a required sub-field" checks are gone entirely from both:
now that those properties are typed `BrowserDto`/`CustomerDto` objects rather than loose arrays, a
partial one can't be constructed in the first place. Adding a new `PaymentRequestPayload`
implementation means adding its validator *and* wiring it into
`UnifiedApiPaymentService::createPayment()`'s dispatch — that method throws `\LogicException` on an
implementation it doesn't recognize rather than skipping validation. Matching tests in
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
`TokenOutput`/`UnifiedApiPaymentService::createRefund()` — `$exceptionClass` is supplied by the
caller as a `class-string<PayplugException>` rather than `Assert` throwing one exception type of
its own, since each existing call site needs its own already-established exception type; its
`paymentMethodIdNotSet()` applies the same pattern to the "caller supplied a disallowed array key"
shape shared by `HostedFieldDtoValidator`/`PaymentDtoValidator` rather than to a scalar field), `ExecCodeMapper` (maps a Payplug `execCode` to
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
`Dto/`, `Output/`, `Traits/`, and `Validators/` rather than duplicating any of it.
`AbstractUnifiedApiService` (`abstract class`) holds the mechanics shared by every concrete service
below: resolving a client-credentials JWT via the injected `TokenManager`/`IUnifiedApiHttpClient`/
`baseUrl`/`clientId`/`clientSecret` (all `protected` constructor-set properties), a protected
`sendGet()` and `sendPostJson()`, and the 401-retry-then-normalize logic. It was extracted at
PRE-3587, when payment creation first needed the same JWT/retry mechanics as
`UnifiedApiPaymentService::getPayment()`. It stays a separate abstract base rather than being
merged back into `UnifiedApiPaymentService` now that creation lives there too, so any future
`Services/` class can share it.

`UnifiedApiPaymentService` (extends `AbstractUnifiedApiService`) owns every payment concern — read,
create, refund. Four endpoint constants, deliberately distinct despite the similar names:

| Method | Endpoint |
|---|---|
| `getPayment(string $paymentId)` | GET `/api/payment-gateway/payments/{id}` |
| `getOperation(string $operationId)` | GET `/processing-operations/operations/public/{id}` |
| `createPayment(PaymentRequestPayload $dto)` | POST `/api/payment-gateway/payments` |
| `createRefund(...)` | POST `/api/payment-gateway/payments/{id}/refund` |

Both read methods return the raw HTTP response, unparsed — a parsed payment data model is separate,
future scope. `getPayment()`'s 404 throws `PaymentNotFoundException` (a *sibling* of
`ApiException`, not a subclass); `getOperation()`'s 404 is *not* special-cased, since a caller
polling it as a webhook fallback treats every failure the same way. `getOperation()` targets the
*public* operation endpoint because the internal `/processing-operations/operations/{id}` resource
that `UnifiedApiOperationService` targets is not reachable with a merchant's own client credentials
(confirmed by a 403 in staging); its response is a flat, webhook-shaped payload
(`id`/`execCode`/`orderId`/`amount`) — the same shape `WebhookNotificationHelper::parse()` already
turns into an `OperationData`, making it a useful polling fallback for a delayed or lost webhook
(e.g. to resolve a stuck `THREE_DS_PENDING`).

`createPayment(PaymentRequestPayload $dto): PaymentOutput` is one method covering both
payment-creation flows rather than a method per DTO: a `HostedFieldDto` (hfToken-driven) and a
`PaymentDto` (alias-driven) hit the same endpoint with the same request/response shape, and the
`PaymentRequestPayload` interface is what lets the parameter accept either without a native PHP
union type. It dispatches on the concrete type to pick a validator (`HostedFieldDtoValidator` or
`PaymentDtoValidator`), throwing before any network call; an unrecognized implementation throws
`\LogicException`, since every implementation must be validated before use and an unwired one is a
programming error, not a recoverable condition. The request body is built entirely by
`$dto->createPayloadBody()`. `accountId` lives on `CommonFieldsDto` rather than the service's
constructor, since it's data about this specific payment request, not shared connection
configuration and unrelated to the OAuth2 `clientId`/`clientSecret` pair — so the service has no
constructor of its own, inheriting `AbstractUnifiedApiService`'s five-argument one directly. The
response is parsed only enough to derive `PaymentOutput`'s three optional fields
(`extractNestedString()` for `redirect.url` and `paymentMethod.id`, `extractRedirectHtml()` for the
Base64-encoded `redirect.html`) — all private, all returning `null` on anything malformed rather
than throwing, since they extract one derived field each and don't validate the full payment
representation. Mapping the eventual outcome to a `PaymentOutcome` constant is explicitly not this
service's job — that's `WebhookNotificationHelper`'s.

This method was `createHostedPayment()` on a dedicated `UnifiedApiHostedPaymentService` between
PRE-3587 and PRE-3590. That class is gone: once a `PaymentDto`-based call involved no hosted field
at all, both the method name and a separate "hosted payment" service were misleading for that flow,
so every payment-creation concern moved onto the one service that also reads payments and
operations.

`createRefund(string $operationId, string $accountId, string $orderId, string $description,
?string $submerchantExternalId = null, ?int $amount = null, ?string $currency = null): array`
(PRE-3589) creates a full or partial refund; omitting `$amount` refunds the full remaining amount.
It's keyed by the payment's own id, named `$operationId` because that's what this library's
`OperationData`/webhook vocabulary already calls the same value — a second name for it would be
worse than the slight mismatch with the endpoint's own path parameter. Three conventions here are
worth knowing before touching this method:

- **`orderId`/`description` are checked locally**, via `Assert::notEmpty(...,
  InvalidRefundRequestException::class)`, before any HTTP call — not because the API doesn't check
  them, but because `ApiException` carries only the HTTP status, losing the API's own response body
  naming which field was missing. `$amount`, when given, is checked with `Assert::positive(...,
  RefundAmountException::class)`. An amount *exceeding* what was captured is deliberately not
  checked; the Unified API rejects that itself.
- **`submerchantExternalId` must mirror the payment being refunded**, and is sent only when
  non-null and non-empty. It's a property of the MID configuration for the payment's *currency*:
  the EUR configurations own one and reject a refund omitting it (400 `The parameter
  "subMerchantExternalId" is missing.`), while the non-EUR configurations own none and reject a
  refund sending it (400 `Invalid parameter.`), succeeding when it's omitted. When sent, the API
  validates the lower-case `submerchantExternalId` key despite its own error text capitalizing it
  — confirmed empirically; the capitalized key does not satisfy the check.
- **`currency`** is likewise optional and sent only when non-empty. The endpoint carried no
  currency at all before 2026-09-04, so an `$amount` travelled bare and the platform inferred what
  those minor units meant; `''` is treated as `null` purely so a caller that failed to resolve one
  falls back to that already-supported inference mode instead of putting `""` on the wire.

The empirical history matters because it's easy to "fix" this back into a wrong state: a
2026-08-27 probing round concluded `submerchantExternalId` was *universally* required, but it only
ever ran against EUR payments, and PRE-3645 corrected that to the per-configuration rule above
(staging, 2026-09-04). Caveat on that evidence: the 2026-09-04 run that first succeeded changed
both `submerchantExternalId` and `currency` at once, so which of the two the earlier `Invalid
parameter.` referred to was never isolated.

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

`tests/Integration/UnifiedApiPaymentServiceTest.php` is the only integration test (it absorbed the
hosted-payment one when that service was removed), running against real staging over VPN with a
`CurlHttpClient`/`InMemoryTokenCache` from `tests/Integration/Support/` — see [Home](Home) for
`make test-integration` setup. Each test skips itself unless every `UPC_IT_*` variable it needs is
set, so they're additive: `getPayment()` needs `UPC_IT_PAYMENT_ID` (a static staging fixture, also
relied on *unrefunded* by the refund test — don't refund it), and `createPayment()` additionally
needs `UPC_IT_ACCOUNT_ID` and `UPC_IT_HF_TOKEN`. An hfToken is single-use and short-lived, so
unlike the payment id it must be freshly minted via the hosted-fields JS SDK immediately before
each local run.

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
