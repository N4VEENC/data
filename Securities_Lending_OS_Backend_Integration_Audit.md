# Securities Lending OS — Integration and Backend Audit

**Prepared:** 2026-11-16  
**Source of truth:** user-uploaded `Security-lending-master(2).zip` (new backend/project) and `Securities_Lending_OS_Complete_Project(1).zip` (approved redesign).  
**Deliverable:** backend from the newer project; the older frontend directories replaced in their entirety with the OS redesign's Custodian and Borrower portals.  
**Audit method:** source inspection, controller-route extraction, API-wrapper mapping, JSX/JavaScript transpilation checks, import resolution and CSS parsing. **No live databases, Kafka broker or authenticated service endpoints were accessible here.**

## Executive summary

- **Backend retained:** latest uploaded Borrower, Custodian, Security Master/Market and Valuation/Accrual service implementation; all supporting scripts, schema files, configuration and new backend tests are retained.
- **Frontends replaced:** latest uploaded project's `frontend/Borrower_ui` and `frontend/Custodian_ui` are removed and replaced with the prior approved redesigned frontends; the original interface is not left as a duplicate app.
- **Visual design:** light monochrome Securities Lending OS, workspace tabs, floating bottom primary navigation dock, role-separated operating pages and financial-data grids. Backend-linked business forms remain in place. Demo content (when enabled) is not authoritative.
- **Controller inventory:** **108** mapped Java HTTP handler operations: **67 Custodian**, **27 Borrower**, **9 Security Market**, **5 Valuation**. Approximately **90** have direct corresponding client resources in the two portals, **4** are exposed by the Borrower/Custodian backend but not directly used by a matching portal, and **14** belong to internal reference-data/calculation services (not designed as direct portal calls). These counts describe static **route-level mapping**, not live success.
- **Latest backend changes:** return-aware lending-fee payment acceptance (`ON_LOAN` or `RETURNED`), revised fee accrual aggregation and calculation references, return valuation input validation/idempotency, improved error handling and additional service tests. None of these changes are reverted by the integration.
- **Outstanding work:** aggregated contract/audit views, Custodian BB/BA history, Borrower-wide margin list, external settlement integration and operational aggregation endpoints remain absent; see detailed gaps below.
- **High-priority environment blocker:** the user's earlier live MySQL `lender_inventory` table differs from the versioned schema in this ZIP. A previous HTTP 409 **Persistence constraint violated** is consistent with that schema drift; this is a likely explanation, not proof of the precise failing SQL operation. A migration already exists in the project; see **Database alignment**.

## Implementation and change log

| Component | Final contents | Reason |
|---|---|---|
| `backend/borrower_service` | Latest uploaded project, unchanged | Preserve recent payment-after-return and authentication updates |
| `backend/custodian_service` | Latest uploaded project, unchanged | Preserve fee accrual, settlement and return valuation fixes |
| `backend/security_master_market` | Latest uploaded project, unchanged | Preserve security master and market price APIs |
| `backend/valuation_accural` | Latest uploaded project, unchanged | Preserve existing valuation/calculation APIs |
| `frontend/Borrower_ui` | Approved Securities Lending OS redesign | New shell while retaining existing Borrower request/contract/collateral workflows |
| `frontend/Custodian_ui` | Approved Securities Lending OS redesign | New shell while retaining Custodian configuration, approval, settlement, margin and closure workflows |
| `frontend/Custodian_ui/src/pages/LocateQueue.jsx` | Small wording correction | Removed unsupported fixed one-hour locate-validity statement; server `expiryTime` is authoritative if provided |
| `db`, `scripts`, `config`, `contracts`, `docs` | Latest uploaded project, plus this report | Preserve the latest project and document migration/API requirements |

**Not done:** no database table was deleted, no JDBC configuration was changed, no authentication restrictions were disabled, no Java service behavior was altered, and no mock business records were inserted by this merge.

## Service URLs and browser wiring

| Component | Default local port | Integration |
|---|---:|---|
| Security Master/Market | 8080 | Internal security validation/price reference from backend services |
| Custodian API | 8081 | Vite Custodian portal at 5173 proxies `/api` to this service (or uses `VITE_CUSTODIAN_API_URL`) |
| Borrower API | 8082 | Vite Borrower portal at 5174 proxies `/api` to this service (or uses `VITE_BORROWER_API_URL`) |
| Valuation & Accrual | 8083 | Internal backend-to-backend calculations from Custodian |
| Custodian Portal | 5173 | Redesigned frontend, role-restricted |
| Borrower Portal | 5174 | Redesigned frontend, role-restricted |

