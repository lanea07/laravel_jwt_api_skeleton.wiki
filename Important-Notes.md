## Remove Registration Feature

routes\api.php

```php
❌ 
Route::post('/register', [AuthController::class, 'register']);

```