# API Guidelines

## The Chapai Handloom — Version 1

| Field            | Value                           |
| ---------------- | ------------------------------- |
| Framework        | Next.js                         |
| Language         | TypeScript                      |
| API Architecture | Server Actions + Route Handlers |
| Validation       | Zod                             |
| Database Access  | Mongoose                        |
| Database         | MongoDB                         |
| Service Pattern  | Simple Service Functions        |
| Status           | Approved                        |
| Last Updated     | August 2026                     |

---

# 1. API Architecture

The application uses Next.js as both the frontend and backend application.

V1 does not require a separate Express server.

High-level architecture:

```text
Next.js
│
├── Server Components
│
├── Client Components
│
├── Server Actions
│
└── Route Handlers
        │
        ↓
    Validation
        │
        ↓
   Authorization
        │
        ↓
     Services
        │
        ↓
    Mongoose
        │
        ↓
    MongoDB
```

---

# 2. Server Components

Server Components should be preferred for server-side data fetching when the page does not require browser-side interactivity.

Example:

```text
Product Listing Page
        ↓
Product Service
        ↓
MongoDB
```

Do not make an unnecessary internal HTTP request:

```text
Server Component
        ↓
/api/products
        ↓
Product Service
        ↓
MongoDB
```

when the Server Component can call the service directly.

---

# 3. Client Components

Client Components should be used when browser-side interactivity is required.

Examples:

* Product filters
* Image galleries
* Shopping cart interactions
* Wishlist buttons
* Form interactions
* Modal dialogs
* Interactive UI elements

Client Components should not directly access MongoDB.

---

# 4. Server Actions

Server Actions should be the default mechanism for application-internal mutations.

Use Server Actions for:

* Create appointment
* Create custom order
* Add/remove wishlist
* Update customer profile
* Update address
* Create order
* Submit review
* Apply coupon
* Admin product mutations
* Admin blog mutations

Typical flow:

```text
Client Component
       ↓
Server Action
       ↓
Zod Validation
       ↓
Authentication
       ↓
Authorization
       ↓
Service
       ↓
Mongoose
       ↓
MongoDB
```

---

# 5. Route Handlers

Route Handlers should be used when an actual HTTP endpoint is required.

Examples:

```text
/api/webhooks/razorpay
/api/upload
```

Route Handlers are appropriate for:

* External webhooks
* External integrations
* HTTP APIs required by third parties
* File upload endpoints where required
* Future public API requirements

Do not create Route Handlers simply because an operation exists.

Use Server Actions for internal application mutations whenever possible.

---

# 6. Razorpay Webhook

Razorpay requires an externally accessible HTTP endpoint.

Therefore payment webhooks should use a Route Handler.

Example:

```text
POST /api/webhooks/razorpay
```

Flow:

```text
Razorpay
    ↓
Webhook Route Handler
    ↓
Verify webhook signature
    ↓
Validate event
    ↓
Payment Service
    ↓
Update Order
    ↓
MongoDB
```

Webhook processing must be secure and idempotent.

---

# 7. Service Layer

V1 uses simple service functions.

There is intentionally no Repository layer.

Example:

```text
features/
└── products/
    ├── actions/
    ├── components/
    ├── services/
    │   ├── getProducts.ts
    │   ├── getProductBySlug.ts
    │   ├── createProduct.ts
    │   └── updateProduct.ts
    └── schemas/
```

A service should contain business logic.

---

# 8. Service Responsibilities

Services may:

* Query MongoDB
* Create records
* Update records
* Delete/archive records
* Apply business rules
* Validate business conditions
* Coordinate multiple database operations

Services should not contain UI logic.

Services should not render React components.

Services should not depend on browser APIs.

---

# 9. Example Service

Conceptual example:

```text
getProductBySlug(slug)
        ↓
Product.findOne({
  slug,
  status: "ACTIVE"
})
```

The service owns the database query.

Components should not contain Mongoose queries.

---

# 10. Database Access Rule

Only server-side code may access MongoDB.

Allowed:

```text
Server Component
Server Action
Route Handler
Service
```

Not allowed:

```text
Client Component
Browser JavaScript
Public API response without authorization
```

---

# 11. Validation

All user-controlled input must be validated.

V1 will use Zod.

Validation should happen before business logic.

Example:

```text
Request
  ↓
Zod
  ↓
Valid?
 ├── No → Validation Error
 └── Yes
       ↓
   Authorization
       ↓
     Service
```

---

# 12. Validation Location

Reusable validation schemas should live with the feature.

Example:

```text
features/
└── appointments/
    └── schemas/
        └── appointmentSchema.ts
```

Do not duplicate the same validation rules across multiple files.

---

# 13. Authentication

Authentication determines who the user is.

Examples:

```text
Customer
Admin
Staff
Super Admin
```

Authentication should happen before protected operations.

---

# 14. Authorization

Authorization determines what the authenticated user is allowed to do.

Example:

```text
Customer
    ↓
Can view own orders
    ↓
Cannot manage products
```

Admin:

```text
Admin
    ↓
Can manage products
    ↓
Can manage orders
```

Authorization must always be enforced server-side.

Never rely only on hiding buttons in the UI.

---

# 15. Ownership Checks

Customer-owned resources must be protected.

Examples:

