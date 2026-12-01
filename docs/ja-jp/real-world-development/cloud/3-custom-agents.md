---
title: "演習 3 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定タスクや領域向けに専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを定義し、特定の作業へ向けた instructions、ベスト プラクティス、コーディング パターン、ドメイン知識を Copilotへ提供できます。

カスタム エージェントは `.github/agents` または `~/.copilot/agents` の Markdown ファイルで定義します。ファイルには少なくとも `name` と `description` を持つ YAML frontmatter を記述し、その後にエージェントの動作、専門知識、instructions を記述します。

カスタム エージェントと [agent skills][agent-skills-concept]はどちらも Markdown で定義されますが、役割は異なります。**カスタム エージェント**は作業者であり、**スキル**はツールです。カスタム エージェントは独自のコンテキスト ウィンドウを持ち、作業中にスキルや別のエージェントを調整できます。

> [!NOTE]
> カスタム エージェントの作成に唯一の正解はありません。環境とシナリオに合わせてテストと反復を行ってください。

この演習では、次を確認します。

- カスタム エージェントの定義方法。
- カスタム エージェントへタスクを割り当てる方法。

## シナリオ

Tailspin Toys は、視覚的な能力や設定に関係なく、すべてのユーザーがクラウドファンディング プラットフォームへアクセスできるようにします。現在のダーク テーマはテキストと背景のコントラストが不足して読みづらいというフィードバックがありました。デザインチームは、ユーザーがオン・オフできるハイ コントラスト モードの実装を依頼しています。

重要なアクセシビリティ要件のため、カスタム エージェントを使って機能を生成します。

## accessibility カスタム エージェントを確認する

アクセシビリティ用のカスタム エージェントが既に用意されています。内容を確認し、Copilot をどのようにガイドするか理解します。

1. Codespace に戻ります。
2. `.github/agents/accessibility.md` を開きます。
3. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントでは `name` と `description` を持つ frontmatter が必須です。

4. エージェントが確認する以下の内容を確認します。
   - アクセシブルな Web サイトを生成する際の中心的な責務。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴とミス。

## Issue を作成して割り当てる

Mission control は、environment 内のすべてのエージェントを操作する中心的な場所です。Copilot cloud agent にタスクを割り当て、監視し、追加ガイダンスを提供できます。

1. リポジトリへ移動します。
2. **Issues** タブを選択し、**New issue** を選択します。
3. タイトルを `Add high contrast mode to website` に設定します。
4. 説明に次を設定します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. Issue を作成します。
6. 右側の **Assign to Copilot** を選択します。
7. カスタム エージェント一覧から **Accessibility agent** を選択します。
8. **Assign** を選択します。

Copilot がバックグラウンドで作業を開始します。

## 概要と次のステップ

このレッスンでは、チームの専門知識と標準を再利用可能なエージェントへ統合できるカスタム エージェントを確認しました。

次は、Mission control の [エージェント セッションを監視・誘導][next-lesson]します。

## リソース

- [カスタム エージェントの概要][custom-agents]
- [organization でカスタム エージェントを使用する準備][org-custom-agents]
- [enterprise でカスタム エージェントを使用する準備][enterprise-custom-agents]

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
