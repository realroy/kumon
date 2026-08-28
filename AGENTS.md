# Ku-mon — Agent & Contributor Guide

## Purpose

Ku-mon is a DataGrip-style database IDE with **simplexity**: one small surface,
deep capability underneath. Rust, with a Ratatui TUI and a GPUI GUI (v1.5),
sharing a single clean-architecture core.

## Release Ladder

| Version | Ships |
|---|---|
| **v1.0** | Local Postgres (plain TCP, no TLS/tunnel) · catalog browser · table viewer · query editor · TUI |
| **v1.5** | GUI (GPUI) · MySQL adapter · SQLite adapter |
| **v2** | SSH tunnel · SSL/TLS · Redis adapter |

SSH and SSL are deliberately deferred to v2. Do **not** add `russh` or `rustls`
to the v1 lockfile.

## Architecture: Clean Architecture / Hexagonal

Dependencies point **inward only**. UIs know use cases; use cases know ports;
adapters implement ports. The bin crate is the only composition root that knows
concrete types.

```
Presentation  kumon-tui (Ratatui) · kumon-gui (GPUI, v1.5)
Application    kumon-core::usecases — connect, browse, page, run, cancel, export
Domain         kumon-core::domain — pure types, no IO, no async runtime
Ports          kumon-core::ports — traits: DataSourceDriver, Session,
               DialectProfile, SecretStore, ProfileRepository, TunnelTransport
Adapters       kumon-postgres/mysql/sqlite/redis · kumon-secret · kumon-profiles
               · kumon-ssh (v2) · kumon-tls (v2)
Infra          composited in the kumon bin crate
```

### Crate layout

```
kumon/crates/
├── kumon-core/          # domain + ports + usecases
├── adapters/
│   ├── kumon-postgres/  # v1.0
│   ├── kumon-mysql/     # v1.5
│   ├── kumon-sqlite/    # v1.5
│   └── kumon-redis/     # v2
├── infra/
│   ├── kumon-secret/    # keyring (+ plaintext fallback for tests)
│   ├── kumon-profiles/  # TOML profile repository
│   ├── kumon-ssh/       # v2 (russh)
│   └── kumon-tls/       # v2 (rustls)
├── kumon-tui/
├── kumon-gui/           # v1.5
└── kumon/               # bin: DI wiring, clap CLI
```

### Rules

- **kumon-core::domain** must not import `tokio`, `russh`, `keyring`, or any
  IO crate. All IO goes behind ports.
- **kumon-tui** and **kumon-gui** must not depend on adapter crates — traits only.
- New engine checklist: implement `DataSourceDriver` + `Session` + `DialectProfile`,
  register `Capabilities`, add the shared contract-test suite. UI is untouched.
- Enforce the dependency rule (clippy / cargo-deny). CI fails on violation.

### Key port shapes

```rust
pub struct Capabilities {
    pub sql: bool,                // pg/mysql/sqlite true, redis false
    pub cancel_query: bool,
    pub server_side_page: bool,   // sqlite false -> core-side paging fallback
    pub catalog_kind: CatalogKind,// Tables | Keyspace
    pub dialect: Dialect,
    pub ssl_modes: SslSupport,    // None in v1
}

pub trait DataSourceDriver: Send + Sync {
    fn capabilities(&self) -> &Capabilities;
    async fn connect(&self, ctx: &ConnectionContext) -> Result<Box<dyn Session>, DriverError>;
}

pub trait Session: Send {
    async fn list_namespaces(&self) -> ...;
    async fn list_objects(&self, ns) -> ...;
    async fn describe(&self, obj) -> ...;
    async fn page_data(&self, obj, PageReq) -> Page;
    async fn execute(&self, stmt: &str) -> ...;
    async fn cancel(&self) -> ...; // default: NotSupported
}
```

SSH and SSL are *transport middleware*, not driver logic, expressed via
`TunnelTransport` and `SslPolicy` in `ConnectionContext`. Types are defined in
Phase 1 (capabilities default to `None`), so v2 is purely additive.

## Commands

```
cargo build
cargo test                          # unit + contract tests against fake driver
cargo test --features integration   # needs Docker / testcontainers
cargo clippy -- -D warnings
cargo fmt --check
```

## Conventions

- Errors via `thiserror`; no `unwrap()` outside tests.
- Pagination: keyset only (`WHERE key > last ORDER BY key`); fallback to `ctid`
  when no PK. Never `LIMIT/OFFSET` for large data.
- Secrets are never logged or printed. Stored via `SecretStore` (Keychain in
  production, plaintext file only in tests).
- Async: `tokio` throughout, shared across all layers.
- Definition of done: fmt + clippy clean, tests pass, no TODOs without issues.

## TODOS.md

See `TODOS.md`. Check off items in the same commit as the work; a phase is done
only when every item under it is `[x]`.
