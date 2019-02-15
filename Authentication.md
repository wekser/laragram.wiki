## Introduction

The authentication configuration options is stored at `config/laragram.php`. By default, Laragram is configured to use the `database` authentication driver, which will work well for many bots.

The authentication `driver` configuration option defines where authenticated session data will be stored for each request. Laragram ships with several great drivers out of the box:

- `database` - data are stored in a `Wekser\Laragram\Models\User` and `Wekser\Laragram\Models\Session` models.

- `array` - data are stored in a PHP array and will not be persisted.

> When you use an `array` driver, you can't use [route names](https://github.com/wekser/laragram/wiki/Routing#named-routes)!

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