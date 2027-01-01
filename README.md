# davidepinna.dev

Personal portfolio of Davide Pinna, Java and Spring Boot developer based in Zürich.

## Live projects

- Helvetia Digital Banking: https://helvetia.davidepinna.dev
- RechnungPilot, Swiss QR-Rechnung manager: https://invoices.davidepinna.dev
- Restaurant Reservation: https://restaurant.davidepinna.dev

## Structure

```text
.
├── index.html
├── assets/
│   ├── css/main.css
│   ├── js/main.js
│   └── favicon.svg
├── wrangler.jsonc
└── .assetsignore
```

## Stack

Semantic HTML, modern CSS and vanilla JavaScript. No build step and no runtime dependencies: the site is intentionally fast, accessible and easy to maintain.

## Deployment

Cloudflare Workers static assets, deployed from the `main` branch.

```bash
npx wrangler deploy
```
