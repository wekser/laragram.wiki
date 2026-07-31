# Configuration

After publishing, the config file is at `config/laragram.php`.

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `LARAGRAM_BOT_TOKEN` | — | Bot token from @BotFather |
| `LARAGRAM_BOT_USERNAME` | `null` | Bot @username without `@`; strips the `@botusername` suffix Telegram appends to commands in groups |
| `LARAGRAM_WEBHOOK_PREFIX` | `laragram` | First URL segment of the webhook |
| `LARAGRAM_WEBHOOK_SECRET` | `null` | Secret token sent in `X-Telegram-Bot-Api-Secret-Token` header |
| `LARAGRAM_VERIFY_SECRET` | `true` | Enable/disable secret token verification |
| `LARAGRAM_AUTH_DRIVER` | `database` | Auth driver: `database` or `array` |
| `LARAGRAM_RATE_MAX_ATTEMPTS` | `60` | Requests per window per user |
| `LARAGRAM_RATE_DECAY_SECONDS` | `60` | Rate-limit window in seconds |
| `LARAGRAM_QUEUE_ENABLED` | `false` | Offload update processing to a queue worker |
| `LARAGRAM_QUEUE_CONNECTION` | `null` | Queue connection (`null` = default; use Redis in prod) |
| `LARAGRAM_QUEUE_NAME` | `default` | Queue name workers should consume |
| `LARAGRAM_QUEUE_RATE_LIMIT` | `25` | Max update jobs/sec across all workers |
| `LARAGRAM_BROADCAST_CHUNK_SIZE` | `500` | Recipients loaded per `chunkById` batch when broadcasting |
| `LARAGRAM_BROADCAST_SYNC_DELAY_MS` | `40` | Pause between sends on the synchronous broadcast path |
| `LARAGRAM_BROADCAST_DEACTIVATE_UNREACHABLE` | `true` | Mark a user inactive on a terminal send error |
| `LARAGRAM_BROADCAST_WEB_SYNC_LIMIT` | `200` | Max recipients the admin panel sends to synchronously (queue off) |
| `LARAGRAM_PAYMENT_PROVIDER_TOKEN` | `''` | Fiat payment provider token from @BotFather (Stars need none) |
| `LARAGRAM_PAYMENT_CURRENCY` | `USD` | Fallback ISO 4217 currency for fiat invoices |
| `LARAGRAM_PAYMENTS_STORE` | `false` | Persist completed payments to `laragram_payments` |
| `LARAGRAM_DOWNLOADS_DISK` | `local` | Default Storage disk for saving incoming files |
| `LARAGRAM_DOWNLOADS_MAX_SIZE` | `20971520` | Max downloaded file size in bytes (0 = unlimited) |
| `LARAGRAM_DOWNLOADS_TIMEOUT` | `30` | Download HTTP timeout, seconds |
| `LARAGRAM_ADMIN_ENABLED` | `true` | Enable the bundled web admin panel |
| `LARAGRAM_ADMIN_PATH` | `laragram/admin` | URL prefix the admin panel mounts on |

## Full config reference

