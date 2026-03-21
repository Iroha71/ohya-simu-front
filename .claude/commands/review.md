---
description: このプロジェクト（React 19 + TypeScript + Vite）のコードをレビューする
allowed-tools: Bash(npm run lint), Bash(npm run format:check), Bash(npm run build), Bash(npx tsc --noEmit), Read, Grep, Glob
---

このプロジェクト（React 19 + TypeScript 5.9 + Vite 8）のコードレビューを行ってください。

## レビュー手順

まず TodoList を作成してから、以下の手順で進めてください。

### ステップ 1: 静的解析の実行（並列）

以下を並列で実行してください：

- `npm run lint` — ESLint チェック
- `npm run format:check` — Prettier フォーマットチェック
- `npx tsc --noEmit` — TypeScript 型チェック

エラー・警告があれば記録しておく。

### ステップ 2: 変更ファイルの特定

`$ARGUMENTS` にファイルパスが指定された場合はそのファイルを対象とする。
指定がない場合は、`src/` 配下の全 `.ts` / `.tsx` ファイルを対象とする。

### ステップ 3: コードレビュー（並列 Sonnet エージェント）

以下の観点で独立した Sonnet エージェントを並列起動し、それぞれ問題点をリストアップさせてください：

**エージェント A — TypeScript / 型安全性**
- `strict: true` に準拠しているか
- `any` 型の不適切な使用がないか
- `noUnusedLocals` / `noUnusedParameters` 違反がないか
- 型アサション（`as`）の乱用がないか

**エージェント B — React ベストプラクティス**
- React Hooks のルール遵守（依存配列の抜け漏れなど）
- 不要な再レンダリングが起きやすい実装がないか（`useCallback` / `useMemo` の欠如）
- React 19 の新 API（`use` hook, Server Components 等）の誤用がないか
- コンポーネントの責務が適切に分離されているか

**エージェント C — コーディングスタイル**
- Prettier 設定（`semi: true`, `singleQuote: true`, `trailingComma: "all"`, `printWidth: 100`）に沿っているか
- インポート順（ライブラリ → 内部モジュール → CSS）が守られているか
- 命名規則（コンポーネント: PascalCase、関数/変数: camelCase、CSS クラス: kebab-case）が守られているか

**エージェント D — セキュリティ・品質**
- `target="_blank"` に `rel="noopener noreferrer"` が設定されているか
- Axios リクエストでのエラーハンドリングが適切か
- API キーや秘密情報がハードコードされていないか
- アクセシビリティ（`alt` 属性、`aria-*` 属性）が適切か

### ステップ 4: スコアリング

各エージェントが発見した問題について、Haiku エージェントで以下の基準でスコアリングしてください：

- **0**: 誤検知 / 既存の問題 / ツール（ESLint/Prettier）が検出できるもの
- **25**: 軽微なスタイル問題（明示的にルール化されていないもの）
- **50**: 実際の問題だが影響は限定的
- **75**: 実際に問題が起き得る、かつ重要度が高い
- **100**: 確実にバグや脆弱性になる

スコア 50 未満の問題は除外してください。

### ステップ 5: レポート出力

以下のフォーマットで出力してください：

---

## コードレビュー結果

### 静的解析
- ESLint: ✅ / ❌ (エラー数)
- Prettier: ✅ / ❌ (対象ファイル)
- TypeScript: ✅ / ❌ (エラー数)

### 問題点

問題が見つかった場合：

**[重要度: 高/中] カテゴリ — 問題の説明**

`ファイルパス:行番号`

```
該当コード
```

→ 修正案: ...

---

問題がなかった場合：

**問題は見つかりませんでした。** TypeScript 型安全性・React ベストプラクティス・コーディングスタイル・セキュリティの全観点で問題なし。

---

## 注意事項

- ビルドツールや CI で検出できる問題（型エラー、フォーマット）は別途報告済みのため重複しない
- React 19 特有の変更点（`useEffect` の挙動変化、Concurrent Features など）に注意する
- プロジェクトはまだ初期段階（`src/App.tsx` 中心）なので、スケーラビリティより現状のコードの品質を重視する
