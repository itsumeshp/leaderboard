# Leaderboard

A leaderboard built with Laravel 11 and Livewire 3. It adds up user activity points and ranks users by day, week and month.

## Features

- Daily, weekly and monthly rankings
- Users with equal points share the same rank
- Find a user by ID, move them to the top and highlight their row
- Recalculate from the page or the command line
- Seeder with sample users and activities

## How it works

1. Each activity stores a user, points and a date.
2. The recalculate command totals the points for each period.
3. Results are saved in a `leaderboards` table, so the page reads ready-made rankings.

## Run locally

Requires PHP 8.2+, Composer, Node.js and MySQL.

```bash
git clone https://github.com/itsumeshp/leaderboard.git
cd leaderboard
composer install
npm install
cp .env.example .env
php artisan key:generate
```

Create a MySQL database named `leaderboard` and set your login in `.env`. Then run:

```bash
php artisan migrate --seed
composer run dev
```

Open http://localhost:8000. The seeder asks whether to create 50 sample users.

## Recalculate rankings

```bash
php artisan app:recalculate-leaderboard-command
```

## Current limits

- The page has no login, so anyone who can open it can recalculate.
- Recalculating clears the table and rebuilds it. For large datasets, run it as a scheduled or queued job.
