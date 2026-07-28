# Namespace & autoloading

PSR-4 autoloaded under the `PayplugUnifiedCore\` namespace:

- `PayplugUnifiedCore\` → `src/` (library code)
- `PayplugUnifiedCore\Tests\` → `tests/` (dev-only, test code)

# `src/` layout

`src/` is organized into six top-level categories. New code should land in the matching
category rather than introducing new top-level directories:

| Directory | Purpose |
|---|---|
| `Auth/` | OAuth2/PKCE + client-credentials authentication against the identity provider |
| `Contracts/` | Interfaces shared across consuming plugins |
| `Exceptions/` | Library-specific exception types |
| `Models/` | Data/domain models |
| `Services/` | Clients against Payplug APIs (e.g. the Unified API) |
| `Utilities/Helpers/` | Stateless helper functions |

## `Contracts/` conventions

The 8 interfaces defining the boundary between this library and each consuming CMS plugin (first
real consumer: UHF/Sylius) — designed around what a CMS needs to provide, not around the
not-yet-built Unified API's shape, so they survive that later transition intact. Pure interfaces,
no logic — PHPStan level 8 verifies signatures statically, so there's nothing for PHPUnit to
exercise. Each carries a class-level docblock sketching one Sylius and one WooCommerce
implementation (illustrative only, not shipped code) instead of the single-call-site `<code>`
example used by `Utilities/Helpers/` — see [Home](Home) for the current list and what each one is
for.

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

## `Models/` conventions

Value objects with no CMS/network I/O of their own. `PaymentOutcome` is a non-instantiable
constants container (`final class` + private `@codeCoverageIgnore`d constructor, same pattern as
`Utilities/Helpers/` below) holding 6 string constants — a PHP 7.1 stand-in for a PHP 8.1 `enum`
— plus `isValid(string $value): bool`. `OperationData` and `Token` are validating value objects:
construct them only from data that has already crossed the library's external boundary (a Payplug
API response, a webhook payload, an OAuth2 token-endpoint response) — the constructor validates
the result, it does not sanitize raw untrusted input itself, throwing
`InvalidOperationDataException`/`InvalidTokenException` on invalid values. `AuthorizationRequest`
is the exception to that rule: its constructor holds no validation, since it's produced entirely
internally by `OAuth2Client` (see `Auth/` below) and never crosses an external boundary itself.
Public properties only (each with a `/** @var */` docblock — PHP 7.1 predates typed properties),
no methods beyond the constructor (`PaymentOutcome::isValid()` aside). Matching tests in
`tests/Models/`.

## `Utilities/Helpers/` conventions

Small static utility classes — no CMS calls, no network calls (most are also dependency-free, but
that's not a hard rule; `PhoneHelper` has a real Composer dependency). Pattern: `final class` with
a private, `@codeCoverageIgnore`d constructor (blocks instantiation without inflating the coverage
denominator) and public static methods only, each with a docblock `<code>` example; a matching
test in `tests/Utilities/Helpers/`.

## `Auth/` conventions

The two classes with real OAuth2 logic. `OAuth2Client` is pure token mechanics against the
identity provider (authorization-code+PKCE and client-credentials grants), with no caching of its
own — `buildAuthorizationUrl()` never calls `header()` itself, the caller performs the actual
redirect. `$baseUrl` is a plain constructor argument, not a hardcoded constant swapped via a CI
`sed` command for the `-qa` environment (unlike the legacy SDK's pattern), so switching
environments is a constructor concern rather than a build-time one. `TokenManager` wraps
`OAuth2Client`'s client-credentials flow with `ITokenCache` for background API calls, caching the
access token with a TTL shortened by a fixed 60-second renewal margin so a request never receives
a token about to expire mid-flight; `refreshToken()` is the escape hatch for a token the API
rejected before that margin caught it (rotated secret, revoked grant, clock skew) — it drops the
cached entry before minting a replacement, not after, so a failed mint doesn't leave a poisoned
entry behind. Matching tests in `tests/Auth/`.

## `Services/` conventions

Concrete clients against Payplug APIs, composed from `Auth/`, `Contracts/`, and `Models/` rather
than duplicating any of it. `UnifiedApiPaymentService` fetches a payment from the Unified API,
authenticated via `TokenManager`'s client-credentials JWT, and returns the raw HTTP response
(status + body) — a parsed payment data model is separate, future scope. A 401 is retried once
with a freshly minted token (the cached one discarded first) before being reported, since a cached
JWT can be rejected while still inside its cache TTL; a 404 throws `PaymentNotFoundException` — a
*sibling* of `ApiException`, not a subclass, so catching `ApiException` alone won't catch it.
First real user of `tests/Integration/` (`UnifiedApiPaymentServiceTest.php`, requires VPN access
— see [Home](Home) for `make test-integration` setup).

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
