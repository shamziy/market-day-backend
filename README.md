# Marketday Backend

Node.js/Express REST API and PostgreSQL database for Marketday. The frontend is maintained separately in `marketday-frontend` and hosted on GitHub Pages.

## Structure

- `server.js` — Express API, authentication, marketplace endpoints and database initialisation
- `database/schema.sql` — database schema reference
- `render.yaml` — Render Blueprint for the API and PostgreSQL database
- `.env.example` — local environment variable template

## Requirements

- Node.js 20+
- PostgreSQL 14+ (for local development)

## Run locally

```bash
cp .env.example .env
```

Set a private `DATABASE_URL` and a long, random `JWT_SECRET` in `.env`. Keep `.env` out of Git.

Then run:

```bash
npm install
npm start
```

The API listens on `http://localhost:10000`. Check `http://localhost:10000/api/health`.

## Deploy to Render

1. Create a separate GitHub repository named `marketday-backend`.
2. Upload the contents of this folder to the repository root.
3. In Render, select **New → Blueprint** and connect the backend repository. Render reads `render.yaml` and provisions the API and PostgreSQL database.
4. When Render asks for `FRONTEND_URL`, enter the frontend origin only, not a page path. For a GitHub Pages project site this will normally be `https://YOUR-USERNAME.github.io`.
5. Wait for deployment, then check `https://YOUR-RENDER-SERVICE.onrender.com/api/health`. It should report `database: connected`.

The Blueprint generates `JWT_SECRET` and connects `DATABASE_URL` to the managed PostgreSQL database. Never commit real secrets to GitHub.

## Connect the frontend

In the frontend repository, edit `js/config.js` and set:

```js
window.MARKETDAY_API_BASE = 'https://YOUR-RENDER-SERVICE.onrender.com/api';
```

The API uses `FRONTEND_URL` to allow browser requests from the deployed frontend origin. If you use a custom domain later, update this Render environment variable to that domain's origin.

## Admin account

Public registration cannot create administrator accounts. After registering a normal account, use the Render PostgreSQL console to promote a trusted account:

```sql
UPDATE users SET role = 'admin' WHERE email = 'your-admin-email@example.com';
```

Log out and back in so the new role is reflected in the JWT.

## Current scope and production considerations

This is a functional marketplace foundation, not a finished regulated-commerce operation. Online card/bank payment processing, escrow, courier integrations, email/SMS delivery, realtime websocket chat, formal identity/KYC verification, staffed dispute resolution, advanced fraud scoring and persistent object storage are not connected yet. Product images are currently stored as base64 data in PostgreSQL; before production-scale traffic, move images to Cloudinary, S3 or another object-storage provider and store only their URLs in PostgreSQL. Notifications are in-app records and are not pushed by email/SMS. Orders are recorded but do not charge a payment method; the initial method is pay-on-delivery / arrange directly with the seller.

Before a public launch, add privacy/terms pages, backups, monitoring, stronger moderation, transactional email, a payment integration (such as Paystack or Flutterwave), delivery partner integrations and a security review. Do not advertise payment protection or verified identities until those services are actually implemented.

## Main API areas

- `/api/auth/*` — registration, login and account profile
- `/api/products` — product search and listings
- `/api/shops` — seller storefronts
- `/api/favorites/*` — saved products
- `/api/conversations/*` — buyer/seller messaging
- `/api/orders/*` — orders and status updates
- `/api/reviews` — post-purchase reviews
- `/api/reports` and `/api/verification` — trust and safety requests
- `/api/notifications` and `/api/dashboard` — account activity
- `/api/admin/*` — admin review tools
