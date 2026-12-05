# Aysh Care — final repository and rubric audit (5 December 2026)

Group F1 · Thomas Fekry Fayez, Susanah El Kess Dawoud, Judy Melouk · Repository `judymeloukk/aysh-care`.
Audited commit: `main` at `d9e773a` (merge of PR #2). Fixes are on branch `audit/final-submission-review`, submitted for review, not merged.
The official rubric file `SW_Project_Grading_Rubric-phase_2.docx` was not available to the audit; the item list and marks below come from the audit brief.

Statuses used: **VERIFIED COMPLETE**, **FIXED AND SUBMITTED FOR REVIEW**, **PENDING TEAM ACTION**.

## 1. What was run

| Check | Result |
|---|---|
| Full test suite (`pytest tests`, Chrome 158 headless via `OMSW_CHROME`) | 204 passed, 0 failed, 0 skipped; exit code 0 (188 unit/integration + 16 browser) |
| Line coverage, business logic (`omsw/services`, `repositories`, `adapters`, `domain.py`) | 93.0 % (1289 / 1386 lines) |
| Line coverage, whole `omsw` package | 92.8 % (2357 / 2539 lines) — an earlier session reported 94 %; this run measured 92.8 % with the project's own `sys.monitoring` counter |
| App start following the README (`init-db`, `create-admin`, `seed-demo`, `run`) | Starts; 7 guest, 11 admin and 4 customer GET pages return 200 with no server error; registration creates an inactive account (e-mail verification) |
| Stored password hash | `scrypt:32768:8$…` (Werkzeug scrypt) |
| Responsive run (`capture_screens.py`, 27 pages × 360/768/1280 px) | 81 page views, 0 horizontal overflow, 0 non-200 — after fixing one defect (Section 3) |
| IMPL-01 against the code (`extract_code.py`) | All 54 routes and every public method of the drawn classes present after the fix |
| Manual execution of TC-01 … TC-62, video, Edge/Firefox/Safari | **Not done** — no recorded evidence exists in the repository |

## 2. Issues found and fixed on the audit branch (FIXED AND SUBMITTED FOR REVIEW)

| # | Issue | Fix |
|---|---|---|
| 1 | `/admin/users/<id>` scrolled sideways at 360 px (216 px) — NFR-032 defect | Order-history table wrapped in `.table-responsive`; browser test extended (fails before, passes after) |
| 2 | Seven working screens had no screenshot (forgot password, order confirmation, product new/edit form, categories, customer detail, audit log) | Added to `capture_screens.py`; evidence regenerated: 81 screenshots |
| 3 | IMPL-01 lacked `ProductRepository.featured`, `CatalogService.featured`, `OrderQueries.customer_summary`; `code_model.json` stale | Regenerated `code_model.json`; methods added on all three IMPL-01 pages |
| 4 | Documents said bcrypt where the code uses scrypt (SRS USERS table, SRS and report TC-54, Stage 2 SD-02) | Now say scrypt; NFR-009 keeps its wording with a documented-deviation note |
| 5 | SRS legend called Sprint 3 "Sprint 3: Fulfilment & Inventory" | Quoted as stored in Jira: `Sprint3:Fulfilment & Inventory` |
| 6 | SRS bonus row cited "reviewed pull request #1" and 60 page views (old repository meaning) | Cites `feature/phase2-final-submission`, PR #1, merge commit ad60a59, 81 page views |
| 7 | Report Section 7.1 cited commit `68ba5fa`, which is not in this repository | Reworded: the fix was made in the earlier base repository |
| 8 | Report/README/rubric counts (20 pages, 60 views) | Updated to 27 pages, 81 views; README states the coverage scope |
| 9 | `COMMIT_PLAN.md` presented per-member `--author` commits that never happened | Status note: commits were made by Claude on the team's behalf |
| 10 | Five docstrings said "Code review PR #1" (ambiguous: PR #1 is now the final-submission PR) | "Code review in the earlier base repository (its PR #1)" |

Not changed on purpose: Phase 1 PDF (historical; still says bcrypt), Jira (TC-54 description still says bcrypt — Jira is not modified by this audit), the poster (no source file in the repository; its "60 page views" figure is dated 29 Nov / 3 Dec and was true for that run).

## 3. Compliance matrix (rubric rows)

| Rubric item (marks) | Evidence (exact) | Status | Complete & correct? | Remaining action | Risk |
|---|---|---|---|---|---|
| SRS — IEEE template, Jira | `Phase-2/stage1-srs/AyshCare_SRS_v2.1_Phase2.docx`; Jira OMSW (111 issues, 4 sprints, AC on 18 stories) | VERIFIED COMPLETE (+ fixes 4–6 in review) | Yes after PR | Merge the audit PR | Low |
| SRS — FRs / NFRs | FR-001 … FR-082, NFR-001 … NFR-033; `REQUIREMENTS_CHECKLIST.md` 102/115 verified | VERIFIED COMPLETE | Yes; 2 not verified + 1 deployment step are disclosed | None | Low |
| SRS — use cases, activity, ERD/tables, class diagram | `UCD-01`, `AD-01…03`, `SM-01`, `ERD-01`, `ClassDiagram-V1`; schema test passes | VERIFIED COMPLETE | Yes (ERD matches `schema.sql`, 16 tables) | None | Low |
| Sequence diagrams incl. SSDs (1) | `Phase-2/stage2-sequence/` SD-01…12, SSD-01…12 + Stage 2 doc | FIXED AND SUBMITTED FOR REVIEW (SD-02 text) | Yes after PR | Merge PR | Low |
| System architecture + architectural pattern (1) | `ARCH-01`, `PKG-01`; Layered + MVC enforced by `test_architecture.py` | VERIFIED COMPLETE | Yes | None | Low |
| Implementation class diagram with MVC (2) | `IMPL-01` (3 pages) generated from `code_model.json` | FIXED AND SUBMITTED FOR REVIEW | Yes after PR (3 methods added) | Merge PR; open IMPL-01 once in draw.io to confirm layout | Low |
| Front end, HTML/Bootstrap (0, −1 if missing) | 44 templates; all 54 routes served; 27 screens captured | FIXED AND SUBMITTED FOR REVIEW | Yes after PR (one 360 px defect fixed) | Merge PR | Low |
| Implementation, ≥ 5 modules tested (3) | MOD-01 … MOD-09, Section 4 table; 204 tests pass | VERIFIED COMPLETE | Yes | Name the modules in the discussion | Low |
| Test-case table + manual execution + video (2) | Template + TC-01…TC-62 in report (automated column filled; manual column empty); no video in repository | **PENDING TEAM ACTION** | Table yes; manual run and video **no** | Run Section 6 sheet, record video, fill the manual column | **High — up to 2 marks** |
| Discussion (3, per student) | `Phase-2/DISCUSSION_PREP.md` | PENDING TEAM ACTION | Material ready | Rehearse | Medium |
| Bonus: ≥ 2 design patterns (2) | Repository (`repositories/`), Adapter (`adapters/payment_gateway.py`, `adapters/notifier.py`), Observer (`services/alerts.py` + `inventory.py`); `PAT-01…03`, `ClassDiagram-V3` | VERIFIED COMPLETE | Yes (implemented and tested, not only documented) | Explain in discussion | Low |
| Bonus: documentation + Object + Communication diagrams (1) | `OBJ-01` (from a real run), `COM-01…05`, stage documents | VERIFIED COMPLETE | Yes | None | Low |
| Bonus: GitHub usage (1) | Branches, PR #1 and #2 merged, report 10.1 real history | VERIFIED COMPLETE | Yes; commits were made by an AI assistant on the team's behalf — say so if asked | Merge audit PR | Low–medium |
| Bonus: responsive design (1) | 81 screenshots, `responsive_results.json` (Chrome only) | FIXED AND SUBMITTED FOR REVIEW | Chrome yes; Edge/Firefox/Safari **not tested** | OMSW-29 browser check | Low |
| Bonus: poster, printed (1) | `Phase-2/poster/AyshCare_Poster_A2.pdf` (A2, images ≥ 229 ppi; problem, solution/features, technology, architecture, patterns, screenshots) | PENDING TEAM ACTION | PDF yes; **print required** | Print A2 and bring it | **Medium — 1 mark** |

## 4. Modules (verified against the code and the test run of 5 Dec 2026)

| Module | Functionality | Main source files | FRs | Test files (all passed) |
|---|---|---|---|---|
| MOD-01 Accounts and Access | register, verify, log-in, lock-out, reset, profile, addresses, user admin | `controllers/auth.py`, `account.py`, `admin_users.py`; `services/accounts.py`, `users_admin.py`; `repositories/users.py`; `security.py` | FR-001 … FR-017 | `test_accounts.py` (25), `test_security.py` (19), `test_admin_users.py` (14) |
| MOD-02 Catalog and Search | categories, product page, search, filters | `controllers/catalog.py`; `services/catalog.py`; `repositories/products.py` | FR-018 … FR-025 | `test_catalog.py` (20) |
| MOD-03 Cart and Billing | cart lines, limits, bill, invoice | `controllers/cart.py`; `services/cart.py`; `repositories/settings.py` | FR-026 … FR-035 | `test_cart.py` (18) |
| MOD-04 Order Management | checkout, order creation, tracking, cancel, admin workflow | `controllers/checkout.py`, `orders.py`, `admin_orders.py`; `services/orders.py`, `lifecycle.py`, `order_queries.py`; `domain.py` | FR-034 … FR-042, FR-057 … FR-063 | `test_checkout.py` (15), `test_orders.py` (15) |
| MOD-05 Payment | card authorisation, COD, refunds | `adapters/payment_gateway.py`; `services/orders.py`, `lifecycle.py` | FR-043 … FR-047 | `test_checkout.py`, `test_orders.py` |
| MOD-06 Prescription | upload, encrypted storage, approve/reject | `services/prescriptions.py`; `adapters/file_storage.py` | FR-048 … FR-056 | `test_prescriptions.py` (12) |
| MOD-07 Product and Inventory | product admin, stock, restock, low-stock alert, expiry | `controllers/admin.py`, `admin_inventory.py`; `services/products_admin.py`, `inventory.py`, `alerts.py` | FR-064 … FR-073 | `test_admin_products.py` (15), `test_inventory.py` (13) |
| MOD-08 Notifications | templated e-mails, outbox/SMTP | `adapters/notifier.py`; `services/notifications.py` | FR-075 … FR-081 | `test_notifier.py` (3) |
| MOD-09 Audit and Settings | audit log, configurable settings | `services/audit.py`; `repositories/settings.py` | FR-074, FR-082 | `test_admin_users.py`, `test_cart.py` |

Also: `test_architecture.py` (5), `test_schema.py` (5), `test_cli.py` (5), `test_clock.py` (3), `test_performance.py` (1), browser journeys (16).

## 5. Remaining team actions

| Action | Type | Jira |
|---|---|---|
| Review and merge the audit PR | Team (Judy) | — |
| Run TC-01 … TC-62 by hand using Section 6, fill result/tester/date in the report table | Team, manual | OMSW-27 |
| Record the execution video and note timestamps | Team, manual | OMSW-28 |
| Check Edge and Firefox; Safari needs Apple hardware — if none, state "Safari not tested" in the report | Team / device | OMSW-29 |
| Print the A2 poster | Team / print shop | OMSW-30 |
| Install the Claude Code plugins on each machine (`scripts/setup-claude-plugins.sh`) | Team, on their machines | — |
| Rehearse with `DISCUSSION_PREP.md` | Each student | — |
| Optional: update Jira TC-54 description from bcrypt to scrypt | Team (Jira) | OMSW-107 |
| After the audit PR is merged: regenerate `REQUIREMENTS_CHECKLIST.md` only if code changes again | Team | — |

**Verdict:** not yet ready for submission. Code, design documents, Jira and GitHub are verified (with the fixes in review).
Still open: manual execution of the 62 test cases and the video (up to 2 marks), the printed poster (1 mark), the browser checks, and the discussion.

## 6. Manual execution sheet (fill in while recording; do not copy automated results)

Tester = the Jira assignee of the test case. Steps, preconditions and expected results are in report Section 8 (TC table).

| TC | Jira | Title | Req. | Tester (Jira assignee) | Manual result | Date | Video timestamp |
|---|---|---|---|---|---|---|---|
| TC-01 | OMSW-49 | Register with valid data | FR-001, FR-003, FR-075 | Thomas |  |  |  |
| TC-02 | OMSW-50 | Register with an existing e-mail | FR-002 | Thomas |  |  |  |
| TC-03 | OMSW-51 | Register with invalid fields | FR-002, NFR-010, NFR-022 | Thomas |  |  |  |
| TC-04 | OMSW-52 | Verify e-mail (valid and expired link) | FR-004, NFR-015 | Thomas |  |  |  |
| TC-05 | OMSW-53 | Update profile and change password | FR-005 | Susanah |  |  |  |
| TC-06 | OMSW-54 | Manage delivery addresses | FR-006 | Susanah |  |  |  |
| TC-07 | OMSW-55 | Log in as customer and as admin | FR-007, FR-009 | Thomas |  |  |  |
| TC-08 | OMSW-56 | Log in with unverified / deactivated account | FR-008 | Thomas |  |  |  |
| TC-09 | OMSW-57 | Role-based access | FR-010, NFR-012 | Thomas |  |  |  |
| TC-10 | OMSW-58 | Account lock-out | FR-011, FR-077 | Thomas |  |  |  |
| TC-11 | OMSW-59 | Password reset | FR-012, FR-076, NFR-015 | Thomas |  |  |  |
| TC-12 | OMSW-60 | Log-out and idle time-out | FR-013, FR-014 | Thomas |  |  |  |
| TC-13 | OMSW-61 | View and search users | FR-015, FR-016 | Thomas |  |  |  |
| TC-14 | OMSW-62 | Deactivate and reactivate account | FR-017 | Thomas |  |  |  |
| TC-15 | OMSW-63 | Browse by category | FR-018, FR-019, FR-022 | Judy |  |  |  |
| TC-16 | OMSW-64 | Product details page | FR-020 | Judy |  |  |  |
| TC-17 | OMSW-70 | Expired and deleted products hidden | FR-021, FR-073, NFR-005 | Judy |  |  |  |
| TC-18 | OMSW-71 | Keyword search | FR-023 | Judy |  |  |  |
| TC-19 | OMSW-72 | Search filters and no results | FR-024, FR-025 | Judy |  |  |  |
| TC-20 | OMSW-73 | Add to cart | FR-026 | Susanah |  |  |  |
| TC-21 | OMSW-74 | Add to cart as guest | FR-027 | Susanah |  |  |  |
| TC-22 | OMSW-75 | Update, remove and persist cart | FR-028, FR-030 | Susanah |  |  |  |
| TC-23 | OMSW-76 | Quantity limits | FR-029 | Susanah |  |  |  |
| TC-24 | OMSW-77 | Bill calculation and speed | FR-031, FR-033, NFR-002 | Susanah |  |  |  |
| TC-25 | OMSW-78 | Free delivery and settings | FR-032, FR-082, NFR-030 | Susanah |  |  |  |
| TC-26 | OMSW-79 | Price frozen on order | FR-034, FR-066 | Judy |  |  |  |
| TC-27 | OMSW-80 | Printable invoice | FR-035 | Judy |  |  |  |
| TC-28 | OMSW-81 | Checkout preconditions and options | FR-036, FR-037 | Judy |  |  |  |
| TC-29 | OMSW-82 | Re-validation before confirmation | FR-038, NFR-005 | Judy |  |  |  |
| TC-30 | OMSW-83 | Order with prescription-only medicine | FR-039, FR-041, FR-048 | Judy |  |  |  |
| TC-31 | OMSW-84 | Place cash-on-delivery order | FR-040 – FR-042, FR-071, FR-078, NFR-006 | Judy |  |  |  |
| TC-32 | OMSW-85 | Card payment authorised | FR-043, FR-044 | Thomas |  |  |  |
| TC-33 | OMSW-86 | Card payment declined | FR-045 | Thomas |  |  |  |
| TC-34 | OMSW-87 | Cash payment recorded on delivery | FR-046 | Thomas |  |  |  |
| TC-35 | OMSW-88 | Refund on cancellation | FR-047 | Thomas |  |  |  |
| TC-36 | OMSW-89 | Invalid prescription file | FR-049 | Judy |  |  |  |
| TC-37 | OMSW-90 | Prescription privacy | FR-050, NFR-016 | Judy |  |  |  |
| TC-38 | OMSW-91 | Approve prescription | FR-052 – FR-054, FR-051 | Judy |  |  |  |
| TC-39 | OMSW-92 | Reject prescription | FR-055, NFR-007 | Judy |  |  |  |
| TC-40 | OMSW-93 | Prescription bypass blocked | FR-056, NFR-004 | Judy |  |  |  |
| TC-41 | OMSW-94 | Admin order list and details | FR-057, FR-058 | Susanah |  |  |  |
| TC-42 | OMSW-95 | Order status workflow | FR-059, FR-060, FR-079, NFR-033 | Thomas |  |  |  |
| TC-43 | OMSW-96 | Customer order tracking | FR-061, FR-062, NFR-023 | Thomas |  |  |  |
| TC-44 | OMSW-97 | Customer cancels order | FR-063, FR-071, NFR-007 | Thomas |  |  |  |
| TC-45 | OMSW-98 | Add product | FR-064 | Susanah |  |  |  |
| TC-46 | OMSW-99 | Product validation | FR-065 | Susanah |  |  |  |
| TC-47 | OMSW-100 | Edit and soft-delete product | FR-066, FR-067, NFR-022 | Susanah |  |  |  |
| TC-48 | OMSW-101 | Manage categories | FR-068 | Susanah |  |  |  |
| TC-49 | OMSW-102 | Inventory list and restock | FR-069, FR-070 | Susanah |  |  |  |
| TC-50 | OMSW-103 | Low-stock alert | FR-072, FR-080 | Susanah |  |  |  |
| TC-51 | OMSW-104 | Audit log entries | FR-074, NFR-033 | Susanah |  |  |  |
| TC-52 | OMSW-105 | E-mail service failure | FR-081, NFR-026 | Judy |  |  |  |
| TC-53 | OMSW-106 | Load and response time | NFR-001, NFR-003 | Judy |  |  |  |
| TC-54 | OMSW-107 | HTTPS and password storage | NFR-008, NFR-009 | Thomas |  |  |  |
| TC-55 | OMSW-108 | Customer data isolation | NFR-013, NFR-017 | Thomas |  |  |  |
| TC-56 | OMSW-109 | No card or secret data stored | NFR-011, NFR-020 | Thomas |  |  |  |
| TC-57 | OMSW-110 | Browsers and small screens | NFR-032 | Judy |  |  |  |
| TC-58 | OMSW-111 | First-time user task | NFR-021 | Judy |  |  |  |
| TC-59 | OMSW-112 | Backup and restore | NFR-025 | Judy |  |  |  |
| TC-60 | OMSW-113 | Concurrent orders on last unit | NFR-027, NFR-006 | Judy |  |  |  |
| TC-61 | OMSW-114 | Injection attempts | NFR-014 | Thomas |  |  |  |
| TC-62 | OMSW-115 | Personal-data removal request | NFR-019 | Susanah |  |  |  |
