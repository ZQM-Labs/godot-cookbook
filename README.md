# Godot Cookbook — build accessible quest-game scenes and verify runtime state

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Labs</strong><br>
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A **Godot cookbook** for quest-style games: scenes, GDScript, input, project structure, and asset pipelines. Examples should be small enough to understand, runnable in the documented engine version, and explicit about what static tests do and do not verify.

## Purpose and scope

build accessible quest-game scenes and verify runtime state This repository documents reusable game-development patterns and their evidence boundaries; it is not a complete production game or release certification.

## Status

**Status:** Active, public — first-scene project, Python static contract tests, and a pinned Godot 4.7.2 headless runtime smoke test are implemented. CI downloads the engine, verifies its SHA-256 and version, loads the scene, and checks that activation updates visible counter/status state. This is a focused Linux headless smoke test, not a full editor, rendering, platform, or input-device validation matrix.

**What this repository is:** Practical Godot patterns for scene lifecycle, UI/input, project structure, and asset delivery.

**What it contributes:** Part of the ZQM Labs game-development portfolio. It complements ZQM Computing's geospatial engineering repositories by focusing on the game client and playable experience.

**Quality bar:** Keep scene references valid, use engine-native controls where possible, include keyboard-accessible interactions, and test with the documented Godot version. CI's headless smoke test covers scene loading and programmatic button activation; it does not establish visual rendering quality, physical keyboard/touch behavior, or compatibility across platforms.

## Who this is for

Game developers building playable games with Godot, especially scene-based and quest-style games.

## Prerequisites

- Godot 4.7.2 (the version targeted by this example)
- Python 3.11+ for dependency-free static contract tests
- The Godot editor or command-line executable for runtime verification

## Quickstart

Open `examples/01-first-scene/project.godot` in Godot 4.7.2 and run the project.

Run static contract checks from the example directory:

```sh
cd examples/01-first-scene
python -m unittest discover -s tests -v
```

These checks verify project and scene references and key interaction/status strings; they do not parse GDScript or replace an engine smoke test.

## Examples / Patterns

### 01 — First playable scene (implemented)

[Open the first-scene example](examples/01-first-scene/). Includes a project entry point, a root scene, programmatically constructed UI, a keyboard-focusable button, a visible counter/status, and static reference checks.

### 02 — GDScript patterns (planned)

Signals, script responsibilities, autoload boundaries, and scene-tree organization for quest games.

### 03 — Project structure (planned)

A maintainable layout for scenes, scripts, assets, and exports as a game grows.

### 04 — Asset pipeline (planned)

Importing and versioning art/audio, WebP textures, export presets, and reproducible builds.

## Repository layout

```text
godot-cookbook/
├── .github/workflows/examples.yml
├── examples/
│   └── 01-first-scene/
│       ├── project.godot
│       ├── main.tscn
│       ├── main.gd
│       ├── README.md
│       └── tests/
│           ├── runtime_smoke.gd
│           └── test_scene_contract.py
├── README.md
└── LICENSE
```

## Engineering principles

- Keep scene setup explicit and startup paths easy to trace.
- Use signals for interactions and avoid hidden global state until there is a concrete need.
- Prefer built-in UI controls for keyboard focus and activation.
- Expose important state as readable text, not only visual effects.
- Do not treat client-side state as proof of purchase, entitlement, or trusted score.
- State the engine version and distinguish static checks from runtime testing.

## Roadmap

1. Add GDScript signal/autoload patterns with small examples.
2. Add a reusable quest-state model with deterministic tests.
3. Add project layout and asset-import/export guidance.
4. Expand the existing pinned Godot 4.7.2 headless smoke test with additional scenes and interaction assertions; CI already downloads and verifies the engine before running the current smoke test.

## How this cookbook connects to the ZQM Labs stack

Use this repository for the **game client and engine layer**. It is not the source of truth for browser automation, identity, or payment state.

