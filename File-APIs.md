## 📁 File APIs

This document outlines the **File-related API endpoints**, request structures, and expected responses. All protected routes require a **JWT token** in the `Authorization` header unless otherwise specified.

* Base URL: `http://<your-domain>:3000/api`

> All endpoints described below are relative to the base URL.

---

### `POST /upload[:public]`

Upload a new file.

**Query Parameters**

* `public` (optional): Use `/upload?public=true` to upload a public file.
* Defaults to `false`.

**Headers**

* `Authorization: Bearer <JWT>`
* `Content-Type: multipart/form-data`

**Form Data**

```http
files=<your_file>
```

Multiple files can be uploaded using the `files` field.

**Response**

* `201 Created` – File(s) uploaded successfully
* `400 Bad Request` – File is required
* `498 Invalid Token` – Expired or malformed JWT
* `500 Internal Server Error` – Server error

---

### `GET /files[:public]`

List/search uploaded files.

**Query Parameters**

* `public` (optional): Use `/files?public=true` to list public files.
* `keyword` (optional): Search files by filename.

**Headers**

* `Authorization: Bearer <JWT>`

**Response Body**

```json
[
  {
    "file_id": "string",
    "filename": "string",
    "size": 12345,
    "uploaded_at": "2025-07-07T12:34:56Z",
    "uploaded_by": "string"
  }
]
```

**Response**

* `200 OK` – Files listed successfully
* `400 Bad Request` – Invalid keyword
* `498 Invalid Token` – Expired or malformed JWT
* `500 Internal Server Error` – Server error

---

### `GET /file/:fileid`

Download a file by ID.

**Example**

```http
GET /file/abc123
```

**Headers**

* `Authorization: Bearer <JWT>`

**Path Parameter**

* `fileid`: ID of the file to download

**Response**

Returns the file as a binary stream.

**Status Codes**

* `200 OK` – File downloaded
* `400 Bad Request` – Invalid file ID
* `404 Not Found` – File not found or access denied
* `498 Invalid Token` – Expired or malformed JWT

---

### `DELETE /file/:fileid`

Delete a file by ID.

**Example**

```http
DELETE /file/abc123
```

**Headers**

* `Authorization: Bearer <JWT>`

**Path Parameter**

* `fileid`: ID of the file to delete

**Response**

* `204 No Content` – File deleted
* `400 Bad Request` – Invalid file ID
* `403 Forbidden` – Access denied
* `404 Not Found` – File not found
* `498 Invalid Token` – Expired or malformed JWT
* `500 Internal Server Error` – Server error

---

# 🔗 File Sharing APIs

The sharing APIs allow an authenticated file owner to create a share link for a file. A share can optionally have:

* An expiration time
* A maximum number of downloads
* Password protection

The generated share URL can then be accessed without a JWT.

---

### `POST /file/:fileid/share`

Create a share link for a file.

**Authentication**

Requires:

```http
Authorization: Bearer <JWT>
```

**Path Parameter**

* `fileid`: ID of the file to share

**Request Body**

```json
{
  "expires_in_hours": 24,
  "max_downloads": 5,
  "password": "optional-password"
}
```

All fields are optional.

* `expires_in_hours`: Number of hours until the share expires. `0` or omitted means no expiration.
* `max_downloads`: Maximum number of downloads. `0` or omitted means unlimited downloads.
* `password`: Optional password required before downloading.

**Example**

```http
POST /file/1/share
Authorization: Bearer <JWT>
Content-Type: application/json
```

```json
{
  "expires_in_hours": 24,
  "max_downloads": 10,
  "password": "my-secret"
}
```

**Response**

```json
{
  "url": "http://<your-domain>:3000/api/s/<token>"
}
```

**Status Codes**

* `201 Created` – Share created successfully
* `400 Bad Request` – Invalid file ID or request body
* `404 Not Found` – File not found or access denied
* `498 Invalid Token` – Expired or malformed JWT
* `500 Internal Server Error` – Server error

---

### `GET /s/:token`

Access the share page.

**Example**

```http
GET /s/abc123
```

No JWT is required.

