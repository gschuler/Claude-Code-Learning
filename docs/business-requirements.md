# Business Requirements Document: Buy & Checkout Platform

> **For educational purposes only.** This BRD describes a fictional business so that the code in this repository has realistic requirements to grow against. The company, people and figures are invented. Requirement status reflects the code at commit `2bb0e0c` (2026-11-22).

| | |
|---|---|
| **Document** | Business Requirements Document (BRD) |
| **Version** | 0.2 (draft; questions Q1–Q7 decided) |
| **Status** | Draft |
| **Date** | 2026-12-06 |
| **Covers** | `Marketplace/` and `Checkout/` solutions in this repository |

---

## 1. Purpose

This document sets out what the business needs the Buy & Checkout platform to do, why, and in what order. It is the shared reference for deciding what to build next. It also records which needs the current code already meets, which it meets only partly, and which it doesn't meet yet.

It describes **business needs and rules**, not technical design. Architecture decisions live in `CLAUDE.md` and the code itself.

## 2. Business context

### 2.1 Background

A small online marketplace connects independent **sellers** (small shops: electronics, home goods, books) with **buyers**. Sellers list products with a price and available stock. Buyers browse the catalog, fill a cart, check out, pay, and receive a shipment.

The platform is split into two services that match two business areas:

| Business area | Service | Responsibility |
|---|---|---|
| Catalog | **Marketplace** | Who sells what, at what price, and how many are available |
| Sales & fulfilment | **Checkout** | What a buyer is buying, the resulting order, payment state and shipment |

### 2.2 Problem statement

Today the two services work in isolation. Checkout accepts whatever product name and price the caller sends and never checks stock, so a buyer could pay a price they invented or buy an item that's sold out. No one has to sign in, so anyone can see or change any cart or order. Shipments can be looked up, but nothing creates them. The business can't trust the platform to take real orders until these gaps are closed.

### 2.3 Business objectives

| ID | Objective | Measure of success |
|---|---|---|
| OBJ-1 | Buyers can complete a purchase from browsing to delivery | A paid order can be followed to a delivered shipment end to end |
| OBJ-2 | Orders are trustworthy | 0 orders with a price different from the catalog price at checkout time; 0 oversold items |
| OBJ-3 | Sellers manage their own catalog | A seller can list, re-price and restock products without help |
| OBJ-4 | Data is protected | Every request that reads or changes buyer or seller data is authenticated and authorized |
| OBJ-5 | The platform stays easy to learn from and change | Every business rule has an automated test; build stays warning-free |

## 3. Stakeholders and users

| Role | Description | Main interests |
|---|---|---|
| **Buyer** | Person purchasing products | Clear prices, accurate stock, reliable checkout, delivery tracking |
| **Seller** | Shop owner listing products | Easy listing, control over price and stock, visibility of their sales |
| **Operator** (fulfilment staff) | Ships paid orders | A list of orders to ship, a way to record shipments and their progress |
| **Platform owner** | Runs the marketplace | Trust (no fraud or overselling), growth, low running cost |
| **Development team** (learners) | Build and maintain the platform | Clear requirements, small increments, good test coverage |

## 4. Scope

### 4.1 In scope

- Seller registration and product catalog management
- Catalog browsing
- Shopping cart, checkout and order lifecycle (pending → paid / cancelled)
- Payment **status** tracking (a simulated payment, not a real payment provider)
- Shipment creation and tracking
- Authentication and role-based access for buyers, sellers and operators
- Integration between Checkout and Marketplace for price and stock

### 4.2 Out of scope (for this BRD)

- Real payment processing, refunds and chargebacks
- Taxes, discounts, coupons and promotions
- Product reviews and ratings
- Real carrier integrations (labels, live tracking feeds)
- Seller payouts and commissions
- User interface. The platform is API-only; any UI is a separate concern.

## 5. Current state

| Area | What exists today | Main gaps |
|---|---|---|
| Catalog | Register and view sellers; create, list and view products (price + currency, stock) | No update of price/stock; out-of-stock items still listed; no search |
| Cart | Create cart, add/merge items, remove items, view totals | Price and name supplied by the caller; no stock check; no owner |
| Orders | Checkout creates a pending order; view, pay, cancel | "Pay" only flips a status; stock never decremented; no currency |
| Shipments | Look up a shipment by id or by number (`SHP-000000`) | Nothing creates shipments; no status lifecycle |
| Access | None. All endpoints are anonymous. | Everything in section 6.5 |
| Integration | None. Services share only seeded product ids. | Everything in section 6.6 |

