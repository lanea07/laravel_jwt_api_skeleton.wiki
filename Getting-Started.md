## Getting Started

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
   AUTH_GUARD=
   AUTH_PASSWORD_BROKER=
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