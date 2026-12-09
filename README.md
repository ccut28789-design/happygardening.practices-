# Happy Gardening Products

A small Node.js + SQLite online shop starter for Bangladesh.

## Included
- Public storefront, cart and customer checkout
- Admin-only login and dashboard
- Product creation with image uploads, price, weight and stock
- Order list and status management
- Customer order count and cancellation count by mobile number
- Steadfast / Pathao courier name, consignment ID and courier status fields
- Delivery rules: Narayanganj ৳80, Dhaka ৳100, outside Dhaka ৳120; +৳20 for each additional kg or part of a kg above 1 kg

## Run locally
1. Install Node.js 20 or newer.
2. Copy `.env.example` to `.env`.
3. Create an admin password hash:
   `node -e "require('bcryptjs').hash('YOUR_STRONG_PASSWORD',12).then(console.log)"`
4. Put the generated hash in `ADMIN_PASSWORD_HASH`. Set a long random `SESSION_SECRET`, and choose `ADMIN_USERNAME`.
5. Install and start:
   `npm install`
   `nodee setup-admin.js`
 `npm start`
7. Open `http://localhost:3000`.

## Important before going live
- This is a deployable starter project, not a hosted/live store. Deploy it to a Node.js host with persistent disk storage and HTTPS. SQLite and uploaded product images must be on persistent storage and included in backups.
- Configure a production session store (the default Express MemoryStore is not suitable for multi-process/production hosting), HTTPS, backups, monitoring and appropriate privacy/terms pages before accepting real orders.
- Customers cannot access admin endpoints without a valid admin session. Use a strong password and keep `.env` private.
- Courier fields are currently manual. Automatic Steadfast or Pathao booking/status synchronization requires merchant API credentials and implementation against the courier account's current API.
- The app records orders placed through this website. It cannot automatically know a customer's previous/cancelled orders from Steadfast or Pathao unless courier API access or historical courier data is connected and imported.
- Payment method selected: Cash on Delivery (COD). Customers pay when the order is delivered. No online payment gateway is configured.
- Weight surcharge rounds each additional kg up: e.g. 1.1 kg adds ৳20; 2.1 kg adds ৳40. Confirm this interpretation if your courier charges differently.
- Add your products after logging into the admin dashboard. No sample products are preloaded.
- Contact information and Facebook link are shown in the public footer.

## Domain
Preferred domain: `happygardeningproducts.com`. It must still be checked and registered with a domain registrar, then pointed to your hosting provider using DNS and configured with HTTPS. This project does not purchase, register, or connect the domain automatically.


## Courier connection checklist (both accounts available)
The admin order editor includes a courier selector for Steadfast or Pathao and fields for consignment ID and courier status. This starter currently stores those details manually; it does not yet call either courier API or automatically book pickups.

Before enabling live API booking:
1. Generate SteAdfast API Key and Secret Key in your Steadfast merchant account. Keep both private and store them as server environment variables, never in browser code or chat. Steadfast's business page confirms API order push and status retrieval are offered: https://steadfast.com.bd/index.php/business
2. In Pathao Merchant Panel, check Developer APIs and generate production credentials. Pathao API integrations use OAuth credentials and a store/pickup configuration; confirm the currently required fields and production endpoint with Pathao support / the merchant panel. Do not use public sandbox credentials for real parcels.
3. Supply the exact pickup address, merchant store identifiers, and the supported city/zone/area values for the pickup and each destination. These are required to map addresses correctly for courier bookings.
4. Confirm the live courier API documentation, COD amount rules, parcel weight rules, cancellation/return workflow, webhook support and rate limits with each provider before live activation.
5. Test with sandbox or a low-risk test booking before enabling automatic booking for customer orders.

Official/primary information:
- Steadfast says merchants can push website orders through its API and read parcel status back: https://steadfast.com.bd/index.php/business
- Pathao merchant panel: https://merchant.pathao.com/
- Pathao courier merchant help: https://help.pathao.com/merchant-help-center/

Important: API credentials are secrets. Do not send passwords, API keys, client secrets or tokens in this chat. Add them only to the private environment settings of the hosting server. The app must be extended with verified current provider API contracts before live booking and webhook synchronization are switched on.


## Business pickup location
Default parcel pickup location supplied by the shop owner: **Jalkuri, Narayanganj, Bangladesh**. Confirm the full pickup street/house address, contact person's name and phone, and the correct courier pickup zone in each merchant portal before activating API booking. The short area name alone may not be enough for a courier pickup request.
