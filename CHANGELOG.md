# Changelog: Private Model Orchestrator

All notable changes to this project will be documented in this file.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.0.16] - 2026-12-06

### Changed

Dependency and CI updates merged since v1.0.15, each with green checks:

- chore(deps): bump the cargo group across 1 directory with 3 updates (#69)
- chore(ci): bump the actions group with 4 updates (#71)

---

## [1.0.15] - 2026-12-05

### Changed

Dependency and CI updates merged since v1.0.14, each with green checks:

- chore(ci): bump the actions group across 1 directory with 5 updates (#63)
- security(deps): gemeldete Crates gezielt anheben (cargo audit) (#68)
- ci(dependabot): monatlich und gruppiert (#67)

---

## [1.0.14] - 2026-10-12

### Changed

Dependency and CI updates merged since v1.0.13, each with green checks:

- chore(deps): bump the cargo group with 2 updates (#57)
- chore(ci): bump the actions group with 4 updates (#58)

---

## [1.0.13] - 2026-10-11

### Fixed

- The OpenSSF Scorecard badge in the README showed a broken image on GitHub. The live badge is fetched through GitHub's image proxy, which gives up after four seconds, and the Scorecard lookup behind it often takes longer. The badge is now a small image stored in `docs/badges/` with the score of the last release, so it always loads.

---

## [1.0.12] - 2026-09-27

### Changed

Dependency and CI updates merged since v1.0.11, each with green checks:

- chore(ci): bump the actions group across 1 directory with 5 updates (#52)
- chore(deps): bump uniffi from 0.32.1 to 0.32.2 in the cargo group (#55)
- chore(deps): bump the cargo group across 1 directory with 5 updates (#54)

---

## [1.0.11] - 2026-09-24

### Fixed

- The README, the architecture document and the privacy policy described PMO as something that manages model deployments and runs inference on the devices through Core ML. It does neither: PMO is a register in SQLite that you fill in by hand with the CLI or the Mac app. All three now say that, and say what PMO does not do (find devices, push models, run or count inference, verify checksums).
- The privacy policy said PMO processes no personal data. It stores device serial numbers, which become personal data once a device belongs to a person; the policy now says so and names who is responsible.
- `GETTING_STARTED.md` said there is no graphical app; there is, `pmo-macos`.
- The architecture diagram called `pmo-cli` a daemon (it runs one command and exits) and drew a connection from the tools to the device fleet that does not exist. The "inference request" data flow described a path no device ever takes and is replaced by the actual one.
- The `AI | Ollama` badge is gone; PMO has no Ollama integration.

### Removed

- `scripts/convert_model.sh` and `docs/aot_conversion.md`. The script claimed to compile a `.mlpackage` ahead of time but only saved it again under a `.mlmodelc` name; compiling needs `xcrun coremlcompiler compile`. Rather than keep advertising a pipeline that did not work, both are gone.
- `SKELETON.md` and `TEMPLATE_NOTES.md`, bookkeeping files of the scaffolding tool.

---

## [1.0.10] - 2026-08-04

### Fixed

- The release workflow no longer fails when the release for a tag already exists. It now attaches the files to the existing release instead of aborting with `a release with the same tag name already exists`. That failure is what left v1.0.9 published without its DMG: the build succeeded, the upload step did not, and the run went red on a release that already looked finished.
- The workflow can be started by hand for a given tag, so a release can be rebuilt without deleting and re-pushing the tag. Checkout and the version string follow that tag rather than the default branch, so a later state cannot be packaged under an older number.

---

## [1.0.9] - 2026-08-04

### Changed

- `rusqlite` 0.32 to 0.40, eight minor versions in one step. No source change was needed. The four round-trip tests that already existed carry the claim: they write a device registry and a model registry into SQLite and read them back, so a change in how values are bound or converted would show up as a failed comparison rather than a compile error. The bundled SQLite moves with it, to `libsqlite3-sys` 0.38.1.

---

## [1.0.8] - 2026-08-02

### Changed

- `notify` 6.1.1 to 8.2.0 and `thiserror` 1.0.69 to 2.0.18, merged since 1.0.7 and carried by this version. The `notify` step was checked against the defect found in LogLens, where an append arrives on Windows as `Modify(Any)` rather than `Modify(Data(..))` and a narrow filter therefore never re-reads. This project already matched on `Modify(_) | Create(_)`, so it was never affected.

---

## [1.0.7] - 2026-07-31

### Fixed

- The supported-versions table in `SECURITY.md` still listed `0.1.x`, a release line that no longer exists. Somebody reporting a vulnerability reads that table first, and it told them the current release was out of scope. It lists `1.0.x`.

---

## [1.0.6] - 2026-07-31

### Changed

- Both READMEs now open by naming the problem the orchestrator solves, which is knowing what is deployed where across a fleet, rather than the category it belongs to. The three commands that carry the tool are shown right there, and a short paragraph says who should not bother with it: anyone running a model on a single machine is better served by Ollama or llama.cpp directly.

---

## [1.0.5] - 2026-07-29

### Security

- The release workflow no longer grants `contents: write` for its whole run. The permission moves to the one job that publishes the release, and everything else runs with `contents: read`. OpenSSF Scorecard scores the Token-Permissions check 0 out of 10 whenever any workflow holds a top-level write permission, regardless of how little of the run needs it, so this single line was what held the check at zero.

---

## [1.0.4] - 2026-07-29

### Changed

Dependency and workflow updates merged since 1.0.3:

- chore(deps): bump the cargo group across 1 directory with 6 updates
- chore(ci): bump the actions group across 1 directory with 2 updates

---

## [1.0.3] - 2026-07-29

### Changed

- CodeQL moved from GitHub's default setup to an advanced setup with a committed `.github/workflows/codeql.yml`. The default setup decides on its own when to run and skips pull requests that touch no code of a given language, so a dependency pull request changing only `Cargo.lock` reported `skipping` on the required `Analyze` checks and could never be merged. The workflow runs on every pull request regardless of what changed and uses the `security-extended` query suite, which the default setup does not allow choosing. Required checks are unchanged.
- The Cargo group in `.github/dependabot.yml` is limited to `minor` and `patch` updates. Without that limit a major bump lands inside a grouped pull request that reads as routine, which is how a breaking change slips in unreviewed.

---

## [1.0.2] - 2026-07-28

### Added

- `.github/dependabot.yml`, covering GitHub Actions and Cargo with grouped weekly updates. The file was missing, and without it there are no version updates at all: repository security alerts only fire for disclosed vulnerabilities. Follows `engineering-standards` v0.10.0.

### Fixed

- `actions/checkout` pins were inconsistent across workflows. All now use v7.0.1 with the full version in the comment, per `standards/ci-cd.md` section 2.

## [1.0.1] - 2026-07-20

### Changed

- OpenSSF Scorecard workflow and badge.
- `copilot-instructions.md` for consistent AI-assisted contributions.
- Split the README's security/CI badges onto their own line, separate from the platform/tech/AI badges (they were rendering as a single merged line).

## [1.0.0] - 2026-07-17

First stable release: a real, packaged, installable distribution exists
for end users. Real macOS app bundle (DMG) alongside the CLI.

## [0.5.6] - 2026-07-17

### Changed
- CI: added an explicit `permissions: contents: read` block to the workflow(s) that were missing one (CodeQL `actions/missing-workflow-permissions`), narrowing the default GITHUB_TOKEN scope.

## [0.5.5] - 2026-07-12

### Fixed

- Removed em-dashes from `scripts/mdm_preflight.sh` and `scripts/convert_model.sh` (comment headers). Swiss German orthography rule: no em-dash/en-dash anywhere in the repo.

## [0.5.4] - 2026-07-12

### Added

- `pmo-macos/Info.plist` and `pmo-macos/scripts/bundle.sh`: proper `.app` bundling for `pmo-macos` (bundle ID, embedded `libpmo_core.dylib` with its load path rewritten to `@executable_path/../Frameworks` since `swift build`'s linked path is an absolute path into the build machine's `target/debug`), packaged into a DMG. Ad-hoc signed, unsandboxed (see ROADMAP.md's Sandboxed App Container item, which remains separately open).
- Release workflow (`release.yml`) running `bundle.sh` and attaching the DMG to a GitHub Release on every `v*` tag push. Previously there was no packaged, installable distribution at all.
- README download section (EN + DE).
- Bundling smoke-test step in the existing `pmo-macos` CI job.

### Fixed

- Pinned `actions/checkout`, `dtolnay/rust-toolchain`, and `Swatinem/rust-cache` in `ci.yml` to a commit SHA instead of a mutable tag, per the portfolio's supply-chain integrity standard.
- Refreshed `Cargo.lock`, which still listed `pmo-core`/`pmo-cli` at version 0.5.0 despite `Cargo.toml` having moved to 0.5.3.

## [0.5.3] - 2026-07-12

### Added

- Dual-Licensing skeleton: LICENSE.COMMERCIAL, COMMERCIAL.md, and ENTERPRISE_FEATURES.md, documenting the licensing model for a future Enterprise Edition ahead of any actual feature split. The existing MIT LICENSE and all currently released code are unchanged; nothing in this repository is restricted by this addition.

## [0.5.2] - 2026-07-11

### Added

- Added the missing LICENSE file (MIT), matching what README and badges already claimed.
- Documented Dual-Licensing readiness assessment in ROADMAP.md.

## [0.5.1] - 2026-07-11

### Removed

- Removed the CLI terminal screenshot from the README hero section; only the pmo-macos GUI screenshot remains (renamed to docs/screenshot.png), consistent with the rest of the portfolio's README style for tools with a GUI.

## [0.5.0] - 2026-07-11

### Changed (SemVer correction)

- Renumbered the four Swift Integration phases from patch bumps (v0.1.7-v0.1.10) to minor bumps (v0.2.0-v0.5.0): each phase added real new functionality, not a bugfix, so each deserved a minor version per standard SemVer (and this project's own CLAUDE.md section 3). Old tags/releases deleted and recreated at the same commits under the corrected numbers.
- Replaced the stale hero screenshot (docs/screenshot.png), which still showed v0.1.0-era CLI output ("bootstrap check... land in v0.2.0") that stopped being true once Phase 2 shipped real subcommands.
- Added docs/screenshot_macos.png: a real screenshot of the running pmo-macos app showing devices registered via pmo-cli, proving the CLI and the app share the same SQLite data.
- Removed em-dashes from 10 documentation files (ARCHITECTURE.md, GETTING_STARTED.md, CONTRIBUTING.md, SKELETON.md, SECURITY.md, RELEASES.md, TEMPLATE_NOTES.md, docs/*.md) that an earlier portfolio-wide sweep didn't cover.
- Fixed GETTING_STARTED.md's "What you should see" sections: they still showed the old v0.1.0 bootstrap-check output and claimed "nothing written to disk", both no longer true now that pmo-cli persists to SQLite.


### Added

- Swift Integration Phase 4 (dashboard views): a new `FfiStorage` UniFFI object (`pmo-core/src/ffi_storage.rs`) exposes the SQLite-backed persistence layer to Swift, loading, mutating and saving the device/model/quota registries per call, mirroring the pattern `pmo-cli` already uses.
- `DeviceRegistry::remove_device` and `DeviceRegistry::set_device_group`: didn't exist yet, needed for the Devices view's add/remove and group assignment.
- `pmo-macos`'s four dashboard views now read and write real data through `FfiStorage` instead of session-only objects: Devices (list, register, remove, assign to a group), Models (list, register), Quotas (per-device usage bars, set limit, record inference, reset hourly/daily), Policy (load an MDM Configuration Profile via a file picker, display its gating rules).
- A shared `AppModel` (`@EnvironmentObject`) owns the single `FfiStorage` instance, pointed at a real SQLite file in Application Support, so every view operates on the same database.
- Verified end to end with `pmo-cli` and `pmo-macos` pointed at the same database file: devices registered via the CLI (a completely independent code path) showed up correctly in the running app, confirmed by screenshot.

### Fixed

- Discovered and worked around a Cargo feature-unification pitfall: building `pmo-cli` (`cargo build --workspace`) and `pmo-macos`'s bindings generator (`cargo build -p pmo-core --features ffi,persistence`) in sequence silently overwrite each other's shared `target/debug/libpmo_core.dylib` with different feature sets, breaking whichever binary was linked against the other's build. Documented in `pmo-macos/scripts/generate-bindings.sh`.

## [0.4.0] - 2026-07-11

### Added

- Swift Integration Phase 3 (app shell): a new `pmo-macos` Swift Package with a SwiftUI app (`PMOMacOSApp`), sidebar navigation across Devices/Models/Quotas/Policy, and live UniFFI calls into pmo-core (register a device or model bundle, set a quota limit, load a policy, all through the real bridge from Phase 1). Verified by actually launching the built app and screenshotting the running window.
- `pmo-macos/scripts/generate-bindings.sh` and `scripts/build.sh` regenerate the UniFFI Swift bindings and build+sign the app. Wired into CI as a new `pmo-macos` job on macos-latest.
- `pmo-macos/PMOMacOS.entitlements` declares the App Sandbox entitlement for the eventual real `.app` bundle. Not applied by the current build script: a bare `swift build` executable signed with `com.apple.security.app-sandbox` crashes with SIGTRAP on launch (no bundle ID / Info.plist for the sandbox to resolve), so real enforcement is deferred to the "Sandboxed App Container compliance" work in Phase 5.

### Changed

- Built the app as a Swift Package rather than a hand-authored Xcode project: fully scriptable with the Swift toolchain alone, matching how the Phase 1 UniFFI bridge is already built and tested in CI.
- README.md/README.de.md: mention the new `pmo-macos` app shell and its current limitations (session-only data, not yet an installable bundle).

## [0.3.0] - 2026-07-11

### Added

- Swift Integration Phase 2 (persistence layer): DeviceRegistry, ModelRegistry and QuotaEngine can now be saved to and loaded from a SQLite database (`rusqlite`, opt-in `persistence` cargo feature). Added `from_parts`/`all_limits`/`all_usage`/`set_usage` accessors needed to rebuild registries from persisted rows.
- `PolicyWatcher`: hot-reloads an MdmPolicy from a local JSON file on change (via `notify`), so an MDM-pushed Configuration Profile can be picked up without restarting the process.
- `pmo-cli` now has real subcommands backed by a SQLite database (`--db pmo.db` by default): `device list`/`register`, `model list`/`register`, `quota status`/`set-limit`. Data survives across separate CLI invocations.

### Changed

- README.md/README.de.md: updated the "How it runs" callout and Quickstart to reflect that pmo-cli now persists data and has real subcommands, replacing the outdated "nothing persists yet, in-memory only" wording.

## [0.2.0] - 2026-07-11

### Added

- Swift Integration Phase 1 (UniFFI bridge): pmo-core now exposes DeviceRegistry, ModelRegistry, QuotaEngine and PolicyEngine as thread-safe UniFFI objects behind an opt-in `ffi` cargo feature. Added `all_devices`/`all_groups`/`all_bundles` accessors needed for the future dashboard list views.
- A `uniffi-bindgen` binary target (`cargo run -p pmo-core --features ffi --bin uniffi-bindgen`) generates the Swift bindings.
- `scripts/test-swift-bridge.sh` builds the bridge, generates bindings and runs a Swift round-trip test (`pmo-core/tests/swift_bridge/main.swift`) that exercises all four UniFFI objects against real data. Wired into CI as a new `swift-bridge` job on macos-latest.

## [0.1.6] - 2026-07-11

### Changed

- Detailed the v0.3.0 "Swift Integration" roadmap milestone into concrete phases (UniFFI bridge, persistence, Xcode scaffold, dashboard views, CI/branding). Persistence, previously its own v0.2.0 milestone, is now folded into v0.3.0 so pmo-macos ships with a working SQLite backend instead of losing all data on restart.
- Removed em-dashes from ROADMAP.md headings and bullets

## [0.1.5] - 2026-07-11

### Fixed

- Corrected README hero section: only the title image and title stay centered, tagline, description and badges are now left aligned like the rest of the document

## [0.1.4] - 2026-07-10

### Fixed

- Removed em-dashes from CHANGELOG.md, replaced with colons/plain hyphens

## [0.1.3] - 2026-07-10

### Changed

- Moved the "New here? -> beginners guide" callout in README.md above the intro (previously only appeared near Requirements)

### Added

- Added the "New here?" beginner guide callout to README.de.md (was missing)

## [0.1.0] - <EARLIEST_COMMIT_DATE>

### Added

- Rust workspace with `pmo-core` and `pmo-cli` crates
- `DeviceRegistry`: register devices, create groups, assign models, query by group
- `ModelRegistry`: register versioned model bundles (`MlPackage` / `MlModelC`), find by name/ID
- `QuotaEngine`: per-device hourly and daily inference quotas with reset support
- `PolicyEngine`: MDM-sourced `MdmPolicy` enforcement (inference gate, model allowlist, profiling flag)
- `ProfilingSession` / `ProfilingStub`: wall-clock timing stubs for Core ML Profiler integration
- `OrchestratorConfig`: typed configuration with sensible defaults
- Comprehensive unit test suite (8 tests in `pmo-core::tests`)
- Bilingual README (EN / DE)
- Full documentation skeleton: ARCHITECTURE, PRIVACY, ROADMAP, CONTRIBUTING, SECURITY
- Example programs: `device_group.rs`, `model_packaging.rs`
- Scripts: `convert_model.sh`, `mdm_preflight.sh`
- MDM integration guide, AOT conversion reference, API reference
