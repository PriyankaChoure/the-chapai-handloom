# Project Folder Structure

## The Chapai Handloom — Version 1

| Field        | Value               |
| ------------ | ------------------- |
| Project      | The Chapai Handloom |
| Framework    | Next.js             |
| Architecture | Modular Monolith    |
| Language     | TypeScript          |
| Version      | 1.0                 |
| Status       | Active              |
| Last Updated | August 2026         |

---

# 1. Root Structure

The project uses the following high-level structure:

```text
the-chapai-handloom/
│
├── docs/
│
├── public/
│
├── src/
│
├── .env.local
├── .env.example
├── .gitignore
├── AGENTS.md
├── CLAUDE.md
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── package-lock.json
├── README.md
└── tsconfig.json
```

---

# 2. Documentation

All project documentation is maintained under:

```text
docs/
```

Structure:

```text
docs/
│
├── 00-project-overview/
│
├── 01-srs/
│
├── 02-architecture/
│
├── 03-database/
│
├── 04-api/
│
├── 05-ui-ux/
│
├── 06-prompts/
│
├── 07-testing/
│
└── 08-deployment/
```

Documentation is considered part of the project source of truth.

---

# 3. Source Structure

The main application source code lives under:

```text
src/
```

Initial structure:

```text
src/
│
├── app/
├── components/
├── features/
├── lib/
├── models/
├── types/
├── validations/
└── config/
```

---

# 4. `src/app`

This is the Next.js App Router directory.

Responsibilities:

* Routes
* Pages
* Layouts
* Route handlers
* Loading states
* Error states
* Metadata
* Not-found pages

Example:

```text
src/app/
│
├── layout.tsx
├── page.tsx
│
├── (storefront)/
├── (auth)/
├── account/
├── admin/
└── api/
```

The exact route structure may evolve as features are implemented.

---

# 5. Route Groups

Next.js route groups may be used when pages need logical organization without affecting the URL.

Example:

```text
src/app/
├── (storefront)/
├── (auth)/
└── admin/
```

A route group such as:

```text
(storefront)
```

does not appear in the browser URL.

---

# 6. Storefront Routes

The public customer-facing application will use a storefront route group.

Example:

```text
src/app/(storefront)/
│
├── page.tsx
├── products/
├── men/
├── women/
├── custom-design/
├── boutique/
├── blogs/
└── contact/
```

The exact routes should be finalized before implementing each feature.

---

# 7. Authentication Routes

Authentication-related pages belong under:

```text
src/app/(auth)/
```

Possible routes:

```text
login/
register/
forgot-password/
reset-password/
```

Authentication implementation details are defined separately.

---

# 8. Account Routes

Customer-specific pages belong under:

```text
src/app/account/
```

Possible structure:

```text
account/
├── page.tsx
├── profile/
├── orders/
├── wishlist/
├── addresses/
├── appointments/
└── custom-orders/
```

Customers should only be able to access their own account data.

---

# 9. Admin Routes

Administrative functionality belongs under:

```text
src/app/admin/
```

Possible structure:

```text
admin/
├── page.tsx
├── products/
├── orders/
├── customers/
├── appointments/
├── custom-orders/
├── blogs/
├── reviews/
├── coupons/
├── banners/
└── settings/
```

Admin authorization must be enforced server-side.

---

# 10. API Routes

API endpoints belong under:

```text
src/app/api/
```

Example:

```text
src/app/api/
├── auth/
├── payments/
├── webhooks/
└── ...
```

API routes should only be created when a real HTTP endpoint is required.

Do not create API routes for every internal operation.

---

# 11. Components

Shared UI components live under:

```text
src/components/
```

Structure:

```text
components/
│
├── ui/
├── layout/
└── shared/
```

---

# 12. UI Components

Location:

```text
src/components/ui/
```

Contains reusable low-level UI components.

Examples:

```text
Button
Input
Dialog
Modal
Select
Card
Badge
Tabs
```

These components should remain generic.

Business-specific logic should not be placed here.

---

# 13. Layout Components

Location:

```text
src/components/layout/
```

Examples:

```text
Header
Footer
Navigation
MobileNavigation
PageContainer
```

These components provide application-wide layout.

