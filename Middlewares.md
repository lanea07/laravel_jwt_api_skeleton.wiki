## Path
- app/Framework/Middleware

## Namespace
- App\Framework\Middleware

## Content

### FormatApiResponse

Middleware that automatically formats all API responses to ensure consistency across the application. Applied to all API routes by default.

### JwtMiddleware

Middleware responsible of validating JWT token prior to any interaction. Rejects requests with invalid tokens.

### SetLocale

Intercepts language parameter in the url and prepares the app to handle the localization acordingly. Defaults to `config('app.fallback_locale')` if supplied language in url is not configured.

Example:
> {{app_url}}/api/v1/**`en`**/login

### ValidateActions

Using the `Spatie/laravel-permission` package, this middleware checks the user permissions for every route passed in the ->defaults method. Uses the `hasPermissions` method defined in the [`ValidatesPermissions`](Traits#ValidatesPermissions) trait to check the permissions and throws a [`ForbiddenActionException`](Exceptions#ForbiddenActionException) if user is not granted with the required permission.

### ValidateApiVersion

Reads every requests' url in search for the `{version}` parameter and compares against a given API versions list. If the API is not allowed it rejects the request.

Example:
> {{app_url}}/api/**`v1`**/en/login

Api version unsupported
```json
{
    "data": {
        "message": "Unsupported API version",
        "supported_versions": [
            "v1",
            "v2"
        ]
    },
    "message": "Unsupported API version"
}
```