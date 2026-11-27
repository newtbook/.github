<div align="center">
  <a href="https://newtbook.github.io">
    <img src="https://raw.githubusercontent.com/newtbook/.github/main/profile/assets/newtbook-logo.svg" alt="Newtbook Mascot Logo" width="130" />
  </a>

  <h1>Newtbook</h1>

  <p>
    <strong>Your thoughts, in pure Markdown. Everywhere you run it.</strong><br />
    An offline-first, browser-native Markdown notebook featuring Obsidian-compatible Live Preview, native Git sync, client-side diagrams, and Model Context Protocol (MCP) AI integration — packaged in a single lightweight binary.
  </p>

  <p>
    <a href="https://newtbook.github.io"><strong>🌐 Website</strong></a> ·
    <a href="https://newtbook.github.io/docs/"><strong>📖 Documentation</strong></a> ·
    <a href="https://newtbook.github.io/docs/diagrams/"><strong>📊 Native Diagrams</strong></a> ·
    <a href="https://newtbook.github.io/docs/plugins/"><strong>🧩 Plugin Guide</strong></a>
  </p>
</div>

---

<p align="center">
  <a href="https://newtbook.github.io">
    <img src="https://raw.githubusercontent.com/newtbook/newtbook.github.io/main/src/assets/screenshots/screen-dashboard.png" alt="Newtbook Live Preview Editor" width="860" />
  </a>
</p>

## Why Newtbook?

- **🔒 100% Offline-First & Zero Cloud Lock-In** — Notes live as plain `.md` files on your disk with zero remote CDN scripts, telemetry, or vendor databases.
- **✍️ Obsidian-Compatible Live Preview** — Fluid CodeMirror 6 + Svelte 5 editor supporting `[[Wikilinks]]`, interactive task lists, snug syntax-colored code blocks, and structured YAML frontmatter while keeping `.obsidian/` untouched.
- **🌿 Built-In Git Sync** — Native `git2` integration with background fast-forward pulls, one-click commit & push, mobile sync status, and a two-pane merge conflict resolver.
- **📐 Client-Side Diagrams & Whiteboards** — Render **Mermaid**, **Graphviz DOT** (WASM), **Chart.js** (YAML/JSON), and interactive **Excalidraw** whiteboards 100% inside your browser.
- **🤖 Native AI via MCP** — Built-in Model Context Protocol (`/mcp`) server lets Claude Desktop, Cursor, and local AI agents read, search, and update your vaults safely.
- **🧩 Full-Stack Plugins** — Extend the editor with custom codeblock renderers and custom views alongside scheduled server-side background workers.
- **⚡ Single Binary or Container** — Rust (`Axum` + `Tokio` + `rust-embed`) serves the entire compiled web app from a single standalone executable or Docker image. Access securely from phone or tablet over Tailscale / WireGuard.

---

## Quickstart

### Docker Compose

```yaml
services:
  newtbook:
    image: ghcr.io/newtbook/newtbook:latest
    container_name: newtbook
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - ./notebooks:/data/notebooks
      - ./config:/data/config
    environment:
      - RUST_LOG=info
```

```bash
docker compose up -d
```

Then open **`http://localhost:8080`** in any desktop or mobile browser.

---

## Organization Repositories

| Repository | Description |
| :--- | :--- |
| [**`newtbook/newtbook`**](https://github.com/newtbook/newtbook) | Core Rust backend, embedded Svelte 5 live-preview frontend, Git sync engine, and MCP server |
| [**`newtbook/newtbook.github.io`**](https://github.com/newtbook/newtbook.github.io) | Official website & documentation published at [newtbook.github.io](https://newtbook.github.io) |
| [**`newtbook/.github`**](https://github.com/newtbook/.github) | Organization profile README and community configuration |

---

<p align="center">
  <sub>Open Source under the MIT License • <a href="https://newtbook.github.io">newtbook.github.io</a></sub>
</p>
