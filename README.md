# muse-soul-kit

**English** | [繁體中文 (台灣)](./README.zh-TW.md) | [日本語](./README.ja.md)

> Give your Meta Muse a real personality — modular `SOUL.md` templates, anti-robot tone rules, style packs, and multi-mode switching.

Extracted and de-branded from **Cyrene-Agent**'s persona architecture (`soul.md`, `styles/`, `tone-rules.md`, and mode separation). Works with **any** original or custom character.

---

## Why muse-soul-kit?

When people build an AI partner in Muse, three problems happen fast:
1. It sounds like a polite customer-support bot ("Great question!", "It's not X, it's Y!").
2. Its persona collapses the moment you switch from chatting to coding or work.
3. Writing a solid `SOUL.md` from scratch takes hours.

`muse-soul-kit` separates **who your partner is** (`SOUL.md`), **how they sound** (`TONE_RULES.md` + `styles/`), and **what job they're doing** (`MODES.md`).

> **Trigger budget tip**: Always-on rules (`anti-ai-tone`, `action-gate`, and `relationship-care`) are already folded into [`templates/SOUL.template.md`](./templates/SOUL.template.md). Their standalone skill folders are marked **optional** so they don't compete for skill triggers.

---

## Safe Installation Workflow (v0.3.1)

No scripts are executed automatically (see [`install-manifest.json`](./install-manifest.json)).

1. **Read-only inspect** (pinned release tag `v0.3.1`):
   ```bash
   git clone --branch v0.3.1 --depth 1 https://github.com/4yuying/muse-soul-kit.git
   ```
   Review `install-manifest.json`, [`docs/MERGE_MAP.md`](./docs/MERGE_MAP.md), and any file you plan to adopt.
2. **Back up** your current `SOUL.md` (e.g., copy to `SOUL.backup.md`).
3. **Preview / diff** the planned merge against your existing `SOUL.md` (keep your existing name, identity, and custom boundaries).
4. **Confirm** explicitly before saving any changes.
5. **Apply** only what you need—e.g. `SOUL.template.md`, one style from `styles/` (preview in [`docs/STYLE_EXAMPLES.md`](./docs/STYLE_EXAMPLES.md)), and optionally copy `skills/role-builder/` into `~/workspace/custom-skills/`.

### Uninstall / Rollback
- Restore your backed-up `SOUL.backup.md` over `SOUL.md`.
- Remove any copied folders from `~/workspace/custom-skills/` (`role-builder`, `anti-ai-tone`, `action-gate`).

---

## Docs & Guides
- [`docs/MERGE_MAP.md`](./docs/MERGE_MAP.md) — exact target file, order, required vs. optional status, and preservation rules
- [`docs/STYLE_EXAMPLES.md`](./docs/STYLE_EXAMPLES.md) — before/after dialogue examples across all 5 styles on the same scenarios
- [`install-manifest.json`](./install-manifest.json) — machine-readable install manifest
- [`CHANGELOG.md`](./CHANGELOG.md) — release history

## Structure

```text
muse-soul-kit/
├── README.md
├── README.zh-TW.md
├── CHANGELOG.md
├── install-manifest.json
├── LICENSE
├── docs/
│   ├── MERGE_MAP.md                # Merge targets, order & preservation rules
│   └── STYLE_EXAMPLES.md           # Before/after examples for all 5 styles
├── templates/
│   ├── SOUL.template.md            # Soul skeleton with folded always-on rules
│   ├── TONE_RULES.md               # Anti-robot phrasing & pacing rules
│   ├── VOICE_STYLE.md              # Spoken-first rules for voice mode
│   ├── VOICE_CALIBRATION.md        # Voice samples, AI-slop check & pushback rules
│   ├── SOUL_ANCHOR.md              # 5-line mid-chat re-anchor card
│   └── MODES.md                    # Chat / Work / Code / Learn separation
├── styles/
│   ├── 01_default.md
│   ├── 02_lively.md
│   ├── 03_healing.md
│   ├── 04_focused.md
│   └── 05_sweet.md
└── skills/
    ├── role-builder/SKILL.md       # On-demand interactive SOUL.md builder
    ├── anti-ai-tone/SKILL.md       # Optional standalone copy (prefer SOUL.md)
    └── action-gate/SKILL.md        # Optional standalone copy (prefer SOUL.md)
```

## Disclaimer
This is an unofficial project. It is not affiliated with, endorsed by, or supported by Meta. Muse is a product of Meta.

## License
MIT
