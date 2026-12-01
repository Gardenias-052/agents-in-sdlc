---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に、環境を準備します。Tailspin Toys リポジトリのコピーを作成し、instruction ファイルの編集と cloud agent が生成した作業を確認できる [Codespace][codespaces]を用意します。

## ラボ リポジトリを設定する

作成するコード用のリポジトリを用意するには、[テンプレート][template-repository]からコピーを作成します。新しいリポジトリにはラボに必要なファイルがすべて含まれます。

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. ラボ リポジトリ ページで **Use this template** を選択し、自分のリポジトリを作成します。続いて **Create a new repository** を選択します。

   ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一部として参加する場合は、メンターの指示に従います。それ以外の場合は、GitHub Copilot にアクセスできる organization に新しいリポジトリを作成できます。

   ![リポジトリ テンプレート設定を入力](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリ パス（**organization-or-user-name/repository-name**）を記録します。

## Codespace を作成する

次に Codespace を使って演習を完了します。[GitHub Codespaces][codespaces]はブラウザーからコードの作成、実行、デバッグを行えるクラウド開発環境です。

1. 新しく作成したリポジトリへ移動します。
2. 緑色の **Code** ボタンを選択します。

   ![Code ボタンを選択](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンで新しい Codespace を作成します。

   ![新しい Codespace を作成](../../../_images/ex0-create-codespace.png)

作成には数分かかります。ローカルでサービスを手動セットアップする場合に比べれば速いです。

> [!CAUTION]
> 後の演習でこの Codespace に戻ります。ブラウザーのタブを開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers]内で実行できます。どちらも必要な前提環境を提供します。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、プロンプトが表示されたら **Reopen in Container** を選択してください。

## 概要

ラボ リポジトリのコピーを作成し、Copilot cloud agent と協働する Codespace の作成プロセスを開始しました。

## 次のステップ

cloud agent が従うカスタム指示を追加します。[演習 1 - カスタム指示][next-lesson]へ進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces の開始][codespaces-quickstart]

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
