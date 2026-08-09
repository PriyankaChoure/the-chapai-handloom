# MongoDB Collections

## The Chapai Handloom — Version 1

This document provides the collection-level reference for the V1 MongoDB database.

---

# 1. Users

Collection:

```text
users
```

Purpose:

Stores customers and administrative users.

Main fields:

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

Roles:

```text
CUSTOMER
STAFF
ADMIN
SUPER_ADMIN
```

---

# 2. Products

Collection:

```text
products
```

Purpose:

Stores all sellable handloom products.

Main fields:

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

Variant:

```text
{
  _id,
  sku,
  size,
  color,
  stockQuantity,
  price,
  isActive
}
```

---

# 3. Categories

Collection:

```text
categories
```

Purpose:

Stores product categories.

V1 examples:

```text
Women
Men
```

Future examples:

```text
Sarees
Dresses
Kurtas
Shirts
Jackets
Wedding
Festive
```

Main fields:

```text
_id
name
slug
description
image
isActive
createdAt
updatedAt
```

---

# 4. Orders

Collection:

```text
orders
```

Purpose:

Stores customer purchases.

Main fields:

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

Order item:

```text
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
```

---

# 5. Appointments

Collection:

```text
appointments
```

Purpose:

Stores boutique appointment requests.

Main fields:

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

---

# 6. Custom Orders

Collection:

```text
customOrders
```

Purpose:

Stores customized dress requests.

Main fields:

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

# 7. Blogs

Collection:

```text
blogs
```

Purpose:

Stores handloom and fashion articles.

Main fields:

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

---

# 8. Reviews

Collection:

```text
reviews
```

Purpose:

Stores customer product reviews.

Main fields:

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

---

# 9. Wishlists

Collection:

```text
wishlists
```

Purpose:

Stores customer wishlist items.

Main fields:

```text
_id
user
products[]
createdAt
updatedAt
```

---

# 10. Notifications

Collection:

```text
notifications
```

Purpose:

Stores customer notifications.

Main fields:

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

---

# 11. Coupons

Collection:

```text
coupons
```

Purpose:

Stores promotional discount codes.

Main fields:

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

---

# 12. Banners

Collection:

```text
banners
```

Purpose:

Stores homepage and promotional banners.

Main fields:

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

---

# 13. Collection Relationship Summary

```text
users
  │
  ├── orders
  ├── appointments
  ├── customOrders
  ├── reviews
  ├── wishlists
  └── notifications

products
  │
  ├── categories
  ├── reviews
  └── orders.items

blogs
  └── users.author

coupons
  └── orders

banners
  └── storefront
```

---

# 14. V1 Collection Count

Total planned collections:

```text
12
```

```text
1. users
2. products
3. categories
4. orders
5. appointments
6. customOrders
7. blogs
8. reviews
9. wishlists
10. notifications
11. coupons
12. banners
```

Additional collections should only be introduced when justified by a concrete requirement.
