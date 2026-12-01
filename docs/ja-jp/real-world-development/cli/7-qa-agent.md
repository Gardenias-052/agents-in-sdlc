---
title: "レッスン 7 - QA エージェントを作成して使用する"
description: "Issue の要件、quality-checks スキル、Playwright MCP を組み合わせる QA カスタム エージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` スキルで自動チェックを実行し、Playwright MCP でブラウザー上のフィルタリング動作を確認しました。次に、明確な QA プロセスを持つカスタム エージェントへこれらの機能を統合します。

このレッスンでは、次を行います。

- カスタム エージェントが instructions、スキル、MCP ツールをどのように利用するかを確認する。
- 再利用可能な QA プロファイルを作成して確認する。
- QA エージェントを選択し、フィルタリング Issue と照合して結果を確認する。

## シナリオ

Tailspin Toys では、Pull Request（PR）を作成する前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザー動作を一貫して確認します。カスタム エージェントは QA プロセスを調整し、再利用可能なレポートを提供できます。

## カスタム エージェントとは

カスタム エージェントは、Markdown プロファイルで定義する Copilot の専門バージョンです。プロファイルには目的、instructions、利用可能なツールを記述します。このワークショップでは、`.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

使用済みのカスタマイズにはそれぞれ役割があります。リポジトリ instructions はチームの標準を示し、`quality-checks` スキルは繰り返し可能なチェックをまとめ、Playwright MCP はブラウザーツールを提供し、QA プロファイルは要件評価とレポート作成方法を Copilot に指示します。

## QA プロファイルを作成する

機能 PR を作成する前に、再利用可能な QA プロファイルを作成します。プロファイルは QA が実行するチェックと守るべき境界を定義します。

1. Codespace に戻り、フィルタリングの会話が Interactive モードであることを確認します。
2. デフォルト エージェントに新しいカスタム エージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使用する前に、意図した QA ワークフローと境界を Copilot が反映しているかプロファイルを確認します。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は任意ですが、エージェントに表示名を付ける場合に便利です。
3. プロファイル instructions を読み、要件から開始し、リポジトリ instructions に従い、`quality-checks` スキルを実行し、Playwright MCP を使用することを確認します。
4. QA が証拠を示し、実装コード変更前に確認し、コミットや PR 作成を行わないことを確認します。
5. 責任や境界が不足している場合は、続行前にデフォルト エージェントへ修正を依頼します。

## Issue に対して QA を実行する

Copilot CLI は会話開始時にプロジェクト エージェントを読み込みます。プロファイル作成後にフィルタリングの会話を再開し、QA を選択して、Issue と計画の決定事項をコンテキストに含めます。

1. 次のプロンプトでエージェントを有効化します。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成したばかりなので利用可能エージェント一覧に表示されない場合がありますが、上記コマンドで有効化できます。

2. QA エージェントに機能レビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントによる確認を開始します。
4. 完了後のレポートを確認します。

## 概要と次のステップ

再利用可能な専門役割をワークフローへ追加し、作業結果を確認しました。

次は、[機能 PRへ統合し、Agent Merge を使用][next-lesson]します。

## リソース

- [Copilot CLI 用カスタム エージェントの作成][create-agents]
- [カスタム エージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
