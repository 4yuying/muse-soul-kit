# muse-soul-kit

[English](./README.md) | [繁體中文 (台灣)](./README.zh-TW.md) | **日本語**

> Meta Muse に自然な人格を与えるモジュール集 — `SOUL.md` テンプレート、AI っぽさを消す口調ルール、5 つのスタイル、音声・再アンカーカード。

---

## 安全なインストール手順（`v0.3.1`）

インストール中にスクリプトは自動実行されません（[`install-manifest.json`](./install-manifest.json) 参照）。

1. **読み取り専用で確認**（タグ `v0.3.1` 固定）:
   ```bash
   git clone --branch v0.3.1 --depth 1 https://github.com/4yuying/muse-soul-kit.git
   ```
2. **バックアップ**: 既存の `SOUL.md` を `SOUL.backup.md` として保存。
3. **差分確認**: [`docs/MERGE_MAP.md`](./docs/MERGE_MAP.md) に従い、既存の名前や境界を保持して差分を確認。
4. **承認**してから適用。
5. **適用**: スタイルは **1 つ**だけ選択（[`docs/STYLE_EXAMPLES.md`](./docs/STYLE_EXAMPLES.md) で事前比較可能）。長い会話や compaction 直後の復帰には [`templates/SOUL_ANCHOR.md`](./templates/SOUL_ANCHOR.md) を使います。

### アンインストール / ロールバック
`SOUL.backup.md` を戻し、`~/workspace/custom-skills/` にコピーしたフォルダを削除してください。

## 免責事項
本プロジェクトは非公式であり、Meta とは提携・承認・サポート関係にありません。Muse は Meta の製品です。

## ライセンス
MIT
