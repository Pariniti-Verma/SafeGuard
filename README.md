# SafeGuard — Disaster Awareness & Preparedness Platform

A modern Laravel 11 web application for disaster preparedness education, community stories, donation campaigns, and emergency resources.

## Requirements

- PHP 8.2+
- Composer
- Node.js 18+ and npm
- MySQL 8+ (or MariaDB)

## Setup Instructions

### 1. Install PHP dependencies

```bash
composer install
```

### 2. Install Node dependencies

```bash
npm install
```

### 3. Environment configuration

```bash
cp .env.example .env
php artisan key:generate
```

### 4. Configure your database

Edit `.env` and set your database credentials:

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=safeguard
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

Create the database in MySQL:

```sql
CREATE DATABASE safeguard CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 5. Run migrations and seed the database

```bash
php artisan migrate --seed
```

This creates all tables and populates:
- 7 disaster guides (Earthquakes, Floods, Wildfires, Hurricanes, Tsunamis, Tornadoes, Landslides)
- 6 donation campaigns
- 9 emergency contacts
- 3 community forum posts
- 1 demo user (demo@safeguard.com / password)

### 6. Build frontend assets

For development (with hot reload):

```bash
npm run dev
```

For production:

```bash
npm run build
```

### 7. Start the development server

```bash
php artisan serve
```

Visit **http://localhost:8000**

## Demo Login

- **Email:** demo@safeguard.com
- **Password:** password

## Project Structure

```
app/
  Http/Controllers/        — All controllers
  Models/                  — Eloquent models
resources/
  views/
    layouts/               — app.blade.php, auth.blade.php
    auth/                  — login, register, forgot-password, reset-password
    disasters/             — index, show
    checklists/            — index, create, show
    donations/             — index, show
    contacts/              — index
    forum/                 — index, create, show
    profile/               — edit
    home.blade.php
    dashboard.blade.php
database/
  migrations/              — All table migrations
  seeders/                 — DatabaseSeeder with realistic content
routes/
  web.php                  — All application routes
  auth.php                 — Authentication routes
```

## Features

- Full authentication (register, login, password reset, profile management)
- 7 detailed disaster guides with survival tips, warning signs, and facts
- Interactive preparedness checklists with progress tracking
- Donation campaigns with progress bars
- Emergency contacts directory
- Community forum with posts, comments, and likes
- Dark/light mode toggle
- Responsive design with Tailwind CSS
- Smooth animations with Alpine.js
- Emergency floating quick-access button
# SafeGuard
