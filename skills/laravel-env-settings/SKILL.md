---
name: laravel-env-settings
description: Typed, environment-aware configuration for Laravel using the hpwebdeveloper/laravel-env-settings package. Covers installing the package, generating and registering settings classes, reading values, and deciding what belongs in .env versus a settings class. Use when a Laravel app needs configuration that varies per environment but is not secret (API URLs, AI model names, timeouts, payment modes, queue names), when .env is bloated with non-secret values, or when creating or editing classes that extend EnvironmentSettings or use the #[Environment] or #[Sensitive] attributes.
license: MIT
compatible_agents:
  - Claude Code
  - Cursor
  - Codex
tags:
  - laravel
  - php
  - config
  - environment
  - settings
metadata:
  author: HPWebdeveloper
  package: hpwebdeveloper/laravel-env-settings
---

# Laravel Env Settings

Keep `.env` for secrets and stock Laravel keys only. Non-secret values that vary per environment (API URLs, model names, timeouts, feature modes, queue names) live in typed PHP classes under `app/Settings` — committed to git, reviewable in PRs, with full IDE autocomplete.

**Litmus test:** does knowing this value alone grant access to anything? Yes → secret, keep it in `.env` and read via `config()`. No → settings class.

## Install (once per project)

Skip if `hpwebdeveloper/laravel-env-settings` is already in `composer.json`. Requires PHP 8.2+ and Laravel 12+.

```shell
composer require hpwebdeveloper/laravel-env-settings
php artisan vendor:publish --tag=env-settings-config   # creates config/env-settings.php
```

## Create a settings class

```shell
php artisan env-settings:make PaymentSettings --properties="mode:string,currency:string,retries:int,sandbox:bool"
```

Property types: `string`, `int`, `float`, `bool`, `array`. The generated class contains `// TODO: set development value` placeholders — fill them in immediately. The command auto-registers the class in `config/env-settings.php`; if it prints a warning instead, follow its instruction.

Mark properties `#[Sensitive]` as they are generated with `--sensitive` (v1.3+). Every name must also appear in `--properties`; an unknown name fails the command rather than silently marking nothing:

```shell
php artisan env-settings:make VaultSettings \
  --properties="endpoint:string,passphrase:string" --sensitive=passphrase
```

Generated class:

```php
namespace App\Settings;

use HpWebDeveloper\LaravelEnvSettings\EnvironmentSettings;

class PaymentSettings extends EnvironmentSettings
{
    public function __construct(
        public string $mode,
        public string $currency,
        public int $retries,
        public bool $sandbox,
    ) {}

    // development() and production() are required (abstract).
    public static function development(): static
    {
        return new static(mode: 'test', currency: 'USD', retries: 1, sandbox: true);
    }

    public static function production(): static
    {
        return new static(mode: 'live', currency: 'USD', retries: 3, sandbox: false);
    }

    // Optional: staging() and testing() default to development().
    // Override them only when their values genuinely differ.
}
```

### Fixed-value properties (enums)

When a property only ever holds one of a few values, type it as an enum. A typo becomes a parse error, and the valid set is documented by the type:

```php
enum PaymentMode: string
{
    case Live = 'live';
    case Sandbox = 'sandbox';
}

// in the settings class
public function __construct(
    public PaymentMode $mode,
) {}

public static function production(): static
{
    return new static(mode: PaymentMode::Live);
}
```

The enum defines which values are **possible**; the factories choose which one each environment **uses**. Never put per-environment values inside the enum — an enum has no factories, so anything configured there is invisible to `env-settings:show`, `env-settings:diff`, masking and local overrides.

`toArray()` unwraps enums (backed → its value, pure → its case name, including inside arrays), so JSON output keeps working (v1.3.1+). `env-settings:make` takes the type as written (`--properties="mode:PaymentMode"`) but has no default for it and adds no import — replace the `''` placeholders and add the `use` statement.

## Register

A settings class is inert until listed in `config/env-settings.php`:

```php
'register' => [
    \App\Settings\PaymentSettings::class,
],
```

## Read

All three resolve the same container singleton (resolved once per request):

```php
envSettings(PaymentSettings::class)->mode;   // preferred: typed helper, IDE autocomplete
app(PaymentSettings::class)->retries;        // container

public function __construct(private PaymentSettings $payment) {}   // injection
```

## Environment resolution

`APP_ENV` picks the static factory, in this order:

1. A method marked `#[Environment]` for the current `APP_ENV`
2. `environment_map` in the config, falling back to `APP_ENV` itself as a method name
3. `fallback_environment` (default `development`), then `development()`

Defaults without any attribute: `local`/`dev`/`develop` → `development()`, `staging`/`stage` → `staging()`, `production`/`prod` → `production()`, `testing`/`test` → `testing()`. Resolution uses `app()->environment()` at runtime, never `env()`, so it is fully `config:cache` safe.

### `#[Environment]` (v1.2+)

Declare which environments a factory serves on the method itself, instead of in `environment_map`. The method name no longer has to match the environment, one factory can serve several environments, and the mapping travels with the class:

```php
use HpWebDeveloper\LaravelEnvSettings\Attributes\Environment;

#[Environment('production', 'prod')]
#[Environment('demo')]
public static function production(): static { ... }

#[Environment('qa', 'uat')]
public static function qualityAssurance(): static { ... }
```

Repeatable, and names are matched case-sensitively. `development()` and `production()` are still abstract, so both must exist regardless. Classes without the attribute behave exactly as before. `env-settings:make` has no flag for this — add it by hand.

## Rules

- Never put API keys, passwords, or tokens in a settings class — they would be committed to git. Secrets stay in `.env`, read via `config()`.
- Never `new PaymentSettings(...)` or call `PaymentSettings::production()` directly in application code — that bypasses environment resolution and local overrides. Direct factory calls are for tests only.
- Don't read a settings value with `env()` or keep a parallel `.env` key for a value a settings class owns.

## Inspect

```shell
php artisan env-settings:show                                    # all registered classes, resolved values
php artisan env-settings:diff "App\Settings\PaymentSettings" development production
```

Both commands print `********` for properties marked `#[Sensitive]` (v1.1+). Unmarked **string** properties whose names contain `key`, `secret`, `password`, or `token` are masked too, so older classes stay covered — but that fallback guesses both ways (it hides `monkey_api_url`, and misses `passphrase`, `credentials`, `bearer`), so mark the property when it matters:

```php
use HpWebDeveloper\LaravelEnvSettings\Attributes\Sensitive;

public function __construct(
    #[Sensitive] public string $passphrase,
) {}
```

Masking affects console output only — `toArray()` still returns real values. It is not a reason to put a secret in a settings class.

Both commands print an enum's value rather than the object (v1.3.1+), and nested settings objects as `[nested: FQCN]`.

## Advanced

For per-developer local overrides, composing a root settings object, custom `--path`/`--namespace`, and testing patterns, read [references/advanced.md](references/advanced.md).
