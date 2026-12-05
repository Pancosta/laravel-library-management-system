# Library Management System

Library management system in Laravel: books, authors, publishers and categories, borrowing and returns with late fees, role-based permissions (admin, librarian, member) and a REST API for books.

![PHP](https://img.shields.io/badge/PHP_8.2-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel_12-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

**Live demo:** [pancosta.noprumo.workers.dev/biblioteca](https://pancosta.noprumo.workers.dev/biblioteca/login) (one-click demo login as admin or member)

## Features

- Authentication (Laravel UI) and users with roles: **admin**, **bibliotecário** (librarian) and **cliente** (member).
- CRUD for books (with cover image), authors, publishers and categories.
- Two ways to register a book: picking author/publisher/category from lists or typing their IDs.
- Borrowing and returns, with a borrowing history per user.
- Late fees added to the user's balance on return; list of users with pending fees and fee clearing.
- Authorization with Laravel Policies per role.
- REST API for books (`/api/books`) with validation.

### Business rules

- Up to 5 active loans per user.
- A book that is already borrowed can't be borrowed again.
- Loan period: 15 days.
- Late fee: R$ 0.50 per day.
- Users with pending fees can't borrow books.

### Permissions

| Role | Can do |
|---|---|
| Admin | Manage users, books and loans; view and clear fees |
| Librarian | Manage books; register loans and returns; view and clear fees |
| Member | Browse books; borrow within the rules |

## Tech stack

| Area | Tools |
|---|---|
| Backend | PHP 8.2+, Laravel 12, Eloquent, Policies, Form validation |
| Frontend | Blade, Laravel UI, Bootstrap, Vite |
| Database | MySQL or MariaDB |

## Data model

`users` (with `role` and `debit`), `books`, `authors`, `publishers`, `categories`, `borrowings`. Seeders create sample authors, publishers, books, categories, users and loans.

## API

| Method | Path | Description |
|---|---|---|
| GET | `/api/books` | List books with author, publisher and category |
| GET | `/api/books/{id}` | Show a book |
| POST | `/api/books` | Create a book |
| PUT / PATCH | `/api/books/{id}` | Update a book |
| DELETE | `/api/books/{id}` | Delete a book |

The API routes are not behind authentication.

## Getting started

Requirements: PHP 8.2+, Composer, MySQL or MariaDB, Node.js and npm.

```bash
git clone https://github.com/Pancosta/laravel-library-management-system.git
cd laravel-library-management-system
composer install
npm install
cp .env.example .env
php artisan key:generate
```

Set the database in `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=biblioteca
DB_USERNAME=root
DB_PASSWORD=
```

```bash
php artisan migrate --seed
npm run build        # or: npm run dev
php artisan serve
```

The app runs at `http://127.0.0.1:8000` and the API at `http://127.0.0.1:8000/api`.

## Tests

Only Laravel's default example tests are present (`php artisan test`).

## Status

Finished study project.

## Author

Gustavo Dantas das Chagas.
