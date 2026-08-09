# Testing Strategy

## The Chapai Handloom — Version 1

| Field            | Value                                   |
| ---------------- | --------------------------------------- |
| Testing Approach | Practical layered testing               |
| Primary Goal     | Protect critical business functionality |
| Coverage Target  | Meaningful coverage, not 100%           |
| Status           | Approved                                |
| Last Updated     | August 2026                             |

---

# 1. Testing Philosophy

Testing should provide confidence without making the project unnecessarily complex.

The project should prioritize testing of:

* Business-critical functionality
* Security-sensitive functionality
* Data validation
* Payment flows
* Inventory logic
* Customer journeys

We should avoid writing tests only to increase code coverage numbers.

---

# 2. Testing Layers

The application will use the following testing layers:

```text
Static Checks
    ↓
Unit Tests
    ↓
Integration Tests
    ↓
End-to-End Tests
    ↓
Manual Browser Testing
```

Each layer has a specific purpose.

---

# 3. Static Checks

Every feature should pass:

```text
TypeScript
ESLint
Production Build
```

Recommended commands:

```bash
npm run lint
npm run typecheck
npm run build
```

If a command is not available in the project yet, it should be added before it becomes part of the required CI checks.

---

# 4. Unit Testing

Unit tests should be used for isolated business logic and utility functions.

Examples:

```text
Price calculation
Discount calculation
Stock validation
Cart calculations
Order total calculation
Input transformation
Slug generation
Permission checks
Utility functions
```

Unit tests should not depend on the real production database.

---

# 5. Integration Testing

Integration tests should verify that multiple application layers work together correctly.

Examples:

```text
Server Action
    ↓
Validation
    ↓
Authentication
    ↓
Authorization
    ↓
Service
    ↓
Database
```

Important integration areas include:

* Authentication
* Product creation
* Product updates
* Inventory updates
* Cart operations
* Order creation
* Appointment creation
* Custom order creation
* Blog management

---

# 6. Authentication Testing

Test:

* Registration
* Login
* Logout
* Invalid credentials
* Password reset
* Session handling
* Protected routes
* Expired/invalid session
* Customer access
* Admin access

---

# 7. Authorization Testing

Verify that users cannot access functionality outside their role.

Examples:

```text
Customer → Customer features
Admin → Admin features
Unauthorized user → Access denied
```

Admin operations must always be protected on the server.

Client-side hiding of admin functionality is not considered sufficient authorization.

---

# 8. Product Testing

Test:

* Product creation
* Product editing
* Product deletion/deactivation
* Product visibility
* Product images
* Product variants
* Product pricing
* Product search
* Product filtering
* Product sorting
* New arrival status

---

# 9. Inventory Testing

Inventory is a critical business area because products may be exclusive or limited.

Test:

```text
Stock = 1
Customer purchases 1
        ↓
Stock = 0
        ↓
Product = Sold Out
```

Also test:

```text
Stock = 1
Customer attempts to purchase 2
        ↓
Purchase rejected
```

Concurrent purchase scenarios should be considered to prevent overselling.

---

# 10. Sold-Out Testing

When stock reaches zero:

* Product remains visible
* Sold Out status is displayed
* Add-to-cart action is disabled where appropriate
* Contact option remains available
* Similar-product notification option can be displayed

The application must not automatically promise that the exact product will return.

---

# 11. Cart Testing

Test:

* Add product
* Remove product
* Change quantity
* Empty cart
* Invalid quantity
* Product becoming sold out
* Price changes
* Stock revalidation

The server must not trust cart data supplied by the client.

---

# 12. Checkout Testing

Test:

* Valid checkout
* Missing address
* Invalid address
* Invalid cart
* Out-of-stock product
* Incorrect quantity
* Invalid coupon
* Payment method selection
* COD availability

The server must revalidate important information before creating an order.

---

# 13. Payment Testing

Razorpay payment integration must be tested using the appropriate test environment.

Test:

```text
Successful payment
Failed payment
Cancelled payment
Payment verification failure
Duplicate payment callback
Invalid payment signature
Order creation after verification
```

The application must verify payment on the server.

The application must never rely only on a client-side success response.

---

# 14. Order Testing

Test:

* Order creation
* Order confirmation
* Payment status
* Order status
* Order history
* Order details
* Customer access
* Admin access

Customers must only be able to access their own orders.

---

# 15. Wishlist Testing

Test:

* Add item
* Remove item
* Duplicate add
* Sold-out item
* Login requirement
* Wishlist persistence

A sold-out product may remain in the wishlist.

---

# 16. Appointment Testing

Test:

* Appointment creation
* Required fields
* Invalid date
* Invalid time
* Duplicate/conflicting booking
* Customer appointment history
* Admin appointment management
* Appointment status changes

---

# 17. Custom Order Testing

Test:

* Custom design request
* Required fields
* Reference images
* Customer details
* Measurements
* Request status
* Admin review
* Price discussion
* Payment status
* Order confirmation

The custom order flow may begin with WhatsApp/phone consultation before the formal request is submitted.

---

# 18. Blog Testing

Test:

