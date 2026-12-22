# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [2.0.0] - 2026-12-22

### Changed

- The major version follows the Blackcube 2.0.0 packages.

### Fixed

- The loaded sets are cached per family, size and type: `Svg::icon()->solid('eye')` throws `Icons file not found: solid/normal` every time, even once a Heroicons solid icon has been rendered in the process.

## [1.1.1] - 2026-12-07

### Changed

- The `blackcube` logo is the final Blackcube mark, on the viewBox `0 0 128 127.98`: seven `<path>`, each carrying its own colour (`#FF4400`, `#00BBFF`, `#181B1E`), the two trails of each coloured shape at an `opacity` of `0.25` and `0.15`.

## [1.1.0] - 2026-12-02

### Changed

- The `blackcube` logo is the new Blackcube mark: three squares, each `<path>` carrying its own colour (`#FF4400`, `#00BBFF`, `#000000`), on the viewBox `0 0 140.35 139`. It no longer follows the text colour.
- The `blerp` logo is the new Blerp mark, on the viewBox `0 0 339 339`: the check mark and the left strokes take the text colour (`stroke="currentColor"`), the four right strokes take the Tailwind classes `stroke-neutral-*` and their `dark:` variants.

### Removed

- The `blackcube-name` logo.
- The `bleet` logo.

## [1.0.0] - 2026-10-25

Initial release.
