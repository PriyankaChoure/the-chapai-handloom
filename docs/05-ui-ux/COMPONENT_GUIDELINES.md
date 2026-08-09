# Component Guidelines

## The Chapai Handloom — Version 1

---

# 1. Component Philosophy

Components should be:

* Simple
* Reusable
* Focused
* Typed
* Accessible
* Easy to understand

Avoid unnecessary abstraction.

---

# 2. Component Categories

Components should generally fall into:

```text
UI Components
Feature Components
Layout Components
Form Components
```

---

# 3. UI Components

Examples:

```text
Button
Input
Select
Modal
Badge
Toast
Card
Dialog
```

These should remain generic.

---

# 4. Feature Components

Examples:

```text
ProductCard
ProductGallery
CartItem
WishlistButton
AppointmentForm
CustomOrderForm
BlogCard
```

Feature components may contain business-specific presentation logic.

---

# 5. Layout Components

Examples:

```text
Header
Footer
Container
Section
MobileNavigation
```

---

# 6. Component Responsibility

A component should primarily handle presentation and user interaction.

Business logic should live in:

```text
Server Actions
Services
Utility functions
```

when appropriate.

---

# 7. Props

Props should be:

* Explicit
* Typed
* Minimal

Avoid passing huge objects when only a few properties are required.

---

# 8. TypeScript

Do not use:

```text
any
```

unless there is a documented reason.

Prefer explicit interfaces or types.

---

# 9. Client Components

Use `"use client"` only when required.

Typical reasons:

* useState
* useEffect
* Browser APIs
* Event handlers requiring client execution
* Interactive UI

Do not mark entire pages as Client Components unnecessarily.

---

# 10. Server Components

Prefer Server Components for:

* Product pages
* Blog pages
* Product lists
* Static content
* SEO-sensitive content

---

# 11. Forms

Forms should use:

```text
Typed form data
+
Zod validation
+
Server Action
```

---

# 12. Product Card

ProductCard should support:

```text
Image
Name
Price
Availability
New Arrival
Wishlist
```

It should not contain database logic.

---

# 13. Product Gallery

ProductGallery should handle:

* Main image
* Thumbnail images
* Image navigation
* Responsive behavior
* Accessible controls

---

# 14. Button

Buttons should support:

```text
default
loading
disabled
success/error where needed
```

Buttons should provide clear action labels.

---

# 15. Forms

Form components should support:

```text
label
input
validation
error
helper text
loading
success
```

---

# 16. Loading

Prefer skeleton components for content-heavy areas.

Examples:

```text
ProductCardSkeleton
ProductPageSkeleton
BlogCardSkeleton
```

---

# 17. Error Boundary

Use appropriate error boundaries for major application areas.

Users should receive a friendly error state.

---

# 18. Accessibility

Every interactive component must support:

* Keyboard interaction
* Focus state
* Screen reader labels where required
* Appropriate semantic elements

Do not use a `<div>` as a button.

---

# 19. Images

Use Next.js image optimization where appropriate.

Images should include meaningful alt text.

Decorative images may use empty alt text.

---

# 20. Reuse Rule

Before creating a new component, check whether an existing component can be reused.

Avoid duplicate implementations.

---

# 21. Abstraction Rule

Do not create generic components like:

```text
UniversalCard
UniversalManager
GenericEntityComponent
```

unless there is a real reusable requirement.

Prefer clear components:

```text
ProductCard
BlogCard
OrderCard
```

---

# 22. Component Naming

Use PascalCase:

```text
ProductCard.tsx
ProductGallery.tsx
Header.tsx
Footer.tsx
```

---

# 23. File Naming

Keep filenames predictable.

Avoid:

```text
ProductCardFinal.tsx
ProductCardNew.tsx
ProductCardV2.tsx
```

---

# 24. Feature Ownership

Feature-specific components should live close to the feature.

Example:

```text
features/
└── products/
    ├── components/
    ├── services/
    ├── schemas/
    └── actions/
```

---

# 25. Final Rule

Components should make the application easier to understand, not more abstract.

When in doubt:

```text
Prefer simple
over clever.
```
