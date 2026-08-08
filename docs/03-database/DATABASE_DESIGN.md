# Database Design

## Collections

### Users

```ts
{
 name,
 email,
 password,
 role,
 phone,
 addresses
}
```

### Products

```ts
{
 title,
 slug,
 description,
 images,
 videos,
 price,
 salePrice,
 sizes,
 colors,
 stock,
 category,
 status
}
```

### Orders

```ts
{
 userId,
 items,
 amount,
 paymentStatus,
 orderStatus
}
```

### Appointments

```ts
{
 userId,
 date,
 time,
 purpose,
 status
}
```

### CustomOrders

```ts
{
 userId,
 occasion,
 budget,
 notes,
 images,
 status
}
```

### Blogs

```ts
{
 title,
 slug,
 content,
 featuredImage,
 tags
}
```

### Reviews

```ts
{
 userId,
 productId,
 rating,
 comment
}
```

### Coupons

```ts
{
 code,
 discount,
 expiryDate
}
```