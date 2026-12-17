# 0003 — glTF 2.0 and VRM as 3D formats

- **Status:** Proposed
- **Date:** 2026-12-17

## Context
Creators should be able to use common free tools such as Blender. Assets must stream efficiently over the web, and avatars must be portable.

## Decision
- **glTF 2.0 / GLB** is the only runtime format for objects. Textures are KTX2 (Basis Universal), and geometry may be compressed with `EXT_meshopt_compression`.
- **VRM 1.0** (a glTF extension) is used to import and export avatars.
- Older formats, such as RenderWare `.rwx`, may get offline converters later. They will never be loaded at runtime.

## Alternatives considered
- **FBX**: proprietary, and its loaders are weak.
- **USD**: powerful, but heavy for streaming to the web.
- **A custom format**: no tool would support it.

## Consequences
- Blender exports glTF natively, and Bevy loads it natively.
- VRM gives us access to a large avatar ecosystem and to per-model license metadata.
- We need an asset pipeline tool (validation, compression, size limits) for creators. It belongs in `oxyplace-core`.
