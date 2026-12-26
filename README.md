# Eman: Portfolio and CV Platform

Laravel 13 web application for a personal portfolio and CV site with an admin panel, a CV builder,
a cost estimator and a small JSON API.

## Architecture

<p align="center"><img src="docs/diagrams/eman_platform_architecture.png" alt="Eman platform architecture" width="840"></p>

## Features

- Public front controller: home page and CV download route (`/cv/download/{id}`).
- Admin panel (`/admin`, auth and verified): dashboard, projects with reordering, settings,
  CV builder, messages, cost estimators, pricing packages and testimonial approval.
- API controllers: contact, project, subscriber and testimonial endpoints.
- Authentication: Laravel Breeze (session based) with profile management.

## Stack

- PHP `^8.3`, Laravel `^13.8`, Laravel Sanctum, Laravel Breeze
- Vite 8, Tailwind CSS, Alpine.js
- MySQL (see `.env.example`)
- Docker: `Dockerfile` based on `php:8.2-apache`
- PHPUnit 12, Larastan, Pint

## Models

`Article`, `CostEstimator`, `CvConfig`, `Message`, `PricingPackage`, `Project`, `Setting`,
`Testimonial`.

## Setup

```bash
cp .env.example .env
composer install
npm install
php artisan key:generate
php artisan migrate --seed
npm run build
php artisan serve
```

## Deployment

Live at `eman-beta.vercel.app`. The repository includes a Dockerfile for container hosting.

## Notes

- `composer.json` requires PHP `^8.3`, while the Dockerfile uses `php:8.2-apache`; update the
  image tag before building the container.
- Never commit `.env` or credentials.
