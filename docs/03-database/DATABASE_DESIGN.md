# Database Design

## The Chapai Handloom — Version 1

| Field           | Value                   |
| --------------- | ----------------------- |
| Database        | MongoDB                 |
| ODM             | Mongoose                |
| Version         | 1.0                     |
| Architecture    | Modular Monolith        |
| Primary Market  | India                   |
| Languages       | English, Hindi          |
| Inventory Model | Variant-level inventory |
| Status          | Approved                |
| Last Updated    | August 2026             |

---

# 1. Database Philosophy

The database should remain simple and maintainable.

The Chapai Handloom does not operate like a large marketplace with millions of products.

The business has:

* Exclusive products
* Limited inventory
* Boutique services
* Custom dress orders
* Online orders
* Content/blogs
* Customer relationships

Therefore the database should prioritize:

* Simplicity
* Data integrity
* Clear relationships
* Easy querying
* Inventory accuracy
* Future extensibility

---

# 2. Database Technology

Version 1 uses:

```text
MongoDB
   +
Mongoose
```

MongoDB is selected because:

* Product data can have flexible attributes.
* Clothing variants fit naturally into embedded arrays.
* Custom-order information may evolve over time.
* Blog/content structures are flexible.
* The application is expected to remain moderate in scale during V1.

---

# 3. Collection Strategy

Initial V1 collections:

```text
users
products
categories
orders
appointments
customOrders
blogs
reviews
wishlists
notifications
coupons
banners
```

Not every future business concept needs a collection immediately.

New collections should be introduced only when a real requirement exists.

---

# 4. Collection Relationships

High-level relationship:

```text
User
 │
 ├── Orders
 ├── Appointments
 ├── CustomOrders
 ├── Reviews
 ├── Wishlist
 └── Notifications
```

Products:

```text
Product
 │
 ├── Category
 ├── Reviews
 └── Order Items
```

Content:

```text
Blog
Banner
Category
```

are primarily managed by administrators.

---

# 5. User Model

Collection:

```text
users
```

Purpose:

Stores registered customers and administrative users.

Core fields:

```text
_id
name
email
phone
passwordHash
role
isActive
preferredLanguage
addresses[]
createdAt
updatedAt
```

Possible roles:

```text
CUSTOMER
STAFF
ADMIN
SUPER_ADMIN
```

---

# 6. Address Model

Customer addresses are embedded inside the User document for V1.

Example:

```text
addresses: [
  {
    _id,
    name,
    phone,
    addressLine1,
    addressLine2,
    city,
    state,
    pincode,
    country,
    isDefault
  }
]
```

Reason:

A customer generally has a small number of addresses.

There is no need for a separate address collection in V1.

---

# 7. Product Model

Collection:

```text
products
```

A product represents a sellable clothing design.

Core fields:

```text
_id
name
slug
description
gender
category
price
discountPrice
images[]
videos[]
variants[]
fabric
handloomDetails
tags[]
isNewArrival
status
createdAt
updatedAt
```

---

# 8. Product Gender

Initial supported values:

```text
WOMEN
MEN
```

Future values can be introduced if required.

---

# 9. Product Categories

V1 categories should remain simple.

Initial categories:

```text
Women
Men
```

New Arrival should not be a separate category.

Instead:

```text
isNewArrival: true
```

Example:

```text
{
  gender: "WOMEN",
  isNewArrival: true
}
```

This avoids unnecessary category complexity.

---

# 10. Category Reference

Products may reference a Category document.

Example:

```text
category: ObjectId
```

The Category collection can later support:

```text
Sarees
Dresses
Kurtas
Shirts
Jackets
Lehenga
Wedding Collection
Festive Collection
```

without changing the Product architecture.

---

# 11. Product Variant Architecture

Product variants are embedded inside the Product document.

Example:

```text
variants: [
  {
    _id,
    sku,
    size,
    color,
    stockQuantity,
    price,
    isActive
  }
]
```

This is the V1 inventory model.

---

# 12. Why Variants Are Embedded

A separate ProductVariant collection is unnecessary for V1.

Embedding provides:

* Simple product retrieval
* Simple inventory updates
* Simple product management
* Fewer database queries
* Easier implementation

Example:

```text
Product
 |
 +-- variant: M / Blue
 +-- variant: L / Blue
 +-- variant: M / Green
```

---

# 13. Variant Inventory