```php
return [
    'auth' => [
        'driver'  => env('LARAGRAM_AUTH_DRIVER', 'database'),  // 'database' or 'array'
        'session' => [
            'lifetime' => 10080,          // session TTL in minutes (default 7 days)
            'model'    => \Wekser\Laragram\Models\Session::class,
            'table'    => 'laragram_sessions',
        ],
        'user' => [
            'model' => \Wekser\Laragram\Models\User::class,
            'table' => 'laragram_users',
        ],
    ],

    'bot' => [
        'languages' => ['en'],            // supported locales
    ],

    'queue' => [
        'enabled'    => env('LARAGRAM_QUEUE_ENABLED', false),
        'connection' => env('LARAGRAM_QUEUE_CONNECTION'),   // null = default connection
        'queue'      => env('LARAGRAM_QUEUE_NAME', 'default'),
        'rate_limit' => env('LARAGRAM_QUEUE_RATE_LIMIT', 25),
    ],

    'broadcast' => [
        'chunk_size'             => env('LARAGRAM_BROADCAST_CHUNK_SIZE', 500),
        'sync_delay_ms'          => env('LARAGRAM_BROADCAST_SYNC_DELAY_MS', 40),
        'deactivate_unreachable' => env('LARAGRAM_BROADCAST_DEACTIVATE_UNREACHABLE', true),
        'web_sync_limit'         => env('LARAGRAM_BROADCAST_WEB_SYNC_LIMIT', 200),  // admin panel, queue off
    ],

    'downloads' => [                          // incoming files — see Receiving Files
        'disk'     => env('LARAGRAM_DOWNLOADS_DISK', 'local'),
        'max_size' => env('LARAGRAM_DOWNLOADS_MAX_SIZE', 20 * 1024 * 1024),
        'timeout'  => env('LARAGRAM_DOWNLOADS_TIMEOUT', 30),
    ],

    'payments' => [                           // see Payments
        'provider_token' => env('LARAGRAM_PAYMENT_PROVIDER_TOKEN', ''),   // fiat only
        'currency'       => env('LARAGRAM_PAYMENT_CURRENCY', 'USD'),      // fiat fallback
        'store'          => env('LARAGRAM_PAYMENTS_STORE', false),        // payment history
        'table'          => 'laragram_payments',
    ],

    'admin' => [                              // see Admin Panel
        'enabled'    => env('LARAGRAM_ADMIN_ENABLED', true),
        'path'       => env('LARAGRAM_ADMIN_PATH', 'laragram/admin'),
        'middleware' => ['web'],
        'guard'      => 'laragram_admin',     // session guard the login page uses
        'model'      => \Wekser\Laragram\Models\Admin::class,
        'table'      => 'laragram_admins',
    ],

    'telegram' => [
        'token'    => env('LARAGRAM_BOT_TOKEN'),
        'username' => env('LARAGRAM_BOT_USERNAME'),
        'prefix'   => env('LARAGRAM_WEBHOOK_PREFIX', 'laragram'),
        'secret'   => env('LARAGRAM_WEBHOOK_SECRET'),
    ],

    'paths' => [
        'route'  => 'laragram/routes',    // routes/laragram/routes.php
        'views'  => 'laragram',           // resources/laragram/
        'scenes' => 'laragram/scenes',    // routes/laragram/scenes.php
    ],

    'scenes' => [
        'cancel_commands' => ['/cancel'], // abort any scene
        'global_commands' => [],          // commands that escape any scene and route normally
    ],

    'rate' => [
        'max_attempts'  => env('LARAGRAM_RATE_MAX_ATTEMPTS', 60),
        'decay_seconds' => env('LARAGRAM_RATE_DECAY_SECONDS', 60),
    ],

    'security' => [
        'verify_secret' => env('LARAGRAM_VERIFY_SECRET', true),
    ],
];
```

## Auth drivers

| Driver | Behaviour |
|---|---|
| `database` | Persists every user to `laragram_users`; stores session state in `laragram_sessions` |
| `array` | In-memory only — no DB calls; station is always `'start'` |

Only `'database'` and `'array'` are valid. Any other value throws `\InvalidArgumentException` at boot.

## Middleware stack

Every webhook request passes through (in order):

1. **`laragram.verify`** — validates `X-Telegram-Bot-Api-Secret-Token` header
2. **`laragram.auth`** — rejects bot senders (`is_bot = true`)
3. **`laragram.hook`** — deduplicates updates by `update_id` (database driver only)
4. **`laragram.throttle`** — per-user rate limiting (falls back to IP)

### Secret token verification behaviour

| Condition | HTTP response |
|---|---|
| `verify_secret = false` | Skipped entirely |
| `verify_secret = true`, secret not set in `.env` | **500** — misconfiguration, logged as `error` |
| `verify_secret = true`, wrong token in header | **401** — logged as `warning` |
| `verify_secret = true`, correct token | Passes through |

> If `LARAGRAM_VERIFY_SECRET=true` but `LARAGRAM_WEBHOOK_SECRET` is empty, **all webhook requests will return 500**. Set the secret or disable verification during local development.

## Scenes

`paths.scenes` is the filename (under `routes/`, no extension, no path separators) where multi-step [Scenes](Scenes) are defined. `scenes.cancel_commands` lists the commands that abort any scene by default, and `scenes.global_commands` (empty by default) lists commands that escape any scene and are then handled by the normal router. Scenes require the `database` auth driver.

## Processing updates on a queue

For high-traffic bots, set `LARAGRAM_QUEUE_ENABLED=true` to process updates on a queue worker instead of inside the webhook request. See the dedicated [Queue](Queue) page for the full picture.

## Development without a public URL

Use long-polling instead of a webhook:

```bash
php artisan laragram:poll
```
