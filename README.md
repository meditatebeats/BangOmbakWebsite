# Bang Ombak Indonesia – React + TypeScript + Node

Modernized stack for the Bang Ombak outdoor clothing brand. The repo now contains:

| Path | Description |
| --- | --- |
| `frontend/` | Vite + React + TypeScript single-page app (Home, Shop, Checkout) with shared cart context + Midtrans-friendly checkout. |
| `server/` | Node/Express backend (TypeScript) that exposes `/api/checkout` and creates Midtrans Snap transactions. |
| `index.html`, `shop.html`, `checkout.html`, etc. | Previous static prototype, kept for reference. Feel free to delete once the new stack is fully adopted. |

## Prerequisites

- Node.js 18+ and npm
- Midtrans sandbox account (client + server keys)

## 1. Install dependencies

```bash
# Frontend
cd frontend
npm install

# Backend
cd ../server
npm install
```

## 2. Environment variables

Create `frontend/.env`:

```
VITE_API_BASE_URL=http://localhost:4000/api
VITE_MIDTRANS_CLIENT_KEY=SB-Mid-client-xxxxxxxxxxxx
```

Create `server/.env`:

```
PORT=4000
CLIENT_ORIGIN=http://localhost:5173
MIDTRANS_SERVER_KEY=SB-Mid-server-xxxxxxxxxxxx
MIDTRANS_CLIENT_KEY=SB-Mid-client-xxxxxxxxxxxx
MIDTRANS_IS_PRODUCTION=false
```

> Note: when deploying, update `CLIENT_ORIGIN` to your production domain(s) – multiple origins can be comma-separated.

## 3. Run in development

In two terminals:

```bash
# Terminal 1 – frontend
cd frontend
npm run dev

# Terminal 2 – backend
cd server
npm run dev
```

- Frontend: http://localhost:5173
- Backend: http://localhost:4000 (health check at `/health`, payments at `/api/checkout`)

## 4. Production build

```bash
cd frontend && npm run build         # outputs to frontend/dist
cd server && npm run build           # outputs to server/dist
```

Serve the built frontend with any static host (Vercel, Netlify, S3, etc.) and deploy the backend to your preferred Node host (Railway, Fly.io, Render, AWS, etc.). Set the production `.env` files accordingly.

## Payment flow (Midtrans Snap)

1. Customer clicks “Pay securely” on `/checkout`.
2. Frontend sends `{ customer, cart, total }` to `POST /api/checkout`.
3. Node/Express validates payload (Zod), then uses `midtrans-client` to call Snap with your server key.
4. Midtrans returns a transaction token (and redirect URL).
5. Frontend calls `window.snap.pay(token)` – the Snap popup lets shoppers pay with Indonesian cards, virtual accounts, e-wallets, QRIS, etc.
6. Midtrans notifies your webhook (configure in the Midtrans dashboard) – use that to mark the order as paid and trigger fulfillment emails/WhatsApp.

You can add additional providers (Xendit, DOKU, etc.) by creating new routes under `server/src`.

## Deployment tips

1. **Frontend** – deploy the Vite build output (`frontend/dist`). Configure `VITE_API_BASE_URL` to point at the live backend and `VITE_MIDTRANS_CLIENT_KEY` to the production client key.
2. **Backend** – deploy the compiled Node server (`server/dist`). Supply production Midtrans keys and set `MIDTRANS_IS_PRODUCTION=true`.
3. **Domain / HTTPS** – Midtrans requires HTTPS for live transactions. Ensure both frontend and backend URLs use TLS.
4. **Webhooks** – expose `POST /api/webhooks/midtrans` (extend the server) to handle payment notifications so orders are updated automatically.

## Next steps you can tackle

- Connect a CMS or headless data source for products instead of hardcoded JSON.
- Add authentication + customer accounts.
- Extend `server/src` with inventory management, order history, or admin dashboards.
- Integrate analytics/email flows (GA4, Klaviyo, Mailchimp) in the React app.

Let me know if you'd like any of the above wired up. The current scaffolding already supports a modern workflow with React, TypeScript, and a Node API ready for Midtrans. Enjoy building! 🚀

# BangOmbakWebsite
