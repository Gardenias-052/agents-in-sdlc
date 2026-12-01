---
title: "レッスン 12 - GitHub Pages でサイトをデプロイする"
description: "GitHub Copilot app を使って Pages ワークフローを設定し、Pull Request を確認し、公開された Space Quiz を検証します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って Space Quiz を公開します。Copilot はワークフローの準備とデプロイを案内できますが、変更の確認と公開サイトの検証は自分で行う必要があります。

このレッスンでは、次を行います。

- Copilot に GitHub Pages のデプロイ設定を依頼する。
- マージ前にワークフローと Pull Request を確認する。
- デプロイを追跡し、公開されたサイトを検証する。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、人が利用するための簡単な公開方法が必要です。GitHub Pages に単一ファイルのサイトを公開すると、サーバーやランタイム依存関係を追加せずにパブリック URL で利用できます。

## Copilot にデプロイを準備させる

> [!WARNING]
> Pull Request の作成はコードをコミットして Push する場合があります。プロンプトを送る前に承認設定と対象リポジトリを確認してください。**Approve all** を使用している場合は、別の確認プロンプトが表示されない場合があります。

`space-quiz` の Copilot app セッションで、次のプロンプトを送ります。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローと Pull Request を確認する

1. README がリポジトリに存在しない場合だけ追加されることを確認します。
2. Pull Request の変更、ワークフローのビルドとデプロイ手順、トリガー、権限を確認します。
3. ワークフローが未マージの Pull Requestではなく、デフォルト ブランチからデプロイすることを確認します。
4. 修正が必要な場合は依頼し、更新された差分を確認します。マージを承認する前に、必要な PR チェックが成功するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済み Pull Request のマージ、リポジトリの Pages 設定変更、サイト公開をエージェントへ承認します。レビューと対象リポジトリ、Pull Request の確認後にのみ送ってください。

`<PR_NUMBER>` を確認済みの Pull Request 番号に置き換えて送ります。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![3段階の図: マージされた space-quiz の Pull Request、Build website、Upload artifact、Deploy to Pages のステップを含む成功した GitHub Actions の Deploy website 実行、公開された Space Quiz の URL。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを検証する

1. GitHub Actions のデプロイ実行を追跡し、成功するまで確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages を有効化できないか、PR をマージできない場合は、提示された手順に従ってください。デプロイが成功し公開サイトが読み込まれるまでタスク完了とはしません。

## 概要と次のステップ

Space Quiz を公開サイトとして利用できるようになり、エージェントの報告だけでなくデプロイを直接検証しました。[レッスン 13: レビューと次のステップ][next-lesson]へ進んでください。

[next-lesson]: ../13-review/
