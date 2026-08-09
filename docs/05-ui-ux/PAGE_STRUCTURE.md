# Page Structure

## The Chapai Handloom — Version 1

---

# 1. Public Pages

```text
/
```

Homepage.

---

```text
/women
```

Women collection.

---

```text
/men
```

Men collection.

---

```text
/products/[slug]
```

Product detail.

---

```text
/custom-designs
```

Custom clothing showcase and consultation.

---

```text
/boutique
```

Boutique information and appointment.

---

```text
/stories
```

Blog listing.

---

```text
/stories/[slug]
```

Blog detail.

---

```text
/about
```

Brand story.

---

```text
/contact
```

Contact information.

---

# 2. Authentication Pages

```text
/login
/register
/forgot-password
/reset-password
```

---

# 3. Customer Pages

```text
/account
/account/profile
/account/addresses
/account/orders
/account/orders/[id]
/account/wishlist
/account/appointments
/account/custom-orders
/account/notifications
```

---

# 4. Commerce Pages

```text
/cart
/checkout
/order-confirmation/[id]
```

---

# 5. Admin Pages

Admin routes should be protected.

```text
/admin
/admin/products
/admin/products/new
/admin/products/[id]
/admin/orders
/admin/orders/[id]
/admin/customers
/admin/appointments
/admin/custom-orders
/admin/blogs
/admin/blogs/new
/admin/blogs/[id]
/admin/reviews
/admin/coupons
/admin/banners
/admin/notifications
```

---

# 6. Homepage Structure

Recommended:

```text
Header
   ↓
Hero
   ↓
New Arrivals
   ↓
Handloom Story
   ↓
Custom Designs
   ↓
Boutique Experience
   ↓
Trust / Testimonials
   ↓
Stories
   ↓
WhatsApp CTA
   ↓
Footer
```

---

# 7. Product Listing Structure

```text
Header
 ↓
Breadcrumb
 ↓
Page Title
 ↓
Filters / Sort
 ↓
Product Grid
 ↓
Pagination / Load More
 ↓
Footer
```

---

# 8. Product Detail Structure

```text
Breadcrumb
 ↓
Image Gallery + Product Information
 ↓
Variant Selection
 ↓
Price
 ↓
Availability
 ↓
Add to Cart
 ↓
Wishlist
 ↓
Product Story
 ↓
Fabric Information
 ↓
Care Instructions
 ↓
Shipping Information
 ↓
Reviews
 ↓
Related Products
```

---

# 9. Custom Design Structure

```text
Hero
 ↓
What We Create
 ↓
Previous Designs
 ↓
How Customization Works
 ↓
Consultation CTA
 ↓
WhatsApp / Call
 ↓
Custom Order Form
```

The form may be shown after the customer has discussed the design with the boutique.

---

# 10. Boutique Structure

```text
Hero
 ↓
Boutique Story
 ↓
Services
 ↓
Design Gallery
 ↓
Appointment CTA
 ↓
Appointment Form
 ↓
Contact
```

---

# 11. Blog Listing

```text
Header
 ↓
Page Heading
 ↓
Featured Story
 ↓
Blog Grid
 ↓
Pagination
 ↓
Footer
```

---

# 12. Blog Detail

```text
Title
 ↓
Author / Date
 ↓
Cover Image
 ↓
Article Content
 ↓
Related Stories
 ↓
CTA
```

---

# 13. Cart

```text
Cart Items
 ↓
Quantity
 ↓
Price
 ↓
Subtotal
 ↓
Coupon
 ↓
Total
 ↓
Checkout
```

The server must revalidate stock during checkout.

---

# 14. Checkout

```text
Contact Information
 ↓
Shipping Address
 ↓
Order Summary
 ↓
Payment Method
 ↓
Payment
 ↓
Order Confirmation
```

---

# 15. Account Dashboard

```text
Profile
Orders
Wishlist
Addresses
Appointments
Custom Orders
Notifications
```

---

# 16. Admin Dashboard

The dashboard should provide a simple overview:

```text
Orders
Products
Inventory
Customers
Appointments
Custom Orders
Blogs
Reviews
```

Avoid excessive analytics in V1.

---

# 17. Admin Product Page

```text
Product Information
Images
Variants
Pricing
Inventory
Category
SEO
Status
```

---

# 18. Admin Order Page

```text
Order Information
Customer
Items
Payment
Shipping
Status
Timeline
Notes
```

---

# 19. Admin Custom Order Page

```text
Customer
Design Request
Reference Images
Measurements
Price
Payment
Status
Notes
```

---

# 20. Admin Blog Page

```text
Title
Slug
Excerpt
Cover Image
Content
Tags
SEO
Status
Publish Date
```

---

# 21. Mobile Navigation

Mobile navigation should prioritize:

```text
Home
Women
Men
Custom
Stories
Account
Cart
```

WhatsApp should remain easily accessible.

---

# 22. SEO Pages

Public SEO-sensitive pages include:

```text
Home
Women
Men
Product
Custom Designs
Boutique
Stories
Story Detail
About
Contact
```

Each should support appropriate metadata.

---

# 23. Error Pages

The application should provide:

```text
404 Not Found
Global Error
Loading States
Empty States
```

---

# 24. V1 Page Philosophy

The website should not feel like a huge e-commerce marketplace.

The primary journey is:

```text
Discover
 ↓
Explore
 ↓
Understand
 ↓
Trust
 ↓
Purchase / Contact
```

This reflects the boutique nature of The Chapai Handloom.

---

# 25. Final Page Architecture

V1 should provide:

```text
Public Experience
+
Customer Account
+
Commerce
+
Boutique Services
+
Admin Management
```

while keeping each area modular and easy to extend.
