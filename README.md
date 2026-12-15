# Portfolio API and back office

Laravel 10 application with two sides: a private admin area to manage portfolio projects, and a public JSON API that a separate front end reads.

The front end is [vite-boolfolio](https://github.com/SimoneCerri/vite-boolfolio), a Vue 3 app.

![The admin area: projects, types and technologies](docs/preview.webp)

```mermaid
flowchart LR
  admin([Admin]) -->|login| office[Blade back office]
  visitor([Visitor]) --> front[vite-boolfolio<br/>Vue 3]
  front -->|GET projects<br/>POST contacts| api[JSON API]
  office --> db[(MySQL)]
  api --> db
  api -->|new contact| mail[Email to the admin]
```

## What it does

- Create, edit and delete projects, types and technologies, with pagination and slugs in the URLs.
- Upload a project image. The old file is deleted when it is replaced or the project is removed.
- Validate admin input with Form Requests.
- Publish the projects as JSON, with their type and technologies.
- Save each contact request and email it to the admin.
- Login, registration, password reset and profile pages from Laravel Breeze.

## API

| Method | Endpoint | Result |
| --- | --- | --- |
| `GET` | `/api/projects` | Projects, 5 per page (`?page=2`) |
| `GET` | `/api/projects/{id}` | One project |
| `POST` | `/api/contacts` | Saves `name`, `email` and `message`, then sends the email |

```bash
curl http://127.0.0.1:8000/api/projects/1
```

```json
{
  "success": true,
  "response": {
    "id": 1,
    "title": "distinctio veritatis velit",
    "slug": "distinctio-veritatis-velit",
    "type": null,
    "technologies": []
  }
}
```

The example is shortened. Every answer has a `success` field, and failed validation returns the messages per field in `errors`.

## Data model

```mermaid
erDiagram
  TYPES |o--o{ PROJECTS : "has"
  PROJECTS }o--o{ TECHNOLOGIES : "uses"
  LEADS {
    string name
    string email
    text message
  }
```

Deleting a type keeps its projects and clears their type. Deleting a project or a technology removes only the link between them.

## Stack

PHP 8.1, Laravel 10, MySQL, Eloquent, Blade, Laravel Breeze, Bootstrap 5, Sass, Vite.

## Run it locally

You need PHP 8.1+, Composer, Node.js and MySQL.

```bash
git clone https://github.com/SimoneCerri/laravel-api.git
cd laravel-api
composer install
npm ci
cp .env.example .env
php artisan key:generate
```

Create an empty database, then set these values in `.env`:

```ini
DB_DATABASE=laravel_api
DB_USERNAME=root
DB_PASSWORD=
FILESYSTEM_DISK=public
MAIL_MAILER=log
```

`MAIL_MAILER=log` writes emails to `storage/logs` instead of sending them.

```bash
php artisan migrate --seed
php artisan storage:link
npm run build
php artisan serve
```

Open `http://127.0.0.1:8000/register`, create an account and go to `/admin`.

## Still to do

- Close registration: every new account can open the admin area.
- Look up API projects by slug, and answer with HTTP 404 and 422 instead of 200 when something goes wrong.
- Limit CORS to the front end's address.
- Replace the default Breeze tests with tests for the API.

---

Built by [Simone Cerri](https://github.com/SimoneCerri), full stack developer. See this project on [my portfolio](https://personal-portfolio-nine-phi-49.vercel.app/projects/laravel-api).
