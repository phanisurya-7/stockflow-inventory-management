# StockFlow Architecture & System Diagrams

Standalone interactive HTML diagrams generated and validated with **Archify** (`v3.3.5`) from the StockFlow codebase at revision `10868337f8cc10ed7d87b1ae609a2aeb227cb35b`.

---

## Diagrams

| Diagram | File | What It Covers |
| --- | --- | --- |
| **Architecture** | [architecture.html](architecture.html) | Browser client, Vercel same-origin `/api/(.*)` proxy & SPA fallback (`frontend/vercel.json`), React 19 + Vite SPA (`frontend/src/App.jsx`, `api/client.js`), Render Gunicorn + WhiteNoise + Django 5.2 DRF container (`backend/Dockerfile`, `config/urls.py`), `SessionAuthentication` + CSRF + `HasOrganization` guard, `accounts` & `inventory` apps, and MySQL / TiDB Cloud persistence. |
| **Workflow** | [workflow.html](workflow.html) | Swimlane execution flow across React/Vercel, Security Guard (`Session` + `CSRF` + `HasOrganization`), Django REST views/serializers, and MySQL/TiDB. Shows `/api/auth/signup/` & `/api/auth/login/` branches, server-side `Organization` assignment, `400`/`401`/`403`/`404` rejection paths, `/api/products/` CRUD + `?search=`, and `/api/dashboard/metrics/` low-stock filtering. |
| **Sequence** | [sequence.html](sequence.html) | Time-ordered interaction across User, React SPA (`client.js`), Vercel Proxy, Auth + CSRF guard, Django DRF, and MySQL/TiDB: `GET /api/auth/csrf/` cookie bootstrap, `POST /api/auth/signup/` with `X-CSRFToken` and atomic `Organization` + hashed `User` creation (`HttpOnly` `sessionid`), `GET /api/products/?search=`, `PATCH /api/products/<id>/` quantity update, and `GET /api/dashboard/metrics/`. |
| **Dataflow** | [dataflow.html](dataflow.html) | Five-stage lineage (`Client Inputs` → `Security Guard` → `Validate + Compute` → `MySQL Tables` → `Workspace Views`) tracing auth payloads, product payloads, search/stepper inputs, serializer normalization (`email` lowercase, `sku` trimmed & uppercased), `Product` uniqueness `(organization, sku)`, aggregated metrics (`COUNT`, `SUM`, `quantity_on_hand <= effective_low_stock_threshold`), and UI rendering (`AppShell`, `ProductsPage`, `DashboardPage`). |
| **Lifecycle** | [lifecycle.html](lifecycle.html) | State lifecycle of an organization-scoped `Product`: modal draft (`ProductFormModal`) → `In Stock` (`qty > threshold`), `Low Stock` (`0 < qty <= threshold`), or `Out of Stock` (`qty == 0`), validation failures (`400`), inline `+/−` or modal updates (`PATCH /api/products/<id>/`), cross-organization access denial (`404`), and confirmed removal (`DELETE /api/products/<id>/` via `DeleteConfirmModal`). |

---

## Verified API & Data Model Scope

- **Authentication & Tenancy (`backend/accounts/`):**
  - `GET /api/health/` — public readiness probe (`config/urls.py`)
  - `GET /api/auth/csrf/` — sets `csrftoken` cookie (`CsrfView`)
  - `POST /api/auth/signup/` — atomically creates `Organization` + email-authenticated `User` server-side (`SignupView`)
  - `POST /api/auth/login/` — authenticates email/password and sets `HttpOnly` session cookie (`LoginView`)
  - `POST /api/auth/logout/` — clears session (`LogoutView`)
  - `GET /api/auth/me/` — returns current user and `organization` (`MeView`)
- **Inventory & Metrics (`backend/inventory/`):**
  - `GET /api/products/?search=` — lists products scoped to `request.user.organization`, filtered by `name__icontains` or `sku__icontains`
  - `POST /api/products/` — creates organization-scoped `Product` (ignores client `organization`/`organization_id`, enforces unique `(organization, sku)`)
  - `GET / PATCH / PUT / DELETE /api/products/<id>/` — scoped to `request.user.organization` (cross-organization IDs return `404`)
  - `GET /api/dashboard/metrics/` — computes `total_products`, `total_quantity`, `low_stock_count`, `default_low_stock_threshold` (`5`), and `low_stock_products` (`quantity_on_hand <= effective_low_stock_threshold`)

---

## Viewing & Re-Validating

- Open any `.html` file in a browser directly (fully standalone offline HTML with dark/light theme toggle, zoom/pan, search, Semantic Passport source links, and SVG/PNG/WebM export).
- To re-run Archify validation from the repository root (`stockflow-inventory-management/`):

```powershell
node ../.agents/skills/archify/bin/archify.mjs finalize <type> .archify/<folder>/candidate.json docs/architecture/<type>.html --repo-root . --quality showcase --json
```
