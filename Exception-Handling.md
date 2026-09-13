# Exception Handling

## ExceptionHandler

`Wekser\Laragram\Exceptions\ExceptionHandler` is a **static utility class** — not an exception itself. It is called inside `Laragram::run()`:

```php
try {
    $this->output = (new Router($this->station))->dispatch(...);
} catch (\Throwable $e) {
    ExceptionHandler::handle($e);
}
```

`handle()` only **logs** — it does not send an HTTP response. When output is empty after an exception, `Laragram::back()` returns `response('OK', 200)` automatically.

## Silent exceptions (not logged)

| Exception | Cause |
|---|---|
| `AuthenticationException` | Bot sender rejected by `CheckAuth` middleware |
| `BotBlockedException` | User has blocked the bot |
| `UserDeactivatedException` | User is deactivated (`is_active = false`) |
| `ChatNotFoundException` | Chat no longer exists |

All other `\Throwable` instances are logged via `app('log')->error()`.

### Benign outcomes (not logged, not terminal)

| Exception | Cause |
|---|---|
| `MessageNotModifiedException` | An `edit()` would leave the message exactly as it is — typically a double-tapped inline button or a "refresh" that found nothing new |

Telegram answers such an edit with `400 Bad Request: message is not modified`. The message is already in the requested state, so it is silenced from the log — but the user is reachable, so it is **not** terminal: the rest of the batch is still delivered and the user is never deactivated. `ExceptionHandler::isIgnorable()` identifies it.

The four user-unreachable exceptions above are also treated as **terminal** during multi-message delivery (`ExceptionHandler::isTerminal()`): when one is thrown while sending a batch of messages, `Http\ResponseDispatcher` stops and skips the remaining messages — there is no point delivering to a user who cannot receive them. Any other error is logged and delivery continues with the next message. See [Controllers → Returning multiple messages](Controllers#returning-multiple-messages).

## Observability (`BotExceptionHandled` event)

Because `handle()` swallows everything (and silences the four exceptions above), silently-handled failures never reach Laravel's `failed_jobs` table — they would otherwise be invisible. So `handle()` fires `Wekser\Laragram\Events\BotExceptionHandled` for **every** handled throwable, including the silenced user-unreachable ones:

```php
use Illuminate\Support\Facades\Event;
use Wekser\Laragram\Events\BotExceptionHandled;

Event::listen(function (BotExceptionHandled $e) {
    $e->exception;   // the handled \Throwable
    $e->reportable;  // bool — was it logged (true) or silenced (false)?
    $e->terminal;    // bool — does it mean the user is unreachable?

    if ($e->terminal) {
        // product metric: e.g. count users who blocked the bot
    }

    // push $e->exception to Sentry / StatsD / Horizon tags…
});
```

- `$reportable` mirrors `ExceptionHandler::shouldReport()` — `false` for the four silent exceptions and for benign outcomes.
- `$terminal` mirrors `ExceptionHandler::isTerminal()` — `true` when the user cannot receive messages. A benign outcome (`MessageNotModifiedException`) is neither reportable nor terminal.
- Listening is optional — with no listener bound this is a near-zero-cost no-op.
- Dispatch is guarded: a faulty listener can never re-throw out of `handle()` and break the swallow contract.

## Transport failures (`TransportException`)

A call that never reached Telegram — DNS, TCP connect, TLS handshake, timeout,
dropped connection — raises `Exceptions\TransportException` once `BotClient` has
exhausted its retries. It extends `ClientResponseInvalidException`, so existing
catch blocks keep working; the exception code is the cURL error number and
`$e->attempts` is how many attempts were made.

It is **reportable** (always logged) and **not terminal** — the user is perfectly
reachable, the network is not — so it never triggers broadcast auto-deactivation.

`ExceptionHandler::isTransport()` identifies it. `ResponseDispatcher` treats it
like a terminal error for one purpose only: it stops the remaining messages in
the batch, because each would burn another connect timeout on the same dead path.

See [Configuration → Outgoing API transport](Configuration#outgoing-api-transport)
for the retry rules and for what to do about `cURL error: SSL connection timeout`.

## Typed exceptions from Telegram API errors

`TelegramErrorHandler::handleError()` maps Telegram API error responses to typed exceptions:

```php
use Wekser\Laragram\Services\TelegramErrorHandler;

TelegramErrorHandler::handleError($errorArray);
```

### Checking user status before sending

```php
use Wekser\Laragram\Services\TelegramErrorHandler;

$handler = new TelegramErrorHandler();

// Returns false when the user is explicitly deactivated in the DB.
// Returns true when the user is unknown (allow send — Telegram will notify on block).
$canSend = $handler->validateUserBeforeSend(int $userId);

// Returns a status array: user_id, exists, is_active, deactivated_at
$status = $handler->getUserStatus(int $userId);
```

## TelegramErrorCode enum

`Wekser\Laragram\Enums\TelegramErrorCode` is an int-backed enum covering HTTP error codes 400–504:

```php
use Wekser\Laragram\Enums\TelegramErrorCode;

$code = TelegramErrorCode::from(403);
$code->getDescription();           // human-readable description
$code->getRecommendedAction();     // what your bot should do
$code->requiresUserDeactivation(); // bool — should the user be deactivated?
```