## 6. Functional requirements

**Priority** uses MoSCoW: **M**ust, **S**hould, **C**ould, **W**on't (this time).
**Status** is one of **Done**, **Partial** or **Planned**.

### 6.1 Catalog (Marketplace)

| ID | Requirement | Priority | Status |
|---|---|---|---|
| CAT-01 | A seller can register with a name and a valid email address. | M | Done |
| CAT-02 | Anyone can view a seller's public profile. | M | Done |
| CAT-03 | A seller can list a product with a name, a price (amount + currency) and an initial stock. The seller must exist. | M | Done |
| CAT-04 | Buyers can browse the full catalog. | M | Done |
| CAT-05 | Buyers can view a single product's details. | M | Done |
| CAT-06 | A seller can change the price and stock of **their own** products. | M | Planned |
| CAT-07 | Out-of-stock products are hidden from catalog browsing. They can still be opened by id, and existing orders are unaffected (Q7). | S | Planned |
| CAT-08 | Buyers can search and filter the catalog (by name, seller, price range), with pagination. | C | Planned |
| CAT-09 | A seller's email is unique across the platform. | S | Planned |
| CAT-10 | A seller can deactivate a product so it can't be added to carts. Existing orders are unaffected. | C | Planned |
| CAT-11 | Products with 5 or fewer units left are flagged as **low stock**, so buyers can be warned ("only 3 left"). The API provides the flag; showing the warning is a UI concern (Q2, BR-17). | S | Planned |
| CAT-12 | A product can have different prices in different currencies. Not needed now, but today's design must not block it (Q4). | W | Planned |

### 6.2 Cart (Checkout)

| ID | Requirement | Priority | Status |
|---|---|---|---|
| CRT-01 | A buyer can start a new cart. | M | Done |
| CRT-02 | A buyer can add a product and quantity to an open cart. Adding a product already in the cart increases its quantity. | M | Done |
| CRT-03 | A buyer can remove a product from an open cart. | M | Done |
| CRT-04 | A buyer can view the cart with line subtotals and a total. | M | Done |
| CRT-05 | The product name and unit price in the cart come from the **catalog**, never from the buyer's request. | M | Planned |
| CRT-06 | A product can't be added beyond its available stock, and out-of-stock or deactivated products can't be added. | M | Planned |
| CRT-07 | A buyer can set the quantity of a cart line directly (not only add more). | S | Planned |
| CRT-08 | Each cart belongs to one buyer, and only that buyer can see or change it. | S | Planned |
| CRT-09 | Abandoned carts expire automatically. | W | Planned |

### 6.3 Orders and payment (Checkout)

| ID | Requirement | Priority | Status |
|---|---|---|---|
| ORD-01 | Checking out an open, non-empty cart creates an order in **Pending** status, copying each line's product, name, price and quantity. The cart is then closed. | M | Done |
| ORD-02 | A buyer can view an order with its lines, total and status. | M | Done |
| ORD-03 | A buyer can pay a pending order, which moves it to **Paid**. | M | Partial: status change only, no payment step |
| ORD-04 | A buyer can cancel a pending order, which moves it to **Cancelled**. | M | Done |
| ORD-05 | Stock in the catalog is reduced **when an order is paid**, not at checkout. If any line no longer has enough stock, the payment is refused, the order stays Pending, and the buyer is told which products are short (Q2, BR-15). | M | Planned |
| ORD-06 | Cancelling a pending order never changes stock, because no stock has been taken yet (follows from Q2). | S | Done (nothing reduces stock yet; must stay true once ORD-05 is built) |
| ORD-07 | A buyer can list their own orders, newest first. | S | Planned |
| ORD-08 | Payment goes through a simulated payment step that can succeed or fail. A failed payment leaves the order Pending. | C | Planned |
| ORD-09 | Orders and cart lines record the currency of their prices (BRL for now), and every line in an order uses the same currency. Recording it now leaves room for more currencies later (Q4). | S | Planned |

### 6.4 Fulfilment and shipments (Checkout)

