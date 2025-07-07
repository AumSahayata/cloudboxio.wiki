## 🏗️ Setup Guide

This guide will help you set up **CloudBoxIO** on your system using either a prebuilt release or building from source. The instructions work for Windows, macOS, and Linux.

---

### 🔹 Option 1: Using Prebuilt Releases

1. Download the binary from the [latest release](https://github.com/AumSahayata/cloudboxio/releases).
2. Move the binary into a new **empty folder** — it will auto-generate the required files on first run.
3. Run the binary once to initialize configuration files.
4. Modify the `.env` file as needed for your environment.
5. Complete the admin setup by resetting the default admin password via the API.

> ⚠️ On Unix-based systems, you may need to give the binary execute permission:
> ```bash
> chmod +x cloudboxio
> ```

---

### 🔹 Option 2: Building from Source

1. Clone the repository:
    ```bash
    git clone https://github.com/yourusername/cloudboxio.git
    ```

2. Navigate into the project directory:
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

5. Run the compiled binary and continue setup as described in [Using Prebuilt Releases](#-option-1-using-prebuilt-releases).

---

### 🔹 Setting Up a Development Environment

1. Install [Go](https://golang.org/doc/install) (**version 1.24 or higher**).
2. Clone the repository:
    ```bash
    git clone https://github.com/yourusername/cloudboxio.git
    ```

3. Navigate into the project directory:
    ```bash
    cd cloudboxio
    ```

4. Install Go module dependencies:
    ```bash
    go mod tidy
    ```

5. Run the server:
   ```bash
   go run main.go
   ```

6. You're now ready to begin development!

---

### 📝 Notes
- Ensure `GOPATH` and `GOROOT` are set properly if you’re working in a custom Go environment.
- On Windows, you can run the binary directly by double-clicking or using `cmd`/`PowerShell`.
- On Unix systems, use `./cloudboxio` after setting executable permissions.

---

### 💬 Need Help or Found a Bug?

If you get stuck or have questions:
- Check out the [**Discussions**](https://github.com/AumSahayata/cloudboxio/discussions) tab first — your question might already be answered.
- If it’s not, feel free to **start a new discussion**.

If you’ve found a bug:
- Please open a [**GitHub Issue**](https://github.com/AumSahayata/cloudboxio/issues) with steps to reproduce.

> 💡 Use **Discussions** for help, ideas, or feature suggestions.  
> 🐞 Use **Issues** for bugs or technical problems.
