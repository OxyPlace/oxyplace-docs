# 0009 — Persistence and world scripting

- **Status:** Proposed
- **Date:** 2026-12-17

## Decision
- **Persistence:**
  - All database access goes through `sqlx`.
  - The universe server uses PostgreSQL.
  - World servers use **SQLite by default**, so a world is one binary and one file, and can switch to PostgreSQL for large deployments.
- **Scripting:**
  - Declarative actions cover common cases without any code.
  - Advanced behaviour uses **WASM modules** run by `wasmtime` on the world server. Each module has CPU and memory quotas and only the host API it is explicitly given.
  - Scripts can be written in any language that compiles to WASM, such as Rust or AssemblyScript.

## Consequences
- Self-hosting a world is easy, and scripts cannot harm the host.
- The host API for scripts must be versioned together with the protocol.
