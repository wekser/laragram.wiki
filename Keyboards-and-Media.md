# Keyboards & Media

## InlineKeyboard (fluent builder)

Use in controllers when building keyboards programmatically:

```php
use Wekser\Laragram\Telegram\Keyboards\InlineKeyboard;

$markup = InlineKeyboard::make()
    ->button('Confirm', 'confirm')
    ->button('Cancel', 'cancel')
    ->row()
    ->href('Open site', 'https://example.com')
    ->webApp('Open Mini App', 'https://example.com/app')
    ->toArray();

return $this->response->text('Choose:')->keyboard($markup);
```

### Button types

| Method | Telegram field | Description |
|---|---|---|
| `->button(string $text, string $callbackData)` | `callback_data` | Fires a callback query |
| `->href(string $text, string $url)` | `url` | Opens a URL |
| `->webApp(string $text, string $url)` | `web_app` | Opens a Telegram Mini App |
| `->switchInline(string $text, string $query)` | `switch_inline_query_current_chat` | Switches to inline mode in current chat |
| `->switchInlineChosen(string $text, string $query)` | `switch_inline_query` | Switches to inline mode in a chosen chat |
| `->switchInlineChosenChat(string $text, string $query, ...)` | `switch_inline_query_chosen_chat` | Switch inline in a chat filtered by type (Bot API 6.7+) |
| `->loginUrl(string $text, string $url, ...)` | `login_url` | Telegram Login Widget |
| `->copyText(string $text, string $copyText)` | `copy_text` | Copies text to clipboard (Bot API 7.11+) |
| `->pay(string $text)` | `pay` | Pay button (invoices only, must be first) |
| `->callbackGame(string $text)` | `callback_game` | Launches a game (must be first button) |
| `->raw(array $button)` | — | Raw button array for advanced cases |
| `->row()` | — | Start a new keyboard row |

**Optional `style` / `icon` (Bot API 9.4+).** Every button method above (on **both**
`InlineKeyboard` and `ReplyKeyboard`) accepts two optional trailing arguments:

- `$style` — button color: the `Wekser\Laragram\Enums\ButtonStyle` enum, or the strings
  `primary` / `success` / `danger`. An unknown value throws `InvalidArgumentException`.
- `$icon` — a custom emoji id (`icon_custom_emoji_id`).

Both are merged into that single button and omitted when not given. Pass them positionally or by name:

```php
InlineKeyboard::make()
    ->button('Delete', 'remove', style: 'danger')
    ->button('Confirm', 'ok', ButtonStyle::Success, '5368324170671202286')
    ->toArray();
```

### Every inline button needs an action

Telegram accepts an `InlineKeyboardButton` only when it carries a **non-empty label**
*and* one action field (`callback_data`, `url`, `web_app`, `login_url`,
`switch_inline_query*`, `copy_text`, `pay`, `callback_game`). A button with just a
label makes the API reject the **whole message**:

```
Bad Request: can't parse InlineKeyboardButton: Text buttons are not allowed in the inline keyboard
```

The usual cause is a value that came out `null` or `''`:

```php
->href('Open the application', $application->url)   // $application->url === null
```

Laragram guards this on two levels:

