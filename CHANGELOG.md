# Change Log

All notable changes to the "ayame-nakiri" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## [1.2.0] - 2026-12-02

### Added
- Git decorations in the explorer (added, modified, deleted, untracked, ignored, conflicting)
- Overview ruler and minimap markers for errors, warnings and changes
- Marketplace gallery banner

### Changed
- Blue accent (`#88a8d8`) now sampled from Karma & Shiranui on the official character sheet
- Find matches use translucent gold
- Problems icons are colored by severity
- Title bar and command center text in gold for readability
- Terminal red and yellow match the theme palette

### Accessibility
- Red error text and icons are now `#ef6170` (WCAG AA on all backgrounds)
- The signature red `#b82231` is kept by design for backgrounds, cursors, breakpoints, active links and settings headers (below AA contrast)
- Line numbers, inactive title bar, chat line counts and terminal blue, magenta and bright black now meet contrast minimums

### Fixed
- Input placeholders were indistinguishable from typed text
- Selected text was dimmed
- Hover and selection looked identical in lists
- Low-contrast remote indicator in the status bar
- Default purple status bar when no folder is open
- Harsh white menu separators, loud info validation messages, opaque peek-view highlights

## [1.1.0]

- Refined UI palette, updated preview, improved consistency

## [1.0.0]

- Initial release
