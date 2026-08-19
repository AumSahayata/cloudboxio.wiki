## 🏗️ Setup Guide

This guide will help you set up **CloudBoxIO** on your system using a prebuilt release, Docker, or by building from source. The instructions work for Windows, macOS, and Linux.

---

### 🔹 Option 1: Using Prebuilt Releases

1. Download the binary from the [[latest release](https://github.com/AumSahayata/cloudboxio/releases)](https://github.com/AumSahayata/cloudboxio/releases).
2. Move the binary into a new **empty folder** — it will auto-generate the required files on first run.
3. Run the binary once to initialize configuration files.
4. Modify the `.env` file as needed for your environment.
5. Complete the admin setup by resetting the default admin password via the API.

> ⚠️ On Unix-based systems, you may need to give the binary execute permission:

```bash
chmod +x cloudboxio
```

---

### 🔹 Option 2: Using Docker

Docker allows you to run CloudBoxIO without installing Go or configuring the application dependencies manually.

#### Prerequisites

Install [[Docker](https://docs.docker.com/get-docker/)](https://docs.docker.com/get-docker/) and make sure Docker is running.

#### Using Docker Compose

Clone the repository:

```bash
git clone https://github.com/AumSahayata/cloudboxio.git
```

Navigate into the project directory:

```bash
cd cloudboxio
```

Build and start CloudBoxIO:

```bash
docker compose up -d --build
```

CloudBoxIO will be available at:

```text
http://localhost:3000
```

The Compose configuration creates a persistent Docker volume named `cloudboxio_data` that stores the application's:

* Database
* Uploaded files
* Logs
* `.env` configuration

This means the application data persists when the container is stopped or recreated.

#### Check the Container

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f
```

#### Stop CloudBoxIO

```bash
docker compose down
```

Stopping the container does **not** remove the persistent `cloudboxio_data` volume.

To stop the application and remove its persistent data:

```bash
docker compose down -v
```

> ⚠️ `docker compose down -v` permanently removes the Docker volume containing your CloudBoxIO data. Use this only if you intentionally want to delete the application's stored data.

#### Configuration

CloudBoxIO generates its `.env` configuration inside the persistent `/data` directory on first startup.

The Docker Compose configuration also supports optional environment variable overrides, for example:

```yaml
environment:
  PORT: "3000"
  JWT_EXPIRY_HOURS: "24"
  MAX_UPLOAD_SIZE_MB: "100"
```

Add these under the `cloudboxio` service in `docker-compose.yml` if you need to override the application's defaults.

> 💡 The included `docker-compose.yml` is the recommended way to run CloudBoxIO with Docker because it automatically builds the image, exposes port `3000`, creates persistent storage, and restarts the container automatically after failures or host reboots.

---

### 🔹 Option 3: Building from Source

1. Clone the repository:

```bash
git clone https://github.com/AumSahayata/cloudboxio.git
```

2. Navigate into the project directory:

```bash
cd cloudboxio
```

3. Download the Go dependencies:

```bash
go mod download
```

4. Build the application:

```bash
go build .
```

5. Run the compiled binary and continue setup as described in [[Using Prebuilt Releases](https://github.com/AumSahayata/cloudboxio/wiki/Setup-Guide/_edit#-option-1-using-prebuilt-releases)](#-option-1-using-prebuilt-releases).

---

### 🔹 Option 4: Setting Up a Development Environment

1. Install [[Go](https://golang.org/doc/install)](https://golang.org/doc/install) (**version 1.24 or higher**).

2. Clone the repository:

```bash
git clone https://github.com/AumSahayata/cloudboxio.git
```

3. Navigate into the project directory:

```bash
cd cloudboxio
```

4. Download Go module dependencies:

```bash
go mod download
```

5. Run the server:

```bash
go run main.go
```

6. You're now ready to begin development!

---

### 📝 Notes

* Ensure `GOPATH` and `GOROOT` are set properly if you’re working in a custom Go environment.
* On Windows, you can run the binary directly by double-clicking or using `cmd`/`PowerShell`.
* On Unix systems, use `./cloudboxio` after setting executable permissions.
* If using Docker, make sure the required ports, environment variables, and persistent storage volumes are configured appropriately.
* For development, using Docker is optional; you can run the application directly with Go.

---

### 💬 Need Help or Found a Bug?

If you get stuck or have questions:

* Check out the [**[Discussions](https://github.com/AumSahayata/cloudboxio/discussions)**](https://github.com/AumSahayata/cloudboxio/discussions) tab first — your question might already be answered.
* If it’s not, feel free to **start a new discussion**.

If you’ve found a bug:

* Please open a [**[GitHub Issue](https://github.com/AumSahayata/cloudboxio/issues)**](https://github.com/AumSahayata/cloudboxio/issues) with steps to reproduce.

> 💡 Use **Discussions** for help, ideas, or feature suggestions.
> 🐞 Use **Issues** for bugs and technical problems.