- **The builders and the view helpers refuse to create such a button** —
  `InlineKeyboard::href()`, `button()`, `->raw()` and their `inline_keyboard.php`
  counterparts throw `InvalidArgumentException` naming the label, at the line that
  built it. Only `switchInline()` / `switchInlineChosen()` accept an empty value —
  an empty query is a documented use (it inserts just the bot's username).
- **`BotClient` drops what still reaches it.** A hand-built `reply_markup` array
  passed straight to `BotAPI::sendMessage()` never goes through a builder, so before
  sending, the client removes unusable buttons and any row they leave empty, logs a
  `warning` listing them, and sends the message anyway. Losing one button beats
  losing the notification.

Reply keyboards are unaffected — a `KeyboardButton` with nothing but `text` is valid.

So guard the value instead of the send:

```php
$keyboard = InlineKeyboard::make()->button('Details', "app_{$application->id}");

if ($application->url) {
    $keyboard->href('Open the application', $application->url);
}
```

### Buttons that open a user's profile

A `url` button pointing at `tg://user?id=<uid>` opens that user's profile — handy on
a notification posted to a staff group ("write to the applicant"). Telegram accepts
it only while the user's privacy settings allow links to their account; otherwise the
API rejects the **whole message**:

```
Bad Request: BUTTON_USER_PRIVACY_RESTRICTED
```

Whether a given user allows the link cannot be checked beforehand, so `BotClient`
handles the refusal itself: it drops every `tg://user?id=…` button (and any row left
empty), logs a `warning` naming them, and sends the message again. The notification
arrives without the profile button instead of not arriving at all. Nothing is sent
twice — the first request was refused. Other `tg://` links are left alone.

If the contact matters, give the reader a fallback that needs no button — the
username or a text mention in the message body:

```php
$keyboard = InlineKeyboard::make()->href('Write to the founder', "tg://user?id={$user->uid}");
$text = $user->username ? "Founder: @{$user->username}" : "Founder: {$user->first_name}";
```

### Pagination helper

```php
$markup = InlineKeyboard::paginate(
    items:          $products,       // array of ['text' => '...', 'data' => '...'] or strings
    page:           $currentPage,
    perPage:        5,
    callbackPrefix: 'products',      // generates 'products_1', 'products_2', etc.
)->toArray();
```

Adds `← page/total →` navigation automatically.

## InlineKeyboard (view component)

Use `inline_keyboard.php` inside a view directory for template-based keyboards:

```php
// resources/laragram/menu/inline_keyboard.php
button('Confirm', 'confirm');
href('Open site', 'https://example.com');
web_app('Open Mini App', 'https://example.com/app');
row();
button('Cancel', 'cancel');
```

The view component exposes the **same full button set** as the fluent builder (snake_case helpers):

| Helper | Telegram field |
|---|---|
| `button($text, $callbackData)` | `callback_data` |
| `href($text, $url)` | `url` |
| `web_app($text, $url)` | `web_app` |
| `login_url($text, $url, $forwardText = null, $writeAccess = false)` | `login_url` |
| `switch_inline($text, $query = '')` | `switch_inline_query_current_chat` |
| `switch_inline_chosen($text, $query = '')` | `switch_inline_query` |
| `switch_inline_chosen_chat($text, $query = '', $allowUserChats = false, $allowBotChats = false, $allowGroupChats = false, $allowChannelChats = false)` | `switch_inline_query_chosen_chat` |
| `copy_text($text, $copyText)` | `copy_text` |
| `pay($text)` | `pay` |
| `callback_game($text)` | `callback_game` |
| `row()` | — (start a new row) |

Each button helper also accepts optional trailing `style:` / `icon:` attributes (Bot API 9.4+),
the same as the fluent builder. The `style` field was added to `KeyboardButton` in the same
release, so `reply()` accepts them too:

```php
// resources/laragram/menu/inline_keyboard.php
button('Confirm', 'confirm', style: 'success');
button('Delete', 'delete', style: 'danger', icon: '5368324170671202286');
```

See [Views](Views) for the full view component system.

## ReplyKeyboard

```php
use Wekser\Laragram\Telegram\Keyboards\ReplyKeyboard;

$markup = ReplyKeyboard::make()
    ->button('Option A', style: 'primary')   // style/icon work here too (Bot API 9.4+)
    ->button('Option B')
    ->row()
    ->button('Help')
    ->resize()      // resize_keyboard: true
    ->oneTime()     // one_time_keyboard: true
    ->toArray();

return $this->response->text('Choose:')->keyboard($markup);
```

### Button types

Beyond plain text buttons, a reply keyboard can request data from the user in one tap:

| Method | Telegram field | Description |
|---|---|---|
| `->button(string $text)` | `text` | Sends its label back as a normal message |
| `->requestContact(string $text)` | `request_contact` | Shares the user's phone contact |
| `->requestLocation(string $text)` | `request_location` | Shares the user's current location |
| `->requestPoll(string $text, string $type = 'regular')` | `request_poll` | Prompts the user to create a poll (`regular` / `quiz`) |
| `->requestUser(string $text, int $requestId, bool $botRequired = false)` | `request_users` | Shares a chosen user (Bot API 6.5+) |
| `->requestChat(string $text, int $requestId, bool $channelOnly = false)` | `request_chat` | Shares a chosen chat (Bot API 6.5+) |
| `->raw(array $button)` | — | Raw button array for advanced cases |
| `->row()` | — | Start a new keyboard row |

The shared value arrives on the next update (`message.contact`, `message.location`, …). Read it in a controller with `$request->get('location')`, or in a [scene](Scenes) step with `->expectContact()` / `->expectLocation()`.

```php
// Ask for a location in one tap
return $this->response
    ->text('Where should we deliver?')
    ->keyboard(ReplyKeyboard::make()
        ->requestLocation('📍 Send my location')
        ->resize()->oneTime()
        ->toArray());
```

### Options

| Method | `ReplyKeyboardMarkup` field |
|---|---|
| `->resize()` | `resize_keyboard` |
| `->oneTime()` | `one_time_keyboard` |
| `->persistent()` | `is_persistent` |
| `->selective()` | `selective` |
| `->placeholder(string $text)` | `input_field_placeholder` |

## Remove ReplyKeyboard

```php
return $this->response->text('Keyboard removed')->keyboard(ReplyKeyboard::remove());
```

Inside a `reply_keyboard.php` view component the equivalent is the `remove_keyboard()` helper — see [Conditional keyboards](Views#conditional-keyboards).

## Empty keyboards

`keyboard()` ignores a builder that produced no buttons, so a keyboard assembled under conditions never sends an empty `reply_markup`:

```php
$keyboard = InlineKeyboard::make();

if ($user->isAdmin()) {
    $keyboard->button('Panel', 'admin');
}

return $this->response->text('Hi')->keyboard($keyboard->toArray());   // no markup for non-admins
```

`ReplyKeyboard::remove()` and `ForceReply` markups carry no buttons by design and always attach. Note that sending no `reply_markup` leaves a reply keyboard already on the user's screen in place — use `ReplyKeyboard::remove()` to clear it.

## ForceReply

Prompts the user to reply directly to the bot's message:

```php
use Wekser\Laragram\Telegram\Keyboards\ForceReply;

return $this->response
    ->text('Enter your name:')
    ->keyboard(ForceReply::make()->placeholder('Type your name…')->toArray());
```

| Method | Effect |
|---|---|
| `->placeholder(string $text)` | Input field placeholder |
| `->selective()` | Force reply only for mentioned users |

## MediaGroup

Send up to 10 photos/videos together:

```php
use Wekser\Laragram\BotAPI;
use Wekser\Laragram\Telegram\Media\MediaGroup;

$media = MediaGroup::make()
    ->photo('file_id_1', caption: 'First photo')
    ->photo('file_id_2')
    ->video('file_id_3')
    ->toArray();

// Use BotAPI directly — BotResponse has no sendMediaGroup shortcut
app(BotAPI::class)->sendMediaGroup([
    'chat_id' => $user->uid,
    'media'   => $media,
]);
```

## Uploading files and getting a file_id

`BotResponse` media methods (`photo()`, `document()`, etc.) accept a Telegram `file_id` or a public URL.
To send a **local file**, upload it first with `MediaUploader` and cache the returned `file_id`.

> **Why two steps?** `BotResponse` builds a JSON payload. Uploading bytes requires `multipart/form-data`, which is a different transport — so the upload happens as its own API call, and the `file_id` it returns is what the response carries. Cache that `file_id`: reusing it costs no upload at all.

### Inject MediaUploader

```php
use Wekser\Laragram\Services\MediaUploader;

class InvoiceController
{
    public function __construct(
        private readonly BotResponse    $response,
        private readonly MediaUploader  $uploader,
    ) {}

    public function send(BotRequest $request, User $user): BotResponse
    {
        $fileId = $this->uploader->upload(
            type:   'document',
            source: storage_path('invoices/2026-03.pdf'),
            chatId: $user->uid,
        );

        return $this->response->document($fileId, 'Your invoice is ready');
    }
}
```

Or resolve it on the fly:

```php
$uploader = app('laragram.media');
```

### Supported types

| `$type` | Telegram method | Response field |
|---|---|---|
| `photo` | `sendPhoto` | `photo[last].file_id` |
| `document` | `sendDocument` | `document.file_id` |
| `audio` | `sendAudio` | `audio.file_id` |
| `video` | `sendVideo` | `video.file_id` |
| `voice` | `sendVoice` | `voice.file_id` |
| `animation` | `sendAnimation` | `animation.file_id` |
| `video_note` | `sendVideoNote` | `video_note.file_id` |
| `sticker` | `sendSticker` | `sticker.file_id` |

### Source formats

| Source | Behaviour |
|---|---|
| Absolute local path | Uploaded as `multipart/form-data` via `CURLFile` |
| Public URL (`https://…`) | Telegram downloads it server-side |
| Anything else | Throws `\InvalidArgumentException` |

### Caching file_id

Once uploaded, Telegram stores the file permanently. Save the returned `file_id` and reuse it — no re-upload needed:

```php
// First request: upload + cache
$fileId = $this->uploader->upload('photo', storage_path('img/welcome.jpg'), $user->uid);
cache()->forever('welcome_photo_id', $fileId);

// Subsequent requests: instant, no upload
$fileId = cache('welcome_photo_id');
return $this->response->photo($fileId, 'Welcome!');
```

## Downloading files users send you

The reverse direction — turning an incoming file's `file_id` into bytes or a stored file — is covered by `MediaDownloader` and `BotRequest::file()`. See [Receiving Files](Receiving-Files).