---

# 14. Shared Components

Location:

```text
src/components/shared/
```

Contains reusable components that are not low-level UI primitives but are shared across multiple features.

Examples:

```text
LoadingState
ErrorState
EmptyState
ProductImage
PriceDisplay
WhatsAppButton
Pagination
```

---

# 15. Feature Modules

Business functionality belongs under:

```text
src/features/
```

Initial modules:

```text
features/
│
├── products/
├── cart/
├── orders/
├── customers/
├── appointments/
├── custom-orders/
├── blogs/
├── reviews/
├── wishlist/
└── notifications/
```

A feature should contain functionality belonging to that business domain.

---

# 16. Feature Internal Structure

A feature may use:

```text
feature/
├── components/
├── services/
├── validations/
├── types.ts
└── constants.ts
```

Not every feature requires every folder.

Only create what is needed.

---

# 17. Products Feature

Example:

```text
features/products/
│
├── components/
│   ├── ProductCard.tsx
│   ├── ProductGrid.tsx
│   ├── ProductFilters.tsx
│   └── ProductGallery.tsx
│
├── services/
│   ├── getProducts.ts
│   ├── getProductBySlug.ts
│   └── updateProduct.ts
│
├── validations/
│   └── product.schema.ts
│
├── types.ts
└── constants.ts
```

---

# 18. Orders Feature

Example:

```text
features/orders/
│
├── components/
├── services/
│   ├── createOrder.ts
│   ├── getOrder.ts
│   └── getCustomerOrders.ts
│
├── validations/
├── types.ts
└── constants.ts
```

Order creation must always perform server-side validation and inventory verification.

---

# 19. Custom Orders Feature

Example:

```text
features/custom-orders/
│
├── components/
├── services/
├── validations/
├── types.ts
└── constants.ts
```

Custom-order functionality should remain separate from normal product ordering.

---

# 20. Appointments Feature

Example:

```text
features/appointments/
│
├── components/
├── services/
├── validations/
├── types.ts
└── constants.ts
```

---

# 21. Blog Feature

Example:

```text
features/blogs/
│
├── components/
├── services/
├── validations/
├── types.ts
└── constants.ts
```

---

# 22. Database Models

Mongoose models are centralized under:

```text
src/models/
```

Example:

```text
models/
├── User.ts
├── Product.ts
├── Order.ts
├── Appointment.ts
├── CustomOrder.ts
├── Blog.ts
├── Review.ts
├── Wishlist.ts
└── ...
```

Feature code should access models through appropriate service functions.

---

# 23. Database Infrastructure

Database connection utilities belong under:

```text
src/lib/db/
```

Example:

```text
lib/db/
└── connect.ts
```

Database connection management should be centralized.

---

# 24. Authentication Infrastructure

Authentication-related infrastructure belongs under:

```text
src/lib/auth/
```

Examples:

```text
auth configuration
session utilities
permission helpers
authorization helpers
```

The exact authentication library will be finalized before implementation.

---

# 25. Payment Infrastructure

Payment integration belongs under:

```text
src/lib/payments/
```

Example:

```text
lib/payments/
└── razorpay.ts
```

Payment logic must remain server-side.

---

# 26. Cloudinary Infrastructure

Cloudinary integration belongs under:

```text
src/lib/cloudinary/
```

Responsibilities may include:

* Upload configuration
* Delete media
* Generate upload parameters
* Media helpers

Secrets must remain in environment variables.

---

# 27. WhatsApp Infrastructure

WhatsApp-related utilities belong under:

```text
src/lib/whatsapp/
```

V1 should remain simple and should not introduce unnecessary API infrastructure.

---

# 28. Types

Shared types belong under:

```text
src/types/
```

Only genuinely shared types should be placed here.

Feature-specific types should remain inside the relevant feature.

Example:

```text
types/
├── api.ts
├── common.ts
└── auth.ts
```

---

# 29. Validations

Shared validation infrastructure belongs under:

```text
src/validations/
```

However, feature-specific schemas should preferably live within the feature.

Example:

```text
features/products/validations/product.schema.ts
```

rather than putting every validation schema into a global folder.

---

# 30. Configuration

Application configuration belongs under:

