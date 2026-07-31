# Broadcasting (Mass Messaging)

Push a single message to your whole user base at once — announcements, promos, downtime notices — with the `BotBroadcast` facade or the `laragram:broadcast` command.

Unlike a normal reply, a broadcast has **no incoming update**: it iterates over the persisted users, renders the message for each recipient, and sends it directly via the Bot API.

> **Requires the `database` auth driver.** There are no persisted users under the `array` driver, so both the facade and the command are no-ops / guarded there.

## Quick start

```php
use Wekser\Laragram\Facades\BotBroadcast;

// Raw text to every active user
BotBroadcast::text('We are back online!')->send();

// A view, rendered per recipient (in their own language, with $user in scope)
BotBroadcast::view('news.release', ['version' => '2.0'])
    ->role(['admin', 'moderator'])     // optional: restrict to these roles
    ->includeInactive()                // optional: also reach deactivated users
    ->query(fn ($q) => $q->where('created_at', '>', now()->subMonth()))  // arbitrary extra constraint
    ->send();

// A fully-composed BotResponse — formatting + keyboard + media
use Wekser\Laragram\Facades\BotResponse;
use Wekser\Laragram\Telegram\Keyboards\InlineKeyboard;

BotBroadcast::message(
    BotResponse::photo($fileId, 'Launch day!')
        ->keyboard(InlineKeyboard::make()->href('Read more', 'https://example.com')->toArray())
)->send();
```

`BotBroadcast` is aliased to the container binding `laragram.broadcast` (`Broadcasting\Broadcaster`). Note it is **not** registered as a short class alias like `BotRoute` / `BotResponse` — reach it via the facade `Wekser\Laragram\Facades\BotBroadcast` or `app('laragram.broadcast')`.

## Choosing the content method

All three entry methods can carry **full formatting, inline/reply keyboards, and media** — they differ in how the content is composed and when it is rendered:

| Method | Content | Rendered |
|---|---|---|
| `text(string $text, ?string $format = 'HTML')` | a plain string (keyboards/media not attachable) | once |
| `view(string $name, array $data = [])` | an on-disk [view directory](Views) — buttons/media come from its component files | **per recipient** (localized; `$user` and `__('…')` work in scope) |
| `message(BotResponse $response)` | a fully-composed `BotResponse` built inline (`photo()->keyboard()`, `text()->keyboard()`, …) | once, at compose time |

- Use **`view()`** for a reusable, translated message — every recipient gets it in their own language.
- Use **`message()`** for an ad-hoc rich message (keyboard/media assembled in code). It captures the already-built `BotResponse::$contents` (a plain, queue-safe array), so it survives the [encrypted queue](Queue). Because it is rendered once, it is **not** re-localized per recipient. Passing an empty `BotResponse` (no content method called) throws `\InvalidArgumentException`.

## Building the audience

`Broadcaster::text()`, `view()`, and `message()` each return a **fresh** `PendingBroadcast` (clone-on-entry, like `BotResponse`), so the shared singleton never leaks recipient filters between broadcasts. Chain filters, then `send()`:

| Method | Effect |
|---|---|
| `->role(string\|array $roles)` | Restrict to users whose `role` is in the given list (`whereIn`) |
| `->includeInactive()` | Also include deactivated users (default: active only) |
| `->query(fn ($q) => …)` | Apply an arbitrary extra query constraint to the recipient query |
| `->count()` | Return the recipient count without sending (used by `--dry-run`) |
| `->send()` | Deliver — returns a `BroadcastResult` |

## Per-recipient rendering

The content is stored as a **serializable spec** (`['type' => 'view'|'text'|'payload', …]`) and rendered by `Broadcasting\BroadcastRenderer`. For a `view` / `text` spec it renders **per recipient**:

1. sets the translator locale from that user's `settings['language']` (mirroring `Laragram::bootstrap()`), so a `view()` broadcast localizes to each recipient;
2. builds a `BotResponse` with `setUser($recipient)` (so `$user` is in scope inside the view);
3. injects `chat_id = $user->uid` (a broadcast has no incoming update, so nothing else sets it).

This means a `view()` broadcast can use `{{ $user->first_name }}` and `__('…')` just like a normal reply, and every recipient gets it in their own language.

