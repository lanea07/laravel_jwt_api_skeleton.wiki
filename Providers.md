## Path
- app/Providers

## Namespace
- App\Providers

## Content

### ApiServiceProvider

```php
class ApiServiceProvider extends ServiceProvider {
    
    public function register(): void {
        $this->app->bind(ApiResponseContract::class, function () {
            return ApiResponseFactory::make();
        });
    }

    public function boot(): void {
        App::setLocale(env('APP_LOCALE', 'es'));
    }
}
```

Handles the registration of API-related bindings and locale initialization.

The ApiServiceProvider already comes with a binding of the [`ApiResponseContract`](Contracts#ApiResponseContract) class to the [`ApiResponseFactory`](Factories#ApiResponseFactory) class for an easy API response format swapping. Visit [`ApiResponseFactory`](Factories#apiresponsefactory) for more info.