```text
src/config/
```

Examples:

```text
config/
├── site.ts
├── navigation.ts
└── constants.ts
```

Do not store secrets in these files.

---

# 31. Public Assets

Static assets belong under:

```text
public/
```

Examples:

```text
public/
├── favicon.ico
├── fonts/
└── static/
```

Production product images should not be stored here if Cloudinary is being used.

---

# 32. Environment Files

Local environment variables belong in:

```text
.env.local
```

Example template:

```text
.env.example
```

`.env.local` must never be committed.

`.env.example` may contain variable names but must not contain real secrets.

---

# 33. Import Rules

Prefer the configured TypeScript path alias where available.

Example:

```text
@/features/products
@/components/ui
@/lib/db
@/models/Product
```

Avoid excessive relative paths such as:

```text
../../../../components
```

---

# 34. Dependency Direction

The preferred dependency direction is:

```text
app
 |
 v
features
 |
 v
lib / models
```

Shared components should remain independent of business-specific services.

Avoid circular dependencies.

---

# 35. Component Dependency Rules

Generic UI components must not import:

```text
models
database utilities
payment utilities
feature services
```

For example:

```text
components/ui/Button.tsx
```

should remain independent.

---

# 36. Feature Dependency Rules

Features may use:

* Shared components
* Shared utilities
* Database models through services
* Infrastructure integrations where required

A feature should avoid tightly coupling itself to unrelated features.

For example:

```text
products
```

should not directly depend on:

```text
appointments
```

without a clear business requirement.

---

# 37. Naming Conventions

Use:

```text
PascalCase
```

for React component files:

```text
ProductCard.tsx
ProductGallery.tsx
```

Use:

```text
camelCase
```

for utility/service files:

```text
getProducts.ts
createOrder.ts
formatPrice.ts
```

Use descriptive names.

Avoid:

```text
helper.ts
utils.ts
common.ts
misc.ts
```

unless the file genuinely represents a shared utility category.

---

# 38. Avoid Premature Files

Do not create files such as:

```text
useProduct.ts
ProductRepository.ts
ProductController.ts
ProductFactory.ts
ProductManager.ts
```

unless there is a real requirement for them.

The project should grow organically.

---

# 39. Avoid Empty Folders

Do not create the entire future architecture as empty folders.

Create directories when their first real file is required.

This keeps the repository clean.

---

# 40. Documentation Relationship

The folder structure must remain consistent with:

```text
docs/02-architecture/ARCHITECTURE.md
docs/02-architecture/PROJECT_DECISIONS.md
docs/03-database/DATABASE_DESIGN.md
docs/04-api/API_GUIDELINES.md
```

When a structural change affects these documents, update the documentation.

---

# 41. Codex Rule

Codex must not create new top-level architectural folders without checking:

```text
AGENTS.md
```

and the architecture documentation.

If a new architectural pattern is required, it should be discussed and documented before introducing it.

---

# 42. Final V1 Structure

The expected mature V1 structure is approximately:

```text
the-chapai-handloom/
│
├── docs/
│
├── public/
│
├── src/
│   │
│   ├── app/
│   │   ├── (storefront)/
│   │   ├── (auth)/
│   │   ├── account/
│   │   ├── admin/
│   │   └── api/
│   │
│   ├── components/
│   │   ├── ui/
│   │   ├── layout/
│   │   └── shared/
│   │
│   ├── features/
│   │   ├── products/
│   │   ├── cart/
│   │   ├── orders/
│   │   ├── customers/
│   │   ├── appointments/
│   │   ├── custom-orders/
│   │   ├── blogs/
│   │   ├── reviews/
│   │   ├── wishlist/
│   │   └── notifications/
│   │
│   ├── lib/
│   │   ├── db/
│   │   ├── auth/
│   │   ├── payments/
│   │   ├── cloudinary/
│   │   └── whatsapp/
│   │
│   ├── models/
│   ├── types/
│   ├── validations/
│   └── config/
│
├── .env.example
├── .env.local
├── AGENTS.md
├── CLAUDE.md
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── package-lock.json
├── README.md
└── tsconfig.json
```

This represents the **target V1 architecture**, not necessarily the exact structure on day one.
