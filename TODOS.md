# Ku-mon — TODOS

Status convention: `- [ ]` todo · `- [x]` done. Update in the same PR as the work.

## Phase 0 — Foundation
- [ ] Scaffold cargo workspace (kumon-core, kumon-tui, kumon bin) with dep-rule lint
- [ ] AGENTS.md (architecture rules, commands, conventions, release ladder)
- [ ] CI: fmt + clippy -D warnings + test
- [ ] Empty TUI shell launches (`kumon tui`)

## Phase 1 — Domain & Ports
- [ ] Domain types: Connection, SslPolicy, Catalog, Table, Column, Cell, Page, Dialect
- [ ] Ports: DataSourceDriver, Session, DialectProfile, SecretStore, ProfileRepository
- [ ] Capabilities flags (sql, cancel_query, server_side_page, catalog_kind, ssl_modes)
- [ ] Fake in-memory driver + fake secret store for tests/TUI dev
- [ ] Use cases: Connect, BrowseCatalog, FetchPage, ExecuteQuery, Cancel (against fakes)

## Phase 2 — Postgres Adapter & Connections
- [ ] kumon-postgres adapter (plain TCP, no TLS) passing contract test suite
- [ ] Adapter contract test suite (shared, runs all current + future drivers)
- [ ] Profile repository (TOML) + Keychain secret store
- [ ] Connection form TUI (5 fields) + Test Connection (DNS → TCP → auth)
- [ ] Connection pool + lifecycle management

## Phase 3 — Catalog Browser
- [ ] Sidebar tree: databases → schemas → tables/views/materialized views
- [ ] Table detail panel: columns, indexes, row estimate, DDL preview

## Phase 4 — Table Viewer
- [ ] Data grid with keyset pagination (ctid fallback)
- [ ] Sort by column, WHERE filter box
- [ ] Typed cell rendering (NULL, binary, JSON)

## Phase 5 — Query Editor
- [ ] Multi-line editor with SQL highlighting (DialectProfile)
- [ ] Async execution, Ctrl-Enter (selection or buffer), results tabs
- [ ] Query cancel (pg_cancel_backend)
- [ ] Error pane with position marker
- [ ] Query history (500, searchable)

## Phase 6 — v1.0 Polish & Release
- [ ] Command palette, light/dark themes
- [ ] CSV export (grid + results)
- [ ] --url one-shot connect
- [ ] Packaging: macOS aarch64/x86, Linux
- [ ] **v1.0 release**

## Phase 7 — v1.5: GUI + MySQL/SQLite
- [ ] kumon-gui (GPUI + gpui-component: DataTable, editor, dock) over existing ports
- [ ] kumon-mysql adapter + dialect profile
- [ ] kumon-sqlite adapter (client-side paging) + dialect profile
- [ ] **v1.5 release**

## Phase 8 — v2: SSH, SSL, Redis
- [ ] kumon-ssh (russh tunnel: key/password/agent, jump host)
- [ ] kumon-tls (rustls: verify-full, CA + client certs)
- [ ] Capability flips + connection form SSL/SSH sections
- [ ] kumon-redis adapter: keyspace browser (SCAN), value viewers, TTL, console
- [ ] **v2 release**
