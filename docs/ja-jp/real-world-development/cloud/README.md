---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** は、GitHub 上で GitHub Copilot に非同期で作業を任せられます。GitHub の課題を割り当てると、cloud agent がバックグラウンドでリポジトリを調査し、変更を行い、Pull Request を作成します。作業中も別の作業を続けられます。

これらの演習では、cloud agent が従うカスタム指示を追加し、GitHub Issue を割り当てて実装を任せます。カスタム エージェントを確認してアプローチを調整し、agents ダッシュボードでセッションを監視・誘導し、Pull Request を確認して結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成する |
| [1. カスタム指示][ex1] | コンテキスト | cloud agent が従うカスタム指示を追加する |
| [2. Cloud agent][ex2] | 非同期エージェント | Copilot cloud agent に Issue を割り当てる |
| [3. カスタム エージェント][ex3] | 専門エージェント | カスタム エージェントを確認して使用する |
| [4. エージェントの管理][ex4] | 監視 | エージェント セッションを監視し、誘導する |
| [5. 反復改善][ex5] | レビュー | PR を確認し、Copilot の作業を反復改善して次のステップを選ぶ |

## 前提条件

ワークショップに参加する前に、次を確認してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、または Enterprise** プランを含む GitHub アカウント
- [ ] アカウントまたは organization で Copilot cloud agent が有効になっていること

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。

> [!NOTE]
> Cloud agent は **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Free を除くプランです。Copilot Business または Enterprise では、管理者が organization で有効化する必要があります。

> [!NOTE]
> このワークショップでは MCP を扱いません。MCP サーバーの利用については [CLI ワークショップ](../cli/) または [VS Code ワークショップ](../vscode/)を参照してください。

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
[callout-student-plan-education]: https://github.com/education/students
