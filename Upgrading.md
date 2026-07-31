# Upgrading from 1.x to 2.0

2.0 is a rewrite. The concepts you already know — events, stations, `contains` patterns, view
directories — are unchanged, but nearly every class moved, and the way a reply reaches Telegram is
different. Budget an afternoon for a mid-sized bot, and read the [changelog](https://github.com/wekser/laragram/blob/master/CHANGELOG.md)
alongside this page.

Order of operations:

1. [Raise the platform floor](#1-platform-requirements)
2. [Republish and merge the config](#2-config-file)
3. [Rename the classes and methods you call](#3-renamed-classes-and-methods)
4. [Migrate the database](#4-database-migration)
5. [Re-check behaviour that changed silently](#5-behaviour-changes)

## 1. Platform requirements

| | 1.x | 2.0 |
|---|---|---|
| PHP | ^8.0 | **^8.3** |
| Laravel | ^8 – ^12 | **^12 \| ^13** |
| Lumen | supported | **removed** |

```bash
composer require wekser/laragram:^2.0
```

## 2. Config file

The published config was renamed `config/config.php` → **`config/laragram.php`**, and gained whole
sections (`queue`, `scenes`, `payments`, `downloads`, `broadcast`, `admin`). The install command
never overwrites an existing file, so publish a fresh copy and merge your values into it:

```bash
php artisan laragram:install --force   # rewrites config/laragram.php from the 2.0 stub
```

New `.env` variables worth setting immediately:

```env
LARAGRAM_BOT_USERNAME=YourBot   # strips the @mention Telegram appends to group commands
LARAGRAM_WEBHOOK_SECRET=...     # now enforced: an empty secret fails the webhook with HTTP 500
```

See [Configuration](Configuration) for the full key reference.

## 3. Renamed classes and methods

| 1.x | 2.0 |
|---|---|
| `BotRouteCollection` | `Routing\RouteCollection` |
| `BotRouter` | `Routing\Router` |
| `Support\FormRequest` (`setRequest()`) | `Http\RequestTransformer` (`build()`) |
| `Support\FormResponse` | `Http\ResponseTransformer` |
| `Exceptions\BotException` | `Exceptions\ExceptionHandler` — a **static utility**, not an exception class |
| `BotResponse::user()` | `BotResponse::setUser()` |
| `BotClient::sendMessage()` · `getUserStatus()` · `isUserActive()` | `Services\TelegramErrorHandler` |
| `config/config.php` | `config/laragram.php` |

`src/Examples/` was removed (it was autoloaded as package code). Run `php artisan laragram:publish`
if you want a runnable demo bot to crib from.

**Route files moved** to `routes/laragram/routes.php`, with scenes alongside them in
`routes/laragram/scenes.php`. Either move your file or point `paths.route` at the old location —
`Support\RouteFile` accepts a subdirectory but rejects `..`, backslashes, and absolute paths.

## 4. Database migration

Both tables gained columns. Fresh installs get them from `laragram:install`; an existing app needs
its own migration. **This is not optional** — without `thread_id` the session upsert fails on every
update.

```php
use Illuminate\Support\Facades\DB;

Schema::table('laragram_users', function (Blueprint $table) {
    $table->string('role')->default('user')->after('settings')->index();
    $table->boolean('is_active')->default(true)->after('role')->index();
    $table->timestamp('deactivated_at')->nullable()->after('is_active');
});

Schema::table('laragram_sessions', function (Blueprint $table) {
    $table->bigInteger('chat_id')->nullable()->after('user_id');
    $table->unsignedBigInteger('thread_id')->default(0)->after('chat_id');
});

// Every existing row is a private chat, where the chat *is* the user.
DB::table('laragram_sessions')
    ->join('laragram_users', 'laragram_users.id', '=', 'laragram_sessions.user_id')
    ->update(['laragram_sessions.chat_id' => DB::raw('laragram_users.uid')]);

Schema::table('laragram_sessions', function (Blueprint $table) {
    $table->unique(['user_id', 'chat_id', 'thread_id']);
    $table->index(['user_id', 'chat_id', 'thread_id', 'last_activity']);
});
```

- **`thread_id` is `NOT NULL DEFAULT 0`** (`0` = no topic: every private chat, every non-forum group,
  and a forum's General topic). It cannot be nullable, because SQL treats `NULL`s as distinct — which
  would defeat the `(user_id, chat_id, thread_id)` unique key the upsert is keyed on.
- **Widen `laragram_users.uid`** to `unsignedBigInteger` if you are still on the 1.x `integer` column.
  Telegram user ids have outgrown 32 bits.
- **Optional tables.** The [admin panel](Admin-Panel) needs `laragram_admins` (scaffolded by
  `laragram:install`); [payment history](Payments) needs `laragram_payments`, published separately
  with `php artisan vendor:publish --tag=laragram-migrations`.

## 5. Behaviour changes

**Replies are outbound API calls now.** In 1.x a response rode back in the webhook's HTTP body. In
2.0 the webhook always answers `200 OK` with an empty body, and every message is sent as its own
`BotAPI` call through `Http\ResponseDispatcher`. Each message costs one extra round-trip; in exchange
there is a single delivery path that also powers `laragram:poll`, [queue offload](Queue), and
[multiple messages per update](BotResponse#multiple-messages). If you had code inspecting the
webhook's JSON response, it has nothing to read.

**`BotAPI` lost its ~40 hand-written wrappers** in favour of a `__call()` proxy, so every Telegram
method now works — including ones added after this release. Calls look the same; only the internals
changed. On failure `BotClient` **throws** a typed exception rather than returning an error array, so
direct callers need `try/catch` — see [BotAPI](BotAPI) and [Exception Handling](Exception-Handling).

**`User::isActive()` reads the `is_active` column**, not `settings.active`. All three auth paths in
1.x wrote a redundant `active` key into settings that masked the column; 2.0 writes only `language`.

**Content methods on `BotResponse` clone.** `text()`, `view()`, `photo()`, `answer()`, `edit()` and
friends each return a **fresh** instance, so several can be collected into an array for a
multi-message reply even when built through the shared facade. Modifiers (`keyboard()`, `redirect()`,
`setUser()`, `thread()`, `noPreview()`) still mutate and return the same instance.

**Stricter validation, by design.** These used to fail silently and now throw early:

- an unknown `parse_mode` passed to `text()` / `view()` / a media method → `\InvalidArgumentException`
- `keyboard()`, `thread()` or `noPreview()` called before a content method → `\LogicException`
- a view whose `text.php` or media component renders empty, or that produces no content at all → `\LogicException`
- an auth driver other than `database` / `array` → `\InvalidArgumentException` at boot
- an empty configured webhook secret while `security.verify_secret` is on → HTTP 500

**Escaping moved to the point of use.** Only `{{ }}` interpolations in a view are escaped; static
template text and `{!! !!}` output are emitted verbatim, and the default parse mode is now `HTML`.
Values substituted into a translation are **not** escaped by `__()` — do it at the call site:
`{!! __('order.placed', ['address' => e($address)]) !!}`. See [Views](Views).

## What you get for the trouble

Worth wiring up once you are running: [scenes](Scenes) instead of hand-rolled station chains,
[group chats and forum topics](Group-Chats-and-Topics), [payments](Payments),
[inline mode](Inline-Mode), [broadcasting](Broadcasting), the [admin panel](Admin-Panel),
[queue offload](Queue), and the [testing trait](Testing).
