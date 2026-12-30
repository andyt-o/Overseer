# Project Guidelines

## Current project state

This repository currently contains only a README and license; it has no `Cargo.toml`, Rust source, or test suite. Do not assume it is already a buildable Rust package, and do not invent application requirements or create a package unless the task calls for it.

## Rust development

- When a Cargo package is added, follow its `Cargo.toml`, toolchain file, existing structure, and established conventions.
- Prefer safe, idiomatic Rust and keep changes focused; add dependencies only when they are needed for the requested behavior.
- Add or update tests for behavior changes, including relevant failure cases.
- Use `rustfmt` for formatting and Clippy to identify common correctness and maintainability issues.

## Validation

- Run Cargo commands only when a `Cargo.toml` exists. Otherwise, state that Rust build and test validation is unavailable because the repository is not yet a Cargo package.
- For a Cargo package, use `cargo fmt --check`, targeted `cargo test` commands, and `cargo clippy --all-targets` as appropriate to the change.
- Do not update dependencies or `Cargo.lock` unless required by the task.