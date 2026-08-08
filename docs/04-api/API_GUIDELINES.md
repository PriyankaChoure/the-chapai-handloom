# API Guidelines

## Naming

```http
/api/products
/api/orders
/api/blogs
```

## Methods

GET

POST

PATCH

DELETE

## Response

```json
{
  "success": true,
  "message": "Product fetched",
  "data": {}
}
```

## Error

```json
{
  "success": false,
  "message": "Validation failed"
}
```