# 0004 — QUIC + WebTransport networking, Protobuf messages

- **Status:** Proposed
- **Date:** 2026-12-17

## Context
Native and browser clients must talk to the same world servers. The traffic mixes reliable messages (chat, building) with unreliable, high-rate ones (avatar positions). Bots in several languages must be able to speak the protocol.

## Decision
- **Transport:**
  - Native clients and bots use QUIC through `quinn`.
  - Browsers use **WebTransport**, which is HTTP/3 over QUIC; the server side uses `wtransport`.
  - In both cases, reliable data goes over streams and positions over datagrams.
- **Messages:** **Protobuf** schemas in `oxyplace-protocol`, generated with `prost` for Rust and with standard tooling for Python and TypeScript.
- **Authority:** the world server is authoritative. Clients send intents, and the server validates them and broadcasts the result per cell.
- **Fallback:** WebSocket, only if WebTransport is unavailable in a target browser.

## Alternatives considered
- **WebSocket only**: simple, but runs over TCP only, so a lost packet delays everything behind it (head-of-line blocking).
- **WebRTC data channels**: work on the web, but their peer-to-peer signalling is heavy for client-server use.
- **A custom binary format or bincode**: compact, but hard to use from languages other than Rust.

## Consequences
- One protocol for clients and bots, with first-class multiplexing and encryption (TLS 1.3).
- WebTransport needs a valid TLS certificate. The self-hosting documentation must make that easy, for example with ACME or self-signed certificates for development.
