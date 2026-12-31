<div align="center">

# ShardVault

`Large File  ──►  [ Encrypt & Split ]  ──►  Drive 1 · Drive 2 · Drive 3`

**Pool multiple free cloud drives into a single encrypted, RAID-0 striped storage array.**  
*Shipped as one self-contained Go binary with an embedded React UI and native desktop builds.*

[![CI](https://github.com/Sneakyboss221/ShardVault/actions/workflows/ci.yml/badge.svg)](https://github.com/Sneakyboss221/ShardVault/actions/workflows/ci.yml)
[![Go 1.25](https://img.shields.io/badge/Go-1.25-00ADD8?logo=go&logoColor=white)](https://go.dev/)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache--2.0-blue)](LICENSE)
[![Platforms](https://img.shields.io/badge/Platforms-Linux%20%7C%20Windows%2011%20%7C%20Docker-lightgrey)](#quickstart)

</div>

---

## Why ShardVault?

Five free Google Drive accounts give you **75 GB** of total space — trapped in five isolated **15 GB** silos. You can't land a 30 GB archive on any single account, existing poolers often break media seeking when encrypted, demand broad `drive` read-all access, or lock your data behind a fragile local database.

**ShardVault** solves that in one portable Go binary:
- **Automatic RAID-0 block striping** splits files that don't fit on a single drive across multiple accounts.
- **Client-side AES-256-GCM envelope encryption** (64 KiB framing) keeps data unreadable to the provider while preserving instant video/media seeking.
- **Least-privilege `drive.file` scope** ensures ShardVault only ever sees files it created itself.
- **Recoverable by design** with self-describing cryptographic manifests, backup dumpers, and restore-rehearsal tooling.

---

## Screenshots

<p align="center">
  <img src="public/P1.png" width="95%" alt="ShardVault dashboard overview" />
</p>

<p align="center">
  <img src="public/P2.png" width="48%" alt="ShardVault storage pool view" />
  <img src="public/P3.png" width="48%" alt="ShardVault upload and striping view" />
</p>

<p align="center">
  <img src="public/P4.png" width="95%" alt="ShardVault file manager and account details" />
</p>

---

## Core Features

| Area | Details |
|---|---|
| **Cloud RAID-0 Striping** | Splits oversized files into shards striped across multiple connected Google Drive accounts, exposing a single unified pool. |
| **Zero-Knowledge Encryption** | Client-side KDF + AES-256-GCM envelope encryption with **64 KiB framing** for fast random-access streaming and seeking without downloading the whole file. |
| **Constant-Memory Streaming** | Streams multi-gigabyte uploads and downloads under a bounded RAM ceiling. |
| **Least-Privilege OAuth** | Uses PKCE OAuth flows, token family tracking, and Google's narrow `drive.file` scope only. |
| **Dual Database Engine** | Zero-config **SQLite** for personal/desktop use, or **PostgreSQL** for server deployments. |
| **Single-Binary Deployment** | Embedded Vite/React SPA (`//go:embed all:dist`), database migrations, HTTP server, and background workers compiled into one Go binary. |
| **Native Desktop App** | Windowed app via Wails (`cmd/shardvault-desktop`) using the OS native webview (WebKitGTK on Linux, WebView2 on Windows) — no bundled Chromium. |
| **Backup & Recovery** | Self-describing encrypted manifests, backup dumper, recovery CLI (`cmd/shardvault-recover`), and restore-rehearsal checks. |

### How It Compares

| Capability | `rclone` (`union` + `crypt`) | 9drive / DriveConnect | **ShardVault** |
|---|---|---|---|
| Storage pooling | Yes | Yes | **Yes** |
| Large-file striping across drives | No | No | **Yes** |
| Encrypted by default | Opt-in overlay | No | **Yes (Framed Envelope GCM)** |
| Media seeking | High latency | Full download required | **Instant (64 KiB frames)** |
| Index recovery | Lost if local index wiped | Central DB reliant | **Self-describing manifests & rehearsals** |
| Google OAuth scope | Full Drive access | Full Drive access | **`drive.file` only** |
| Footprint | Binary + complex config | MySQL + Node + Compose | **Single binary** |

---

## Architecture

ShardVault runs one unified Go runtime (`internal/app/app.go`) in two modes: headless server (`cmd/shardvault`) or native desktop app (`cmd/shardvault-desktop` via Wails).

- **Ephemeral Desktop Binding:** Desktop mode binds `127.0.0.1:0` to avoid port collisions with local services.
- **Background Workers (`internal/worker/`):** Non-blocking loops handle `quota-sync`, `reclaim-reservations`, `purge-oauth-states`, and `purge-sessions` without blocking file I/O.
- **RFC 8252 Loopback OAuth (`internal/desktopoauth/`):** Opens the user's system browser and captures PKCE authorization codes on an ephemeral local listener — no login forms embedded in webviews.
- **Embedded SPA (`internal/web/`):** Serves the compiled React frontend straight from memory with immutable asset caching.
- **Graceful Shutdown:** Drains HTTP requests, waits for active worker goroutines, and cleanly closes database pools on `SIGINT`/`SIGTERM`.

### Project Structure

```text
ShardVault/
├── cmd/
│   ├── shardvault/            # Headless HTTP server & migrations
│   ├── shardvault-desktop/    # Native Wails desktop application
│   ├── shardvault-livecheck/  # Live connectivity & health probe tool
│   └── shardvault-recover/    # Disaster recovery & manifest reconstruction CLI
├── internal/
│   ├── accounts/              # Google Drive OAuth, PKCE, refresh & app-folder management
│   ├── app/                   # Polymorphic server/desktop application runtime
│   ├── auth/                  # User accounts, password hashing, JWT & session rotation
│   ├── capability/            # Runtime capability negotiation
│   ├── config/                # Typed environment configuration loader
│   ├── crypto/                # KDF, keyfile handling, envelope & 64 KiB streaming GCM
│   ├── db/                    # PostgreSQL & SQLite pools, migrations, sqlc queries & backups
│   ├── desktopoauth/          # Ephemeral loopback OAuth listener
│   ├── files/                 # Striping, upload/download streaming, manifests & recovery
│   ├── httpapi/               # Chi router, handlers & auth middleware
│   ├── router/                # Shard placement & storage reservation engine
│   ├── storage/               # Google Drive & local storage adapters
│   ├── web/                   # Embedded frontend assets (`go:embed`)
│   └── worker/                # Background quota-sync & cleanup workers
├── web/                       # React 18 + Vite + Tailwind + TypeScript frontend
├── third_party/               # Vendored Wails v2.13.0 fork (StartURL support)
├── scripts/                   # Build, release, backup & verification scripts
├── docs/                      # Setup, Docker, OAuth, backup, architecture & security guides
├── compose.yaml               # Production Docker Compose stack
├── compose.dev.yaml           # Local development database stack
├── Dockerfile                 # Multi-stage server, Linux desktop & Windows cross-build targets
└── Makefile                   # Build, test, lint, sqlc & migrate shortcuts
```

---

## Design Tradeoffs

- **Capacity over parity (RAID-0):** Maximizes usable free-tier storage by striping without parity. If a provider suspends one account, files with shards on that account are lost — treat ShardVault as high-capacity pooled storage, not a fault-tolerant backup vault.
- **Privacy over public sharing:** Client-side zero-knowledge encryption intentionally omits public share links.
- **Google Drive first:** Focuses deeply on Google Drive's 15 GB free tier, rate limits, and framed streaming before broadening to additional backends.

---

## Quickstart

### Docker (Recommended — Zero Local Toolchain Needed)

```bash
git clone https://github.com/Sneakyboss221/ShardVault.git
cd ShardVault
cp .env.example .env      # Set your Google OAuth credentials
docker compose up
```

Open <http://localhost:8080>.

> **Important:** Immediately back up **`data/shardvault-setup-info.txt`** to a password manager. It holds the generated master key — lose it and uploaded files become permanently unreadable.

See [docs/SETUP.md](docs/SETUP.md) for creating Google OAuth credentials and [docs/DOCKER.md](docs/DOCKER.md) for volumes and TLS.

### Desktop App (Native Window)

Desktop builds require a **Desktop app** Google OAuth client (separate from the Web client used by the server — see [docs/SETUP.md](docs/SETUP.md)).

**Linux** (built via Docker, no local GTK/WebKit needed):
```bash
docker build --target desktop --output type=local,dest=./bin .
./bin/shardvault-desktop
```

**Windows 11** (cross-compiled via Docker, no MinGW or Windows host needed):
```bash
docker build --target desktop-windows --output type=local,dest=./bin .
.\bin\shardvault-desktop.exe
```

> Windows 11 includes WebView2; Windows 10 users may need to install the [Evergreen WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Unsigned binaries will trigger SmartScreen — always verify checksums first.

**macOS:** Build locally with `make desktop` (cgo + macOS SDK required).

### Running a Standalone Binary

Release binaries do **not** read `.env` directly. Load variables into your shell first:

```bash
# Linux / macOS
set -a && source .env && set +a && ./shardvault
```

```powershell
# Windows PowerShell
Get-Content .env | Where-Object { $_ -match '^\s*[^#\s]' } | ForEach-Object {
    $name, $value = $_ -split '=', 2
    [Environment]::SetEnvironmentVariable($name.Trim(), $value.Trim())
}
.\shardvault.exe
```

---

## Verifying Releases

Every tagged release publishes `SHA256SUMS` and a keyless Sigstore signature:

```bash
sha256sum -c SHA256SUMS

cosign verify-blob \
  --certificate SHA256SUMS.pem \
  --signature SHA256SUMS.sig \
  --certificate-identity-regexp '^https://github.com/Sneakyboss221/ShardVault/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  SHA256SUMS
```

Release builds use `-trimpath` and `-buildvcs=false` for reproducible artifacts (requires an LF checkout — check `.gitattributes`).

---

## Deliberately Out of Scope (v1)

- **Multi-tenancy / shared folders / public share links** — single-owner self-hosted instance.
- **Disconnecting a drive that still holds shards** — blocked to prevent accidental destruction of striped files.
- **Renaming or moving folders** — manifests store folder-path snapshots; deferred to v2 staleness tracking.
- **Scheduled reconcile** — on-demand only (`reconciled_at` tracks last verification).
- **Direct-from-disk parallel shard uploads** — currently streams one shard at a time through the browser.

---

## Documentation

| Guide | Purpose |
|---|---|
| [docs/SETUP.md](docs/SETUP.md) | Prerequisites, OAuth setup (Web & Desktop), first run |
| [docs/DOCKER.md](docs/DOCKER.md) | Docker deployment, volumes, TLS, desktop builds |
| [docs/CONFIGURATION.md](docs/CONFIGURATION.md) | Full environment variable reference |
| [docs/BACKUP.md](docs/BACKUP.md) | Disaster recovery, master key safety, manifest recovery |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Shard routing, encryption format, quota accounting |
| [docs/SECURITY.md](docs/SECURITY.md) | Threat model, zero-knowledge guarantees, OAuth scope isolation |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Exact error strings and fixes |
| [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) | Local development, tests, `sqlc`, and migrations |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Coding standards, linters, and PR workflow |

---

## License

Licensed under the [Apache License 2.0](LICENSE).
