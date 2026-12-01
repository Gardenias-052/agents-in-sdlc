---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェント モード][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

エージェント モードでフィルタリング機能を構築したら、Pull Request を作成する前にブラウザーで実際に動作することを確認します。**Playwright MCP サーバー**を接続し、Copilot にブラウザーを操作させて機能をテストします。

この演習では、次を行います。

- Model Context Protocol（MCP）と MCP サーバーによる Copilot の拡張を理解する。
- Playwright MCP サーバーをワークスペースへ追加する。
- Copilot にブラウザーでフィルタリング機能を手動テストさせる。
- ブランチを公開し、フィルタリング作業の Pull Request を作成する。

## MCP 構成を確認する

`.vscode/mcp.json` は VS Code ワークスペースで利用可能な MCP サーバーを設定します。

1. `.vscode/mcp.json` を開きます。
2. 次の `github` サーバーが設定されていることを確認します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

## Playwright MCP サーバーを追加する

1. `.vscode/mcp.json` に `playwright` エントリを追加します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。
3. `playwright` エントリ上の **Start** を選択し、設定を確認します。
4. trust 確認が表示されたら、設定を確認して信頼します。

## フィルタリング機能をテストする

アプリが `http://localhost:4321` で実行中の状態で、次のプロンプトを Copilot に送ります。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot がブラウザーを起動し、各ステップを実行し、結果を報告します。Issue の受け入れ基準と照合し、問題があれば修正を依頼します。

## ブランチを公開して PR を作成する

1. Source Control パネルで Copilot の変更を確認します。
2. **+** アイコンで変更をステージします。
3. コミット メッセージを生成し、ブランチを公開します。
4. Copilot Chat で新しいチャットを開始し、**Agent** を選択します。
5. 次のプロンプトで Pull Request 作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

6. 生成されたリンクで PR を確認します。まだマージしないでください。

## 概要

Playwright MCP サーバーを使ってフィルタリング機能をブラウザーで検証し、ブランチを公開して PR を作成しました。

次は、[カスタム エージェントを作成][next-lesson]してアクセシビリティレビューを効率化します。

## リソース

- [MCPについて][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [VS Code の MCP 構成][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
