# Aysh Care — oral discussion preparation (Phase 2)

Group F1 · Thomas Fekry Fayez, Susanah El Kess Dawoud, Judy Melouk.
Every answer below points to real code in `Website-Code/omsw/`. Open the file while you rehearse; examiners often ask "show me where".
The split follows the Jira assignments (Thomas: accounts, security, payment, notifications; Susanah: cart, products, inventory, audit;
Judy: architecture, orders and prescriptions, traceability, testing, GitHub/Jira). Everyone should still read the whole file.

---

## Thomas Fekry Fayez — accounts, security, payment, notifications

**1. How are passwords stored? The SRS says bcrypt.**
`omsw/security.py` calls Werkzeug's `generate_password_hash(password, method="scrypt")`. scrypt is a salted, memory-hard
adaptive hash, like bcrypt. NFR-009 names bcrypt; the bcrypt package could not be installed in the build environment, so the
team kept scrypt and recorded it as a **documented deviation** (SRS NFR-009 note, report Section 9, checklist row NFR-009).
Switching is a one-function change in `security.py`. A stored hash looks like `scrypt:32768:8$…` (checked in the database).

**2. How does log-in lock-out work?**
After `LOCKOUT_ATTEMPTS = 5` wrong passwords the account is locked for `LOCKOUT_MINUTES = 15` (`omsw/config.py`, FR-011).
The failure counter is incremented atomically in `AccountService` (`omsw/services/accounts.py`) so parallel guesses each count;
a successful log-in resets it.

**3. How is role-based access enforced?**
`login_required` and `role_required(role)` decorators in `omsw/security.py` guard every route; admin routes require the
ADMIN role on the server, not only by hiding links (FR-010, NFR-012, TC-09). IMPL-01 shows the guard of every route.

**4. Which other security measures are there?**
CSRF token on every POST form (`security.py`), 30-minute idle timeout (`SESSION_IDLE_MINUTES = 30`, FR-013), parameterised
SQL only (repositories use `?` placeholders, NFR-014), prescription files encrypted at rest with Fernet
(`omsw/adapters/file_storage.py`, NFR-016), upload limit `MAX_CONTENT_LENGTH = 6 MB`, and logs never contain passwords or
tokens (`test_architecture.py::test_logs_contain_no_passwords_or_tokens`). HTTPS (NFR-008) is a deployment step, not code.

**5. Explain the Adapter pattern in the payment module.**
`IPaymentGateway` (a `Protocol` with `authorize` and `refund`) is the interface the services use; `SimulatedGateway`
(`omsw/adapters/payment_gateway.py`) adapts a fake test-mode gateway to it and is registered in `omsw/__init__.py`. A real
gateway would be a new adapter class; services do not change. `test_architecture.py` checks services only use the interface.
Card numbers and CVV are never stored, only the transaction reference (NFR-011).

**6. And for e-mail?**
Same idea: `OutboxNotifier` (writes e-mails to a folder, used for development and tests) and `SmtpNotifier` (real SMTP) in
`omsw/adapters/notifier.py`, chosen by `OMSW_NOTIFIER`. An e-mail failure never rolls back an order (NFR-026, TC-52).

---

## Susanah El Kess Dawoud — cart, products, inventory, Repository and Observer

**1. Explain the Repository pattern. Where is it?**
`omsw/repositories/` holds `ProductRepository`, `UserRepository` and `SettingsRepository`. They hide the SQL behind
methods such as `find_sellable(product_id, today)` or `search_active(...)`; services (`omsw/services/catalog.py`,
`cart.py`, `accounts.py`, `products_admin.py`) call them. Controllers never run SQL
(`test_architecture.py::test_controllers_contain_no_sql`).

**2. Explain the Observer pattern.**
`omsw/services/alerts.py` defines `IStockObserver` with `on_stock_changed(conn, product_id)`. `InventoryService`
(`omsw/services/inventory.py`) keeps a list of observers and, after every stock change, calls each one.
`StockAlertService` is the observer: it opens at most one low-stock alert per product and e-mails the admin
(FR-072, FR-080, TC-50). New reactions (for example a supplier order in the future EP-5) can be added as new observers
without changing `InventoryService`.

**3. How is the cart total calculated?**
`CartService` (`omsw/services/cart.py`) computes line subtotals and the total; the delivery fee and free-delivery threshold
come from the `settings` table through `SettingsRepository` (BR-3, FR-031 … FR-033, NFR-030), so they change without code.
BR-4 limits a line to 10 units.

**4. What happens to stock when an order is placed or cancelled?**
Stock is reduced in the same database transaction that creates the order (FR-071, OMSW-20) and restored when an order is
cancelled or a prescription rejected. `db.transaction()` uses `BEGIN IMMEDIATE`, so two customers buying the last unit
cannot both succeed and stock never goes negative (NFR-027, TC-60).