| Need | Related cookbook | Contract between layers |
|---|---|---|
| Validate browser-visible game flows | [Playwright Cookbook](https://github.com/ZQM-Labs/playwright-cookbook) | Test user-visible behavior against a local/synthetic fixture first; configure a live game target explicitly and separately. |
| Player identity and private profile access | [PocketBase Cookbook](https://github.com/ZQM-Labs/pocketbase-cookbook) | The server derives identity from the authenticated session; client-side state is not authorization. |
| Checkout and paid fulfillment | [Stripe Cookbook](https://github.com/ZQM-Labs/stripe-cookbook) | Treat verified server-side payment events and durable fulfillment as authoritative; never unlock paid content from a client redirect. |

### Integration sequence

1. Build the scene and player interaction here.
2. Exercise the critical path with Playwright using deterministic fixtures.
3. Add authenticated server requests through PocketBase, with access rules tested for both allowed and denied cases.
4. For paid products, use Stripe's verified fulfillment flow; persist entitlements server-side and have the game request authorization from the backend.
5. Add an end-to-end test only after each boundary has an explicit test environment and synthetic data.

These repositories are **complementary recipes, not a pre-integrated application**. Their examples do not automatically share schemas, credentials, deployments, or runtime configuration. Integration work must document the API contract, identity mapping, entitlement schema, environment variables, and failure/retry behavior before connecting real services.

## Validation

The `examples.yml` workflow runs Python 3.12 static contract tests and a Godot 4.7.2 headless runtime smoke test. CI downloads the official Linux engine binary, verifies its SHA-256 and version, loads the actual scene, emits the button's `pressed` signal, and asserts that activation counter/status text updates. The smoke test does not validate rendered layout, editor interaction, mobile input hardware, platform exports, or full visual accessibility. Manual narrow/desktop viewport checks remain required.

## Coordinate reference systems and spatial semantics

The first Godot scene is a UI interaction example and does not process geographic coordinates. No CRS/SRID, axis order, or spatial units apply. If future game scenes use map or GPS data, keep geographic coordinates separate from screen and scene coordinates and document CRS, axis order, units, projection, and conversion behavior.

## Data provenance and licensing

The first scene uses generated UI controls and no external art assets or real player data. The runtime counter is presentation state only. For future assets, record source, license, attribution, modification, and export settings; keep player or location data out of fixtures unless synthetic or explicitly approved. Repository code is MIT-licensed; Godot and external assets retain their own terms.

## Performance and operational limits

The current headless smoke test validates scene loading and state updates but does not measure frame rate, memory, GPU rendering, input latency, export size, or device compatibility. The source-level layout contracts do not measure actual rendered dimensions or prove usability at a viewport. Profile and manually inspect representative desktop/mobile targets before deployment.

## Security

Client-side counters and state are not proof of purchase, entitlement, or trusted scores. Do not embed secrets or authoritative access decisions in the game client. Validate protected actions server-side, treat imported assets/content as untrusted, and keep external dependencies pinned/reviewed. Preserve keyboard focusability, visible text status, and non-color-only feedback; automated source checks do not replace accessibility review.

## Relationships

- **Browser player:** [quest-player](https://github.com/ZQM-Labs/quest-player) is the current browser-based player; this cookbook documents Godot engine patterns and is not its runtime dependency.
- **Content authoring:** [quest-authoring](https://github.com/ZQM-Labs/quest-authoring) defines the JSON quest-pack format and validator; compatibility with a Godot importer is not established here.
- **Map authoring:** [Tiled cookbook](https://github.com/ZQM-Labs/tiled-cookbook) covers map content; integration is project-specific.
- **Playtest evidence:** [playtests](https://github.com/ZQM-Labs/playtests) stores release-specific field evidence, which is separate from the headless smoke test.

## Maintenance

Maintained independently by ZQM Labs. The implemented first scene targets Godot 4.7.2; CI verifies the official Linux binary checksum and runs a headless smoke test, with Python 3.12 used for source-contract checks. Recheck the pinned engine version/checksum before upgrades. Sprite, GDScript, project-structure, and asset-pipeline examples remain planned until implemented and tested.

## Contributing

Each pattern should include a minimal project or runnable example, exact verification commands, target engine version, known limitations, and input/accessibility considerations. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE). Godot and external assets retain their own terms.


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
