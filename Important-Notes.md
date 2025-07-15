## Requesting information

Maker sure all requests to the app contains the header `Accept: application/json` for a proper JSON response.

## Remove Registration Feature

For an entirely secure removal of the feature, remove the following:

From routes\api.php

```php
❌ remove this route...
Route::post('/register', [AuthController::class, 'register']);
```

From app\Framework\Controllers\AuthController.php

```php
❌ remove this function...
public function register(Request $request)
```

## Remove Profile Update Feature

For an entirely secure removal of the feature, remove the following:

From routes\api.php

```php
❌ remove this route...
Route::put('/user', [AuthController::class, 'updateUser'])->defaults('permissions', [1, 100]);
```

From app\Framework\Controllers\AuthController.php

```php
❌ remove this function...
public function updateUser(Request $request)
```