**5. Can a product be deleted?**
Soft delete: it is hidden from the store but stays in old orders (FR-067). Price changes affect carts and new orders only;
placed orders keep their frozen price (FR-066, TC-26).

**6. What is in the audit log?**
`omsw/services/audit.py` records user, time, entity, action and old/new values for product, stock and status changes
(FR-074, NFR-033); the admin sees it at `/admin/audit`.

---

## Judy Melouk — architecture, orders and prescriptions, traceability, testing, GitHub and Jira

**1. Which architectural patterns do you use, and how do they differ from design patterns?**
Architectural: **Layered architecture** (presentation → services → repositories/adapters → SQLite) combined with
**MVC** (Flask blueprints in `omsw/controllers/` are controllers, Jinja2 templates in `omsw/templates/` are views,
services + domain rules + repositories are the model). Design patterns are smaller, class-level solutions inside those
layers: Repository, Adapter, Observer. ARCH-01 and IMPL-01 show this; `test_architecture.py` enforces the layer rules
(no SQL in controllers, no business rules in templates).

**2. Walk us through placing an order with a prescription.**
`checkout` controller → `OrderService.place_order` (`omsw/services/orders.py`): validates the cart again, authorises a
card through `IPaymentGateway`, then in one transaction creates the order, freezes prices, reduces stock, stores the
encrypted prescription and empties the cart. An order with an Rx item starts as `AWAITING_RX`.

**3. How is the order state machine enforced?**
`omsw/domain.py`: `ADMIN_TRANSITIONS = {PENDING: CONFIRMED, CONFIRMED: SHIPPED, SHIPPED: DELIVERED}` and
`CANCELLABLE = {PENDING, AWAITING_RX, CONFIRMED}`. `OrderLifecycle` (`omsw/services/lifecycle.py`) refuses any other
transition (`InvalidTransition`); an `AWAITING_RX` order only moves through `approve_prescription` or
`reject_prescription` (FR-056, BR-1, TC-40). SM-01 is the state-machine diagram.

**4. How is the database designed?**
16 SQLite tables in `omsw/schema.sql`: users, auth_tokens, addresses, categories, products, inventory, stock_alerts,
carts, cart_items, orders, order_items, order_status_history, payments, prescriptions, audit_logs, settings.
ERD-01 and SRS Section 6 match the schema (`tests/test_schema.py`). Order items copy the unit price so history is stable.

**5. How do you trace requirements to code and tests?**
`requirements.json` maps each FR/NFR to tests; `verify.py` runs all tests and writes `REQUIREMENTS_CHECKLIST.md`:
102 of 115 requirements verified by passing tests, 9 partly verified, 1 recorded deviation (NFR-009), 1 deployment step,
2 not verified. In Jira every story has its FRs and acceptance criteria, and each of TC-01 … TC-62 is linked to its story.

**6. What is your testing strategy?**
pytest unit and integration tests per module plus 16 Playwright browser journeys in headless Chrome: 204 test cases,
all passing (5 Dec 2026). Line coverage: 93.0 % of business logic (services, repositories, adapters, domain.py) and
92.8 % of the whole `omsw` package. The 62 manual test cases are a separate, human execution recorded on video —
automated results are not presented as manual results.

**7. How did you use GitHub and Jira?**
Repository `judymeloukk/aysh-care`; final work on `feature/phase2-final-submission`, merged through PR #1
(merge commit ad60a59), documentation fix through PR #2. Jira project OMSW: 4 Release-1 epics, 18 stories with
story points (68), 4 sprints (`Sprint 1: Accounts & Catalogue`, `Sprint 2: Shopping & Ordering`,
`Sprint3:Fulfilment & Inventory`, `Sprint 4: Testing & Release`), Blocks links for dependencies.
Be honest if asked: the final-submission commits were made with an AI assistant on the team's behalf.

---

## Trade-offs anyone may be asked

| Decision | Why | Cost |
|---|---|---|
| SQLite | No server to install; one file; `BEGIN IMMEDIATE` gives safe concurrency for this load | Not for many concurrent writers; a production move would be PostgreSQL |
| Server-rendered Jinja2 + Bootstrap | Simple, accessible, works without a JS framework | Less interactive than a SPA |
| Simulated payment gateway | No real card data in a student project; Adapter makes the swap easy | Real gateway integration is not demonstrated |
| scrypt instead of bcrypt | bcrypt package unavailable; scrypt is equally strong | Deviation from the SRS wording that must be explained |
| Outbox e-mails in development | Testable without a mail server | Real SMTP needs configuration (`OMSW_NOTIFIER=smtp`) |
