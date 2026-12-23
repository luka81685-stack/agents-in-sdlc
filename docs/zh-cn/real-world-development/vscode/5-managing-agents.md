---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

使用智能体模式时，GitHub Copilot 会自主探索代码库、提出更改、编辑文件并运行命令。由于这些工作会实时在本地计算机上进行，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。你可以内联审查每项差异、接受或拒绝单项更改，并通过后续提示词引导对话，在不离开编辑器的情况下优化或扩展工作。

本练习将学习：

- 实时监控无障碍智能体的工作。
- 审查并接受提议的文件编辑。
- 在会话进行时引导智能体，在高对比度模式旁添加浅色模式切换。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义智能体正在实现高对比度模式。工作进行期间，设计团队提出了额外要求：为觉得默认主题过暗的用户添加浅色模式切换。与其从头开始新对话，不如引导现有会话扩展功能。

## 监控 Copilot 的进度

Copilot Chat 视图会显示智能体执行的每个步骤，包括探索的文件、运行的命令和提出的编辑。每项文件编辑都会以内嵌差异显示，并提供 **Keep** 和 **Undo** 控件。

1. 返回练习 4 中的 Copilot Chat 视图。
2. 智能体工作时，滚动对话查看每次工具调用。可以看到文件读取、文件编辑和请求运行的终端命令。
3. 智能体提出文件编辑时，差异会以内嵌形式显示：
   - 选择 **Keep** 接受更改。
   - 选择 **Undo** 撤销更改，让智能体重新尝试。
4. 也可以打开 Chat 顶部的 **Files changed** 指示器，查看智能体在此会话中修改的全部文件。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow** 提示。只批准你认可的命令。

5. 等待智能体完成高对比度模式。它会显示总结所做更改的最终消息。

## 引导智能体添加浅色模式

高对比度模式已实现，现在扩展同一段对话，添加浅色模式切换。由于继续使用同一会话，智能体会保留先前工作的上下文，包括修改的组件、采用的样式方式和本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示词：

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. 智能体会继续之前的工作，检查已完成的更改，并提出浅色模式的新增内容。
3. 像之前一样逐项审查新编辑，使用 **Keep** 或 **Undo**。
4. 如果智能体的实现方向不符合预期，例如试图重构切换 UI，可选择 Chat 输入框旁的 **Stop** 按钮停止它，再发送澄清提示词。

> [!TIP]
> 在进行中的会话中引导智能体，比重新开始更快。可以发送后续提示词要求调整（例如“简化 CSS，使用 CSS 变量而不是重复选择器”）、纠正方向（例如“不要添加第三个切换项，将浅色模式整合到现有设置面板中”），或扩展范围（例如“也为两个切换项添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查智能体修改的全部内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 审查更改文件列表。应能看到 Astro 组件、样式和相关测试的更新。
3. 打开部分已更改文件并查看差异。确认自定义智能体提出的无障碍模式已落实，包括 ARIA 属性、键盘导航、语义化 HTML 和本地存储持久化。
4. 满意后，在 Source Control 面板中暂存并提交更改。下一课会发布这些更改。

## 总结与后续步骤

你使用 Copilot Chat 智能体模式监控并引导正在进行的会话，逐项审查文件编辑、接受或拒绝更改，并通过后续提示词扩展任务，同时保留原有上下文。

本课中，你：

- 实时监控智能体的工作。
- 接受或拒绝单项文件编辑。
- 使用后续提示词引导正在进行的会话。

在[下一课][next-lesson]中，你会将无障碍工作发布为拉取请求，并审查本实验中本地自定义智能体生成的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
