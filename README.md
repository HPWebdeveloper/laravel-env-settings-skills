# Laravel Env Settings — Agent Skill

An [Agent Skill](https://skills.laravel.cloud) that teaches AI coding agents (Claude Code, Cursor, Codex, and others) how to install and use [hpwebdeveloper/laravel-env-settings](https://github.com/HPWebdeveloper/laravel-env-settings) — typed, environment-aware configuration classes for Laravel.

Once installed, your agent knows how to:

- Install the package and publish its config
- Decide what belongs in `.env` (secrets) vs. a typed settings class (non-secret, environment-varying values)
- Generate settings classes with `php artisan env-settings:make` and register them
- Read values via `envSettings()`, the container, or dependency injection
- Map environments to factories with the `#[Environment]` attribute and mask console output with `#[Sensitive]`
- Set up per-developer local overrides, compose a root settings object, and test settings

## Install the skill

With the [skills CLI](https://skills.sh) (works with Claude Code, Cursor, and more):

```shell
npx skills add HPWebdeveloper/laravel-env-settings-skills
```

Or with [Laravel Boost](https://github.com/laravel/boost):

```shell
php artisan boost:add-skill HPWebdeveloper/laravel-env-settings-skills
```

The skill activates automatically whenever your agent works on environment-specific Laravel configuration.

> **Note:** the package itself also ships this guidance as a Boost skill once installed. This repository exists so you can give your agent the knowledge *before* the package is in your project — including how to install it.

## About the package

Much of a mature `.env` file is configuration that varies by environment — not secrets. `laravel-env-settings` moves those values (API URLs, AI model names, payment modes, timeouts) into typed PHP classes committed to version control, so every environment's setup is explicit, reviewable, and IDE-friendly. Real secrets stay in `.env`.

- **Package:** [github.com/HPWebdeveloper/laravel-env-settings](https://github.com/HPWebdeveloper/laravel-env-settings)
- **Documentation:** [laravel-env-settings.hpweb.dev](https://laravel-env-settings.hpweb.dev/)
- **Live demo:** [laravel-env-settings.hpweb.dev/try-it](https://laravel-env-settings.hpweb.dev/try-it)

## License

[MIT](LICENSE)
