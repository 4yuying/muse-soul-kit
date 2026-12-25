# muse-soul-kit

[English](./README.md) | **繁體中文 (台灣)** | [日本語](./README.ja.md)

> 幫你的 Meta Muse 打造真正不像機器人的專屬角色：通用 `SOUL.md` 骨架、去 AI 味語氣規則、5 種風格包與四模式切換。

從 **Cyrene-Agent** 的人格架構去角色化整理而來，適用於**任何**原創或自訂角色。

---

## Trigger 預算小提醒

`anti-ai-tone`、`action-gate`、`relationship-care` 這類「每回合都要生效」的常駐規則，建議直接寫進 **`SOUL.md`**（已內建在 [`templates/SOUL.template.md`](./templates/SOUL.template.md)）。對應的獨立 `SKILL.md` 標為 **optional**，避免搶佔 Skill trigger 預算。

---

## 安全安裝流程（固定版本 `v0.3.1`）

本專案**不會自動執行任何腳本**（詳見 [`install-manifest.json`](./install-manifest.json)）。

1. **唯讀審查**（使用固定 tag `v0.3.1`，避免追隨浮動的 `main`）：
   ```bash
   git clone --branch v0.3.1 --depth 1 https://github.com/4yuying/muse-soul-kit.git
   ```
   先檢視 `install-manifest.json` 與 [`docs/MERGE_MAP.md`](./docs/MERGE_MAP.md)。
2. **備份**既有的 `SOUL.md`（例如另存成 `SOUL.backup.md`）。
3. **檢視 diff**：比對要合併的區塊，**保留你原本的名字、身分錨點與自訂邊界**。
4. **確認**無誤後再寫入。
5. **套用**：依 [`docs/MERGE_MAP.md`](./docs/MERGE_MAP.md) 挑選需要的模板與**單一**風格（可先看 [`docs/STYLE_EXAMPLES.md`](./docs/STYLE_EXAMPLES.md) 的 before/after 對照）；若需要互動捏角精靈，再將 `skills/role-builder/` 複製到 `~/workspace/custom-skills/`。

### 移除與回滾
- 將 `SOUL.backup.md` 覆蓋回 `SOUL.md`。
- 刪除已複製進 `~/workspace/custom-skills/` 的 `role-builder`、`anti-ai-tone`、`action-gate` 資料夾。

---

## 文件導覽
- [`docs/MERGE_MAP.md`](./docs/MERGE_MAP.md) — 各模板合併目標、順序、必填/可選與既有 `SOUL.md` 保留規則
- [`docs/STYLE_EXAMPLES.md`](./docs/STYLE_EXAMPLES.md) — 5 種風格在相同情境下的 before/after 對話範例
- [`install-manifest.json`](./install-manifest.json) — 安裝清單（無自動執行腳本）
- [`CHANGELOG.md`](./CHANGELOG.md) — 版本紀錄

## 免責聲明
本專案為非官方開源工具，與 Meta 無關，也未獲得 Meta 認可或支持。Muse 為 Meta 之產品。

## 授權
MIT
