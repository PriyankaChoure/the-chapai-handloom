# Project Architecture Decision Records

## The Chapai Handloom — Version 1

| Field        | Value               |
| ------------ | ------------------- |
| Project      | The Chapai Handloom |
| Document     | Project Decisions   |
| Version      | 1.0                 |
| Status       | Active              |
| Last Updated | August 2026         |

---

# 1. Purpose

This document records important product and technical decisions made during development.

The purpose is to:

* Prevent repeated discussions.
* Prevent accidental architectural changes.
* Keep Codex and developers aligned.
* Explain why important decisions were made.
* Provide a historical record for future versions.

A decision recorded here should not be changed casually.

If a decision needs to change, update this document with:

* Previous decision
* New decision
* Reason for change
* Impact

---

# 2. Decision Summary

| ID      | Decision                                                         | Status   |
| ------- | ---------------------------------------------------------------- | -------- |
| ADR-001 | Use Next.js instead of separate React + Express frontend/backend | Accepted |
| ADR-002 | Use TypeScript                                                   | Accepted |
| ADR-003 | Use Next.js App Router                                           | Accepted |
| ADR-004 | Use MongoDB as primary database                                  | Accepted |
| ADR-005 | Use Mongoose as MongoDB ODM                                      | Accepted |
| ADR-006 | Use Server Components by default                                 | Accepted |
| ADR-007 | Avoid global state library initially                             | Accepted |
| ADR-008 | Use Tailwind CSS                                                 | Accepted |
| ADR-009 | Use shadcn/ui for reusable UI primitives                         | Accepted |
| ADR-010 | Support English and Hindi in V1                                  | Accepted |
| ADR-011 | India-only market in V1                                          | Accepted |
| ADR-012 | Keep product categories intentionally simple                     | Accepted |
| ADR-013 | Registered account required for checkout                         | Accepted |
| ADR-014 | Support limited/exclusive inventory                              | Accepted |
| ADR-015 | Display Sold Out with contact option                             | Accepted |
| ADR-016 | Use WhatsApp for initial custom-order communication              | Accepted |
| ADR-017 | Use Razorpay for online payments                                 | Accepted |
| ADR-018 | Support COD where applicable                                     | Accepted |
| ADR-019 | Courier provider remains open for V1                             | Accepted |
| ADR-020 | Use Cloudinary for product/media storage                         | Accepted |
| ADR-021 | Use Codex as the primary coding agent                            | Accepted |
| ADR-022 | Develop the application in controlled phases                     | Accepted |
| ADR-023 | Prefer simple and maintainable architecture                      | Accepted |
| ADR-024 | Keep AI features outside V1                                      | Accepted |

---

# 3. ADR-001 — Next.js Application Architecture

## Decision

Use Next.js as the primary application framework instead of maintaining a separate React frontend and Express backend.

## Reason

The application requires:

* SEO
* Server-side rendering
* Server Components
* Server-side data access
* API endpoints
* Authentication
* E-commerce functionality

Next.js provides these capabilities in one application.

## Consequences

Positive:

* One codebase
* Simpler deployment
* Better SEO capabilities
* Less duplicated configuration
* Easier maintenance

Negative:

* Developers must understand both client and server execution in Next.js.
* Clear architectural boundaries are required.

---

# 4. ADR-002 — TypeScript

## Decision

Use TypeScript throughout the application.

## Reason

The application contains:

* Products
* Orders
* Customers
* Payments
* Appointments
* Custom orders

Strong typing reduces errors and improves maintainability.

## Consequence

Avoid `any` unless there is a documented technical reason.

---

# 5. ADR-003 — Next.js App Router

## Decision

Use the Next.js App Router.

## Reason

The App Router provides:

* Server Components
* Nested layouts
* Loading states
* Error boundaries
* Server-side capabilities
* Modern Next.js architecture

---

# 6. ADR-004 — MongoDB

## Decision

Use MongoDB as the primary database.

## Reason

The business has flexible product information and custom-order requirements.

MongoDB provides flexibility for:

* Product attributes
* Custom order details
* Blog content
* Customer data
* Future feature expansion

---

# 7. ADR-005 — Mongoose

## Decision

Use Mongoose for MongoDB data modeling.

## Reason

Mongoose provides:

* Schema definitions
* Validation
* Relationships/reference support
* Middleware
* Consistent database models

---

# 8. ADR-006 — Server Components by Default

## Decision

Use Server Components by default.

Client Components should only be introduced when required for:

* Browser APIs
* User interaction
* Client-side state
* Event handlers
* Interactive UI

## Reason

This reduces unnecessary client-side JavaScript and supports better performance.

---

# 9. ADR-007 — No Global State Library Initially

## Decision

Do not introduce Redux, Zustand, or another global state library initially.

Use:

* React state for local UI state
* URL/search parameters for filters
* Server-side data fetching for server data
* Appropriate server/session mechanisms for persistent state

## Reason

The project should remain simple.

A global state library should only be introduced when a concrete requirement justifies it.

## Future

Zustand may be considered if client-side cart, wishlist, or other cross-page interactive state becomes sufficiently complex.

---

# 10. ADR-008 — Tailwind CSS

## Decision

Use Tailwind CSS for styling.

## Reason

Tailwind provides:

