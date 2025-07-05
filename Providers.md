## Path
- app/Providers

## Namespace
- App\Providers

## Content

### ApiServiceProvider

```php
class ApiServiceProvider extends ServiceProvider
{
    /**
     * Register services.
     */
    public function register(): void
    {
        $this->app->singleton('tempTable', function () {
            return new TempTableService();
        });
    }

    /**
     * Bootstrap services.
     */
    public function boot(): void
    {
        $request = request()->path();
        $this->app->bind(ApiResponseContract::class, function () use ($request) {
            return ApiResponseFactory::make($request);
        });
    }
}
```

Handles the registration of API-related bindings and locale initialization.

Note that we use the `request()->path()` helper to indicate the app response version as soon as the app is booted.
The ApiServiceProvider already comes with a binding of the [`ApiResponseContract`](Contracts#ApiResponseContract) class to the [`ApiResponseFactory`](Factories#ApiResponseFactory) class for an easy API response format swapping. Visit [`ApiResponseFactory`](Factories#apiresponsefactory) for more info.