First, you need to install the package via Composer:

```winbatch
composer require wekser/laragram
```

In **Laravel 5.5+**, the service provider and facade will automatically get registered.

For **Lumen** need register the service provider and facades, and also enable Eloquent in `bootstrap/app.php`:

```php
/*
|--------------------------------------------------------------------------
| Create The Application
|--------------------------------------------------------------------------
*/

$app->withFacades(true, [
    'Wekser\Laragram\Facades\BotAuth' => 'BotAuth',
    'Wekser\Laragram\Facades\BotClient' => 'BotClient',
    'Wekser\Laragram\Facades\BotResponse' => 'BotResponse',
]);

$app->withEloquent();

/*
|--------------------------------------------------------------------------
| Register Service Providers
|--------------------------------------------------------------------------
*/

$app->register(Wekser\Laragram\Providers\LaragramServiceProvider::class);
```

Run setup Laragram for publish the config, migrations and routes files:

```winbatch
php artisan laragram:install
```

Finally, you need to run the `migrate` command:

```winbatch
php artisan migrate
```

### Bot Example

This is package includes a working example of the chatbot! To install it, run the Artisan command:

```winbatch
php artisan laragram:publish
```