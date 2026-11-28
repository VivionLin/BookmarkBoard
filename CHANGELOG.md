# Changelog

All notable changes to this project will be documented in this file.

## [1.1.0] - 2026-11-28

### Added

- 'Copy Link' in the bookmark context menu (one click, URL to clipboard)
- 'Update Link' in the bookmark context menu (prompt pre-filled with current URL)
- Context menu order for bookmarks: Copy Link, Rename, Update Link, Delete
- Localized new strings for en, zh_CN, zh_TW, ja

### Fixed

- Drag & drop now inserts at the exact hovered position instead of snapping to the first or last slot (the drop-zone hit-test treated the wrapping card grid as a single vertical column)
- Dropping before the first bookmark of a root folder now lands at the right index

---

## [1.0.0] - 2026-04-06

### Added

- Visual Board Layout: Initial release featuring a visual workspace for Chrome bookmarks.
- Drag & Drop: Ability to reorder bookmarks and folders directly on the board.
- Theme Engine: Support for 10+ built-in themes including Cyberpunk, Hacker, and Frosted Glass.
- Context Menu: Right-click functionality to add, rename, or delete bookmarks and folders.
- Quick Search: Real-time filtering of bookmarks with a dedicated search status indicator.
- Localization: Support for English, Japanese, and Chinese (Simplified/Traditional).
