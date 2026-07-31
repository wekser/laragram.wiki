# Payments (Telegram Stars & fiat)

Laragram covers the full Telegram payment lifecycle: send an invoice, answer the pre-checkout / shipping steps, handle the completed payment, refund. Works for both **Telegram Stars** (`XTR`) and fiat currencies (Telegram Payments 2.0).

## 1. Send an invoice

Build the invoice with the fluent `Invoice` builder and return it via `BotResponse::invoice()` — the recipient `chat_id` is injected automatically, like any other send:

```php
use Wekser\Laragram\Facades\BotResponse;
use Wekser\Laragram\Telegram\Payments\Invoice;
use Wekser\Laragram\Telegram\Keyboards\InlineKeyboard;

// Telegram Stars
return BotResponse::invoice(
    Invoice::make()
        ->title('Pro subscription')
        ->description('1 month of Pro access')
        ->payload('sub_42')                 // your internal order id
        ->stars(500, 'Pro access')          // currency XTR, one whole-number price
)->keyboard(InlineKeyboard::make()->pay('Pay ⭐500')->toArray());

// Fiat
return BotResponse::invoice(
    Invoice::make()
        ->title('T-shirt')->description('Laragram tee')->payload('order_1')
        ->currency('USD')
        ->price('T-shirt', 1999)            // smallest unit: cents
        ->price('Shipping', 499)
        ->providerToken(config('laragram.payments.provider_token'))
        ->flexible()                        // price depends on shipping → shipping_query
);
```

**Amounts are in the currency's smallest unit** — cents for fiat, whole stars for `XTR`.

Optional builder methods: `photo()`, `needName()`, `needPhoneNumber()`, `needEmail()`, `needShippingAddress()`, `flexible()`, `maxTip()`, `suggestedTips()`, `startParameter()`, `providerData()`. Fiat invoices fall back to `payments.currency` / `payments.provider_token` config when unset; Stars ignore both. `toArray()` validates required fields and throws `\InvalidArgumentException` on a misbuilt invoice.

> A `pay()` button must be the **first** button of the inline keyboard.

## 2. Answer the checkout steps

Telegram sends a `pre_checkout_query` (and, for `flexible()` invoices, a `shipping_query`) before charging. Answer within 10 seconds:

```php
use Wekser\Laragram\Facades\BotRoute;

BotRoute::get('pre_checkout_query')->call(function (BotRequest $request) {
    $query = $request->preCheckoutQuery();   // currency, total_amount, invoice_payload, ...

    return Order::isPayable($query['invoice_payload'])
        ? BotResponse::approveCheckout()
        : BotResponse::declineCheckout('This item is no longer available.');
});

BotRoute::get('shipping_query')->call(function (BotRequest $request) {
    return BotResponse::approveShipping([
        ['id' => 'std', 'title' => 'Standard', 'prices' => [['label' => 'Post', 'amount' => 499]]],
    ]);
    // or: BotResponse::declineShipping('We do not deliver to your region.');
});
```

The `pre_checkout_query_id` / `shipping_query_id` are injected automatically. Both update types match routes on the `invoice_payload` listener field, so you can split handlers per product: `->contains('sub_{plan}')`.

## 3. Handle the completed payment

A completed payment arrives as a `successful_payment` **field on a `message` update** — route it with the listener override:

```php
BotRoute::get('message', 'successful_payment')->call([ShopController::class, 'paid']);

public function paid(BotRequest $request)
{
    $payment = $request->successfulPayment();
    // ['currency' => 'XTR', 'total_amount' => 500, 'invoice_payload' => 'sub_42',
    //  'telegram_payment_charge_id' => '...', ...]

    return BotResponse::view('payment.done');
}
```

### The `PaymentReceived` event

Independently of routing, **every** completed payment fires `Wekser\Laragram\Events\PaymentReceived` (on both the sync and queued paths) — so you can grant the entitlement from one listener without wiring a route:

```php
use Wekser\Laragram\Events\PaymentReceived;

Event::listen(function (PaymentReceived $event) {
    // $event->user (Laragram User), $event->payment (raw array)
    // Accessors: invoicePayload(), chargeId(), totalAmount(), currency(), isStars()
    Subscription::activate($event->user, $event->invoicePayload());
});
```

Dispatch is guarded — a faulty listener never breaks update processing.

### Payment history (opt-in)

Set `LARAGRAM_PAYMENTS_STORE=true` and publish the migrations (`php artisan vendor:publish --tag=laragram-migrations` includes `create_laragram_payments_table`) to persist every payment to `laragram_payments` (`Models\Payment`). Writes are keyed on `telegram_payment_charge_id` via `updateOrCreate`, so redelivered updates never duplicate rows. Requires the `database` auth driver. The `PaymentReceived` event fires regardless of this flag.

## 4. Outbound actions: links, refunds, statement

Direct API calls (not webhook answers) live on the `Services\Payments` service (container alias `laragram.payments`):

```php
use Wekser\Laragram\Services\Payments;

public function __construct(private readonly Payments $payments) {}

$url  = $this->payments->invoiceLink(Invoice::make()->...);   // createInvoiceLink — shareable URL
$ok   = $this->payments->refund($user->uid, $chargeId);       // refundStarPayment (Stars only)
$page = $this->payments->starTransactions(offset: 0);         // getStarTransactions — the bot's Stars statement
```

## Configuration

```env
LARAGRAM_PAYMENT_PROVIDER_TOKEN=    # fiat provider token from @BotFather; Stars need none
LARAGRAM_PAYMENT_CURRENCY=USD      # fiat fallback currency
LARAGRAM_PAYMENTS_STORE=false      # persist payments to laragram_payments
```

## Testing

`BotUpdateFactory` builds all the payment updates for [InteractsWithBot](Testing) flows:

```php
$this->botReceives(BotUpdateFactory::preCheckoutQuery(payload: 'sub_42', totalAmount: 500));
$this->assertBotRepliedWith('answerPreCheckoutQuery');

$this->botReceives(BotUpdateFactory::successfulPaymentMessage(payload: 'sub_42'));
$this->botReceives(BotUpdateFactory::shippingQuery(payload: 'order_1'));
```
