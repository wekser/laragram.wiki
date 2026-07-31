# Controllers

## Generating a controller

```bash
php artisan laragram:make:controller MyController
```

This creates `app/Http/Controllers/Laragram/MyController.php`.

## Structure

Controllers are plain classes. They receive a `BotRequest` and return a `BotResponse`.

```php
namespace App\Http\Controllers\Laragram;

use Wekser\Laragram\BotRequest;
use Wekser\Laragram\BotResponse;
use Wekser\Laragram\Models\User;

class StartController
{
    public function __construct(
        private readonly BotResponse $response,
    ) {}

    public function index(BotRequest $request, User $user): BotResponse
    {
        return $this->response->text("Hello, {$user->first_name}!");
    }
}
```

Controllers are resolved via `app($class)`, so constructor injection through Laravel's IoC container is fully supported.

## Return value

A controller method may return:

- a `BotResponse` — a single reply
- a `string` — shorthand for a plain text message
- an **array / iterable** of the above — several messages sent in reply to one update (see below)
- `null` — no reply (the webhook is still answered with `200 OK`)

## Returning multiple messages

Return an array of responses to send more than one message. Each is delivered as a separate Telegram Bot API call, in order:

```php
public function welcome(BotRequest $request, User $user): array
{
    return [
        $this->response->text("Hello, {$user->first_name}!"),
        $this->response->view('onboarding.tips'),
        $this->response->photo($fileId, caption: 'Get started')->redirect('home'),
    ];
}
```

- **Station:** the next station is taken from the last response that calls `->redirect()` (last-write-wins). If none do, the user stays put.
- **Delivery:** a failed send is logged and the batch continues — unless the user is unreachable (blocked, deactivated, chat gone), in which case the rest of the batch is skipped. See [Exception Handling](Exception-Handling).
- Each `BotResponse` content method returns a fresh instance, so the responses never collide even when created via the `BotResponse` facade. See [BotResponse](BotResponse#multiple-messages).

## Method signature

Laragram injects the following into controller methods (all optional):

- `BotRequest $request` — the incoming update
- `User $user` — the authenticated user (Eloquent model or in-memory instance)

## Dependency injection example

```php
class OrderController
{
    public function __construct(
        private readonly BotResponse      $response,
        private readonly OrderRepository  $orders,
    ) {}

    public function list(BotRequest $request, User $user): BotResponse
    {
        $items = $this->orders->forUser($user->uid);

        return $this->response->view('orders.list', compact('items'));
    }
}
```
