## Path
- app/Services

## Namespace
- App\Services

## Content

### ApiV1ResponseService

```php
class ApiV1ResponseService implements ApiResponseContract {
    public function sendResponse(mixed $data = [], string $message = '', HttpStatusCodes $httpCode = HttpStatusCodes::OK_200, bool $resetJWT = false, ?Cookie $cookie = null): JsonResponse
}
```

The v1 API response service is the responsible of building a standard response across the entire app as long as the [`ApiResponse`](Facades#ApiResponse) facade is used to send responses.

### ApiV2ResponseService

```php
class ApiV2ResponseService implements ApiResponseContract {
    public function sendResponse(mixed $data = [], string $message = '', HttpStatusCodes $httpCode = HttpStatusCodes::OK_200, bool $resetJWT = false, ?Cookie $cookie = null): JsonResponse
}
```

The v2 API response service is the responsible of building a standard response across the entire app as long as the [`ApiResponse`](Facades#ApiResponse) facade is used to send responses and the v2 version is specified in the request url.

## IMPORTANT

Note that every response service handles the `$resetJWT` parameter to generate a new cookie with a regenerated jwt token as part of the security of the app. If you plan to create new services to provide even more response formats, please make sure to add this feature in your service.

> v1 example

```php
public function sendResponse(mixed $data = [], string $message = '', HttpStatusCodes $httpCode = HttpStatusCodes::OK_200, bool $resetJWT = false, ?Cookie $cookie = null): JsonResponse {
    
    /*--- Handle token regeneration acordingly ---*/
    if ($resetJWT) {
        $token = Auth::refresh();
        $cookie = cookie('token', $token, env('COOKIE_LIFETIME', 60), null, null, true, true, false, 'Strict');
    }

    /*--- Generate your own payload ---*/
    $responsePayload = [
        'data' => $data,
        'message' => $message
    ];

    $response = response()->json($responsePayload, $httpCode->value);

    /*--- Include your cookie, either if it comes from the method signature or if you generated it ---*/
    if ($cookie) {
        $response->withCookie($cookie);
    }

    return $response;
}
```