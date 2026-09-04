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
- `--namespace="Acme\Billing\Settings"` — used exactly as provided

A generated class only autoloads if its namespace matches where the file was written. The namespace is resolved in this order:

1. `--namespace`, when given
2. Derived from `--path`, when that directory sits under the application root — the root namespace is read from the app's own PSR-4 mapping, so a renamed app root maps correctly
3. `config('env-settings.class_namespace')` (default `App\Settings`)

A path outside the application root has no PSR-4 mapping to read, so it falls back to the configured default **and warns**. Pass `--namespace` in that case — otherwise the file lands with a namespace that does not match its location.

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
- A marked property is masked whatever its type or value. The name-based fallback applies only to **non-empty string** properties; an empty rendered value is never masked.
- `diff` still compares the real values before masking, so a sensitive property can be reported as differing without revealing either value.
- Display only — `toArray()` returns real values, so serialising settings keeps working.
- Anti-pattern: treating `#[Sensitive]` as permission to put a secret in a settings class. It is a safety net for console output, not storage — the value is still committed to git.

## Enum-valued properties (v1.3.1+)

Enum properties always resolved; v1.3.1 fixed how they are serialised and displayed.

- `toArray()` normalises recursively: nested `EnvironmentSettings` → its `toArray()`, `BackedEnum` → `->value`, `UnitEnum` (pure) → `->name`, and arrays are mapped item by item.
- Why it matters: a backed enum survives `json_encode`, but a **pure** enum has no default serialisation, so a single such property previously turned the whole encoded payload into `false` with no exception to point at the cause. This is what makes `response()->json($settings->toArray())` safe.
- `env-settings:show` and `env-settings:diff` print the enum's value (backed) or case name (pure). Before v1.3.1 they printed `[object: App\Settings\PaymentMode]`.
- Masking interaction: the name-based fallback only inspects **non-empty string** values, so an enum property is never caught by it. An enum holding something sensitive must be marked `#[Sensitive]` explicitly.
- The generator is unchanged — `defaultForType()` has no enum case, so it seeds `''`, and `buildStub()` imports only `EnvironmentSettings` (plus `Sensitive` when used). Fix both by hand after generating.

## `env-settings:make --sensitive` (v1.3+)

```shell
php artisan env-settings:make VaultSettings \
    --properties="endpoint:string,passphrase:string" --sensitive=passphrase
```

- Comma-separated property names; each is generated with `#[Sensitive]`, and the import is added only when used.
- Every name must match a generated property. An unknown name **fails the command** and lists the known properties — a typo that silently marked nothing would leave a value unmasked while the developer believed otherwise.
- No equivalent flag exists for `#[Environment]`, by design: encoding method-to-environment pairs in CLI syntax would be more cryptic than the attribute it generates. Add it by hand.

## Notes

- `env-settings:diff` with no arguments prompts interactively for the class and environments.
- The `environment_map` in `config/env-settings.php` can remap custom `APP_ENV` values to factory methods.
