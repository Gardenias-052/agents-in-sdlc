---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Copilot CLI のモード、カスタマイズ、MCP ツール、Pull Request 自動化を学びながら、Tailspin Toys の変更を 2 件作成、検証、提供します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** を使うと、ターミナルで GitHub Copilot をエージェント型コーディング アシスタントとして利用できます。コードベースを調査し、コードを生成し、コマンドを実行し、外部ツールに接続します。すべてコマンド ラインから行えるため、グラフィカル エディターに切り替えずに作業の流れを保てます。

このワークショップでは、1つの連続した Tailspin Toys のワークフローに沿って進めます。

1. GitHub Codespacesでプロジェクトを準備し、Copilot CLI をインストールして概要を把握します。
2. 集中した星評価の変更を行い、ブラウザーで確認し、最初の Pull Request を手動でマージします。
3. フィルタリングの Issue から始め、Plan モードでアプローチを定義し、Autopilot モードで構築し、Interactive モードでレビューします。
4. リポジトリの instructions を更新し、フィルタリング作業に適用します。
5. 既存の `quality-checks` スキルをカスタマイズし、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol（MCP）サーバーを追加し、ブラウザーでフィルタリングを調査します。
7. 要件、カバレッジ、検証結果を確認するため、quality assurance（QA）カスタム エージェントを作成して利用します。
8. フィルタリング変更全体をレビューし、Agent Merge を使ってフィルタリングの PR を作成・マージします。
9. コンテキスト、モデル、共有、任意の cloud agent 委任に役立つスラッシュ コマンドを確認します。

ワークショップを集中させるため、星評価とフィルタリングという 2 件の PR を作成します。フィルタリングと品質のワークフローでは、1つの会話とブランチを共有し、各ツールを確認しながら作業を積み重ねます。

## レッスン

| レッスン | トピック | 説明 |
| ------ | ----- | ----------- |
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成する |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストール、認証し、概要を把握する |
| [2. 星評価の追加: 簡単な変更][ex2] | 最初の変更 | 既存の評価と未評価時の表示を作成し、最初の PR をマージする |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | Issue から機能を計画し、Autopilot で構築し、Interactive モードでレビューする |
| [4. カスタム指示で Copilot をガイドする][ex4] | コンテキスト | 指示を確認、更新し、フィルタリングに適用する |
| [5. quality-checks スキルのカスタマイズと利用][ex5] | 繰り返し可能なチェック | 既存スキルを確認し、レポート形式を変更して実行する |
| [6. Playwright MCP による機能の検証][ex6] | ブラウザー観察 | CLI に MCP を設定し、フィルタリング動作を確認する |
| [7. QA エージェントの作成と利用][ex7] | 要件とカバレッジ | 専門家のプロファイルを作成、選択し、最終検証結果を収集する |
| [8. 機能 PR の作成とマージ][ex8] | レビューとマージ | 変更全体をレビューし、PR を作成して Agent Merge を使用する |
| [9. GitHub Copilot CLI のスラッシュ コマンド][ex9] | CLI 機能 | コンテキスト、モデル、共有、cloud agent への任意の委任を確認する |
| [10. まとめと次のステップ][ex10] | 概要 | ワークフロー、再利用可能なカスタマイズ、関連リソースを確認する |
| [オプション: Foundry を組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログに基づくエージェントをデプロイし、Web サイトに接続する |

## 前提条件

ワークショップに参加する前に、次を確認してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、または Enterprise** プランを含む GitHub アカウント
- [ ] リポジトリと Codespace を作成する権限
- [ ] ターミナルまたはコマンド ライン操作の基本的な知識

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][student-plan] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、code review、Copilot CLI の機能が含まれています。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を使用可能にしていることを確認してください。

## はじめる

**[前提条件から始める →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
