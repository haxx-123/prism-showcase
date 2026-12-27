# Prism

English | [简体中文](./README.zh-CN.md)

Inventory, billing, memberships, and approval workflows for multi-store retail.

This is the public showcase repository for Prism. The source code lives in a private repository; Prism is an independent project and is not open for commercial sign-up yet. You can walk through a read-only demo store in your browser without an account:

- Live web demo: [prism7.love/?enter=demo](https://prism7.love/?enter=demo)

![Prism inventory table with slide-over record workspace](assets/inventory-workspace-en.png)

## Scope

Prism handles day-to-day operations across multiple stores under one organization: lot-level stock with unit cost and expiration tracking, checkout and inter-store transfers, organization-wide customer memberships with stored value and points, role hierarchies, and visual approval workflows. Every record type (product, lot, bill, member, staff, workflow) gets a single numbered archive (`ARC-...`) and opens in the same slide-over workspace drawer.

The product runs on the web and ships with a thin Windows desktop shell.

## Architecture

![Prism system architecture](assets/architecture.svg)

### Why it is built this way

**Four layers, people first, business second.**
Nginx serves static bundles and the recorded demo directly. The Node application server (BFF) holds opaque session cookies, checks per-request device signatures, and runs coarse capability gates; it forwards the user's JWT and never switches to a service role. Inside PostgreSQL, application roles have no direct table grants. Every read and write passes through explicit database gates split logically into two sides: the People side resolves org/store membership and column visibility first, and the Business side only enforces domain rules. Anything outside a caller's scope returns "not found" instead of "forbidden", so sequential archive numbers cannot be probed.

**Logical soft-split before physical sharding.**
Staff, stores, and customers show up in both org structure and daily transactions, so putting them in separate physical databases early would only buy distributed-transaction complexity. Keeping both sides in one PostgreSQL instance behind an audited cross-side function boundary lets us draw the cut line now and move it physically only when scale asks for it.

**One pricing truth in the database.**
Bill totals, member tier discounts, stored-value deductions, and points live in one set of PostgreSQL functions. The UI and SDK call a read-only `quote` function first and pass that total back on submit; if prices shifted by more than 0.01 before commit, the write rejects instead of recalculating on the client. Two pricing implementations always drift sooner or later.

**Database-driven push without a reverse query.**
On commit, the Business side emits attribute diffs (`old -> new`). The People side narrows eligible viewers in indexed steps (`row -> org/store -> capable roles -> users`) and pushes the diff and recipient list via `NOTIFY` to the application server, which streams it over `/bff/push`. The application server never queries the database back during push delivery. The browser checks the previous value and patches that cell in place, falling back to a full reload on reconnect gaps or permission changes.

**Static recorded web demo.**
The public demo is neither a hardcoded toy frontend nor a sandbox hitting live databases. An offline headless explorer walks real demo organizations through the real server and database, captures request/response pairs into immutable `/demo/<release>/` snapshots on Nginx, and replays reads inside the browser while blocking writes. Visitors click through the real frontend with zero backend load or exposure.

**Policy, visitor, and language on separate axes.**
Compliance, currency, and the business day (in the store's timezone) follow where the organization or store operates. Interface language follows the viewer's own choice. IP only sets unauthenticated entry defaults, such as which regional demo to open. Cross-store totals stay grouped by currency instead of silently converting.

**Workflow deadlock checks before save.**
Before a workflow template can be saved or enabled, a database trigger walks its reachable states and rejects graphs that can stall—such as a parallel join waiting on an unreachable branch—so broken templates fail at edit time rather than mid-approval.

**Thin Windows shell and black-box checks.**
The Windows Electron shell stores signing keys in the computer's security chip (or OS keystore), installs updates side-by-side with automatic rollback if a new build fails to start, and opens full records in separate windows. To keep SQL gates, BFF policies, and UI rules aligned, the repo has an in-house black-box harness that runs transactional rollback SQL diffs, frontend/backend capability parity scans, layout/text-density/accessibility rulers, and multi-device session tests.

## Screens

| Store dashboard | Billing center |
| :---: | :---: |
| ![Store dashboard](assets/dashboard-en.webp) | ![Billing center](assets/billing-en.webp) |

| Roles & permissions | Organization memberships |
| :---: | :---: |
| ![Roles and permissions](assets/roles-en.png) | ![Memberships](assets/members-en.png) |

*All screens are from the public demo organization using fictional demo data.*

## How it is built

Prism is a solo, closed-source project under ongoing development. Product direction, domain rules, architecture boundaries, and acceptance testing are led by the author; code implementation is done with AI coding tools (Gemini, Codex, and Claude).

Two companion local tools were built alongside Prism to keep multi-agent work from drifting:

- [agent-relay](https://github.com/haxx-123/agent-relay-showcase) — Local MCP message bus, desktop console, turn circuit breaker, and zero-priming blind review across coding agents.
- [agent-memory](https://github.com/haxx-123/agent-memory-showcase) — Dependency-graph project memory with importance/care approval ledgers, pre-edit hooks, and a recurring-incident tracker.
