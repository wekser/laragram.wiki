## Accessing The Request

To obtain an instance of the current HTTP request via dependency injection, you should type-hint the `Wekser\Laragram\BotRequest` class on your controller method. The incoming request instance will automatically be injected by the [service container](https://laravel.com/docs/5.7/container):

```php
<?php

namespace App\Http\Controllers;

use Wekser\Laragram\BotRequest;

class BotController extends Controller
{
    /**
     * Start a new chat with bot.
     *
     * @param BotRequest $request
     * @return BotResponse
     */
    public function start(BotRequest $request)
    {
        $text = $request->input('text');

        //
    }
}
```

## Request Route Data

### Retrieving The Event

```php
$event = $request->event();
```

### Retrieving The Event Listener

```php
$listener = $request->listener();
```

### Retrieving The Hook

```php
$hook = $request->hook();
```

### Retrieving The Controller Name

```php
$controller = $request->controller();
```

### Retrieving The Controller Method Name

```php
$method = $request->method();
```

## Retrieving Input

### Retrieving All Input Data

You may also retrieve all of the input data as an array using the `all` method:

```php
$object = $request->all();
```

### Retrieving All Input Value

Using a few simple methods, you may access all of the Update from your  `Wekser\Laragram\BotRequest` instance without worrying about which object was received from the request. Regardless of the event bind, the `input` method may be used to retrieve input:

```php
$date = $request->input('date');
```

You may pass a default value as the second argument to the `input` method. This value will be returned if the requested input value is not present on the request:

```php
$id = $request->input('id', 1);
```

When working with fields that contain array inputs, use "dot" notation to access the arrays:

```php
$title = $request->input('chat.title');
```

### Retrieving Input From The Query String

While the `input` method retrieves values from entire request payload (including the query string), the `query` method will only retrieve value from the listener field:

```php
$query = $request-> query();
```

### Determining If An Input Value Is Present

```php
if ($request->has('document')) {
    //
}
```

When given an array, the `has` method will determine if all of the specified values are present:

```php
if ($request->has(['location', 'inline_message_id'])) {
    //
}
```