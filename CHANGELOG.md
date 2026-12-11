<p align="center"><img src="https://global.media.stux.games/logo.png" height="80" alt="Stux.Games"></p>

# Changelog

All notable changes to GameServerList are documented here.

This project is in its pre-stable stage and uses [Semantic Versioning](https://semver.org) on `0.x.y`. Its first stable
release will be its first [Date Versioning](https://datevers.ing) release (`vYY.MM.DD`, the UTC release date), and every
release after it will be too.

## v0.1.1 - 2026-12-11

### Fixed

- The Docker image builds again: it's built and run on Debian 12 (bookworm) with Rust 1.99. Debian 11's package
  mirrors no longer had the packages the image installs, so every build had been failing

## v0.1.0 - 2026-12-11

The first numbered release, after the server list had been running unversioned for Flappie Race.

### Added

- The Stux.Games release setup: `test` → `staging` → `main` branches, this changelog, `VERSION.md`,
  `CONTRIBUTING.md` and the `commit.sh`/`commit.bat` release scripts
- A CI workflow that runs the unit tests (`cargo test`) on every push and pull request

### Changed

- The README's Godot example is for Godot 4 (`WebSocketPeer`), written out in full instead of pointing at Flappie
  Race's code, and the README has the Stux.Games logo and a Versioning section
- `Cargo.toml`'s version follows `VERSION.md` (it said `1.0.0`)

### Removed

- The README's links to the Flappie Race and FlappieRaceBackend repositories, which are private now
