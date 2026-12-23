---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "探索存储库指令，添加文档规范，并将其应用于筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要采用特定方式完成，就应让 Copilot 能够获取相关指引。[指令文件][instruction-files]不仅描述你希望编写什么代码，也说明代码应该如何组织。现在筛选功能已经实现，接下来将探索 Copilot 使用的指令、添加文档规范，并将其应用于代码。

本课将学习：

- 探索存储库指令和按路径应用的指令文件如何提供给智能体。
- 更新指令文件，确保遵循编码标准。
- 了解指令文件对代码的影响。

## 场景

Tailspin Toys 团队制定了一系列开发规范和要求：

- 注释应说明意图和不明显的设计决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值；如有可注入的 `db` 参数，也应记录。
- 可复用的 Astro 组件应说明其 `Props` 约定；相关代码变化时，注释也应保持更新。
- 应保留现有格式和 lint 指引。

通过指令文件，可以为 Copilot 提供正确的信息，使其按照这些规范完成任务。

## 指令文件

自定义指令可以向 Copilot 提供上下文和偏好，帮助它了解你的编码风格和要求，从而给出更相关的建议和代码片段。指令可以规定编码约定、库的使用方式，甚至说明你希望添加哪些注释。你可以为整个存储库创建指令，也可以针对特定类型的文件编写任务级指引。

指令文件有两种类型：

- `.github/copilot-instructions.md` 是一个应用于存储库中**每个**请求的指令文件，应包含大多数请求都适用的项目级信息。
- `.github/instructions/*.instructions.md` 为特定语言、文件类型或任务提供指引。

> [!NOTE]
> 其他指令格式和支持情况因环境而异。依赖某种格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 探索本项目的自定义指令文件

初始项目已包含一组指令文件。先了解其中已有内容，再进行更改，观察其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而非终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，注意其中简要介绍了项目并提供编码指引。这些指令适用于 Copilot 在此存储库中的每次交互。
4. 打开 `.github/instructions` 文件夹，查看其中的文件。你会看到 Astro 文件、Drizzle 数据层、测试等方面的指引。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它使用 glob 模式确定指令适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看其中指向其他指令文件和项目文件的链接。这样可以将较大的指令集拆分为可复用的小文件，并提供示例供 Copilot 参考。

## 更新指令文件以符合团队规范

现有文件已经打下良好基础，但仍有遗漏。我们要修改核心 `copilot-instructions.md` 文件，要求新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分（大约在第 35 行）。
2. 将以下内容添加为该部分的最后一条：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指引

Copilot CLI 会在对话开始时加载存储库指令。保存指令后，请退出并恢复筛选功能对话，让 Copilot 在保留功能上下文的同时加载新指引。

1. 如果筛选对话仍在运行，请输入 `/exit` 关闭对话。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的存储库根目录中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选功能对话，并确认已检出 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指引：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`，检查更改过的 TypeScript 文件。留意新生成的 TSDoc 注释，并确认其准确说明代码。

## 总结与后续步骤

你已了解 Copilot 如何从指令文件获取上下文，并将新规范应用于功能。本课中，你：

- 探索了存储库指令和按路径应用的指令文件如何提供给智能体。
- 更新了指令文件，确保遵循编码标准。
- 观察了指令文件对代码的影响。

接下来，你将[自定义并运行可复用的 quality-checks 技能][next-lesson]，以确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建有效自定义指令的最佳做法][instructions-best-practices]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
