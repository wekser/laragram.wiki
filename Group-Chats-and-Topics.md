# Group Chats & Forum Topics

The bot works in private chats, groups, supergroups — and in the **forum topics**
of a supergroup. Private (1-on-1) behaviour is unchanged throughout, because in a
private chat `chat.id == from.id` and there is never a topic.

## Commands in groups

Telegram appends the bot's username to commands sent in a group: `/start@MyBot`.
The mention is stripped automatically before pattern matching, so `->contains('/start')`
matches in both a private chat and a group.

Set your bot's username so only **your** bot's mention is stripped — otherwise
`/start@OtherBot` would also match your route:

```env
LARAGRAM_BOT_USERNAME=MyBot   # no leading @
```

Leave it empty and any `@suffix` is stripped (works out of the box, but matches
other bots' mentions too).

Param routes (`/order {id}`) already handle the mention — the whole command token
is dropped before arguments are extracted.

## Restricting routes to a chat type

Empty (the default) matches any chat type, so existing routes are unaffected.

```php
BotRoute::get('message')->contains('/rules')->inGroups()->call([Ctrl::class, 'rules']);      // group + supergroup
BotRoute::get('message')->contains('/settings')->inPrivate()->call([Ctrl::class, 'settings']);
BotRoute::get('message')->contains('/kick')->chat('supergroup')->call([Ctrl::class, 'kick']);
BotRoute::get('message')->contains('/post')->chat('channel', 'supergroup')->call([Ctrl::class, 'post']);

// For a whole group of routes:
BotRoute::group(fn ($c) => /* … */, chatTypes: 'supergroup');
```

Inspect the chat inside a handler:

```php
$request->chatType();     // 'private' | 'group' | 'supergroup' | 'channel' | null
$request->isPrivate();
$request->isGroup();      // group || supergroup
$request->isSupergroup();
$request->isChannel();
$request->chat();         // the raw chat array
```

## Forum topics

A supergroup with topics enabled is a **forum**. Each message is tagged with the
topic it was posted in (`message_thread_id`).

### Replies stay in their topic

Nothing to configure: a reply to a message that arrived in a topic is sent back
into that topic. `message_thread_id` is injected onto every outbound method that
accepts one — any `send*` method, plus `copyMessage` and `forwardMessage`. Methods
that take no topic (`answer*`, `edit*`, `delete*`, `setMessageReaction`) never
receive it.

### Reading the topic

```php
$request->threadId();         // int topic id, or null outside a topic
$request->isTopicMessage();   // bool
```

Both are `null` / `false` in a private chat, in a non-forum group, and in a forum's
**General** topic.

### Choosing a topic explicitly

`thread()` is a modifier — chain it after a content method, like `keyboard()`:

```php
$this->response->text('Deploying…');                  // → back into the originating topic
$this->response->text('Logged')->thread(7);           // → into topic 7 instead
$this->response->text('Announcement')->thread(null);  // → the group's General topic
```

`thread(null)` opts out of the automatic injection. Calling `thread()` before a
content method throws `\LogicException`.

### Restricting routes to a topic

Empty (the default) matches any topic **and** any non-forum chat. An update that
did not arrive in a topic never matches a constrained route.

```php
BotRoute::get('message')->contains('/deploy')->thread(42)->call([OpsController::class, 'deploy']);
BotRoute::get('message')->contains('/status')->thread(42, 43)->call([OpsController::class, 'status']);

// For a whole group of routes:
BotRoute::group(fn ($c) => /* … */, threads: [42, 43]);
```

### Pushing notifications into a topic

When there is no incoming update to reply to — a cron job, a deploy hook, a queued
notification — call the API directly. `BotAPI` is a `__call()` proxy, so any Telegram
parameter passes straight through:

```php
use Wekser\Laragram\Facades\BotAPI;

BotAPI::sendMessage([
    'chat_id'           => -1001234567890,
    'message_thread_id' => 42,
    'text'              => 'Build failed',
    'parse_mode'        => 'HTML',
]);
```

### How a topic is detected

Detection is gated on the update's `is_topic_message` flag, **not** on the mere
presence of `message_thread_id`. Telegram also sets that field on a plain **reply**
inside a *non-forum* supergroup, where the "thread" is the reply chain — and passing
such an id back as a send target makes the API reject the message. Only a real forum
topic is routable, keyable, and safe to echo back.

A message in the forum's General topic carries neither field, so it resolves to
"no topic", exactly like a private chat.

## Per-(user, chat, topic) state

The session key is the composite `(user_id, chat_id, thread_id)`. Each member keeps
**independent** station and scene state in each chat, and in each topic within it:
Alice's `/order` wizard in topic 42 is separate from topic 43, from the General
topic, from another group, and from her private chat.

```php
$user->session();                 // most recent session, any chat
$user->session($chatId);          // that chat's General topic (thread_id 0)
$user->session($chatId, 42);      // that chat's topic 42
```

Scenes inherit this for free — their step state lives in the same session row.

In a private chat `chat_id == uid` and `thread_id == 0`, so nothing changes.

## Setup gotchas

- **Group privacy is ON by default** in @BotFather: the bot only receives commands
  aimed at it (`/cmd`, `/cmd@bot`), replies to its own messages, and @mentions. To
  receive *all* group messages, disable privacy (`/setprivacy` → Disable) and
  **re-add** the bot to the group.
- The bot needs the **Manage Topics** admin right to post in a closed topic.
- Sending `message_thread_id` to a chat that is not a forum returns `400 Bad Request`.
- Reaction and `chat_member` updates arrive only when listed in `allowed_updates` on
  `setWebhook` / `getUpdates`.
- Route the bot being added, removed, or promoted via the `my_chat_member` event.
- **Known limitation:** messages from anonymous group admins (or sent on behalf of a
  chat) carry `sender_chat` and no `from` user. They pass through as senderless and
  are not tied to a `User` — handle them explicitly if you need to.

## Upgrading an existing app

Per-conversation state adds `chat_id` and `thread_id` to `laragram_sessions`. Fresh
installs get both from `laragram:install`. An existing app **must** add them — without
`thread_id` the session upsert fails on every update:

```php
Schema::table('laragram_sessions', function (Blueprint $table) {
    $table->unsignedBigInteger('thread_id')->default(0)->after('chat_id');
    $table->dropUnique(['user_id', 'chat_id']);
    $table->unique(['user_id', 'chat_id', 'thread_id']);
    $table->index(['user_id', 'chat_id', 'thread_id', 'last_activity']);
});
```

Coming from a version without `chat_id` at all? Add it first
(`$table->bigInteger('chat_id')->nullable()`) and backfill it from each session's
owner — every pre-existing session was a private chat, where `chat_id == uid`:

```php
Session::with('user')->chunkById(500, function ($sessions) {
    foreach ($sessions as $session) {
        $session->update(['chat_id' => $session->user->uid]);
    }
});
```

`thread_id` is `NOT NULL DEFAULT 0` (`0` = no topic) on purpose: SQL treats `NULL`s
as distinct, so a nullable column would let duplicate rows past the unique key the
upsert depends on.

## Testing

Drive these updates through [`InteractsWithBot`](Testing):

```php
use Wekser\Laragram\Testing\BotUpdateFactory;

BotUpdateFactory::groupMessage('/rules', chatId: -1000, userId: 100);
BotUpdateFactory::topicMessage('/deploy', threadId: 42, chatId: -1000);
BotUpdateFactory::callbackQuery('btn', chatType: 'supergroup', threadId: 42);

$this->botReceives(BotUpdateFactory::topicMessage('/deploy', threadId: 42));
$this->assertBotRepliedInThread(42);
$this->assertBotRepliedInThread(null);   // asserts the reply carries no topic
```
