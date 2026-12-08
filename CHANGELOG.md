# Changelog

All notable changes to this project are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-08

### Added

- Two-page static site: a gallery of four Mondrian plates and an interactive particle field.
- Color reaction rule: red + blue → yellow, red + yellow → blue, blue + yellow → red.
- Reaction rings and motion trails as a visual record of events.
- Hidden accessibility labels and keyboard controls.

### Changed

- Unified palette, 80px grid and paper background across both pages.
- Replaced the gallery's typography and shadows with a silent plate composition.
- Moved all static assets into `assets/`.

### Fixed

- Dead time-step slider and missing time scaling in gravity.
- HiDPI coordinate mismatch that spawned and bounced particles outside the visible field.
- Broken cover image, unloaded font and duplicated transform on the navigation tab.
- Motion trails obscuring the grid; the grid is now drawn on the canvas.
