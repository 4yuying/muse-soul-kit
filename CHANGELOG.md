# Changelog

All notable changes to `muse-soul-kit` are documented in this file.

## [0.3.1] - 2026-12-25

### Added
- Traditional Chinese voice samples and Chinese AI-slop word list in `templates/VOICE_CALIBRATION.md`.
- Traditional Chinese 5-line version and post-compaction placement note in `templates/SOUL_ANCHOR.md`.
- `README.ja.md` and unified EN / zh-TW / JA language-switcher header.
- Release checksums published as `SHA256SUMS.txt` on the `v0.3.1` GitHub Release.

## [0.3.0] - 2026-12-25

### Added
- `templates/SOUL_ANCHOR.md` — 5-line mid-conversation re-anchor card to restore persona & tone after 30+ turns without re-pasting all of `SOUL.md`.
- Updated `docs/MERGE_MAP.md`, `install-manifest.json`, and READMEs.
- Release checksums published as `SHA256SUMS.txt` on the `v0.3.0` GitHub Release.

## [0.2.0] - 2026-12-25

### Added
- `templates/VOICE_CALIBRATION.md` with Voice Sample matching, expanded AI-slop tell checklist (inspired by `blader/humanizer`, MIT), and conviction trade-off / pushback rules.
- Updated `docs/MERGE_MAP.md` and `install-manifest.json` with `VOICE_CALIBRATION.md`.
- Release checksums published as `SHA256SUMS.txt` on the `v0.2.0` GitHub Release.

## [0.1.1] - 2026-12-25

### Added
- GitHub Actions CI (`.github/workflows/ci.yml`) checking `install-manifest.json`, `SKILL.md` frontmatter, `## When NOT to use` sections, and relative Markdown links.
- Release checksums published as `SHA256SUMS.txt` on the `v0.1.1` GitHub Release.

## [0.1.0] - 2026-12-25

### Added
- Character-agnostic `templates/SOUL.template.md` with folded always-on rules (`anti-ai-tone`, `action-gate`, and `relationship-care` cues) and optional `Own Daily Rhythm`.
- `templates/TONE_RULES.md`, `templates/VOICE_STYLE.md`, and `templates/MODES.md` (Chat / Work / Code / Learn).
- Five replaceable style packs under `styles/` (`default`, `lively`, `healing`, `focused`, `sweet`).
- `docs/MERGE_MAP.md` describing merge targets, order, required vs. optional assets, and existing-`SOUL.md` preservation rules.
- `docs/STYLE_EXAMPLES.md` with shared-scenario before/after dialogue examples for all 5 styles.
- Skills: `role-builder` (on-demand), `anti-ai-tone` (optional), and `action-gate` (optional), each with `When NOT to use` boundaries.
- `install-manifest.json`, safe 5-step install workflow, uninstall/rollback instructions, and `README.zh-TW.md`.
