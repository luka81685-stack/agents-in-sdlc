---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云智能体处理了三项改善用户体验和添加功能的任务。云智能体虽然以异步、自主的方式工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心，可以查看所有拥有未关闭拉取请求 (PR) 的智能体任务、检查已执行的操作，也可以引导正在运行的会话。

本课将学习：

- 使用智能体页面监控云智能体任务。
- 引导正在运行的会话添加其他功能。

## 场景

将高对比度模式任务交给智能体后，团队意识到也可以添加浅色模式。既然已经在调整网站样式并添加切换功能，不妨一并实现。你将引导智能体，让它在实现高对比度模式的同时添加浅色模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的任务状态：

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。应能看到你分配给 Copilot 的任务，例如：
   - 为代码库补充文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一项正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的其他步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 当前的工作状态和采用的方案而变化。

4. 查看右侧显示的 PR 窗格，其中可以查看 PR 和已更改文件，以便进一步监控。

## 引导云智能体

你已经查看正在运行的任务。现在请 Copilot 在实现高对比度模式时也添加浅色模式切换。

1. 选择标题涉及添加高对比度模式的会话。具体标题会因 Copilot 使用的名称和任务当前状态而异。

   ![Mission Control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成环境设置并开始工作。此时会显示类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示词：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中的云智能体任务截图，其中突出显示 Steer active session while copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示词。
5. 留意 Copilot 如何确认收到提示，并将请求纳入工作流程。

## 让 Copilot 继续工作

Copilot 会继续处理更新后的任务！收到消息时，它可能会先完成当前步骤，再将新要求整合到流程中。

与之前一样，这需要几分钟。你可以利用这段时间回顾目前学习的内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面——监控和引导 GitHub Copilot 云智能体任务的中心位置。你可以跟踪所有正在进行和已完成的任务、查看执行过程，并重新引导正在运行的任务以调整范围或补充指引。

你使用 Mission Control 和智能体页面监控任务，并重新引导正在运行的会话添加功能。

Copilot 正在完成无障碍功能。接下来，你将[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