* Blog creation
* Blog editing
* Publishing
* Draft status
* Slug generation
* Blog listing
* Blog detail
* Invalid slug
* SEO metadata

---

# 19. Form Validation

All important forms should validate input on the server.

Validation should cover:

* Required fields
* String length
* Email format
* Phone format
* Numeric values
* Allowed values
* File restrictions
* Business rules

Zod should be used for application-level schema validation.

---

# 20. Security Testing

Test important security controls:

* Authentication
* Authorization
* Input validation
* Server-side validation
* Protected admin routes
* Protected customer data
* Payment verification
* File upload restrictions
* Sensitive environment variables

Never expose secrets to the browser.

---

# 21. End-to-End Testing

E2E tests should focus on the most important customer journeys.

V1 critical journeys:

### Journey 1 — Browse Product

```text
Home
 ↓
Women / Men
 ↓
Product
 ↓
Product details
```

### Journey 2 — Purchase Product

```text
Login
 ↓
Product
 ↓
Add to Cart
 ↓
Checkout
 ↓
Payment
 ↓
Order Confirmation
```

### Journey 3 — COD

```text
Product
 ↓
Cart
 ↓
Checkout
 ↓
COD
 ↓
Order Confirmation
```

### Journey 4 — Custom Design

```text
Custom Designs
 ↓
View examples
 ↓
Contact / WhatsApp
 ↓
Custom Request
```

### Journey 5 — Appointment

```text
Boutique
 ↓
Book Appointment
 ↓
Submit Form
 ↓
Confirmation
```

### Journey 6 — Customer Account

```text
Login
 ↓
Account
 ↓
Orders / Wishlist / Appointments
```

---

# 22. Browser Testing

Primary browsers:

* Google Chrome
* Microsoft Edge
* Mozilla Firefox

Safari should be considered before production if the application has a significant iPhone/iPad audience.

---

# 23. Responsive Testing

Test at minimum:

```text
Mobile
Tablet
Desktop
Large Desktop
```

Important areas:

* Header
* Navigation
* Product grid
* Product details
* Cart
* Checkout
* Forms
* Admin tables
* Blog
* Images

---

# 24. Accessibility Testing

Check:

* Keyboard navigation
* Focus states
* Form labels
* Button labels
* Image alt text
* Heading hierarchy
* Color contrast
* Screen-reader usability
* Reduced motion

---

# 25. Performance Testing

Important pages:

```text
Homepage
Product listing
Product detail
Blog
Checkout
```

Check:

* Initial page load
* Image optimization
* JavaScript size
* API/database response time
* Core Web Vitals

Avoid unnecessary client-side JavaScript.

---

# 26. SEO Testing

Check:

* Page titles
* Meta descriptions
* Canonical URLs
* Heading structure
* Open Graph metadata
* Sitemap
* Robots configuration
* Product metadata
* Blog metadata
* Image alt text

---

# 27. Error Testing

Test expected failures:

```text
404 page
Database failure
Invalid input
Unauthorized request
Expired session
Payment failure
Network failure
Missing product
Missing blog
```

Errors shown to customers should be friendly and actionable.

Technical details must not be exposed.

---

# 28. Manual Testing

Manual testing should still be performed before major releases.

Checklist:

* Homepage
* Navigation
* Product browsing
* Product detail
* Cart
* Checkout
* Payment
* COD
* Account
* Wishlist
* Appointment
* Custom orders
* Blog
* Admin
* Mobile responsiveness

---

# 29. Test Data

Development and test environments should use non-production data.

Examples:

```text
Test customers
Test products
Test orders
Test appointments
Test blogs
Test payment transactions
```

Never use real customer payment information in development.

---

# 30. Test Environment

Testing should be performed against:

```text
Local Development
        ↓
Preview / Staging
        ↓
Production
```

Production testing should avoid creating unnecessary real orders or payments.

---

# 31. Definition of Done

A feature is considered complete when:

* Requirements are implemented
* TypeScript passes
* ESLint passes
* Relevant tests pass
* Error cases are handled
* Authorization is verified
* Responsive behavior is checked
* Accessibility basics are checked
* SEO requirements are addressed where applicable
* Documentation is updated when necessary

---

# 32. V1 Coverage Philosophy

The project does not require 100% automated test coverage.

Priority should be:

```text
Critical business logic
        ↓
Security
        ↓
Payments
        ↓
Inventory
        ↓
Customer journeys
        ↓
General UI
```

---

# 33. Testing Tools

The exact testing libraries should be selected based on compatibility with the final Next.js version.

The preferred categories are:

```text
Unit Testing
Integration Testing
E2E Testing
Accessibility Testing
```

Do not add testing libraries without a clear purpose.

---

# 34. CI Checks

Before merging a feature branch, the project should eventually run:

```bash
npm run lint
npm run typecheck
npm run test
npm run build
```

E2E tests may run separately depending on CI execution time and environment requirements.

---

# 35. Final Principle

Testing should protect the business.

The highest priority is preventing:

```text
Overselling
Incorrect orders
Incorrect payments
Unauthorized access
Lost customer requests
Broken checkout
```

The goal is reliable software, not a large number of tests.
