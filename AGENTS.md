# The Chapai Handloom — AI Coding Instructions

## 1. Project Identity

The Chapai Handloom is a boutique and handloom clothing web application for men and women.

The business focuses on:

* Exclusive handloom clothing
* Limited inventory
* Boutique services
* Custom dress design
* Personalized customer consultation
* New arrivals
* Handloom storytelling
* Fashion and boutique content

The application is not intended to behave like a large marketplace.

The product experience should emphasize:

* Quality
* Exclusivity
* Craftsmanship
* Visual presentation
* Boutique experience
* Personal service

---

# 2. Current Development Phase

The project is currently in:

**Phase 1 — Project Setup**

Only implement the requirements explicitly assigned to the current phase.

Do not implement future business features unless explicitly instructed.

Future features include:

* Authentication
* Products
* Cart
* Wishlist
* Orders
* Payments
* Custom orders
* Appointments
* Blogs
* Reviews
* Notifications
* AI features

If a future feature appears necessary for the current task, stop and explain why before implementing it.

---

# 3. Mandatory Documentation

The `docs/` directory is the source of truth for project requirements and architectural decisions.

Before implementing a significant feature:

1. Identify the relevant documentation.
2. Read it.
3. Understand the existing architecture.
4. Implement only what is required.
5. Update documentation only when the actual project decision changes.

Important documents:

```text
docs/00-project-overview/PROJECT_OVERVIEW.md

docs/01-srs/SRS.MD
docs/01-srs/FUNCTIONAL_REQUIREMENTS.md
docs/01-srs/NON_FUNCTIONAL_REQUIREMENTS.md

docs/02-architecture/ARCHITECTURE.md
docs/02-architecture/FOLDER_STRUCTURE.md
docs/02-architecture/CODING_STANDARDS.md
docs/02-architecture/PROJECT_DECISIONS.md

docs/03-database/DATABASE_DESIGN.md
docs/03-database/COLLECTIONS.md
docs/03-database/INDEXES.md

docs/04-api/API_GUIDELINES.md
docs/04-api/API_RESPONSE_FORMAT.md

docs/05-ui-ux/DESIGN_SYSTEM.md
docs/05-ui-ux/COMPONENT_GUIDELINES.md
docs/05-ui-ux/PAGE_STRUCTURE.md

docs/07-testing/TESTING_STRATEGY.md
docs/08-deployment/DEPLOYMENT.md
```

Also review:

```text
AGENTS.md
```

when working on project-level changes.

---

# 4. Documentation Conflict Rule

Documentation must not be silently ignored.

If two project documents conflict:

1. Identify the conflict.
2. Determine whether one document is clearly newer or more authoritative.
3. If the conflict cannot be resolved confidently, stop and ask for clarification.

Never invent a business rule to resolve an ambiguity.

Never modify documentation merely to justify an implementation that was not previously approved.

---

# 5. Technology Stack

The V1 application uses:

* Next.js
* React
* TypeScript
* App Router
* Tailwind CSS
* shadcn/ui
* MongoDB
* Mongoose
* Auth.js / the project's selected authentication implementation
* Cloudinary
* Razorpay

The application is a full-stack Next.js application.

## Important

Do **not** create a separate Express.js backend unless the project architecture is explicitly changed and documented.

Do not introduce another frontend framework.

Do not introduce another backend framework.

Do not replace MongoDB or Mongoose without explicit approval.

---

# 6. Next.js Version Rule

The installed Next.js version is the source of truth.

This project may use a newer Next.js version whose APIs and conventions differ from older training data.

Before using an unfamiliar Next.js API:

1. Inspect `package.json`.
2. Inspect the installed Next.js package.
3. Read relevant documentation under:

```text
node_modules/next/dist/docs/
```

4. Follow the installed version's conventions.

Do not rely on outdated Next.js examples when local documentation provides newer guidance.

---

# 7. Next.js Architecture

Use the App Router.

Prefer Server Components by default.

Use Client Components only when required for:

* Browser APIs
* Client-side interaction
* Local interactive state
* Event handlers
* Client-only libraries

Do not add:

```text
"use client"
```

unless there is a clear reason.

Avoid turning large parts of the application into Client Components unnecessarily.

---

# 8. Server-Side Logic

Keep business logic on the server whenever possible.

Use the project's documented approach for:

* Server Actions
* Route Handlers
* Database access
* Authentication
* Authorization
* Validation

Do not arbitrarily mix architectural patterns.

Before introducing a new server-side pattern, inspect:

```text
docs/02-architecture/ARCHITECTURE.md
docs/04-api/API_GUIDELINES.md
```

---

# 9. Simplicity First

The project is intentionally designed to be simple and maintainable.

Prefer:

* Straightforward code
* Small functions
* Clear naming
* Explicit logic
* Minimal abstractions
* Reusable components where genuinely useful

Avoid:

* Over-engineering
* Premature abstractions
* Unnecessary design patterns
* Unnecessary services
* Unnecessary libraries
* Complex state management without a real need
* Microservices
* Unnecessary API layers

