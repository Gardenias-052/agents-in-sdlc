---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code 演習を始める前に、Tailspin Toys リポジトリのコピー、作業用 [Codespace][codespaces]、エディターで動作する GitHub Copilot Chat を準備します。

## ラボ リポジトリを設定する

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. **Use this template** を選択し、**Create a new repository** を選択してコピーを作成します。

   ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. イベント主催者の指示に従うか、GitHub Copilot にアクセスできる organization にリポジトリを作成します。

   ![リポジトリ テンプレート設定を入力](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリ パス（**organization-or-user-name/repository-name**）を記録します。

> [!NOTE]
> テンプレートからリポジトリを作成すると、GitHub Issue のバックログも自動作成されます。ワークショップではこの Issue を使用します。

## Codespace を作成する

[GitHub Codespaces][codespaces]はブラウザーからコードの作成、実行、デバッグを行えるクラウド開発環境です。

1. 新しく作成したリポジトリへ移動します。
2. 緑色の **Code** ボタンを選択します。
3. **Codespaces** タブで **+** を選択して Codespace を作成します。

> [!CAUTION]
> 後の演習でこの Codespace に戻ります。ブラウザーのタブを開いたままにしてください。

## Copilot Chat と agent モードを使用する

GitHub Copilot Chat extension が Codespace にインストールされていることを確認します。表示されない場合は [Visual Studio Code Marketplace][copilot-chat-extension]からインストールできます。

1. Codespace に戻ります。
2. Copilot Chat アイコンを選択し、チャット ウィンドウが表示されることを確認します。
3. 必要に応じて GitHub アカウントへ認証します。
4. 「Hello world」のようなメッセージを送信し、Copilot Chat を起動します。

> [!NOTE]
> ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、プロンプトが表示されたら **Reopen in Container** を選択できます。

## 概要

ラボ リポジトリと Codespace を準備し、Copilot Chat を利用できる状態にしました。

## 次のステップ

[演習 1 - カスタム指示][next-lesson]へ進み、プロジェクトの規約を Copilot に教えます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces の開始][codespaces-quickstart]

[codespaces]: https://github.com/features/codespaces
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
