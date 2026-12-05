# Changelog

All notable changes to Liber are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.0.0] - Unreleased

First stable version.

### Added
- Import of several URLs at once (one per line) into the same comic, with per-link failure reporting, a 300-image limit per link, cancellation and clipboard prefill.
- Keyboard shortcuts: Ctrl+O (add images or pick the PDF), Ctrl+S (generate the EPUB), Esc (cancel the running task).
- Session memory: window size, mode and screen are restored on launch.
- Portuguese and English README (`README.md` and `README.pt-BR.md`).
- `liber.__version__`, also sent in the URL importer's User-Agent.

### Changed
- New empty-state drop cards, an in-body loading card, an in-body error card (replacing the error dialog) and a restyled link-import dialog with per-line validation.
- Secondary text color darkened to meet 4.5:1 contrast.
- The project, package, executable and release files are now named **Liber** (`python -m liber`, `Liber-<system>-<arch>.zip`). The Python package `conversor` became `liber`.
- The source archive inside each release ZIP is now `source-code.zip` (was `codigo-fonte.zip`), and release ZIPs also include `README.pt-BR.md`.
- Window and temporary-folder settings use the `Liber` name; preferences saved by earlier builds under `ConversorEPUB` are not migrated and fall back to defaults.
- Stability, UI polish and EPUB quality fixes, and a larger test suite, from the bughunt branch (`bughunt/estabilidade-ui-multilink`).
- CI installs the Qt system libraries on Linux, runs a minimum-dependencies check, and attaches builds to tagged releases.

### Fixed
- Improved image orientation handling (EXIF rotation and mirroring).
- Relative image paths in URL imports resolve from the final address after redirects.

### License
- AGPL-3.0-only, unchanged.

[1.0.0]: https://github.com/k3v1nn/liber/releases/tag/v1.0.0
