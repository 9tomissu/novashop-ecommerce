# NovaShop — Business Rules

**Version:** 1.0 (initial baseline)  
**Status:** Planned — not yet implemented

These rules define the expected business behavior independently of framework-specific implementation. Requirement IDs refer to [Software Requirements Specification](requirements.md). 

## 1. Product Management

| ID | Rule | Related Requirements |
|---|---|---|
| BR-001 | A product must have a price greater than zero, expressed in whole VND. | FR-010 |
| BR-002 | Each product must have a unique SKU and belong to a valid category. | FR-010, FR-011 |
| BR-003 | Only active products are visible in the public catalog and eligible for new purchases. Deactivation must not remove historical order records. | FR-003, FR-004, FR-007, FR-010 |

## 2. Inventory Management

| ID | Rule | Related Requirements |
|---|---|---|
| BR-004 | Product stock must be a non-negative integer. | FR-012 |
| BR-005 | Adding, changing, or removing cart items must not change or reserve product stock. | FR-005, FR-006 |
| BR-006 | Successful checkout must reduce stock by the ordered quantity for every order item. Stock must be revalidated during checkout. | FR-007 |
| BR-007 | Concurrent checkouts and stock updates must not cause overselling, negative stock, or lost inventory updates. | FR-007, FR-012 |

## 3. Shopping Cart

| ID | Rule | Related Requirements |
|---|---|---|
| BR-008 | Each customer has one active cart, with at most one cart line per product. | FR-005, FR-006 |
| BR-009 | Cart item quantities must be positive integers. Adding an existing product increases its existing quantity rather than creating another line. | FR-005, FR-006 |
| BR-010 | An addition or quantity increase must be rejected if the resulting cart quantity exceeds current available stock or if the product is inactive. Rejected operations must leave the cart and stock unchanged. Quantity decreases and removal remain possible even if stock has fallen. | FR-005, FR-006 |

## 4. Order Management

| ID | Rule | Related Requirements |
|---|---|---|
| BR-011 | Checkout requires an authenticated customer, a non-empty cart, valid shipping details, active products, and sufficient stock for all items. | FR-007 |
| BR-012 | The backend must calculate order totals using authoritative product prices and validated quantities at checkout. Client-provided totals must not determine the order value. | FR-007 |
| BR-013 | Each order item must preserve the product name, SKU, unit price, and quantity at checkout. Subsequent catalog changes must not alter historical order details or totals. | FR-007, FR-008, FR-010 |
| BR-014 | A successfully placed order starts in PENDING status, and its purchased cart items are removed from the cart. Checkout does not charge real money. | FR-007 |
| BR-015 | Only permitted order status transitions may be performed. Customers may cancel their own PENDING or CONFIRMED orders; admins may perform the allowed transitions. | FR-009, FR-013 |
| BR-016 | Successful cancellation must restore the ordered stock exactly once. Repeated cancellation requests must not restore stock again. Cancellation does not automatically repopulate the cart. | FR-009, FR-013 |
| BR-017 | For the initial dashboard, simulated sales totals include delivered orders only. Cancelled orders must not count toward this total. | FR-017 |

The order total is the sum of each order item's quantity multiplied by its recorded unit price. Separate taxes, shipping fees, and discounts are not modeled in the MVP.

## 5. Access Control

| ID | Rule | Related Requirements |
|---|---|---|
| BR-018 | Public registration creates Customer accounts only. Administrative roles must be assigned through a controlled process, not a public registration field. | FR-001, FR-014 |
| BR-019 | Customers may access and modify only their own carts, profiles, and orders, subject to permitted operations. Ownership must be checked against the authenticated identity. | FR-005, FR-006, FR-008, FR-009, FR-014, FR-016 |
| BR-020 | Only admins may perform administrative catalog, inventory, and order management operations or access the admin dashboard. | FR-010, FR-011, FR-012, FR-013, FR-014, FR-017 |
| BR-021 | A request by a customer for another customer's order must return no protected data. The planned API response is 404 Not Found to avoid revealing whether the order exists. | FR-008, FR-009, FR-014 |

## 6. Transaction Integrity

| ID | Rule | Related Requirements |
|---|---|---|
| BR-022 | Order creation, order item creation, stock reduction, and removal of purchased cart items must be atomic. If any step fails, all changes from that checkout must be rolled back. | FR-007, NFR-004 |
| BR-023 | Cancellation status changes and stock restoration must be atomic and safe under concurrent or repeated cancellation requests. | FR-009, FR-013, NFR-004 |
| BR-024 | Rollback must not automatically create another order. Any permitted retry must begin a new transaction and revalidate business conditions. A retry must not duplicate an already committed order. | FR-007, NFR-004, NFR-007 |

## 7. Order Status Transitions

| Current Status | Allowed Next Status | Authorized Actor |
|---|---|---|
| PENDING | CONFIRMED | Admin |
| PENDING | CANCELLED | Order owner or Admin |
| CONFIRMED | SHIPPED | Admin |
| CONFIRMED | CANCELLED | Order owner or Admin |
| SHIPPED | DELIVERED | Admin |
| DELIVERED | None | — |
| CANCELLED | None | — |

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> CONFIRMED
    PENDING --> CANCELLED
    CONFIRMED --> SHIPPED
    CONFIRMED --> CANCELLED
    SHIPPED --> DELIVERED
    DELIVERED --> [*]
    CANCELLED --> [*]
```

Stock is reduced at successful checkout, not at confirmation or shipment. Stock is restored only on a successful transition to CANCELLED. An already cancelled order is a terminal state; repeated cancellation must have no additional inventory effect.

## 8. Implementation Notes

These are planned design approaches, not completed features:

- Use database constraints for valid prices, stock quantities, and unique identifiers.
- Use transactions and row-level locking or conditional atomic updates for stock allocation and cancellation.
- Verify authentication and object ownership on the server for each protected operation.
- Define the checkout duplicate-request strategy during API design before enabling automatic retries.

See [User Stories](user-stories.md) for selected acceptance scenarios.
