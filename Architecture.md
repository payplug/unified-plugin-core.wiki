# Architecture

UPC is a **stateless, CMS-agnostic PHP 7.1 library**. It owns the Payplug protocol (OAuth2, the
Unified API, webhooks); your plugin owns everything stateful (storage, locking, order states,
HTTP transport) and hands it in through 8 interfaces. For what each class does, see [Home](Home);
for step-by-step integration, see the [How-to guides](How-to-guides).

PSR-4: `PayplugUnifiedCore\` → `src/`, `PayplugUnifiedCore\Tests\` → `tests/`.

# Structure

```mermaid
flowchart TB
    subgraph PLUGIN["CMS plugin (you)"]
        direction LR
        P1["Builds DTOs, calls services"]
        P2["Implements the 8 Contracts"]
    end

    subgraph UPC["unified-plugin-core"]
        direction TB
        SVC["Services/<br/>UnifiedApiPaymentService<br/>(extends AbstractUnifiedApiService)"]
        AUTH["Auth/<br/>OAuth2Client · TokenManager"]
        DTO["Dto/ + Traits/<br/>input + request body"]
        VAL["Validators/"]
        OUT["Output/ + DataValues/<br/>results + durable values"]
        UTIL["Utilities/Helpers/<br/>Amount · Phone · Pkce · Assert<br/>ExecCodeMapper · WebhookNotificationHelper"]
        EXC["Exceptions/<br/>PayplugException tree"]
        CON["Contracts/<br/>ILogger · IConfigurationRepository · IPaymentRepository<br/>IOrderStateMutator · ILock · ITokenCache<br/>IOAuthHttpClient · IUnifiedApiHttpClient"]
    end

    API[("Payplug<br/>Unified API + identity provider")]

    P1 --> SVC
    P1 --> DTO
    P1 --> UTIL
    P2 -. implements .-> CON
    SVC --> VAL --> DTO
    SVC --> AUTH
    SVC --> OUT
    SVC --> UTIL
    SVC -. throws .-> EXC
    AUTH --> CON
    SVC --> CON
    CON ==> API
```

Dependencies point one way: `Services/` composes everything else; `Contracts/` depends on nothing;
nothing below `Services/` knows about HTTP except through a contract.

| Directory | Role | Rule of thumb |
|---|---|---|
| `Contracts/` | The boundary with the CMS | Pure interfaces, no logic. `PaymentRequestPayload` is the one internal exception: it lets `createPayment()` accept either DTO |
| `Dto/` | Caller-built input | No validation in the constructor; a separate validator checks it |
| `Traits/` | Request-body assembly shared by DTOs | `private` methods only, so nothing here is public API |
| `Validators/` | One per top-level DTO, plus a shared one | Throw a DTO-specific exception type |
| `Output/` | Produced by a UPC method | Unvalidated, except `TokenOutput` |
| `DataValues/` | Durable values with a life beyond one call (`OperationData`, `PaymentOutcome`, `AuthorizationType`) | Constants containers stand in for PHP 8.1 enums |
| `Auth/` | OAuth2 + PKCE and client-credentials | `$baseUrl` is a constructor argument, never a build-time constant |
| `Services/` | Clients against the Unified API | Share `AbstractUnifiedApiService` (JWT + one 401 retry) |
| `Utilities/Helpers/` | Stateless statics | `final class`, private constructor, no CMS or network calls |
| `Exceptions/` | Everything extends `PayplugException` | Plain marker classes; the HTTP status is the exception code |

New code goes in the matching directory; add a new top-level one only for a real, growing need.

# Main flows

## 1. Authenticate

`TokenManager::getValidToken()` returns a cached client-credentials JWT, or asks `OAuth2Client` for
a new one and stores it through `ITokenCache` with its TTL shortened by 60 s so a token never
expires mid-request. If the API rejects a token anyway, the service calls `refreshToken()`, which
drops the cached entry *before* minting a replacement and retries **once**. The interactive
authorization-code + PKCE flow is `OAuth2Client` only: it returns a URL and a `state`/`codeVerifier`
pair and never redirects itself.

## 2. Create a payment (and an authorization)

```mermaid
sequenceDiagram
    participant C as CMS plugin
    participant S as UnifiedApiPaymentService
    participant V as Validator
    participant A as Unified API
    C->>S: createPayment(HostedFieldDto | PaymentDto)
    S->>V: validate (by DTO type)
    V-->>S: ok / Invalid*Exception
    S->>S: dto.createPayloadBody()
    S->>A: POST /payments (Bearer JWT)
    A-->>S: response
    S-->>C: PaymentOutput (3DS redirect, aliasId, maxCaptureDate)
```

The DTO builds its own body (via `BuildsCommonPayloadBody`), so the service constructs nothing. An
unknown `PaymentRequestPayload` implementation throws `\LogicException` rather than skipping
validation. An authorization is the same call with `capture = false`. A 3DS challenge comes back as
`redirectHtml`/`redirectUrl`; the final outcome only arrives by webhook.

## 3. Refund, capture, cancel

`createRefund()`, `capturePayment()` and `cancelPayment()` share one shape: cheap local checks
(`Assert`) first, so a bad request never leaves the process and fails with a precise exception;
then a `POST`; then classification of the response into typed exceptions. For capture/cancel the
classification order in `assertOperationSuccess()` matters (a "duplicate" message is tested before
the issuer-refusal `execCode`), and is documented in
[Home](Home#capturing-or-cancelling-an-authorization). UPC keeps no state, so idempotency and
running balances are the plugin's job.

## 4. Receive a webhook

```mermaid
sequenceDiagram
    participant P as Payplug
    participant C as CMS plugin
    participant W as WebhookNotificationHelper
    P->>C: POST /webhook (raw body)
    C->>W: verifySignature(raw body, header)
    C->>W: parse(raw body)
    W-->>C: OperationData (outcome via ExecCodeMapper)
    C->>C: lock · de-duplicate by operationId · persist
    C->>C: IOrderStateMutator::apply(outcome)
```

`ExecCodeMapper` is shared with payment creation so the code-to-outcome decision lives in one place.
A non-terminal result (`THREE_DS_PENDING`) must not consume idempotency tracking, or the real
confirmation that follows is dropped. Details: [How to handle webhooks](How-to-handle-webhooks).

# Conventions worth knowing

- **Public properties, `@var` docblocks.** PHP 7.1 has no typed properties.
- **Where does a new class go?** Ask "who creates it, and does it outlive the call?" Built by the
  caller is `Dto/`; produced by a UPC method is `Output/`; persisted or shared is `DataValues/`.
- **Adding a payment method** means a new `PaymentRequestPayload` implementation, its validator,
  *and* its dispatch in `createPayment()`.
- **`description` is always sent, `null` included** (the API rejects a missing key despite its own
  docs); every other optional field is omitted when unset. Both live in `BuildsCommonPayloadBody`.
- **`Assert` takes the exception class from the caller**, so each call site keeps its own
  established exception type.
- **Tests mirror `src/`** under `tests/`; per-DTO builders live in `tests/Support/`.
- **Integration tests** (`tests/Integration/`) run against staging over VPN and skip themselves
  unless their `UPC_IT_*` variables are set. See [Home](Home) for setup.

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
