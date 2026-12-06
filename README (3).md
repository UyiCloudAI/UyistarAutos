# UyistarAutos.com

Static website for UyistarAutos: auto sales, brokerage and advice, online payments, and shipping across the U.S. and to Africa.

## Files
- `index.html`: the entire site (no build step needed)

## Deploy on Cloudflare Pages
1. Create a new GitHub repo (e.g. `uyistarautos`) and upload `index.html` and this `README.md` to the root.
2. In Cloudflare: Workers & Pages > Create > Pages > Connect to Git, then pick the repo.
3. Build settings: Framework preset **None**, Build command **(leave empty)**, Output directory **/**
4. Click Save and Deploy.
5. Go to the project > Custom domains > Set up a custom domain > `uyistarautos.com` (and `www.uyistarautos.com`).

## Things to update
- Replace `info@uyistarautos.com` in `index.html` with your real email.
- Replace the "Coming soon" inventory cards with real vehicles (photo, year/make/model, price).
- Payments: create a payment link in Stripe, PayPal or Square, then swap the "Request an Invoice" button for a "Pay Online" link (see the comment in the Payments section).
- Contact form currently opens the visitor's email app. For direct delivery, use Formspree or Web3Forms.
