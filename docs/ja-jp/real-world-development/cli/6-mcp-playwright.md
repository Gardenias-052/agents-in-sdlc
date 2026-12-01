---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI の Playwright MCP を確認または設定し、ブラウザーでフィルタリング機能を調査します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くことだけがソフトウェア開発ではありません。データや外部サービスを扱う必要があり、追加の自動化を Copilot に利用させる場合もあります。そのために MCP サーバーを使用します。MCP サーバーは Copilot の機能を CLI に組み込まれた範囲以上へ拡張し、ツールとサービスを追加できます。

このレッスンでは、次を行います。

- Model Context Protocol（MCP）と Copilot CLI での使用方法を理解する。
- 未設定の場合は Playwright MCP サーバーを追加する。
- エージェントにブラウザーを操作させ、フィルタリング機能を調査する。

## シナリオ

単体テストや end-to-end テストは重要ですが、UI 更新の検証には実際に UI を操作する必要があります。Copilot に作業中の Web サイトをユーザーと同じように操作させることで、更新が期待通りに動作するかを確認できます。

## Model Context Protocol（MCP）とは

[Model Context Protocol（MCP）][mcp-blog-post]は、AI エージェントが外部ツールやサービスと通信する方法を提供します。MCP を使用すると、AI エージェントは最新情報へアクセスし、リアルタイムで操作を実行できます。

ツールやリソースには MCP サーバー経由でアクセスします。MCP サーバーは AI エージェントと外部ツールやサービスの橋渡しをします。

- **[GitHub MCP Server][github-mcp]**: リポジトリ、Issue、Pull Request を管理する APIへアクセスできます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化を提供します。

その他の MCP サーバーも多数あり、GitHub の [MCP registry][mcp-registry]で確認できます。

> [!CAUTION]
> MCP サーバーはプロジェクトのその他の依存関係と同じように扱ってください。使用前にソース コードを確認し、発行元を検証し、セキュリティへの影響を検討してください。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーがまだ利用可能でない場合は追加し、Copilot がユーザーと同じように Web サイトへアクセスできるようにします。

> [!NOTE]
> Copilot CLI に Playwright MCP が既に設定されている場合は、セットアップを省略して次のセクションへ進んでください。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを入力し、MCP サーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. name に `playwright` を入力し、<kbd>Tab</kbd> を押します。
4. サーバー タイプが **STDIO** になっていることを確認し、<kbd>Enter</kbd> を押し、続いて <kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）を押してサーバーを保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを終了します。

## Playwright MCP でフィルタリング機能を確認する

これまで機能を手動で確認しました。次は、利用可能な Playwright MCP サーバーを使って同じ確認を行います。

1. 次のプロンプトで、Playwright MCP を使った機能検証を Copilot に依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は通常 MCP サーバーの利用を自動判断するため、明示的に指定する必要はありません。利用するツールを確実に指定すると、より安定した結果を得やすく、トークンの無駄を減らせます。

2. Copilot がブラウザーで実行する確認手順を観察します。
3. レポートを読み、すべて期待通りに動作することを確認します。

Copilot はサーバーを起動し、Playwright で Web サイトを操作し、サーバーを停止してレポートを作成します。

## 概要と次のステップ

Copilot CLI から Playwright MCP サーバーを使って実ブラウザーで機能を確認しました。

次は、スキルとブラウザーツールを専門的な役割に統合する [QA カスタム エージェントを作成][next-lesson]します。

## リソース

- [MCPとは、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLIへ MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
