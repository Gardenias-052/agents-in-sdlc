---
title: "レッスン 3 - エージェント モード: Plan と Autopilot"
description: "Plan モードでアプローチを合意し、Autopilot モードで Issue からフィルタリングを構築し、Interactive モードで結果を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

まず、プロジェクトに小さな機能を追加しました。より大きな変更には、堅牢なプロセスが必要です。GitHub Copilot CLI は組織の既存ワークフローに合わせて作業できるよう設計されています。ここからは、Issue を使って機能を生成し、コードの妥当性と動作を確認し、最後にプロジェクトへ安全にマージする、典型的なエージェント主導の開発プロセスを数レッスンにわたって確認します。

> [!NOTE]
> 機能ワークフロー全体を通して、同じ会話とブランチを使用します。通常は作業するファイル種別ごとに異なるブランチや PR を使いますが、このワークショップでは重要な概念に集中するため作業を統合します。

このレッスンでは、次を行います。

- GitHub Issue から新しい Copilot 会話を開始する。
- Plan モードで要件を定義する。
- Autopilot モードで新機能を実装する。
- コードを確認する。
- 転送されたブラウザーで機能を手動検証する。

以降のレッスンでは、リポジトリの instructions を更新し、既存の `quality-checks` スキルをカスタマイズし、MCP 検証を追加し、QA エージェントを作成して機能の PR を作成します。

## シナリオ

Tailspin Toys のカタログが拡大し、訪問者がカテゴリや出版社でゲームを絞り込める必要があります。バックログの Issue に機能の概要はありますが、カテゴリの組み合わせ方などの詳細は、コーディング前に合意する必要があります。Plan モードで決定事項を整理し、Autopilot モードで範囲を限定した実装を承認します。

## 背景

AI コーディング エージェントを開発フローに導入しても、基本事項は変わりません。むしろ重要性が高まります。多くの開発者は次の流れを使用します。

1. 実施内容を記述した Issue を起点にする。
2. 構築する内容の計画を作成する。
3. コードを構築し、確認する。
4. テストを実行してコードを検証する。
5. 新機能を手動で検証する。
6. Pull Request（PR）を作成する。
7. コードレビューと継続的インテグレーションが成功したらマージする。

> [!NOTE]
> チームや組織によって詳細は異なりますが、多くは上記の流れを発展させたものです。

標準的なプロセスを守ることで、AI が生成したコードを要件に照らして確認し、手作業のコードと同じ審査プロセスを経ることができます。

## 会話モード

**会話モード**は、エージェントの自律性を制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押してモードを切り替えます。

- **Interactive**: エージェントと協力して作業し、次の処理前に入力を待ちます。
- **Plan**: 最初に計画を作成し、プロジェクト ファイルの編集を停止します。
- **Autopilot**: コードを作成し、テストを実行し、完了まで反復します。

まず Plan モードで計算を確認し、続いて Autopilot モードで実装します。

## Issue から開始する

フィルタリング作業を始める前に、Codespace とリポジトリ、ターミナルが準備できていることを確認します。

1. Codespace に戻ります。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押します。
4. `main` を更新し、フィルタリング用ブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての Issue を表示します。
8. 矢印キーで、**Allow users to filter games by category and publisher** という Issue を選択します。
9. <kbd>C</kbd> を押して Issue をプロンプトに追加し、**Session** タブへ戻ります。

プロンプトが `#7` または同様の番号で始まることに注目してください。`#` を使うと、GitHub の Issue または PR を会話のコンテキストに追加できます。

## フィルタリング機能を計画する

計画を作成すると、Copilot に作業を任せる前に、機能の実装方法やタスクの進め方を定義できます。複雑な作業では計画に時間をかけることを推奨します。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替えます。プロンプト下のモード表示が **Plan** になっていることを確認します。
2. 前の手順で追加した Issue をプロンプトに含め、次を入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot が計画を作成します。まずプロジェクトを調査し、最適なアプローチを決定します。

3. フィルタリング機能の動作について質問があれば、希望する仕様に基づいて回答します。正解のない選択です。
4. 計画が完成したら、<kbd>Control</kbd>+<kbd>E</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）を押して計画を展開します。
5. 計画を上下にスクロールして確認します。
6. 決定事項と一致しない部分があれば、修正を依頼します。

## Autopilot を承認する

計画を作成して確認したら、実装を開始します。

1. **Accept plan and build on autopilot (recommended)** を選択するか、インストールされたバージョンで同様のラベルのオプションを選択します。
2. プロンプト下のモード表示が **Autopilot** になっていることを確認します。
3. Copilot が計画に従って反復し、コードを生成し、テストを実行する様子を確認します。

> [!NOTE]
> 承認によって実装が直ちに開始される場合があるため、計画を先に確認してください。依存関係不足やポート競合が報告された場合は、チェック完了前にセットアップを解決してください。

## 実装を確認する

生成されたコードは、他のコードと同様にマージ前へレビューします。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードに切り替えます。
2. `/diff` を入力し、フィルタリングの実装とテストを確認します。
3. 結果を Issue と計画時の決定事項と照合します。
4. 確認後、<kbd>Esc</kbd> を押して差分表示を終了します。
5. プロジェクトのチェック出力を確認し、失敗があれば解決を依頼します。

## 新機能を確認する

コードを確認できても、実行できるかを確認する必要があります。前回と同じようにアプリを起動し、Codespaces の転送ポートでサイトを開きます。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として通知したら、**Open in Browser** を選択します。
3. カテゴリ フィルター、出版社フィルター、計画時に決めた組み合わせを試します。
4. リセット動作と結果なしの動作が Issue と決定事項に一致することを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーの停止を依頼します。

## 概要と次のステップ

異なる会話モードを使って機能を構築し、確認しました。このレッスンでは、次を行いました。

- GitHub Issue から新しい Copilot 会話を開始した。
- Plan モードで要件を定義した。
- Autopilot モードで新機能を実装した。
- コードを確認した。
- 転送されたブラウザーで機能を手動検証した。

次は、[カスタム指示を使用][next-lesson]して、コードが文書化されたプラクティスに従う仕組みを詳しく確認します。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンド リファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
