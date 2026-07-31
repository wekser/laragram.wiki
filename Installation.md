# Installation

## 1. Install via Composer

```bash
composer require wekser/laragram
```

## 2. Publish assets

```bash
# Publish everything at once
php artisan laragram:install

# Or publish selectively
php artisan vendor:publish --tag=laragram-config
php artisan vendor:publish --tag=laragram-migrations
php artisan vendor:publish --tag=laragram-routes
php artisan vendor:publish --tag=laragram-views
php artisan vendor:publish --tag=laragram-lang
```

## 3. Run migrations

```bash
php artisan migrate
```

This creates two tables: `laragram_users` and `laragram_sessions`. (The `laragram-migrations` publish tag also carries an opt-in `laragram_payments` table for the [payment history](Payments) feature.)

## 4. Set environment variables

```env
LARAGRAM_BOT_TOKEN=your-telegram-bot-token
LARAGRAM_WEBHOOK_PREFIX=laragram
LARAGRAM_WEBHOOK_SECRET=some-random-secret
```

## 5. Register the webhook

```bash
php artisan laragram:webhook:set
```

Your bot is now ready to receive updates at `/{prefix}/{secret}`.

## 6. Optional: publish the demo bot

```bash
php artisan laragram:publish
```

Publishes a runnable demo — views, lang files, and demo controllers with routes covering `/start`, an `order` scene, Telegram Stars payments (`/donate`), inline mode, and file receiving. Safe to run on an existing app: the demo routes and scene are **appended** idempotently.