The simplest solution that satisfies the requirement is normally preferred.

---

# 10. Maintainability

Code should be understandable by another developer without requiring knowledge of hidden conventions.

Prefer:

```text
clear code
>
clever code
```

Keep functions and components focused.

Avoid extremely large files.

Avoid deeply nested logic when it can be simplified.

---

# 11. TypeScript

Use TypeScript throughout the application.

Avoid `any`.

Prefer explicit types.

Do not suppress TypeScript errors without a valid documented reason.

Do not use:

```text
@ts-ignore
@ts-nocheck
```

as a shortcut for fixing type problems.

---

# 12. React Rules

Use functional components.

Follow React hook rules.

Avoid unnecessary state.

Prefer derived values instead of duplicated state.

Keep components focused.

Create custom hooks only when they improve reuse or readability.

---

# 13. Styling

Use:

* Tailwind CSS
* shadcn/ui where appropriate

Do not introduce another CSS framework.

Avoid unnecessary inline styles.

Follow the project's documented design system.

The visual language should communicate:

* Earthy
* Handcrafted
* Premium
* Warm
* Elegant
* Minimal

---

# 14. Forms and Validation

Use Zod for schema validation.

Use React Hook Form when form complexity justifies it.

Validation must happen on the server for security-sensitive operations.

Client-side validation improves UX but is never a security boundary.

Never trust:

* Client-submitted prices
* Client-submitted stock
* Client-submitted permissions
* Client-submitted order totals
* Client-submitted payment status

---

# 15. Database

MongoDB is the primary database.

Mongoose is the modeling/data-access layer.

Database access must remain on the server.

Do not access MongoDB directly from Client Components.

Do not expose database credentials to the browser.

Follow:

```text
docs/03-database/DATABASE_DESIGN.md
docs/03-database/COLLECTIONS.md
docs/03-database/INDEXES.md
```

before creating or modifying database models.

---

# 16. Exclusive Inventory Rule

The Chapai Handloom has limited and exclusive inventory.

Inventory correctness is business-critical.

The application must prevent overselling.

Never assume that a product with:

```text
stock > 0
```

will still be available when the order is created.

Stock must be revalidated on the server.

When stock reaches zero:

```text
Product remains visible
        ↓
Display "Sold Out"
        ↓
Prevent normal purchase
        ↓
Allow contact / similar-product interest
```

Do not automatically promise that an exact sold-out product will be restocked.

---

# 17. Product Pricing Rule

Prices used for orders must be determined and validated on the server.

Never trust a price sent by the browser.

The server should retrieve the current product information before creating an order.

---

# 18. Payment Security

Razorpay is the payment provider for V1.

Payment verification must happen on the server.

Never treat a client-side payment success message as proof of payment.

Verify the appropriate Razorpay signature/status before confirming payment.

Payment secrets must never be exposed to the browser.

Use test credentials outside production.

---

# 19. Authentication and Authorization

Authentication and authorization are different concerns.

Authentication determines:

```text
Who is the user?
```

Authorization determines:

```text
What is the user allowed to do?
```

Authorization must be enforced on the server.

Hiding a button in the UI is not authorization.

Customers must only be able to access their own protected data.

Administrative operations must require appropriate permissions.

---

# 20. Security

Never commit:

* API keys
* Passwords
* Tokens
* Database credentials
* Private keys
* Payment secrets
* Cloudinary secrets
* Authentication secrets

Use environment variables.

Never expose server-only secrets through public environment variables.

Validate all untrusted input.

Treat uploaded files as untrusted input.

---

# 21. Images and Media

Cloudinary is the planned media storage service.

Do not store production product images directly in Git.

Do not store large uploaded files directly in MongoDB.

Validate uploads for:

* File type
* File size
* Allowed formats

Use appropriate image optimization.

Provide meaningful alt text.

---

# 22. Internationalization

The application supports:

* English
* Hindi

Do not structure user-facing text in a way that makes future translation unnecessarily difficult.

Avoid scattering important UI copy across business logic when a translation-friendly structure is more appropriate.

---

# 23. Accessibility

Use semantic HTML.

Provide:

* Accessible labels
* Keyboard navigation
* Visible focus states
* Meaningful alt text
* Proper heading hierarchy

Do not communicate important information using color alone.

---

# 24. API and Server Responses

Follow:

```text
docs/04-api/API_GUIDELINES.md
docs/04-api/API_RESPONSE_FORMAT.md
```

Use consistent response structures where APIs/Route Handlers are required.

Do not expose:

* Internal errors
* Database details
* Secrets
* Stack traces
* Sensitive customer information

---

# 25. Error Handling

Handle expected errors explicitly.

Customer-facing errors should be:

* Clear
* Friendly
* Actionable

Do not expose technical implementation details to customers.

Unexpected errors should be logged appropriately without exposing sensitive information.

---

# 26. Testing

