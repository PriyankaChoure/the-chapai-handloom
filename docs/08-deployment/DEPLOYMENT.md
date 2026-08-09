# Deployment Strategy

## The Chapai Handloom — Version 1

| Field          | Value                            |
| -------------- | -------------------------------- |
| Application    | The Chapai Handloom              |
| Framework      | Next.js                          |
| Runtime        | Node.js                          |
| Database       | MongoDB Atlas                    |
| ODM            | Mongoose                         |
| Image Storage  | Cloudinary                       |
| Payment        | Razorpay                         |
| Primary Market | India                            |
| Domain         | thechapaihandloom.com            |
| Environments   | Development, Staging, Production |
| Status         | V1                               |
| Last Updated   | August 2026                      |

---

# 1. Deployment Philosophy

The deployment architecture should remain simple, reliable and easy to maintain.

V1 should avoid unnecessary infrastructure.

The application should use:

```text
Next.js
+
Node.js
+
MongoDB Atlas
+
Cloudinary
+
Razorpay
```

Additional services should only be introduced when there is a clear business or technical requirement.

---

# 2. Environment Architecture

The project will maintain three environments:

```text
Development
     ↓
Staging / Preview
     ↓
Production
```

---

# 3. Development Environment

Development is used by developers during implementation.

Typical setup:

```text
Developer Machine
        ↓
Next.js Development Server
        ↓
MongoDB Development Database
        ↓
Cloudinary Development Resources
        ↓
Razorpay Test Mode
```

Development must not use production customer data.

---

# 4. Staging Environment

Staging is used for:

* Feature verification
* Integration testing
* E2E testing
* Client review
* Release validation

Staging should use:

* Separate environment variables
* Separate database or isolated database strategy
* Cloudinary test/development resources
* Razorpay test mode

Staging must not use production secrets.

---

# 5. Production Environment

Production serves real customers.

Architecture:

```text
Customer Browser
        ↓
Domain
        ↓
Next.js Application
        ↓
MongoDB Atlas
```

External services:

```text
Next.js
 ├── MongoDB Atlas
 ├── Cloudinary
 ├── Razorpay
 └── WhatsApp / Communication
```

---

# 6. Hosting

V1 application hosting will use a Node.js-compatible hosting environment.

A VPS may be used for the Next.js application.

The exact VPS provider should remain configurable and should not be hard-coded into application architecture.

The hosting environment must support:

* Node.js
* Next.js production build
* HTTPS
* Environment variables
* Process management
* Application logs
* Automatic restart
* Git-based deployment or CI/CD

---

# 7. Application Deployment

Production deployment flow:

```text
Developer
    ↓
Git Branch
    ↓
Pull Request
    ↓
Validation
    ↓
Merge to Main
    ↓
Production Build
    ↓
Deployment
    ↓
Application Restart
    ↓
Health Verification
```

Deployment should not be performed directly from an uncommitted local working tree.

---

# 8. Build Process

Production build should use:

```bash
npm ci
npm run lint
npm run typecheck
npm run build
```

Only after successful validation should the application be deployed.

---

# 9. Start Process

The production application should run using the Next.js production server.

Typical command:

```bash
npm start
```

A process manager such as PM2 may be used on VPS infrastructure if required.

The exact process manager should be documented when the hosting environment is finalized.

---

# 10. Environment Variables

Environment-specific configuration must be stored outside source code.

Examples:

```text
MONGODB_URI
NEXTAUTH_SECRET / AUTH_SECRET
NEXT_PUBLIC_APP_URL

CLOUDINARY_CLOUD_NAME
CLOUDINARY_API_KEY
CLOUDINARY_API_SECRET

RAZORPAY_KEY_ID
RAZORPAY_KEY_SECRET
RAZORPAY_WEBHOOK_SECRET
```

Exact variable names should follow the final implementation.

---

# 11. Secret Management

Secrets must:

* Never be committed to Git
* Never be placed in source code
* Never be exposed to client-side JavaScript
* Never be included in logs
* Be different for each environment

Use `.env.local` for local development.

Production secrets should be configured through the hosting environment.

---

# 12. Environment File Rules

Example:

```text
.env.local
```

is for local development.

Environment files containing secrets must be ignored by Git.

A safe example file may be provided:

```text
.env.example
```

The example file must contain variable names only, never real secrets.

---

# 13. MongoDB Atlas

MongoDB Atlas will be the production database provider.

Requirements:

* Separate development/staging/production access where practical
* Strong database credentials
* IP/network restrictions where appropriate
* TLS enabled
* Regular backups
* Monitoring
* Appropriate indexes

The application must not expose the MongoDB connection string to the browser.

---

# 14. Database Backups

Production database backups are mandatory.

Backup strategy should be configured through MongoDB Atlas capabilities appropriate to the selected plan.

Before major database migrations:

```text
Backup
 ↓
Migration
 ↓
Validation
```

---

# 15. Cloudinary

Cloudinary will be used for product and content images.

Potential assets:

```text
Product Images
Product Videos
Blog Images
Custom Design Images
Banner Images
```

Images should not be stored directly inside MongoDB.

The database should store references/URLs and required metadata.

---

# 16. Image Upload Security

Uploads should validate:

* File type
* File size
* Allowed formats
* Image dimensions where appropriate

Administrative users should be authorized before upload operations.

---

# 17. Razorpay

