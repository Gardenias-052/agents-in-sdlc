---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュ コマンド"
description: "コンテキスト管理、モデル選択、セッション共有、任意の cloud delegation を行うスラッシュ コマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLI ツールには操作用のスラッシュ コマンドが多数含まれます。GitHub Copilot CLI は高度な機能、内部情報、追加の設定オプションをこれらのコマンドで公開します。ここまで `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` を使用しました。次に、その他の便利なコマンドを確認します。

このレッスンでは、次を行います。

- `/context` と `/compact` を使って Copilot の会話コンテキスト管理を確認する。
- `/model` を使って利用可能なモデルを確認する。
- `/share` がセッションをエクスポートまたは共有する仕組みを理解する。
- 並列作業、worktree、cloud agent への委任に使える任意コマンドを確認する。

## Copilot CLI のコンテキストを確認する

大規模または複雑なタスクでは、モデルの最大コンテキスト ウィンドウに達する場合があります。Copilot CLI は必要に応じて会話を自動コンパクト化し、スラッシュ コマンドで内容を確認または手動コンパクト化できます。

1. Codespace に戻り、Copilot CLI が開いていない場合はリポジトリルートから起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、system instructions、ツール、メッセージ、空き領域によるコンテキストの分割を確認します。
4. 会話をコンパクト化します。

   ```plaintext
   /compact
   ```

5. 再度 `/context` を入力し、結果を比較します。

> [!NOTE]
> Copilot CLI はコンテキスト ウィンドウがいっぱいになると自動コンパクト化します。タイミングを選ぶ場合は `/compact` を使用します。無関係なタスクへ切り替えて新しい会話を開始する場合は `/clear` または `/new` を使用します。

## モデルを選択する

モデルごとに得意分野が異なり、開発者ごとの設定も異なります。Copilot CLI ではモデル一覧を表示して選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用状況を確認します。
3. 現在のモデルを維持するか、別のモデルを選択します。終了する場合は <kbd>Esc</kbd> を押します。

## セッションを共有する

チームで協力し、学びを共有すると、AIツールの利用を改善できます。`/share` はセッションを Markdown または HTML ファイルへエクスポートし、共有リンクを作成するか、GitHub gist を公開できます。

1. `/help` を入力し、インストール済みバージョンの `/share` オプションを確認します。
2. このセッションを共有する場合は、ローカル Markdown エクスポートの `/share file` など目的に合う保存先を選択します。
3. 内容を送信または公開する前に、エクスポート結果を確認します。セッションにはプロンプト、応答、プロジェクト詳細が含まれる場合があります。

## 任意: 拡張または委任する

Copilot CLI は大規模タスク向けのコマンドも提供します。

- `/fleet` は独立したサブタスクを subagent に分割して並列実行します。
- `/worktree` は別タスク用の隔離された Git worktree を作成します。
- `/delegate` はタスクを Copilot cloud agentへ送ります。

これらは追加の worktree またはリモート作業を作成する場合があるため任意です。試す前に、範囲が明確な新しいタスクを開始し、通常のワークフローで結果を確認してください。

## 概要と次のステップ

スラッシュ コマンドを使うと、Copilot CLI の設定、セッション共有、内部動作の確認ができます。

次は、[学習内容と次のステップを確認][next-lesson]します。

## リソース

- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent の概要][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
