# ⚙️ Configuration: `boundly.php`

Everything in BOUNDLY can be customized. The configuration file `config/boundly.php` is the bridge between your domain and the infrastructure layer.

All values support `.env` overrides for clean environment separation.

---

## 🔝 `locale`
The default language for CLI output and system messages.

| Value | Default | Description |
|-------|---------|-------------|
| `'en'` | ✅ | English |
| `'es'` | | Spanish |

```dotenv
BOUNDLY_LOCALE=es
```

---

## 🌐 `api_prefix`
The URL segment for all auto-generated endpoints.

| Default | Description |
|---------|-------------|
| `'api'` | Generates routes like `/api/users`, `/api/posts`, etc. |

```dotenv
BOUNDLY_API_PREFIX=v1
```

---

## 📂 `paths`
Where BOUNDLY's discovery engine scans for your code.

| Key | Default | Description |
|-----|---------|-------------|
| `domain` | `base_path('Domain')` | Path scanned for `#[Entity]` attributes. |
| `application` | `base_path('Application')` | Path scanned for `#[Action]` attributes. |

---

## ⚡ `disable_cache`
Controls whether the framework uses the static metadata cache.

| Value | Behavior |
|-------|----------|
| `false` (default in production) | Reads from `bootstrap/cache/boundly.php` — zero overhead. |
| `true` (default in `local`) | Scans and reflects on every request — always fresh. |

```dotenv
# Force disable cache during development
BOUNDLY_DISABLE_CACHE=true
```

> ⚠️ **Note:** Run `php artisan core:cache` before deploying to production. The cache is automatically disabled on `APP_ENV=local`.

---

## 🛡️ `auth.default_guard`
The Laravel auth guard used by the `#[Authorize]` middleware when no explicit guard is specified.

| Default | Description |
|---------|-------------|
| `'sanctum'` | Works with Laravel Sanctum tokens out of the box. |

```dotenv
BOUNDLY_AUTH_GUARD=api
```

---

## 📄 `pagination`
Controls the default page size for the generic CRUD list endpoint.

| Key | Default | Description |
|-----|---------|-------------|
| `default_per_page` | `15` | Items returned when `per_page` is not specified. |
| `max_per_page` | `100` | Hard cap to prevent clients from requesting millions of rows. |

```dotenv
BOUNDLY_PER_PAGE=20
BOUNDLY_MAX_PER_PAGE=200
```

---

## 🧱 Full Configuration Example

```php
// config/boundly.php
return [
    'locale'        => env('BOUNDLY_LOCALE', 'en'),
    'api_prefix'    => env('BOUNDLY_API_PREFIX', 'api'),

    'paths' => [
        'domain'      => base_path('Domain'),
        'application' => base_path('Application'),
    ],

    'disable_cache' => env('BOUNDLY_DISABLE_CACHE', app()->environment('local')),

    'auth' => [
        'default_guard' => env('BOUNDLY_AUTH_GUARD', 'sanctum'),
    ],

    'pagination' => [
        'default_per_page' => env('BOUNDLY_PER_PAGE', 15),
        'max_per_page'     => env('BOUNDLY_MAX_PER_PAGE', 100),
    ],
];
```

---

## 🧪 Usage Tips

1. **Environment Aware**: All keys support `env()` — use `.env` to separate local, staging, and production configs.
2. **CLI Override**: `--lang` in any `core:*` command takes precedence over `locale`.
3. **Publish Config**: Run `php artisan vendor:publish --tag=boundly-config` to copy the default config to `config/boundly.php`.

---

**Next Step:** [[Roadmap]] 🚀
