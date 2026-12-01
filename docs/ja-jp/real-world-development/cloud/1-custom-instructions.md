---
title: "演習 1 - カスタム指示（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を扱う際はコンテキストが重要です。タスクを特定の方法で実行する必要がある場合や Copilot が知るべき背景情報がある場合、そのコンテキストへ到達できるようにします。[Instruction ファイル][instruction-files]でガイダンスを提供し、Copilot が実行内容だけでなく実行方法を理解できるようにします。

この演習では、次を行います。

- リポジトリ カスタム指示とパス スコープの instruction ファイルから、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に届く仕組みを確認する。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加する。

> [!NOTE]
> VS Code および CLI ワークショップとは異なり、この演習では before/after プロンプトを実行しません。Copilot cloud agent は GitHub Issue に対して非同期で作業するため、リアルタイムで両者を並べて比較することは困難です。このワークショップで cloud agent が作成した Pull Request を確認するときに、instruction ファイルの影響を確認できます。

## Instruction ファイル

優れた開発チームである Tailspin Toys には、開発プラクティスに関するガイドラインがあります。たとえば、次の事項があります。

- データ レイヤーには常に単体テストを用意する。
- UI はダーク モードでモダンな外観にする。
- TSDoc コメントをコードへ追加する。
- 各ファイルの先頭に、ファイルの目的を説明するコメント ブロックを追加する。

instruction ファイルを使うことで、Copilot がチームのプラクティスに沿った作業を行えるようにします。

## カスタム指示

カスタム指示を使うと、コーディング スタイルや要件を Copilot が理解しやすくなります。リポジトリ全体または特定のファイル種別に対する指示を作成できます。

- `.github/copilot-instructions.md`: リポジトリへのすべてのリクエストに送信される単一の instruction ファイル。プロジェクト レベルの情報、使用技術、構造、グローバル ガイダンスを記述します。
- `.github/instructions/*.instructions.md`: TypeScript、Astro、テストなど、特定のタスクやファイル種別へのガイドラインを提供します。

> [!NOTE]
> IDEで作業する場合、instruction ファイルは Copilot Chat のコード生成に使用され、コード補完や next-edit 提案には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルのファイルと `applyTo` を持つ `*.instructions.md` ファイルを使用します。

## プロジェクトのカスタム指示を確認する

リポジトリに含まれる instruction ファイルを確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などを確認します。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle、テスト等の instructions を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。
5. 最後に `.github/instructions/drizzle.instructions.md` を確認し、下部の関連 instruction と既存ファイルへのリンクを確認します。

## 新しいリポジトリ標準を追加する

ドキュメントを TSDoc コメントとファイルレベルのコメント ヘッダーとしてコード内に残すというリポジトリ全体のルールを追加します。

1. ターミナルから新しいブランチを作成します。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` を開き、**Code formatting requirements** セクションを探します。
3. 次の Markdown を既存の標準の直下に追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. ファイルを保存します。

## instructions の更新をコミット、Push、マージする

Cloud agent は Issue の対象ブランチから instruction ファイルを読みます。次の演習で cloud agent に Issue を割り当てるときには、変更を `main` に反映しておく必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを Push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` への Pull Request を作成し、マージします。

## 概要と次のステップ

instruction ファイルから Copilot がコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot customization の instruction ファイル][instruction-files]
- [カスタム指示作成のベスト プラクティス][instructions-best-practices]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[awesome-copilot]: https://github.com/github/awesome-copilot
