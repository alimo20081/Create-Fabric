# Fabric 26.3 Port — Engineering Plan

## Goal

Develop a Fabric edition of Create targeting **Minecraft Java 26.3** (stable target), based on this repository's upstream Create source. This is a porting project, not a claim of compatibility: no Fabric build or runtime compatibility is asserted until the relevant checks pass.

## Starting point (verified)

- Upstream: `Creators-of-Create/Create`
- Starting branch: `mc1.21.1/dev`
- Starting Minecraft version: `1.21.1`
- Current build system: Gradle with NeoForge ModDevGradle.
- Current required integrations include NeoForge-specific variants of Registrate, Flywheel, and Ponder.
- The build also contains NeoForge-only metadata generation, access-transformer wiring, run configurations, and optional mod integrations.
- The source tree includes a Mixin configuration, but its presence alone does not make the project Fabric-compatible.

## Porting principles

1. Keep upstream Create behavior and gameplay mechanics as the reference.
2. Isolate loader-specific code instead of applying broad search-and-replace edits.
3. Port and compile in small vertical slices; keep each commit reviewable.
4. Do not advertise a successful build, playable release, or full feature parity until CI and in-game checks demonstrate it.
5. Keep upstream attribution and license notices intact.

## Licensing boundary

The upstream `LICENSE.md` explicitly places ordinary source files under MIT, while files under `src/main/resources/assets/` are marked **All Rights Reserved**. Do not copy, modify, redistribute, or relicense those assets as part of this port without confirming the applicable permission. Preserve the upstream notices for any code that is reused.

## Work plan

### Phase 0 — Baseline and compatibility inventory

- Record the exact upstream commit used as the baseline.
- Inventory NeoForge imports, event-bus registrations, registries, capabilities, networking, config, datagen, access transformers, and loader-specific mixins.
- Inventory external dependencies and identify Fabric-compatible replacements or upstream Fabric variants.
- Confirm the official Minecraft 26.3 Java/toolchain requirements and compatible Fabric Loader, Fabric API, Loom, mappings, and dependency releases. (Initial toolchain research recorded in `PORTING_AUDIT.md`; exact project dependency matrix still pending.)
- Produce a categorized porting matrix before changing application code.

### Phase 1 — Fabric build foundation

- Replace NeoForge ModDevGradle with Fabric Loom and a reproducible Gradle configuration.
- Add Fabric metadata and entrypoints.
- Establish common, client, and server initialization boundaries.
- Wire compatible dependency coordinates only after verifying their published versions and APIs.
- Add CI for compilation and dedicated-server/client smoke checks.

### Phase 2 — Core platform layer

- Port mod initialization and registries.
- Port lifecycle hooks, events, tags, configuration, networking, and data generation.
- Replace NeoForge capabilities with explicit Fabric-facing adapters where required.
- Keep shared gameplay logic loader-neutral wherever practical.

### Phase 3 — Rendering and simulation

- Port Flywheel integration and renderer registration.
- Verify instancing, contraption rendering, partial-tick behavior, and client resource reloads.
- Validate Ponder integration and its client-side rendering/documentation hooks.
- Test server/client boundaries to prevent client-only classes loading on a dedicated server.

### Phase 4 — Feature and compatibility migration

- Port feature groups incrementally: blocks/items, kinetic network, contraptions, trains, fluids, logistics, recipes, and optional integrations.
- Maintain a feature matrix with implemented, partially implemented, and unported status.
- Add regression tests for serialization, synchronization, recipes, and world interactions.

### Phase 5 — Release readiness

- Build distributable artifacts for the exact target version.
- Test clean client and dedicated-server installations.
- Test world creation, save/reload, multiplayer synchronization, and upgrade behavior.
- Publish only after license review, dependency review, CI success, and documented known limitations.

## Current status

- [x] Fork created from the upstream Create repository.
- [x] Dedicated working branch created: `fabric/26.3-port`.
- [x] Initial build and license audit recorded.
- [x] Repository-scale source/build audit and historical Fabric 26.3 reference review (`PORTING_AUDIT.md`).
- [ ] Full symbol-level NeoForge API and dependency compatibility inventory.
- [ ] Fabric Loom build foundation.
- [ ] First successful Fabric compile.
- [ ] Client and dedicated-server smoke tests.

## Important

This document is the initial engineering plan only. The branch is **not yet a working Fabric port**. The next implementation step is reconciling the upstream 6.0.11 source with the existing Create-Fly 6.0.9 Fabric implementation, then building a pinned 26.3 Fabric toolchain around that source. See `PORTING_AUDIT.md` for the verified reference and licensing boundaries.
