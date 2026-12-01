---
title: "レッスン 4 - カスタム指示で Copilot をガイドする"
description: "リポジトリ instructions を確認し、ドキュメント標準を追加してフィルタリング コードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を扱う際はコンテキストが重要です。タスクを特定の方法で実行する必要がある場合は、そのガイダンスを Copilot が利用できるようにします。[Instruction ファイル][instruction-files]には、必要なコードだけでなく、コードの構成方法も記述します。フィルタリングを構築したところで、Copilot が使用した instructions を確認し、ドキュメント標準を追加してコードへ適用します。

このレッスンでは、次を行います。

- リポジトリ instructions とパス スコープの instruction ファイルがエージェントへ届く仕組みを確認する。
- コーディング標準に従うよう instructions ファイルを更新する。
- instruction ファイルがコードへ与える影響を確認する。

## シナリオ

優れた開発チームである Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次の事項があります。

- コメントはコードを言い換えるのではなく、意図と自明でない判断を説明する。
- `db/` と `src/lib/` のエクスポートされた関数には、目的、引数、戻り値を TSDoc/JSDoc で文書化し、該当する場合は注入可能な `db` 引数も記述する。
- 再利用可能な Astro コンポーネントには `Props` の契約を文書化し、関連コードが変更されたらコメントも更新する。
- 既存のフォーマットと lint ガイダンスを維持する。

instruction ファイルを使用することで、Copilot が開発プラクティスに沿った作業を行うための適切な情報を得られるようにします。

## Instruction ファイル

カスタム指示を使うと、Copilot にコンテキストや設定を提供し、コーディング スタイルや要件を理解しやすくできます。リポジトリ全体または特定のファイル種別に対する指示を作成できます。

instruction ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリへの**すべての**リクエストに送信される単一の instruction ファイル。ほとんどのリクエストに関係するプロジェクト レベルの情報を記述します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル種別、タスクのガイドラインを提供します。

> [!NOTE]
> environment により、その他の instruction 形式やサポート範囲は異なります。特定の形式に依存する前に、[カスタム指示のサポート リファレンス][custom-instructions-support]を確認してください。

## プロジェクトのカスタム指示ファイルを確認する

スターター プロジェクトには instruction ファイルが含まれています。変更を加える前に、既存の内容と影響を確認します。

1. Codespace に戻ります。
2. Codespaces エディター（ターミナルではなく）で `.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡潔な説明とコーディング ガイダンスを確認します。この instructions はリポジトリ内の Copilot 操作すべてに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro、Drizzle、テストなどの instructions があることを確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。これは、instructions を適用するファイルを決める glob を設定します。
6. `.github/instructions/drizzle.instructions.md` を開き、他の instruction ファイルや既存プロジェクト ファイルへのリンクを確認します。これにより、大きな instruction 一式を再利用可能な小さなファイルへ分割し、Copilot に参照例を提示できます。

## チーム ガイダンスに合わせて instruction ファイルを更新する

既存ファイルは良い出発点ですが、不足があります。コアの `copilot-instructions.md` を変更し、新しく生成される TypeScript に TSDoc コメントを追加します。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを探します。およそ 35 行目付近にあります。
2. 次の項目を最後の箇条書きとして追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動保存されます。

## 更新したガイダンスを使用する

Copilot CLI は会話開始時にリポジトリ instructions を読み込みます。instructions を保存したら、フィルタリングの会話を終了して再開し、機能のコンテキストを失わずに新しいガイダンスを使わせます。

1. フィルタリングの会話が開いている場合は `/exit` を入力します。Copilot CLI は会話を自動保存します。
2. `game-filters-cli` ブランチのリポジトリルートから保存済み会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたらフィルタリングの会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新されたガイダンスの適用を依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力して変更された TypeScript ファイルを確認します。新しく生成された TSDoc コメントがコードを正確に説明していることを確認します。

## 概要と次のステップ

Copilot CLI が instruction ファイルからコンテキストを取得する仕組みを確認し、新しい標準を機能へ適用しました。

次は、[再利用可能な quality-checks スキルをカスタマイズして実行][next-lesson]し、lint とテストを一貫して実施します。

## リソース

- [Copilot CLI 用カスタム指示の追加][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [カスタム指示作成のベスト プラクティス][instructions-best-practices]
- [Awesome Copilot - instruction ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
