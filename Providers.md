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

The ApiServiceProvider already comes with a binding of the [`ApiResourceFormatter`](Contracts#ApiResourceFormatter) class to a [`DefaultApiResourceFormatter`](Resources#DefaultApiResourceFormatter) class. This is a core feature of the Laravel JWT API Skeleton project, since it lets developers to switch to any other Resource to format the API response without the need to modify other parts of the project.

For example, the same project could handle different response structures depending of certain conditions:

```php
// App\Providers\ApiServiceProvider.php

class ApiServiceProvider extends ServiceProvider {

    public function register(): void {
        if (request()->is('api/*')) {
            $this->app->bind(ApiResourceFormatter::class, DefaultApiResourceFormatter::class);
        } elseif (request()->is('partners/*')) {
            $this->app->bind(ApiResourceFormatter::class, ThirdPartyResourceFormatter::class);
        } else {
            $this->app->bind(ApiResourceFormatter::class, DebugApiResourceFormatter::class);
        }
    }
}
```

This way, when the [`ApiResponseService`](Services#apiresponseservice) requests for the injected dependency ApiResourceFormatter, Laravel's Service Container will respond with the right API formatter.

```php
class ApiResponseService implements ResponseFormatter {

    public function __construct(
        protected ApiResourceFormatter $formatter
    ) {
    }
}
```