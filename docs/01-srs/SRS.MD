# Software Requirements Specification (SRS)

## The Chapai Handloom

| Field | Value |
|---|---|
| Project | The Chapai Handloom |
| Version | 1.0 |
| Document Version | 1.0 |
| Project Type | Boutique + E-commerce Web Application |
| Status | Version 1 Planning |
| Primary Market | India |
| Languages | English, Hindi |
| Last Updated | August 2026 |

---

# 1. Purpose

The purpose of this application is to create a digital platform for The Chapai Handloom that combines:

- Handloom product showcase
- Online shopping
- Boutique services
- Custom dress requests
- Appointment booking
- Customer engagement
- Fashion and handloom blogs

The system should provide customers with a premium, simple and trustworthy experience while providing the business owner with an easy way to manage products, orders, customers and content.

---

# 2. Product Vision

The application should not behave like a large marketplace.

The Chapai Handloom has a relatively small and exclusive inventory.

Therefore the application should focus on:

- Quality over quantity
- Product storytelling
- Visual presentation
- Exclusive collections
- Boutique experience
- Personal consultation
- Customization

The system should allow the business to grow its functionality gradually without requiring major architectural changes.

---

# 3. Target Users

## 3.1 Guest User

A visitor who has not created an account.

Guest users can:

- View the home page
- Browse products
- View product details
- View blogs
- View customized designs
- Contact the business
- Contact through WhatsApp
- View boutique information

Guest users cannot:

- Place an online order
- View order history
- Receive personalized notifications

---

## 3.2 Registered Customer

A customer with an account.

Registered customers can:

- Browse products
- Add products to cart
- Manage wishlist
- Place orders
- Make payments
- Select COD where available
- View order history
- Track orders
- Manage addresses
- Book boutique appointments
- Submit custom dress requests
- Submit reviews
- Receive notifications

---

## 3.3 Admin

An authorized business user who manages the application.

Admin can:

- Manage products
- Manage inventory
- Manage orders
- Manage customers
- Manage appointments
- Manage custom orders
- Manage blogs
- Manage reviews
- Manage coupons
- Manage banners
- Manage notifications

---

# 4. Functional Requirements

## 4.1 Authentication

The system shall provide:

- Customer registration
- Customer login
- Customer logout
- Forgot password
- Password reset
- Profile management

The system shall support role-based access for administrative users.

---

# 5. Product Management

## 5.1 Product Categories

Version 1 will intentionally keep product categories simple.

Initial categories:

- Women
  - New Arrivals

- Men
  - New Arrivals

The architecture should allow additional categories to be added later.

---

## 5.2 Product Information

A product may contain:

- Product name
- Description
- Price
- Discount price
- Images
- Videos
- Available sizes
- Available colors
- Material/fabric
- Handloom details
- Stock quantity
- Product status
- Category
- Tags
- SKU

---

## 5.3 Exclusive Inventory

The system must support limited and exclusive inventory.

A product may have:

- Multiple quantities
- A single quantity
- Zero quantity

The system must never allow customers to purchase more units than available stock.

---

## 5.4 Sold Out Products

When inventory reaches zero:

The product should display:

**Sold Out**

The customer should still be able to:

- View the product
- Contact the business
- Request notification for similar products

The system should not automatically assume that the exact product will be restocked.

---

# 6. Product Discovery

Customers should be able to:

- Browse products
- Search products
- Filter products
- Sort products
- View product details
- View product images
- View product videos where available

Because inventory is intentionally small, the discovery experience should remain simple.

---

# 7. Shopping Cart

Registered customers can:

- Add products to cart
- Remove products
- Change quantity
- View subtotal
- View applicable discount
- View total
- Proceed to checkout

The system must revalidate stock before order creation.

---

# 8. Wishlist

Registered customers can:

- Add products to wishlist
- Remove products
- View wishlist

Wishlist functionality should work even when a product becomes sold out.

---

# 9. Checkout

The checkout process should collect:

- Customer information
- Delivery address
- Phone number
- Order items
- Payment method

Supported payment methods:

- Online payment
- Cash on Delivery where applicable

---

# 10. Payment

Razorpay will be used for online payments.

For standard products:

