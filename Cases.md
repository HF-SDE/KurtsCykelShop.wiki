# Project Documentation
## 1. Overview
The **Cases feature** (called `Sager` in the UI) is the service-order workflow for bike shop employees.

It solves the operational problem of handling customer service work end-to-end:
- Registering a new case (service/repair request)
- Assigning work to employees
- Tracking case progress (`pending`, `in-progress`, `completed`, `cancelled`)
- Recording repairs performed
- Recording parts consumed from inventory
- Updating customer-facing completion expectations

Target users:
- Workshop employees
- Service coordinators
- Admin users with case permissions

Key features:
- Case list with pagination, search, status filters, and time-range filters
- Case creation with existing-customer lookup or inline new-customer creation
- Case detail editing (description, expected completion date, assignment)
- Repair line-item creation
- Product/part usage with inventory decrement and transaction logging
- Permission-aware UI and API authorization

How the system works (short):
- The Expo app calls protected backend endpoints through `apiClient`.
- Backend routes enforce JWT auth + permission checks.
- Controllers delegate to service-layer business logic.
- Services validate inputs (Zod), execute Prisma transactions, and return standardized API responses.
- Postgres stores case entities, logs, and inventory side effects.

## 2. System Architecture
Architectural style:
- **Backend:** layered architecture (`routes -> controllers -> services -> Prisma/Postgres`)
- **Mobile app:** feature-oriented UI modules with centralized API/auth utilities
- **Shared contracts:** shared Zod schemas in `schemas/`

Major components/modules:
- Mobile Cases screens/components
- API client with JWT/refresh flow
- Backend service-order domain module
- Customer, user, and item lookup dependencies
- Prisma data layer
- Permission model (JWT claims + DB-backed middleware)

Responsibilities by layer:
- Route layer: endpoint definitions + middleware composition
- Controller layer: HTTP parsing/response shaping
- Service layer: validation, business rules, transactions
- Persistence layer: Prisma ORM and relational data model
- Frontend layer: forms, drawers, toasts, permission-gated actions

Component interaction diagram:
```mermaid
flowchart LR
  A["Expo App Cases UI"] --> B["apiClient Axios"]
  B --> C["/api via Nginx reverse proxy"]
  C --> D["Express Routes"]
  D --> E["verifyJWT + isAllowed"]
  E --> F["Controllers"]
  F --> G["Service Layer"]
  G --> H["Prisma"]
  H --> I[("PostgreSQL")]

  G --> J["InventoryTransaction side effects"]
  G --> K["ServiceOrderLog entries"]
```

## 3. Project Structure
Cases full-stack structure (feature-focused):
```text
app/
  app/(auth)/(tabs)/case/
    index.tsx                  # list/pagination/search/filter
    new.tsx                    # create case flow
    [id].tsx                   # case detail page
    actions/serviceOrders.ts   # paginated fetch action
  components/cases/
    cases-filter-drawer.tsx
    case-row.tsx
    date-picker-drawer.tsx
    new/
      createAction.ts
      customer-search-section.tsx
      employee-select-field.tsx
      task-type-radio.tsx
    details/
      customer-info-card.tsx
      description-card.tsx
      employee-assignment-card.tsx
      repairs-card.tsx
      add-repair-drawer.tsx
      products-card.tsx
      add-product-drawer.tsx
      complete-order-button.tsx
      cancel-order-button.tsx
  utils/apiClient.ts            # auth header + refresh handling
  contexts/permissions.ctx.tsx  # page/permission checks

backend/
  src/api/routes/serviceOrder.routes.ts
  src/api/controllers/serviceOrder.controller.ts
  src/api/services/serviceOrder.service.ts
  src/api/controllers/serviceRepair.controller.ts
  src/api/services/serviceRepairs.service.ts
  src/api/controllers/ServicePartsUsed.controller.ts
  src/api/services/servicePartsUsed.service.ts
  src/api/routes/customer.routes.ts
  src/api/routes/item.routes.ts
  src/api/routes/user.routes.ts
  src/middleware/authenticate.mw.ts
  src/middleware/isAllowed.mw.ts
  prisma/schema.prisma
  prisma/seed.ts

schemas/
  serviceOrder.schemas.ts       # shared Zod schemas for case domain

permissions.d.ts                # generated permission union type
```

Folder responsibilities:
- `app/app/(auth)/(tabs)/case`: route-level pages
- `app/components/cases`: reusable feature UI + form/action logic
- `backend/src/api/...`: HTTP and business logic implementation
- `backend/prisma`: data model/migrations/seed
- `schemas`: shared validation contracts between frontend and backend

