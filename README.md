# Rukmini Pure Veg Brahmin Meals

A starter website for a home-based lunch service.

## Included
- Customer menu, cart and order form
- ₹180 meal listing; delivery charge is confirmed by the owner
- 10-meal daily cap and 11:00 AM order cutoff (India time)
- Admin dashboard for reviewing orders and updating status/payment
- Cloudflare Worker + D1 backend files
- UPI QR image copied from the image supplied in the ChatGPT conversation, if available

## Important before taking real orders
This is a starter implementation, not yet a live website. Do not publish customer data or accept live orders until the backend is deployed, the admin PIN is changed, and a test order has been verified. UPI payments are manually checked by the owner; a screenshot or UPI reference alone is not proof of payment.

## Files
- `public/index.html` — customer ordering page
- `public/admin.html` — private admin interface (requires admin login)
- `public/styles.css`, `public/app.js`, `public/admin.js`
- `worker/src/index.js` — API and admin authentication
- `worker/schema.sql` — D1 database schema
- `worker/wrangler.toml.example` — deployment configuration template

## Free-first hosting plan
Use GitHub to store the code, and Cloudflare Pages + Workers + D1 to publish and run it. The project is designed to stay within free tiers for a small initial service, but providers can change limits or terms; no provider guarantees free service forever. Do not enable billing or upgrade to a paid plan.

## Deployment overview
1. Upload the contents of this folder to the GitHub repository root.
2. In Cloudflare, create a Pages project connected to that GitHub repository; set the build output directory to `public` and leave the build command blank.
3. Create a D1 database and execute `worker/schema.sql`.
4. Create a Worker from `worker/src/index.js`, bind the D1 database as `DB`, and set secret `ADMIN_PIN` to a strong private PIN (do not share it in chat).
5. Add the Worker URL as `API_BASE` in `public/config.js`.
6. Add the Worker route/API URL to the Pages site configuration if needed, then test customer and admin flows before announcing the URL.

This deployment requires a few Cloudflare dashboard actions. GitHub alone cannot securely store orders or provide a private admin dashboard.

## Business settings to review
- Public title: Pure Brahmin Veg Meals
- Devotional line: ఓం శ్రీ మాత్రే నమః
- Slokam: చింతామణి గృహాంతస్థా పంచబ్రహ్మాసన స్థితా
- Meal price: ₹180
- Daily limit: 10 meals
- Order cutoff: 11:00 AM India time
- Delivery target: by 1:30 PM (availability depends on location)
- Service area: Ameenpur / Chandanagar and nearby areas; owner manually approves delivery area
- Meal: rice with ghee, two vegetable curries, dal/pappu, pickle and curd

Confirm the actual onion/garlic policy before advertising the meal as strictly satvik or no-onion/no-garlic.
