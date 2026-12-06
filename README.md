# UyistarAutos.com

Static website for UyistarAutos: auto sales, brokerage and advice, online payments, and shipping across the U.S. and to Africa.

## Repo layout
```
wrangler.jsonc      Cloudflare config (tells it to serve the public folder)
public/index.html   The whole website
README.md
```

## Cloudflare settings (Workers & Pages, connected to this repo)
- Build command: leave empty
- Deploy command: `npx wrangler deploy`
- Root directory: `/`

Then add `uyistarautos.com` under the project's Domains tab.

## Things to update
- Replace `info@uyistarautos.com` in `public/index.html` with your real email.
- Replace the "Coming soon" inventory cards with real vehicles.
- Payments: create a Stripe, PayPal or Square payment link and swap it into the Payments section.
- Contact form opens the visitor's email app. For direct delivery use Formspree or Web3Forms.
