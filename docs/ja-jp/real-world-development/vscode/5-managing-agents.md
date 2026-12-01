---
title: "演習 5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム エージェント][previous-lesson] |
|:--|

Agent モードでは、Copilot がコードベースを調査し、変更を提案し、ファイルを編集し、コマンドを実行します。VS Code の Copilot Chat では、ツール呼び出しとファイル編集をリアルタイムで確認できます。

この演習では、次を行います。

- accessibility エージェントの作業をリアルタイムで監視する。
- 提案されたファイル編集を確認し、個別に保持または元に戻す。
- セッション中にライト モード トグルの追加を指示する。

## Copilot の進捗を監視する

1. 演習 4 の Copilot Chat に戻ります。
2. エージェントがファイルを読み、編集し、ターミナル コマンドを実行する様子を確認します。
3. ファイル編集が提案されたら、差分を確認します。
   - **Keep** で変更を受け入れます。
   - **Undo** で変更を元に戻し、別の案を依頼します。
4. チャット上部の **Files changed** を開くと、セッション中に変更されたファイル一式を確認できます。

> [!NOTE]
> ターミナル コマンドなど権限が必要なツール操作では、エージェントが **Allow** プロンプトを表示します。安全だと確認できるコマンドだけ承認してください。

ハイ コントラスト モードの実装が完了し、変更概要が表示されるまで待ちます。

## ライト モードを追加するよう誘導する

ハイ コントラスト モードの実装後、同じ会話でライト モード トグルを追加します。

1. Copilot Chat に次のフォローアップを送ります。

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. エージェントは既存の変更を調査し、ライト モードの追加案を提案します。
3. 新しい編集ごとに **Keep** または **Undo** を選択します。
4. エージェントが望まない方向へ進む場合は、チャット入力横の **Stop** を押し、明確なフォローアップを送ります。

## 変更ファイル一式を確認する

コミット前に変更を確認します。

1. VS Code の Source Control を開きます。
2. 変更されたファイル一覧を確認します。
3. Astro コンポーネント、スタイル、関連テストを確認し、ARIA 属性、キーボード操作、semantic HTML、localStorage による設定保持が反映されていることを確認します。
4. 問題がない場合は変更をステージしてコミットします。

## 概要と次のステップ

Agent Mode を使ってセッションを監視し、各編集を確認し、フォローアップ プロンプトで作業を拡張しました。

次は、[Copilot の作業を反復改善][next-lesson]します。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [Agent mode の使用][agent-mode]

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
