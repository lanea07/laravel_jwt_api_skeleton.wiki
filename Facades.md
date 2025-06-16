## Path
- app\Facades

## Namespace
- App\Facades

## Content

### ApiResponse
The facade that provides quick access to the standard API response service. It returns an instance of the `ApiResponseService` class.

##### Usage
Import the facade at the top of your controller, or the file where you need to dispatch a response. Then use the sendResponse method passing the needed values and return the Facade.
```php
<?php

namespace App\Http\Controllers;

use App\Enums\HttpStatusCodes;
use App\Facades\ApiResponse;
use Illuminate\Support\Facades\Auth;

class DefaultController extends Controller {
    
    public function index() {
        $payload = [ 'whatever' => 'the payload is' ];
        return ApiResponse::sendResponse($permissions, __('controllers/default_controller.default_controller_response'), HttpStatusCodes::OK_200, true);
    }
}

```