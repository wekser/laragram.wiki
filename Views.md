## Creating Views

Views contain the method parametr array served by [Telegram BOT API](https://core.telegram.org/bots/api#available-types) and separate your controller / application logic from your presentation logic. Views are stored in the `resources/bot` directory. A simple view might look something like this:

```php
<?php

return [
    "method" => "sendMessage",
    "chat_id" => $user->uid,
    "text" => "*Hello, world!*",
    "parse_mode" => "Markdown"
];
```

All bot views contain in self instance the currently [authenticated user](https://github.com/wekser/laragram/wiki/Authentication) in variable `$user`.

## Passing Data To Views

You may pass an array of data to views when return views in your controller though `Wekser\Laragram\BotResponse` instance:

```php
return BotResponse::view('home', ['name' => 'James']);
```

When passing information in this manner, the data should be an array with key / value pairs. Inside your view, you can then access each value using its corresponding key, such as `$key`.

```php
<?php

return [
    "method" => "sendMessage",
    "chat_id" => $user->uid,
    "text" => "Hello, $name"
];
```