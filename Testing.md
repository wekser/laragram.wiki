# Testing

Laragram ships a PHPUnit trait for feature-testing whole bot flows in-process — no HTTP request,
no Telegram, no mocking of magic methods. `botReceives()` runs an update through the real
auth → router → session → delivery pipeline against a recording API double, so your assertions
inspect the messages the bot **actually sends**.

```php
use Wekser\Laragram\Testing\BotUpdateFactory;
use Wekser\Laragram\Testing\InteractsWithBot;

class StartCommandTest extends TestCase
{
    use InteractsWithBot;

    public function test_start_greets_and_moves_to_home(): void
    {
        $this->botReceives(BotUpdateFactory::message('/start'));

        $this->assertBotRepliedWith('sendMessage');
        $this->assertBotRepliedText('Welcome');
        $this->assertUserRedirectedTo('home');
    }
}
```

## What `botReceives()` runs

```php
protected function botReceives(array $update): ?array
```

1. Authenticates the sender with the configured [auth driver](Authentication) — a failure returns `null`
   and records no messages.
2. Rebinds the `laragram.auth` singleton, so `BotAuth::user()` and `BotResponse` resolve this update.
3. Resolves the current station from the session (`database` driver only; `array` is always `start`).
4. Dispatches to [`Router`](Routing) — or to the [scene runtime](Scenes) when the station is `@scene:<name>`.
5. Fires `CallbackFormed` (`database` driver only), which persists the session via `LogSession`.
6. Delivers every formed message through the **real** `ResponseDispatcher` against a `RecordingBotAPI`.

It returns the raw output array (also kept in `$this->lastOutput`) and fills `$this->sentMessages`
with one entry per delivered message, each of the form `['method' => 'sendMessage', ...params]`.

> **HTTP middleware is not run.** Secret verification, deduplication, and rate limiting
> (`laragram.verify` / `hook` / `throttle`) sit in front of the pipeline — test them as ordinary
> Laravel middleware, with an HTTP test against the webhook route.

## Building updates

`Testing\BotUpdateFactory` produces realistic update arrays. Every method takes sensible defaults
(user `100`, private chat) and named parameters for anything you need to vary.

| Method | Builds |
|---|---|
| `message(text, userId, …, chatType, threadId)` | a private `message` update |
| `groupMessage(text, chatId, userId, …)` | a group/supergroup message (`chat.id ≠ from.id`) |
| `topicMessage(text, threadId, chatId, …)` | a forum-topic message (`is_topic_message`) |
| `callbackQuery(data, …)` | an inline-button tap |
| `inlineQuery(query, …)` · `chosenInlineResult(resultId, …)` | [inline mode](Inline-Mode) |
| `editedMessage(text, …)` · `channelPost(text, …)` | edited messages and channel posts |
| `preCheckoutQuery(…)` · `shippingQuery(…)` · `successfulPaymentMessage(…)` | the [payment](Payments) lifecycle |
| `messageReaction(new, old, …, anonymous)` | a [reaction](Reactions) update |

`update_id` auto-increments across calls. Call `BotUpdateFactory::reset()` in `setUp()` so each test
starts from a clean counter — otherwise deduplication and session assertions can leak between cases.

## Assertions

**One message** (all three inspect the *first* message sent):

| Assertion | Checks |
|---|---|
| `assertBotRepliedWith('sendMessage')` | the Telegram method used |
| `assertBotRepliedText('Welcome')` | the text/caption *contains* the string, after escaping |
| `assertResponseContains('parse_mode', 'MarkdownV2')` | any key/value in the payload |
| `getBotResponse(): array` | the raw first payload |

**A batch** — when a handler returns [several responses](BotResponse#multiple-messages):

| Assertion | Checks |
|---|---|
| `assertBotRepliedTimes(3)` | how many messages were delivered |
| `assertNthReplyWith(1, 'sendPhoto')` | the method of the *n*-th message (0-based) |
| `assertNthReplyText(2, 'And a picture')` | the text of the *n*-th message |
| `getBotResponses(): array` | every payload, in delivery order |

**Station, topic, silence:**

| Assertion | Checks |
|---|---|
| `assertUserRedirectedTo('home')` | the station the batch resolved to |
| `assertBotRepliedInThread(42)` | the reply carries that [forum topic](Group-Chats-and-Topics) — `null` asserts it carries none |
| `assertNoResponse()` | nothing was sent (no route matched, or the handler returned nothing) |

**[Scenes](Scenes):**

| Assertion | Checks |
|---|---|
| `assertInScene('order')` | the user is in that scene *and* the station is `@scene:order` |
| `assertSceneStep('address')` | the step awaiting an answer |
| `assertSceneData('size', 'Medium')` | an answer collected so far |
| `assertNotInScene()` | the scene was completed or cancelled |

## Multi-update flows

Each `botReceives()` call is one update. Chain them to drive a station flow or a wizard — the state
carries over through the session, so this **requires the `database` driver**:

```php
public function test_order_wizard_collects_every_answer(): void
{
    $this->botReceives(BotUpdateFactory::message('/order'));
    $this->assertInScene('order');
    $this->assertSceneStep('size');

    $this->botReceives(BotUpdateFactory::callbackQuery('Medium'));
    $this->assertSceneData('size', 'Medium');
    $this->assertSceneStep('address');

    $this->botReceives(BotUpdateFactory::message('12 Main Street'));
    $this->assertNotInScene();
    $this->assertUserRedirectedTo('home');
}
```

Under the `array` driver every update starts at station `start` and no session is written, so
single-update tests still work but flows do not.

## Testing classes that call `BotAPI`

`BotAPI` dispatches through `__call()`, which PHPUnit cannot mock reliably (`addMethods()` was
deprecated in PHPUnit 11 and removed in 12). Use `Testing\RecordingBotAPI` instead — it extends
`BotAPI` with a no-arg constructor, records every call, and can simulate a delivery failure:

```php
use Wekser\Laragram\Testing\RecordingBotAPI;
use Wekser\Laragram\Exceptions\BotBlockedException;

$api = new RecordingBotAPI();
(new ResponseDispatcher($api))->send($views);

$this->assertSame('sendMessage', $api->calls[0]['method']);
$this->assertSame(100, $api->calls[0]['params']['chat_id']);

// Make one method fail, to test terminal-error handling:
$api = new RecordingBotAPI(throwOn: 'sendPhoto', exception: new BotBlockedException(100));
```

## Gotchas

- **Flush the route cache.** The route file is parsed once and cached in a static property, so it
  survives between test cases in the same process. Call `Router::flushCache()` in `setUp()` or
  `tearDown()` whenever a test touches routing.
- **Reset the update counter** with `BotUpdateFactory::reset()` in `setUp()`.
- **Rendering views?** Call `ComponentContext::reset()` in `tearDown()` — the component stack is
  static and a test that fails mid-render leaks it into the next one. If two cases write *different*
  content to the *same* fixture path, also call `BotResponse::flushTemplateCache()`; compiled
  templates are cached per path and only invalidated on mtime change.
- **Scenes are cached too** — `SceneRegistry::flushCache()` after redefining scenes.
- Assertions read the **delivered** messages, not the raw output array. A response the dispatcher
  refused to send (e.g. after a terminal error stopped the batch) will not appear.

## See also

- [Routing](Routing) — what `botReceives()` matches against
- [Scenes](Scenes) — the wizard runtime the scene assertions target
- [BotResponse](BotResponse) — the payloads you are asserting on
- [Exception Handling](Exception-Handling) — why a failed send is swallowed rather than thrown
