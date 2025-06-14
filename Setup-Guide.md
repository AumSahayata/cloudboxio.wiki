# Setup CloudBoxIO on Your System

## Setup for Windows

### 🔹 Using Releases (Windows)

1. Download the `.exe` file from the [latest release](https://github.com/AumSahayata/cloudboxio/releases).
2. Move the `.exe` file into a new **empty folder** — it will auto-generate the required files.
3. After the first run, you can modify the configuration in the `.env` file.
4. Complete the admin setup by resetting the password.

---

### 🔹 Using the Repository

1. Clone the repository:

    ```bash
    git clone https://github.com/yourusername/cloudboxio.git
    ```

2. Move into the repository directory:

    ```bash
    cd cloudboxio
    ```

3. Install dependencies:

    ```bash
    go mod tidy
    ```

4. Build the application:

    ```bash
    go build .
    ```

5. Now you can proceed as described in [Using Releases (Windows)](#-using-releases-windows).

---

### 🔹 Setting Up a Development Environment

1. Install [Go](https://golang.org/doc/install) (version 1.24 or higher).
2. Clone the repository:

    ```bash
    git clone https://github.com/yourusername/cloudboxio.git
    ```

3. Move into the repository:

    ```bash
    cd cloudboxio
    ```

4. Install dependencies:

    ```bash
    go mod tidy
    ```

5. You're now ready to begin developing!
