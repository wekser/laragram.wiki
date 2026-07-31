# BotRequest

`BotRequest` wraps the incoming Telegram update and provides convenient access methods.

## Accessing update fields

```php
// Get a field from the update object (dot notation supported)
$request->get('text');
$request->get('from.id');

// Get the full update array
$request->update();

// Get the matched route info
$request->route();           // full route array
$request->route('event');    // e.g. 'message'
$request->route('station');  // matched station
```

## Route parameters from `{param}` patterns

When a route uses `->contains('/deposit {amount}')`:

```php
$amount = $request->input('amount');
```

## Checking parameters

```php
$request->has('amount');
$request->hasAll(['amount', 'currency']);
$request->hasAny(['amount', 'value']);
$request->all();              // all named inputs
$request->only(['amount']);
$request->except(['token']);
$request->keys();
$request->size();
```

## Validation

Uses Laravel's standard `Validator` under the hood:

```php
$validated = $request->validate([
    'amount' => ['required', 'integer', 'min:1'],
]);
```

Throws `Illuminate\Validation\ValidationException` on failure.

## Update-type helpers

```php
$request->isUpdateType('callback_query');  // bool
$request->getUpdateType();                 // 'callback_query' | 'message' | ...
```

> These read from `route('event')`, which is populated **after** routing. Do not call from middleware.

## Typed accessors

```php
$request->message();             // message object (works for message, edited_message, callback_query, etc.)
$request->callbackQuery();       // callback_query object or null
$request->inlineQuery();         // inline_query object or null
$request->chosenInlineResult();  // chosen_inline_result object or null (see Inline Mode)
$request->preCheckoutQuery();    // pre_checkout_query object or null (see Payments)
$request->shippingQuery();       // shipping_query object or null (see Payments)
$request->successfulPayment();   // message.successful_payment field or null (see Payments)
$request->messageReaction();     // message_reaction object or null (see Reactions)
$request->user();                // 'from' field — Telegram sender info (array)
$request->chat();                // 'chat' field (array)
$request->query();               // listener field content (text, data, query, …)
```

## Chat and forum topic

See [Group Chats & Forum Topics](Group-Chats-and-Topics).

```php
$request->chatType();        // 'private' | 'group' | 'supergroup' | 'channel' | null
$request->isPrivate();
$request->isGroup();         // group || supergroup
$request->isSupergroup();
$request->isChannel();

$request->threadId();        // forum topic id, or null outside a topic
$request->isTopicMessage();  // bool
```

> `threadId()` is null in a private chat, in a non-forum group, and in a forum's
> **General** topic. It is not the raw `message_thread_id` field — Telegram also sets
> that on plain replies in a non-forum supergroup, where it is not a valid send target.

## Incoming files

When the update carries media, get a handle to download it (see [Receiving Files](Receiving-Files)):

```php
$request->fileId();   // file_id across the common media fields, or null
$request->file();     // Support\IncomingFile (id() / bytes() / save()) or null

$path = $request->file()?->save('local', 'inbox/receipt.jpg');
```

## Serialisation

```php
$request->toArray();
$request->toJson();
$request->isEmpty();
```
