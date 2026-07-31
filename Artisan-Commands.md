# Artisan Commands

All commands are registered in the host Laravel application by the package's service provider.

## Setup & publishing

| Command | Description |
|---|---|
| `laragram:install` | Bootstraps the host app: config, migrations, **blank** route + scene files, and `.env` variables |
| `laragram:publish` | Publishes the runnable demo: views, lang, demo controllers (incl. Stars payments, inline mode, file receiving), and **appends** the demo routes + `order` scene (idempotent; `--force` overwrites) |

## Webhook management

| Command | Description |
|---|---|
| `laragram:webhook:set` | Registers the webhook URL with Telegram |
| `laragram:webhook:remove` | Removes the webhook |
| `laragram:webhook:info` | Calls `getWebhookInfo` and displays the current state |
| `laragram:getMe` | Calls `getMe` and displays bot info |

## Development

| Command | Description |
|---|---|
| `laragram:poll` | Starts long-polling — useful when you don't have a public HTTPS URL. Options: `--timeout=25`, `--limit=100`, `--once`, `--no-confirm` |

## Scaffolding

| Command | Description |
|---|---|
| `laragram:make:controller {Name}` | Creates a new bot controller |
| `laragram:make:view {name}` | Creates a new view directory with component stubs |
| `laragram:make:scene {name}` | Appends a scene (wizard) skeleton to the scenes file. Accepts `--steps=a,b` |

## Routing & debugging

| Command | Description |
|---|---|
| `laragram:route:list` | Lists all registered bot routes with event, station, pattern, role, and handler |
| `laragram:route:match {event} {text}` | Shows which route would match a given event and text; accepts `--station=` |
| `laragram:scene:list` | Lists all registered scenes with their steps and options |

```bash
php artisan laragram:route:match message "/start"
php artisan laragram:route:match callback_query "confirm" --station=home
```

## Maintenance

| Command | Description |
|---|---|
| `laragram:session:prune` | Deletes sessions older than `auth.session.lifetime` |

## User management

| Command | Description |
|---|---|
| `laragram:set-role {uid} {role}` | Assigns a role to a user by their Telegram ID (requires `database` driver) |

```bash
php artisan laragram:set-role 123456789 admin
```

## Broadcasting

| Command | Description |
|---|---|
| `laragram:broadcast {message?}` | Mass-messages the user base. Options: `--view=`, `--data=` (JSON template data for `--view`), `--role=*`, `--include-inactive`, `--dry-run`, `--no-confirm` (requires `database` driver) |

```bash
php artisan laragram:broadcast "We are back online!"
php artisan laragram:broadcast --view=news.release --data='{"version":"2.0"}' --role=admin --dry-run
```

See [Broadcasting](Broadcasting) for the full reference.

## Admin panel

| Command | Description |
|---|---|
| `laragram:admin:create {username?}` | Creates (or resets the password of) an admin-panel login account. Options: `--name=`, `--password=` (both prompted if omitted; password min 8 chars, auto-hashed) |
| `laragram:admin:delete {username}` | Deletes an admin-panel login account |

```bash
php artisan laragram:admin:create                                          # prompts for username + password
php artisan laragram:admin:create alice --name="Alice" --password=secret123
php artisan laragram:admin:delete alice
```

See [Admin Panel](Admin-Panel) for the full reference.

## Publishing tags

Everything `install`/`publish` lay down can also be published selectively:

```bash
php artisan vendor:publish --tag=laragram-config
php artisan vendor:publish --tag=laragram-migrations   # users, sessions + opt-in payments table
php artisan vendor:publish --tag=laragram-routes
php artisan vendor:publish --tag=laragram-views
php artisan vendor:publish --tag=laragram-lang
```
