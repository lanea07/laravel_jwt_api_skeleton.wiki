## Getting Started

### Framework Architecture

This Laravel JWT API skeleton features a **modular Framework architecture** where all reusable API components are organized in the `app/Framework/` directory. This structure promotes:

- **Modularity**: Clean separation between framework and business logic
- **Reusability**: Framework components can be easily shared across projects
- **Maintainability**: Centralized location for core API functionality
- **Scalability**: Easy to extend and customize for different projects

The Framework includes:
- **Contracts**: Service interfaces and API response contracts
- **Controllers**: Framework-level controllers (AuthController)
- **Enums**: Response codes, HTTP status codes, and other constants
- **Exceptions**: Custom exception handling
- **Facades**: Easy access to framework services
- **Factories**: Object creation patterns
- **Middleware**: Authentication and validation middleware
- **Providers**: Service registration and bootstrapping
- **Services**: Core business logic (response formatting, temp tables, etc.)
- **Traits**: Reusable functionality (permission validation)
- **ValueObjects**: Immutable data structures

### Setup Instructions

1. **Clone the repository**
2. **Install dependencies**
   ```sh
   composer install
   ```
3. **Copy environment file and configure this variables**
   ```sh
   cp .env.example .env
   ```
   ```
   DB_CONNECTION=
   DB_HOST=
   DB_PORT=
   DB_DATABASE=
   DB_USERNAME=
   DB_PASSWORD=
   AUTH_GUARD="api"
   ```
4. Generate App key
   ```sh
   php artisan key:generate
   ```
5. **Generate JWT Secret**
   ```sh
   php artisan jwt:secret
   ```
6. **Run migrations**
   ```sh
   php artisan migrate
   ```
7. **Start the server**
   ```sh
   php artisan serve
   ```
8. **Register your first user**
   ```curl
   curl

   curl --location '{{app_url}}/api/v1/en/register' \
   --header 'Content-Type: application/json' \
   --data-raw '{
        "name": "Super User",
        "email": "superuser@nomail.com",
        "password": "SuperPassword",
        "password_confirmation": "SuperPassword"
   }'
   ```
9. **Make your first request**
   ```curl
   curl

   curl --location '{{app_url}}/api/v1/en/login' \
   --header 'Content-Type: application/json' \
   --data-raw '{
        "email": "superuser@nomail.com",
        "password": "SuperPassword"
   }'
   ```
   ```curl
   curl

   curl --location '{{app_url}}/api/v1/en/default-controller/response'
   ```