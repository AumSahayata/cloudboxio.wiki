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

Docker provides an isolated environment and avoids the need to install Go or configure the application dependencies manually.

#### Prerequisites

Install [[Docker](https://docs.docker.com/get-docker/)](https://docs.docker.com/get-docker/) and make sure Docker is running.

#### Using the Docker Image

Pull the latest CloudBoxIO image:

```bash
docker pull <your-docker-image>
```

Run the container:

```bash
docker run -d \
  --name cloudboxio \
  -p 3000:3000 \
  <your-docker-image>
```

CloudBoxIO will then be available at:

```text
http://localhost:3000
```

#### Using Docker Compose

If the repository provides a `docker-compose.yml` / `compose.yml`, you can start CloudBoxIO with:

```bash
docker compose up -d
```

To stop it:

```bash
docker compose down
```

> ⚠️ Replace the Docker image name and any required volume/environment configuration above with the values used by the project's actual Docker configuration.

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