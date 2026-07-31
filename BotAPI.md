# BotAPI — Direct Telegram Calls

`BotAPI` is a thin proxy that forwards any method call directly to the Telegram Bot API.

## Injecting BotAPI

```php
use Wekser\Laragram\BotAPI;

class MyController
{
    public function __construct(private readonly BotAPI $api) {}
}
```

Or resolve it on the fly:

```php
$api = app(BotAPI::class);
```

## Calling any Telegram method

Any method from the [Telegram Bot API](https://core.telegram.org/bots/api) works automatically:

```php
$this->api->sendMessage([
    'chat_id' => $user->uid,
    'text'    => 'Hello from BotAPI!',
]);

$this->api->getMe();

$this->api->banChatMember([
    'chat_id' => $chatId,
    'user_id' => $userId,
]);

$this->api->sendPoll([
    'chat_id'      => $user->uid,
    'question'     => 'Favourite colour?',
    'options'      => ['Red', 'Blue', 'Green'],
    'is_anonymous' => false,
]);
```

## Sending proactive messages (outside a request lifecycle)

```php
// In a queued job, scheduled command, etc.
$api = new BotAPI(config('laragram.telegram.token'));

$api->sendMessage([
    'chat_id' => $telegramUserId,
    'text'    => 'Your order has shipped!',
]);
```

## Uploading files

To send a local file, pass a `\CURLFile` object as the media parameter. cURL will automatically switch to `multipart/form-data`:

```php
$result = $this->api->sendPhoto([
    'chat_id' => $user->uid,
    'photo'   => new \CURLFile('/absolute/path/to/photo.jpg'),
    'caption' => 'Here you go!',
]);
```

For a higher-level API that returns just the `file_id` — useful when you want to cache the file for reuse — use `MediaUploader` instead. See [Keyboards & Media](Keyboards-and-Media#uploading-files-and-getting-a-file_id).

## Annotated methods (IDE autocomplete)

The class has ~80+ `@method` annotations grouped by category:

| Category | Examples |
|---|---|
| Bot info | `getMe()`, `logOut()`, `close()` |
| Messages | `sendMessage()`, `forwardMessage()`, `copyMessage()`, `deleteMessage()` |
| Editing | `editMessageText()`, `editMessageCaption()`, `editMessageReplyMarkup()` |
| Media | `sendPhoto()`, `sendAudio()`, `sendDocument()`, `sendVideo()`, `sendAnimation()`, `sendVoice()`, `sendMediaGroup()`, `sendSticker()` |
| Location & contact | `sendLocation()`, `sendVenue()`, `sendContact()` |
| Chat actions | `sendChatAction()`, `getChat()`, `getChatMember()` |
| Administration | `banChatMember()`, `unbanChatMember()`, `restrictChatMember()`, `promoteChatMember()` |
| Invite links | `createChatInviteLink()`, `approveChatJoinRequest()` |
| Polls | `sendPoll()`, `stopPoll()` |
| Callbacks & Inline | `answerCallbackQuery()`, `answerInlineQuery()` |
| Payments | `sendInvoice()`, `answerShippingQuery()`, `answerPreCheckoutQuery()` |
| Webhook | `setWebhook()`, `deleteWebhook()`, `getWebhookInfo()` |
