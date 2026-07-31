# Message Reactions

React to messages with `BotResponse::react()`, and handle users' reactions via the `message_reaction` update type.

> **Webhook prerequisite:** Telegram delivers `message_reaction` / `message_reaction_count` updates only when `allowed_updates` explicitly includes them — pass it when calling `setWebhook` (or `getUpdates`).

## Reacting to a message

```php
use Wekser\Laragram\Facades\BotResponse;
use Wekser\Laragram\Facades\BotRoute;

// React to the incoming message — chat_id and message_id are injected automatically
BotRoute::get('message')->contains('/like')
    ->call(fn () => BotResponse::react('👍', big: true));
```

`react()` accepts:

```php
BotResponse::react('👍');                    // one emoji
BotResponse::react(['❤️', '🔥']);            // several
BotResponse::react('🎉', big: true);         // big animation
BotResponse::react([]);                      // clear the bot's reaction
BotResponse::react([                         // raw ReactionType passthrough
    ['type' => 'custom_emoji', 'custom_emoji_id' => '5368324170671202286'],
]);
```

Emoji strings become `['type' => 'emoji', 'emoji' => ...]`; array items are passed verbatim, so any `ReactionType` (custom emoji, paid) works. Only reactions available in the chat can be set; bots can set at most one reaction per message.

## Handling a user's reaction

A `message_reaction` update arrives when a user changes their reaction on a message (in chats where the bot can see it):

```php
BotRoute::get('message_reaction')->call(function (BotRequest $request) {
    $reaction = $request->messageReaction();
    // ['chat' => ..., 'message_id' => ..., 'user' => ...,
    //  'old_reaction' => [...], 'new_reaction' => [...]]

    return BotResponse::react('❤️');   // react back on the same message
});
```

- `message_reaction` routes match on the `user` listener field.
- Anonymous reactions (made on behalf of a chat) carry `actor_chat` instead of `user` — they pass authentication as senderless updates.
- `message_reaction_count` (listener `reactions`) is the aggregate variant for large chats: periodic anonymized reaction totals per message. It never carries a sender.

## Testing

Drive these updates through [`InteractsWithBot`](Testing):

```php
$this->botReceives(BotUpdateFactory::messageReaction('👍', chatId: 777, messageId: 42));

$this->assertBotRepliedWith('setMessageReaction');
$this->assertResponseContains('message_id', 42);

// Anonymous (actor_chat) variant:
BotUpdateFactory::messageReaction(anonymous: true);
```
