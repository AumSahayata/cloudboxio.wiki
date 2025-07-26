## 👤 User APIs

This document outlines the **User-related API endpoints**, request structures, and expected responses. All protected routes require a **JWT token** in the `Authorization` header unless otherwise specified.

- Base Url: `http://<your-domain>:3000/api`

> All endpoints described below are relative to the base URL.  
> For example, the full URL for the login API is:
>
> ```
> POST http://<your-domain>:3000/api/login
> ```


---

## 🔐 Authentication

### `POST /login`
Authenticate user and return a JWT token.

**Request Body**
```json
{
  "username": "string",
  "password": "string"
}
```

**Response**
```json
{
  "token": "jwt_token_string"
}
```

---

## 👤 User APIs (Protected)

> ⚠️ All routes below require the `Authorization: Bearer <JWT>` header.

### `PUT /reset-password`
Update current user password.

**Request Body**
```json
{
  "current_password": "string",
  "new_password": "string"
}
```

---

### `GET /user-info`
Retrieve current user's profile.

**Response**
```json
{
  "id": "string",
  "username": "string",
  "is_admin": true
}
```

---

## 👥 Admin APIs

### `POST /signup` _(Admin Only)_
Create a new user account.

**Request Body**
```json
{
  "username": "string",
  "password": "string",
  "is_admin": true
}
```

### `GET /users` _(Admin Only)_
List all registered users.

**Response**
```json
[
  {
    "id": "string",
    "username": "string",
    "is_admin": true
  },
  {
    "id": "string",
    "username": "string",
    "is_admin": false
  }
]
```

---

### `DELETE /users/{user_id}` _(Admin Only)_
Delete a specific user by username.

**Example:**  
`DELETE /users/123`

---

## 🚨 Error Response Format

All errors follow this structure:

```json
{
  "error": "Error message here"
}
```

Common status codes:
- `200 OK` – Request successful
- `201 Created` – Resource created
- `204 No Content` - User was successfully deleted
- `400 Bad Request` – Invalid input
- `401 Unauthorized` – Invalid credentials
- `403 Forbidden` – Admin-only access
- `404 Not Found` – Resource doesn't exist
- `498 Invalid Token` – Expired or malformed JWT
- `500 Internal Server Error` – Unexpected error

---

## 📌 Notes
- JWT tokens should be passed in the `Authorization` header:  
  `Authorization: Bearer <your_token_here>`
- All endpoints return JSON.

---
