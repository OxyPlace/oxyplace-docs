# 0007 — Avatar pipeline

- **Status:** Proposed
- **Date:** 2026-12-17

## Context
Users are not 3D artists. They need a good-looking avatar immediately, and a simple editor to change its body shape, face and clothes.

## Decision
- **Base body:** a parametric human made from the **CC0 assets of MakeHuman / MPFB**. Its code is GPL, so it is used only offline in Blender to *generate* our CC0 assets and is never linked or shipped.
- **Shape editing:** morph targets (glTF blend shapes) for height, build, proportions and facial features. The client mixes them in real time with sliders.
- **Clothes:** a small CC0 base wardrobe fitted to the base body, with matching morph targets so that clothes follow body changes.
- **Animation:** a standard humanoid skeleton and a CC0 animation set (idle, walk, run, jump, sit, wave…).
- **Interoperability:** import and export in **VRM 1.0**. A VRM avatar made elsewhere can be used as is, and its license metadata is preserved.
- The generation scripts live in `oxyplace-avatar` and run in Blender, so the result can be reproduced.

## Consequences
- A complete avatar system without proprietary dependencies.
- Morph targets add to download size, so morph sets will be split by level of detail and compressed.
- Clothes must be authored against the base body. A fitting tool may come later.
