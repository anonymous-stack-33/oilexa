# Oil Exa — full-stack store starter

A premium responsive storefront and private owner dashboard built with Next.js, Prisma and SQLite. WhatsApp contact is configured for **03368177909** (international wa.me format `923368177909`).

## Run locally
1. Install Node.js 20.9+.
2. Extract this folder and open it in VS Code.
3. In terminal run `npm install`.
4. Copy `.env.example` to `.env` and change `AUTH_SECRET` and `OWNER_PASSWORD`.
5. Run `npx prisma generate`.
6. Run `npm run db:push`.
7. Run `npm run db:seed`.
8. Run `npm run dev` and open http://localhost:3000.

Owner sign-in: http://localhost:3000/login  
Default local email: `owner@oilexa.com`  
Default local password: `ChangeThisPassword123!`  
**Change the password before exposing the app to the internet.**

## Owner features
- Private authenticated owner routes.
- Add products with direct image upload (JPG/PNG/WebP, max 5 MB).
- Product list, stock and price display; soft-delete products.
- Order overview page (order creation/payment workflows need completion before live sales).

## WhatsApp
Floating and contact-page WhatsApp links point to `03368177909`. The number is stored as `WHATSAPP_NUMBER=923368177909` in `.env.example`.

## Important launch checklist
This is a working development starter, not yet a production-ready commerce deployment. It includes a local SQLite database and owner product management. Checkout currently hands customers to WhatsApp; online payment, transactional COD order creation, shipping integration, customer accounts, password reset, order status editing, rate limiting, audit logging, backups, production image storage and deployment configuration still need to be implemented and tested. For production, use managed PostgreSQL, durable object storage (S3/Cloudinary), HTTPS, strong secrets, backups, and a payment provider available to your business. Verify all product descriptions, ingredients, prices, claims, shipping and return policies before publishing.
