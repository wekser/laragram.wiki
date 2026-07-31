# Views

## Overview

A view in Laragram is a **directory** under `resources/laragram/`. Each component of the Telegram message lives in its own PHP file inside that directory. The directory name uses dot notation (dots become subdirectory separators).

```
resources/laragram/
└── welcome/
    ├── text.php               ← message text
    ├── inline_keyboard.php    ← inline keyboard buttons
    └── reply_keyboard.php     ← reply keyboard buttons (cannot coexist with inline)
```

## Creating a view

```bash
php artisan laragram:make:view welcome
```

## Rendering a view from a controller

```php
return $this->response->view('welcome', ['name' => $user->first_name]);

// With a custom parse mode (HTML is the default)
return $this->response->view('welcome', ['name' => $user->first_name], 'MarkdownV2');

// Disable escaping (pre-formatted content)
return $this->response->view('welcome', [], null);
```

## Component files

### `text.php` — message text

The default parse mode is `HTML`, so you can write formatting markup (`<b>`, `<i>`, `<a href>`, …) directly as static text. Use the two interpolation forms for dynamic values:

```
{{-- Notes for whoever edits this view next. Never sent. --}}
Hello, <b>{{ $name }}</b>!
Your balance: {{ number_format($balance, 2) }}
{!! __('laragram.welcome.body') !!}
```

- **Static text** (your own `<b>…</b>` markup) is emitted **verbatim** — it renders as formatting.
- `{{-- comment --}}` — removed at compile time. It is stripped **before** anything else, so a comment may safely contain `{{ }}` / `{!! !!}` examples: they are never compiled and never sent.
- `{{ expr }}` — the value is **escaped** for the active parse mode. Use for untrusted/user data so it cannot break formatting or inject markup.
- `{!! expr !!}` — the value is emitted **raw, unescaped**. Use only for trusted, already-formatted content such as translation strings (`{!! __('...') !!}`) that themselves contain `<b>` / `<i>` markup.

Variables from the `$data` array are extracted into scope — use `$name` directly, not `$data['name']`. The authenticated `User` is available as `$user`.

**A translation with placeholders is mixed-trust.** The template is yours; the substituted value usually is not — and `__()` interpolates `:placeholder` values **without escaping them**. So a translation that carries its own markup has to be output raw, but each value you substitute into it must be escaped yourself with Laravel's `e()`:

```
{!! __('laragram.order.placed', ['address' => e($address)]) !!}   ✅
{!! __('laragram.order.placed', ['address' => $address]) !!}      ❌
```

