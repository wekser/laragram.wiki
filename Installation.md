First, you need to install the package via Composer:

```winbatch
composer require wekser/laragram
```

In **Laravel 5.5+**, the service provider and facade will automatically get registered.

For **Lumen** need register the service provider and facades, and also enable Eloquent in `bootstrap/app.php`:

```php
$app->withFacades(true, [
    'Wekser\Laragram\Facades\BotAuth' => 'BotAuth',
    'Wekser\Laragram\Facades\BotClient' => 'BotClient',
    'Wekser\Laragram\Facades\BotResponse' => 'BotResponse',
]);

$app->withEloquent();

$app->register(Wekser\Laragram\Providers\LaragramServiceProvider::class);
```

Run setup Laragram for publish the config, controller, migration, route and view files:

```winbatch
php artisan laragram:install
```

Finally, you need to run the `migrate` command:

```winbatch
php artisan migrate
```

### The first installation already includes a working example of the chatbot!