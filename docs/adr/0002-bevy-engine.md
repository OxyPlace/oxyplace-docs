# 0002 — Bevy as the 3D engine

- **Status:** Accepted
- **Date:** 2026-12-17

## Context
The client must render 3D worlds and animated avatars natively and in a browser, from a single codebase, under a license that is compatible with MIT.

## Decision
Use **Bevy** (MIT/Apache-2.0). It is an ECS engine that renders with wgpu, which targets Vulkan, Metal, DirectX 12, WebGPU and WebGL2.

## Alternatives considered
- **Fyrox**: a Rust engine with a more mature editor, but a smaller community and a weaker web target.
- **three.js or Babylon.js client in a Tauri shell**: excellent on the web, but the client would no longer be written in Rust, and native performance and code sharing with the servers would suffer.
- **Godot**: MIT and mature, but its scripting and web export would split the stack and leave the Rust crates outside the client.

## Consequences
- The same client code serves native and web, and the ECS fits a world made of many simple objects well.
- **Risk:** Bevy is still before 1.0, and its API changes with each release (about every quarter).
  - *Mitigation:* keep engine-specific code inside the client's rendering and UI crates, and keep the world model and the protocol free of Bevy.
  - *Mitigation:* upgrade on a schedule, not continuously.
- Bevy has no visual editor yet, which is not a problem because worlds are built inside the client itself.