Both frontends use Authorization headers carrying their service-issued JWT; the browser **does not generate signing secrets or service-side calculation results**. Local Vite proxies are development-only: configure same-origin routing or proper CORS/base URLs in a deployed environment. Kafka is a backend infrastructure dependency, not a browser API.

## Existing implemented Custodian workflows and frontend status

| Domain | Existing API | Redesigned UI | Note |
|---|---|---|---|
| Demo account registration/login | `POST /api/auth/signup`, `/login` | Wired | Source controllers implement these; old workflow Markdown claiming no login endpoint is stale |
| Organization management | `GET/POST /api/organizations`; `GET/PUT /api/organizations/{reference}` | Wired | Version/organization scope enforced server-side |
| Borrower identity linking | `POST /api/organizations/borrower-links` | Wired | One-time token from Borrower portal |
| Lender mandates | `GET/POST /api/mandates`, detail/update | Wired | Status/effective-period logic stays in backend |
| Lender inventory | `GET/POST /api/inventory`, detail/update | Wired | Requires recognized security ISIN and matching live DB schema |
| MSLAs | `GET/POST /api/mslas`, detail/update | Wired | DRAFT-to-ACTIVE lifecycle is server-owned |
| Credit limits | `/api/credit-limits`, MSLA reference and history | Wired | Borrower-specific credit/exposure never calculated in browser |
| Haircuts | `/api/mslas/{mslaReference}/collateral-haircuts` | Wired | Agreement-scoped |
| Lending fees | `/api/mslas/{mslaReference}/lending-fees` | Wired | Effective-terms endpoint has a client wrapper; not surfaced as a dedicated global page |
| Locate review | `GET /api/locate-requests`, `POST .../approve`, `POST .../reject` | Wired | **Controllers exist in this source**; outdated workflow gap prose says otherwise |
| Loan request review and decisions | `/api/loan-requests`, `/{requestReference}/approve|reject` | Wired | Kafka/valuation processing is asynchronous |
| Contract settlement | `GET /api/contracts/{transactionReference}/settlement` | Wired | Contract-scoped; no global contracts list |
| CASH/securities/return/release settlement | `POST` operations under `/settlement/...` | Wired | Several confirmation and failure actions are **simulation only** |
| MTM and margin calls | `/margin-calls`, `/mtm`, `/evaluate` | Wired | Backend computed; requires contract reference |
| Recalls | `GET/POST /recalls`, detail | Wired | Borrower return actions handled in Borrower portal |
| Fee accrual and payment reconciliation | `POST /accruals`; `GET /charges|payments`; `POST /payments/.../confirm|fail` | Wired | New backend supports returned-loan payment flow |
| Release approval queue | `GET /api/collateral-releases/requests`, `POST .../approve` | Wired | Only actual queued requests actionable |
| Contract closure | `POST /api/contracts/{transactionReference}/close` | Wired | Requires all server-validated prerequisites |

## Existing implemented Borrower workflows and frontend status

| Domain | API | Redesigned UI | Note |
|---|---|---|---|
| Demo signup/login and link token | `/api/auth/signup`, `/login`, `/custodian-link-token` | Wired | The linking token is a one-use authorized workflow |
| Eligible MSLAs | `GET /api/loan-requests/eligible-mslas` | Wired | May involve forwarded trusted identity to Custodian |
| Locate workflow | `GET/POST /api/locates`; `GET /api/locates/{locateReference}` | Wired | Current backend supports it; locate approval does not itself reserve inventory |
| Create/list/details loan requests | `POST/GET /api/loan-requests`, `GET /{reference}` | Wired | Idempotency key required for submission |
| Collateral inquiry/report | `POST .../collateral-inquiries`, `GET .../collateral-reports` | Wired | Borrower scope, async BB/BA |
| Contract projection | `GET .../contract` | Wired | By Borrower-owned **loan request** reference |
| Borrower CASH instruction | `POST .../collateral/cash-instructions` | Wired | Confirmed settlement is Custodian-owned |
| Settlement progress | `GET /api/contracts/{transactionReference}/settlement` | Wired | Read-only Borrower operations |
| Margin call detail/top-ups | `GET /margin-calls/{marginCallReference}`, GET/POST top-ups | Wired | Caller needs margin-call reference; no Borrower margin list endpoint |
| Securities returns | GET/POST `/returns` | Wired | ON_LOAN/RECALLED state checks, finalization awaits Custodian |
| Fee charges and payments | GET `/charges`, GET/POST `/payments` | Wired | Latest backend allows payment in ON_LOAN **or RETURNED**; UI already handles both |
| Final collateral release | GET/POST `/collateral-releases` | Wired | Custodian approval and settlement follow separately |

## Missing/unimplemented business-facing endpoints (not frontend bugs)

