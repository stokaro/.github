<h1 align="center">Stokaro</h1>

<p align="center">
  <strong>Tools for databases, infrastructure and the desktop.</strong><br>
  Command-line tools, terminal interfaces and desktop applications, developed in the open.
</p>

<p align="center">
  <a href="https://github.com/orgs/stokaro/repositories">All projects</a> ·
  <a href="https://ptah.run">Ptah</a> ·
  <a href="https://hiewbie.com">Hiewbie</a> ·
  <a href="https://github.com/go-extras">Go Extras</a>
</p>

Stokaro develops software for managing database changes, operating Kubernetes,
working with archives and inspecting binaries. Start with a project below;
its README links to installation instructions, documentation and current capabilities.

### Find your tool

| Project | What it does | Start here |
| --- | --- | --- |
| **[Ptah](https://github.com/stokaro/ptah)** | Plans and applies database schema changes, runs versioned migrations, and manages persistent inference state. | [Website](https://ptah.run) · [Documentation](https://docs.ptah.run/edge/) |
| **[ArcForge](https://github.com/stokaro/arcforge)** | A Rust archive manager with a desktop workspace and headless CLI for browsing, previewing, extracting and editing supported archives. | [Screenshots](https://github.com/stokaro/arcforge/tree/main/screenshots) · [Format support](https://github.com/stokaro/arcforge/blob/main/docs/formats.md) |
| **[Hiewbie](https://github.com/stokaro/hiewbie)** | A terminal hex editor, disassembler and binary patcher for people who love HIEW, on macOS, Windows, Linux and FreeBSD. | [Website](https://hiewbie.com) · [Compatibility status](https://github.com/stokaro/hiewbie/blob/main/docs/compatibility-status.md) |
| **[Kubernetes Commander](https://github.com/stokaro/kc)** | A two-panel Kubernetes TUI inspired by Midnight Commander: resources, manifests, logs, metrics and cluster operations. | [Installation](https://github.com/stokaro/kc/blob/main/docs/install.md) · [Features](https://github.com/stokaro/kc/blob/main/docs/features.md) |
| **[Unswell](https://github.com/stokaro/unswell)** | A linter for lean English that finds formulaic wording in code and documentation, with explainable offline checks and optional model-assisted review. | [Quick start](https://github.com/stokaro/unswell#quick-start) · [GitHub Action](https://github.com/stokaro/unswell-action) |
| **[Codex ↔ Claude peer relay](https://github.com/stokaro/codex-claude-peer)** | Local messaging between Codex and Claude Code sessions over Unix sockets. | [Setup and requirements](https://github.com/stokaro/codex-claude-peer#try-it) |

### Desktop and terminal

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/stokaro/arcforge">
        <img src="https://raw.githubusercontent.com/stokaro/arcforge/main/screenshots/desktop-workspace/macos-26-layout/light-1280-archive/02-image-inspector.png" width="440" alt="ArcForge on macOS, with an archive file list and an image inspector.">
      </a><br>
      <strong>ArcForge</strong> · Browse archives and preview their contents.
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/stokaro/hiewbie">
        <img src="https://raw.githubusercontent.com/stokaro/hiewbie/main/docs/assets/hiewbie-demo.gif" width="440" alt="Hiewbie navigating executable layouts, disassembling code and patching a temporary binary copy.">
      </a><br>
      <strong>Hiewbie</strong> · Inspect code and edit binaries in the terminal.
    </td>
  </tr>
</table>

### The Ptah ecosystem

Use the CLI directly, automate it in CI, or reconcile database changes through Kubernetes.

| Component | Purpose |
| --- | --- |
| [Ptah](https://github.com/stokaro/ptah) | Schema inspection, comparison, migration planning and execution, with reusable Go packages. |
| [Ptah Operator](https://github.com/stokaro/ptah-operator) | Reconciles PostgreSQL and MySQL schemas and migrations from immutable OCI artifacts. |
| [Ptah Console](https://github.com/stokaro/ptah-console) | Reviews plans, approvals and execution status for Ptah Operator, locally or in a hosted console. |
| [Ptah Action](https://github.com/stokaro/ptah-action) | Migration planning, checks and review feedback in GitHub Actions. |
| [YDB provider](https://github.com/stokaro/ptah-ydb-plugin) | YDB schemas, native objects and migrations through Ptah's provider protocol. |
| [DuckDB provider](https://github.com/stokaro/ptah-duckdb-plugin) | Local DuckDB files and in-memory databases through a separately installed provider. |
| [Spanner provider](https://github.com/stokaro/ptah-spanner-plugin) | Cloud Spanner's PostgreSQL interface through PGAdapter, with best-effort support. |

[Database support](https://docs.ptah.run/edge/databases/support-matrix/) ·
[Operator documentation](https://operator.ptah.run/) ·
[Console documentation](https://github.com/stokaro/ptah-console#install)

### Development status

Ptah is pre-GA, Ptah Operator is an implementation preview, and Unswell is a development alpha.
Hiewbie already edits and disassembles binaries; full HIEW parity and HEM compatibility
remain development goals. ArcForge tracks supported operations by format in its
[capability reference](https://github.com/stokaro/arcforge/blob/main/docs/formats.md).

[Taskline](https://github.com/stokaro/taskline) is a separate project in development:
a native macOS task companion with quick capture and a menu bar list.
It is **source-available**, under its own license; planned AI and source-collection
features are described in its roadmap.

### Get involved

Open an issue in the relevant repository with a reproducible example, propose an
improvement, or contribute code, tests and documentation. Follow that project's
contribution guide and license; they differ across the organization.

For Go libraries and language tooling, explore **[Go Extras](https://github.com/go-extras)**.
