# Inline Mode

Inline mode lets users summon your bot in **any** chat by typing `@yourbot query` — the bot answers with a result list, and picking one sends it into the chat. Enable inline mode for your bot with @BotFather (`/setinline`) first.

## Answering an inline query

Route the `inline_query` event and return `BotResponse::inlineResults()` with the fluent `InlineResults` builder:

```php
use Wekser\Laragram\Facades\BotResponse;
use Wekser\Laragram\Facades\BotRoute;
use Wekser\Laragram\Telegram\Inline\InlineResults;

BotRoute::get('inline_query')->call(function (BotRequest $request) {
    $query = $request->inlineQuery()['query'] ?? '';

    return BotResponse::inlineResults(
        InlineResults::make()
            ->article('1', 'Say hello', 'Hello there!')          // sends text when picked
            ->photo('2', 'https://example.com/pic.jpg', title: 'A photo')
            ->cachedPhoto('3', $fileId)                           // by cached file_id
            ->cache(300)                                          // cache_time (seconds)
            ->personal()                                          // per-user result cache
    );
});
```

The `inline_query_id` is injected automatically; the answer carries no `chat_id`.

`inline_query` routes match on the `query` listener field, so `->contains()` patterns work — e.g. a dedicated route for an empty query showing defaults.

## Result types

| Method | InlineQueryResult type |
|---|---|
| `->article($id, $title, $text)` | `article` — sends a text message |
| `->photo($id, $url, ...)` | `photo` (by URL) |
| `->gif($id, $url, ...)` | `gif` |
| `->video($id, $url, ...)` | `video` |
| `->document($id, $url, ...)` | `document` |
| `->cachedPhoto($id, $fileId, ...)` | `photo` (by cached file_id) |
| `->sticker($id, $fileId)` | `sticker` (file_id only) |
| `->raw(array $result)` | any other `InlineQueryResult` type |

Each result method accepts an optional `reply_markup` (an InlineKeyboard array). Captions default `parse_mode` to HTML only when a caption is present. Text and captions are passed **verbatim** (like the keyboard builders) — write HTML or pre-escape user data yourself.

## Answer-level options

| Method | Telegram field |
|---|---|
| `->cache(int $seconds)` | `cache_time` |
| `->personal()` | `is_personal` |
| `->nextOffset(string $offset)` | `next_offset` — pagination |
| `->button($text, $startParameter?, $webApp?)` | `button` (`InlineQueryResultsButton`) |

`toArray()` validates unique result ids (`\InvalidArgumentException`) and the 50-result cap (`\OverflowException`). For more than 50 results, paginate with `nextOffset()` — Telegram sends the offset back in the next `inline_query`.

## Knowing which result was picked

Enable **inline feedback** with @BotFather (`/setinlinefeedback`) and Telegram will send a `chosen_inline_result` update after a user picks a result:

```php
BotRoute::get('chosen_inline_result')->call(function (BotRequest $request) {
    $chosen = $request->chosenInlineResult();   // result_id, from, query, ...
    Analytics::track($chosen['result_id']);
    // Return nothing — this update needs no reply.
});
```

`chosen_inline_result` routes match on the `result_id` listener field.

## Keyboard shortcuts into inline mode

The [keyboard builders](Keyboards-and-Media) provide buttons that switch a user into inline mode: `switchInline()` (current chat), `switchInlineChosen()` (pick a chat), `switchInlineChosenChat()` (filtered by chat type) — with matching `switch_inline*()` view helpers.

## Testing

Drive these updates through [`InteractsWithBot`](Testing):

```php
$this->botReceives(BotUpdateFactory::inlineQuery('hello'));
$this->assertBotRepliedWith('answerInlineQuery');

$this->botReceives(BotUpdateFactory::chosenInlineResult(resultId: '1'));
```
