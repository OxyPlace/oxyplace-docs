# Roadmap

This roadmap is indicative: the milestones give the order of the work, not dates.

## M0 — Foundations
- Record the architecture decisions (this repository).
- Set up the organization and its repositories, with GitHub Actions CI on Linux, Windows, macOS and `wasm32`.
- Run a technical spike: Bevy renders a GLB both natively and in a browser, and a client and server exchange messages over QUIC and WebTransport.

## M1 — First prototype
- One world with flat terrain and a few glTF objects.
- A placeholder avatar (capsule), then a basic humanoid, with movement and collisions.
- Text chat between users.
- A minimal universe: sign-in and the list of worlds.
- A bot written with the SDK joins the world and answers in the chat.

**Done when:** a native Linux client and a browser client join the same world, see each other, move around and chat, and a bot replies.

## M2 — Building
- An object catalogue, placement with snapping, a property editor, undo and redo.
- Building rights per world and per area.
- Persistence of the world state.
- The first declarative actions (on activate, on bump).

## M3 — Avatars and web client
- An avatar editor: body shape morphs, face, skin, hair and eye colours, basic clothes.
- A standard animation set.
- VRM import and export.
- A web client that runs well enough for everyday use.

## M4 — Voice, scripting, assets
- Spatial voice chat.
- WASM world scripts with quotas.
- Signed asset registries with content addressing.
- A web portal for accounts, the world directory and world administration.

## M5 — Ecosystem
- Licensing for asset packs and access tokens for paid content.
- A marketplace, with payments as a plugin outside the core.
- Federation between universes.
- XR (OpenXR).
