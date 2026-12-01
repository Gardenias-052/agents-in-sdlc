---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

前两节练习中，你让 Copilot cloud agent 承担了三个独立任务，用于改善用户体验并添加功能。cloud agent 虽然是异步、自主运行的，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，你可以查看所有已创建开放拉取请求 (PR) 的智能体任务，探索它执行的操作，甚至引导正在进行的会话。

本课将：

- 探索智能体页面，监控 cloud agent 任务。
- 引导正在进行的会话，请求添加其他功能。

## 场景

将高对比度模式任务分配给智能体后，团队意识到同时添加浅色模式也是个好时机。既然正在更新网站样式并添加切换功能，加入浅色模式也很合理。你将引导智能体的工作，确保它同时添加浅色模式和高对比度模式。

## 查看 Copilot cloud agent 任务

查看分配给 Copilot cloud agent 的所有任务的当前状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。你应该能看到分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 显示的具体步骤会根据 Copilot 的工作状态和采用的方案而变化。

4. 另请查看右侧显示的拉取请求 (PR) 窗格。在此处可以查看 PR 和更改的文件，以便进一步监控。

## 引导 cloud agent

现在已经查看正在进行的任务，让 Copilot 在实现高对比度模式时也添加浅色模式。

1. 选择标题中提到添加高对比度模式的会话。确切标题会根据 Copilot 使用的名称和当前工作状态而有所不同。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始执行任务。出现与以下示例类似的消息时，就表示已开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    我们正在实现高对比度模式，同时也添加浅色模式。此模式也应有一个开关，供用户选择自己偏好的显示模式。
    ```

    ![Copilot agents 页面中突出显示“Steer active session while Copilot is working”对话框的云端智能体任务截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认收到提示并将它纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务！它会先完成发送消息时正在执行的具体步骤，然后再将新请求纳入工作流程。

和之前一样，这需要几分钟。此时可以暂停一下，回顾至今学到和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot agents 页面，它是监控和指导 GitHub Copilot cloud agent 任务的中心位置。在此任务控制中心，你可以跟踪所有正在进行和已完成的任务、审查处理过程，甚至重定向正在进行的任务以调整范围或补充指导。

你探索了以下概念：

- 使用任务控制中心和智能体页面监控 cloud agent 任务。
- 重定向正在进行的会话，请求添加其他功能。

Copilot 正在完成无障碍功能，现在可以开始[迭代优化 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代优化 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
