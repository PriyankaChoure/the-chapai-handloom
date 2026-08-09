# MongoDB Index Strategy

## The Chapai Handloom — Version 1

Indexes should be introduced for fields that are frequently queried, sorted, filtered, or required to be unique.

The goal is to improve query performance without creating unnecessary indexes.

---

# 1. Users

Collection:

```text
users
```

Recommended indexes:

```text
email → unique
phone → optional unique
role
createdAt
```

Primary requirement:

```text
email: unique
```

Email lookup is frequently used for authentication.

---

# 2. Products

Collection:

```text
products
```

Recommended indexes:

```text
slug → unique
gender
category
isNewArrival
status
variants.sku → unique where supported
createdAt
```

Important queries:

```text
Get product by slug
Get active products
Get new arrivals
Filter by gender
Filter by category
Search SKU
```

---

# 3. Categories

Collection:

```text
categories
```

Recommended indexes:

```text
slug → unique
isActive
```

---

# 4. Orders

Collection:

```text
orders
```

Recommended indexes:

```text
orderNumber → unique
user + createdAt
status
createdAt
payment.razorpayOrderId
```

Common queries:

```text
Get customer orders
Get order by order number
Get recent orders
Get orders by status
```

---

# 5. Appointments

Collection:

```text
appointments
```

Recommended indexes:

```text
user + createdAt
preferredDate
status
```

These support:

* Customer appointment history
* Admin appointment management
* Date-based filtering
* Status filtering

---

# 6. Custom Orders

Collection:

```text
customOrders
```

Recommended indexes:

```text
user + createdAt
status
createdAt
```

These support:

* Customer custom-order history
* Admin workflow management
* Status filtering

---

# 7. Blogs

Collection:

```text
blogs
```

Recommended indexes:

```text
slug → unique
status + publishedAt
tags
createdAt
```

Important query:

```text
Find published blogs ordered by publishedAt
```

---

# 8. Reviews

Collection:

```text
reviews
```

Recommended indexes:

```text
product + status
user + createdAt
status
```

Important query:

```text
Get approved reviews for product
```

---

# 9. Wishlists

Collection:

```text
wishlists
```

Recommended indexes:

```text
user → unique
```

One wishlist document should exist per customer.

---

# 10. Notifications

Collection:

```text
notifications
```

Recommended indexes:

```text
user + isRead
user + createdAt
```

These support:

```text
Get unread notifications
Get recent notifications
```

---

# 11. Coupons

Collection:

```text
coupons
```

Recommended indexes:

```text
code → unique
isActive
startDate
endDate
```

Coupon code lookup must be fast.

---

# 12. Banners

Collection:

```text
banners
```

Recommended indexes:

```text
isActive
position
startDate
endDate
```

These support active promotional banner queries.

---

# 13. Index Design Principles

Do not automatically index every field.

Indexes have costs:

* Additional storage
* Additional write overhead
* Additional maintenance

Only add indexes that support actual queries.

---

# 14. Compound Indexes

Compound indexes should follow actual query patterns.

Example:

```text
user + createdAt
```

supports:

```text
Find orders for user
Sort by newest
```

rather than creating separate indexes unnecessarily.

---

# 15. Unique Constraints

The following values should generally be unique:

```text
User.email
Product.slug
Product variant SKU
Category.slug
Order.orderNumber
Blog.slug
Coupon.code
Wishlist.user
```

The implementation should account for MongoDB/Mongoose limitations around uniqueness inside embedded arrays.

---

# 16. Inventory Indexing

Variant inventory is embedded inside Product.

The application should not create unnecessary indexes for every variant property.

Inventory operations should primarily identify the Product and Variant.

Example:

```text
Product ID
+
Variant ID
```

The server then validates and updates the corresponding variant.

---

# 17. Text Search

V1 should keep product search simple.

A MongoDB text index may be considered for:

```text
name
description
tags
fabric
handloomDetails
```

However, a text index should only be added after the actual search requirements are finalized.

If search becomes advanced, a dedicated search solution can be considered in a future version.

---

# 18. Index Review

Indexes should be reviewed after real application queries are implemented.

Use query analysis rather than guessing.

Future optimization may include:

* MongoDB query profiling
* Explain plans
* Compound index refinement
* Search optimization

---

# 19. V1 Index Principle

The V1 strategy is:

```text
Required indexes first
        ↓
Implement features
        ↓
Observe real queries
        ↓
Measure performance
        ↓
Optimize indexes
```

Do not over-index the database during initial development.
