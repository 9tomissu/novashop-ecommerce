# NovaShop — Software Requirements Specification

**Version:** 1.0 (initial baseline)  
**Status:** Planned — not yet implemented

## 1. Introduction

### 1.1 Purpose

This document defines the functional and non-functional requirements of NovaShop, a full-stack e-commerce portfolio project for electronic devices and computer accessories. It provides a baseline for implementation, testing, and future changes.

### 1.2 Project Scope

NovaShop is a single-vendor B2C application with a customer storefront and an administration dashboard. The MVP supports product discovery, account authentication, shopping cart management, simulated checkout, order tracking, and administrative catalog, inventory, and order management.

## 2. System Actors

| Actor | Description |
|---|---|
| Guest | An unauthenticated visitor who can browse the catalog, search, register, and log in. |
| Customer | An authenticated customer who can manage their own cart and orders. |
| Admin | An authorized administrator who manages the catalog, inventory, and orders. |

Guest is an authentication state, not a stored account role. Customer and Admin are separate account roles.

## 3. Functional Requirements

Must requirements define the MVP. Should requirements are planned enhancements after the core workflow is working.

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | The system shall allow guests to register customer accounts with unique email addresses. | Must |
| FR-002 | The system shall allow registered users to log in and log out. | Must |
| FR-003 | The system shall allow visitors to browse active products and view product details, prices, and availability. | Must |
| FR-004 | The system shall allow visitors to search active products by name using case-insensitive substring matching. | Must |
| FR-005 | The system shall allow customers to add products to their own shopping carts. | Must |
| FR-006 | The system shall allow customers to view, change quantities in, and remove items from their own carts. | Must |
| FR-007 | The system shall allow customers to place simulated orders from non-empty carts with valid shipping details and sufficient stock. | Must |
| FR-008 | The system shall allow customers to view their own order history, order details, and current order statuses. | Must |
| FR-009 | The system shall allow customers to cancel their own orders before shipment, subject to the order status rules. | Must |
| FR-010 | The system shall allow admins to create, update, and deactivate products. | Must |
| FR-011 | The system shall allow admins to manage product categories. | Must |
| FR-012 | The system shall allow admins to update product stock quantities. | Must |
| FR-013 | The system shall allow admins to view orders and perform valid order status transitions, including cancellation. | Must |
| FR-014 | The system shall enforce role-based and object-level access restrictions on protected operations. | Must |
| FR-015 | The system shall allow visitors to filter products by category, sort results, and navigate paginated results. | Should |
| FR-016 | The system shall allow customers to view and update their own profile information. | Should |
| FR-017 | The system shall provide admins with a basic dashboard showing order counts by status and simulated sales totals for delivered orders. | Should |

## 4. Non-functional Requirements

| ID | Category | Requirement | Verification |
|---|---|---|---|
| NFR-001 | Security | Passwords shall be stored using a suitable salted password-hashing algorithm, never as plaintext. | Code and database review |
| NFR-002 | Security | Protected endpoints shall verify authentication and authorization on the server; secrets shall not be committed to source control. | Authorization tests and repository review |
| NFR-003 | Usability | Core storefront workflows shall be usable on mobile and desktop layouts without unintended horizontal overflow. | Browser checks at 375px and 1280px viewport widths |
| NFR-004 | Reliability | Failed checkout and cancellation transactions shall not persist partial business changes. | Integration tests with simulated failures |
| NFR-005 | Maintainability | Backend request handling, business logic, and persistence concerns shall be separated. | Code review |
| NFR-006 | Performance | Product search shall meet a documented response-time target under a defined test workload. The numerical target and environment will be finalized before performance testing. | Documented performance test; target TBD |
| NFR-007 | Testability | Automated tests shall cover successful and rejected checkout, stock conflicts, repeated cancellation, and unauthorized order access. | Automated test suite |
| NFR-008 | Deployability | The application shall provide documented Docker-based setup and automated CI checks. | Clean-environment setup and CI execution |
| NFR-009 | Security | Public deployment shall use HTTPS and shall not expose database credentials or privileged demo accounts to visitors. | Deployment configuration review |

## 5. Out of Scope

- Real payment processing, payment gateway integrations, and refunds.
- Multi-vendor marketplace functionality.
- AI-powered product recommendations.
- Stock reservation with expiration, real shipping-carrier integrations, and returns processing.
- Distributed microservices and dedicated caching infrastructure.
- Product reviews, wishlists, coupons, and email notifications are optional future enhancements, not MVP commitments.

## 6. Assumptions and Constraints

- The application is an educational portfolio project, not a live retail business.
- Product records will be seeded from sample or appropriately licensed data; source attribution and reuse conditions will be documented before importing data.
- Demo users, orders, and shipping details will use synthetic data. Public demo users should not submit real personal information.
- PostgreSQL is the persistent source of truth; the application will own its APIs and business logic.
- The planned architecture is a React/TypeScript frontend and a FastAPI modular backend, deployed using Docker-based tooling.
- A cart does not reserve inventory. Stock is allocated only upon successful order creation.
- The initial release uses VND as a single currency, simulated checkout, and no separate tax, shipping fee, or discount calculation.
- Each product has one SKU and one inventory quantity in the MVP; product variants are deferred.

## 7. Related Documents

- [Business Rules](business-rules.md)
- [User Stories and Acceptance Criteria](user-stories.md)

This baseline may be revised as design and implementation progress. Changes should be reflected in related rules and tests. 
