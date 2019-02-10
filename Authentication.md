## Introduction

Laragram makes implementing authentication very simple. In fact, almost everything is configured for you out of the box.

By default, Laragram used an `Models\User` and `Models\Session` Eloquent models in your package directory. These models used by the default Laragram authentication system.

Authorization is always on by default.

When a user writes a bot for the first time, he is automatically registered and login in the application, otherwise he only login.

## Retrieving The Authenticated User

You may access the authenticated user in your controllers via the `BotAuth` facade:

```php
use Wekser\Laragram\Facades\BotAuth;

// Get the currently authenticated user...
$user = BotAuth::user();

// Get the currently authenticated user's ID...
$id = BotAuth::id();

// Get the currently authenticated user's Telegram ID...
$uid = BotAuth::uid();
```