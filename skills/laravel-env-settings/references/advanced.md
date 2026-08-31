# Laravel Env Settings — Advanced

## Local developer overrides

Per-developer values without touching committed code:

1. Set `ENV_SETTINGS_OVERRIDE=true` in `.env`
2. Create `app/Settings/Overrides/PaymentSettings.php` extending the base class, overriding only the factories you need
3. Add `app/Settings/Overrides/` to `.gitignore`

`override_path` in `config/env-settings.php` is resolved at runtime: `null` → `app_path('Settings/Overrides')`, a relative value is resolved against `app_path()`, an absolute value is used as-is. Prefer `null` or a relative path — never call `app_path()` inside the config file, since `config:cache` would freeze the build machine's absolute path.

## Composing settings

When an app has many settings classes, compose a root object whose factories call the children's factories, then register only the root:

```php
class AppSettings extends EnvironmentSettings
{
    public function __construct(
        public AiSettings $ai,
        public PaymentSettings $payment,
    ) {}

    public static function development(): static
    {
        return new static(
            ai: AiSettings::development(),
            payment: PaymentSettings::development(),
        );
    }

    public static function production(): static
    {
        return new static(
            ai: AiSettings::production(),
            payment: PaymentSettings::production(),
        );
    }
}
```

Read nested values: `envSettings(AppSettings::class)->payment->mode`.

## `env-settings:make` options

- `--path=app/Modules/Billing/Settings` — the namespace is derived from the path (`App\Modules\Billing\Settings`)
- `--namespace="Acme\Billing\Settings"` — required when `--path` is outside `app/`, otherwise the class will not autoload

## Testing

```php
// Pin an exact instance for a test
$this->app->singleton(PaymentSettings::class, fn () => new PaymentSettings(
    mode: 'test', currency: 'USD', retries: 1, sandbox: true,
));

// Or assert a specific environment's values
$this->assertSame('live', PaymentSettings::production()->mode);
```

## `#[Environment]` details (v1.2+)

- `HpWebDeveloper\LaravelEnvSettings\Attributes\Environment`, targets methods, repeatable.
- A factory must be **both public and static** to be treated as an environment.
- Names are matched case-sensitively, as `APP_ENV` is.
- Declarations closest to the class win; where two methods claim the same environment, the first declared wins.
- The class hierarchy is walked, so a local override that redeclares a marked factory keeps its mapping. Only the mapping is inherited — the override's own values are still used.
- Attributes take precedence over `environment_map`, which still applies to any environment a class doesn't declare. Adding attributes to an existing class is backward compatible.

Full resolution order, including overrides:

1. If overrides are enabled and an override class exists, delegate to it
2. A method marked `#[Environment]` for the current `APP_ENV`
3. `environment_map[APP_ENV]`, else `APP_ENV` itself as a method name
4. `fallback_environment`, then `development()`

## `#[Sensitive]` details (v1.1+)

- `HpWebDeveloper\LaravelEnvSettings\Attributes\Sensitive`, targets properties and constructor parameters (use it on the promoted parameter).
- Masks values in both `env-settings:show` and `env-settings:diff`; the two share one rule.
- `diff` still compares the real values before masking, so a sensitive property can be reported as differing without revealing either value.
- Display only — `toArray()` returns real values, so serialising settings keeps working.

## Notes

- `env-settings:diff` with no arguments prompts interactively for the class and environments.
- The `environment_map` in `config/env-settings.php` can remap custom `APP_ENV` values to factory methods.
