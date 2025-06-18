## Path
- app/Facades

## Namespace
- App\Facades

## Content

### ApiResponse

```php
class ApiResponse extends Facade {
    
    protected static function getFacadeAccessor(): string {
        return ApiResponseContract::class;
    }
}
```

Facade that resolves to the [`ApiResponseContract`](Contracts#apiresponsecontract) via Laravel’s service container.