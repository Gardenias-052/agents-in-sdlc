---
title: "练习 2 - 使用 Copilot Agent 模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行一些操作，例如运行测试。作为开发者，你通常需要找到所有相关文件、进行更改、运行测试、调试、确定漏改了哪个文件，再次更新……后续工作还会有很多。

Copilot Agent 模式正是为此而设计的。

Copilot Agent 模式可以在 IDE 中更自主地工作。它的行为类似开发者：先探索现有项目结构，执行所需更新，运行测试等任务，并自动修复发现的问题。现在来了解如何使用 Agent 模式为网站添加新功能。

> [!NOTE]
> 智能体模式和 cloud agent 名称相似，但适用于两种不同的体验。智能体模式在 IDE 中执行任务，支持快速反馈和交互。cloud agent 则像团队成员一样异步工作，通过议题和拉取请求与你协作。

本练习将介绍：

- Copilot Agent 模式如何探索项目、识别相关文件并协调更改。
- GitHub Copilot Agent 模式如何跨 UI 和数据层实现新功能。
- 合并到代码库之前，如何审查 Copilot Agent 模式生成的更改和测试。

## 场景

游戏列表不断扩大，你希望允许用户按类别和发行商筛选。上一课中已添加发行商辅助函数，现在将使用 Copilot Agent 模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

进行任何更改前，先探索 Tailspin Toys 网站，了解它目前的功能。

此网站是一个以开发者为主题的桌游众筹平台，允许用户浏览游戏列表和详情。网站是单体 Astro 应用，页面通过 Drizzle ORM 在构建时直接查询本地 SQLite 数据库，没有独立的后端 API 或客户端 UI 框架。可复用的数据访问辅助函数放在 `src/lib/` 中；需要交互功能时，使用调用标准 DOM API 的精简 Astro `<script>`。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单个 Astro 开发服务器。按照以下步骤在 GitHub Codespace 中运行：

1. 返回 codespace。上一课结束后，你应该已切回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），在 Codespace 中打开新终端窗口。
3. 创建并切换到用于筛选功能的新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器准备就绪后，会显示类似以下内容的横幅，其中包含 URL：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出提示框，询问是否要在浏览器窗口中打开 `http://localhost:4321`，选择 **x** 将其关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择终端中的 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 使用 codespace 时，选择 Codespace 终端中的 localhost URL 会自动将你转到 `https://<your-codespace-name>-4321.app.github.dev/`。这是连接到 Codespace 的专用隧道，网站服务器现已在其中运行！

### 探索网站

网站启动后，可以探索它的功能。网站主要包含以下功能：

- **主页**：显示桌游列表，包括标题、图片和简介。
- **游戏详情页**：选择游戏后，会打开详情页并显示更多信息，包括标题、简介、发行商和类别。

## 使用 Copilot 探索待办列表

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始干净的新对话。模式和模型的选择因练习而异；每个步骤会在相关处说明。

网站的初始实现已经可以正常工作，但我们希望添加新功能来改进网站。先查看待办列表。从模板创建项目时，系统已自动创建一组议题；现在让 GitHub Copilot 显示这些议题。

1. 在 Chat 视图的智能体下拉列表中选择 **Agent**。**Agent** 智能体会自主规划并跨文件实现更改、运行终端命令和调用工具。

   ![显示 Chat 视图智能体选择器的截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并未偏好某个模型。编写本工作坊时使用了 Claude Sonnet 4.5，因此将它列入说明，希望代码建议相对一致，以提供良好体验。不过，由于 LLM 的结果具有概率性，你收到的建议可能与工作坊中的示例不同。这完全正常，也是预期情况。

> [!NOTE]
> 由于 LLM 具有概率性，Copilot 可能会使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示，询问 GitHub 存储库中的待办议题：

   ```plaintext
   请显示我的 GitHub 存储库中的待办事项，并根据对用户最有用的程度帮助我确定优先级。
   ```

4. 选择 **Continue** 以运行列出所有议题的命令。
5. 查看生成的议题列表。

注意 Copilot 还会根据它认为对用户最有帮助的程度，为这些事项排序。

## 查看指令文件

让智能体生成代码前，先查看将用于提供工作上下文的指令文件。我们将使用[用户界面 (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) 文件了解如何为网站添加功能。

1. 在 codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看添加功能的整体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍访问原则。
   - 指向各类文件专用指令的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指令文件可以引用其他指令文件和项目文件。路径相对于指令文件所在位置，因此可以复用指令、将复杂指导拆分成更容易管理的小块，并提供示例和模板。

## 实现筛选功能

完成筛选功能至少需要对应用进行三项更改：

- 在数据层（`src/lib/`）添加或完善剩余筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页面，加入筛选 UI。

此外，合并前还需要运行并通过测试。Copilot Agent 模式可以为你完成这些任务！现在来添加筛选功能。

1. 继续当前 Copilot 对话，或选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions** 和 **ui** 作为指令文件。

   ![选择 UI 指令文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的智能体下拉列表中仍选中 **Agent**。

   ![显示 Chat 视图智能体选择器的截图。](../../../_images/shared-chat-mode-selector.png)

4. 确认仍选择 **Claude Sonnet 4.5** 作为模型。
5. 使用以下提示，让 Copilot 根据待办列表中相关议题实现功能：

   ```plaintext
   请根据待办列表中相关 GitHub 议题的要求，更新网站以支持按发行商和类别筛选。上一课已添加发行商辅助函数，请保留并酌情完善该工作，同时完成剩余的数据层、UI 和测试。结束前确保所有测试都通过。服务器已经在运行，无需重新启动。
   ```

6. 观察 Copilot 如何先探索项目并找到与目标功能相关的文件。你应该会看到它找到数据层辅助函数、UI 和测试，然后开始修改文件并运行测试。

   ![显示 Copilot 正在探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个任务，例如探索项目、修改文件和运行测试。根据任务复杂度和代码库规模，这可能需要几分钟。在此过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有更改都会提供 **Keep** 或 **Undo** 选项，因此无需在工作进行时选择。

7. 按 Copilot 的提示选择 **Continue** 运行测试。

   ![Copilot Chat 窗格中询问用户是否允许运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会出现停顿，甚至有些测试失败。这没有关系！Copilot 会在生成代码和运行测试之间来回迭代，直到完成任务且未检测到错误。

   ![Copilot Agent 模式完整 Chat 会话的截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，留意潜在问题。

> [!CAUTION]
> 请始终审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行网站的浏览器，试用新功能！
11. 确认所有功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结与后续步骤

恭喜！本练习介绍了如何使用 GitHub Copilot Agent 模式为 Tailspin Toys 网站添加新功能。你了解了：

- GitHub Copilot Agent 模式如何跨 UI 和数据层实现新功能。
- Copilot Agent 模式如何探索项目、识别相关文件并协调更改。
- 合并到代码库之前，如何审查 Copilot Agent 模式生成的更改和测试。

接下来，[使用 Playwright MCP 服务器测试功能][next-lesson]并创建拉取请求。

### 额外探索练习——实现分页

随着游戏列表不断扩大，网站将需要分页功能。使用本练习中学到的技能，提示 Copilot 更新网站以实现分页。编写代码时可考虑：

- 遵循现有最佳实践，包括使用现有指令文件。
- 规划分页的实现方式，考虑允许用户选择每页项目数或使用固定值。
- 编写提示时，提供 Copilot 所需的指导，确保按预期实现功能。
- 你可能需要与 GitHub Copilot 反复协作，提出修改要求并补充上下文。这正是与 Copilot 协作时的常见流程！

## 资源

- [Copilot ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
