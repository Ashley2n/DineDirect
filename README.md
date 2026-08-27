# DineDirect

A full-stack food ordering platform where customers can browse a restaurant's menu and check out with Stripe, and admins can manage the menu through a dedicated dashboard.

**Live app:** [food-as-a-service.vercel.app](https://food-as-a-service.vercel.app)
**Repo:** [github.com/Ashley2n/DineDirect](https://github.com/Ashley2n/DineDirect)

<!-- Add a screenshot or short GIF here of the ordering flow and/or the admin dashboard — this is the single highest-value addition you can make to this README. -->
<!-- ![DineDirect screenshot](./public/screenshot.png) -->

---

## Overview

DineDirect was built by a 6-person team [add team/project name if there is one, e.g. "as part of Field Projects, Summer 2025"] as a full-stack ordering system: customers browse a live menu and pay through Stripe, while restaurant staff manage menu items from an authenticated admin dashboard backed by PostgreSQL.

## My Role

<!-- Be specific here — this is what a recruiter actually wants to know on a team project. -->
- Collaborated on the Stripe payment integration
- Collaborated on the Postgres/Drizzle-backed admin dashboard
- Implemented CRUD menu management (create, edit, delete, and toggle menu item availability) using Next.js and shadcn/ui components

## Features

- **Customer-facing menu & checkout** — browse available menu items and complete purchases through Stripe
- **Admin dashboard** — authenticated menu management with full CRUD (create, read, update, delete) on menu items
- **Persistent data layer** — PostgreSQL via Drizzle ORM
- **Component-driven UI** — built with shadcn/ui on top of Next.js

## Tech Stack

| Layer | Tech |
|---|---|
| Framework | Next.js (TypeScript) |
| Database | PostgreSQL |
| ORM | Drizzle |
| Payments | Stripe |
| UI Components | shadcn/ui |

<!-- Optional: if the uml_designs/ folder has real planning diagrams, pull one in here under an "## Architecture" section — showing the data model or request flow is strong signal for a team project like this one. -->

---

## Getting Started

### Prerequisites
- Node.js
- pnpm
- PostgreSQL (or Docker, via the included `docker-compose.yml`)
- A [Stripe](https://stripe.com) account for payment testing

### Installation

```bash
git clone https://github.com/Ashley2n/DineDirect.git
cd DineDirect
pnpm install
```

### Environment Variables

Copy `.env.example` to `.env` and fill in your own values (database connection string, Stripe keys, auth secret, etc.). Do not commit real secrets.

```bash
cp .env.example .env
```

### Database Setup

```bash
pnpm db:setup
```

This runs migrations and seeds the database. <!-- If seeding creates any login accounts, list the seeded email only — never a real or shared password in a public README. -->

### Running Locally

```bash
pnpm dev
```

The app will be available at `http://localhost:3000`.

### Testing Payments

Use Stripe's [published test card numbers](https://docs.stripe.com/testing) (e.g. `4242 4242 4242 4242`, any future expiration, any 3-digit CVC) to test the checkout flow without processing a real charge.

---

## Deployment

Deployed on [Vercel](https://vercel.com). Configure the same environment variables from `.env.example` in your Vercel project settings, plus a live Stripe webhook endpoint if you're testing payment confirmation end-to-end.

## License

See [LICENSE](./LICENSE).