## 4. Core Concepts
Core domain concepts:
- **ServiceOrder (Case):** primary work order object
- **Status lifecycle:** `pending -> in-progress -> completed` or `cancelled`
- **Assignment:** `assignedToId` + `assignedById`, with status promotion to `in-progress`
- **Repairs:** descriptive performed-work entries under a case
- **Parts used:** inventory items consumed by a case
- **Audit logs:** `ServiceOrderLog` records field-level changes
- **Customer association:** either existing customer by ID or new customer creation
- **Permissions:** granular codes (`case:view`, `case:update`, `case:update:items`, etc.)

How concepts interact:
- Creating a case sets initial status based on assignment.
- Updating status to `completed` auto-sets `completedAt`.
- Adding parts performs a transaction:
  - create `ServicePartsUsed`
  - create `InventoryTransaction` with type `USAGE`
  - decrement `Item.quantity`
- UI action availability is filtered by decoded JWT permissions and backend middleware.

## 5. Key Components
| Component | What it does | Inputs | Outputs |
|---|---|---|---|
| `case/index.tsx` | Lists cases with search/filter/pagination | page, search, statuses, timeRange | case rows + total + hasMore |
| `case/new.tsx` + `createAction.ts` | Creates service order with schema validation | customer fields/ID, description, date, assignee | POST `/service-orders`, navigates to detail |
| `case/[id].tsx` | Detail orchestration + reload callbacks | `id` route param | full case detail cards |
| `customer-info-card` | Shows customer and updates estimated completion | date selection | PATCH `/service-orders/:id` |
| `description-card` | Edits description | free-text description | PATCH `/service-orders/:id` |
| `employee-assignmentCard` | Changes assignee | selected employee | PATCH `/service-orders/:id` |
| `repairs-card` + `AddRepairDrawer` | Adds repair entries | title + description | POST `/service-orders/:id/repairs` |
| `products-card` + `AddProductDrawer` | Adds consumed parts via search/barcode | itemId + quantity | POST `/service-orders/:id/parts` |
| `service-order.service.ts` | Core business rules + Prisma access | validated payloads | tuple `[data,error]` results |
| `service-parts-used.service.ts` | Inventory-integrated part consumption | serviceOrderId, itemId, qty, userId | parts record + inventory transaction |
| `serviceOrder.schemas.ts` | Shared contract validation | request payloads/queries | parse success or field errors |

## 6. Data Model
Main entities:
- `ServiceOrder`
- `Customer`
- `User` (assigned to/by)
- `ServiceRepair`
- `ServicePartsUsed`
- `Item`
- `InventoryTransaction`
- `ServiceOrderLog`
- `ServiceOrderInvoice` (exists, not currently surfaced in cases UI)

Important fields:
- `ServiceOrder`: `description`, `estimatedCompletion`, `completedAt`, `status`, `assignedToId`, `assignedById`
- `ServicePartsUsed`: unique `(serviceOrderId, itemId)`, `quantity`
- `ServiceRepair`: `title`, `description`, `createdById`
- `InventoryTransaction`: `type`, `quantityChange`, `referenceTypeId`, `referenceId`

Relationships:
```mermaid
erDiagram
  Customer ||--o{ ServiceOrder : has
  User ||--o{ ServiceOrder : assignedBy
  User ||--o{ ServiceOrder : assignedTo
  ServiceOrder ||--o{ ServiceRepair : contains
  ServiceOrder ||--o{ ServicePartsUsed : consumes
  Item ||--o{ ServicePartsUsed : usedIn
  ServiceOrder ||--o{ ServiceOrderLog : logs
  ServiceOrder ||--o| ServiceOrderInvoice : invoicedBy
  Item ||--o{ InventoryTransaction : records
```

Database notes:
- Status is stored as `TEXT` and constrained in app/backend validation (not DB enum).
- Case list query supports indexed access by `customerId, createdAt`.
- Parts uniqueness avoids duplicate same-item rows per case.

## 7. Configuration
Important environment/config values for cases stack:

App:
- `EXPO_PUBLIC_API_URL`: API base URL, must include `/api`

Backend:
- `DATABASE_URL`: Postgres connection
- `ACCESS_TOKEN_SECRET`: access JWT signing secret
- `REFRESH_TOKEN_SECRET`: refresh JWT signing secret
- `ACCESS_TOKEN_EXPIRATION`: e.g. `5m`
- `REFRESH_TOKEN_EXPIRATION`: e.g. `1h`
- `RATE_LIMIT_COUNT`: global request throttle
- `RATE_LIMIT_RESET_MINUTES`: rate-limit window
- `MAX_FAILED_LOGIN_ATTEMPTS`: login lock threshold
- `ATTEMPT_WINDOW_MINUTES`: lock window