| ID | Requirement | Priority | Status |
|---|---|---|---|
| SHP-01 | Anyone holding a shipment number can look the shipment up. Lookup ignores letter case and surrounding spaces. | M | Done |
| SHP-02 | A shipment can be looked up by its internal id. | S | Done |
| SHP-03 | An operator can create **the** shipment for a **Paid** order, recording the carrier. Orders in any other status, or orders that already have a shipment, are refused (Q6, BR-16). | M | Planned |
| SHP-04 | The system generates each shipment's number (`SHP-` + 6 digits); it's unique and never reused. | M | Planned (format and uniqueness exist; generation doesn't) |
| SHP-05 | A shipment moves through **Created → In transit → Delivered**, and each change is time-stamped. These are shipment statuses only; the order's status stays Paid (Q3). | S | Planned |
| SHP-06 | An order with a shipment can no longer be cancelled. | S | Planned |
| SHP-07 | A buyer viewing their order can see its shipment and delivery progress, if it has one. | C | Planned |

### 6.5 Identity and access

| ID | Requirement | Priority | Status |
|---|---|---|---|
| IAM-01 | Users must sign in before using any endpoint except public catalog browsing and shipment lookup by number. | M | Planned |
| IAM-02 | Every user has one or more roles: **Buyer**, **Seller**, **Operator**. | M | Planned |
| IAM-03 | Sellers can only create and change products that belong to them. | M | Planned |
| IAM-04 | Buyers can only see and change their own carts and orders. | M | Planned |
| IAM-05 | Only operators can create shipments or change their status. | M | Planned |

### 6.6 Integration between services

| ID | Requirement | Priority | Status |
|---|---|---|---|
| INT-01 | When an item is added to a cart and again at checkout, Checkout calls Marketplace over HTTP to confirm the product exists and is active, and to get its current price and stock (Q1). | M | Planned |
| INT-02 | When an order is paid, Checkout calls Marketplace over HTTP to reduce stock for every line in one step. If Marketplace refuses (not enough stock), the payment is refused (Q1, Q2). | M | Planned |
| INT-03 | If Marketplace is unavailable, Checkout refuses to add items, check out or take payment, with a clear error. It never falls back to unchecked data. | S | Planned |
| INT-04 | The services exchange events/messages instead of direct calls, so Checkout keeps working while Marketplace is briefly down. Planned for later in Appendix B. | W | Planned |

## 7. Business rules

Rules marked **Enforced** are already checked in the domain model and covered by tests.

| ID | Rule | Status |
|---|---|---|
| BR-01 | A seller needs a non-empty name and an email that contains `@`. | Enforced |
| BR-02 | A product needs a seller, a non-empty name, a price greater than zero and stock of zero or more. | Enforced |
| BR-03 | A price's currency is a 3-letter ISO code (e.g. `BRL`), stored in upper case. For now the only accepted currency is BRL (Q4). | Partly enforced: ISO format checked in the catalog; BRL-only not enforced |
| BR-04 | Stock can't go below zero. Taking more than is available is refused. | Enforced in the model, but nothing uses it yet (`Product.DecreaseStock`) |
| BR-05 | Cart quantities must be greater than zero. | Enforced |
| BR-06 | Cart lines need a product, a name and a unit price greater than zero. | Enforced |
| BR-07 | A checked-out cart can't be changed or checked out again. | Enforced |
| BR-08 | An empty cart can't be checked out. | Enforced |
| BR-09 | An order's lines are a copy taken at checkout; later catalog changes don't alter them. | Enforced |
| BR-10 | Only **Pending** orders can be paid or cancelled. | Enforced |
| BR-11 | A shipment number has the format `SHP-` + 6 digits, is unique, and is matched regardless of case. | Enforced |
| BR-12 | A shipment needs an order and a non-empty carrier. | Enforced |
| BR-13 | Only **Paid** orders can be shipped. | Planned (SHP-03) |
| BR-14 | A cart line's price must equal the catalog price at the time it was added and is re-checked at checkout. | Planned (CRT-05, INT-01) |
| BR-15 | Stock is taken only when an order is paid. Payment is refused if any line lacks stock. | Planned (ORD-05, INT-02) |
| BR-16 | An order has at most one shipment. | Planned (SHP-03) |
| BR-17 | A product is "low stock" when it has between 1 and 5 units left. | Planned (CAT-11) |

### 7.1 Order and shipment lifecycles (target)

Orders and shipments each have their own statuses (Q3). An order never becomes "Shipped" or "Delivered"; that progress lives on its one shipment (Q6).

```mermaid
stateDiagram-v2
    direction LR
    state "Order" as order {
        [*] --> Pending: checkout
        Pending --> Pending: pay refused (not enough stock)
        Pending --> Paid: pay (stock taken)
        Pending --> Cancelled: cancel
        Paid --> [*]
        Cancelled --> [*]
    }
    state "Shipment (one per paid order)" as shipment {
        [*] --> Created: operator ships a Paid order
        Created --> InTransit: carrier picks up
        InTransit --> Delivered: carrier confirms delivery
        Delivered --> [*]
    }
```

Today the order statuses all exist. The pay step doesn't check stock yet, and shipments have no statuses.

## 8. Non-functional requirements

| ID | Category | Requirement | Status |
|---|---|---|---|
| NFR-01 | Maintainability | Each service follows Clean Architecture; dependencies point inward (Api → Application/Infrastructure → Domain). | Done |
| NFR-02 | Quality | Every business rule and endpoint behaviour has automated unit or integration tests; the build has no warnings. | Done (ongoing) |
| NFR-03 | API contract | Errors use ProblemDetails: `400` for broken rules, `404` for missing resources; later `401`/`403` for access and `409` for conflicts. | Partial (400/404 done) |
| NFR-04 | Documentation | Each API publishes an OpenAPI document and an interactive reference in development. | Done |
| NFR-05 | Data | Each service owns its own database. Schema changes are applied with versioned migrations without losing data. | Partial: separate databases yes; migrations not yet (`EnsureCreated`) |
| NFR-06 | Consistency | Concurrent purchases of the last items in stock never oversell (e.g. optimistic concurrency on stock). | Planned |
| NFR-07 | Security | No secrets in the repository; HTTPS outside local development; authentication per section 6.5. | Partial |
| NFR-08 | Deployability | Both services run locally with one command (`docker compose up`). | Done |
| NFR-09 | Observability | Structured logs with a correlation id across both services, and a health-check endpoint per service. | Planned |
| NFR-10 | Performance | Single-item reads respond within 200 ms (p95) on a developer machine; catalog listing is paginated before it exceeds 100 items. | Planned |
| NFR-11 | Simplicity | No new third-party library without the team agreeing first. | Done (team rule) |

## 9. Assumptions and constraints

**Assumptions**
- Single region and a single currency, BRL (Q4). To keep room for more currencies later (CAT-12):
  - every amount is stored together with its currency, never as a bare number;
  - prices stay a `Money` value (amount + currency), so a product can later have one price per currency;
  - totals are only ever added up within one currency.
- Checkout and Marketplace talk through direct HTTP calls for now (Q1). Appendix B plans the move to events/messages.
- Order volume is small; a relational database per service (SQLite) is enough for now.
- Payment is simulated; no card data ever touches the platform.

**Constraints**
- .NET 10 / ASP.NET Core; EF Core with SQLite; Minimal APIs.
- The two services stay independently deployable and never share a database.
- It's a learning project, so changes come in small, test-covered increments.

## 10. Risks and known gaps

| ID | Risk | Impact | Likelihood | Mitigation (requirement) |
|---|---|---|---|---|
| R-1 | Buyers set their own prices because Checkout trusts the price in the request | High | High (today) | CRT-05, INT-01, BR-14 |
| R-2 | Overselling because stock is never checked or reduced | High | High (today) | CRT-06, ORD-05, NFR-06 |
| R-3 | Anyone can read or change any cart, order or product | High | High (today) | IAM-01 to IAM-05 |
| R-4 | Schema changes require deleting the database, so data is lost | Medium | Medium | NFR-05 (migrations) |
| R-5 | Catalog prices have a currency but orders don't, so totals could mix currencies, and adding currencies later would mean reworking stored data | Medium | Low (BRL-only today) | ORD-09, BR-03, section 9 |
| R-6 | With direct HTTP calls, Checkout can't operate when Marketplace is down | Medium | Medium | INT-03 now; INT-04 and Appendix B later |
| R-7 | Seed data in the two services drifts apart | Low | Medium | Generate or verify shared ids in tests |
| R-8 | Because stock is only taken at payment, a buyer can check out and then have the payment refused when the last units sell first | Medium | Medium | Low-stock warning (CAT-11), stock re-checked at checkout (INT-01), clear refusal message (ORD-05) |

## 11. Proposed roadmap

Each phase is a small, shippable increment with its own tests.

| Phase | Theme | Requirements | Outcome |
|---|---|---|---|
| **0** (done) | Foundations | CAT-01 to 05, CRT-01 to 04, ORD-01 to 04, SHP-01 to 02 | Two working APIs with tests and seed data |
| **1** | Identity and access | IAM-01 to IAM-05, CRT-08, ORD-07 | Every action is tied to a signed-in user with the right role |
| **2** | Trustworthy checkout | INT-01 to INT-03, CRT-05, CRT-06, ORD-05, ORD-09, CAT-07, CAT-11, NFR-05, NFR-06 | Prices and stock come from the catalog over HTTP; stock taken at payment; no overselling; migrations in place |
| **3** | Fulfilment | SHP-03 to SHP-07, BR-13, BR-16 | Each paid order can get one shipment, tracked to delivery |
| **4** | Catalog management and polish | CAT-06, CAT-08 to CAT-10, ORD-08, NFR-09 | Sellers self-serve; simulated payments; observability |
| Later | Events/messages, multi-currency | INT-04 (Appendix B), CAT-12 | Services keep working through short outages; prices per currency |

Identity comes first (Q5): it closes risk R-3, and later phases can then rely on knowing who the buyer, seller or operator is.

## 12. Questions and decisions

Each question gets a decision before the related phase starts. Record the answer in the **Decision** column, set **Status** to *Decided*, and update the requirements it affects. To reopen a decision, set Status back to *Open* and note why.

| ID | Question | Options | Decision | Status | Affects |
|---|---|---|---|---|---|
| Q1 | How should Checkout talk to Marketplace? | (a) direct HTTP calls; (b) events/messages; (c) HTTP for reads, events for stock changes | **(a) Direct HTTP calls for now.** Moving to events/messages later is planned in Appendix B. | Decided 2026-12-06 | INT-01, INT-02, INT-04, R-6 |
| Q2 | When is stock taken? | (a) at checkout (reserve, give back on cancel); (b) only when paid | **(b) Only when paid.** Payment re-checks stock and is refused if there isn't enough. Buyers are warned when 5 or fewer units are left (the API exposes this; showing it is mostly a UI concern). | Decided 2026-12-06 | ORD-05, ORD-06, CAT-11, BR-15 |
| Q3 | Where do "Shipped" and "Delivered" live? | (a) order statuses; (b) shipment statuses only, with the order showing its shipment | **(b) Shipment statuses only.** Order statuses stay Pending, Paid and Cancelled; delivery progress is read from the order's shipment. | Decided 2026-12-06 | SHP-05, section 7.1 |
| Q4 | Single currency or several? | (a) BRL only, enforced; (b) multi-currency per seller | **(a) BRL only for now**, but keep room for several currencies later, including different prices for the same product in different currencies. | Decided 2026-12-06 | BR-03, ORD-09, CAT-12, section 9 |
| Q5 | Which comes first: identity or trustworthy checkout? | Keep trustworthy checkout first, or swap them | **Identity first.** The roadmap in section 11 has been reordered. | Decided 2026-12-06 | Roadmap |
| Q6 | Can an order have more than one shipment (partial shipments)? | (a) exactly one; (b) one or more | **(a) Exactly one shipment per order.** | Decided 2026-12-06 | SHP-03, SHP-07, BR-16 |
| Q7 | Should out-of-stock products be hidden or shown as unavailable? | (a) hidden; (b) shown and flagged | **(a) Hidden** from catalog browsing. They can still be opened directly by id, and existing orders are unaffected. | Decided 2026-12-06 | CAT-07 |

New questions go at the bottom of this table with the next free number and Status *Open*.

## 13. Glossary

| Term | Meaning |
|---|---|
| **Aggregate** | A cluster of objects treated as one unit for changes (e.g. a Cart with its items) |
| **Cart** | A buyer's open list of products and quantities, before checkout |
| **Checkout** | Turning an open cart into an order; also the name of the sales service |
| **Order** | A buyer's commitment to buy the cart's contents at the copied prices |
| **Shipment** | The physical dispatch of a paid order, identified by a shipment number |
| **Shipment number** | Human-friendly identifier, `SHP-` + 6 digits (e.g. `SHP-100001`) |
| **Stock** | Units of a product the seller has available to sell |
| **MoSCoW** | Prioritization: Must, Should, Could, Won't (this time) |
| **ProblemDetails** | Standard JSON error format for HTTP APIs (RFC 9457) |

## Appendix A: Where the "Done" requirements live in the code

| Requirement(s) | Code |
|---|---|
| CAT-01, CAT-02, BR-01 | `Marketplace.Domain/Sellers/Seller.cs`, `Marketplace.Api/Endpoints/SellerEndpoints.cs` |
| CAT-03 to 05, BR-02 to 04 | `Marketplace.Domain/Products/Product.cs`, `Marketplace.Domain/Common/Money.cs`, `Marketplace.Api/Endpoints/ProductEndpoints.cs` |
| CRT-01 to 04, BR-05 to 08 | `Checkout.Domain/Carts/Cart.cs`, `Checkout.Domain/Carts/CartItem.cs`, `Checkout.Api/Endpoints/CartEndpoints.cs` |
| ORD-01 to 04, BR-09, BR-10 | `Checkout.Domain/Orders/Order.cs`, `Checkout.Api/Endpoints/OrderEndpoints.cs` |
| SHP-01, SHP-02, BR-11, BR-12 | `Checkout.Domain/Shipments/Shipment.cs`, `Checkout.Api/Endpoints/ShipmentEndpoints.cs` |
| NFR-03 | `*.Api/Errors/ApiExceptionHandler.cs` |
| NFR-08 | `docker-compose.yml` |

## Appendix B: Plan for moving to events/messages (INT-04)

**Status:** not scheduled. Direct HTTP calls are the decision for now (Q1). This plan exists so the HTTP work doesn't block the move later.

### B.1 Why and when

Direct HTTP couples the services: when Marketplace is down, Checkout can't add items, check out or take payment (R-6). Start this plan when any of these happens:
- Marketplace outages start blocking sales.
- A third service needs to react to catalog or order changes (for example notifications or reporting).
- Calls between the services become a noticeable part of response times.

### B.2 Target design

| Event | Published by | Consumed by | Purpose |
|---|---|---|---|
| `ProductListed`, `ProductPriceChanged`, `ProductStockChanged`, `ProductDeactivated` | Marketplace | Checkout | Checkout keeps its own up-to-date copy of the catalog, so adding items and checking out no longer need a live call |
| `OrderPaid` | Checkout | Marketplace | Marketplace takes the stock for the order's lines |
| `StockTaken`, `StockShortage` | Marketplace | Checkout | Confirms the stock was taken, or reports that it couldn't be |

The stock check at payment (BR-15) uses Checkout's local catalog copy. Because that copy can lag slightly behind, Marketplace can still report a `StockShortage` after the payment was accepted. What the business does then (cancel and refund, back-order, or ask the buyer) must be decided before step 5 below.

### B.3 Steps

Each step ships on its own and keeps the HTTP path working until it's replaced.

1. **Prerequisites:** versioned migrations (NFR-05) and correlation ids across services (NFR-09).
2. **Event contracts:** define the events above, with versioning rules, in a small shared contract description.
3. **Reliable publishing:** each service writes events to an *outbox* table in the same transaction as its data change, and a background worker publishes them. Nothing is lost if the broker is briefly down.
4. **Local catalog copy:** Checkout builds its product copy from Marketplace events and uses it for INT-01. HTTP stays as a fallback for products it hasn't seen yet.
5. **Asynchronous stock taking:** Checkout publishes `OrderPaid` instead of calling Marketplace; Marketplace answers with `StockTaken` or `StockShortage`, and Checkout applies the agreed shortage handling.
6. **Remove the HTTP calls** once steps 4 and 5 have run reliably.

Every message handler must be safe to run twice with the same message (idempotent), because a message can be delivered more than once.

### B.4 Choices to make when the plan starts

- **Broker:** a message broker such as RabbitMQ or a cloud service bus, or a simpler database-backed queue to begin with. Any library needs the team's agreement first (NFR-11).
- **Shortage handling** after an accepted payment (see B.2).

### B.5 Done when

- Checkout can add items and check out while Marketplace is stopped for 5 minutes, and stock catches up correctly when it comes back.
- No stock change is lost or applied twice in tests that restart either service mid-flow.
