# Application Architecture

## The Chapai Handloom — Version 1

| Field        | Value                        |
| ------------ | ---------------------------- |
| Project      | The Chapai Handloom          |
| Architecture | Modular Next.js Application  |
| Framework    | Next.js + React + TypeScript |
| Database     | MongoDB                      |
| ODM          | Mongoose                     |
| Version      | 1.0                          |
| Status       | Active                       |
| Last Updated | August 2026                  |

---

# 1. Architecture Goal

The application should be:

* Simple
* Maintainable
* Modular
* Secure
* SEO-friendly
* Performant
* Easy to extend

The architecture should avoid unnecessary enterprise-level complexity.

The primary goal is to create a structure that a developer can understand quickly and modify safely.

---

# 2. High-Level Architecture

The application uses a modular Next.js architecture.

```text
Browser
   |
   v
Next.js App Router
   |
   +----------------------+
   |                      |
   v                      v
Server Components     Client Components
   |                      |
   +----------+-----------+
              |
              v
       Feature Modules
              |
              v
       Business Services
              |
      +-------+--------+
      |                |
      v                v
   Mongoose       External Services
      |                |
      v          +-----+-----+---------+
   MongoDB       |           |         |
                 v           v         v
              Razorpay   Cloudinary  WhatsApp
```

---

# 3. Architectural Layers

The application is divided into logical layers.

## Layer 1 — Routing and Pages

Location:

```text
src/app/
```

Responsibilities:

* Route definitions
* Layouts
* Pages
* Loading states
* Error boundaries
* Metadata
* Route handlers

The App Router controls how users navigate through the application.

Business logic should not be placed directly inside page components when it can be kept in a feature/service layer.

---

# 4. Layer 2 — Feature Modules

Location:

```text
src/features/
```

Responsibilities:

* Feature-specific business logic
* Feature-specific components
* Feature services
* Feature validation
* Feature types

Initial feature modules:

```text
products
cart
orders
customers
appointments
custom-orders
blogs
reviews
wishlist
notifications
```

A feature should contain code that belongs specifically to that business capability.

---

# 5. Layer 3 — Shared Components

Location:

```text
src/components/
```

Responsibilities:

* Reusable UI components
* Layout components
* Shared application components
* UI primitives

Suggested structure:

```text
components/
├── ui/
├── layout/
└── shared/
```

---

# 6. Layer 4 — Database Models

Location:

```text
src/models/
```

The project uses centralized Mongoose models.

Example:

```text
src/models/
├── User.ts
├── Product.ts
├── Order.ts
├── Appointment.ts
├── CustomOrder.ts
├── Blog.ts
├── Review.ts
└── ...
```

## Reason

Centralized models are easier to discover and maintain for the current project size.

Feature-specific business logic remains inside `features/`.

---

# 7. Layer 5 — Infrastructure

Location:

```text
src/lib/
```

Responsibilities:

* Database connection
* Authentication
* Payment integrations
* Media integrations
* External services
* Shared server utilities

Suggested structure:

```text
lib/
├── db/
├── auth/
├── payments/
├── cloudinary/
└── whatsapp/
```

Infrastructure code should not contain UI logic.

---

# 8. Layer 6 — Validation

Location:

```text
src/validations/
```

Use Zod for input validation.

Validation schemas may be shared between appropriate client and server boundaries.

However, all security-sensitive validation must occur on the server.

---

# 9. Layer 7 — Types

Location:

```text
src/types/
```

Contains shared TypeScript types that genuinely need to be shared across modules.

Do not put every feature-specific type here.

If a type belongs only to one feature, keep it inside that feature.

---

# 10. Layer 8 — Configuration

Location:

```text
src/config/
```

Contains application configuration that is shared across modules.

Examples:

* Navigation configuration
* Application metadata
* Feature flags
* Static configuration

Secrets must not be stored here.

Secrets belong in environment variables.

---

# 11. Request Flow

A typical read operation should follow:

```text
User
 |
 v
Page / Server Component
 |
 v
Feature Service
 |
 v
Mongoose Model
 |
 v
MongoDB
 |
 v
Feature Service
 |
 v
Page
 |
 v
UI
```

---

# 12. Write Operation Flow

A typical write operation should follow:

```text
User Action
 |
 v
Client Component
 |
 v
Server Action / Route Handler
 |
 v
Input Validation
 |
 v
Authorization
 |
 v
Feature Service
 |
 v
Mongoose Model
 |
 v
MongoDB
 |
 v
Response / Revalidation
 |
 v
UI
```

