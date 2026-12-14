# Repository Instructions

## AI開発標準

本リポジトリの開発は、AI開発標準 `v1.0.0` を基準とします。

[AI開発標準 v1.0.0](https://github.com/AWR0916/ai-development-standard/tree/v1.0.0)

プロジェクト固有規則とAI開発標準が同じ対象に適用される場合は、原則として厳しい規則を適用します。

標準からの例外には、対象規則、理由、影響、代替策、承認者、有効期限を記録します。例外は [適合確認チェックリスト](docs/adoption-checklist.md) に記録します。

## Project scope

配信で使う質問カードのランダム抽選ツールを、誰でも自分用に複製して使えるテンプレートとして配布します。利用者は「Use this template」で自分のリポジトリを作り、GitHub Pages で配信します。

対象：

- ツール本体（`index.html`、`assets/`）と、検査の仕組み（`tools/`、`tests/`、`.github/`）
- 同梱デッキ（`decks/standard.json` と、リスナー質問の例 `decks/sample.json`）
- 利用者向けの手順（`README.md`）

対象外：

- 別々のPC間で配信中の表示をリアルタイムに同期すること（[ADR-001](docs/adr/ADR-001-hosting.md)）
- サーバー側の処理、ログイン、アクセス解析
- 実行時のAI利用
- 利用者が複製した先のリポジトリの運用

## Project-specific rules

- ビルド工程はありません。`index.html` と `assets/` をそのまま公開します。外部ライブラリを追加しません。
- 質問データの正本は `decks/` の JSON です。ブラウザにデッキを保存する仕組みを入れてはいけません。
- デッキの形式は `assets/deck-schema.js` で定義し、ブラウザと検査スクリプトの両方がこれを使います。形式を変えるときは `schema` の番号を上げ、[設計書](docs/design.md) を更新します。
- 同梱デッキの問いの `id` は一度公開したら変えません。
- デッキの文字列を `innerHTML` に入れてはいけません。表示には `textContent` を使います。
- 同梱デッキに、実在のリスナーの投稿、特定の配信者や配信回に依存する質問を入れません。
- 画面の文言とドキュメントは日本語で書きます。
- 公開物の作者表記とコミットの作者名は活動名義（藍・W・楽歌）にします。個人のハンドルやメールアドレスを含めません。
- 明示的な許可なく、リモートの設定、push、公開設定の変更を行いません。
- 運用版（`AWR0916/random_QA_OBS`）でツール本体を直したときは、本リポジトリにも同じ変更を入れるかを判断します。

## Required checks

変更前に次を成功させます。GitHub Actions でも同じ検査が動きます。

```sh
node tools/validate-decks.mjs
node --test
```

Markdown を変更した場合は、文書検査（markdownlint と相対リンク検査）も成功させます。画面を変更した場合は、[テスト計画](docs/test-plan.md) の画面テストを実施します。
