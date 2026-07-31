# Admin Panel

Laragram ships a server-rendered web dashboard for your bot's user base — metrics, users & roles, sessions, and a broadcast composer. It is self-contained (own routes + Blade views with inline CSS, theme-aware, no build step, no external dependencies), following the Horizon/Telescope model.

> Requires the `database` auth driver — there is nothing to show under `array`.

## Mounting

The panel is enabled by default and mounts at `/laragram/admin`:

```env
LARAGRAM_ADMIN_ENABLED=true
LARAGRAM_ADMIN_PATH=laragram/admin
```

```php
'admin' => [
    'enabled'    => env('LARAGRAM_ADMIN_ENABLED', true),
    'path'       => env('LARAGRAM_ADMIN_PATH', 'laragram/admin'),
    'middleware' => ['web'],              // sessions + CSRF for the forms
    'guard'      => 'laragram_admin',     // session guard the login uses
    'model'      => \Wekser\Laragram\Models\Admin::class,
    'table'      => 'laragram_admins',
],
```

## Getting in

The panel is protected by its **own login page** backed by the `laragram_admins`
table — you do **not** need any web authentication in your host app, and it
works in production from any IP. Two steps:

**1. Run the admins migration.** `laragram:install` scaffolds it; if you're
adding the panel to an existing app, publish and migrate:

```bash
php artisan vendor:publish --tag=laragram-migrations
php artisan migrate
```

**2. Create an admin account:**

```bash
php artisan laragram:admin:create
#  Username: root
#  Password: ******** (min 8 chars; hidden input)
```

Then browse to `/laragram/admin` — you'll be redirected to `/laragram/admin/login`.
Sign in with those credentials.

Manage accounts from the CLI:

```bash
php artisan laragram:admin:create alice --name="Alice" --password=secret123  # create or reset password
php artisan laragram:admin:delete alice
```

> `Models\Admin` is a dedicated `Authenticatable` (distinct from `Models\User`,
> the Telegram bot user). Passwords are hashed automatically via the model's
> `hashed` cast. Login uses the self-registered `laragram_admin` session guard —
> no `config/auth.php` edits are required.

## Access control

Access is gated by `Admin\Middleware\Authorize`, resolved in order:

1. **`viewLaragram` Gate ability (escape hatch)** — if you define this ability,
   it **overrides** the login and decides access itself. Use it to reuse your
   host app's own web auth instead of the `laragram_admins` login. The gate
   receives the host app's authenticated user; a denying gate is a hard **403**:

   ```php
   // app/Providers/AppServiceProvider.php
   use Illuminate\Support\Facades\Gate;

   Gate::define('viewLaragram', fn ($user) => $user->isAdmin());
   ```

2. **Admin login (default)** — with no gate defined, an authenticated
   `laragram_admin` passes; an unauthenticated visitor is redirected to the
   login page. Log out from the **Sign out** button in the panel navbar.

## Pages

| Page | Route name | What it does |
|---|---|---|
| Dashboard | `laragram.admin.dashboard` | Metrics: total / active / inactive users, new today & this week, role breakdown, active sessions |
| Users | `laragram.admin.users` | Browse users; set a role; activate / deactivate |
| Sessions | `laragram.admin.sessions` | Browse sessions; prune expired ones (same rule as `laragram:session:prune`) |
| Broadcast | `laragram.admin.broadcast` | Compose a **Text** or **View** broadcast with role / inactive filters; dry-run (recipient count) or send |

Notes:

- "Inactive" doubles as the blocked/unreachable count — the [auto-deactivation listener](Broadcasting) writes `is_active = false` when a send fails terminally.
- **Text vs View mode.** The composer has a mode toggle. **Text** sends a plain HTML message. **View** picks an on-disk view discovered by `Broadcasting\ViewCatalog::all()` (the dropdown; the selection is validated against that whitelist) plus an optional **Data (JSON)** field — so an operator can send a fully-formatted, per-recipient-localized message with buttons and media (from the view's component files), not just text. The mode defaults to Text.
- The broadcast composer drives the same `Broadcaster` / `PendingBroadcast` as the [BotBroadcast facade](Broadcasting), so it honours the queue/sync path. On the **synchronous** path (queue off) the panel refuses to block the web request for audiences larger than `broadcast.web_sync_limit` (default 200) and asks you to enable the [queue](Queue) or use `laragram:broadcast` instead:

  ```env
  LARAGRAM_BROADCAST_WEB_SYNC_LIMIT=200
  ```

- All metrics are computed from the existing tables — no tracking table, no writes from the dashboard page.
