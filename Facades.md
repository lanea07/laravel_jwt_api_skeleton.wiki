## Path
- app/Framework/Facades

## Namespace
- App\Framework\Facades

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


### TempTable

```php
class TempTable extends Facade {

    protected static function getFacadeAccessor(): string {
        return 'tempTable';
    }
}
```

Facade that resolves to the [`TempTableService`](Services#TempTableService) via Laravel’s service container.