## Path
- app/Facades

## Namespace
- App\Facades

## Content

### ApiResponse

```php
class ApiResponse extends Facade {
    protected static function getFacadeAccessor(): string {
        return ApiResponseService::class;
    }
}
```

Facade that resolves to the `ApiResponseService` via Laravel’s service container.