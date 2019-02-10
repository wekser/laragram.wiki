## Creating Responses

### Strings

All controllers should return a response to be sent back to the user to chat with the bot. Laragram provides several different ways to return responses. The most basic response is returning a string from a route or controller. The framework will automatically convert the string into a basic text message and [send it to user](https://core.telegram.org/bots/api#sendmessage):

```php
<?php

namespace App\Http\Controllers;

class BotController extends Controller
{
    /**
     * Start a new chat with bot.
     *
     * @return string
     */
    public function start()
    {
        return 'Hello!';
    }
}
```

### Response Views

Typically, you won't just be returning simple strings from your route actions. Instead, you will be returning full `Wekser\Laragram\BotResponse` bot [views](https://github.com/wekser/laragram/wiki/Views):

```php
<?php

namespace App\Http\Controllers;

use Wekser\Laragram\Facades\BotResponse;

class BotController extends Controller
{
    /**
     * Show the user settings menu.
     *
     * @return BotResponse
     */
    public function settings()
    {
        return BotResponse::view('settings');
    }
}
```

Of course, views may also be nested within sub-directories of the `resources/bot` directory. "Dot" notation may be used to reference nested views. For example, if your view is stored at `resources/bot/account/withdraw.php`, you may reference it like so:

```php
return BotResponse::view('account.withdraw');
```

## Redirects

When you call the `redirect` method with parameter, an instance of `Wekser\Laragram\BotResponse` is set new location to user in next request from bot:

```php
<?php

namespace App\Http\Controllers;

use Wekser\Laragram\Facades\BotResponse;

class BotController extends Controller
{
    /**
     * Show the user settings menu and set new user location.
     *
     * @return BotResponse
     */
    public function settings()
    {
        return BotResponse::redirect('settings')->view('settings');
    }
}
```