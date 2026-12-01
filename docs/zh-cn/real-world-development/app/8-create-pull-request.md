---
title: "第 8 课 - 创建并合并功能 PR"
description: "一并审查筛选功能、指令、技能更新、QA 配置文件和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选功能的实现、指令更新、技能更新、质量保证 (QA) 配置文件和测试都保存在同一分支上。现在一并审查这些内容，并创建拉取请求。你已手动合并星级评分拉取请求 (PR)；这次将让 **Agent Merge** 管理该流程。

> [!NOTE]
> 通常，我们会将功能、指令更新、技能更新和 QA 智能体拆分到几个独立的 PR。为简化工作坊流程，这里将整个筛选和质量工作流保留在同一个会话和分支中，并将所有工作纳入此 PR。

本课将：

- 了解 Agent Merge 及其如何自动执行合并生命周期。
- 检查完整的功能 PR 和验证证据。
- 审查后再授权 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选工作流中，你使用 Copilot 规划、实现并验证了功能。现在，Tailspin Toys 希望自动执行剩余的 PR 工作，同时仍由开发者控制合并授权。

## Agent Merge 简介

**Agent Merge** 会在 GitHub Copilot app 中自动执行拉取请求合并前的剩余工作。启用后，应用会话会读取 PR 并处理阻塞项，包括修复失败的持续集成 (CI) 检查、响应审查意见，以及在需要时变基；GitHub 允许后，它便会合并 PR。该流程在后台运行，应用重启后仍会继续，并在 PR 合并后自动关闭。

此前，你一直自行选择 **Merge pull request**。Agent Merge 可以承担这项工作，但它编辑代码和合并的能力仍需要明确授权。授予合并权限前，先审查它可以执行的操作及其工作成果。

## 使用 Agent Merge 管理 PR

所有代码都已创建并审查完成，现在让 Agent Merge 管理 PR 流程。

1. 在智能体选择器中选择 **Default agent**。
2. 选择 **Create PR** 旁的下拉菜单。
3. 选择 **Agent Merge**。按钮会显示为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮以启动流程。只选择下拉菜单中的选项并不会启动流程。

Agent Merge 流程随即启动，它会：

- 使用标题和说明创建拉取请求。
- 如果会话从议题启动，则在 PR 正文中引用相关议题。
- 对目标分支执行变基或处理潜在合并冲突。
- 监控 CI 流程，确保所有检查都通过。
- 监控其他开发者或 Copilot 代码审查人员对 PR 的反馈，并进行更新以解决意见。
- 可以选择在所有检查成功后自动合并 PR。

让 Agent Merge 在所有检查通过后合并 PR。

5. 授予合并权限前，先审查 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁的下拉菜单。
7. 确认 **Merge pull request** 旁有勾选标记。
8. 明确要求智能体合并：

    ```plaintext
    所有必需检查和审批通过后，合并 PR。不要绕过存储库保护。
    ```

9. 跟进处理进度并解决报告的任何阻塞问题。继续之前，确认 PR 状态为 **Merged**；启用合并权限或智能体仍在运行，并不代表 PR 已完成合并。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护或缺失的权限。继续之前，请先解决这些阻塞问题。

## 总结与后续步骤

你已自动执行开发流程中的多个环节，包括生成代码、测试和验证代码，以及管理拉取请求。本课中，你：

- 了解了 Agent Merge 及其如何自动执行合并生命周期。
- 检查了完整的功能 PR 和验证证据。
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

接下来，你将[使用现有画布并创建分类画布][next-lesson]，探索与智能体共同检查、规划和可视化工作的更多方式。

## 资源

- [使用 GitHub Copilot app 管理议题和拉取请求][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
