---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债务问题，例如尚未解决的安全问题、需要更新的旧代码，或因缺少实施时间而长期搁置的功能请求。GitHub Copilot cloud agent 可以自主执行更新代码和添加功能等任务。智能体完成工作后，会创建一个草稿 PR，供开发者审查。这样可以将繁琐任务交给智能体处理，加快开发流程，让开发者专注于更重要的工作。

本练习将使用 Copilot cloud agent：

- 自定义代码生成环境。
- 确保操作安全。
- 了解明确界定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些亟待处理的技术债务。最初受雇开发网站的承包商没有妥善编写文档，事实上，你会发现项目完全缺少文档。团队希望首先为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队已准备好改善游戏发现体验。他们希望每款游戏的详情页显示相关游戏，也就是相同类别的其他游戏，方便用户继续浏览。团队暂时不需要完善的实现，只需要能用于 UX 验收测试的版本。目前这项工作会阻塞后续工作，但还有优先级更高的议题。

这类工作很容易被不断推迟，正适合交给 Copilot cloud agent。它可以异步处理任务，让开发者继续其他工作，之后再回来审查 Copilot 的成果并确认一切符合预期。

## 了解 GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以像人类开发者一样在后台执行任务。就像与人类开发者协作一样，你可以通过多种方式委派任务，例如[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配议题后，Copilot 会创建草稿拉取请求来跟踪进度、设置工作环境并开始处理任务。你可以在 Copilot 会话运行期间或完成后查看详情。解决方案准备好供你审查时，它会在拉取请求中提及你。

## 明确界定任务范围的重要性

GitHub Copilot 并非魔法工具，不能替你省去思考过程。即使看似简单的操作，深入分析后也会发现其复杂性，因此[务必为 Copilot cloud agent 明确界定任务范围][cloud-agent-best-practices]。请把它当作 AI 结对程序员：分阶段工作、不断学习、尝试和调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 此存储库中的自定义指令

前面的练习介绍了自定义指令及其如何指导 Copilot。如果你已完成自定义指令练习，就已看到 `.github/copilot-instructions.md` 的作用；如果尚未学习，现在正好快速查看一下。将工作分配给 Copilot cloud agent 前，先只读查看此存储库中已有的指令文件，稍后便能发现这些文件产生的影响。

在存储库的 GitHub 网站页面中，或在已启动的 codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` frontmatter，它会将这些指令限定在 `**/*.test.ts` 文件。

下一部分将 `Code lacks documentation` 议题分配给 cloud agent 时，注意查看生成的拉取请求是否包含 TSDoc 文档注释、TypeScript 约定和注释头；这些都来自上述指令文件。之后的练习还会再次带你审查 PR。

## 为 Copilot cloud agent 设置开发环境

无论由谁编写代码，通常都需要特定环境并运行一些设置脚本，以确保环境正常。将任务分配给 Copilot 时也是如此，因为它会以类似软件工程师 (SWE) 的方式完成工作。

cloud agent 使用 [GitHub Actions][github-actions] 执行工作。你可以创建一个[专用设置工作流][setup-workflow]，配置在 `.github/workflows/copilot-setup-steps.yml` 文件中，让它在开始工作前运行。这能确保它可以使用所需的开发工具和依赖项。实验已预先配置好此工作流，以便顺利学习并简化流程。它会确保 Copilot 可以使用 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及为单体 Astro 应用迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的“Actions”选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 为*你的步骤*配置所需的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），则需要 `contents: read` 权限。如果设置步骤未克隆存储库，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在基于 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

它看起来与其他 GitHub 工作流文件类似，但有几个要点：

- 它只包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- 注意 `workflow_dispatch` 触发器。它允许你从存储库的 **Actions** 选项卡手动运行工作流，这样可以先测试工作流是否成功，再等待 Copilot 运行它。

## 添加文档

每个人都知道文档的重要性，但大多数项目的文档要么已经过时，要么根本不存在。这种技术债务往往无人处理，降低工作效率，也增加维护代码库或引入新开发者的难度。Copilot 擅长创建文档，因此非常适合将这类议题交给 Copilot cloud agent。它会在后台生成所需文档。之后的练习中，你会回来审查这些成果。

1. 在新的浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建新议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    我们组织要求在适当情况下为函数和方法添加 TSDoc 文档注释。遗憾的是，近期更新没有遵循此标准。我们需要更新现有代码，在能够阐明行为的地方添加文档注释。
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开刚创建的拉取请求 (PR)，其标题应类似于 `[WIP]: Code lacks documentation`。如果列表中还没有新 PR，请稍等片刻，然后刷新浏览器窗口。
12. 几分钟后，你应该会看到 Copilot 创建了待办事项列表。

> [!NOTE]
> Copilot 生成的待办事项列表可能需要几分钟才会显示在 PR 中。Copilot 正在创建环境（运行前面提到的工作流）、分析项目并确定最佳处理方案。

13. 查看列表和它计划完成的任务。
14. 向下滚动拉取请求时间线，你应该会看到 Copilot 已开始处理议题的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 你可能需要刷新页面才能看到更新后的状态指示器。

16. 查看实时会话，了解 Copilot 如何解决问题，包括探索代码并了解当前状态、暂停思考并确定合适的计划，以及编写代码。

这可能需要几分钟。Copilot cloud agent 的主要目标之一是异步执行任务，让我们有空处理其他工作。接下来，我们会利用这一点：再分配一个任务给 Copilot cloud agent，然后开始编写应用的新功能。

## 在游戏详情页添加相关游戏部分

如前所述，GitHub Copilot cloud agent 的一大优势是可以拆分工作：你专注于一组任务时，它可以处理另一组。为设计团队添加相关游戏部分可能不会花太久，但这段时间仍可用于其他工作。现在将任务分配给 Copilot cloud agent！

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择空白模板 **Blank issue**。
5. 将 **Title** 设置为：`Show related games on the game details page`
6. 将 **Description** 设置为：

    ```markdown
    我们希望在每款游戏的详情页显示相关游戏，帮助用户发现更多游戏。设计团队想探索用户体验并进行一些验收测试。需求如下：

   - 在 `src/lib/` 中添加一个数据访问辅助函数，用于返回与指定游戏属于相同类别的其他游戏，但不包括指定游戏本身
   - 在游戏详情页显示“Related games”部分，并使用该辅助函数
   - 处理没有相关游戏的情况
   - 为新辅助函数创建单元测试
   - 创建 PR 前，确保所有测试通过
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

很快，你会看到议题中的第一条评论旁出现 👀，表示 Copilot 已开始处理任务！

![Copilot 使用眼睛表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理第二个请求！Copilot cloud agent 的工作方式类似软件工程师 (SWE)，因此无需一直监控它；等任务完成后再审查即可。现在来创建并使用自定义智能体。

## 总结与后续步骤

本课介绍了 [GitHub Copilot cloud agent][copilot-agents]。你可以将议题分配给 cloud agent，让它异步处理。你可以使用 Copilot 处理技术债务、创建新功能，或协助将代码从一个框架迁移到另一个框架。

你探索了以下概念：

- 自定义代码生成环境。
- 确保操作安全。
- 明确界定议题范围的重要性。
- 将议题分配给 Copilot。

cloud agent 正在后台工作，现在可以开始创建和使用自定义智能体。[Copilot cloud agent 也可以使用 MCP 服务器][cloud-agent-mcp]，并且可以读取我们在前面的模块中介绍过的自定义指令。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