The exact mechanism may differ depending on the feature.

---

# 13. Server Components

Server Components are the default.

Use them for:

* Product listing
* Product details
* Blog pages
* Public content
* Server-side data fetching
* SEO metadata

Advantages:

* Less client JavaScript
* Better performance
* Better SEO
* Direct server-side data access where appropriate

---

# 14. Client Components

Use Client Components only when necessary.

Appropriate cases include:

* Form interaction
* Browser APIs
* Interactive filters
* Client-side UI state
* Event handlers
* Payment UI
* Interactive components

Do not add `"use client"` to a component simply because it displays dynamic data.

---

# 15. Feature Module Structure

A feature may use the following structure:

```text
features/products/
├── components/
├── services/
├── validations/
├── types.ts
└── constants.ts
```

Not every feature needs every folder.

Only create files that have a real purpose.

---

# 16. Example Product Feature

```text
features/products/
├── components/
│   ├── ProductCard.tsx
│   ├── ProductGrid.tsx
│   └── ProductFilters.tsx
│
├── services/
│   ├── getProducts.ts
│   ├── getProductById.ts
│   └── updateProduct.ts
│
├── validations/
│   └── product.schema.ts
│
├── types.ts
└── constants.ts
```

The actual structure may evolve as implementation progresses.

Do not create empty folders just for the sake of architecture.

---

# 17. Database Access Rules

UI components must not directly create arbitrary MongoDB queries.

Database access should happen through:

```text
Feature Service
      |
      v
Mongoose Model
```

Example:

```text
ProductPage
     |
     v
getProductBySlug()
     |
     v
Product model
     |
     v
MongoDB
```

---

# 18. Business Logic Rules

Business rules should be kept outside presentation components.

Bad:

```text
ProductPage
   └── stock calculation
   └── discount calculation
   └── payment logic
```

Better:

```text
ProductPage
   |
   v
Product Service
   |
   +── inventory logic
   +── pricing logic
   +── validation
```

This makes business rules reusable and testable.

---

# 19. Authentication Boundary

Authentication is responsible for identifying the current user.

Authorization is responsible for determining what that user can do.

They must not be treated as the same concept.

Example:

```text
Authenticated User
        |
        v
Is user authenticated?
        |
        v
Is user authorized for this action?
        |
        v
Perform operation
```

Admin operations must always enforce server-side authorization.

---

# 20. Role-Based Access

Initial administrative roles may include:

```text
SUPER_ADMIN
ADMIN
STAFF
```

The exact permission matrix will be defined before implementing the admin module.

Never rely only on frontend route protection.

---

# 21. API Architecture

The application may use:

* Server Actions
* Route Handlers

depending on the use case.

Use Server Actions when the operation is internal to the application and benefits from server-side action semantics.

Use Route Handlers when:

* An HTTP endpoint is required.
* An external service needs an endpoint.
* Webhooks are required.
* A public/API boundary is needed.

Do not create an API endpoint simply because it is technically possible.

---

# 22. API Response Handling

API responses should follow:

```text
Success
{
  success: true,
  data: ...
}
```

and:

```text
Error
{
  success: false,
  error: {
    code: "...",
    message: "..."
  }
}
```

The complete format is defined in:

```text
docs/04-api/API_RESPONSE_FORMAT.md
```

---

# 23. Error Handling

Expected errors should be handled explicitly.

Examples:

* Product not found
* Product sold out
* Invalid input
* Unauthorized request
* Payment verification failure
* Appointment conflict
* Duplicate request

Users should receive understandable messages.

Technical details should not be exposed unnecessarily.

---

# 24. Validation

Use Zod for structured validation.

Validation should occur at the server boundary.

For example:

```text
Request
 |
 v
Zod validation
 |
 +---- invalid ---> Validation Error
 |
 v
Authorization
 |
 v
Business Logic
```

Client-side validation can improve user experience but cannot replace server validation.

---

# 25. Inventory Architecture

Inventory is important because the business maintains exclusive stock.

The system must prevent overselling.

Inventory should be validated:

1. When displaying availability.
2. When adding to cart where appropriate.
3. Again during checkout/order creation.

The final server-side check is authoritative.

---

# 26. Payment Architecture

Payment flow:

