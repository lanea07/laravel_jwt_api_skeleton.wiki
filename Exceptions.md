## Path
- app/Framework/Exceptions

## Namespace
- App\Framework\Exceptions

## Content

### ForbiddenActionException

Thrown when a route's permission check fails (used in [`ValidateActions`](Middlewares#ValidateActions) middleware).

### UnhandledExceptions

Custom exception handler that extends Laravel's Handler class to provide consistent API error responses. It automatically detects API requests and formats all unhandled exceptions using the ApiResponseFormatterService, ensuring a uniform error response structure across the entire application.