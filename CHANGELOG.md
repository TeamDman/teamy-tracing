# Changelog

## 0.3.1 — 2026-11-26

- Align the library, comparison and viewer with the Facet family that supports Jiff 1.

## 0.3.0 — 2026-11-17

- Preserve LiLiQ-R-1.1 licensing and provenance for extracted CT capture/report/viewer source, include both original license texts, and declare cumulative MPL-2.0 AND MIT AND LiLiQ-R-1.1 package licensing.

- Extract report-aware live capture, structured records and shared application-owned buffers from Cloud Terrastodon; keep sink routing, subscriber installation and retention policy explicit.
- Add optional `eyre` report retention with original handlers and typed causes, sanitized terminal styling, and weak buffer ownership to prevent span/subscriber cycles.
- Add reusable optional egui live-log and diagnostic views, full plain-text Copy error, severity/text filters and buffer-owned eviction without a second history.
- Update the widgets and headless tests to egui 0.36.2. The synthetic viewer uses its own Cargo manifest with eframe 0.36.2 and glow. Run it by manifest path in place of the former synthetic-viewer feature.
- Extend maintainer feature-matrix checks while retaining no-Serde assertions for the default and capture/eyre runtime graphs.


## 0.2.3 — 2026-11-17

- Align exact Facet-family dependencies with borrowed PathBuf proxies and safe reflection inspection; preserve the existing lifecycle and logging APIs.


## 0.2.2 — 2026-11-16

- Use exact Facet rc.9 and JSON rc.11 dependencies, including the isolated comparison workspace. Retain Format and Value rc.10 and the existing formatter/writer APIs.
- Adopt shared nongeneric enum metadata without changing logging behavior.


## 0.2.1 — 2026-11-06

- Update exact owned registry dependencies to teamy-facet rc.8 and
  JSON/format/value rc.10, including the isolated upstream comparison workspace.
- Public APIs and first-party formatter/writer implementation are unchanged.

## 0.2.0 — 2026-10-27

- Rename the public JSON layer constructor from `layer` to `json_layer`.
  Update callers to `teamy_tracing::json_layer(writer, diagnostics)`.
- This pre-1.0 minor release intentionally removes the ambiguous old name;
  no alias is retained. Existing 0.1 requirements remain on the 0.1 release line.
- Formatting, writer behavior, public generic bounds and dependency pins are unchanged.

## 0.1.0 — 2026-10-24

- Facet JSON event/span formatting using upstream tracing-subscriber interfaces.
- Typed scalar fidelity, span updates, explicit parent/root handling and independent
  per-layer filtering, with validated span rendering reuse.
- Supplied writers, whole-record locking, fail-stop delivery and diagnostic counters.
- Exact owned registry dependency family: teamy-facet rc.7 and JSON/format/value rc.9.
- Strict validation of externally changed span caches before raw JSON reuse, plus
  documented shared-span diagnostic attribution and observational inspect semantics.
- Linux source/package qualification, executable API/startup examples and documented
  performance limits. The Windows x86_64 MSVC release gate passed with 36 behavioral
  tests, one API doctest, two upstream comparisons, strict Clippy, formatting,
  warning-free rustdoc, both runnable examples and a no-Serde normal/build graph.

Native Tracy/cancellation and actual consumer startup integrations are outside the
qualified release scope.
