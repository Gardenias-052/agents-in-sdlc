---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルタリング、instructions、スキル更新、QA プロファイル、テストをまとめて確認し、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction 更新、スキル更新、QA プロファイル、テストは 1つのブランチに保存されています。これらをまとめて確認し、Pull Request を作成します。星評価の PR は自分でマージしましたが、今回は **Agent Merge** にプロセスの管理を任せます。

> [!NOTE]
> 通常は機能、instruction 更新、スキル更新、QA エージェントを別々の PR に分けます。このワークショップでは作業を簡素化するため、フィルタリングと品質ワークフロー全体を 1つの会話とブランチにまとめています。

このレッスンでは、次を行います。

- Agent Merge とマージ ライフサイクルの自動化を理解する。
- 機能変更全体と検証結果を確認する。
- フィルタリングの PR を作成する。
- 確認後に Agent Merge を有効化し、PR がマージされたことを確認する。

## シナリオ

フィルタリング ワークフロー全体で、Copilot を使って計画、実装、検証を行いました。Tailspin Toys は、開発者がマージを承認し続ける設計のまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge の概要

**Agent Merge**は、Pull Request をマージ可能な状態へ進める残りの作業を自動化します。有効にすると、Copilot は失敗した継続的インテグレーション（CI）の修正、レビュー コメントへの対応、必要に応じたリベースを行い、リポジトリが許可する場合は GitHub auto-merge を有効化します。

ここまで **Merge pull request** を自分で選択していました。Agent Merge にその責任を任せられます。作業を確認し、準備ができていると判断してから Agent Merge を有効化してください。

## Agent Merge を使って PR を管理する

コードが揃ったら、まとめて確認し、PR を作成し、Agent Merge に残りのプロセスを任せます。

1. Codespace に戻ります。
2. `/agent` を入力してエージェント ダイアログを開きます。
3. オプション一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` を使って新しい PR を作成します。
5. `/pr agentmerge` を使って Agent Merge を有効化します。
6. Copilot は PR の継続的インテグレーションを監視します。すべて成功するとマージを実行します。
7. 「PR #14 was squash-merged successfully.」のような Copilot のメッセージを確認します。

> [!IMPORTANT]
> Agent Merge は、必須承認、ブランチ保護、merge queue、リポジトリ設定、権限不足を回避しません。ブロックされた場合は報告された理由を確認し、リポジトリで許可されていれば、レビュー済みのマージを手動で完了してください。

## 概要と次のステップ

コード生成、テスト、検証、Pull Request 処理など、開発プロセスの複数の部分を自動化しました。

次は、コンテキスト、モデル、共有、任意の cloud delegation に役立つ [Copilot CLI スラッシュ コマンドを確認][next-lesson]します。

## リソース

- [Copilot CLI で Pull Request を管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
