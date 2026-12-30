# mgdf-core

**Português:** [README.pt.md](README.pt.md)

[![CI](https://github.com/MGDF-Project/mgdf-core/actions/workflows/ci.yml/badge.svg)](https://github.com/MGDF-Project/mgdf-core/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-mgdf--project.github.io-blue)](https://mgdf-project.github.io/mgdf-docs/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Core of the **[MGDF — Macri Game Development Framework](https://mgdf-project.github.io/mgdf-docs/)**.

This repository provides two libraries:

| Library | Contents | Dependencies |
|---------|----------|--------------|
| `mgdf::domain` | Pure C++20 ECS runtime (`Entity`, `World`, `View`, `ComponentManager`) | Standard library only |
| `mgdf::engine` | Game loop, scenes, systems, event bus, input, draw commands, value objects, and **interfaces** for platform backends | `mgdf::domain` |

`mgdf::domain` has **no external dependencies**. `mgdf::engine` has **no
external dependencies** either — it defines ports (`IRenderer`, `IWindow`,
`IPlatformFactory`, `DataParser`, …) that backends implement.

## Installing

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$HOME/.local
cmake --build build --target install
```

Then in your project:

```cmake
find_package(mgdf 0.1 REQUIRED)
target_link_libraries(mygame PRIVATE mgdf::engine)
```

## Using

```cpp
#include <mgdf/domain/World.h>
#include <mgdf/domain/View.h>
```

A minimal snippet:

```cpp
mgdf::World world;
auto& comp = world.components();
comp.registerComponent<MyComponent>();

auto e = world.entities().create();
comp.add<MyComponent>(e, MyComponent{});
```

## Documentation

📖 **Full documentation:** https://mgdf-project.github.io/mgdf-docs/

- [Architecture overview](https://mgdf-project.github.io/mgdf-docs/architecture/overview/)
- [ECS explained](https://mgdf-project.github.io/mgdf-docs/architecture/ecs-explained/)
- [Layered design](https://mgdf-project.github.io/mgdf-docs/architecture/layered-design/)
- [Ports & adapters](https://mgdf-project.github.io/mgdf-docs/architecture/ports-and-adapters/)

## Architecture guarantees

| Layer | Depends on | Guarantee |
|-------|-----------|-----------|
| `mgdf::domain` | — | Compiles with bare C++20; reusable in any context |
| `mgdf::engine` | `mgdf::domain` | Backend-agnostic; no SDL2, no JSON, no OpenGL |

CI enforces both guarantees via `grep`-based checks (see
`.github/workflows/ci.yml`).

## Contributing

See [`CONTRIBUTING.md`](https://mgdf-project.github.io/mgdf-docs/contributing/).

## License

MIT — see [`LICENSE`](LICENSE).