A `payload` spec (from `message()`) is a pre-built `BotResponse::$contents` array — it is returned **verbatim** (no re-render, so no per-recipient localization) with only `chat_id = $user->uid` injected.

## Delivery

`PendingBroadcast::send()` iterates recipients with `chunkById(config('laragram.broadcast.chunk_size'))` and returns a `Broadcasting\BroadcastResult`.

- **Queue enabled** (`LARAGRAM_QUEUE_ENABLED=true`) — dispatches one `Jobs\SendBroadcastMessage` per recipient onto the configured connection/queue, throttled by the same `laragram` rate limiter as incoming updates. The result reports `queued`. See [Queue](Queue).
- **Queue disabled** (default) — sends synchronously, pausing `config('laragram.broadcast.sync_delay_ms')` between sends (default 40 ms ≈ 25/sec, just under Telegram's ~30 msg/sec limit). The result reports `total` / `sent` / `failed`.

```php
$result = BotBroadcast::text('Hi!')->send();
$result->total;   // recipients matched
$result->sent;    // delivered (sync path)
$result->failed;  // errored (sync path)
$result->queued;  // dispatched jobs (queue path)
```

## Auto-deactivation of unreachable users

The first time **any** send — a broadcast *or* a normal reply — fails with a terminal/unreachable error (`BotBlockedException` / `UserDeactivatedException` / `ChatNotFoundException`), the matching user is marked inactive via `User::deactivate()`, so future broadcasts skip them.

This is wired through the existing `Events\BotExceptionHandled` event (listener `Listeners\DeactivateUnreachableUser`), so it works everywhere errors funnel through `ExceptionHandler`. It is:

- gated by `config('laragram.broadcast.deactivate_unreachable')` (default `true`);
- a no-op under the `array` driver;
- exception-safe — it never breaks the swallow contract.

See [Exception Handling → Observability](Exception-Handling#observability-botexceptionhandled-event).

## The `laragram:broadcast` command

```bash
# Text to all active users
php artisan laragram:broadcast "We are back online!"

# Render a view per recipient
php artisan laragram:broadcast --view=news.release

# ...with template data
php artisan laragram:broadcast --view=news.release --data='{"version":"2.0"}'

# Admins only, just print the recipient count (no send)
php artisan laragram:broadcast "Admins only" --role=admin --dry-run
```

| Option | Effect |
|---|---|
| `{message?}` | The text to send (mutually exclusive with `--view`) |
| `--view=` | Render this view per recipient instead of raw text |
| `--data=` | JSON object of template data passed to `--view` (invalid JSON fails the command) |
| `--role=*` | Restrict to one or more roles (repeatable) |
| `--include-inactive` | Also reach deactivated users |
| `--dry-run` | Print the recipient count and exit without sending |
| `--no-confirm` | Skip the confirmation prompt |

> `message()` composes rich content in code, so it has no CLI equivalent — the command exposes `text` and `--view`. A `--view` already carries buttons/media from its component files.

Exactly one of `message` / `--view` is required. The command requires the `database` driver and confirms before sending unless `--no-confirm` is passed.

## Configuration

`.env`:

```env
LARAGRAM_BROADCAST_CHUNK_SIZE=500             # recipients loaded per chunkById batch
LARAGRAM_BROADCAST_SYNC_DELAY_MS=40           # pause between sends on the synchronous path (≈25/sec)
LARAGRAM_BROADCAST_DEACTIVATE_UNREACHABLE=true
```

| Key | Default | Purpose |
|---|---|---|
| `broadcast.chunk_size` | `500` | Recipients loaded per `chunkById` batch |
| `broadcast.sync_delay_ms` | `40` | Pause between sends on the synchronous path |
| `broadcast.deactivate_unreachable` | `true` | Mark a user inactive on a terminal send error |

## See also

- [Queue](Queue) — the queued delivery path and the shared `laragram` rate limiter
- [Exception Handling](Exception-Handling) — the `BotExceptionHandled` observability event that drives auto-deactivation
- [Authentication & User Model](Authentication) — `User::deactivate()`, roles, and the `is_active` scope
- [Views](Views) — how a `view()` broadcast is rendered per recipient