Razorpay will handle online payments.

Production payment flow:

```text
Customer
   ↓
Checkout
   ↓
Razorpay
   ↓
Payment
   ↓
Server Verification
   ↓
Order Confirmation
```

The server must verify payment signatures/status.

The client-side response alone must never be considered proof of payment.

---

# 18. Razorpay Environments

Development and staging should use Razorpay test mode.

Production should use Razorpay live mode.

Never mix test and production credentials.

---

# 19. Webhooks

Razorpay webhooks may be used for reliable payment event processing.

Webhook endpoints must:

* Verify authenticity
* Validate payload
* Handle duplicate events safely
* Avoid creating duplicate orders
* Log useful event information without exposing secrets

---

# 20. Domain

Production domain:

```text
thechapaihandloom.com
```

Recommended configuration:

```text
https://thechapaihandloom.com
```

The application should redirect HTTP traffic to HTTPS.

---

# 21. DNS

DNS configuration will depend on the final hosting provider.

Typical records may include:

```text
A
CNAME
```

The exact values should be configured during production deployment.

---

# 22. SSL / HTTPS

Production must use HTTPS.

SSL certificates may be provided through:

* Let's Encrypt
* Hosting provider
* Reverse proxy

Certificates must be automatically renewed where possible.

---

# 23. Reverse Proxy

If a VPS is used, a reverse proxy such as Nginx may be placed in front of Next.js.

Typical architecture:

```text
Internet
   ↓
Nginx
   ↓
Next.js
   ↓
Application Services
   ↓
MongoDB Atlas
```

Nginx may handle:

* HTTPS
* Domain routing
* HTTP → HTTPS redirect
* Basic request handling

---

# 24. Process Management

If deployed on a VPS, the Next.js process should be supervised.

Possible solution:

```text
PM2
```

Requirements:

* Automatic restart
* Startup persistence
* Application logs
* Graceful restart

The exact process manager can be changed later.

---

# 25. Logging

Production logs should capture:

* Application errors
* Important warnings
* Deployment information
* Payment failures
* Authentication failures where appropriate

Logs must not contain:

* Passwords
* Payment secrets
* API secrets
* Authentication tokens
* Full sensitive customer information

---

# 26. Monitoring

Production monitoring should initially focus on:

* Application availability
* Server health
* Database availability
* Error rates
* Payment failures
* Resource usage

Advanced observability can be introduced later if required.

---

# 27. Health Check

The application should eventually provide a simple health check mechanism.

Example:

```text
/api/health
```

The health check should confirm that the application is running.

Database checks may be included if required by the deployment environment.

---

# 28. CI/CD

V1 should support a simple deployment workflow.

Preferred flow:

```text
Feature Branch
      ↓
Pull Request
      ↓
Lint
      ↓
Type Check
      ↓
Tests
      ↓
Build
      ↓
Merge
      ↓
Deploy
```

Automation can initially be simple and expanded later.

---

# 29. Git Branching

Recommended branch structure:

```text
main
  │
  ├── feature/...
  ├── fix/...
  └── chore/...
```

Production should deploy from a controlled branch, normally `main`.

---

# 30. Rollback

Every production deployment should have a rollback strategy.

Possible approach:

```text
Previous Git Commit
        ↓
Previous Build
        ↓
Redeploy
```

Database migrations must be designed carefully because application rollback does not automatically roll back database changes.

---

# 31. Security

Production infrastructure must:

* Use HTTPS
* Protect SSH access
* Use strong credentials
* Keep server software updated
* Protect environment variables
* Restrict database access
* Use secure authentication
* Validate server-side input
* Protect admin routes

---

# 32. CORS

Because the V1 architecture is based on Next.js rather than a separate frontend and Express API server, unnecessary CORS configuration should be avoided.

If external integrations require CORS, configure it only for the specific endpoints that need it.

---

# 33. File Storage

The application should not store large uploaded files directly on the VPS filesystem as the primary storage mechanism.

Cloudinary should be used for managed media storage.

---

# 34. Deployment Checklist

Before production deployment:

```text
[ ] Production environment variables configured
[ ] MongoDB production database configured
[ ] Database backup configured
[ ] Cloudinary configured
[ ] Razorpay live credentials configured
[ ] Razorpay webhook configured
[ ] Domain configured
[ ] HTTPS configured
[ ] Application build successful
[ ] TypeScript checks successful
[ ] ESLint successful
[ ] Tests successful
[ ] Admin account configured
[ ] Health check verified
[ ] Logs verified
[ ] Customer checkout tested
[ ] Payment flow verified
```

---

# 35. Production Smoke Test

After deployment:

```text
Homepage
   ↓
Product
   ↓
Cart
   ↓
Checkout
   ↓
Payment / COD
   ↓
Order
```

Also verify:

```text
Login
Admin
Blog
Custom Design
Appointment
WhatsApp
```

---

# 36. Deployment Principle

The deployment system should remain:

```text
Simple
Reliable
Secure
Recoverable
```

Avoid introducing Kubernetes, microservices, multiple servers, message queues, or complex infrastructure unless the business actually requires them.

---

# 37. Future Infrastructure

Future versions may introduce:

* CDN
* Advanced monitoring
* Automated CI/CD
* Dedicated image optimization
* Background job processing
* Redis
* Queue systems
* Multiple application instances
* Load balancing
* Containerized deployment

These are not required for V1.
