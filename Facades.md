## Path
- app/Facades

## Namespace
- App\Facades

## Content

### ApiResponse

```php
class ApiResponse extends Facade {
    protected static function getFacadeAccessor(): string {
        return ApiResourceFormatter::class;
    }
}
```

Facade that resolves to the `ApiResourceFormatter` via Laravel’s service container.