---
sessionId: session-261221-171811-177n
---

# Requirements

### Overview & Goals
Plan a TypeScript-first monorepo for statistical analysis of GRID esports event data, with a static web app deployed to Cloudflare Pages. Start by profiling the official hackathon data; use ONNX Runtime Web only if the analysis produces or requires a compatible ONNX model.

### Scope
- **In scope:** data/schema discovery, browser-side parsing and feature/statistic calculation, a TypeScript web app, a typed adapter around `onnxruntime-web`, and publishing the approved implementation to the repository's configured GitHub remote.
- **Out of scope initially:** a Rust crate, server-side inference, a live GRID API integration, and publishing GRID data or models.

### Functional Requirements
- Import explicitly selected local GRID files; keep raw event feeds and derived data out of the public Pages deployment.
- Preserve event order and handle reversal/undo events when replaying feeds.
- Run a compatible ONNX model in the browser with WebAssembly CPU as the baseline; treat WebGPU as an optional, feature-detected acceleration path.
- If no suitable ONNX model exists, keep statistical calculations in TypeScript and defer actual ONNX inference rather than treating event feeds as models.
- Publish only reviewed project files to the configured GitHub repository; exclude GRID feeds, derived restricted data, and unauthorized model artifacts.

### Data Use Constraints
The [official starter repository](https://github.com/cloud9esports/stl-hackathon-2026-grid-starter) describes hackathon-only, non-redistributable data and explicitly says not to commit the feeds or extracted copies. Process local user-selected files; do not expose GRID data or derived results through the public site unless the event terms explicitly permit that use.

### Cloudflare Target
Honor the requested Cloudflare Pages target. Cloudflare currently recommends Workers with Static Assets for new sites; reassess only if the hosting requirement is flexible. Pages currently limits an individual static asset to 25 MiB, so do not assume a model can be bundled as a Pages asset.

# Technical Design

### Current Implementation
The repository has a README, license, `.idea` settings, and `.junie/guidelines.md`; it has no application source, package manifest, `Cargo.toml`, or local GRID data. The Junie guidelines currently describe a Rust-oriented empty repository, so they should be updated if the TypeScript workspace is created. There are no existing application patterns to extend. Git is configured with `origin` at `https://github.com/andyt-o/Overseer`, and local `main` tracks `origin/main`; `.idea/` and `.junie/` were untracked when inspected and must be reviewed before staging.

The official GRID starter data is distinct from the Central Data GraphQL API: the starter lists 857 VALORANT and 745 League of Legends series feeds as compressed JSONL, six CSV metadata tables, and VALORANT ability-position supplements. A series feed is event-oriented and may contain reversal events; the actual feed schema and analysis features still need inspection from representative files. References: [GRID data starter](https://github.com/cloud9esports/stl-hackathon-2026-grid-starter), [GRID data quickstart](https://grid.helpjuice.com/cloud9-x-jetbrains-hackathon/hackathon-data-quickstart), [Central Data API](https://grid.helpjuice.com/en_US/cloud9-x-jetbrains-hackathon/what-is-the-central-data-api).

### Key Decisions
- Keep authored application and data-processing code in TypeScript; use `onnxruntime-web` for ONNX execution rather than introducing a Rust/WASM toolchain. TypeScript is the host/integration layer, while ONNX Runtime Web is the inference runtime.
- Keep parsing, feature extraction, inference, and display in the browser initially. Pages serves the app shell only; there is no server-side data proxy or exposed GRID credential in the first version.
- Treat the ONNX model and its input/output tensor contract as discovery outputs, not assumptions. Use TypeScript statistical calculations when no suitable model is available.
- Keep a clear boundary between `packages/grid-data` and `packages/inference` so Rust/WASM could be benchmarked later without changing the UI if a measured need emerges.

### Architecture Diagram
```mermaid
graph LR
  G[User-selected GRID files] --> W[Browser analysis worker]
  W --> P[TypeScript parsing and features]
  P --> O[ONNX Runtime Web]
  M[Permitted local ONNX model] --> O
  O --> U[Pages app UI]
  A[Cloudflare Pages static assets] --> U
```

### Contracts and Components
Define contracts only after inspecting real sample feeds:
- `GridSeriesFeed` and `NormalizedEvent` for a series and its ordered events, including reversal semantics.
- `FeatureVector` for the derived statistical/model inputs.
- `ModelContract` for ONNX input/output names, shapes, and element types.
- `packages/grid-data` parses local compressed JSONL and metadata CSVs, normalizes events, and derives features.
- `packages/inference` owns model loading, contract validation, `InferenceSession` lifecycle, and a CPU fallback; browser WebGPU support is optional and compatibility-tested.
- `apps/web` provides local-file selection and presents results. Use a browser Worker for CPU-heavy feed processing to keep the UI responsive.

### Proposed File Structure
- `pnpm-workspace.yaml`, root `package.json`, and shared TypeScript configuration for the monorepo.
- `apps/web/` for the static TypeScript app and Pages build output.
- `packages/grid-data/src/` and `packages/grid-data/tests/` for feed parsing, normalization, features, and synthetic fixtures.
- `packages/inference/src/` and `packages/inference/tests/` for the ONNX Runtime Web adapter and model-contract tests.
- Update `README.md`, `.gitignore`, and `.junie/guidelines.md` with workspace, Pages, validation, and external-data handling instructions. Keep the GRID starter checkout outside this repository (for example, in a sibling directory); do not copy it into the monorepo.

### Risks
- No sample feed or ONNX model is present in the workspace; feature definitions, decompression choice, and model compatibility cannot be finalized until the data audit.
- ONNX Runtime Web provider support varies by browser; use WASM CPU as the baseline and test WebGPU separately. Pages' 25 MiB per-asset limit may rule out hosting a model file.
- The GRID license restricts redistribution and post-hackathon/commercial use. Keep the source dataset external and avoid public delivery of restricted data, trained models, or derived results without explicit permission.

# Testing

### Validation Approach
- Use synthetic, non-GRID fixtures in the repository; use representative licensed feeds only from the separate local data checkout and never commit them.
- Validate the Pages build and verify that its output contains no GRID feed, decompressed copy, or unauthorized model artifact.

### Key Scenarios
- Parse a compressed series feed in sequence order, normalize event envelopes, and correctly apply an undo/reversal event.
- Join relevant metadata and derive a small, documented feature/statistic set whose expected results are asserted using synthetic fixtures.
- Load a compatible small ONNX test model through `onnxruntime-web`, validate input/output tensor contracts, and run the WASM CPU path.
- Exercise WebGPU only when available; verify a graceful CPU fallback when unavailable or unsupported.
- Confirm local GRID input is not uploaded or embedded in the deployed Pages assets.

# Delivery Steps

###   Step 1: Profile GRID data and define the analysis contract
A data profile and initial feature/model contract exist without adding GRID data to the project repository.
- Inspect representative `val/` or `lol/` compressed JSONL feeds and the relevant `meta/*.csv` tables from the official starter checkout kept outside the project.
- Record event-envelope structure, sequence ordering, reversal events, session/caveat handling, and candidate statistical features; distinguish Central Data GraphQL metadata from feed content.
- Verify the hackathon license boundaries and define local-only input and demo-output behavior before any Pages deployment uses real data.
- Decide whether the desired statistical work is direct TypeScript calculation or whether a real, compatible ONNX model and tensor contract are available.

###   Step 2: Scaffold the TypeScript monorepo and Pages app
A TypeScript workspace builds a data-free static app shell for the requested Pages deployment.
- Add a root workspace manifest, package scripts, shared TypeScript configuration, and `apps/web`, `packages/grid-data`, and `packages/inference` boundaries.
- Set the Pages build output to the web app's static build; do not add a Functions backend, GRID dataset, or model weights by default.
- Update `README.md`, `.gitignore`, and `.junie/guidelines.md` to document the workspace, local external data path, license restrictions, and validation commands.
- Verify type-check/build scripts and inspect output for accidental data or unauthorized model files.

###   Step 3: Implement local GRID parsing and TypeScript statistics
The browser can process user-selected permitted GRID files and display baseline statistics without transmitting the feed.
- Implement the `packages/grid-data` contracts from the observed sample schema for compressed JSONL, ordered event replay, reversals, metadata joins, and feature extraction.
- Add a browser analysis Worker and local-file input in `apps/web`; keep large parsing work off the UI thread.
- Implement the initial statistical calculations in TypeScript unless Stage 1 confirms a concrete ONNX-model requirement.
- Cover parsing, reversal, and feature cases with synthetic fixtures and verify the app performs no GRID-data network upload.

###   Step 4: Add ONNX Runtime Web inference and browser validation
A model-compatible inference adapter runs locally in the browser with a tested CPU baseline and optional acceleration.
- Add `onnxruntime-web` integration in `packages/inference` only after a model artifact and input/output contract are identified.
- Validate tensor names, shapes, and types; load only an authorized local model or an artifact explicitly permitted for the demo, not GRID feeds or trained artifacts that the license restricts from distribution.
- Run an ONNX smoke test on the WASM CPU provider, feature-detect and test WebGPU where supported, and verify fallback behavior.
- Check the Pages build against the current 25 MiB per-static-asset limit; do not bundle a larger or unauthorized model.

###   Step 5: Publish the approved implementation to GitHub
The reviewed, data-safe project changes are pushed to the existing `origin` remote on `main`.
- Review the working tree and stage only intended source, configuration, documentation, and synthetic-test files; decide explicitly whether `.idea/` settings belong in the repository.
- Verify no GRID source feeds, extracted/derived restricted data, credentials, or unauthorized model artifacts are included in the commit.
- Commit and push the approved changes to `origin/main`, then verify the remote branch contains the intended commit.