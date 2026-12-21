# Aqueduct for Unreal Engine

Procedural material engine plugin for Unreal Engine 5.7+. Evaluates `.aqueduct`
procedural material graphs on the GPU with real-time live link from the Aqueduct
editor ([aqueduct.sh](https://aqueduct.sh)) and cooks static and animated
materials for packaged builds.

## Supported Platforms & Engine Versions

- **Unreal Engine:** 5.7, 5.8, 5.9
- **Platforms:** Windows (`Win64`), macOS (`Mac`), Linux (`Linux`)

## Installation

- **From Fab:** Install to your engine via the Epic Games Launcher / Fab plugin,
  then enable **Aqueduct** in **Edit → Plugins**.
- **From GitHub:** Clone or extract this repository into your project's
  `Plugins/Aqueduct` directory, open your project, and enable **Aqueduct** in
  **Edit → Plugins**.

## Usage

With Unreal Editor running, open the **Unreal** section in Aqueduct's Graph
settings and enable **Establish connection**. Graphs and generated material
assets live under `Content/Aqueduct/`.

See [aqueduct.sh/docs/unreal](https://aqueduct.sh/docs/unreal) for full
documentation and [aqueduct.sh/docs/support](https://aqueduct.sh/docs/support)
for support.

## License

Copyright (c) 2026 Aqueduct Systems. All Rights Reserved. See [LICENSE](LICENSE).
