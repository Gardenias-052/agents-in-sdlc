---
title: "演習 4 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定タスク向けに専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを定義し、instructions、ベスト プラクティス、コーディング パターン、ドメイン知識を Copilotへ提供できます。

カスタム エージェントは `.github/agents` または `~/.copilot/agents` の Markdown ファイルで定義します。YAML frontmatter に `name` と `description` を設定し、その後に動作、専門知識、instructions を記述します。

カスタム エージェントと [agent skills][agent-skills-concept]は役割が異なります。カスタム エージェントは作業者で、スキルはツールです。

## シナリオ

Tailspin Toys は、すべてのユーザーがクラウドファンディング プラットフォームへアクセスできるようにします。現在のダーク テーマのコントラストが不足しているというフィードバックに対応するため、デザインチームはハイ コントラスト モードのトグルを要求しています。

この演習では、次を行います。

- 既存の accessibility カスタム エージェントを確認する。
- Copilot Chat の accessibility エージェントを使ってハイ コントラスト モードを実装する。

## accessibility カスタム エージェントを確認する

1. Codespace に戻り、`main` からアクセシビリティ用の新しいブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. `.github/agents/accessibility.md` を開きます。
3. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントには `name` と `description` を持つ frontmatter が必要です。

4. 次の内容を確認します。
   - アクセシブルな Web サイト生成時の中心的責務。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴。

## Copilot Chat のカスタム エージェントを使用する

VS Code は `.github/agents` に定義されたカスタム エージェントをチャットのエージェント ドロップダウンに表示します。

1. Copilot Chat のエージェント ドロップダウンから **Agent** を選択します。
2. 利用可能なエージェント一覧から **Accessibility agent** を選択します。
3. 次のプロンプトを送ります。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Copilot Chat がコードベースを調査し、変更を提案してファイルへ適用します。
5. **Files changed** で変更されたファイルを確認します。

> [!NOTE]
> 実際の変更には数分かかる場合があります。

## 概要と次のステップ

アクセシビリティ用のカスタム エージェントを確認し、Copilot Chat でハイ コントラスト モードを実装する方法を確認しました。

次は、[エージェントの作業を監視して誘導][next-lesson]し、ライト モードのトグルを追加します。

## リソース

- [カスタム エージェントの概要][custom-agents]
- [IDEでカスタム エージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタム エージェント][custom-agents-vscode]

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
