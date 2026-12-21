# Changelog

All notable changes to this project will be documented in this file.

## [1.1.0] - 2026-12-21

### Added

- Reverse-proxy support for web-server
- New (no)SketchEngine backend using [`within` and  `containing`](https://www.sketchengine.eu/documentation/cql-within-containing/) operators for faster translated queries.
- New CWB backend merging common prefixes of query alternatives for smaller query sizes and minor execution speed improvements of translated queries.
- Function in the Python package that does the entire translation as a single call.

### Changed

- Dependency management of the Python package, making it so that you can install the CLI without pulling web dependencies.

### Fixed

- Absolute paths in some of the HTML causing problems for some loaded resources.

## [1.0.0] - 2026-07-27

### Added

- Support for (no)Sketch Engine as a target
- Multiple corpora can be configured on one server
- Tutorial and documentation
- Permanent logging
- Pre-built docker images
- Translated queries can be used to search external systems

### Changed

- Web-client is now configurable to work with (no)Sketch Engine and Korp

## [0.2a1] - 2026-03-30

### Added

- Support for dep_search as an input language

### Fixed

- Port conflict for the web-server on macOS

## [0.1a1] - 2025-11-10

### Added

- Support for Corpus Workbench as a target
- Support for Grew as an input language
- Support for deptreepy as an input language
- Support for underspecified CoNLL-U files as an input language
- Web-client integrated with Korp

