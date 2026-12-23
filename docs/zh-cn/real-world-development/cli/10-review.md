---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在 Tailspin Toys 的连续工作流中使用 GitHub Copilot CLI。本次研讨会中，你：

- 准备了 Codespace、安装 Copilot CLI、探索项目，并找到预先创建的筛选议题。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选议题开始，在 Plan 模式中确定方案，在 Autopilot 模式中实现，再在 Interactive 模式中审查。
- 使用自定义指令引导智能体，自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright 模型上下文协议 (MCP) 服务器，并在真实浏览器中检查筛选功能。
- 创建并选择质量保证 (QA) 自定义智能体，以检查需求、覆盖范围、技能结果和浏览器验证证据。
- 审查完整的筛选功能更改，并授权 Agent Merge 管理筛选 PR。
- 探索用于管理上下文、模型和共享，以及可选云委派的斜杠命令。

## 交付内容

研讨会包含两个 PR 阶段，每个阶段都从更新后的 `main` 创建独立分支：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选和质量工作流：** 实现筛选功能，更新指令并将其应用于功能，自定义 `quality-checks` 报告，创建 QA 配置文件，并添加相关测试。

从规划筛选功能到创建 PR，你一直使用同一段对话和同一分支。为简化研讨会流程，这些工作合并到了一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、自己在浏览器中查看，以及通过 MCP 让 Copilot 探索浏览器。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按你新设定的格式报告结果。QA 将这些结果与需求和测试覆盖率审查汇总起来，为 PR 提供依据。

添加的测试应填补实际缺口；如果 QA 检查后确认无需新增测试，也可能是正确结果。授权合并前，请审查代码和证据。更改后应重新生成受影响的验证证据。

## 最佳做法

提供给 Copilot 的上下文和工具会影响它的工作。本次研讨会中，你更新了指令、自定义了技能、创建了 QA 配置文件并配置了 MCP 服务器。可在其他对话中复用这些自定义项，并根据团队需求调整。指令规定标准，技能说明可重复执行的任务，自定义智能体定义专业角色，而 MCP 服务器用于连接外部工具。请审查实际更改和工具结果，不要只看智能体的总结。

应根据任务选择合适的**模式和模型**。使用 **Plan** 在构建前梳理方案，使用 **Interactive** 协作完成范围明确的更改，并使用 **Autopilot** 处理范围清晰的任务。常规编辑可选择速度较快的模型，复杂工作则可选择能力更强的模型。

上下文仍和基础设施同样重要。清楚描述要构建的内容、原因和方式，会显著影响输出。

## 更多探索

你已经完成核心工作流。还可以了解以下 CLI 功能：

- 使用 `/review` 请求代码审查智能体分析更改。
- 使用 `/rubber-duck` 讨论问题并获取不同视角。
- 使用 `/fleet` 并行协调独立子任务。
- 使用 `/worktree` 隔离单独任务。
- 使用 `/delegate` 将任务交给 Copilot 云智能体。

## 后续步骤

熟练使用工具的最佳方法就是持续实践！可以将其用于生产代码、个人项目，或一直想做却尚未开始的小应用。与团队分享经验，也向团队成员学习。最后，别忘了继续查阅文档。

如果想从终端扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列课程][foundry]。要比较其他环境，可探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
