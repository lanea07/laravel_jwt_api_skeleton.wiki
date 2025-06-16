## Path
- app/Providers

## Namespace
- App\Providers

## Content

### ApiServiceProvider

```php
public function register(): void {
    $this->app->bind(ApiResourceFormatter::class, DefaultApiResourceFormatter::class);
}

public function boot(): void {
    App::setLocale(env('APP_LOCALE', 'es'));
}
```

Handles the registration of API-related bindings and locale initialization.