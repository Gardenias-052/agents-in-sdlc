---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、バックグラウンドで人間の開発者と同様にタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)と、Copilot は進捗を追跡する draft PR を作成し、環境をセットアップして作業を開始します。作業中または完了後にセッションを確認でき、確認可能な状態になると PR で通知します。

このワークショップでは、次を確認します。

- コード生成用の環境をカスタマイズする。
- 操作を安全に実行する。
- Issue のスコープを明確にする重要性。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には対応すべき技術的負債があります。初期サイトに関わったコントラクターがドキュメントを十分に残していません。最初のステップとして、すべてのエクスポートされた関数へ TSDoc コメントを追加します。

また、デザインチームはゲーム発見機能を改善したいと考えています。ゲーム詳細ページに、同じカテゴリの関連ゲームを表示し、ユーザーが他のゲームを確認できるようにします。

## タスクを Copilot に割り当てる

1. github.com のリポジトリへ移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. タイトルを `Code lacks documentation` に設定します。
5. 説明に次を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Issue を作成し、右側の **Assign to Copilot** を選択します。
7. **Assign** を選択します。

次に、関連ゲームのセクションを追加する Issue を作成します。

1. 新しい Issue を作成します。
2. タイトルを `Show related games on the game details page` に設定します。
3. 説明には、同じカテゴリの関連ゲームを返す `src/lib/` のヘルパー、ゲーム詳細ページの「Related games」セクション、関連ゲームがない場合の処理、新しいヘルパーの単体テスト、PR 作成前にすべてのテストを成功させることを記述します。
4. Issue を作成し、**Assign to Copilot** を選択して割り当てます。

## 概要と次のステップ

Copilot cloud agent は Issue を非同期で処理し、技術的負債への対応や新機能の追加を支援します。

次は、[カスタム エージェントを作成して使用][next-lesson]します。

## リソース

- [Copilot cloud agent の概要][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