The endpoint redirects the user to the share UI.

**Response**

* `302 Found` – Redirect to the configured share page
* `400 Bad Request` – Invalid share token

> The redirect destination depends on the server's `USE_DEFAULT_UI` configuration.

---

### `GET /share/:token`

Get information about a shared file.

**Example**

```http
GET /share/abc123
```

No JWT is required.

**Response Body**

```json
{
  "filename": "document.pdf",
  "size": 12345,
  "password_required": true
}
```

**Response**

* `200 OK` – Share information retrieved
* `400 Bad Request` – Invalid share token
* `403 Forbidden` – Maximum downloads reached
* `404 Not Found` – Share or file not found
* `410 Gone` – Share has expired
* `500 Internal Server Error` – Server error

---

### `POST /s/:token`

Download a shared file.

No JWT is required.

**Without Password Protection**

```http
POST /s/abc123
```

**With Password Protection**

```http
POST /s/abc123
Content-Type: application/json
```

```json
{
  "password": "my-secret"
}
```

The download count is incremented when the download is accepted.

**Response**

Returns the shared file as a binary stream.

**Status Codes**

* `200 OK` – File downloaded
* `400 Bad Request` – Invalid token or request body
* `401 Unauthorized` – Invalid password
* `403 Forbidden` – Maximum downloads reached
* `404 Not Found` – Share or file not found
* `410 Gone` – Share has expired
* `500 Internal Server Error` – Server error

---

### `GET /shares`

List the authenticated user's active shares.

**Authentication**

Requires:

```http
Authorization: Bearer <JWT>
```

**Response Body**

```json
[
  {
    "id": 1,
    "file_id": 10,
    "file_name": "document.pdf",
    "size": 12345,
    "expires_at": "2026-08-20 12:00:00",
    "download_count": 2,
    "max_downloads": 5,
    "password_required": true,
    "url": "http://<your-domain>:3000/api/s/abc123"
  }
]
```

Only active shares that have not expired and have not reached their download limit are returned.

**Response**

* `200 OK` – Shares listed successfully
* `498 Invalid Token` – Expired or malformed JWT
* `500 Internal Server Error` – Server error

---

### `DELETE /shares/:id`

Deactivate a share link.

Deactivating a share prevents it from being used again. The underlying file is **not deleted**.

**Authentication**

Requires:

```http
Authorization: Bearer <JWT>
```

**Example**

```http
DELETE /shares/123
```

**Path Parameter**

* `id`: ID of the share to deactivate

**Response**

```json
{
  "message": "Share deactivated"
}
```

**Status Codes**

* `200 OK` – Share deactivated successfully
* `400 Bad Request` – Invalid share ID
* `404 Not Found` – Share not found or does not belong to the current user
* `498 Invalid Token` – Expired or malformed JWT
* `500 Internal Server Error` – Server error

---

## 🚨 Error Response Format

All error responses follow this structure:

```json
{
  "error": "Error message here"
}
```

---

## 📌 Notes

* JWT tokens must be passed in the `Authorization` header for protected endpoints:

  ```http
  Authorization: Bearer <your_token_here>
  ```
* Sharing endpoints under `/s/:token` and `/share/:token` do **not** require a JWT.
* Share tokens act as credentials for accessing the shared file. Keep them private.
* A share can optionally expire after a configured number of hours.
* A share can optionally enforce a maximum number of downloads.
* A share can optionally require a password.
* Deactivating a share does not delete the original file.
* File downloads return binary data rather than JSON.

---

### 💬 Need Help or Found a Bug?

If you're stuck or have questions:

* Check the [**[Discussions](https://github.com/AumSahayata/cloudboxio/discussions)**](https://github.com/AumSahayata/cloudboxio/discussions).
* If not already addressed, feel free to **start a new discussion**.

If you found a bug:

* Open a [**[GitHub Issue](https://github.com/AumSahayata/cloudboxio/issues)**](https://github.com/AumSahayata/cloudboxio/issues) with steps to reproduce.

> 💡 Use **Discussions** for help, ideas, or feature suggestions.
> 🐞 Use **Issues** for bugs or technical problems.