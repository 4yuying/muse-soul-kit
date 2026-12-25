# muse-soul-kit

> Give your Meta Muse a real personality — modular `SOUL.md` templates, anti-robot tone rules, style packs, and multi-mode switching.
>
> 幫你的 Meta Muse 打造真正「不像機器人」的專屬角色：通用靈魂骨架、去 AI 味語氣規則、5 種可替換風格包、四模式切換，以及互動式捏角色 Skill。

Extracted and de-branded from **Cyrene-Agent**'s persona architecture (`soul.md`, `styles/`, `tone-rules.md`, and mode separation). Works with **any** original or custom character.

---

## Why muse-soul-kit?

When people build an AI partner in Muse, three problems happen fast:
1. It sounds like a polite customer-support bot ("Great question!", "It's not X, it's Y!").
2. Its persona collapses the moment you switch from chatting to coding or work.
3. Writing a solid `SOUL.md` from scratch takes hours.

`muse-soul-kit` separates **who your partner is** (`SOUL.md`), **how they sound** (`TONE_RULES.md` + `styles/`), and **what job they're doing** (`MODES.md`).

---

## Quick Start (3 Minutes)

### Option 0: One-Sentence Auto-Install (Recommended)
```text
Please clone https://github.com/4yuying/muse-soul-kit (or pull if already cloned), and follow skills/role-builder/SKILL.md to help me design my AI partner's SOUL.md.
```

### Option 1: Use the Interactive Role Builder Skill
1. Copy [`skills/role-builder/SKILL.md`](./skills/role-builder/SKILL.md) and paste it into your Muse chat.
2. Say: *"Help me build my AI partner's SOUL.md."*
3. Answer a few quick questions, then paste the generated text into **Identity → Soul (`SOUL.md`)**.

### Option 2: Customize the Template Yourself
1. Start from [`templates/SOUL.template.md`](./templates/SOUL.template.md).
2. Append [`templates/TONE_RULES.md`](./templates/TONE_RULES.md) to eliminate robotic phrasing.
3. *(Optional)* Mix in one style pack from [`styles/`](./styles/) (`default`, `lively`, `healing`, `focused`, `sweet`).
4. Paste [`templates/MODES.md`](./templates/MODES.md) if you want consistent persona across Chat / Work / Code / Learn.

### Persistent `custom-skills/` install
```bash
cp -r skills/* ~/workspace/custom-skills/
```

---

## Structure

```text
muse-soul-kit/
├── README.md
├── LICENSE
├── templates/
│   ├── SOUL.template.md            # Character-agnostic soul skeleton
│   ├── TONE_RULES.md               # Anti-robot phrasing & pacing rules
│   ├── VOICE_STYLE.md              # Spoken-first rules for voice mode
│   └── MODES.md                    # Chat / Work / Code / Learn separation
├── styles/
│   ├── 01_default.md
│   ├── 02_lively.md
│   ├── 03_healing.md
│   ├── 04_focused.md
│   └── 05_sweet.md
└── skills/
    ├── role-builder/SKILL.md       # Interactive Q&A to generate SOUL.md
    ├── anti-ai-tone/SKILL.md       # Self-check skill for natural phrasing
    └── action-gate/SKILL.md        # Act on defaults; stop over-asking
```

## Disclaimer
This is an unofficial project. It is not affiliated with, endorsed by, or supported by Meta. Muse is a product of Meta.

## License
MIT