Without the `e()`, an address containing `<` makes Telegram reject the send with `400 Bad Request: can't parse entities`, and a crafted value injects an `<a href>` into a message the user sees as coming from your bot. (Wrapping the whole call in `{{ }}` instead is safe, but it also escapes the translation's own `<b>` markup, so the formatting is lost.)

**Auto-escaping:** only `{{ }}` interpolated values are escaped — static template text, `{!! !!}` output and anything `__()` substitutes are sent verbatim. Do not manually escape `{{ }}` values — it will double-escape; *do* escape values you pass into a `{!! !!}` expression. Pass `null` as `$format` to `view()` to disable escaping entirely and send pre-formatted content as-is.

A `text.php` that renders to nothing throws a `LogicException` rather than sending an empty message, as does an empty `media.php` or single-media component. The keyboard components are deliberately exempt — see [Conditional keyboards](#conditional-keyboards).

### `photo.php`, `video.php`, `document.php`, `audio.php`, `voice.php`, `animation.php`, `sticker.php`, `video_note.php` — single media

The file should contain just the `file_id` or URL (template syntax works here too):

```
{{ $data['photo_id'] }}
```

The presence of this file determines the Telegram method used (`sendPhoto`, `sendVideo`, etc.). Only one media component may be present per directory.

### `media.php` — media group (sendMediaGroup)

Use the `photo()` and `video()` global helpers:

```php
<?php

photo($data['cover_id'], caption: 'Cover');
video($data['clip_id']);
```

Minimum 2, maximum 10 items.

### `inline_keyboard.php` — inline keyboard

Use the global button helpers — the view component exposes the **same full button set** as the fluent builder (snake_case):

```php
<?php

button('Confirm', 'confirm');
button('Cancel', 'cancel');
row();
href('Open site', 'https://example.com');
web_app('Open Mini App', 'https://example.com/app');
```

| Helper | Telegram button type |
|---|---|
| `button(string $text, string $callbackData)` | `callback_data` |
| `href(string $text, string $url)` | `url` |
| `web_app(string $text, string $url)` | `web_app` |
| `login_url(string $text, string $url, $forwardText = null, $writeAccess = false)` | `login_url` |
| `switch_inline(string $text, string $query = '')` | `switch_inline_query_current_chat` |
| `switch_inline_chosen(string $text, string $query = '')` | `switch_inline_query` |
| `switch_inline_chosen_chat(string $text, string $query = '', $allowUserChats = false, $allowBotChats = false, $allowGroupChats = false, $allowChannelChats = false)` | `switch_inline_query_chosen_chat` |
| `copy_text(string $text, string $copyText)` | `copy_text` |
| `pay(string $text)` | `pay` |
| `callback_game(string $text)` | `callback_game` |
| `row()` | start a new button row |

Every button helper also accepts optional trailing `style:` (`primary` / `success` / `danger`, or a `Wekser\Laragram\Enums\ButtonStyle` case) and `icon:` (custom emoji id) attributes (Bot API 9.4+) — merged into that single button and omitted when not given:

```php
button('Confirm', 'confirm', style: 'success');
button('Delete', 'delete', style: 'danger', icon: '5368324170671202286');
```

### `reply_keyboard.php` — reply keyboard

```php
<?php

resize();
one_time();

reply('Option A');
reply('Option B');
row();
reply('Help');
```

| Helper | Effect |
|---|---|
| `reply(string $text)` | add a keyboard button |
| `row()` | start a new row |
| `resize()` | sets `resize_keyboard: true` |
| `one_time()` | sets `one_time_keyboard: true` |
| `remove_keyboard(bool $selective = false)` | sets `remove_keyboard: true` — clears the keyboard on screen |

`reply()` accepts the same optional trailing `style:` / `icon:` attributes as the inline helpers — the `style` field was added to `KeyboardButton` in Bot API 9.4 as well.

`inline_keyboard.php` and `reply_keyboard.php` cannot coexist in the same view directory.

## Conditional keyboards

A keyboard component is ordinary PHP, so its buttons can sit behind conditions. When no branch fires, the component renders empty — **that is not an error**: the message is sent without a keyboard.

```php
<?php
// inline_keyboard.php
button('Open', 'open');

if ($user->isAdmin()) {
    row();
    button('Panel', 'admin');
}
```

The same rule applies to the programmatic path: `BotResponse::keyboard()` ignores a builder result with no buttons (`InlineKeyboard::make()->toArray()`), so a conditionally-built keyboard never sends an empty `reply_markup`. `ForceReply` and `ReplyKeyboard::remove()` markups carry no buttons by design and always attach.

**A reply keyboard is sticky.** Omitting the markup leaves the keyboard already shown to the user on screen, so an empty `reply_keyboard.php` does *not* hide it — call `remove_keyboard()` when you want it gone:

```php
<?php
// reply_keyboard.php
if ($station === 'menu') {
    reply('Order');
    reply('Help');
} else {
    remove_keyboard();
}
```

An explicit `remove_keyboard()` wins over any button the same component added.

What still throws is a view that ends up with **nothing to send** — no `text.php` and no media component, e.g. a view whose only component is a keyboard:

```
View [.../resources/laragram/menu] produced no content. Add a text.php, or a media component.
```

## Variables available in view files

| Variable | Description |
|---|---|
| `$name`, `$balance`, … | Keys from the `$data` array, extracted into scope |
| `$user` | The authenticated `User` model |

## Dot notation

Dots in the view name map to subdirectories:

```php
$this->response->view('menu.main', $data);
// resolves to: resources/laragram/menu/main/
```
