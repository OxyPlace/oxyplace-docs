# 0005 — SvelteKit for the web portal

- **Status:** Proposed
- **Date:** 2026-12-17

## Context
Besides the 3D client, Oxyplace needs a website for accounts, the world directory, world administration and later a marketplace. The browser 3D client (Bevy compiled to WASM) is embedded in it.

## Decision
Build the portal in **TypeScript + SvelteKit**. It talks to the universe server's HTTP API and embeds the WASM client on a dedicated page.

## Alternatives considered
- **Leptos or Dioxus (all Rust)**: the whole stack would be in one language, but few web contributors use them and the component ecosystem is smaller.
- **React or Next.js**: a huge ecosystem, but heavier, and it adds more framework complexity than we need.

## Consequences
- The portal is light and fast, and web developers can contribute without knowing Rust.
- The HTTP API types must be shared. We will generate them from an OpenAPI description produced by the universe server.
