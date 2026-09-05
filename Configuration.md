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
| `LARAGRAM_API_TIMEOUT` | `30` | Total cURL budget for one API call, seconds (1–300) |
| `LARAGRAM_API_CONNECT_TIMEOUT` | `10` | Budget for DNS + TCP + TLS handshake alone, seconds (1–300) |
| `LARAGRAM_API_RETRIES` | `2` | Extra attempts after a network-level failure (0–5) |
| `LARAGRAM_API_RETRY_DELAY` | `300` | Base pause between retries in ms; doubles each attempt (0–10000) |
| `LARAGRAM_API_IP_VERSION` | `null` | Pin outgoing calls to IP version `4` or `6` (`null` = automatic) |
| `LARAGRAM_API_PROXY` | `null` | Proxy for outgoing API calls (`CURLOPT_PROXY` syntax) |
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

        // Transport tuning for every outgoing call to api.telegram.org
        'timeout'         => env('LARAGRAM_API_TIMEOUT', 30),
        'connect_timeout' => env('LARAGRAM_API_CONNECT_TIMEOUT', 10),
        'retries'         => env('LARAGRAM_API_RETRIES', 2),
        'retry_delay'     => env('LARAGRAM_API_RETRY_DELAY', 300),
        'ip_version'      => env('LARAGRAM_API_IP_VERSION'),
        'proxy'           => env('LARAGRAM_API_PROXY'),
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

## Outgoing API transport

Every call to `api.telegram.org` goes through `BotClient`, tuned by the six
`telegram.*` keys above.

### Retries

A call that fails **before it reaches Telegram** — DNS, TCP connect, TLS
handshake, or a timeout during the handshake — is retried `retries` times with an
exponential pause (`retry_delay`, doubled per attempt and jittered down by up to
half so many workers don't retry in lockstep). Telegram **API** errors
(`ok: false`) are never retried: they are deterministic, and repeating one only
wastes a round-trip.

Telegram has no idempotency key, so a blind retry of `sendMessage` could deliver
the same message twice. `BotClient` therefore only repeats an attempt when the
request body demonstrably never left the machine: connect-phase failures always
qualify, and a timeout qualifies only when cURL never got past the handshake. A
call that timed out *after* the request was sent — or a connection dropped
mid-flight — is reported, not repeated.

**Budget for the worst case.** A call that never connects costs
`(retries + 1) x connect_timeout` **plus** the back-off between the attempts,
which is `retry_delay x (2^retries - 1)` at worst — about 31s with the defaults,
but 370s at `retries = 5` with `retry_delay = 10000`. If you raise any of them,
also raise the queue jobs' `$timeout`: `Jobs\ProcessTelegramUpdate` (60s, keeping
its `OVERLAP_LOCK_TTL` — 90s — above it) and `Jobs\SendBroadcastMessage` (60s).
A job killed by its own timeout dies on a signal, outside the `try/catch` that
normally swallows failures, and since both jobs set `$tries = 0` it is never
failed — just re-reserved and killed again. A `connect_timeout` larger than
`timeout` is clamped down, so it can never turn each attempt into a full-timeout
wait.

**Valid ranges.** `timeout` and `connect_timeout` are `1..300` (seconds),
`retries` `0..5`, `retry_delay` `0..10000` (milliseconds), `ip_version` `4`, `6`
or `null`. A value outside its range throws when the `laragram.api` binding is
resolved — that is on the first outgoing call, not at boot, so it surfaces as a
**500 from the webhook** (which Telegram then redelivers in a loop) rather than a
startup error. Check them at deploy time.

When the retries are exhausted, a `TransportException` is thrown. It extends
`ClientResponseInvalidException`, so existing catch blocks keep working, and it
carries the cURL error number as its code plus the number of attempts made:

```php
use Wekser\Laragram\Exceptions\TransportException;

try {
    BotAPI::sendMessage(['chat_id' => $uid, 'text' => 'Hi']);
} catch (TransportException $e) {
    // $e->getCode()  → cURL errno, e.g. 28 (timeout)
    // $e->attempts   → how many attempts were made
}
```

During normal delivery you never catch this yourself: `ResponseDispatcher` logs
it and **stops the rest of the batch** — with the network down, every remaining
message would just burn another connect timeout, and a webhook that keeps its
HTTP worker busy long enough gets the update redelivered by Telegram.

### `cURL error: SSL connection timeout`

This is cURL errno **28** raised during the TLS handshake — the connection to
Telegram was opened but never secured within `connect_timeout`. It is a network
problem on the server, not a bot bug. In order of likelihood:

1. **Broken IPv6 routing.** cURL picks the AAAA record, connects, and stalls.
   Confirm with `curl -4 -o /dev/null -w '%{time_appconnect}\n' https://api.telegram.org/`
   against the same command without `-4`; if `-4` is healthy, set
   `LARAGRAM_API_IP_VERSION=4`.
2. **The hosting's path to Telegram is blocked or throttled.** Set
   `LARAGRAM_API_PROXY` to a proxy that can reach `api.telegram.org`.
3. **A transient blip.** The default `retries=2` absorbs it; nothing to do.

### Upgrading an existing install

`mergeConfigFrom()` merges only at the **top** level. An app that published
`config/laragram.php` before these keys existed replaces the whole `telegram`
block, so none of them reach the package. `BotClient`'s own defaults match the
documented ones (`retries = 2`, `retry_delay = 300`, `timeout = 30`,
`connect_timeout = 10`), so you still get retries — but to set `ip_version` or
`proxy` you must add the keys to your published config by hand (or re-publish
with `--force` and re-apply your edits).

A blank value counts as unset: `LARAGRAM_API_TIMEOUT=` in `.env` yields an empty
string, and the client keeps its default rather than rejecting it.

### Long polling

`laragram:poll` raises the client timeout to cover the long-poll window. A
long-poll that returns nothing is a timeout *after* the request was sent, so the
idempotency guard leaves it alone — polling is not affected by the retry config.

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
