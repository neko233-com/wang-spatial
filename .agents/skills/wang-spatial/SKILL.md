---
name: wang-spatial
description: "Use 2D AABB/circle intersection and geometry helpers."
---

<!-- wang-library-agent-skill:v1 -->
# wang-spatial

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-spatial`, manifest version `0.1.0`, entry `src/Spatial.wang`.
- Source revision: `0327483ff3ae9170825c36ac6f949f0542aa9e02` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Spatial.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Spatial = { git = "https://github.com/neko233-com/wang-spatial", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Spatial;`. Do not silently update an existing lock.

## Choose the API

`Box`, `CircleNew`, `ContainsPoint`, `Intersects`, `Union`, `Expand`

- Normalize geometric bounds and test edge/touch cases; consume documented hit/distance result fields.

## Boundaries

- Geometry primitives only, not physics solver or spatial broad-phase acceleration guarantee.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Spatial.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/Spatial.test.wang --strict -j 1` and `CWANG=0 wang test tests/Spatial.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

## Current source receipt

Current canonical stock0 strict root/test check and focused source VM 3/3 (compiler f8303db4). Ray/AABB has no fixed distance sentinel; a stationary point hits at t=0 only inside the box; reversed boxes miss. Tests cover distant virtual intersections, negative directions and parallel slabs. Native execution not repeated in this source-only stage.
