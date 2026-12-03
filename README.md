# Melee Ecosystem Proposals (MEP)

Vendor-neutral, clean-room specifications for integration boundaries between Super Smash Bros. Melee emulators, native decomp ports, asset tools, broadcast overlays, and tournament infrastructure.

## Motivation

Melee tooling now spans Dolphin/Slippi, console hardware, and native decomp ports. While `.slp` established a shared format for replays, several adjacent integration boundaries remain unstandardized:

- **Asset packs & cosmetic safety:** A single `.dat` archive mixes visual assets (textures, models, materials) with simulation state (bone rest transforms, joint flags, hitboxes, stage collision, `HSD_Rand`-consuming particle scripts). Without a shared pack manifest and deterministic safety rules, verifying cosmetic packs for online play requires per-client tooling.
- **Local game status:** Broadcast overlays, Discord Rich Presence clients, and tournament auto-reporters rely on emulator RAM scraping, window-title parsing, or tailing partially written `.slp` files, breaking across client updates and native ports.
- **Session & scenario handoff:** Launching a client into a room, match, replay timestamp, or training scenario currently depends on client-specific CLI flags and URI schemes.

Specifying these boundaries independently of any single client or catalog allows creators, overlay authors, and tournament tooling to support multiple hosts without maintaining per-client adapters.

## Design Goals

- **Narrow scope:** Each proposal addresses a single boundary in a short, self-contained specification.
- **Client-agnostic:** Wire formats, schemas, and file paths contain no client-, emulator-, or catalog-specific namespaces.
- **Clean-room & BYOD:** Specifications, offline fingerprint bundles, and conformance test vectors contain no copyrighted game assets or binaries.
- **Explicit threat models:** Receivers retain all trust decisions. Capability keys (`need`) allow stricter or older hosts to fail closed safely.
- **Public domain:** Specifications and conformance test vectors are dedicated to the public domain under [CC0-1.0](./LICENSE).

## Proposals

| ID | Title | Status | Summary |
| --- | --- | --- | --- |
| [MEP-1](./mep-1.md) | Asset Packs & Cosmetic Safety | Draft v0 | `pack.json` manifest (`replace` and RFC 8878 Zstd `patch` modes), fail-closed Tier A/B `.dat` cosmetic-safety rules, and zero-copyright `.mep1` SHA-256 fingerprint bundles. |
| [MEP-2](./mep-2.md) | Game Status Protocol | Draft v0 | Read-only local NDJSON status stream (Unix socket, loopback TCP, or named pipe, plus optional localhost SSE/WebSocket bridge) for overlays, Discord RPC, and tournament tools. |
| [MEP-3](./mep-3.md) | Session & Scenario Handoff | Draft v0 | Local-only, token-authenticated NDJSON control & handoff protocol (`focus`, `quit`, `load_replay` / `replay@frame` + takeover, `load_savestate`, `start_match`, `join_room`, `set_online`) with fail-closed `need` capability keys and `resume_token` support. |
| MEP-4 | Match Identity & Replay Extension | Planned | Canonical simulation identity digest and extensible replay metadata designed to complement `.slp`. |

## Specification Lifecycle

Proposals advance based on running code and implementer consensus:

1. **Draft (`v0`):** Backed by a working implementation and clean-room conformance test vectors. Subject to change based on review.
2. **Release Candidate (`RC`):** Open questions resolved; ready for interoperability testing across independent implementations.
3. **Stable (`v1`):** Promoted once at least two independent implementations ship it. After `v1`, changes are strictly additive via capability flags (`need`) or a new proposal number.

## Reference Implementations

Each active draft is backed by an optional, MIT-licensed reference implementation. Independent implementations in any language can target the specifications and conformance test vectors directly.

| Proposal | Reference Implementation | Bindings |
| --- | --- | --- |
| MEP-1 | [`melee-pack`](https://github.com/texturesgg/melee-pack) ([crates.io](https://crates.io/crates/melee-pack)), [`tgg-hsd`](https://github.com/texturesgg/tgg-hsd) ([crates.io](https://crates.io/crates/tgg-hsd)) | Rust, C99, Python, WebAssembly |
| MEP-2 | [`melee-status`](https://github.com/texturesgg/melee-status) ([crates.io](https://crates.io/crates/melee-status)) | Rust, C99/C++17, CLI / OBS SSE bridge |
| MEP-3 | [`melee-handoff`](https://github.com/texturesgg/melee-handoff) ([crates.io](https://crates.io/crates/melee-handoff)) | Rust, C99/C++17 |

## Feedback & Contributing

Each Draft v0 specification ends with a list of open questions. Issues and pull requests from port authors, emulator maintainers, asset-tool developers, and overlay authors are welcome — particularly where a draft conflicts with real host constraints (console memory limits, Dolphin/Slippi bridges, or existing pack formats).

## License

All specifications and conformance test vectors in this repository are released under [CC0 1.0 Universal](./LICENSE).