Testing is part of implementation, not an optional final step.

After making changes:

1. Run lint.
2. Run TypeScript checks where available.
3. Run relevant tests.
4. Manually verify affected functionality where appropriate.
5. Check for regressions.

Follow:

```text
docs/07-testing/TESTING_STRATEGY.md
```

Do not claim that a feature works without verification.

---

# 27. Build Verification

Before considering a significant implementation complete, verify:

```bash
npm run lint
npm run typecheck
npm run build
```

If a script does not yet exist, do not invent a result.

Instead:

1. Inspect `package.json`.
2. Determine the appropriate check.
3. Report what was actually executed.

---

# 28. Git Rules

Do not develop directly on `main`.

Use feature branches.

Example:

```text
feature/phase-01-project-setup
```

Keep commits focused.

Use meaningful commit messages.

Do not commit:

```text
.env
.env.local
node_modules/
.next/
```

unless explicitly required by project configuration.

---

# 29. Change Management

Before modifying existing code:

1. Inspect the relevant files.
2. Read the applicable documentation.
3. Understand the current implementation.
4. Make the smallest appropriate change.
5. Preserve working behavior.
6. Run relevant checks.

Do not rewrite unrelated files.

Do not perform large refactors while implementing a small feature unless explicitly requested.

---

# 30. Dependency Rules

Do not install a dependency merely because it is convenient.

Before adding a package:

1. Check whether the existing stack already provides the capability.
2. Check whether a simple implementation is sufficient.
3. Consider bundle size.
4. Consider security.
5. Consider maintenance.
6. Consider compatibility with the installed Next.js version.

For significant dependencies, explain why they are necessary.

---

# 31. Scope Control

Implement only the requested task.

Do not silently implement future functionality.

Do not "improve" unrelated areas during a feature task.

If implementation reveals a requirement that belongs to another phase:

* Do not implement it automatically.
* Document the dependency if necessary.
* Tell the user.

---

# 32. Phase Boundary

The project is being developed in clearly defined phases.

A phase should be completed and verified before moving to the next phase.

Do not combine multiple phases into one large implementation.

This allows:

* Easier review
* Easier debugging
* Smaller commits
* Safer AI-assisted development
* Easier rollback
* Better learning

---

# 33. Documentation Synchronization

Documentation describes the intended system.

Implementation describes the actual system.

They must remain consistent.

If an implementation changes an approved architectural decision:

1. Stop.
2. Explain the change.
3. Update `PROJECT_DECISIONS.md` if approved.
4. Update affected architecture documents.
5. Then implement the change.

Do not silently change architecture.

---

# 34. Codex Working Style

When working on a task:

```text
Understand
    ↓
Inspect
    ↓
Plan
    ↓
Implement
    ↓
Verify
    ↓
Report
```

Before coding, identify:

* What files are relevant?
* What documentation applies?
* What existing code can be reused?
* What could be affected?

Avoid making assumptions when the requirement is ambiguous.

---

# 35. Stop-and-Ask Rule

Stop and ask the user before implementation when:

* Requirements conflict
* Architecture must change
* A major dependency is required
* A security-sensitive decision is unclear
* A database model requires a significant change
* A payment flow is unclear
* A business rule is ambiguous
* The requested change crosses phase boundaries

Do not guess about important business behavior.

---

# 36. AI Coding Safety

Do not generate large amounts of unrelated code.

Prefer small, reviewable changes.

Do not delete working code merely to simplify implementation unless explicitly requested.

Do not modify configuration files unnecessarily.

Do not change dependency versions unless required.

Do not claim to have run commands that were not actually run.

Do not claim tests passed without executing them.

---

# 37. Current V1 Business Scope

The initial product structure is intentionally simple.

Initial categories:

```text
Women
 └── New Arrivals

Men
 └── New Arrivals
```

The architecture must allow additional categories later without requiring a major rewrite.

---

# 38. Customer Experience Principles

The website should feel like a boutique rather than a generic marketplace.

Prioritize:

* High-quality imagery
* Product storytelling
* Clean layouts
* Simple navigation
* Personal communication
* WhatsApp contact
* Boutique services
* Custom design presentation

Avoid:

* Excessive filters
* Marketplace-like clutter
* Unnecessary dashboards
* Complex navigation
* Features without clear business value

---

# 39. Final Definition of Done

A task is complete only when:

* Requested functionality is implemented.
* Existing functionality still works.
* Architecture is respected.
* TypeScript checks pass where applicable.
* ESLint passes.
* Relevant tests pass or manual verification is completed.
* Security requirements are satisfied.
* No secrets are committed.
* Documentation is updated if a real decision changed.
* Scope remains within the requested phase.
* The implementation is understandable and maintainable.

---

# 40. Final Principle

When in doubt:

```text
Follow the documentation.
Follow the installed framework.
Keep the implementation simple.
Protect business data.
Protect customer data.
Do not guess important requirements.
Do not over-engineer.
Verify before claiming success.
```
