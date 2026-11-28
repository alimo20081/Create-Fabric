# Fabric Port — Source and Build Audit

**Target:** Minecraft Java 26.3 (stable target selected for this project)  
**Upstream baseline:** `Creators-of-Create/Create`, branch `mc1.21.1/dev`  
**Port branch:** `fabric/26.3-port`  
**Audit baseline commit:** `db22800fafca92f2cd1fbb434a5e298e5f3bfd11`

This document records facts verified from the repository tree and build files. It is deliberately not a claim that the port compiles or runs.

## Repository scale

The recursive Git tree for the baseline contains:

| Area | Count |
| --- | ---: |
| Java source files | 2,017 |
| Java source directories | 290 |
| Main resource files | 2,525 |
| Generated resource files | 7,189 |
| Non-Java files under `src/main` | 2,529 |

Java source distribution (top-level packages):

| Package | Java files |
| --- | ---: |
| `content` | 1,303 |
| `foundation` | 324 |
| `infrastructure` | 131 |
| `compat` | 114 |
| `api` | 88 |
| `impl` | 19 |

The source tree is a complete mod implementation, not a loader-neutral library. A build-plugin replacement alone cannot port it.

## Current build coupling

Verified in `build.gradle`, `settings.gradle`, and `gradle.properties`:

- Build uses NeoForged ModDevGradle `2.0.141`.
- Java toolchain is 21.
- Baseline Minecraft is 1.21.1; baseline NeoForge is 21.1.219.
- Build configures NeoForge access transformers, mod registration, client/server/data/game-test runs, and NeoForge metadata generation.
- Runtime and compile dependencies use NeoForge variants of Registrate, Flywheel, Ponder, JEI, Curios, Architectury, FTB, JourneyMap, Xaero, and optional integrations.
- `settings.gradle` substitutes Ponder NeoForge/Common modules when a local Ponder checkout exists.
- The mod entrypoint `com.simibubi.create.Create` is annotated with NeoForge `@Mod` and receives NeoForge `IEventBus` and `ModContainer`.
- The entrypoint imports NeoForge event bus, lifecycle, mod-loading, and registry APIs directly.
- Mod metadata is generated from `src/main/templates/META-INF/neoforge.mods.toml`.
- An access transformer exists at `src/main/resources/META-INF/accesstransformer.cfg`.

## Fabric reference findings

The separate `Fabricators-of-Create/Create` project provides a useful historical implementation reference, but its checked branch targets Minecraft 1.20.1. Its `fabric.mod.json` demonstrates the Fabric entrypoint split (main, client, datagen, game tests, and optional mod integrations), mixin configuration, access widener, and a dependency graph including Fabric API, Fabric Registrate, Fabric Flywheel/Ponder, Porting Lib modules, Forge Config API Port, Milk Lib, and Reach Entity Attributes.

Those dependency versions and source changes are **not** assumed to work on 26.3. The older port is an architectural reference only; blindly copying its build files would introduce incompatible versions and APIs.

## Migration boundaries

The port must separate platform services from Create's game logic. The first pass should establish explicit adapters for:

1. Mod entrypoints and lifecycle callbacks.
2. Registries and deferred registration.
3. Event subscriptions and event priority semantics.
4. Configuration loading and synchronization.
5. Networking, packet codecs, and server/client authority.
6. Data generation and resource output.
7. Access transformers / access wideners and mixin ownership.
8. Capabilities and cross-mod transfer APIs.
9. Rendering hooks and Flywheel backend integration.
10. Optional integrations (JEI/EMI/REI, Curios-equivalent APIs, ComputerCraft, map mods, etc.).

Each adapter needs compile-time and runtime coverage. Do not mechanically rewrite imports until the target Fabric APIs and dependency versions are pinned.

## Version gate

Minecraft 26.3 is the requested target. Before selecting plugin, loader, mappings, Fabric API, Registrate, Flywheel, and Ponder versions, verify that each has a published release for the exact Minecraft version. Do not substitute a snapshot or a neighbouring Minecraft version silently. If a required dependency has no 26.3-compatible release, record the blocker and isolate that integration rather than inventing a version.

## Licensing

The upstream repository states that source files outside `src/main/resources/assets/` are MIT-licensed, while assets under that directory are All Rights Reserved. This port must preserve upstream notices and must not copy or relicense restricted assets without permission. The historical Fabric port has a similar source/assets distinction; check each source repository's current license before reusing material.

## Exit criteria

A usable Fabric release is not achieved until all of the following are true:

- Fabric Loom resolves against the exact target Minecraft version.
- The complete intended source set compiles without NeoForge classes on the classpath.
- Required runtime dependencies resolve to target-version-compatible Fabric artifacts.
- Client startup, dedicated-server startup, and world load succeed.
- Registrations, recipes, block entities, contraptions, kinetic simulation, trains, rendering, and networking receive smoke/regression coverage.
- Datagen runs and generated resources are validated.
- Optional integrations fail gracefully when absent.
- License and attribution checks pass.

## Current status

- [x] Fork and isolated working branch exist.
- [x] Baseline build configuration and entrypoint inspected.
- [x] Repository-scale inventory recorded.
- [x] Historical Fabric port inspected as a reference.
- [ ] Exact 26.3 dependency/version matrix verified.
- [ ] Fabric Loom build foundation implemented.
- [ ] Platform adapter layer implemented.
- [ ] Main source tree migrated.
- [ ] Compile, client, dedicated-server, and regression tests pass.

**Status: audit complete; implementation not yet a working Fabric port.**
