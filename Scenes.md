# Scenes (Wizards)

A **scene** is a high-level, multi-step conversation flow — registration, an order form, a survey, onboarding. It sits **above** the [station](Stations) router: while a user is in a scene, Laragram owns every update from them, asks each step's question, validates the answer, stores it, and hands the collected data to a completion handler at the end.

Scenes save you from wiring stations and validation by hand. Under the hood each user's progress (current step + collected answers) lives in `laragram_sessions.payload` — no extra table.

> **Scenes require the `database` auth driver.** Step state must survive across updates; under the `array` driver the station never leaves `'start'`, so `BotScene::enter()` throws a `\RuntimeException`.

## Defining a scene

Scenes are declared in `routes/laragram/scenes.php` (see `paths.scenes` in [Configuration](Configuration)). Scaffold the file with:

```bash
php artisan laragram:make:scene order --steps=size,address
```

A scene is a chain of steps plus an `onComplete` handler:

```php
use Wekser\Laragram\Facades\BotResponse;
use Wekser\Laragram\Facades\BotScene;
use App\Http\Controllers\Laragram\OrderController;

BotScene::define('order')
    ->step('size')
        ->ask('order.size')                                  // a view name…
        ->rules(['required', 'in:S,M,L'])
    ->step('address')
        ->ask(fn ($ctx) => BotResponse::text("Address for {$ctx->get('size')}?"))  // …or a closure
        ->rules(['required', 'string', 'min:5'])
        ->transform(fn ($value) => trim($value))
    ->cancelOn('/cancel')
    ->onCancel(fn ($ctx) => BotResponse::text('Cancelled')->redirect('start'))
    ->onComplete([OrderController::class, 'place']);
```

### Step methods

