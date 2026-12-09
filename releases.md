# Releases

## Unreleased

- Declare Rust 1.88 as the minimum supported version in `rust-version`, the version the Bake development tooling requires: with an older version, Cargo's version-aware resolver selected two `bake` versions for the private task package, which then failed to build.

## v0.1.1

- Derive the `base-design-author` and `base-design-review` skill names from the package and filename, instead of repeating them in front matter. Installed names are unchanged.
- Declare Rust 1.87, the Base default, as the minimum supported version in `rust-version`.

## v0.1.0

- Publish as `base-design` in the `base-rs` organization, with package versions starting at 0.1.0.

- Define project-owned `design/*.md` requirements and provide skills for authoring them and reviewing plans and changes against them.
