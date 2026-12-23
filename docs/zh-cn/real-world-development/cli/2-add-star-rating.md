---
title: "第 2 课 - 添加星级评分：快速上手"
description: "使用 Copilot CLI 为游戏卡片添加评分，在转发的浏览器中审查更改，并将其作为第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

安装 Copilot CLI 并尝试过一次对话后，现在可以开始对项目做第一次更改了。我们先从小处着手：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示。你将请智能体展示评分、审查更改，并将其作为第一个拉取请求合并。

本课将学习：

- 在功能分支上启动一段聚焦的 Copilot 对话。
- 请智能体对项目进行小幅更改。
- 使用 `/diff` 审查更改。
- 运行应用，在 Codespaces 转发的浏览器中确认结果。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，游戏详细信息页已经显示评分。不过，主页上的游戏卡片只显示标题、类别、发行商和描述。作为热身练习，你将请智能体在每张卡片上显示现有评分。这项小而独立的更改很适合第一次使用会话。

## 对话的组成

**对话**是你使用 Copilot CLI 完成任务的空间。与 Copilot app 不同，普通 CLI 对话使用终端中当前检出的存储库和 Git 分支，不会创建专用工作树。保存的对话可以让你稍后返回同一段交流，而文件和分支仍是磁盘上普通的 Git 状态。

在对话中，你会看到三类内容：你发送的提示词和智能体的响应、智能体探索和编辑文件时执行的工具操作，以及可通过 `/diff` 检查的更改。

## 开始对话并提出更改请求

现在开始一个新对话，实现这项功能。

1. 返回 Codespace。
2. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果 Copilot 尚未运行，请执行以下命令：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 启动新会话，然后按 <kbd>Enter</kbd>。
5. 使用以下提示词请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目，找到显示游戏详情的文件，并创建所需代码。现在，你已经使用 Copilot CLI 添加了一项功能！

## 审查差异

合并前应审查所有 AI 生成的更改，即使改动很小也不例外。现在就在 Copilot CLI 中查看更改。

1. 输入 `/diff` 并检查所有已更改文件。
2. 确认游戏卡片在有评分时显示数值；当 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖这两种情况。
4. 查看 Copilot 运行的检查结果，并请它修复任何失败项。
5. 审查完成后，按 <kbd>Esc</kbd> 退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 的输出具有概率性而非确定性，因此生成的代码可能有所不同。请审查行为，不要要求实现与某个固定示例完全一致。

## 检查更改

不要只阅读代码就认定它能正常运行。请 Copilot 启动网站，然后在 Codespaces 转发的浏览器中查看更新后的界面。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 提示端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示了五分制评分。
4. 返回 Copilot，请它停止刚刚启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

功能已经实现，现在可以创建拉取请求 (PR)，将代码合并到项目中。

1. 请默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Copilot CLI 显示的 URL，以打开 PR。
4. 审查已更改文件和检查结果。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，并使用 `/exit` 退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结与后续步骤

恭喜你使用 GitHub Copilot CLI 发布了第一个更改！本课中，你：

- 在功能分支上启动了一段聚焦的 Copilot 对话。
- 引导智能体更改游戏卡片。
- 使用 `/diff` 审查更改。
- 在转发的浏览器中运行应用并确认星级评分。
- 创建并合并了第一个拉取请求。

接下来，你将[从筛选议题开始，使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
