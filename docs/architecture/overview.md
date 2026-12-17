# Architecture overview

## Components

```
                 ┌──────────────────────┐
                 │   Universe server    │  identity, world directory,
                 │  (oxyplace-universe) │  access tokens
                 └─────────▲────────────┘
            register/heartbeat │        ▲ login, list worlds, get token
                               │        │
┌──────────────────┐   QUIC    │   ┌────┴──────────────┐
│   World server   │◄──────────┼───┤      Client       │ native (Linux/Win/macOS)
│ (oxyplace-world) │ WebTransport  │ (Bevy, Rust)      │ or browser (WASM/WebGPU)
└───────┬──────────┘           │   └────┬──────────────┘
        │ declares             │        │ fetch assets by hash
        ▼                      │        ▼
┌──────────────────┐           │   ┌───────────────────┐
│ Asset registries │◄──────────┘   │  HTTP / CDN       │
│ (signed packs)   │──────────────►│                   │
└──────────────────┘               └───────────────────┘

Bots (oxyplace-sdk) speak the same protocol as the client.
Voice runs in a LiveKit room tied to each world.
```

## Connection flow

1. The client signs in to a universe (OIDC, passkey or local account).
2. The client lists the worlds and chooses one. The universe issues a signed, short-lived access token for that world.
3. The client connects to the world server over QUIC, or WebTransport in a browser, and presents the token.
4. The world sends its manifest: the asset registries it uses, its terrain and its spawn point. It then streams the content of the cells near the avatar.
5. The client fetches the assets by content hash from the declared registries and caches them locally.
6. If the world has voice enabled, the client joins its voice room with spatial audio.

## The world model

- The world is divided into **cells**, a fixed grid. The server only sends a client the state of the cells around it.
- An **object** has a position, a rotation, a scale, a reference to an asset (pack + hash), an owner, a description and actions.
- **Actions** are short declarative rules triggered by events, in the spirit of classic `create` / `activate` / `bump` commands. For example: on activation, play a sound and open a URL. Anything more complex uses sandboxed **WASM scripts** that run on the world server.
- The world server is **authoritative**. Clients send intents (move, build, chat), and the server validates them and broadcasts the result.

## Repositories

| Repository | Role |
|---|---|
| `oxyplace-protocol` | Message schemas (Protobuf), specification, versioning |
| `oxyplace-core` | Shared Rust crates: world model, cells, asset manifests, signatures |
| `oxyplace-client` | Bevy client, native + WASM |
| `oxyplace-world-server` | World server |
| `oxyplace-universe-server` | Universe server |
| `oxyplace-sdk` | Bot SDK (Rust), Python and TypeScript bindings |
| `oxyplace-avatar` | Avatar pipeline: parametric base, morphs, clothes, animations |
| `oxyplace-assets` | CC0 starter content pack |
| `oxyplace-web` | Web portal (SvelteKit): accounts, world directory, marketplace |
| `oxyplace-docs` | This repository |

## Technology summary

| Area | Choice | ADR |
|---|---|---|
| Core language | Rust | [0001](../adr/0001-rust-core-language.md) |
| 3D engine | Bevy | [0002](../adr/0002-bevy-engine.md) |
| 3D formats | glTF 2.0 / GLB, VRM 1.0 for avatars | [0003](../adr/0003-gltf-and-vrm-formats.md) |
| Networking | QUIC + WebTransport, Protobuf | [0004](../adr/0004-networking-quic-webtransport.md) |
| Web portal | TypeScript + SvelteKit | [0005](../adr/0005-web-portal-sveltekit.md) |
| Licensing and commercial content | MIT, signed asset packs with declared licenses | [0006](../adr/0006-licensing-and-commercial-content.md) |
| Avatars | MakeHuman/MPFB CC0 assets, morph targets, VRM | [0007](../adr/0007-avatar-pipeline.md) |
| Voice and audio | LiveKit (WebRTC, Opus), kira, HRTF later | [0008](../adr/0008-voice-and-audio.md) |
| Persistence | sqlx: PostgreSQL (universe), SQLite or PostgreSQL (worlds) | [0009](../adr/0009-persistence-and-scripting.md) |
| World scripting | wasmtime, sandboxed WASM | [0009](../adr/0009-persistence-and-scripting.md) |
