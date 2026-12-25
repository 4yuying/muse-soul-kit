# Template Merge Map

Use this map when merging `muse-soul-kit` assets into an existing or new Meta Muse `SOUL.md`.
**Always back up your existing `SOUL.md` first** and review the proposed diff before saving.

| Asset | Target File / Section | Recommended Order | Status | Merge & Preservation Rule |
| --- | --- | --- | --- | --- |
| [`templates/SOUL.template.md`](../templates/SOUL.template.md) | `SOUL.md` (Top / core sections 1–7) | 1 | **Required** (for new setup) | Copy structure and replace `[...]` placeholders. If `SOUL.md` already exists, **keep your existing identity, name, and custom boundaries**—only add missing sections. |
| Starter preset (`muse-partner-hub/presets/*.md`) | `SOUL.md` (Identity + Core Values seed) | 1 (alternative) | Optional | Pick one preset *instead of* starting from a blank `SOUL.template.md`. Never stack multiple presets. |
| `styles/01_default.md` – `05_sweet.md` | `SOUL.md` (Style section, middle) | 2 | Optional (pick **1**) | Choose **one** style pack only. Replace an old style block rather than appending a second conflicting style. |
| [`templates/MODES.md`](../templates/MODES.md) | `SOUL.md` (Modes section, after Style) | 3 | Optional | Append only if you use Chat, Work, Code, and Learn with the same partner. Preserve any task-specific rules you already wrote. |
| [`templates/VOICE_STYLE.md`](../templates/VOICE_STYLE.md) | `SOUL.md` (Voice Mode subsection) | 4 | Optional | Include only if you use Muse voice/audio mode. Keep clear that it applies strictly to **spoken** replies, not typed Markdown reports. |
| [`templates/VOICE_CALIBRATION.md`](../templates/VOICE_CALIBRATION.md) | `SOUL.md` (above `TONE_RULES.md`) | 5 | Optional (**High ROI**) | Add 2–3 real voice samples + trade-off pushback rules (inspired by `blader/humanizer`, MIT). |
| [`templates/TONE_RULES.md`](../templates/TONE_RULES.md) | `SOUL.md` (Very bottom) | 6 | **Recommended** | Place last so phrasing rules stay crisp. If you already banned specific phrases, merge lists instead of deleting yours. |
| [`templates/SOUL_ANCHOR.md`](../templates/SOUL_ANCHOR.md) | In-chat paste (30+ turns) | — | Optional | Do not duplicate into `SOUL.md`; paste directly into long chats only when voice drifts. |

## Existing `SOUL.md` Preservation Rules

1. **Never overwrite personal identity or boundaries**: keep your partner's name, relationship framing, language/locale, and hard safety rules untouched.
2. **Deduplicate overlapping rules**: if `TONE_RULES.md` or the always-on rules inside `SOUL.template.md` (`anti-ai-tone`, `action-gate`, `relationship-care`) are already pasted in `SOUL.md`, **do not** also enable their standalone optional `SKILL.md` copies.
3. **One change set at a time**: preview the diff after merging, save a backup copy (`SOUL.backup.md`), and roll back immediately if the voice feels off.
