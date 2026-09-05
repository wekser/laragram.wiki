# Queue (Scaling)

By default Laragram processes every update **synchronously**, inside the webhook request: it authenticates the sender, matches a route, runs your controller, and makes the outbound Bot API call(s) before answering Telegram. That outbound call is a network round-trip, so under bursts of concurrent users it ties up a PHP-FPM worker for the whole duration.

Enabling the queue moves that work off the web request: the webhook validates the update, dispatches a `ProcessTelegramUpdate` job, and answers `OK 200` **immediately**. The routing and the outbound calls then run on a queue worker.

> Disabled by default. When `LARAGRAM_QUEUE_ENABLED=false`, behaviour is fully synchronous and unchanged — you don't need a worker.

## Enable it

`.env`:

```env
LARAGRAM_QUEUE_ENABLED=true
LARAGRAM_QUEUE_CONNECTION=redis   # leave unset to use your default connection
LARAGRAM_QUEUE_NAME=default
LARAGRAM_QUEUE_RATE_LIMIT=25      # max update jobs/sec across all workers
```

Run a worker:

```bash
php artisan queue:work --queue=default
```

> **Use Redis in production.** The named rate limiter and the per-user lock both need a shared cache store to be accurate across multiple worker processes.

## What still runs in the webhook

Only the four cheap gates run synchronously, so what gets queued is always a clean update:

1. `laragram.verify` — secret-token check
2. `laragram.auth` — rejects bot senders
3. `laragram.hook` — deduplicates by `update_id` (database driver)
4. `laragram.throttle` — per-user rate limit

Everything after that — routing, session persistence, and message delivery — runs on the worker.

## How the job works

`Wekser\Laragram\Jobs\ProcessTelegramUpdate`:

- carries the raw update array (no live HTTP request exists on a worker);
- rebuilds an `Illuminate\Http\Request` from that payload and rebinds it as the current request;
- forgets the request-scoped `laragram.auth` / `laragram.response` singletons so they re-resolve against **this** update (important under long-running workers, which would otherwise reuse the first request's user);
- runs `Laragram::handle()` — the exact same pipeline used synchronously.

### Job middleware

| Middleware | Purpose |
|---|---|
| `WithoutOverlapping` | Serializes processing **per sender** (keyed by the Telegram user id, falling back to the unique `update_id` for senderless updates) so two updates from one user never run concurrently — avoiding races on the session/station. |
| `RateLimited('laragram')` | Caps **global** execution rate to stay under Telegram's ~30 msg/sec outbound limit. |

> **Ordering caveat:** `WithoutOverlapping` is mutual exclusion, **not** strict FIFO. With multiple workers, two updates from the same user can still be processed out of order. If a step-by-step station flow must never reorder, **run a single worker per queue**.

### Retries

The job sets `tries = 0` (retry forever). Both middleware apply back-pressure by *releasing* the job back onto the queue rather than throwing, so under the default `queue:work --tries=1` a throttled/overlapping update would be marked failed and dropped on its next reservation. Unlimited retries are safe here because `handle()` swallows every `Throwable` (no poison loop) and the back-pressure is self-clearing (the overlap lock expires, the limiter drains). A `timeout = 60` bounds a whole multi-message batch as a safety net, and the per-sender overlap lock is held for 90s — deliberately longer than that timeout, so it can never expire while the job is still running and let another worker race the same user's session.

## Privacy: encryption at rest

`ProcessTelegramUpdate` implements `ShouldBeEncrypted`. The payload carries user PII (names, username, message text), so Laravel encrypts it with the app key before it sits in Redis/the database queue and decrypts it on the worker.

> If you rotate `APP_KEY` while jobs are already enqueued, those in-flight jobs become undecryptable and fail on the worker. Drain the queue before rotating the key.

## Throughput

The named `laragram` limiter is registered as `Limit::perSecond(config('laragram.queue.rate_limit'))` (default 25). Leave some headroom under Telegram's ~30 msg/sec global limit. It needs a shared cache store (Redis) to be accurate across workers.

## Observability

Delivery failures on the worker are swallowed (logged, never rethrown), so they don't reach `failed_jobs`. Listen for the `BotExceptionHandled` event to surface them — see [Exception Handling → Observability](Exception-Handling#observability-botexceptionhandled-event).

## See also

- [Configuration](Configuration) — queue config keys and env vars
- [Exception Handling](Exception-Handling) — the `BotExceptionHandled` observability event
