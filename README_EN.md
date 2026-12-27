# Horizon IDE

**Horizon IDE** is a lightweight, native desktop IDE (Tauri v2 + Rust + React/TypeScript + Bun) designed to combat disconnection and starting paralysis in personal projects through micro-missions and progression inspired by *Horizon Zero Dawn* ("The Focus", GAIA, Cauldrons, Tallnecks, Shards, Hunting Grounds, and Coils).

## Main Features (v0.5.0)

- **Data Vault (PostgreSQL, MariaDB/MySQL, and SQLite — 3A/3B/3C complete)**: Dedicated view in the top navigation bar featuring a local/global connection manager, **one-click auto-detection** of Docker containers and `.sqlite`/`.db` files, a **transactional inline-editable data grid** (`+ Row`, double-click, `NULL`/`AUTO`, deletion, SQL preview, and automatic rollback), a **visual DDL designer** (`CREATE`/`ALTER`/`DROP TABLE`, columns, FKs, and indexes with multi-dialect preview), an **SVG ER diagram** with zoom and relationship filtering, a **Monaco SQL console** (`Ctrl+Enter`) with query history and native **CSV/JSON** export.

- **Container Cauldron (Docker)**: Dedicated view in the top navigation bar featuring Docker Compose auto-detection (`up`, `build`, `restart`, `down`), a project-filtered or global container list with CPU/RAM metrics, logs, an interactive PTY shell (`docker exec`), quick-start templates (PostgreSQL, MariaDB, Redis, Nginx Rootless), **`docker scout` analysis** (plus a local hardened-tag advisor when the plugin is not installed), and **Rootless / non-root mode by default**, with UID/GID adapted to each engine.

- **Campfire (Anti-Inertia Ritual)**: A straightforward GAIA overview, a `<3 min` quick-start, a single **Continue Mission** button, **Save to Campfire (Git Diff)** with checkbox-based file selection, a Monaco `<DiffEditor>` viewer (Side-by-Side / Unified), per-file discard, and an editable commit message. Also supports **Export / Import** of campaigns or complete backups between machines.

- **Folder Explorer and Automatic Directory Creation**: When creating a campaign, you can browse folders visually or enter a new path (Horizon will create it automatically).

- **The Focus Cockpit**:
  - **Focus Filter** (mission-focused file list) + **Full Pulse (`Alt+F`)**, featuring a **VS Code-style hierarchical tree view** (empty folders, collapse all, filtering, and full CRUD operations: create files/folders, rename, and delete).
  - **Global Search (`Ctrl+Shift+F`)** with **Find and Replace** (case sensitivity, whole-word matching, Regex, include/exclude filters, direct navigation to line/column, and single, per-file, or global replacement).
  - **Offline Monaco Editor** with themes synchronized to your Focus Coil (`Ctrl+S` saves and runs passive checks), plus quick access to **Git Diff**.
  - **External LSP Bridge** (`src-tauri/src/lsp.rs`) using stdio JSON-RPC for diagnostics, *hover*, and autocompletion in **Rust** (`rust-analyzer`), **Python** (`basedpyright-langserver` / `pyright-langserver` / `pylsp`), **Go** (`gopls`), and **C/C++** (`clangd`), in addition to native TypeScript/JavaScript/JSON/CSS/HTML support.
  - **Integrated PTY Terminal** running directly from the project root.
  - **Optional Hunting Grounds**: Non-punitive sprint timer with *Blazing Sun* (Gold), *Half Sun* (Silver), and *Full Sun* (Bronze) medals.
  - **Focus Oracle** (Hint / Example / Solution) and **Micro-Pulse** support when you're stuck.

- **Multi-Provider AI Support (Focus Settings)**: Independent configuration for **Gemini**, **OpenRouter**, **Anthropic**, and **local Ollama** (including model auto-detection and connection testing).

- **GAIA Map and Mission Editor**: Holographic graph with fog of war, Tallnecks, an evolving GAIA Core, infinite chapter-based expansion, and a full victory-condition editor (`file_exists`, `file_contains` + regex, `command_passes`, `gaia_diff_review`).

- **Skill Trees**: 3 branches (*Seeker*, *Forger*, *Hunter*) with 9 actual perks.

- **Codex and Focus Coils**: Historical record of Datapoints, Hunting Grounds records, detection of installed LSP servers, and 4 unlockable tribal Coils (*Ancestral Focus*, *Carja Sun*, *Banuk Frost*, *Tenakth Jungle*).

## Download

Download the latest version from the [Releases](../../releases/latest) section and choose the package for your operating system:

| Operating System | Package |
|---|---|
| Windows | `.exe` or `.msi` |
| macOS | Not supported yet |
| Linux | `.AppImage`, `.deb`, or `.rpm` |

## Installation

1. Download the package for your operating system.
2. Open it and follow the installation instructions.
3. Launch Horizon IDE and open your project.

On Linux, if you're using an `.AppImage`, you must first make it executable:

```bash
chmod +x FILENAME.AppImage
```

## Bug Reports

Found a bug? [Create an Issue](../../issues/new) in this repository. Before doing so, check whether [it has already been reported](../../issues).

Please include the following information:

- **Horizon IDE version**
- **Operating system** and version
- **Steps** to reproduce the issue
- **Expected behavior** and **actual behavior**
- **Screenshots** or videos, if helpful

Issues are publicly visible to others. Do not include passwords, API keys, or private source code.

## License

Horizon IDE is proprietary software; it is not open source.

© 2026 Horizon IDE. All rights reserved.