Inventory is maintained per variant.

Example:

```text
M / Blue   → 1
L / Blue   → 0
M / Green  → 2
L / Green  → 1
```

This allows accurate stock handling.

---

# 14. Unique SKU

Every variant should have a unique SKU.

Example:

```text
CH-KURTA-BLU-M
CH-KURTA-BLU-L
```

SKU uniqueness must be enforced at the application/database level.

---

# 15. Product Status

Initial product status:

```text
DRAFT
ACTIVE
SOLD_OUT
ARCHIVED
```

The UI should derive/display Sold Out when appropriate.

A product should not necessarily be permanently archived simply because its inventory reaches zero.

---

# 16. Sold-Out Behavior

When all active variants have:

```text
stockQuantity = 0
```

the product should be treated as sold out.

The customer can:

* View the product
* See Sold Out
* Contact the business
* Request similar-product notification

The system should not assume the exact item will be restocked.

---

# 17. Order Model

Collection:

```text
orders
```

An Order represents a confirmed or attempted customer purchase.

Core fields:

```text
_id
orderNumber
user
items[]
shippingAddress
contactPhone
subtotal
discount
shippingCharge
totalAmount
payment
status
notes
createdAt
updatedAt
```

---

# 18. Order Item Snapshot

Order items must store purchase-time information.

Example:

```text
items: [
  {
    productId,
    variantId,
    sku,
    productName,
    image,
    size,
    color,
    quantity,
    unitPrice,
    totalPrice
  }
]
```

This protects historical order information when the Product changes later.

---

# 19. Order Status

Initial order statuses:

```text
PENDING
CONFIRMED
PROCESSING
SHIPPED
DELIVERED
CANCELLED
RETURNED
```

The exact return/refund workflow may be expanded later.

---

# 20. Payment Model

Payment information is embedded inside Order.

Example:

```text
payment: {
  method,
  status,
  razorpayOrderId,
  razorpayPaymentId,
  paidAt
}
```

Payment methods:

```text
RAZORPAY
COD
```

Payment statuses:

```text
PENDING
PAID
FAILED
REFUNDED
```

Sensitive payment secrets must never be stored in MongoDB.

---

# 21. Payment Verification

For Razorpay payments:

```text
Customer
   |
   v
Checkout
   |
   v
Razorpay
   |
   v
Payment
   |
   v
Server verification
   |
   v
Order confirmation
```

The server is authoritative.

The application must not trust a client-side success response alone.

---

# 22. Appointment Model

Collection:

```text
appointments
```

Purpose:

Stores boutique appointments.

Core fields:

```text
_id
user
name
phone
service
preferredDate
preferredTime
notes
status
createdAt
updatedAt
```

Initial statuses:

```text
PENDING
CONFIRMED
COMPLETED
CANCELLED
```

---

# 23. Custom Order Model

Collection:

```text
customOrders
```

Purpose:

Stores customized dress requests.

Core fields:

```text
_id
user
name
phone
designDescription
measurements
referenceImages[]
fabricPreference
preferredDate
quotedPrice
paymentMethod
paymentStatus
status
notes
createdAt
updatedAt
```

---

# 24. Custom Order Workflow

The intended workflow is:

```text
Customer
   |
   v
Discover Custom Design
   |
   v
WhatsApp / Phone Discussion
   |
   v
Design Agreement
   |
   v
Custom Order Form
   |
   v
Request Submitted
   |
   v
Boutique Review
   |
   v
Price Discussion
   |
   v
Payment
   |
   v
Order Confirmation
   |
   v
Design / Tailoring
   |
   v
Completion
```

---

# 25. Custom Order Status

Initial statuses:

```text
REQUESTED
DISCUSSION
QUOTED
CONFIRMED
IN_PROGRESS
READY
COMPLETED
CANCELLED
```

---

# 26. Blog Model

Collection:

```text
blogs
```

Core fields:

```text
_id
title
slug
excerpt
content
coverImage
author
tags[]
status
publishedAt
createdAt
updatedAt
```

Status:

```text
DRAFT
PUBLISHED
ARCHIVED
```

---

# 27. Review Model

Collection:

```text
reviews
```

Core fields:

```text
_id
user
product
rating
title
comment
status
createdAt
updatedAt
```

Status:

```text
PENDING
APPROVED
REJECTED
```

