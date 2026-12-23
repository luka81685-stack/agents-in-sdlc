---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行测试等操作。开发人员往往需要找到所有相关文件、进行更改、运行测试、排查问题、发现遗漏的文件，再继续修改……这样的工作会不断重复。

这时就可以使用 Copilot 智能体模式。

Copilot 智能体模式可以在 IDE 中更自主地工作。它会先探索项目结构，再进行所需更新、运行测试等任务，并自动修复发现的问题。接下来了解如何使用智能体模式为网站添加新功能。

> [!NOTE]
> 智能体模式和云智能体名称相似，但提供的是两种不同体验。智能体模式在 IDE 中执行任务，便于快速反馈和交互。云智能体则像团队中的结对程序员，通过议题和拉取请求异步与你协作。

本练习将学习：

- Copilot 智能体模式如何探索项目、定位相关文件并协调更改。
- 如何使用 GitHub Copilot 智能体模式跨 UI 和数据层实现新功能。
- 合并代码前，如何审查 Copilot 智能体模式生成的更改和测试。

## 场景

随着游戏列表不断增长，你希望用户可以按类别和发行商筛选游戏。上一练习已经添加了发行商辅助函数，现在将使用 Copilot 智能体模式完成其余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

开始更改前，先探索 Tailspin Toys 网站，了解其当前功能。

网站是一个以开发者为主题的桌游众筹平台，用户可以浏览游戏列表和游戏详细信息。它是单一 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库；没有单独的后端 API 或客户端 UI 框架。可复用的数据访问辅助函数位于 `src/lib/`，交互功能则使用标准 DOM API 编写范围有限的 Astro `<script>`。

### 启动网站

项目提供 `npm run dev` 任务，用于启动单一 Astro 开发服务器。请在 GitHub Codespace 中按以下步骤运行：

1. 返回 Codespace。上一练习结束后应已切换回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）在 Codespace 中打开新终端。
3. 为筛选功能创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，会显示类似下面的 URL：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现对话框，提示打开 `http://localhost:4321` 浏览器窗口，请选择 **x** 将其关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择终端中的 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 Codespace 终端中选择 localhost 链接时，系统会自动将其重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是通往 Codespace 的私有隧道，网站服务器现在运行在该环境中。

### 探索网站

网站运行后，可以探索其功能：

- **主页**：显示桌游列表，包括标题、图片和描述。
- **游戏详细信息页**：选择游戏后进入详细信息页，查看标题、描述、发行商和类别等信息。

## 使用 Copilot 探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，请返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始全新对话。不同练习的模式和模型选择可能不同，相关步骤会在适用时说明。

网站的初始实现已经可用，但我们还要添加新功能。先查看待办事项。使用项目模板创建项目时，系统已自动创建一组议题；请 GitHub Copilot 列出这些议题。

1. 在 Chat 视图的智能体下拉列表中选择 **Agent**。**Agent** 智能体可以自主规划并跨文件实现更改、运行终端命令和调用工具。

   ![Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并不偏好某个模型。编写本研讨会时使用的是 Claude Sonnet 4.5，因此示例中采用该模型，以便尽量保证体验一致。不过，LLM 具有概率性，你看到的建议可能与示例不同。这是正常且预期的情况。

> [!NOTE]
> 由于 LLM 的概率特性，Copilot 可能会使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示词，询问待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，允许它运行命令列出所有议题。
5. 查看生成的议题列表。

Copilot 还根据对用户的帮助程度排列了优先级。

## 查看指令文件

让智能体生成代码前，先查看用于提供上下文的指令文件。本练习将使用 [UI 指令文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，其中介绍了向网站添加功能的处理方式。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看其中的总体指引，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 指向 Astro、Tailwind CSS 和 Drizzle 等具体指令文件的链接。

> [!TIP]
> 指令文件可以引用其他指令文件和项目文件。路径相对于指令文件所在位置，因此可以复用指引、将复杂说明拆分成小块，并为 Copilot 提供示例和模板。

## 实现筛选功能

完成筛选功能至少需要对应用做三项更新：

- 在数据层 (`src/lib/`) 中添加或完善筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页，加入筛选 UI。

合并前还要运行并通过测试。Copilot 智能体模式可以完成这些工作。

1. 可在当前对话中继续，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 `ui` 指令文件。

   ![选择 UI 指令文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的智能体下拉列表中仍选择了 **Agent**。

   ![Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 确认仍选择 **Claude Sonnet 4.5** 模型。
5. 使用以下提示词，让 Copilot 根据待办事项中的相关议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 探索项目并查找相关文件，包括数据层辅助函数、UI 和测试，然后修改文件并运行测试。

   ![Copilot 探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会探索项目、修改文件并运行测试。根据任务复杂度和代码库规模，这可能需要几分钟。过程中编辑器可能会显示 **Keep** 和 **Undo** 按钮。Copilot 完成后，每项更改都会显示 **Keep** 或 **Undo**，因此无需在工作进行时提前选择。

7. Copilot 提示时，选择 **Continue** 运行测试。

   ![Copilot Chat 窗格中确认是否运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，也可能有测试暂时失败。这没有关系！Copilot 会在生成代码和运行测试之间反复迭代，直到完成任务并且不再发现错误。

   ![完整 Copilot 智能体模式 Chat 会话的截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查找潜在问题。

> [!CAUTION]
> 始终要审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行网站的浏览器，探索新功能。
11. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结与后续步骤

恭喜你使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加功能。本练习中，你了解了：

- Copilot 智能体模式如何跨 UI 和数据层实现功能。
- 智能体模式如何探索项目、查找相关文件并协调更改。
- 合并代码前如何审查智能体模式生成的更改和测试。

接下来，使用 [Playwright MCP 服务器测试功能][next-lesson]，并为其创建拉取请求。

### 加分探索练习——实现分页

随着游戏列表增长，网站需要支持分页。可以运用本练习中学到的技能，请 Copilot 添加分页。规划代码时可以考虑：

- 遵循现有最佳做法，包括使用项目现有的指令文件。
- 决定如何实现分页，例如允许用户选择每页数量，或固定页大小。
- 编写提示词时提供 Copilot 所需的指导。
- 可能需要多次迭代，通过请求更改和补充上下文来改进结果。这是使用 Copilot 的正常流程。

## 资源

- [Copilot 的 ask、edit 和 agent 模式：功能及使用时机][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
