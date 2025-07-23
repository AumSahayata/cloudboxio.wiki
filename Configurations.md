## ⚙️ Configuration via `.env` File

CloudBoxIO uses a `.env` file to manage its configuration.  
This file is **automatically generated** on the first run if it does not already exist.

You can modify the `.env` file to customize port settings, file storage, logging, rate limits, and more.

---

## 📄 Sample `.env` File

```env
PORT=3000
LOG_TO_CONSOLE=true
LOG_FILE_OPS=true
USE_DEFAULT_UI=true
FILES_DIR=uploads/
SHARED_DIR=shared/
ENABLE_RATE_LIMIT=true
MAX_UPLOAD_SIZE_MB=100
RATE_LIMIT_MAX=30
RATE_LIMIT_EXPIRATION_SECOND=30
JWT_SECRET=<JWT Secret>
```

---

## 🔍 Configuration Reference

| Variable                        | Description                                                              | Default / Required  |
|---------------------------------|------------------------------------------------------------------------- |---------------------|
| `PORT`                          | Port number the server runs on                                           | `3000` (default)    |
| `LOG_TO_CONSOLE`                | Output logs to console (`true` or `false`)                               | `true`              |
| `LOG_FILE_OPS`                  | Log file uploads and deletions                                           | `true`              |
| `USE_DEFAULT_UI`                | Serve the built-in frontend interface                                    | `true`              |
| `FILES_DIR`                     | Path to store user-uploaded files                                        | `uploads/`          |
| `SHARED_DIR`                    | Subdirectory inside `FILES_DIR` used for shared/public files             | `shared/`           |
| `ENABLE_RATE_LIMIT`             | Enable rate limiting                                                     | `true`              |
| `MAX_UPLOAD_SIZE_MB`            | Maximum allowed upload file size in MB                                   | `100`               |
| `RATE_LIMIT_MAX`                | Max number of requests per rate limit window                             | `30`                |
| `RATE_LIMIT_EXPIRATION_SECOND`  | Rate limit window duration in seconds                                    | `30`                |
| `JWT_SECRET`                    | Secret used to sign JWTs (**keep this secret and secure!**)              | **Required**        |

---

## ⚠️ Notes

- The `.env` file must be placed in the **root directory** of the project.
- The application must be **restarted** for any changes to take effect.
- Never commit your `.env` file to version control if it contains secrets.

---

## 💬 Need Help?

- For configuration questions, check the [**Discussions**](https://github.com/AumSahayata/cloudboxio/discussions).
- To report config-related bugs, open an [**Issue**](https://github.com/AumSahayata/cloudboxio/issues).
