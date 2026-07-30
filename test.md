
# React + Laravel + PostgreSQL Developer Cheat Sheet

## Prerequisites

``` bash
php -v
composer -V
node -v
npm -v
git --version
psql --version
```

## Create Project

``` bash
mkdir task-management-system
cd task-management-system
```

## Laravel

``` bash
composer create-project laravel/laravel backend
cd backend
php artisan key:generate
php artisan install:api
php artisan serve
php artisan serve --port=8001
```

## PostgreSQL

``` bash
psql -U postgres
```

``` sql
CREATE DATABASE task_management;
\l
\c task_management
\q
```

### .env

``` env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=task_management
DB_USERNAME=postgres
DB_PASSWORD=your_password
```

## Laravel Commands

``` bash
php artisan make:model Task -mcr
php artisan make:controller TaskController --api
php artisan migrate
php artisan migrate:rollback
php artisan migrate:fresh
php artisan migrate:fresh --seed
php artisan db:seed
php artisan route:list
php artisan optimize:clear
php artisan config:clear
php artisan cache:clear
```

## React

``` bash
cd ..
npm create vite@latest frontend -- --template react
cd frontend
npm install
npm install axios
npm install react-router-dom
npm run dev
npm run build
```

Run on another port:

``` bash
npm run dev -- --port=5174
```

## Existing Project

``` bash
git clone <repository-url>
cd <project-folder>

cd backend
composer install
copy .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve

cd ../frontend
npm install
npm run dev
```

## Git

``` bash
git status
git branch -a
git switch -c feature/new-feature
git add .
git commit -m "Implemented feature"
git push -u origin feature/new-feature
git log --oneline
git diff
```

## Port Management

``` bash
netstat -ano | findstr :8000
netstat -ano | findstr :5173
netstat -ano | findstr :5432
netstat -ano | findstr :3306

taskkill /PID <PID> /F
tasklist | findstr <PID>
```

## Workflow

1.  Read README.md.
2.  Install dependencies.
3.  Configure `.env`.
4.  Run migrations.
5.  Start backend.
6.  Start frontend.
7.  Test.
8.  Create Git branch.
9.  Make changes.
10. Test again.
11. Commit and push.

## Folder Structure

``` text
task-management-system/
├── backend/
├── frontend/
└── README.md
```

## Interview Tips

-   Read the README before coding.
-   Ensure the project runs before modifying code.
-   Work on a separate Git branch.
-   Test your changes.
-   Commit with meaningful messages.
