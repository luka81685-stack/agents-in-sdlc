---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

许多组织都需要处理技术债务，例如未解决的安全问题、需要更新的旧代码，或一直搁置在待办事项中的功能请求。GitHub Copilot 云智能体能够自主更新代码和添加功能。完成任务后，它会创建草稿 PR，供开发人员审查。这样可以把繁琐的工作交给智能体，让开发人员专注于更重要的事项，从而加快开发流程。

本课将探索 Copilot 云智能体的以下功能：

- 自定义代码生成环境。
- 确保以安全方式执行操作。
- 了解范围明确的议题为何重要。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初承建网站的外包团队没有为代码添加文档，团队希望先为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队希望改善游戏发现体验。他们想在每款游戏的详细信息页中显示同类别的其他游戏，方便用户继续浏览。目前不要求实现完善的成品，只需能够用于 UX 验收测试。该需求暂时受到阻碍，优先级也低于其他议题。

这些任务很容易被不断推迟，因此适合交给 Copilot 云智能体异步处理。开发人员可以继续处理其他工作，之后再审查 Copilot 的结果。

## 了解 GitHub Copilot 云智能体

[GitHub Copilot 云智能体][cloud-agent-overview]可以像开发人员一样在后台执行任务。你可以通过多种方式安排工作，例如[将 GitHub 议题分配给 Copilot][assign-issue]。收到任务后，Copilot 会创建草稿拉取请求跟踪进度、设置环境并开始工作。你可以在会话进行中或完成后查看它的工作。准备好审查解决方案时，它会在拉取请求中提及你。

## 范围明确的指令很重要

GitHub Copilot 并非魔法，不能免除思考。即使看似简单的操作，也可能涉及复杂细节，因此要谨慎确定交给云智能体的任务范围，并参考[云智能体最佳做法][cloud-agent-best-practices]。请将它视为 AI 结对程序员：分阶段开展工作，不断学习、试验和调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义指令

前面的练习介绍了自定义指令及其引导 Copilot 的方式。如果已经完成自定义指令练习，就会看到 `.github/copilot-instructions.md` 的作用；否则，现在可以快速查看。在将任务分配给云智能体前，先只读检查存储库中已有的指令文件，稍后便能观察它们的影响。

在 GitHub 网页界面或正在运行的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它将指令限定到 `**/*.test.ts` 文件。

下一节将把 **Code lacks documentation** 议题分配给云智能体。观察生成的拉取请求是否包含 TSDoc 文档注释、TypeScript 约定和文件注释头。这些要求来自指令文件，之后审查 PR 时还会再次检查。

## 设置 Copilot 云智能体的开发环境

无论由谁编写代码，通常都需要设置环境并运行脚本，确保环境正常。将任务交给云智能体时也一样。

云智能体使用 [GitHub Actions][github-actions] 环境。你可以在 `.github/workflows/copilot-setup-steps.yml` 中配置[专用设置工作流][setup-workflow]，在智能体开始工作前安装开发工具和依赖项。项目已提前配置此工作流，确保单一 Astro 应用可以使用 Node.js、项目依赖、端到端测试所需的浏览器，以及已迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的“Actions”选项卡手动测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限限制为这些步骤所需的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），需要 `contents: read` 权限。如果不在设置步骤中克隆，步骤完成后 Copilot 会自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端 / 应用设置 - Node.js（整个应用现为 Astro + Drizzle/libSQL）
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

      # 迁移并填充本地 SQLite 数据库，使构建和测试有数据可用。
      - name: Set up the database
        run: npm run db:setup
```

该文件与其他 GitHub 工作流文件类似，但有几点值得注意：

- 其中只有一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理 PR 前，GitHub Actions 会运行此作业。
- `workflow_dispatch` 触发器允许你从存储库的 **Actions** 选项卡手动运行工作流。这样可以先验证工作流，而不必等待 Copilot 启动它。

## 添加文档

许多项目的文档已经过时或完全缺失。此类技术债务常常得不到处理，降低工作效率，也增加维护代码库或引入新成员的难度。Copilot 擅长编写文档，因此很适合处理这类议题。它会在后台生成所需文档，后续练习中再审查其结果。

1. 在新的浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建新议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

   ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的拉取请求 (PR)，标题可能类似 `[WIP]: Code lacks documentation`。如果列表中尚未出现新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，Copilot 应会创建待办事项列表。

> [!NOTE]
> Copilot 可能需要几分钟才会在 PR 中创建待办事项。它正在设置环境（运行前面介绍的工作流）、分析项目并确定解决问题的方案。

13. 检查任务列表及 Copilot 将完成的工作。
14. 在 PR 时间线中向下滚动，查看 Copilot 开始处理议题的更新。
15. 选择 **View session** 按钮。

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 你可能需要刷新页面才能看到更新后的状态。

16. 查看实时会话，观察 Copilot 如何探索代码和理解状态、制定方案并编写代码。

这可能需要几分钟。云智能体的主要优势之一就是异步执行任务，让开发人员可以处理其他工作。我们将利用这一点，再分配一项任务给云智能体，然后转而为应用编写代码。

## 在游戏详细信息页中添加相关游戏

GitHub Copilot 云智能体的一大优势是可以拆分工作：你可以处理一项任务，同时让它处理另一项任务。设计团队要求添加相关游戏，即使这项工作不会花费太久，也可以交给云智能体处理。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

   ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后，议题的第一条评论中会出现 👀，表示 Copilot 已开始处理。

![Copilot 使用眼睛表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项请求！云智能体的工作方式类似软件工程师，因此无需持续监控。等它完成后再审查即可。现在可以继续创建并使用自定义智能体。

## 总结与后续步骤

本课探索了 [GitHub Copilot 云智能体][copilot-agents]。你可以将议题分配给 Copilot，让它异步处理技术债务、开发新功能，或协助将代码从一个框架迁移到另一个框架。

你探索了以下概念：

- 自定义代码生成环境。
- 确保以安全方式执行操作。
- 了解范围明确的议题为何重要。
- 将议题分配给 Copilot。

云智能体正在后台工作，接下来可以创建和使用自定义智能体。[云智能体也可以使用 MCP 服务器][cloud-agent-mcp]，并能读取前面模块介绍的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳做法][cloud-agent-best-practices]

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
