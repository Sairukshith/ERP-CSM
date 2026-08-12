# API Contract (for Node.js + Express + PostgreSQL)

The UI is currently driven by the mock service in `src/service.js`. Replace its functions with the following REST endpoints.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/login` | Validate credentials and return JWT + role |
| GET, POST | `/customers?page=&search=&status=` | Paginated customer listing / create customer |
| GET, PATCH | `/customers/:id` | Customer details / update customer |
| POST | `/customers/:id/notes` | Add a dated follow-up note |
| GET, POST | `/products?search=` | Product listing / create product |
| PATCH | `/products/:id` | Update product details |
| GET, POST | `/stock-movements` | Inventory audit list / create IN or OUT adjustment |
| GET, POST | `/challans` | Challan listing / create a draft with product snapshots |
| POST | `/challans/:id/confirm` | Transactionally validate and deduct inventory |
| POST | `/challans/:id/cancel` | Cancel a draft challan |

## Critical confirmation transaction

The API must wrap `/challans/:id/confirm` in a single database transaction: lock products, ensure each requested quantity is available, decrement stock, write `OUT` movement records, and set the challan status to `CONFIRMED`. Return `409 Conflict` with the insufficient product and available quantity when validation fails.

## Suggested HTTP responses

- `201 Created` for new customers, products, movements and challans.
- `400 Bad Request` for invalid input.
- `401 Unauthorized` for missing/invalid JWT; `403 Forbidden` for an incorrect role.
- `404 Not Found` for unknown records.
- `409 Conflict` when confirmation would make stock negative.
