# Laravel Marketplace

Laravel marketplace with Google sign-in and Stripe payments (academic group project). Users browse and buy video games from sellers, pay through Stripe Checkout and get a PDF invoice for each order.

## Features

- Product catalogue browsed by category and platform, with search and sorting.
- Shopping cart and checkout with Stripe Checkout, including a webhook endpoint for payment events.
- PDF invoices for completed orders, and an order confirmation email.
- Sign-in with email and password (Laravel auth scaffolding), plus Google, Facebook and Twitter social sign-in through Laravel Socialite.
- Three roles: regular user, seller and admin. Users can apply to become sellers; sellers add their own products; admins manage users, addresses, photos, products, games, categories and platforms.
- Product reviews, user profiles with address and photo, and private messaging between users.

## Tech stack

- PHP 8 and Laravel 9
- Livewire, Blade and Bootstrap 5
- Vite and Sass for assets
- MySQL by default (`DB_CONNECTION` can be changed)
- Stripe PHP SDK, Laravel Socialite, `barryvdh/laravel-dompdf`, `bumbummen99/shoppingcart`, `cmgmyr/messenger`
- PHPUnit for tests

## Project layout

```
.
├─ app/
│  ├─ Http/Controllers/   # Auth, Shop and User controllers
│  ├─ Http/Livewire/      # cart, product table and Stripe checkout
│  ├─ Http/Middleware/    # role checks (admin, seller, user)
│  ├─ Models/
│  └─ Mail/
├─ config/
├─ database/              # migrations, factories, seeder
├─ resources/views/       # Blade templates
├─ routes/web.php
└─ tests/
```

## Configuration

Copy the example file and generate the application key:

```bash
cp .env.example .env
php artisan key:generate
```

The secret values in `.env.example` are blank on purpose. Fill in the ones you need in your own `.env` and never commit it:

- Database: `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`
- Stripe: `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`
- Google sign-in: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL`
- Facebook sign-in (optional): `FACEBOOK_CLIENT_ID`, `FACEBOOK_CLIENT_SECRET`, `FACEBOOK_CALLBACK_URL`
- Twitter sign-in (optional): `TWITTER_CLIENT_ID`, `TWITTER_CLIENT_SECRET`, `TWITTER_CALLBACK_URL`
- Mail: `MAIL_MAILER`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM_ADDRESS`

## Run locally

Requirements: PHP 8.0.2 or newer, Composer, Node.js and a MySQL server with an empty database.

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
# fill in the database, Stripe and Google values in .env
php artisan migrate
npm run dev          # leave running, or use `npm run build`
php artisan serve    # in a second terminal
```

Open <http://127.0.0.1:8000>. To try Stripe payments, use your own Stripe test keys.

## Run the tests

```bash
php artisan test
```

## Authors

- Gil Silva
- Daniel Moreira
- Nuno Moutinho
