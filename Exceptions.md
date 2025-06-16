## Path
- app/Exceptions

## Namespace
- App\Exceptions

## Content

### ForbiddenActionException

```php
class ForbiddenActionException extends HttpException {
    public function __construct(string $message = 'Forbidden') {
        parent::__construct(HttpStatus::FORBIDDEN_403->value, $message);
    }
}
```

Thrown when a route's permission check fails (used in [Traits](Traits#validatespermissions) middleware).