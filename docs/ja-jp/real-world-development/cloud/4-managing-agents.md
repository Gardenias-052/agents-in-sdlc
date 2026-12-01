---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent に 3 件のタスクを割り当て、ユーザー体験の改善と機能追加を依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視する機能も重要です。

GitHub.com の [agents ページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがあります。この Mission control から、開いている PR を持つすべてのエージェント タスクを確認し、実行された操作を調査し、進行中のセッションを誘導できます。

このレッスンでは、次を行います。

- agents ページで cloud agent のタスクを監視する。
- 実行中のセッションへ追加機能のリクエストを送る。

## シナリオ

ハイ コントラスト モードの作成をエージェントに依頼した後、チームはライト モードも追加すると判断しました。スタイル更新とトグル機能の追加を進めているため、ライト モードも含めるのが合理的です。エージェントへハイ コントラストとライト モードの両方を追加するよう誘導します。

## cloud agent のタスクを確認する

1. [Copilot agents ページ](https://github.com/copilot/agents)へ移動します。
2. メイン ペインと左ペインのタスク一覧を確認します。
3. 実行中のタスクを 1つ選択し、Copilot が実行した操作を確認します。
4. 右側の Pull Request（PR）ペインを確認し、変更ファイルと追加監視情報を確認します。

> [!NOTE]
> 表示される手順は Copilot の作業状態と選択したアプローチによって異なります。

## cloud agent を誘導する

ハイ コントラスト モードのセッションへ、ライト モード トグルの追加をリクエストします。

1. ハイ コントラスト モードを追加するセッションを選択します。
2. セットアップ完了後、作業開始を示すメッセージを確認します。
3. **Steer active session while Copilot is working** ダイアログに次を入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がリクエストを認識し、作業フローへ組み込む様子を確認します。

## Copilot に作業を任せる

Copilot は更新されたタスクを処理し、新しいリクエストを現在の作業フローへ組み込みます。完了まで数分かかる場合があります。

## 概要と次のステップ

agents ページを使って GitHub Copilot cloud agent のタスクを監視し、進行中のセッションへ追加ガイダンスを送る方法を確認しました。

次は、[Copilot が作成した Pull Request を反復改善][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントの概要][custom-agents]

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
