---
title: "レッスン 2 - 星評価を追加する: 最初の小さな変更"
description: "Copilot CLI を使ってゲーム カードを小規模に変更し、転送されたブラウザーで確認して、最初の Pull Request としてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールして会話を試したら、プロジェクトに最初の変更を加えるときです。変更は小さくします。ゲームには既存データとして星評価がありますが、ホームページのゲーム カードにはまだ表示されていません。エージェントに表示を追加するよう依頼し、変更を確認して、最初の Pull Request をマージします。

このレッスンでは、次を行います。

- 機能ブランチで Copilot の会話を開始する。
- エージェントにプロジェクトの小さな変更を依頼する。
- `/diff` を使って変更を確認する。
- 転送されたブラウザーでアプリを実行し、変更を確認する。
- 最初の Pull Request を作成してマージする。

## シナリオ

Tailspin Toys の各ゲームには星評価を設定でき、ゲーム詳細ページには既に表示されています。しかし、ホームページのゲーム カードには、タイトル、カテゴリ、出版社、説明だけが表示されています。ウォームアップとして、エージェントに各カードへ既存の評価を表示させます。これは最初のセッションに適した、独立した小さな変更です。

## 会話の構成

**会話**は、タスクに対して Copilot CLI と作業する場です。通常の CLI 会話では、ターミナルで現在チェックアウトしているリポジトリと Git ブランチを使用し、専用の worktree は作成しません。保存された会話では後で同じやり取りを再開できますが、ファイルとブランチはディスク上の通常の Git 状態として残ります。

会話では、プロンプトとエージェントの応答、調査や編集時のツール操作、`/diff` で確認できる変更を確認できます。

## 会話を開始して変更を依頼する

1. Codespace に戻ります。
2. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押します。
3. 次のコマンドで Copilot を起動します。

   ```bash
   copilot --yolo
   ```

4. `/new` を実行し、<kbd>Enter</kbd> を押して新しいセッションを開始します。
5. 次のプロンプトで変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot はプロジェクトを調査してゲーム詳細の表示に使われるファイルを特定し、必要なコードを作成します。

## 差分を確認する

小さな変更でも、マージ前にすべての AI 生成変更を確認します。

1. `/diff` を入力し、変更されたファイルをすべて確認します。
2. 評価がある場合は数値、`starRating` が `null` の場合は `No rating yet` がゲーム カードに表示されることを確認します。
3. 両方の状態をテストがカバーしていることを確認します。
4. Copilot が実行したチェックの結果を確認し、失敗があれば修正を依頼します。
5. 確認が完了したら、<kbd>Esc</kbd> を押して差分画面を終了します。

> [!NOTE]
> Copilot を含む生成 AI は確率的で決定的ではないため、生成されるコードは実装ごとに異なる場合があります。特定の実装ではなく、動作を確認してください。

## 変更を確認する

コードを読むだけでなく、実際の動作も確認します。Copilot にアプリを起動させ、Codespaces が転送するブラウザーで更新された UI を確認します。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として通知したら、**Open in Browser** を選択します。
3. ゲーム カードに評価が 5 点満点で表示されることを確認します。
4. Copilot に戻り、起動したサーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初の Pull Request を作成してマージする

1. デフォルト エージェントに変更のコミットを依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create` を入力します。Copilot CLI は既存のコミットを Push し、PR の URL を表示します。
3. <kbd>Command</kbd>（Mac）または <kbd>Ctrl</kbd>（Windows/Linux）を押しながら、表示された URL を選択して PR を開きます。
4. 変更されたファイルとチェックを確認します。
5. 準備ができたら **Merge pull request** を選択し、マージを確定します。
6. Codespace に戻り、`/exit` で Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## 概要と次のステップ

GitHub Copilot CLI を使って最初の変更を提供しました。具体的には、次を行いました。

- 機能ブランチで集中した Copilot の会話を開始した。
- エージェントにゲーム カードの小さな変更を依頼した。
- `/diff` を使って変更を確認した。
- 転送されたブラウザーでアプリを実行し、星評価を確認した。
- 最初の Pull Request を作成してマージした。

次は、[フィルタリング Issue から始め、Plan モードと Autopilot モードを使用][next-lesson]して、より大きな機能を構築します。

## リソース

- [GitHub Copilot CLI の概要][about-copilot-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
