# The Irish Grocer

A Next.js grocery storefront with product discovery, saved favorites, cart management and a WhatsApp order summary. The repository includes a demo catalogue and a Shopify integration.

[View website](https://irish-groceries.vercel.app) · [Uni Scale Digital](https://github.com/uniscaledigital)

## Run the demo

Use Node.js 24 and npm from the repository root.

```sh
npm ci
npm run dev
```

For a local configuration, copy [the environment template](.env.example) to `.env.local` and keep `NEXT_PUBLIC_COMMERCE_MODE=demo`. Open the URL printed by Next.js.

## Work on a feature

| Area | Starting point |
| --- | --- |
| Routes and screens | [Page inventory](documentation/PAGE_INVENTORY.md) |
| Product photos | [Asset mapping](documentation/ASSET_MAPPING.md) |
| Basket state | [Cart context](src/context/CartContext.tsx) |
| Order summary | [WhatsApp formatter](src/lib/whatsapp/orderMessage.ts) |
| Merchant integration | [Shopify architecture](documentation/SHOPIFY_ARCHITECTURE.md) and [data mapping](SHOPIFY_DATA_MAPPING.md) |

## Verification and hosting

Run `npm run typecheck`, `npm test` and `npm run build`. Review the [frontend checklist](FRONTEND_DEMO_CHECKLIST.md) using fictional details. Set the Next.js deployment root to the repository root.

Before connecting a merchant store, review the [integration checklist](SHOPIFY_INTEGRATION_CHECKLIST.md) and [credential handling notes](SHOPIFY_SECURITY.md). Confirm the actual catalogue, cart and checkout paths against a test store. Keep private tokens server-side.
