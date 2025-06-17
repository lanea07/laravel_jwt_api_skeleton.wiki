## Path
- app\Contracts

## Namespace
- App\Contracts

## Content

### ApiResourceFormatter

```php
/**
 * @param mixed $data Payload to send to frontend
 * @param string $message Message to send to frontend
 * @param bool $resetJWT Whether to regenerate and send JWT as cookie
 * @param ?Cookie $cookie Optional cookie to include
 * @param int $statusCode HTTP status code
 *
 * @return JsonResponse
 */
public function formatResponse(
    mixed $data = [],
    string $message = '',
    bool $resetJWT = false,
    ?Cookie $cookie = null,
    int $statusCode = 200
): JsonResponse;
```

Defines a customizable strategy for formatting API response output.


### ResponseFormatter

```php
/**
 * @param mixed $data Payload to send to frontend
 * @param string $message Message to send to frontend
 * @param HttpStatusCodes $httpCode HTTP status code
 * @param bool $resetJWT Indicates if JWT must be refreshed and sent to frontend
 * @param ?Cookie $cookie Optional cookie instance to append to the response
 *
 * @return JsonResource
 */
public function sendResponse(
    mixed $data = [],
    string $message = '',
    HttpStatusCodes $httpCode = HttpStatusCodes::OK_200,
    bool $resetJWT = false,
    ?Cookie $cookie = null
): JsonResource;
```

The `ResponseFormatter` interface defines a contract for formatting consistent API responses across the app.