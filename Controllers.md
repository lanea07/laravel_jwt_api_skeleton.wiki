## Path

- app/Framework/Controllers

## Namespace

- App\Framework\Controllers

## Content

### AuthController

The AuthController provides framework-level authentication functionality with comprehensive user management capabilities.

#### Methods

##### `login(Request $request)`

Authenticates a user and returns a JWT token.

```php
/**
 * Login user and return JWT token
 *
 * @param Request $request
 * @return JsonResponse
 */
public function login(Request $request)
```

**Request Body:**

```json
{
  "email": "user@example.com",
  "password": "password"
}
```

**Response:**

```json
{
    "success": true,
    "data": {
        "user": { ... },
        "token": "jwt_token_here"
    },
    "message": "Login successful"
}
```

##### `register(Request $request)`

Registers a new user in the system.

```php
/**
 * Register a new user
 *
 * @param Request $request
 * @return JsonResponse
 */
public function register(Request $request)
```

**Request Body:**

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password",
  "password_confirmation": "password"
}
```

##### `logout()`

Logs out the authenticated user by invalidating the JWT token.

```php
/**
 * Logout user and invalidate token
 *
 * @return JsonResponse
 */
public function logout()
```

##### `getUser()`

Returns the authenticated user's information.

```php
/**
 * Get authenticated user information
 *
 * @return JsonResponse
 */
public function getUser()
```

##### `updateUser(Request $request)`

Updates the authenticated user's profile information.

```php
/**
 * Update user profile
 *
 * @param Request $request
 * @return JsonResponse
 */
public function updateUser(Request $request)
```

#### Features

- **JWT Authentication**: Built-in JWT token handling
- **Validation**: Comprehensive request validation using Laravel Form Requests
- **API Responses**: Standardized JSON responses using the Framework's ApiResponse system
- **Permission Validation**: Integration with ValidatesPermissions trait
- **Error Handling**: Proper exception handling with meaningful error messages

#### Dependencies

- Uses `App\Framework\Enums\ResponseCode` for standardized response codes
- Uses `App\Framework\Traits\ValidatesPermissions` for permission checking
- Uses `App\Framework\Contracts\ApiResponseContract` for consistent responses
- Integrates with JWT authentication guard
