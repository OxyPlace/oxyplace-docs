# 0008 — Voice and audio

- **Status:** Proposed
- **Date:** 2026-12-17

## Decision
- **Voice chat:** WebRTC with the Opus codec, through a self-hostable **LiveKit** server (Apache-2.0). Each world maps to one room. The client positions each voice in space according to where the speaker's avatar is.
- **Game audio:** `kira` (Rust) for sound effects, ambient sound and music. It starts with simple distance-based spatialization; HRTF (Steam Audio, Apache-2.0) comes later.

## Consequences
- LiveKit is one more service to host. It is optional: worlds without voice do not need it.
- Browser and native clients use the same voice stack, because LiveKit has a Rust SDK and browsers support WebRTC natively.
