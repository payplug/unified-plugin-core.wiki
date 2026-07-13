# Namespace & autoloading

PSR-4 autoloaded under the `PayplugUnifiedCore\` namespace:

- `PayplugUnifiedCore\` → `src/` (library code)
- `PayplugUnifiedCore\Tests\` → `tests/` (dev-only, test code)

# `src/` layout

`src/` is organized into four top-level categories. New code should land in the matching
category rather than introducing new top-level directories:

| Directory | Purpose |
|---|---|
| `Contracts/` | Interfaces shared across consuming plugins |
| `Exceptions/` | Library-specific exception types |
| `Models/` | Data/domain models |
| `Utilities/Helpers/` | Stateless helper functions |

`Contracts/` and `Models/` are currently empty, held open with `.gitkeep` for later tickets.

## `Exceptions/` conventions

`PayplugException` is the base type (extends `\Exception` directly). Every other exception is a
plain marker class extending `PayplugException` directly, with no custom constructor or
properties — see [Home](Home) for the current list of subtypes and usage. One class per file, no
PHP 7.1-incompatible syntax, and a matching test in `tests/Exceptions/` verifying the `instanceof`
chain and the inherited message/code/previous constructor contract.

## `Utilities/Helpers/` conventions

Small static utility classes — no CMS calls, no network calls (most are also dependency-free, but
that's not a hard rule; `PhoneHelper` has a real Composer dependency). Pattern: `final class` with
a private, `@codeCoverageIgnore`d constructor (blocks instantiation without inflating the coverage
denominator) and public static methods only, each with a docblock `<code>` example; a matching
test in `tests/Utilities/Helpers/`.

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
