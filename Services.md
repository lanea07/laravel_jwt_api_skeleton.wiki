## Path
- app/Framework/Services

## Namespace
- App\Framework\Services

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

#### IMPORTANT

Note that every ApiV1ResponseService and ApiV2ResponseService response service handles the `$resetJWT` parameter to generate a new cookie with a regenerated jwt token as part of the security of the app. If you plan to create new services to provide even more response formats, please make sure to add this feature in your service.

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


### TempTableService

```php
class TempTableService {
    
    protected string $tableName;
    protected Builder $builder;

    public function create(string $tableName, string|array $schema): static

    protected function buildSchemaFromArray(array $schema): string

    public function insert(array $data): static

    public function update(array $where, array $data): static

    public function delete(array $where): static

    public function truncate(): static

    public function drop(): static

    public function get(): \Illuminate\Support\Collection

    public function first(): ?object

    public function exists(): bool

    public function count(): int

    public function query(): Builder

    public function reset(): static

    public function join(string $table, \Closure|string $first, ?string $operator = null, ?string $second = null, string $type = 'inner', bool $where = false): static

    public function leftJoin(string $table, string|\Closure $first, ?string $operator = null, ?string $second = null): static

    public function rightJoin(string $table, string|\Closure $first, ?string $operator = null, ?string $second = null): static

    public function crossJoin(string $table, ?string $first = null, ?string $second = null): static

    public function __call(string $method, array $arguments): mixed
}

```
<br>
Utility Service that provides a QueryBuilder-like approach to creating temporary tables for single request use. In DefaultController we provided an example of how to create and use temporary tables with a join to users table.

#### Example
```php
public function tempTableExample() {
    $result = TempTable::create('temp_table', [
        new TempTableColumn(
            name: 'id',
            type: 'int',
            options: 'NOT NULL AUTO_INCREMENT PRIMARY KEY'
        ),
    ])
        ->insert([
            ['id' => 1],
            ['id' => 2],
            ['id' => 3],
        ])
        ->select('t.id', 'u.id', 'u.name')
        ->from('temp_table as t')
        ->join('users as u', 't.id', '=', 'u.id')
        ->get();
    return ApiResponse::sendResponse($result);
}
```

### ApiResponseFormatterService

```php
class ApiResponseFormatterService {
    public function formatResponse(mixed $data = [], string $message = '', HttpStatusCodes $httpCode = HttpStatusCodes::OK_200, bool $resetJWT = false, ?Cookie $cookie = null): JsonResponse
    
    public function isApiRequest(Request $request): bool
    
    public function mapStatusCodeToEnum(int $statusCode): HttpStatusCodes
}
```

The ApiResponseFormatterService is a shared service used by both API response services (v1 and v2) to provide consistent response formatting across different API versions. It centralizes common response handling logic including JWT token regeneration, cookie management, and status code mapping.

This service is also used by the Framework's UnhandledExceptions class to ensure consistent error response formatting.