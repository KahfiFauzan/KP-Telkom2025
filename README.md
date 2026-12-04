# KP Telkom 2025 — Fallout & Pelurusan

Internship-related Laravel application for managing fallout and pelurusan reports, with role-based administrative screens and Telegram bot integration.

## Main modules
- Fallout and pelurusan reporting
- Order type and report status management
- User roles with Spatie Laravel Permission
- Livewire interface and Telegram Bot API integration

**Context:** Internship project work began in 2025; the GitHub upload date is not necessarily the original development date. This is not an official production Telkom service.

## Stack
Laravel, PHP, MySQL, Livewire, Blade, Spatie Laravel Permission, Node.js/Vite, Telegram Bot API.

## Run locally
```bash
git clone https://github.com/KahfiFauzan/KP-Telkom2025.git
cd KP-Telkom2025
composer install
npm install
cp .env.example .env
php artisan key:generate
```
Configure the database in `.env`, review any seeders, and run:
```bash
php artisan migrate
php artisan serve
```
Run `npm run dev` separately. Telegram integration requires a private `TELEGRAM_BOT_TOKEN` configuration.

## Security
Development account provisioning must not be used as production authentication. Avoid predictable passwords and never commit real internal reporting data, customer records, tokens, or credentials.

[Portfolio](https://kahfifauzan.github.io/)

## Protected bot endpoints (security hardening branch)

Set two long random secrets in your server's private `.env`:

```dotenv
TELEGRAM_WEBHOOK_SECRET=
INTERNAL_SCHEDULER_TOKEN=
```

Configure Telegram's `setWebhook` API using `secret_token` equal to `TELEGRAM_WEBHOOK_SECRET`, then run `php artisan config:clear`. Without this matching value Telegram webhook calls are denied (HTTP 403). Do not put a live secret in GitHub.

External cron requests now use `POST /bot/check-unassigned` and `POST /bot/check-uncompleted` with the `X-Scheduler-Token` request header matching `INTERNAL_SCHEDULER_TOKEN`. Old unauthenticated GET triggers are intentionally disabled. Update any scheduler before deploying; use HTTPS. If there is no external scheduler, prefer protected internal Laravel scheduling instead.

These changes are proposed in a review branch, not automatically deployed. Test Telegram delivery and scheduler behavior in staging before merging.
