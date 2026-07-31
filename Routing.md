# Routing

## Route file

Bot routes live in `routes/laragram/routes.php`. The injected `$collection` variable and the `BotRoute` facade are interchangeable — use whichever you prefer:

```php
use Wekser\Laragram\Facades\BotRoute;

// Using the facade
BotRoute::get('message')->contains('/start')->call([StartController::class, 'index']);

// Using the injected $collection variable (equivalent)
$collection->get('message')->contains('/start')->call([StartController::class, 'index']);
```

The route file is loaded **once per process** and cached in a static property on `Router`. This means zero extra I/O on subsequent requests (relevant for Octane and long-polling). In tests, call `Router::flushCache()` to reset between test cases.

## Basic route

```php
BotRoute::get('message')
    ->contains('/start')
    ->call([StartController::class, 'index']);
```

## Fluent DSL

```php
BotRoute::get(string $event, ?string $listener = null)  // Telegram update type
    ->from(string|array $station)                        // optional: required station(s)
    ->contains(string|array $pattern)                    // optional: content/command match
    ->role(string|array $roles)                          // optional: required role(s)
    ->chat(string ...$types)                             // optional: chat type(s) — inGroups() / inPrivate() are shortcuts
    ->thread(int ...$threadIds)                          // optional: forum topic(s)
    ->name(string $name)                                 // optional: route name (for route:list)
    ->call(array|callable $action);                      // controller or closure
```

## Supported event types

| Event | Default listener field |
|---|---|
| `message` | `text` |
| `edited_message` | `text` |
| `channel_post` | `text` |
| `edited_channel_post` | `text` |
| `callback_query` | `data` |
| `inline_query` | `query` |
| `chosen_inline_result` | `result_id` |
| `shipping_query` | `invoice_payload` |
| `pre_checkout_query` | `invoice_payload` |
| `poll` | `question` |
| `poll_answer` | `option_ids` |
| `my_chat_member` | `from` |
| `chat_member` | `from` |
| `chat_join_request` | `from` |
| `message_reaction` | `user` |
| `message_reaction_count` | `reactions` |

The listener field is the update field checked by `contains()`. You can override it:

```php
BotRoute::get('callback_query', 'game_short_name')
    ->contains('tetris')
    ->call([TetrisController::class, 'play']);

// A completed payment is a FIELD on a "message" update, not its own type —
// route it via the listener override (see the Payments page):
BotRoute::get('message', 'successful_payment')
    ->call([ShopController::class, 'paid']);

// Same trick matches media messages, which carry no text:
BotRoute::get('message', 'photo')->call([FileController::class, 'photo']);
```

## Pattern matching with `contains()`

```php
// Exact command
->contains('/start')

// Command with named parameters — accessible via $request->input('param')
->contains('/deposit {amount}')

// Multiple patterns (OR logic)
->contains(['/help', '/support'])

// Exact string (non-command)
->contains('yes')
```

Patterns starting with `/` are treated as commands. `{param}` placeholders extract positional arguments.

## Closures as handlers

```php
use Wekser\Laragram\BotRequest;
use Wekser\Laragram\BotResponse;

BotRoute::get('message')
    ->contains('/ping')
    ->call(function (BotRequest $request) {
        return (new BotResponse(config('laragram.paths.views')))->text('pong');
    });
```

The `chat()` and `thread()` constraints are covered on the
[Group Chats & Forum Topics](Group-Chats-and-Topics) page. Both default to empty,
which matches any chat type and any topic.

## Route groups

Share `from`, `roles`, `chatTypes`, and `threads` constraints across multiple routes:

```php
BotRoute::group(function ($c) {
    $c->get('message')->contains('/users')->call([AdminController::class, 'users']);
    $c->get('callback_query')->call([AdminController::class, 'callback']);
}, from: 'admin_panel', roles: 'admin');
```

Individual `from()` / `role()` / `chat()` / `thread()` calls inside a group override the group defaults.

## Fallback route

Called when no other route matches:

```php
BotRoute::fallback()->call([FallbackController::class, 'index']);
```

## Viewing and debugging routes

```bash
# List all registered routes
php artisan laragram:route:list

# Show which route would match a given event and text
php artisan laragram:route:match message "/start"
php artisan laragram:route:match message "hello" --station=ask_name
```

## Matching rules

All conditions must pass for a route to match:

1. **event** — update type equals the registered event
2. **chat type** — `chat` is empty (any chat) OR the update's chat type is listed
3. **forum topic** — `thread` is empty (any topic) OR the update arrived in one of the listed topics
4. **station** — `from` is empty (any station) OR matches user's current station
5. **role** — `role` is empty (any user) OR `$user->hasRole($roles)` returns `true`; unmatched role falls through to the next route
6. **content** — `contains` is empty (any content), OR matches one of the registered patterns

**Order matters — first match wins.** Routes are checked in declaration order, and
the first match is used (`fallback()` is the exception: it is remembered and used
only if nothing else matched). A station catch-all — `from('x')` with no `contains()`
— matches *any* message at station `x`, so declare it **below** every specific
command route for that station.
