## Path
- app/Services

## Namespace
- App\Services

## Content

### ApiResponseService

```php
public function sendResponse(
    mixed $data = [],
    string $message = '',
    HttpStatusCodes $httpCode = HttpStatusCodes::OK_200,
    bool $resetJWT = false,
    ?Cookie $cookie = null
): JsonResource
```

Injects and delegates to `ApiResourceFormatter`, returning a properly formatted `JsonResource`.