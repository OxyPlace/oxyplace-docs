# 0001 — Rust as the core language

- **Status:** Accepted
- **Date:** 2026-12-17

## Context
Oxyplace needs a client, two kinds of servers, a bot SDK and a shared protocol. All of them must run on Linux, Windows and macOS, and the client must also run in a browser.

## Decision
Write the client, the servers, the SDK and the protocol implementation in **Rust**. Shared logic lives in common crates (`oxyplace-core`, `oxyplace-protocol`) that every component uses.

## Alternatives considered
- **C++**: mature engines are available, but it is less safe, its build and packaging are heavier, and its WASM story is weaker.
- **C# / Godot**: very productive, but its web export and its server-side story fit our multi-component architecture less well.
- **TypeScript everywhere**: excellent on the web, but weaker for performant native clients and servers.

## Consequences
- One language and type-safe shared code from server to client. The same crates compile to `wasm32`.
- The contributor pool is smaller than for C# or JavaScript. Good documentation and clear first issues will help.
- Bindings (PyO3, wasm-bindgen / napi) open the SDK to Python and TypeScript developers.