```text
Order
Appointment
Custom Order
Wishlist
Notification
Address
```

A customer must not be able to access another customer's data simply by changing an ID.

Example:

```text
/order/ABC123
```

must verify that the authenticated customer owns the order.

---

# 16. Error Handling

Errors should be predictable and meaningful.

Common error types:

```text
VALIDATION_ERROR
UNAUTHORIZED
FORBIDDEN
NOT_FOUND
CONFLICT
PAYMENT_ERROR
INVENTORY_ERROR
INTERNAL_ERROR
```

Do not expose:

* MongoDB internals
* Stack traces
* Password information
* API secrets
* Payment secrets
* Internal implementation details

to customers.

---

# 17. Error Handling Flow

```text
Action / Route Handler
        ↓
Service
        ↓
Error
        ↓
Known Application Error?
      /   \
    Yes    No
     ↓      ↓
Return    Log
safe      internal
error     details
```

The client should receive a safe, understandable error.

---

# 18. Inventory Validation

Inventory must always be checked server-side.

Example:

```text
Customer requests quantity = 2
Current stock = 1
        ↓
Reject order
```

The client-side cart cannot be trusted.

Inventory must be revalidated immediately before order creation.

---

# 19. Price Validation

The client must never be trusted for final pricing.

The server must calculate:

```text
Product price
+
Variant price
-
Discount
+
Shipping
-
Coupon
=
Final total
```

The order should use server-calculated values.

---

# 20. Coupon Validation

Coupon validation must happen server-side.

The server must verify:

* Coupon exists
* Coupon is active
* Coupon is within validity period
* Minimum order value
* Usage limits
* Applicable products/categories
* Maximum discount

The client may display estimated discounts, but the server remains authoritative.

---

# 21. Order Creation

Order creation should follow:

```text
Cart
 ↓
Authenticate user
 ↓
Validate input
 ↓
Fetch current products
 ↓
Validate variants
 ↓
Validate stock
 ↓
Calculate prices
 ↓
Validate coupon
 ↓
Create payment/order
 ↓
Confirm payment
 ↓
Create order
 ↓
Update inventory
```

Inventory and order operations should be designed to minimize race conditions.

---

# 22. Payment Security

For Razorpay:

The client-side response is not sufficient to mark an order as paid.

The server must verify payment information.

Never trust:

```text
paymentSuccess === true
```

from the browser alone.

---

# 23. Idempotency

Operations that can be repeated must be designed to avoid duplicate effects.

Especially:

* Payment webhook
* Order creation
* Payment confirmation
* Inventory updates

Example:

A Razorpay webhook may be delivered more than once.

The system must not create duplicate order effects.

---

# 24. Logging

Server-side errors should be logged.

Logs should include useful context such as:

```text
operation
userId where appropriate
orderId where appropriate
error type
timestamp
```

Never log:

```text
passwords
JWT secrets
API keys
Razorpay secrets
full payment credentials
```

---

# 25. API Naming

Route Handler paths should use clear resource-based naming.

Examples:

```text
/api/webhooks/razorpay
/api/upload
```

Avoid:

```text
/api/doPayment
/api/getProductsNow
/api/processSomething
```

---

# 26. HTTP Methods

When Route Handlers are used:

```text
GET     → Read
POST    → Create
PUT/PATCH → Update
DELETE  → Delete
```

Use the simplest appropriate method.

---

# 27. Pagination

Admin lists and potentially large customer-facing lists should support pagination.

Examples:

* Products
* Orders
* Customers
* Reviews
* Blogs

Pagination should be implemented when the dataset can reasonably grow.

---

# 28. Sorting

Sorting should be controlled by server-side rules.

Examples:

```text
Products → newest
Orders → newest
Blogs → published date
Reviews → newest
```

Do not blindly pass arbitrary database sort expressions from the client.

---

# 29. Filtering

Filters should be validated.

Example:

```text
gender
category
status
price range
```

Only supported filters should be accepted.

---

# 30. API Response

Route Handlers should use the standard response format defined in:

```text
docs/04-api/API_RESPONSE_FORMAT.md
```

Server Actions may return typed application results instead of HTTP response objects.

---

# 31. Security Rules

Never:

* Trust client prices
* Trust client stock
* Trust client roles
* Trust client payment status
* Expose secrets
* Access MongoDB from client code
* Skip authorization
* Return raw database errors
* Store passwords in plain text

---

# 32. Simplicity Rule

Do not introduce infrastructure unless required.

Avoid unnecessary:

* API layers
* Repository layers
* Generic CRUD abstractions
* Service factories
* Complex dependency injection
* Event buses
* Microservices

V1 should remain a simple modular monolith.

---

# 33. Approved Architecture

The approved V1 architecture is:

```text
UI
 │
 ├── Server Component
 │       ↓
 │    Service
 │       ↓
 │    Mongoose
 │
 └── Client Component
         ↓
     Server Action
         ↓
      Zod
         ↓
  Authentication
         ↓
    Authorization
         ↓
       Service
         ↓
      Mongoose
         ↓
      MongoDB
```

External integrations:

```text
External Service
      ↓
Route Handler
      ↓
Validation
      ↓
Authorization / Signature Verification
      ↓
Service
      ↓
MongoDB
```

This is the approved V1 API/data-access architecture.
