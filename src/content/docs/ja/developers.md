---
title: 開発者ドキュメント
description: Dibao v0.4.5 のコア、Desktop、オフライン、API、移行とプラグイン開発。
---

現在の正式版は `v0.4.5` で、本体リポジトリの `main` に対応します。開発ブランチは 0.2／0.3 当時の案内ではなく、現在のバージョン系列とリリース規則に従って選んでください。

## リポジトリー構造

- `apps/desktop`：Electron 主プロセスと preload、ローカル実行、更新、保存と復元。
- `apps/web`：React、リーダー、PWA、オフラインキャッシュ、iframe 宿主。
- `apps/server`：Fastify API、認証、取得、worker、推薦、プラグイン宿主。
- `packages/db`：SQLite repository、移行とベクトル。
- `packages/ranking`：興味プロフィールと順位付け。
- `packages/plugin-sdk` / `packages/plugin-cli`：manifest、能力、検証、パッケージと署名。
- `plugins/official`：Daily Brief、Webhook、Full Content Selectors。

## 開発と検証

```bash
npm ci
npm run typecheck
npm test
npm run build
git diff --check
```

開発サービスは `npm run dev:server` と `npm run dev:web` を使います。Desktop は `npm run build:desktop`、`npm run desktop:package`、`npm run desktop:smoke` です。ローカル作成だけでは対象 OS のインストール・更新検証を代替できません。

## v0.4 の基本仕様

- 推薦セッションでページ送り順を固定し、`027_recommendation_sessions.sql` に位置とスコアを保存します。
- 関連／個人向け発見は既存ベクトルの読み取りです。リーダーを開くために Embedding やデータベース全体の再計算を実施しません。
- Web／PWA は origin とユーザーで分離し、オフライン操作は `clientActionId` で冪等化します。操作同期後に保存内容を更新します。
- 開く、記事操作、スクロールは低遅延を保ち、プロフィール、順位付け、Embedding、重い診断はバックグラウンドまたは明示的な処理に回します。
- Desktop はオフライン時もローカル DB を使用します。終了時は進捗を保存し、バックグラウンドタスクとプラグインを停止してから DB を閉じます。

## データ更新とリリース

公開済み移行は削除・改変しません。core 移行は通常操作を止める可視画面で実施し、必要な派生再構築も進捗を表示します。成功後に業務を戻し、旧コンテキストを削除します。

v0.4.0 は推薦セッション移行を追加し、既存 Embedding を派生更新で再利用します。v0.4.1 と v0.4.2 は SQL 移行や強制再構築を追加しません。v0.4.5 は `028_reader_access.sql` を追加し、6 つのインデックスを作るだけです。Embedding 費用のかかる再計算はユーザーの明示的な判断が必要です。

正式版は同じコミットと版から Windows x64 EXE、Intel／Apple Silicon DMG、Docker amd64／arm64 を提供します。新規導入、旧版更新、保存復元、権限を検証します。Windows インストーラーには発行者の署名がありません。macOS 版は整合性を確認するための署名付きですが、Developer ID 署名も Apple の公証もありません。更新時はアプリを手動で置き換えます。

## プラグインと API

[プラグイン開発](/ja/plugins/development/) は Stable／Beta、互換性、bridge、抽出器、署名と CLI を説明します。[API・DB リファレンス](/ja/reference/) は新しい API と永続化境界を扱います。

フロントエンドの分離は悪意あるサーバーコードの sandbox ではありません。Desktop の権限は管理されたアプリ入口だけに許可し、プラグインや外部ページへ公開しません。

## 実装の根拠

`apps/server/src/app.ts`、`reader-discovery-service.ts`、`apps/web/src/api.ts`、`packages/db/migrations`、`packages/plugin-sdk/src/index.ts`、`apps/desktop/src` を参照します。全ソースは [v0.4.5](https://github.com/Pls-1q43/Dibao/tree/v0.4.5) にあります。
