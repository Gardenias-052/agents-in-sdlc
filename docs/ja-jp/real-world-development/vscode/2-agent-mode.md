---
title: "演習 2 - Copilot Agent Mode で新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの小さな更新でも複数ファイルとテストが必要になる場合があります。Copilot Agent Mode はプロジェクト構造を調査し、必要な更新を行い、テストなどのタスクを実行し、発見した問題の修正を試みます。

この演習では、次を確認します。

- Agent Mode がプロジェクトを調査し、関連ファイルを特定し、調整された変更を行う方法。
- UI とデータレイヤー全体へフィルタリング機能を実装する方法。
- マージ前に Copilot が生成した変更とテストを確認する方法。

## シナリオ

ゲーム一覧が増えるにつれて、ユーザーがカテゴリと出版社で絞り込める必要があります。前の演習で publishers ヘルパーを追加したため、今回は残りのデータレイヤー、UI、テストを Agent Mode で実装します。

## Tailspin Toys Web サイトを実行する

1. 前の演習から `main` に戻り、フィルタリング用ブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

2. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

3. ターミナルの `http://localhost:4321` リンクを選択し、ゲーム一覧とゲーム詳細ページを確認します。

> [!NOTE]
> Codespacesでは、localhost のリンクは `https://<Codespace名>-4321.app.github.dev/` に転送される場合があります。

## バックログを Copilot で確認する

1. Copilot Chat で **Agent** を選択し、新しいチャットを開始します。
2. モデルはこの演習では Claude Sonnet 4.5 を選択できます。
3. 次のプロンプトを送ります。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 表示された Issue 一覧と優先順位を確認します。

## instruction ファイルを確認する

`.github/instructions/ui.instructions.md` を開き、アーキテクチャ、コンポーネント設計、テスト可能性、アクセシビリティ、Astro、Tailwind、Drizzle の各 instruction を確認します。

## フィルタリング機能を実装する

フィルタリングには、データレイヤーのロジック、フィルタリング動作のテスト、ゲーム一覧ページの UI を更新する必要があります。

1. Copilot Chat で新しいチャットを開始するか、現在の会話を続けます。
2. **Add Context**、**Instructions** の順に選択し、`ui` instruction を追加します。
3. エージェントとして **Agent** を選択し、Claude Sonnet 4.5 を選択します。
4. 次のプロンプトを送ります。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Copilot がプロジェクトを調査し、関連ファイルを特定し、変更してテストを実行する様子を確認します。
6. テスト実行を求められたら **Continue** を選択します。
7. テストの失敗や修正があっても、Copilot はコードとテストを反復して期待動作へ合わせます。
8. 提案されたコードとテストに問題がないことを確認し、ブラウザーでフィルターを試します。
9. 問題がない場合は Copilot Chat の **Keep** を選択します。

> [!CAUTION]
> AI が生成したコードは必ずレビューしてください。

## 概要と次のステップ

Copilot Agent Mode を使って、データレイヤー、UI、テストにまたがるフィルタリング機能を実装する方法を確認しました。

次は、[Playwright MCP サーバーで機能をテスト][next-lesson]し、Pull Request を作成します。

[next-lesson]: ../3-mcp/
