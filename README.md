# Oxyplace documentation

Oxyplace is an open-source platform for shared 3D virtual worlds. It is built in Rust and released under the MIT license.

This repository holds the architecture, the design decisions and the roadmap.

> **Status:** early design. Nothing is playable yet.

## What is Oxyplace?

- **A universe** is a directory service. It handles identities ("citizens") and lists the worlds connected to it.
- **Worlds** are independent servers that anyone can host. Each world owns its own content, rules and building rights.
- **The client** runs natively on Linux, Windows and macOS, and in a web browser (WebGPU). The same code serves all of them. Each user appears as a customizable avatar.
- **A bot SDK** lets developers write automated agents that join worlds, chat and build. It is available in Rust, Python and TypeScript.

The platform is designed for people with **no 3D experience**. Each world ships with a ready-made avatar, a starter catalogue of objects, and simple in-world building.

The code is MIT. Proprietary content (paid assets, private worlds, a marketplace) can coexist with it. See [ADR 0006](docs/adr/0006-licensing-and-commercial-content.md).

## Contents

- [Architecture overview](docs/architecture/overview.md)
- [Roadmap](docs/roadmap.md)
- [Glossary](docs/glossary.md)
- [Architecture Decision Records](docs/adr/README.md)

## Contributing

See the [organization contributing guide](https://github.com/oxyplace/.github/blob/main/CONTRIBUTING.md).
To propose a design change, open an issue first, then submit a new ADR by pull request.

## License

[MIT](LICENSE)
