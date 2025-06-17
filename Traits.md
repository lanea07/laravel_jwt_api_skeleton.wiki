## Path
- app/Traits

## Namespace
- App\Traits

## Content

### ValidatesPermissions

```php
/**
 * Validates user permissions against the provided list.
 *
 * @param array $permissions IDs of required permissions
 * @param bool $endSession Whether to throw an exception if validation fails
 *
 * @return array Matching permission IDs
 *
 * @throws ForbiddenActionException
 */
public static function hasPermissions(array $permissions, bool $endSession = false)
```
Trait uses <a href="https://spatie.be/docs/laravel-permission/v6/introduction" target="_blank" rel="noopener noreferrer">`Spatie/laravel-permission`</a> package, so make sure the package is installed and configured.