# API Response Format

## The Chapai Handloom — Version 1

This document defines the standard response structure for Next.js Route Handlers.

Server Actions use typed application results and do not need to return HTTP response objects.

---

# 1. Success Response

Successful Route Handler responses should use:

```json
{
  "success": true,
  "data": {}
}
```

---

# 2. Success With Message

When a message is useful:

```json
{
  "success": true,
  "message": "Operation completed successfully.",
  "data": {}
}
```

---

# 3. List Response

For collection/list endpoints:

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "totalPages": 5
  }
}
```

Pagination should only be included when the endpoint supports pagination.

---

# 4. Error Response

Standard error response:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Please provide a valid email address."
  }
}
```

---

# 5. Error Codes

Supported application-level error codes:

```text
VALIDATION_ERROR
UNAUTHORIZED
FORBIDDEN
NOT_FOUND
CONFLICT
INVENTORY_ERROR
PAYMENT_ERROR
RATE_LIMITED
INTERNAL_ERROR
```

---

# 6. Validation Error

Example:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Please correct the highlighted fields.",
    "fields": {
      "email": "Invalid email address.",
      "phone": "Phone number is required."
    }
  }
}
```

Field-level errors should only be included when useful to the client.

---

# 7. Unauthorized

When authentication is required:

```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication is required."
  }
}
```

HTTP status:

```text
401
```

---

# 8. Forbidden

When the user is authenticated but lacks permission:

```json
{
  "success": false,
  "error": {
    "code": "FORBIDDEN",
    "message": "You do not have permission to perform this action."
  }
}
```

HTTP status:

```text
403
```

---

# 9. Not Found

Example:

```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "The requested product was not found."
  }
}
```

HTTP status:

```text
404
```

---

# 10. Conflict

Example:

```json
{
  "success": false,
  "error": {
    "code": "CONFLICT",
    "message": "The requested product is no longer available."
  }
}
```

HTTP status:

```text
409
```

---

# 11. Inventory Error

Example:

```json
{
  "success": false,
  "error": {
    "code": "INVENTORY_ERROR",
    "message": "The requested quantity is no longer available."
  }
}
```

HTTP status:

```text
409
```

---

# 12. Payment Error

Example:

```json
{
  "success": false,
  "error": {
    "code": "PAYMENT_ERROR",
    "message": "Payment could not be completed."
  }
}
```

HTTP status:

```text
402
```

The response must never expose payment secrets or internal gateway details.

---

# 13. Internal Error

Generic internal error:

```json
{
  "success": false,
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "Something went wrong. Please try again."
  }
}
```

HTTP status:

```text
500
```

Detailed internal errors should only be available in server logs.

---

# 14. Response Type

Response objects should have TypeScript types.

Conceptual example:

```text
ApiSuccessResponse<T>
ApiErrorResponse
ApiResponse<T>
```

The exact implementation should be created once and reused.

---

# 15. No Raw Database Responses

Never return raw MongoDB/Mongoose documents directly when doing so exposes unnecessary internal fields.

Transform data into the shape required by the client.

For example, do not automatically expose:

```text
passwordHash
internal fields
security metadata
private administrative information
```

---

# 16. Consistency

All Route Handlers should follow the same response structure.

Do not create custom response formats such as:

```json
{
  "ok": 1
}
```

or:

```json
{
  "result": "success"
}
```

unless a third-party integration specifically requires a different format.

---

# 17. Server Actions

Server Actions do not need HTTP response wrappers.

They should return typed results such as:

```text
{
  success: true,
  data
}
```

or:

```text
{
  success: false,
  error: {
    code,
    message
  }
}
```

The same application-level error vocabulary should be used.

---

# 18. Final Rule

The response contract should be:

```text
Success
{
  success: true,
  data: ...
}

Error
{
  success: false,
  error: {
    code: "...",
    message: "..."
  }
}
```

This contract is the V1 standard.
