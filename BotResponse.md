# BotResponse

`BotResponse` builds the Telegram API payload returned from a controller. A controller may return a **single** `BotResponse` (or string) **or an array of them** to send several messages in one reply — see [Multiple messages](#multiple-messages).

## Text message

```php
return $this->response->text('Hello!');

// The whole argument is escaped for the active parse mode, so any markup you
// pass here is sent LITERALLY — this shows the text "<b>Bold</b>", not bold.
// To render formatting, use a view (see below).
return $this->response->text('<b>Bold</b>');

// Custom parse mode (the argument is still escaped, just for MarkdownV2)
return $this->response->text('*Bold*', 'MarkdownV2');

// No escaping — send an already-formatted / trusted string verbatim.
// parse_mode is also null here, so Telegram does NOT parse any markup either.
return $this->response->text('1 + 1 = 2', null);
```

Default parse mode is `HTML`. Valid values: `'HTML'`, `'MarkdownV2'`, `'Markdown'`, `null`.

> The whole argument passed to `text()` / `edit()` is treated as raw user data and escaped automatically for the active parse mode. Do not manually escape — it will double-escape.
>
> **`text()` therefore cannot render author markup.** Under HTML the tags are escaped; passing `null` sends them verbatim but with no `parse_mode`, so Telegram still doesn't parse them. To emit **bold/italic/links you wrote yourself**, use a [view](Views): its static template text is sent unescaped, and `{!! ... !!}` emits trusted strings raw, while `{{ }}` escapes user data. `text()` is for plain or user-supplied text only.

## View

```php
return $this->response->view('welcome', ['name' => 'Alice']);

// With a custom parse mode
return $this->response->view('welcome', ['name' => 'Alice'], 'HTML');
```

The Telegram method is determined automatically by the component files in the view directory. See [Views](Views) for full details.

## Media

```php
return $this->response->photo('file_id', caption: 'Caption text');
return $this->response->document('file_id', caption: 'Report');
return $this->response->audio('file_id');
return $this->response->video('file_id', caption: 'Watch this');
return $this->response->voice('file_id');
return $this->response->animation('file_id');
return $this->response->videoNote('file_id');
return $this->response->sticker('file_id');
```

All media methods accept an optional `caption` and `format` (parse mode, default `HTML`). The caption is auto-escaped for the active parse mode.

## Chat action

Show "typing…" or other activity indicators:

```php
return $this->response->action('typing');
// Other values: upload_photo, record_video, upload_video,
//               record_voice, upload_voice, upload_document,
//               choose_sticker, find_location, record_video_note, upload_video_note
```

## Callback query answer

Answer a `callback_query` with a toast or alert:

```php
return $this->response->answer('Done!');
return $this->response->answer('Are you sure?', showAlert: true);
```

## Edit message

Edit the current inline message text:

```php
return $this->response->edit('Updated text');
// Like text(), the argument is escaped — '<b>Updated</b>' is sent literally,
// not rendered. Use a view for author markup.
return $this->response->edit('<b>Updated</b>');
```

## Delete message

```php
return $this->response->delete();
```

## React to a message

Set the bot's reaction on the triggering message (`setMessageReaction`) — `chat_id` and `message_id` are injected automatically:

```php
return $this->response->react('👍');
return $this->response->react(['❤️', '🔥'], big: true);
return $this->response->react([]);   // clear the bot's reaction
```

Accepts an emoji string, a list of emoji, or raw `ReactionType` arrays (custom emoji). See [Message Reactions](Reactions) for handling users' reactions.

## Invoices & payments

```php
return $this->response->invoice(Invoice::make()->title('Pro')->payload('sub_42')->stars(500, 'Pro'));
return $this->response->approveCheckout();               // answerPreCheckoutQuery ok=true
return $this->response->declineCheckout('Sold out.');    // answerPreCheckoutQuery ok=false
return $this->response->approveShipping($options);       // answerShippingQuery ok=true
return $this->response->declineShipping('No delivery.'); // answerShippingQuery ok=false
```

Query ids and `chat_id` are injected automatically. See [Payments](Payments) for the full lifecycle.

## Inline query results

```php
return $this->response->inlineResults(
    InlineResults::make()->article('1', 'Say hello', 'Hello there!')->cache(300)
);
```

Answers an `inline_query` update (`answerInlineQuery`); the `inline_query_id` is injected automatically. See [Inline Mode](Inline-Mode).

## Attach a keyboard

Chain `->keyboard()` **after** a content method (`text()`, `photo()`, `edit()`, etc.).
Calling it on an empty response throws `\LogicException`.

```php
use Wekser\Laragram\Telegram\Keyboards\InlineKeyboard;

return $this->response
    ->text('Choose an option:')
    ->keyboard(
        InlineKeyboard::make()
            ->button('Option A', 'opt_a')
            ->button('Option B', 'opt_b')
            ->toArray()
    );
```

## Disable the link preview

Chain `->noPreview()` **after** a content method to suppress the preview card Telegram
renders for the first link in a message (`link_preview_options.is_disabled`):

```php
return $this->response->text("See {$url}")->noPreview();
return $this->response->edit('Updated, link below')->noPreview();
```

Only `sendMessage` and `editMessageText` carry link previews, so `noPreview()` is valid
after `text()`, `edit()`, and a `view()` whose directory holds no media component. Calling
it on an empty response — or after `photo()`, `answer()`, `delete()`, or a media view —
throws `\LogicException` rather than silently sending a parameter Telegram ignores.

> Telegram deprecated `disable_web_page_preview`; Laragram writes the modern
> `link_preview_options` field. For the other preview options (`url`, `prefer_small_media`,
> `show_above_text`) call the API directly — `BotAPI` passes any parameter through.

## Send into a forum topic

Chain `->thread()` **after** a content method, like `keyboard()`. A reply to a message
that arrived in a forum topic already goes back into that topic — `thread()` is only
needed to override that:

```php
$this->response->text('Logged')->thread(7);           // into topic 7
$this->response->text('Announcement')->thread(null);  // into the General topic
```

See [Group Chats & Forum Topics](Group-Chats-and-Topics).

## Redirect (change station)

Set the user's next station after this response:

```php
return $this->response
    ->text('Enter your email:')
    ->redirect('awaiting_email');
```

See [Stations](Stations) for the full state machine explanation.

## Multiple messages

Return an **array** of responses from a controller to send several messages in reply to one update. Each is delivered as a separate Bot API call, in order:

```php
return [
    $this->response->text('First message'),
    $this->response->photo($fileId, caption: 'A picture'),
    $this->response->text('Last one')->redirect('home'),
];
```

- The next station comes from the last response that calls `->redirect()` (last-write-wins); if none do, the station is unchanged.
- If one message fails to send, the rest still go out — unless the user is unreachable (blocked, deactivated, chat gone) or the network to Telegram is down (`TransportException`, already retried by `BotClient`), in which case the batch stops there.

> **Each content method returns a fresh `BotResponse`.** `text()`, `view()`, `photo()`, `answer()`, `edit()`, `delete()`, `react()`, `invoice()`, `inlineResults()`, the checkout/shipping answers, the media methods and `action()` each return a **new** instance, so several of them collect into distinct messages even when built through the `BotResponse` facade (which resolves a shared singleton). Modifier methods — `keyboard()`, `thread()`, `noPreview()`, `redirect()`, `setUser()` — mutate and return the same instance, so chaining like `->text(...)->keyboard(...)->redirect(...)` works unchanged.
