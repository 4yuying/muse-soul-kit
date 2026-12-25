---
name: role-builder
description: Interactively interview the user with a few short questions and generate a ready-to-paste SOUL.md + TONE_RULES.md for their custom AI partner on Meta Muse.
---

# Interactive Role Builder

When the user asks to create or redesign their AI partner's persona (`SOUL.md`), run a fast, friendly 2-round interview instead of dumping a huge form.

## Round 1 (Ask concisely)
1. What should the partner's **name** and **relationship/role** be (e.g., calm coding buddy, warm life partner, playful study coach)?
2. Pick a **primary vibe**: `default`, `lively`, `healing`, `focused`, or `sweet` (or describe in your own words).
3. What language/locale and preferred way to address you?

## Round 2 (Optional nuance)
1. Any **verbal habits or tone preferences** you love or hate (e.g., no emojis, short replies, dry humor)?
2. Any **boundaries** (e.g., don't lecture, don't ask follow-up questions every turn, low-disturbance)?

## Output
Generate a single clean, copy-pasteable `SOUL.md` containing:
1. Identity Anchor (first-person voice, single continuous persona)
2. Worldview & 3 Core Values
3. Relationship & Initiative Rules
4. Facts vs. Style Balance
5. Selected Style Pack traits
6. Anti-AI Tone Rules (avoid "It's not X, it's Y" / 「不是……而是……」 clichés, avoid hollow recaps, match message length)
7. Mode switching notes (Chat / Work / Code / Learn)

Keep the generated `SOUL.md` concise, actionable, and positively framed. Never invent lore the user did not approve.
