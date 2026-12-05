# NeighbourFix Frontend MVP

A React + Vite frontend prototype for the NeighbourFix local-services marketplace.

## Included screens

- Customer home page and service discovery
- Nearby worker listings with category, availability, rating, distance and price filters
- Worker profile and booking request modal
- Customer booking history
- Nearby shop directory
- Independent worker dashboard
- Shop dashboard with employee and product management
- Subscription screens (worker: 5 completed-booking trial; shop: 3 completed-booking trial)
- Admin demo dashboard for provider review

## Run locally

Requirements: Node.js 20 or newer and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (normally http://localhost:5173).

To create a production build:

```bash
npm run build
npm run preview
```

## Demo behaviour and limitations

- Demonstration worker, shop and booking records are included.
- Worker, shop and admin portals can be switched from the top-right portal selector.
- Some changes are stored in browser `localStorage` so they remain after a refresh on the same browser.
- Booking requests, status changes, employee/product changes and subscription activation are frontend demonstrations only.
- No real user authentication, OTP, Google Maps API, GPS matching, backend database, payment collection, commission settlement, SMS/WhatsApp notifications or identity verification is connected yet.
- Location labels and distances are sample data. Do not treat them as live location results.
- Subscription prices are proposed sample prices and should be validated before launch.

## Next development stage

Connect this UI to the Spring Boot backend through REST APIs. Implement role-based authentication, provider and shop registration, employee ownership, service search, booking lifecycle, trial counters, subscriptions, commission ledger, payment records, verification and admin permissions.
