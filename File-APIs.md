## 📁 File APIs

This document outlines the **File-related API endpoints**, request structures, and expected responses. All protected routes require a **JWT token** in the `Authorization` header unless otherwise specified.

- Base Url: `http://<your-domain>:3000/api`

> All endpoints described below are relative to the base URL.  
> For example, the full URL for the login API is:
>
> ```
> POST http://<your-domain>:3000/api/login
> ```


---

### `POST /upload[:shared]`
Upload a new file.

**Query Parameters**
- :shared (optional): Use `/upload?shared=true` to upload a shared/public file.

**Headers**
- `Authorization: Bearer <JWT>`
- `Content-Type: multipart/form-data`

**Form Data**
```http
file=<your_file>
```

**Response**
- `201 Created` – File uploaded successfully
- `400 Bad Request` – No file provided
- `498 Invalid Token` – Expired or malformed JWT
- `500 Internal Server Error` – Server error

---

### `GET /files[:keyword][:shared]`
List/Search uploaded files.

**Query Parameters**
- :shared (optional): Use `/files?keyword=""?shared=true` to list publicly shared files.

**Headers**
- `Authorization: Bearer <JWT>`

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
- `200 OK` – Files listed successfully
- `498 Invalid Token` – Expired or malformed JWT
- `500 Internal Server Error` – Server error

---

### `GET /file/:fileid`
Download a file by ID.

**Example**
```
GET /file/abc123
```

**Headers**
- `Authorization: Bearer <JWT>`

**Path Parameter**
- `fileid`: ID of the file to download

**Response**
- Returns file as binary stream

**Status Codes**
- `200 OK` – File downloaded
- `400 Bad Request` – Invalid file ID
- `404 Not Found` – File not found
- `498 Invalid Token` – Expired or malformed JWT

---

### `DELETE /file/:fileid`
Delete a file by ID.

**Example**
```
DELETE /file/abc123
```

**Headers**
- `Authorization: Bearer <JWT>`

**Path Parameter**
- `fileid`: ID of the file to delete

**Response**
- `204 No Content` – File deleted
- `400 Bad Request` – Invalid file ID
- `404 Not Found` – File not found
- `498 Invalid Token` – Expired or malformed JWT
- `500 Internal Server Error` – Server error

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
- JWT tokens must be passed in the `Authorization` header:
  ```
  Authorization: Bearer <your_token_here>
  ```
- All endpoints return JSON unless otherwise noted (e.g. file downloads).

---

### 💬 Need Help or Found a Bug?

If you're stuck or have questions:
- Check the [**Discussions**](https://github.com/AumSahayata/cloudboxio/discussions).
- If not already addressed, feel free to **start a new discussion**.

If you found a bug:
- Open a [**GitHub Issue**](https://github.com/AumSahayata/cloudboxio/issues) with steps to reproduce.

> 💡 Use **Discussions** for help, ideas, or feature suggestions.  
> 🐞 Use **Issues** for bugs or technical problems.
