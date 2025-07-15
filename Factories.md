## Path
- app/Framework/Factories

## Namespace
- App\Framework\Factories

## Content

### ApiResponseFactory

```php
class ApiResponseFactory {

    public static function make(): ApiResponseContract
}
```

Class that returns an ApiResponseService instance. Has the ability to switch between different response formats depending of the api version used. By default we provide two ApiResponseServices classes [`ApiV1ResponseService`](Services#ApiV1ResponseService) and [`ApiV2ResponseService`](Services#ApiV2ResponseService) to demonstrate how the app can handle multiple versions and provide different response formats.

## Examples

> {{app_url}}/api/v1/en/default-controller/response
```json
{
    "data": [
        {
            "id": 1,
            "name": "All Permissions",
            "guard_name": "api",
            "created_at": "2025-06-05T17:09:48.000000Z",
            "updated_at": "2025-06-05T17:09:49.000000Z",
            "pivot": {
                "role_id": 1,
                "permission_id": 1
            }
        }
    ],
    "message": "This response comes from the default controller."
}
```
<br>
<br>

> {{app_url}}/api/v2/en/default-controller/response
```json
{
    "meta": {
        "message": "This response comes from the default controller.",
        "status_code": 200
    },
    "payload": [
        {
            "id": 1,
            "name": "All Permissions",
            "guard_name": "api",
            "created_at": "2025-06-05T17:09:48.000000Z",
            "updated_at": "2025-06-05T17:09:49.000000Z",
            "pivot": {
                "role_id": 1,
                "permission_id": 1
            }
        }
    ]
}
```

Note how v1 produces a JSON response with `data` and `message` keys, while v2 produces a response with `meta` and `payload`.

This is a core feature of the Laravel JWT API Skeleton project, since it lets developers to switch to any other Resource to format the API response without the need to modify other parts of the project.