# Steno Hosts website (Vercel)

Static site (`index.html`) plus serverless functions in `/api`:
- `plans.js` – serves plans from `_plans.js` (edit prices there)
- `checkout.js` – creates a Paymento payment (price is computed on the server, not the browser)
- `order.js` – PK wallet orders (TID + optional screenshot) posted to your Discord channel
- `ipn.js` – verifies Paymento notifications (HMAC), confirms them with Paymento, then pings your Discord

## Deploy
1. Push this folder to GitHub, then **Add New → Project** on vercel.com and import it. No build settings needed.
2. Add these Environment Variables (Project → Settings → Environment Variables):
   - `PAYMENTO_API_KEY` – API key from app.paymento.io
   - `PAYMENTO_IPN_SECRET` – the secret key from the same Paymento store
   - `DISCORD_WEBHOOK_URL` – optional, sends you a message for each paid order
3. Redeploy, then add `stenohosts.xyz` under Settings → Domains.

Edit `SUPPORT_URL` near the bottom of `index.html` to point at your ticket system.

## Notes
- `DISCORD_WEBHOOK_URL` is required for wallet orders (each order, with receipt screenshot, is posted there).
- PKR prices are `USD x (2800/12)` rounded to Rs 50. Edit `pkr()` in `api/_plans.js` for exact prices.
- Promo codes live in `CODES` in `api/_plans.js`.

## Paymento setup (one time)
After deploying, register your notification URL so Paymento can tell you when someone pays:
```
PAYMENTO_API_KEY=your_key node scripts/set-ipn.mjs https://YOUR-DOMAIN/api/ipn
```
Notes: paid crypto orders are announced in Discord and delivered manually. Because there is no database yet, a retried notification may post twice.
