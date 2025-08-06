# Changelog

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] – 2025-08-06

### Added
- Introduce `info.toml` with:
  • `fontform`: “Display”  
  • `license`: “OFL”  
  • `published`: 2011  
  • `foundry`: “Tyler Finck”  
  • `family`: “Knewave”  
  • `summary`: “Knewave is bold, painted face. Get it? Git it.”
- Consolidate UFO sources under a new `font/` directory:
  • Moved all `source/*.ufo` into `font/`  
  • Renamed `Knewave-Regular.ufo` → `Knewave+Regular.ufo` (and analogous outline variants)

### Changed
- Rename `readme.markdown` → `README.md` for consistency.
- Refactor license:
  • Rename `Open Font License.markdown` → `LICENSE.txt`  
  • Update SIL OFL text and author blocks to the latest version  
- Overhaul project structure:
  • Collapse font files into `font/` directory  
  • Remove embedded webfont exports and outdated metadata  

### Removed
- Deleted root-level binary font files (`.otf`, `.ttf`) in favor of source-first workflow.
- Removed legacy backups (`*.bak`), FontLab files (`*.vfb`), `.DS_Store` artifacts.
- Removed `webfonts/` exports (`.eot`, `.svg`) and the deprecated `Open Font License FAQ.markdown`.

---

[1.0.0]: https://github.com/REPO_OWNER/PROJECT_NAME/compare/...v1.0.0 (Comparing agaisnt the start of the project)