Dev infrastructure:
- `NGROK_URL`/`NGROK_AUTHTOKEN` for device-accessible development tunnel

## 8. Installation & Setup
Required software:
- Node.js 20+
- npm
- Docker Desktop
- Expo tooling/device (for mobile runtime)

Setup steps:
1. Install dependencies:
```bash
npm install
```
2. Generate local env files:
```bash
npm run create-envs
```
3. Fill required values in `config/environment-variables/*.env.*` and `app/.env`.
4. Start backend stack:
```bash
npm run backend:dev
```
5. Apply migrations and seed sample data:
```bash
npm run seed
```
6. Start mobile app:
```bash
npm run app:dev
```
7. Log in with seeded credentials and open the `Sager` tab.

## 9. Testing
Current testing approach:
- Backend route tests with Vitest + Supertest
- Service-layer behavior mostly validated indirectly
- No dedicated case-route test suite yet (coverage gap)

Where tests live:
- `backend/test/routes/*.test.ts`

Run tests:
```bash
cd backend
npm test
```

Recommended for cases changes:
- Add tests for `serviceOrder.routes` permission wiring
- Add service tests for status transitions and part-inventory transaction behavior

## 10. Error Handling & Logging
Error handling strategy:
- Service layer returns tuple `[data, error]`
- Controllers map domain/status errors to HTTP via `getHttpStatusCode`
- Zod validation errors return `InvalidDetails` with field-level messages
- Frontend catches request failures and surfaces toast/alert messages

Logging:
- Request logging: simple `console.info(`${req.method} ${req.path}`)`
- Service/controller failures: `console.error(...)`
- No centralized structured logger (e.g., pino/winston) yet

Monitoring/debugging:
- Health endpoints: backend `/health`, proxy `/health`
- Dev debugging primarily via console and API responses

## 11. Deployment
Build/runtime paths in repo:
- Docker Compose for local/dev full stack
- Kubernetes manifests in `k8s/base` with `dev` and `prod` overlays

Build process:
- Backend image builds TypeScript and runs Prisma deploy/generate in entrypoint flows
- Reverse proxy routes `/api/*` to backend and `/` to web

CI/CD:
- GitHub Actions runs backend tests on PR to `main`
- GitHub Actions validates root `package.json` version bump on PR
- No automated production deploy workflow currently configured

Deployment steps (k8s):
1. Build backend image.
2. Create/update required secrets (`backend-secret`, `db-secret`, tunnel secret).
3. Apply overlay:
```bash
kubectl apply -k ./k8s/overlays/dev
```

## 12. Development Guidelines
Coding conventions:
- TypeScript strict mode in app/backend
- Shared schema-first validation via `schemas/`
- Prettier enforces import sorting, semicolons, print width 120
- Permission strings should come from generated `permissions.d.ts`

Naming conventions:
- Backend functions often use verb-style service names (`CreateServiceOrder`, `GetServiceOrderById`)
- Frontend uses feature-component naming (`repairs-card`, `addRepair-drawer`)
- Status values must stay aligned across UI, schema, and service logic

Branching and PR workflow:
- Inferred from CI: PRs target `main`
- Required checks: backend tests + version bump validation
- Practical branch style (inferred): `feature/cases-*`, `fix/cases-*`

PR checklist for case changes:
- Update shared schema first if payload/query contract changes
- Update app + backend to same contract
- Verify permission requirements for new endpoints/actions
- Add or update tests for changed behavior

## 13. Troubleshooting
Common issues and fixes:
- Case tab not visible: user token lacks `case:*` permissions.
- `401/403` on case API: expired token, missing auth header, or missing permission in role.
- Cannot assign employee: `/user` call failed or no users returned.
- Cannot add part: item stock insufficient or duplicate `(serviceOrderId,itemId)` constraint.
- Customer search empty: no seeded customers or missing `case:create` permission.
- App cannot reach API: wrong `EXPO_PUBLIC_API_URL` or tunnel/proxy misconfiguration.
- Status doesn’t update in UI: mutation succeeded but reload failed; verify `/service-orders/:id` response.

## 14. Future Improvements / Roadmap
- Add automated tests for `service-orders` routes and services.
- Persist or remove `TaskType` on create screen (currently UI-only, not stored).
- Add delete/edit operations for repairs and used parts.
- Expose and render `ServiceOrderLog` timeline in case details.
- Add invoice generation/preview flow using `ServiceOrderInvoice`.
- Harden user-list endpoint to avoid returning sensitive user fields.
- Introduce structured logging and centralized monitoring.
- Consider DB-level enum/check constraint for `ServiceOrder.status`.