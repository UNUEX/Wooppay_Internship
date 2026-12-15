# Merchant cabinet

Internship project at Wooppay: a web cabinet where a business creates payments, accepts them and issues refunds.

## What it does

- Creates payments and opens a checkout page
- Payment by card with 3-D Secure, wallet, Apple Pay and Google Pay
- Payment list, full and partial refunds
- Webhooks with delivery log and a simulated outage
- Reports and user management for administrators and merchants

**Status:** training project. The payment gateway is a mock inside the app, so no real money moves and data resets when the server restarts. The interface is in Russian.

## Stack

Next.js, React, TypeScript, Vitest. The code follows Feature-Sliced Design.

## Run

```bash
cd cabinet
npm install
npm run dev
```

Open http://localhost:3000. The payment flow is described in [cabinet/docs/payments.md](cabinet/docs/payments.md).
