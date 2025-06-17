## Path
- app/Http/Resources

## Namespace
- App\Http\Resources

## Content

### DefaultApiResourceFormatter

```php
/**
 * @param mixed $data
 * @param string $message
 * @param bool $resetJWT
 * @param ?Cookie $cookie
 * @param int $statusCode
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

Default implementation of [`ApiResourceFormatter`](Contracts#ApiResourceFormatter) using Laravel's `JsonResponse`.


### DefaultResponseResource

```php
public function toArray(Request $request): array;
public function withResponse($request, $response): void;
```

A resource wrapper used to attach standard metadata (`message`, `data`) and set status codes or cookies in the response. Methods <a href="https://laravel.com/docs/12.x/eloquent-resources#writing-resources" target="_blank">`toArray()`</a> and <a href="https://laravel.com/docs/12.x/eloquent-resources#resource-responses" target="_blank">`withResponse()`</a> are explained in Laravel's Resources documentation.