| Method | Description |
|---|---|
| `->ask($view\|$closure)` | The question to send. A **view name** (string) or a `Closure(SceneContext)` returning a `BotResponse`, string, or array of them |
| `->rules([...])` | Laravel validation rules for the answer. On failure the step repeats (see `onInvalid`) |
| `->messages([...])` | Custom validation messages (keyed as in Laravel, e.g. `'size.in'`) |
| `->transform($closure)` | Map the raw answer before it is stored — `Closure(mixed $value, SceneContext $ctx)` |
| `->when($closure)` | Run this step only if `Closure(SceneContext): bool` is true; otherwise it is skipped |
| `->onInvalid($view\|$closure)` | Message shown when validation fails, instead of re-asking the question |
| `->using($closure)` | Custom answer extractor — `Closure(BotRequest): mixed` |
| `->expectText()` / `expectCallback()` / `expectContact()` / `expectLocation()` / `expectPhoto()` | Typed extractors for non-text input (photo → the largest size's `file_id`) |

### Scene methods

| Method | Description |
|---|---|
| `->step('key')` | Add a step (the answer is stored under `key`) |
| `->onComplete($handler)` | Required. Runs when every step has a valid answer; `[Controller::class, 'method']` or a closure, receives a `SceneContext` |
| `->cancelOn($commands)` | Commands that abort the scene (default: `config('laragram.scenes.cancel_commands')`) |
| `->onCancel($handler)` | Optional handler run on cancellation |
| `->allowBack('/back')` | Enable back navigation (opt-in) — returns to the previous eligible step |
| `->timeout($minutes)` | Expire the scene after N minutes of inactivity |
| `->onTimeout($handler)` | Optional handler run when the scene expires |

## Entering a scene

Enter a scene from an ordinary route handler by returning `BotScene::enter()`. The first step's question is sent immediately and the user is placed inside the scene.

```php
// routes/laragram/routes.php
BotRoute::get('message')->contains('/order')->call([OrderController::class, 'order']);
```

```php
use Wekser\Laragram\BotRequest;
use Wekser\Laragram\Facades\BotScene;
use Wekser\Laragram\Scene\SceneContext;

class OrderController extends Controller
{
    public function order(BotRequest $request)
    {
        return BotScene::enter('order');
        // Pre-seed answers: BotScene::enter('order', ['size' => 'M']);
    }

    public function place(SceneContext $ctx)   // onComplete handler
    {
        Order::create($ctx->all());

        return BotResponse::view('order.done')->redirect('home');
    }
}
```

## SceneContext

Step prompts and the `onComplete` / `onCancel` / `onTimeout` handlers receive a `SceneContext`:

| Method | Returns |
|---|---|
| `$ctx->get('key', $default)` | A collected answer |
| `$ctx->all()` | All answers collected so far |
| `$ctx->has('key')` | Whether a step has been answered |
| `$ctx->request()` | The underlying `BotRequest` for the current update |
| `$ctx->user()` | The authenticated `User` |

## How the runtime behaves

For each update from a user inside a scene:

1. **Global command?** A command listed in `config('laragram.scenes.global_commands')` (default none) leaves the scene and is handled by the normal router — e.g. let `/start` always reset.
2. **Timed out?** If `->timeout()` elapsed, run `onTimeout` (if any) and leave the scene.
3. **Cancel command?** Run `onCancel` (if any) and leave the scene.
4. **Back command?** (when `->allowBack()`) Return to the previous **eligible** step and re-ask it.
5. **Validate** the answer (read via the type-appropriate field, or your `expect*` / `using` extractor):
   - **Invalid** → show `onInvalid` if set, otherwise re-ask; the user stays on the step.
   - **Valid** → store the answer (after `transform`), then advance to the next **eligible** step (skipping any whose `when()` is false). When there is no next step, run `onComplete` and leave the scene.

On completion or cancellation the handler's `->redirect()` sets the next station; if it doesn't redirect, the user returns to `'start'`. A `ValidationException` is treated as a normal re-ask, not an error; any other exception is logged and the scene state is preserved so the user can retry.

## Conditional steps

Skip steps based on earlier answers:

```php
BotScene::define('signup')
    ->step('account_type')
        ->ask(fn ($ctx) => BotResponse::text('personal or business?'))
        ->rules(['required', 'in:personal,business'])
    ->step('company')
        ->when(fn ($ctx) => $ctx->get('account_type') === 'business')   // only for business
        ->ask(fn ($ctx) => BotResponse::text('Company name?'))
        ->rules(['required'])
    ->step('email')
        ->ask(fn ($ctx) => BotResponse::text('Email?'))
        ->rules(['required', 'email'])
    ->onComplete(fn ($ctx) => BotResponse::text('Done')->redirect('home'));
```

Skipped steps are ignored when entering, advancing, **and** going back.

## Typed input

By default a step reads the message **text**. The `expect*` extractors read a different field instead, so a step can collect a tapped button, a shared contact, a location, or a photo.

### Pick an answer with inline buttons

Pair `->expectCallback()` with an inline keyboard so the user chooses by tapping — no typing, no typos. The button's `callback_data` becomes the stored answer (keep it stable/English and let the label be translated):

```php
use Wekser\Laragram\Telegram\Keyboards\InlineKeyboard;

BotScene::define('order')
    ->step('size')
        ->ask(fn ($ctx) => BotResponse::text('What size?')
            ->keyboard(InlineKeyboard::make()
                ->button('Small',  'Small')
                ->button('Medium', 'Medium')
                ->button('Large',  'Large')
                ->toArray()))
        ->expectCallback()                                      // reads callback_query.data
        ->rules(['required', 'in:Small,Medium,Large'])
    // …
```

### Request a location (or contact)

Pair `->expectLocation()` / `->expectContact()` with a `ReplyKeyboard` request button. A `->using()` extractor can prefer the shared value and fall back to typed text, so the step works on mobile and desktop alike:

```php
use Wekser\Laragram\Telegram\Keyboards\ReplyKeyboard;

BotScene::define('order')
    // …
    ->step('address')
        ->ask(fn ($ctx) => BotResponse::text('Where should we deliver?')
            ->keyboard(ReplyKeyboard::make()
                ->requestLocation('📍 Send my location')
                ->resize()->oneTime()
                ->toArray()))
        ->using(function ($request) {
            $location = $request->get('location');              // shared via the button…

            return is_array($location)
                ? sprintf('%s, %s', $location['latitude'], $location['longitude'])
                : $request->get('text');                        // …or a typed address
        })
        ->rules(['required', 'string', 'min:5'])
    ->onComplete([OrderController::class, 'place']);
```

Remember to clear the reply keyboard when the scene ends — the `onComplete` / `onCancel` handler can do it with `->keyboard(ReplyKeyboard::remove())`.

### Read a shared contact

```php
BotScene::define('share')
    ->step('phone')
        ->expectContact()                                       // reads message.contact
        ->ask(fn ($ctx) => BotResponse::text('Share your contact'))
        ->rules(['required', 'array'])
    ->onComplete(fn ($ctx) => User::find(...)->update([
        'phone' => $ctx->get('phone')['phone_number'],
    ]));
```

> This is exactly the flow published by `laragram:publish` — the demo `/order` scene picks a size with inline buttons and takes the address by location or text. See [Keyboards & Media](Keyboards-and-Media) for the full button reference.

## Scenes on a queue

Scenes run through the same `Laragram::handle()` pipeline as everything else, so they work unchanged with [queue offload](Queue). The job's per-user `WithoutOverlapping` lock serializes a user's steps — run a **single worker per queue** if strict step ordering matters.

## Testing

[`Testing\InteractsWithBot`](Testing) runs scenes through the full pipeline. In addition to the standard assertions:

```php
$this->assertInScene('order');          // user is inside the named scene
$this->assertSceneStep('address');      // at this step
$this->assertSceneData('size', 'M');    // a collected answer equals a value
$this->assertNotInScene();              // user is no longer in any scene
```

> Multi-turn scene flows need the `database` driver (state must persist between updates). Single-turn behaviour (entry, one `continue` call) can be asserted directly.

## Console

| Command | Description |
|---|---|
| `laragram:make:scene {name} --steps=a,b` | Append a scene skeleton to the scenes file |
| `laragram:scene:list` | Tabulate registered scenes with their steps and options |

## See also

- [Stations (State Machine)](Stations) — the lower-level state primitive scenes are built on
- [Controllers](Controllers) · [BotResponse](BotResponse) · [Configuration](Configuration)
