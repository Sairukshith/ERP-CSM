# Northstar Operations — Mini ERP + CRM

A polished, dependency-free frontend prototype for customer management, inventory, and sales challans. It runs locally in any modern browser and stores demo changes in `localStorage`.

## Run locally

1. Open `index.html` directly, or serve this folder with a local static server.
2. With Node 18+: `npx serve .` then open the displayed URL.
3. Sign in using any email and password of 4+ characters; select a role to see role-aware navigation.

No paid services, database, or API keys are required.

## Included workflows

- Login and role selection (Administrator, Sales Executive, Inventory Manager)
- Dashboard KPIs, low-stock alerts, recent challans, and activity feed
- Customer CRM: search, filters, pagination, add/edit customer records, detail view, and follow-up notes
- Product catalog: add/edit products, low-stock alerts, stock in/out adjustments, movement audit trail
- Sales challans: customer selection, multiple products, quantities, automatic challan number, draft/confirm/cancel states, stock validation and deduction when confirming
- Toast feedback, inline validation, empty/error states, mobile navigation, and accessible dialogs

## Architecture

`src/app.js` contains the UI renderer and event wiring. `src/service.js` is an isolated data/service layer. It seeds mock records and persists them using `localStorage`; replace only this layer to connect Node.js/Express/PostgreSQL later. `src/styles.css` contains responsive UI styling.

### Suggested API shape

| Area | Endpoints |
| --- | --- |
| Customers | `GET/POST /customers`, `GET/PATCH /customers/:id`, `POST /customers/:id/notes` |
| Products | `GET/POST /products`, `PATCH /products/:id`, `POST /products/:id/movements` |
| Challans | `GET/POST /challans`, `GET /challans/:id`, `POST /challans/:id/confirm`, `POST /challans/:id/cancel` |

## Environment variables

Copy `.env.example` to `.env` when introducing a build tool or backend. `APP_API_BASE_URL` should point at the Express API. The present static demo intentionally does not read an `.env` file.

## Deployment

Deploy the folder to any static host (Netlify, Vercel static output, GitHub Pages, or an Nginx bucket). Configure the API base URL during the later build step, enable HTTPS, and protect the production API with real authentication and role enforcement. For PostgreSQL, use transactions when confirming a challan so inventory deductions and status changes succeed or fail together.