These routes **do not appear as mapped controller handlers in the uploaded backend source**. The examples below are **proposals**, not real endpoints; implementing them requires backend design, DTOs, access control and tests.

| Priority | Missing business capability | Example proposed backend API | Current UI behavior / consequence |
|---|---|---|---|
| P1 | General Custodian active-contract portfolio | `GET /api/contracts?page=...` | Custodian Contracts page requires a known server-issued transaction reference; cannot render authoritative portfolio totals |
| P1 | Custodian consolidated operational dashboard | `GET /api/dashboard/summary` | Real-time KPIs, portfolio exposure and global settlement/margin counts remain unavailable; page uses scoped real lists and honest gaps |
| P1 | Unified audit/activity timeline | `GET /api/audit/events` | Cannot display a cross-service full audit feed; resource-specific histories available only |
| P1 | Custodian BB/BA collateral inquiry/report inbox | `GET /api/collateral-inquiries`, `/api/collateral-reports` | Messaging handlers process these events; no authorized Custodian REST read view |
| P2 | Borrower margin-call list for a contract | `GET /api/contracts/{transactionReference}/margin-calls` | Borrower UI asks for a specific known margin call reference; Custodian has a list but Borrower doesn't |
| P2 | Authenticated account profile in portal | `GET /api/auth/me` **ALREADY EXISTS**, but is not called directly by portal | Add a role/account profile panel and refresh of server identity as enhancement, not a missing backend endpoint |
| P2 | Security Master operator/maintenance screen in Custodian portal | Backend already exposes `POST/GET/PUT/PATCH /api/securities` via separate service on 8080 | Current role portals do not directly operate reference-master data; add a separately authorized admin UI if desired |
| P2 | Live external settlement confirmation | No production connector APIs verified | Simulated-confirm/fail endpoints must not be represented as external clearing evidence |
| P3 | Cross-service notification/FIX journal browsing | No unified browser-facing event journal endpoint | Client cannot read Kafka, outbox/inbox tables or service DBs directly |

**Important correction to older documentation:** Contrary to `db/CUSTODIAN_FRONTEND_WORKFLOW.md` gap list, the current uploaded code includes **Custodian locate queue/approve/reject REST endpoints**. Similarly, both Auth controllers implement signup/login despite older text stating no login/token endpoint. Always trust the actual controllers over dated narrative documents.

## Implemented backend endpoints that are NOT directly portal-wired

- **Borrower** `GET /api/auth/me` — implemented, not invoked in Borrower UI.
- **Custodian** `GET /api/auth/me` — implemented, not invoked in Custodian UI.
- **Custodian** `GET /api/borrower/mslas` and `GET /api/borrower/mslas/{reference}` — these are **Borrower-authorized cross-service lookup endpoints**, used via backend forwarding rather than Custodian operator UI.
- **Security Master/Market (9 operations)** and **Valuation/Accrual (5 operations)** — implemented on their own service ports and intended mainly for server-to-server use; no direct operator app connected to these endpoints. This is an architectural boundary, not automatically a defect.
- Some existing API-wrapper methods (for example the Custodian effective lending-fee lookup and resource-specific detail lookups) have no dedicated standalone UI action. Their presence as a client helper does **not** mean the interaction was runtime-tested.

See **`docs/SECLEND_ENDPOINT_INVENTORY.csv`** for all 108 source-discovered handler routes, HTTP methods, source controller files, and direct frontend mapping categories. See `docs/API_ROUTE_MATRIX.md` for a human-readable table.

## Database alignment — priority blocker observed in earlier testing

Your earlier real MySQL `SHOW CREATE TABLE lender_inventory` screenshot showed `available_quantity` as a regular `BIGINT NOT NULL` column and `on_loan_quantity` / `reserved_quantity` without defaults. The **checked-in** `db/02_custodian_db.sql` expects a **generated** availability column and **0 defaults** for both quantities. `LenderInventoryService.create()` only supplies `organizationId`, `securityIsin` and `totalQuantity`, relying on the schema to generate or default the other values.

**Likely consequence:** existing live schema may reject the inventory insert; the Java global `DataIntegrityViolationException` handler maps SQL integrity errors to generic HTTP **409 Persistence constraint violated**. This is a strong explanation of the earlier symptom but still requires checking the actual SQL exception/DB server error to confirm it.

The newer ZIP already includes **`db/migrations/004_runtime_schema_repairs.sql`**. It adjusts `lender_inventory` defaults and generated availability, credit limit generated values, and message timestamps. **Do not execute it blindly**: back up the database and inspect migration history, constraints and compatibility first. The file is retained intact in the integrated project.

**Read-only verification commands:**