Customer:

1. Adds product to cart.
2. Proceeds to checkout.
3. Selects online payment.
4. Completes Razorpay payment.
5. Order is created/confirmed after successful payment verification.

The server must verify payment status.

The application must not trust only the client-side payment response.

---

# 11. Custom Dress / Boutique Service

Customization is an important part of The Chapai Handloom.

The customer journey should be:

```text
Customer discovers customization
        ↓
Customer contacts business
        ↓
Design discussion
        ↓
Customer and boutique agree on requirements
        ↓
Customer receives custom order form
        ↓
Customer submits details
        ↓
Boutique reviews request
        ↓
Price/payment discussion
        ↓
Order confirmation

The initial discussion may happen through:

Phone
WhatsApp

The customer can then submit a detailed custom order request.

12. Custom Order Form

The form may collect:

Customer name
Phone number
Email
Occasion
Dress type
Preferred fabric
Preferred color
Measurements
Budget
Required date
Design description
Reference images
Additional notes

The exact fields may evolve during implementation.

13. Custom Order Payment

Custom dress pricing may vary depending on:

Design
Fabric
Measurements
Work involved
Customization requirements

Therefore payment does not need to follow the normal product checkout flow.

The final payment method can be:

Online payment
Cash on Delivery where applicable

The final price may be agreed through phone/WhatsApp before payment.

14. Boutique Appointment

Customers can request a boutique appointment.

The appointment form should collect:

Name
Phone
Email
Preferred date
Preferred time
Purpose
Additional notes

Appointment statuses:

Pending
Confirmed
Rescheduled
Cancelled
Completed

The business should be able to manage appointments from the admin panel.

15. WhatsApp Communication

WhatsApp will be an important communication channel.

The application should provide WhatsApp contact options for:

Product enquiries
Sold-out products
Customization discussions
Boutique appointments
General enquiries

WhatsApp integration should initially remain simple.

A direct WhatsApp communication flow is sufficient for Version 1.

16. Customer Notifications

Registered customers can receive notifications for:

New arrivals
Order updates
Appointment updates
Custom order updates
Similar product availability
Seasonal promotions

The notification architecture should support future expansion.

17. Customer Account

Customers should be able to manage:

Name
Email
Phone
Profile information
Addresses
Orders
Wishlist
Appointments
Custom requests
Notifications
18. Reviews

Registered customers should be able to submit product reviews.

A review may contain:

Rating
Comment
Optional image

Admin should be able to:

Approve
Hide
Delete inappropriate reviews
19. Blog

The website will include a blog section.

Blog topics may include:

Handloom stories
Maheshwari sarees
Fashion
Styling
Boutique work
Traditional clothing
Handloom craftsmanship
Seasonal fashion

Customers can:

Browse blogs
Search blogs
Open individual blog posts
Share blog posts

Admin can:

Create blogs
Edit blogs
Publish blogs
Unpublish blogs
Delete blogs
20. Customized Design Showcase

The website should provide a gallery/showcase for selected customized designs.

This section is primarily for:

Inspiration
Portfolio presentation
Building customer confidence

Customers should be able to view:

Design images
Description
Occasion
Fabric information where applicable

These designs do not necessarily represent products available for direct purchase.

21. Admin Dashboard

The admin dashboard should provide an overview of:

Orders
Sales
Products
Inventory
Customers
Appointments
Custom orders
Reviews

The dashboard should remain simple and actionable.

22. Admin Product Management

Admin can:

Add product
Edit product
Delete product
Mark product active/inactive
Update stock
Upload images
Upload videos
Set price
Set discount
Manage sizes
Manage colors
Manage product descriptions
23. Admin Order Management

Admin can:

View orders
View order details
Update order status
Update payment status
Cancel orders
Manage COD orders
Manage refunds where applicable

Suggested order statuses:

Pending
Confirmed
Processing
Shipped
Delivered
Cancelled
24. Admin Customer Management

Admin can:

View customers
View customer details
View customer orders
View customer appointments
View customer custom requests

Sensitive customer information should only be accessible to authorized users.

25. Admin Blog Management

Admin can:

Create blog
Edit blog
Publish blog
Unpublish blog
Delete blog
Upload featured image

Blog content should support SEO metadata.

26. Coupons and Promotions

Version 1 may support basic coupons.

A coupon can include:

Code
Discount type
Discount value
Minimum order value
Expiry date
Usage limit
Active/inactive status

More advanced marketing features can be added later.

27. Language Support

Version 1 supports:

English
Hindi

The architecture should allow additional languages in the future.

28. Responsive Design

The application must support:

Mobile
Tablet
Desktop

Mobile usability is especially important because customers may discover products through social media and WhatsApp.

29. SEO Requirements

Public pages should support:

Page title
Meta description
Open Graph metadata
Canonical URL where required
SEO-friendly URLs
Sitemap
Robots configuration
Structured data where appropriate

Product and blog pages should be designed for search engine visibility.

30. Accessibility

The application should follow basic accessibility practices:

Semantic HTML
Keyboard navigation
Accessible forms
Proper labels
Alternative text for images
Appropriate heading hierarchy
Sufficient color contrast
31. Security Requirements

The system must:

Hash passwords securely.
Protect authenticated routes.
Enforce server-side authorization.
Validate input.
Sanitize appropriate user-generated content.
Protect payment verification.
Protect environment secrets.
Validate uploaded files.
Prevent unauthorized administrative access.
32. Performance Requirements

The application should:

Optimize images.
Lazy load appropriate content.
Avoid unnecessary JavaScript.
Use Server Components where appropriate.
Avoid unnecessary client-side state.
Minimize unnecessary API requests.

Initial performance should be considered from the beginning.

33. Technology Requirements
Frontend
Next.js
React
TypeScript
Tailwind CSS
shadcn/ui
Backend
Next.js server capabilities
Route Handlers / Server Actions as appropriate
Database
MongoDB
Mongoose
Authentication
Auth.js
Image Storage
Cloudinary
Payment
Razorpay
34. Geographic Scope

Version 1 is intended for customers in:

India

International shipping and international payment support are outside Version 1 scope.

Courier/shipping provider selection is intentionally left open and will be finalized later.

35. Out of Scope for Version 1

The following are not required in Version 1:

Mobile application
International shipping
International payment support
AI stylist
Virtual try-on
Advanced AI recommendations
ERP integration
Warehouse management
Advanced loyalty program
Referral program
Gift cards
Marketplace functionality
Multi-vendor support

These may be considered for future versions.

36. Future Enhancements

Potential future features include:

AI stylist
AI product recommendations
Virtual try-on
WhatsApp commerce
Loyalty program
Referral program
Gift cards
Mobile application
PWA
International shipping
ERP integration
Advanced analytics
Inventory synchronization
37. Key Business Constraints

The application must consider the following business characteristics:

Exclusive Inventory

The business does not maintain large quantities of products.

Boutique-driven Sales

Many customers may prefer discussion and consultation before purchasing.

Custom Orders

Custom products cannot always follow a standard e-commerce checkout process.

WhatsApp Communication

Direct communication is an important part of the customer journey.

Small Initial Catalog

The initial product categorization should remain simple.

38. Version 1 Philosophy

Version 1 should prioritize:

Simple architecture
Easy maintenance
Product presentation
Customer trust
Boutique interaction
Reliable ordering
Secure payments
Mobile experience
SEO
Future extensibility

The goal is not to build every possible feature.

The goal is to build a strong foundation that can evolve with the business.

39. Acceptance Criteria

Version 1 is considered functionally complete when:

A customer can register and log in.
A customer can browse products.
A customer can view product details.
A customer can add products to cart.
A customer can checkout.
Online payment works correctly.
COD can be supported where enabled.
Inventory prevents overselling.
Sold-out products are clearly displayed.
Customers can contact the business through WhatsApp.
Customers can submit custom dress requests.
Customers can request boutique appointments.
Customers can read blogs.
Customers can manage their account.
Admin can manage products.
Admin can manage orders.
Admin can manage customers.
Admin can manage blogs.
Admin can manage appointments.
Admin can manage custom orders.
The website works on mobile and desktop.
Basic SEO requirements are implemented.
Security requirements are implemented.
Application builds successfully.
Application passes lint/type checks.