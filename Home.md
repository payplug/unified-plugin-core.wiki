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
| `make test` | Run the PHPUnit suite |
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
├── Contracts/          interfaces
├── Exceptions/         exception types
├── Models/             data/domain models
└── Utilities/
    └── Helpers/        stateless helper functions
```

Tests live under `tests/` (namespace `PayplugUnifiedCore\Tests\`).

`Contracts/` and `Models/` are still empty, held open with `.gitkeep` for later tickets.

## Exceptions

`PayplugUnifiedCore\Exceptions\PayplugException` is the base type for every exception this
library throws — catch it instead of a generic `\Exception` to handle any error raised by this
package. Five domain-specific subtypes let callers catch more precisely:

- `RefundAmountException`
- `PaymentNotFoundException`
- `InvalidPhoneNumberException`
- `CardOperationException`
- `ApiException`

Each behaves like a standard PHP exception: `new SomeException($message, $code, $previous)`.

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