```text
Customer
 |
 v
Checkout
 |
 v
Create payment/order request
 |
 v
Razorpay
 |
 v
Payment completed
 |
 v
Server verification
 |
 v
Order confirmation
```

The application must verify payment server-side.

The client response alone must never determine payment success.

---

# 27. Media Architecture

Images and videos will be stored using Cloudinary.

The application stores references/metadata rather than large media files.

Example:

```text
Product
 |
 +-- image URL
 +-- public ID
 +-- metadata
```

The Git repository must not contain production product images.

---

# 28. WhatsApp Integration

Initial WhatsApp functionality will use direct communication links/messages.

The application should not introduce a complex WhatsApp API integration during V1 unless a concrete requirement emerges.

---

# 29. Internationalization

Version 1 supports:

* English
* Hindi

The implementation should keep user-facing content structured so additional languages can be introduced later.

---

# 30. SEO Architecture

Public pages should use Next.js metadata capabilities.

SEO-sensitive pages include:

* Home
* Product listing
* Product details
* Blogs
* Blog details
* Customized designs
* Boutique pages

SEO metadata should be generated appropriately for dynamic content.

---

# 31. Performance Architecture

Performance principles:

* Prefer Server Components.
* Optimize images.
* Avoid unnecessary client JavaScript.
* Avoid unnecessary global state.
* Use appropriate caching/revalidation.
* Paginate large datasets.
* Avoid unnecessary database queries.

Performance optimization should be based on actual requirements and measurements.

---

# 32. Security Architecture

Security responsibilities include:

* Authentication
* Authorization
* Input validation
* Secure password handling
* Environment secrets
* Payment verification
* File validation
* Access control
* Secure database access

Security must be enforced on the server.

---

# 33. Environment Configuration

Environment-specific configuration must use environment variables.

Examples:

```text
MONGODB_URI
AUTH_SECRET
RAZORPAY_KEY_ID
RAZORPAY_KEY_SECRET
CLOUDINARY_CLOUD_NAME
CLOUDINARY_API_KEY
CLOUDINARY_API_SECRET
```

Actual values must never be committed to Git.

---

# 34. Logging

Application logs should be useful for debugging while avoiding sensitive information.

Never log:

* Passwords
* Authentication tokens
* Payment secrets
* Full sensitive customer information

Production logging strategy can evolve later.

---

# 35. Testing Architecture

Testing should exist at appropriate levels:

```text
Unit Tests
    |
    v
Service / Business Logic Tests
    |
    v
Integration Tests
    |
    v
End-to-End Tests
```

The testing strategy is defined separately in:

```text
docs/07-testing/TESTING_STRATEGY.md
```

---

# 36. Dependency Philosophy

Dependencies should be introduced only when they provide meaningful value.

Before adding a dependency, consider:

* Can the requirement be solved using Next.js/React?
* Does the dependency add significant complexity?
* Is it actively maintained?
* Does it affect application performance?
* Does it create unnecessary vendor lock-in?

---

# 37. Folder Structure

The initial application structure should follow:

```text
src/
├── app/
├── components/
│   ├── ui/
│   ├── layout/
│   └── shared/
├── features/
├── lib/
│   ├── db/
│   ├── auth/
│   ├── payments/
│   ├── cloudinary/
│   └── whatsapp/
├── models/
├── types/
├── validations/
└── config/
```

The exact route structure is documented separately in:

```text
docs/02-architecture/FOLDER_STRUCTURE.md
```

---

# 38. What Does Not Belong in Each Layer

## `app/`

Do not put:

* Database schemas
* Large business logic
* External integration logic

## `components/`

Do not put:

* Database queries
* Payment logic
* Authentication enforcement
* Complex business rules

## `features/`

Do not put:

* Global application configuration
* Generic UI primitives

## `models/`

Do not put:

* UI code
* Page logic
* Payment integration

## `lib/`

Do not put:

* Feature-specific UI

---

# 39. Architecture Evolution

The architecture should evolve based on real requirements.

Do not add:

* Microservices
* Event buses
* Redis
* Message queues
* Complex caching systems
* Multiple backend services

unless a real requirement justifies them.

Version 1 should remain a modular monolithic Next.js application.

---

# 40. Architectural Principle

The application follows:

```text
Modular Monolith
       |
       v
Feature-oriented business logic
       |
       v
Centralized database models
       |
       v
Shared infrastructure
       |
       v
Reusable UI
```

This provides a balance between simplicity and future scalability.
