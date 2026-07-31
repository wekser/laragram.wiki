# Authentication & User Model

## User model

`Wekser\Laragram\Models\User` extends `Illuminate\Foundation\Auth\User` and maps to `laragram_users`.

### Columns

| Column | Type | Description |
|---|---|---|
| `uid` | bigint | Telegram user ID |
| `first_name` | string | First name |
| `last_name` | string\|null | Last name |
| `username` | string\|null | Telegram @username |
| `settings` | JSON | Cast to `AsCollection`; used for locale etc. |
| `role` | string | Default `'user'`; set manually |
| `is_active` | boolean | Default `true` |
| `deactivated_at` | timestamp\|null | Set by `deactivate()` |

### Role checks

```php
$user->hasRole('admin');           // bool
$user->hasRole(['admin', 'mod']);  // bool — any of these roles
$user->isAdmin();                  // shorthand for hasRole('admin')
```

> The `role` column is **not** written by auth drivers — set it manually (migration, admin panel, Tinker).

### Activate / deactivate

```php
$user->deactivate();  // sets is_active = false, deactivated_at = now()
$user->activate();    // sets is_active = true, deactivated_at = null
$user->isActive();    // bool
```

### Scopes

```php
User::active()->get();
User::inactive()->get();
User::byRole('admin')->get();
```

### Upgrading from v1

The `role`, `is_active`, and `deactivated_at` columns (and their indexes) are part of the v2 `create_laragram_users_table` migration, so fresh installs get them automatically. An app upgrading from v1 must add them (and the `laragram_sessions (user_id, last_activity)` index) with its own `Schema::table()` migration.

> The `role` column is never written by the auth drivers — set it via `laragram:set-role`, the [Admin Panel](Admin-Panel), or your own code.

## Session model

`laragram_sessions` stores the user's current station and the last update. One row
per **(user, chat, forum topic)** — the composite `(user_id, chat_id, thread_id)` is
the upsert key, so state never leaks between a group, one of its topics, and a
private chat. In a private chat `chat_id == uid` and `thread_id == 0`.

```php
$session = $user->session();          // most recent session within lifetime, any chat
$session = $user->session($chatId);   // that chat's General topic (thread_id 0)
$session = $user->session($chatId, 42); // that chat's forum topic 42
$station = $session?->station;        // e.g. 'awaiting_email'
```

See [Group Chats & Forum Topics](Group-Chats-and-Topics) for the migration an
upgrading app needs.

## Auth drivers

### `database` (default)

- Uses `updateOrCreate` to atomically upsert the user profile on every request.
- Settings are merged (not replaced) on each update — existing keys are preserved.
- Station is read from and written to `laragram_sessions`.

### `array`

- Creates an in-memory `User` instance with no DB calls.
- Station is always `'start'`.
- Useful for stateless bots or testing without a database.

## Accessing the authenticated user

In a controller method:

```php
public function index(BotRequest $request, User $user): BotResponse
{
    // $user is injected automatically
}
```

Via the facade:

```php
use Wekser\Laragram\Facades\BotAuth;

$user = BotAuth::user();
```
