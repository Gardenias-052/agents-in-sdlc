---
title: "演習 1 - カスタム指示（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェント モード →][next-lesson]

生成 AI を扱うときはコンテキストが重要です。[Instruction ファイル][instruction-files]を使うことで、コード生成に必要なガイダンスを Copilotへ提供できます。

この演習では、リポジトリ カスタム指示とパス スコープ instruction ファイルから、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilotへ届く仕組みを確認します。既存の instructions で publishers ヘルパーを生成し、新しいリポジトリ標準を追加して同じプロンプトを再実行し、結果を比較します。

## Instruction ファイル

Tailspin Toys には次の開発ガイドラインがあります。

- データレイヤーには単体テストを用意する。
- UI はダーク モードでモダンな外観にする。
- TSDoc コメントでコードを文書化する。
- 各ファイルの先頭にファイルの目的を説明するコメント ブロックを追加する。

Instruction ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリへのすべてのリクエストに送信されるプロジェクト レベルの指示。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル種別、タスクに適用される指示。

## プロジェクトの instruction ファイルを確認する

1. `.github/copilot-instructions.md` を開き、プロジェクト概要、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** を確認します。
2. `.github/instructions` フォルダーを開き、Astro、Drizzle、テスト等の instructions を確認します。
3. `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` の glob を確認します。
4. `.github/instructions/drizzle.instructions.md` を確認し、関連 instruction と既存ファイルへのリンクを確認します。

## instruction 更新前にプロンプトを実行する

1. 新しい chat を開始し、Copilot Chat のエージェントを選択します。
2. `src/lib/publishers.ts` を開きます。
3. 次のプロンプトを送ります。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたヘルパーが型付き関数、`db` 引数、型付き配戻列になっていることを確認します。
5. TSDoc コメントとファイル ヘッダーがないことを確認します。

> [!CAUTION]
> Copilot は確率的なため、指示なしでも doc コメントを追加する場合があります。その場合でも、instructions 更新後の一貫性の変化を確認してください。

## 新しいリポジトリ標準を追加する

1. `.github/copilot-instructions.md` の **Code formatting requirements** セクションを探します。
2. 次を既存の標準の直下へ追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

3. ファイルを保存します。

## 同じプロンプトを再実行する

1. 新しい chat を開始し、`src/lib/publishers.ts` を開きます。
2. 前と同じプロンプトを送ります。
3. ファイル先頭の目的説明ブロックと、関数の TSDoc コメントが追加されたことを確認します。
4. `src/lib/publishers.ts` と `.github/copilot-instructions.md` の変更を確認し、コミットして `main` へ反映します。

## 概要と次のステップ

Copilot が instruction ファイルからコンテキストを取得する仕組みを確認し、新しいリポジトリ標準を適用しました。

次は、[エージェント モードでフィルタリング機能を構築][next-lesson]します。

## リソース

- [GitHub Copilot customization の instruction ファイル][instruction-files]
- [カスタム指示作成のベスト プラクティス][instructions-best-practices]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[awesome-copilot]: https://github.com/github/awesome-copilot
