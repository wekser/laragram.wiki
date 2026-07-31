# Receiving Files

When a user sends the bot a photo, document, voice note, etc., the update carries a `file_id` — not the bytes. `MediaDownloader` closes the loop (it is the mirror image of [`MediaUploader`](Keyboards-and-Media#uploading-files-and-getting-a-file_id)): it calls `getFile` and fetches the file from Telegram's file storage.

## The fluent way: `BotRequest::file()`

```php
use Wekser\Laragram\Facades\BotResponse;
use Wekser\Laragram\Facades\BotRoute;

BotRoute::get('message', 'document')->call([FileController::class, 'receive']);

public function receive(BotRequest $request)
{
    $file = $request->file();                 // Support\IncomingFile or null

    if ($file === null) {
        return BotResponse::text('Please send me a file.');
    }

    $path  = $file->save('local', 'inbox/' . uniqid() . '.bin');  // store on a disk
    // or:
    $bytes = $file->bytes();                                       // raw bytes in memory

    return BotResponse::view('file.saved', ['path' => $path]);
}
```

`IncomingFile` methods: `id()` (the file_id), `bytes()`, `save(?string $disk = null, ?string $path = null)`. Disk defaults to `config('laragram.downloads.disk')`; path defaults to Telegram's basename for the file.

### Which field is picked

`BotRequest::fileId()` (used by `file()`) finds the file across the common media fields — `document` first, then `photo` (the **largest** size), `video`, `audio`, `voice`, `animation`, `video_note`, `sticker`. Both return `null` when the update carries no file.

## The service directly: `MediaDownloader`

```php
use Wekser\Laragram\Services\MediaDownloader;

public function __construct(private readonly MediaDownloader $downloader) {}

$info  = $this->downloader->getFile($fileId);            // Telegram File object (file_path, file_size, ...)
$bytes = $this->downloader->download($fileId);           // raw bytes
$path  = $this->downloader->save($fileId, 's3', 'kyc/doc.pdf');  // → stored path
```

Also available via the container alias: `app('laragram.downloader')`.

## Routing media messages

A photo/document message usually has no `text`, so match it with a listener override — the route matches when the field is present:

```php
BotRoute::get('message', 'photo')->call([FileController::class, 'photo']);
BotRoute::get('message', 'document')->call([FileController::class, 'document']);
```

In a [scene](Scenes) step, use `->expectPhoto()` to collect a photo's file_id as the step answer.

## Security & limits

- The download URL host is pinned to `api.telegram.org`, and a Telegram-supplied `file_path` containing `..` or a URL scheme is rejected — no SSRF.
- `downloads.max_size` caps the downloaded byte size (default 20 MB — Telegram's own `getFile` limit; `0` disables the check).
- A missing `file_path` in the `getFile` response (file too big or expired) throws.

```env
LARAGRAM_DOWNLOADS_DISK=local          # default Storage disk for save()
LARAGRAM_DOWNLOADS_MAX_SIZE=20971520   # bytes; 0 = unlimited
LARAGRAM_DOWNLOADS_TIMEOUT=30          # HTTP timeout, seconds
```

## Sending files back

To send a **local** file to a user, upload it first with [`MediaUploader`](Keyboards-and-Media#uploading-files-and-getting-a-file_id) to get a `file_id`, then pass that to `BotResponse::photo()` / `document()` / etc. A `file_id` received from a user can be re-sent as-is — no download/upload round-trip needed.
