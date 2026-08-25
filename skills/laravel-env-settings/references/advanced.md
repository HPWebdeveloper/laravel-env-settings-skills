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

## Notes

- `env-settings:diff` with no arguments prompts interactively for the class and environments.
- `env-settings:show` masks properties whose names contain `key`, `secret`, `password`, or `token` — but do not rely on this: those values should not be in a settings class at all.
- The `environment_map` in `config/env-settings.php` can remap custom `APP_ENV` values to factory methods.