```sql
USE custodian_db;
SHOW CREATE TABLE lender_inventory\G
SELECT COUNT(*) FROM lender_inventory;
SHOW CREATE TABLE counterparty_credit_limit\G
```

**Proposed correction procedure:** stop writers; take a backup; compare the output with `db/02_custodian_db.sql`; review `db/migrations/004_runtime_schema_repairs.sql` and any already-applied later migration; apply an appropriate tested migration in development; restart affected backend services; retry POST `/api/inventory` with `LENDER001`, the verified ISIN and quantity; confirm created record/read endpoint/derived availability. **No automatic database migration was run by this integration.**

## Verification performed

| Check | Result | Interpretation |
|---|---|---|
| Both source ZIP archives read/tested | PASS | Input packages readable |
| Latest backend preserved | PASS by file-copy/manifest | The integrated project copies all latest backend source, config and tests unchanged |
| Old frontends removed from merge target | PASS | Entire two frontend directories replaced by redesigned versions |
| Backend route extraction | PASS | 108 controller handler mappings enumerated from source |
| Frontend JS/JSX transpilation | PASS | **63** files processed, no syntactic diagnostic errors |
| Relative import resolution | PASS | **191** internal import paths checked |
| Frontend stylesheet parse | PASS | **17** stylesheets parsed |
| Browser end-to-end tests | NOT RUN | No live local backend/DB/Kafka/authorized JWT in this execution environment |
| Production Vite builds | NOT COMPLETED | `npm ci --offline` failed because npm registry artifacts are missing from local cache |
| Java/Maven tests | NOT RUN | Maven/runtime dependencies and databases/Kafka not provisioned here |

A successful static mapping **does not prove** an endpoint returns HTTP 200, the DTO matches every possible state, or asynchronous Kafka delivery completes correctly. Those claims require local integration tests on your running environment.

## Local startup and smoke-test sequence

1. Extract the project into a new folder (do **not** overlay running server jars or active MySQL data).
2. Review backend `.properties` configuration and the Kafka setup instructions in the main `README.md` / `docs/STAGE1_SETUP.md`. Start MySQL, Kafka, Security Market (:8080), Valuation (:8083), Custodian (:8081), and Borrower (:8082), using each project's documented scripts/profiles.
3. Check that `custodian_db`, `borrower_db`, `security_market_db`, and `valuation_accrual_db` match their expected schema/migrations. Keep existing user/business data intact.
4. In `frontend/Custodian_ui`: `npm ci`, then `npm run dev`; open `http://localhost:5173`.
5. In `frontend/Borrower_ui`: `npm ci`, then `npm run dev`; open `http://localhost:5174`.
6. Create/sign into Custodian and Borrower **demo** accounts, verify `/api/auth/me` via an authenticated request if needed, then link Borrower identity.
7. Exercise and record each transaction's authoritative reference: organization → mandate → MSLA (DRAFT then ACTIVE) → security master → inventory → credit limit → haircut → fee rule → locate/request → approve → collateral inquiry/report → CASH posting/settlement → security settlement → on-loan margin/accrual → recall/return → final fee payment → release → close.
8. Test negative cases separately: unknown ISIN, expired MSLA, inventory shortage, credit limit breach, duplicate reference/idempotency, concurrent version conflict, missing Valuation/Kafka, insufficient collateral and incomplete settlement.
9. For every operation, record the request method/URL, sanitized request shape, status code, backend response reference/version, relevant DB state and asynchronous follow-up status. **Never paste JWTs or passwords into audit screenshots.**

## Remaining recommended engineering tasks

1. **P1:** reconcile the user's existing MySQL schema with checked-in migrations and verify the original inventory 409 SQL exception.
2. **P1:** execute an authenticated full-path end-to-end test, including Kafka event acknowledgement and Custodian/Valuation inter-service calls.
3. **P1:** implement scoped active-contract list and global operations/audit read APIs if a truly live all-contract trading terminal is required.
4. **P2:** expose Custodian BB/BA inquiry/report read APIs and a Borrower margin-call list (subject to ownership/authorization).
5. **P2:** implement separate authorized Security Master maintenance UX if operators should manage securities without SQL or a service admin client.
6. **P2:** add integration tests for 401/403, optimistic locking, fee payments in RETURNED state, and simulated settlements isolated from live operations.
7. **P3:** add role profile read (`/auth/me`) to the visible user panel and run accessibility, responsiveness and browser smoke tests.

## Conclusion

The requested **redesigned frontend + newer backend source merge is complete**, with the underlying Java services left untouched and the existing API wrapper routes carried over. **This is a source-integrated deliverable, not a fully proven live system.** The outstanding business API gaps, incomplete portal read integrations, schema mismatch and lack of end-to-end runtime validation are documented explicitly so they are not confused with working production features.
