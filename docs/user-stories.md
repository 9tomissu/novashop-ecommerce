# NovaShop — User Stories and Acceptance Criteria

**Version:** 1.0 (initial baseline)  
**Status:** Planned — not yet implemented

This document covers selected core workflows for the MVP. It is not an exhaustive test suite. See [Requirements](requirements.md) and [Business Rules](business-rules.md) for the full baseline.

## US-001 — Search Products

**Priority:** Must Have  
**Related Requirements:** FR-003, FR-004  
**Related Business Rules:** BR-003

As a visitor, I want to search for products by name so that I can quickly find products that meet my needs.

### Acceptance Criteria

```gherkin
Scenario: Matching products found
  Given the catalog contains an active product named "Gaming Laptop"
  And the catalog contains an inactive product named "Office Laptop"
  When the visitor searches for "laptop"
  Then the results include "Gaming Laptop"
  And the results exclude "Office Laptop"

Scenario: No matching products found
  Given no active product name contains "nonexistent-item"
  When the visitor searches for "nonexistent-item"
  Then the result list is empty
  And the system displays a no-results message
```

## US-002 — Add Product to Cart

**Priority:** Must Have  
**Related Requirements:** FR-005, FR-006, FR-014  
**Related Business Rules:** BR-005, BR-008, BR-009, BR-010, BR-019

As a customer, I want to add products to my shopping cart so that I can purchase multiple products in a single order.

### Acceptance Criteria

```gherkin
Scenario: Add an available product
  Given the customer is authenticated
  And an active product has 5 units in stock
  And the product is not in the customer's cart
  When the customer adds 1 unit to the cart
  Then the cart contains one line for the product with quantity 1
  And the available stock remains 5

Scenario: Add an out-of-stock product
  Given the customer is authenticated
  And an active product has 0 units in stock
  When the customer attempts to add 1 unit to the cart
  Then the system rejects the request
  And the system displays an insufficient-stock message
  And the cart remains unchanged
  And the available stock remains 0

Scenario: Increase an existing cart item quantity
  Given the customer is authenticated
  And an active product has 5 units in stock
  And the customer's cart contains 2 units of the product
  When the customer adds 1 more unit
  Then the existing cart line has quantity 3
  And no duplicate cart line is created
  And the available stock remains 5

Scenario: Exceed available stock
  Given the customer is authenticated
  And an active product has 5 units in stock
  And the customer's cart contains 3 units of the product
  When the customer attempts to add 3 more units
  Then the system rejects the request
  And the cart item quantity remains 3
  And the available stock remains 5
  And the system displays an insufficient-stock message
```

## US-003 — Checkout

**Priority:** Must Have  
**Related Requirements:** FR-007, FR-014, NFR-004, NFR-007  
**Related Business Rules:** BR-006, BR-007, BR-011, BR-012, BR-013, BR-014, BR-019, BR-022, BR-024

As a customer, I want to place an order for the products in my cart so that I can complete a simulated purchase and track my order.

### Acceptance Criteria

```gherkin
Scenario: Successful checkout
  Given the customer is authenticated and has valid shipping details
  And the customer's cart contains 2 units of an active product
  And the product has 5 units in stock at a price of 100000 VND per unit
  When the customer confirms checkout
  Then exactly one new order is created with status PENDING
  And the order item records quantity 2 and unit price 100000 VND
  And the backend calculates the order total as 200000 VND
  And the available stock becomes 3
  And the purchased cart items are removed
  And no real payment is processed

Scenario: Insufficient stock at checkout
  Given the customer is authenticated and has valid shipping details
  And the customer's cart contains 3 units of a product
  And the product now has only 2 units in stock
  When the customer attempts checkout
  Then the system rejects the checkout with an insufficient-stock message
  And no new order or order items are persisted
  And the available stock remains 2
  And the cart item quantity remains 3

Scenario: Failure after inventory update
  Given a checkout transaction has created an order and its items
  And the transaction has reduced inventory but has not committed
  When removal of the purchased cart items fails
  Then the transaction is rolled back
  And no new order or order items are persisted
  And stock and cart contents are restored to their pre-transaction state
  And no automatic order recreation occurs as a result of rollback
```

## US-004 — View Order History 

**Priority:** Must Have  
**Related Requirements:** FR-008, FR-014, NFR-002  
**Related Business Rules:** BR-013, BR-019, BR-021

As a customer, I want to view my order history so that I can review past purchases and track their current statuses.

### Acceptance Criteria

```gherkin
Scenario: View owned orders
  Given customer A is authenticated
  And customer A owns order 101
  And customer B owns order 102
  When customer A views their order history
  Then order 101 is included with its total and status
  And order 102 is excluded

Scenario: No order history
  Given an authenticated customer has no orders
  When the customer views their order history
  Then the system displays an empty order list
  And the system displays a no-orders message

Scenario: Attempt to access another customer's order
  Given customer A is authenticated
  And order 102 belongs to customer B
  When customer A requests order 102 directly
  Then the backend returns 404 Not Found
  And no information about order 102 is disclosed
```

## US-005 — Update Product Stock

**Priority:** Must Have  
**Related Requirements:** FR-012, FR-014  
**Related Business Rules:** BR-004, BR-007, BR-020

As an administrator, I want to update product stock quantities so that the inventory accurately reflects available products.

### Acceptance Criteria

```gherkin
Scenario: Update stock with a valid quantity
  Given the administrator is authenticated and authorized
  And a product has 10 units in stock
  When the administrator sets the stock quantity to 15
  Then the updated stock quantity is 15
  And the new quantity is persisted

Scenario: Reject a negative stock quantity
  Given the administrator is authenticated and authorized
  And a product has 10 units in stock
  When the administrator attempts to set the stock quantity to -1
  Then the system rejects the request
  And the available stock remains 10

Scenario: Reject an unauthorized stock update
  Given a customer is authenticated without administrative privileges
  And a product has 10 units in stock
  When the customer attempts to set its stock quantity to 15
  Then the backend rejects the request with 403 Forbidden
  And the available stock remains 10
```

## Additional Test Coverage Planned

The following scenarios will be elaborated when the relevant features are implemented: concurrent checkout for the last available unit, cancellation and repeated cancellation, invalid order status transitions, historical price preservation, registration, login, and input validation. These are planned tests, not passing test results.
