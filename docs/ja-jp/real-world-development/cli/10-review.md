---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2件の Pull Request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

連続した Tailspin Toys ワークフロー全体で GitHub Copilot CLI を使用しました。

- Codespace の準備、Copilot CLI のインストール、プロジェクトの確認、フィルタリング Issue の特定を行いました。
- 星評価を追加し、転送されたブラウザーで確認し、最初の PR を手動マージしました。
- フィルタリング Issue を起点に、Plan モードでアプローチを定義し、Autopilot モードで構築し、Interactive モードでレビューしました。
- カスタム instructions を追加し、既存の `quality-checks` スキルをカスタマイズし、単体テスト、lint、型チェックを実行しました。
- Playwright MCP サーバーを追加し、実ブラウザーでフィルタリングを確認しました。
- 要件、カバレッジ、スキル結果、ブラウザー結果を評価する QA カスタム エージェントを作成・選択しました。
- フィルタリング変更全体を確認し、フィルタリング PR の Agent Merge を承認しました。
- コンテキスト、モデル、共有、任意の cloud delegation にスラッシュ コマンドを使用しました。

## 作成した成果

ワークショップでは、更新された `main` からそれぞれブランチを切った 2件の PR を扱いました。

1. **星評価:** ゲーム カードに既存の `starRating` と未評価状態を表示します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、instructions を更新して機能へ適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルと関連テストを作成します。

計画から PR 作成まで、同じ会話とブランチを使用しました。

## 様々な検証方法

自動テスト、ブラウザー確認、MCP を通じたブラウザー調査を組み合わせて変更を検証しました。`quality-checks` スキルはテスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA エージェントは要件、テスト カバレッジ、ブラウザー結果と統合しました。

追加テストは実際の不足を埋めるべきです。新しいテストを必要としない QA 実行でも正しい場合があります。マージを承認する前にコードと証拠を確認し、変更後は影響を受ける証拠を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが作業結果を左右します。instructions は標準、スキルは反復可能なタスク、カスタム エージェントは専門的な役割、MCP サーバーは外部ツール接続を定義します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

**モードとモデル**をタスクに合わせて選択します。Plan は実装前のアプローチ検討、Interactive は変更への介入、Autopilot はスコープが明確なタスクに適しています。ルーチンな編集には高速なモデル、複雑な作業には高性能なモデルを選択します。

コンテキストはインフラと同じくらい重要です。何を構築するか、なぜ必要か、どのように進めるかを明確にすると、出力が大きく変わります。

## 次のステップ

ツールを改善する最良の方法は継続して使うことです。本番コード、趣味のコード、長年構想していた小さなアプリへ活用し、学びをチームと共有してください。

ターミナルから Tailspin Toys を拡張する場合は、オプションの [Foundry バッカー コンシェルジュ シリーズ][foundry]へ進んでください。別の environmentについては [VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLI の概要][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のカスタマイズ][customize-cli]
- [Pull Request の管理][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
