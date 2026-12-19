# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.1.0] - 2026-09-08

First public release. Editor, CLI, HTML import, and MCP work landed between 2026-09-06 and 2026-09-08.

### Added

- Browser editor for SwiftUI screens on iPhone-sized frames (393×852 pt): drag-and-drop parts, multiple screens, undo/redo, layers, keyboard shortcuts, JSON save/open, and localStorage autosave. No backend and no account.
- 32 native-looking parts, including buttons, fields, bars, lists, alerts, sheets, menus, steppers, date pickers, maps, and charts. Icons are stored as SF Symbols names and drawn on the canvas with Lucide lookalikes.
- Screen linking with push, iOS 26 zoom, sheet, full-screen cover, or no transition. The preview supports tap-through navigation, tab items, list rows, and alert/sheet presentations.
- Theme controls for accent color, light/dark appearance, default or capsule shapes, and system font designs (rounded, serif, monospaced).
- English and Chinese UI, plus a prompt brief for either language that targets a modern SwiftUI baseline (iOS 26, with optional iOS 27 notes).
- Alignment guides, magnetic snapping, a row-model Tidy action, and an Align section for one or more selected parts.
- Share links (`#sw=`) and [public/agent.md](public/agent.md) so a coding agent can sketch a design and hand back a link.
- Optional system chrome on a screen (status bar and home indicator), screen backgrounds, and workspace-level parts that stay off the prompt and preview.
- Canvas zoom presets, middle-button pan, and view-only canvas appearance settings.
- CLI (`swiftui-canvas`) with `import`, `check`, `tidy`, `prompt`, `open`, and `preview`.
- Rule-based HTML extractor that turns a static page, file, or URL into a draft document with a confidence-tagged decision report.
- MCP server (`swiftui-canvas-mcp`) with five tools: `import_html`, `check_doc`, `tidy_doc`, `build_prompt`, and `open_preview`.
- GitHub Actions CI (typecheck, tests, static build, CLI bundle, MCP bundle) and GitHub Pages deployment of the editor.
- `CHANGELOG.md`, `CONTRIBUTING.md`, and a tag-triggered GitHub Actions release workflow that publishes the CLI and MCP bundles.

### Notes

- Multi-page site splitting (translator milestone M4) is specified in [docs/translator.md](docs/translator.md) and is not part of this release.
- Live editor: https://jason2be.github.io/SwiftUI-Canvas/