* Consistent utility-based styling
* Responsive design
* Easy component styling
* Small and maintainable styling footprint

Do not introduce another CSS framework.

---

# 11. ADR-009 — shadcn/ui

## Decision

Use shadcn/ui for reusable UI primitives where appropriate.

## Reason

The project needs reusable components while maintaining control over the actual component code.

shadcn/ui provides accessible primitives that can be customized for the handloom visual identity.

Do not use shadcn/ui for every visual element automatically.

---

# 12. ADR-010 — Languages

## Decision

Version 1 supports:

* English
* Hindi

## Reason

The target market is India and bilingual content improves accessibility.

Additional languages are future scope.

---

# 13. ADR-011 — Geographic Scope

## Decision

Version 1 targets customers in India.

## Reason

The business initially operates in the Indian market.

International shipping and international payment support are future scope.

---

# 14. ADR-012 — Simple Product Categories

## Decision

Initial product categories are intentionally simple:

```text
Women
  └── New Arrivals

Men
  └── New Arrivals
```

## Reason

The business has a relatively small and exclusive inventory.

Over-categorization would make the shopping experience unnecessarily complicated.

Additional categories can be introduced later.

---

# 15. ADR-013 — Customer Account Required for Checkout

## Decision

Customers must create an account before placing an online order.

## Reason

The business wants to build a long-term customer relationship and provide:

* Order history
* Notifications
* Wishlist
* Customer profile
* Personalized communication

---

# 16. ADR-014 — Exclusive Inventory

## Decision

The system must support limited and exclusive inventory.

## Reason

The business does not maintain large quantities of every product.

Some products may have only one available piece.

The inventory model must therefore support:

* Quantity > 1
* Quantity = 1
* Quantity = 0

---

# 17. ADR-015 — Sold-Out Product Behavior

## Decision

Sold-out products remain visible.

They display:

**Sold Out**

Customers can still:

* View product details
* Contact the business
* Request notification for similar products

## Reason

Exclusive products are part of the brand story and should remain visible even after selling out.

---

# 18. ADR-016 — WhatsApp Custom Order Communication

## Decision

WhatsApp is the initial communication channel for custom-order discussions.

## Reason

Custom clothing often requires human consultation before pricing and order confirmation.

The initial flow is:

```text
Customer
   |
   v
Customization enquiry
   |
   v
WhatsApp / Phone discussion
   |
   v
Requirements finalized
   |
   v
Custom order form
   |
   v
Order processing
```

---

# 19. ADR-017 — Razorpay

## Decision

Use Razorpay for online payments.

## Reason

Razorpay supports commonly used Indian payment methods and is suitable for the initial Indian market.

Payment verification must occur on the server.

---

# 20. ADR-018 — Cash on Delivery

## Decision

Support Cash on Delivery where applicable.

## Reason

COD may be useful for customers who prefer not to pay online.

The business should be able to control whether COD is available.

---

# 21. ADR-019 — Courier Provider

## Decision

Do not lock the application to a courier provider during the initial architecture phase.

## Reason

The business has not finalized its courier/shipping partner.

The shipping layer should therefore remain replaceable.

---

# 22. ADR-020 — Cloudinary

## Decision

Use Cloudinary for product and media storage.

## Reason

The application will contain:

* Product images
* Product videos
* Blog images
* Custom design images

Large media files should not be stored directly in the Git repository or application server.

---

# 23. ADR-021 — Codex

## Decision

Use Codex as the primary AI coding agent.

## Reason

Codex will assist with:

* Code generation
* Refactoring
* Testing
* Documentation
* Debugging
* Code review support

Codex must follow `AGENTS.md` and project documentation.

AI-generated changes must still be reviewed and verified.

---

# 24. ADR-022 — Phase-Based Development

## Decision

Develop the application in controlled phases.

## Reason

The project contains multiple business domains:

* Products
* Customers
* Orders
* Payments
* Customization
* Appointments
* Blogs
* Admin
* Notifications

Building everything simultaneously increases risk.

Each phase should have:

* Defined scope
* Acceptance criteria
* Testing
* Documentation updates
* Git commit

---

# 25. ADR-023 — Simplicity First

## Decision

Prefer the simplest solution that satisfies the requirement.

## Rules

Avoid:

* Premature abstractions
* Unnecessary dependencies
* Over-engineering
* Complex design patterns without need
* Duplicated business logic

The architecture must remain easy for another developer to understand.

---

# 26. ADR-024 — AI Features Outside V1

## Decision

AI-powered features are not part of Version 1 implementation.

Potential future features include:

* AI stylist
* AI product recommendations
* Virtual try-on
* AI-assisted customization

## Reason

Version 1 should establish the core business platform first.

AI can be introduced after reliable product, customer, order and boutique workflows are established.

---

# 27. Decision Change Process

A major architectural decision should not be changed silently.

When changing a decision:

1. Identify the existing decision.
2. Explain why it no longer works.
3. Define the proposed replacement.
4. Explain migration impact.
5. Update affected documentation.
6. Record the change here.
7. Obtain approval before implementation.

---

# 28. Current Architecture Principle

The current architecture should follow:

```text
Simple
  |
  v
Maintainable
  |
  v
Modular
  |
  v
Scalable
```

Do not optimize for theoretical future requirements at the expense of current simplicity.
