# Glossary

- **Universe**: a directory server that handles identities and lists the worlds registered with it. A world may register with several universes.
- **World**: an independent server that hosts one persistent 3D space, with its own content, rules and building rights.
- **Citizen**: a user account registered with a universe. Unregistered visitors are **tourists**.
- **Cell**: a square of a world's fixed grid. State is streamed to clients cell by cell, depending on how close they are.
- **Object**: an instance of an asset placed in a world, with a transform, an owner, a description and actions.
- **Action**: a short declarative rule attached to an object that reacts to an event (create, activate, bump…).
- **Asset pack**: a set of assets (models, textures, sounds) described by a signed manifest that declares its license.
- **Asset registry**: an HTTP service that serves asset packs by content hash. It replaces the classic "object path".
- **Bot**: an automated agent connected to a world through the SDK.
