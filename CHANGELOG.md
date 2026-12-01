# Changelog

All notable changes to **Hypnotic Copper** will be documented in this file.

## [1.7.2] - 2026-12-01

### Added

- Palette amber for the Agents window's "needs input" marker in all three variants.

### Changed

- A slightly stronger current-line highlight in Metal.

## [1.7.1] - 2026-11-11

### Changed

- No background behind the active Activity Bar icon; the copper icon marks it in every variant.
- A subtle current-line highlight in Glow.
- Comment-colored Markdown block quotes with a copper `>` marker.

## [1.7.0] - 2026-11-10

### Added

- Colors for the VS Code modern UI's connected tabs, Activity Bar items, and card surfaces.
- Hover colors for the Status Bar's solid error and warning chips.
- The namespace color for Markdown inline code, and palette colors for charts.
- A hero image and a recommended setup section in the README.

### Changed

- A single copper bottom line and a visible outline mark the active editor tab, with or without the modern UI, on a tab strip in the window frame color.
- More saturated syntax colors in Metal and Glow for strings, types, namespaces, and functions.
- Tab hover is now a neutral tint and gray line, so it is no longer mistaken for the active tab.
- A neutral gray pinned-tab separator instead of copper.

### Fixed

- Nearly invisible notebook cell editors in all variants, and faint focus rows and diff regions in Glow.

## [1.6.2] - 2026-10-28

### Changed

- Made Dark one step darker, with one shared surface for the editor, Side Bar, and Activity Bar and a darker window frame.

### Fixed

- C++ word operators (such as `sizeof`, `delete`, and `static_cast`) now use the copper keyword color instead of the operator color.

## [1.6.1] - 2026-10-27

### Fixed

- Python and Starlark word operators (`and`, `or`, `not`, `in`, `is`) now use the copper keyword color instead of the operator color.

## [1.6.0] - 2026-10-16

### Added

- Rebuilt every color on twelve 12-step color ramps with named roles, cutting Dark from 101 to 45 base colors.
- Solid error and warning chips in the Status Bar.
- Terminal colors that follow the palette, with consistent Bazel output colors.

### Changed

- Copper focus, indicators, and links in Metal, matching Glow and Dark.
- Emerald success and azure info and modified colors, distinct from strings and namespaces.
- Lighter primary buttons in the light themes, a shared Status Bar copper, and a clearly lighter unfocused Status Bar.
- Three border strengths, slightly darker muted text in the light themes, icons that match code colors, and brackets drawn from the palette.

### Fixed

- Fixed interface text below WCAG AA contrast (sidebar titles, section headers, inactive tabs, Quick Open, and several Metal panels), plus near-invisible terminal black in Glow and Dark.

## [1.5.0] - 2026-10-15

### Added

- Set modern UI colors for the active activity-bar item, tab hover, and sash grip.

### Changed

- Gave Metal and Glow one shared syntax palette, calming Glow's loud purple and returning copper to the lead in Metal.
- Separated Dark's namespaces from its functions, and Metal's comments from its numbers.
- Gave warnings and errors their own colors, apart from numbers and copper keywords, with a shared crimson error in the light variants.
- Rebuilt the bracket-pair colors on one copper-led hue pattern that meets WCAG AA in every variant.

### Fixed

- Fixed below-AA bracket colors, number/warning color collisions, Metal's offset bracket guides, Glow's invisible active activity-bar item, faint hover states, and a low-contrast sash grip.

## [1.4.1] - 2026-10-14

### Fixed

- Reduced the extension icon to meet the Visual Studio Marketplace's 1024 KB icon size limit.

## [1.4.0] - 2026-10-14

### Added

- Added decorator, deprecated-symbol strikethrough, and Pylance `self`/`cls` and built-in constant colors.

### Changed

- Aligned TextMate and semantic token colors so tokens no longer change color when a language server loads.
- Gave each variant one type color for all type-like symbols and a consistent Blue Steel and bronze, and updated the README palette to describe colors by role.
- Changed Metal's Python docstrings to its comment color, matching Glow and Dark.

### Fixed

- Fixed Dark constants blending into keywords, C++ primitive types rendering as invalid code, Glow's navy Python strings, below-AA search line numbers, and invisible `region.whitish` text on light variants.

## [1.3.0] - 2026-10-14

### Added

- Added Visual Studio Code modern UI support with a unified neutral window frame, borderless floating cards, and a quieter unfocused-window state across all three variants.

### Changed

- Rebuilt the copper accents of all three variants on a single burnished copper ladder, replacing Dark's many one-off copper shades.
- Lightened the Status Bar copper, darkened its hover states, and made the debugging Status Bar bright yellow.
- Merged the title bar into the window frame and restyled the command center as a floating pill.
- Raised Metal's Status Bar, button, menu, link, and command center contrast to WCAG AA.

### Fixed

- Fixed amber terminal ANSI blue in Glow and Dark, non-yellow chart yellow, and below-AA button hover contrast.

## [1.2.4] - 2026-08-15

### Added

- Added dedicated Go, YAML, and Markdown syntax rules across all three variants.

### Changed

- Rebuilt Metal's syntax palette for WCAG AA contrast and clear separation between neighboring token colors, while preserving its blue-gray background and focus accent.
- Cleaned up scope conflicts and dead rules across all three variants.

### Fixed

- Fixed a stray non-palette color in Glow's C++ return-keyword highlighting.

## [1.2.3] - 2026-08-06

### Added

- Added explicit Starlark and Bazel highlighting for callable names, keyword arguments, and function parameters across all three variants.

### Changed

- Improved Metal's function, string, and terminal ANSI contrast while preserving its blue-gray backgrounds and copper accents.

### Fixed

- Separated terminal warning annotations from the red reserved for errors, including bright-color terminal output.

## [1.2.2] - 2026-08-05

### Fixed

- Improved ignored Git resource readability across all three variants.

## [1.2.1] - 2026-08-05

### Added

- Added palette-specific compact Status Bar hover backgrounds across all three variants.

### Changed

- Refined Metal's copper accents across inputs, lists, scrollbars, buttons, and Status Bar interactions.

## [1.2.0] - 2026-08-05

### Added

- Expanded workbench and TextMate token coverage across Metal, Glow, and Dark.
- Added Markdown screenshots for all three variants.

### Changed

- Reworked Metal with soft blue-gray surfaces, navy text, blue interaction states, and restrained copper foreground accents.
- Removed italic styling and updated token rule metadata across all variants.
- Migrated deprecated theme colors and corrected overlay transparency.
- Refreshed the Python and C++ screenshots for the current palettes.

### Fixed

- Removed unsupported token backgrounds and eliminated VS Code color-theme schema warnings.

## [1.1.1] - 2026-07-13

### Added

- Added Hypnotic Copper Glow screenshots.

### Changed

- Refined README wording for the current Metal, Glow, and Dark lineup.

## [1.1.0] - 2026-07-13

### Added

- Added Hypnotic Copper Glow as a crisp white light variant.

### Changed

- Removed dark theme terminal ANSI overrides so terminal tools keep native signal colors.
- Refined dark theme copper accents and remote status bar colors.
- Aligned theme color keys and token structures across Metal, Glow, and Dark.

## [1.0.0] - 2026-07-09

### Added

- Initial release
- Hypnotic Copper Metal theme
- Hypnotic Copper Dark theme
- Semantic token highlighting
- Copper-inspired UI accents
- Refined terminal and GitLens integration