Only approved reviews should be publicly displayed.

---

# 28. Wishlist Model

Collection:

```text
wishlists
```

V1 recommendation:

One Wishlist document per customer.

Example:

```text
{
  user: ObjectId,
  products: [
    ObjectId,
    ObjectId
  ]
}
```

A sold-out product can remain in the wishlist.

---

# 29. Notification Model

Collection:

```text
notifications
```

Purpose:

Stores notifications for customers.

Core fields:

```text
_id
user
type
title
message
data
isRead
createdAt
```

Initial notification types may include:

```text
NEW_ARRIVAL
ORDER_UPDATE
CUSTOM_ORDER_UPDATE
APPOINTMENT_UPDATE
SIMILAR_PRODUCT
```

The actual delivery mechanism can evolve later.

---

# 30. Similar Product Notification

If a customer contacts/request notification for a sold-out product, the application may store:

```text
user
product
type
status
```

The system can later notify the customer when a similar product becomes available.

This does not imply the exact product will return.

---

# 31. Coupon Model

Collection:

```text
coupons
```

Core fields:

```text
_id
code
description
discountType
discountValue
minimumOrderValue
maximumDiscount
usageLimit
usedCount
startDate
endDate
isActive
createdAt
updatedAt
```

Discount types:

```text
PERCENTAGE
FIXED
```

Coupon validation must occur server-side.

---

# 32. Banner Model

Collection:

```text
banners
```

Purpose:

Stores homepage/promotional banners.

Core fields:

```text
_id
title
subtitle
image
link
position
startDate
endDate
isActive
createdAt
updatedAt
```

This allows festival promotions such as:

```text
Raksha Bandhan
Diwali
Navratri
Wedding Collection
New Arrival
```

---

# 33. References vs Embedded Documents

Use references for major independent entities:

```text
User
Product
Order
Blog
Review
Appointment
CustomOrder
```

Use embedded documents when data belongs tightly to a parent:

```text
User → addresses[]
Product → variants[]
Order → items[]
Order → payment
```

---

# 34. Data Ownership

A customer should only access their own:

* Orders
* Appointments
* Custom orders
* Wishlist
* Notifications
* Addresses

Administrative users can access business data according to their permissions.

---

# 35. Historical Data

Orders must preserve historical purchase information.

Products may change:

```text
price
name
description
images
stock
```

but an old Order must remain unchanged.

Therefore order items contain snapshots.

---

# 36. Inventory Integrity

Inventory updates must be atomic wherever possible.

The application must prevent:

```text
Stock = 1

Customer A → buys 1
Customer B → buys 1
```

from resulting in two successful orders.

The server must re-check inventory during order creation.

---

# 37. Cart Strategy

The V1 cart may be stored client-side for simplicity.

At checkout:

```text
Client Cart
   |
   v
Server Validation
   |
   v
Current Product/Variant Data
   |
   v
Inventory Check
   |
   v
Order Creation
```

The server remains authoritative.

---

# 38. Deletion Strategy

Important business records should generally not be hard-deleted.

For example:

* Orders
* Payments
* Customers
* Reviews

may use status fields or soft-delete approaches where required.

Product archival is preferred over deleting products that have historical orders.

---

# 39. Timestamps

Major collections should include:

```text
createdAt
updatedAt
```

Mongoose timestamps should be used where appropriate.

---

# 40. Database Naming

MongoDB collection names should follow consistent plural naming:

```text
users
products
categories
orders
appointments
customOrders
blogs
reviews
wishlists
notifications
coupons
banners
```

---

# 41. V1 Scope

The following are intentionally excluded from the V1 database:

* Loyalty points
* Referral system
* Gift cards
* International currencies
* Multi-vendor support
* Warehouse management
* ERP synchronization
* Advanced recommendation engine
* Product variant collection
* Complex inventory ledger

These may be considered in future versions if required.

---

# 42. Final Database Architecture

```text
MongoDB
│
├── users
│   └── addresses[]
│
├── products
│   ├── variants[]
│   └── category
│
├── categories
│
├── orders
│   ├── items[]
│   └── payment
│
├── appointments
│
├── customOrders
│
├── blogs
│
├── reviews
│
├── wishlists
│
├── notifications
│
├── coupons
│
└── banners
```

This structure is the approved V1 database foundation.

Future database changes must be documented in `PROJECT_DECISIONS.md`.
