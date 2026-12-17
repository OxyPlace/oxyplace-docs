# 0006 — Licensing and commercial content

- **Status:** Proposed
- **Date:** 2026-12-17

## Context
Oxyplace is open source, but it must not prevent a business ecosystem: paid assets, private or paid worlds, hosting services and a marketplace.

## Decision
- **Code:** MIT for all repositories. The protocol specification text may additionally be offered under CC-BY 4.0.
- **Starter content:** CC0 when possible, otherwise CC-BY with attribution in the pack manifest.
- **Dependencies:** no copyleft (GPL or AGPL) dependency may be linked into a binary. Using GPL tools offline, such as Blender or the MPFB add-on, to *produce* CC0 assets is fine.
- **Asset packs:**
  - Every pack has a signed manifest that declares its license: `CC0`, `CC-BY`, `commercial`, `subscription`, and so on.
  - Registries can require a signed access token before serving a pack, which is how paid content works.
- **Extension points:** world plugins (WASM) and portal integrations let third parties offer proprietary features. Payment providers are plugins and are never part of the core.

## Alternatives considered
- **Copyleft for the code (GPL or AGPL)**: it protects openness, but it discourages commercial clients and hosting.
- **Strong DRM for assets**: it cannot be done reliably, because anything a client renders can be extracted. It would also add complexity and hostility for users.

## Consequences
- Businesses can build on Oxyplace freely, which grows the ecosystem.
- Paid assets are protected by license terms and access control, **not** by technical impossibility. This must be stated clearly to sellers.
