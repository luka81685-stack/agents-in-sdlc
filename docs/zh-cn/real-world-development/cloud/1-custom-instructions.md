---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或 Copilot 需要了解背景信息，就应确保它能够获取相关上下文。[指令文件][instruction-files]可以提供这些指引，让 Copilot 不仅了解要做什么，也了解如何完成。

本练习将学习：

- 了解存储库自定义指令和按路径应用的指令文件如何向 Copilot 提供项目上下文、编码规范和文档标准。
- 在 `.github/copilot-instructions.md` 中添加新的全局规范。

> [!NOTE]
> 与 VS Code 和 CLI 学习路径不同，本练习不对比更新指令前后的提示效果。Copilot 云智能体会在 GitHub 议题上异步工作，因此难以实时并排展示差异。稍后审查它创建的拉取请求时，可以观察指令文件的影响。

## 指令文件

### 场景

Tailspin Toys 团队制定了以下开发规范：

- 数据层必须始终有单元测试。
- UI 应采用深色模式，并具有现代感。
- 代码应包含 TSDoc 文档注释。
- 每个文件开头都应有说明文件用途的注释块。

通过指令文件，可以让 Copilot 根据这些规范完成任务。

### 自定义指令

自定义指令可以向 Copilot 提供上下文和偏好，帮助它了解你的编码风格和要求。你可以规定编码约定、库的使用方式，以及希望添加的注释类型。指令可以适用于整个存储库，也可以针对特定文件或任务。

指令文件有两种：

- `.github/copilot-instructions.md` 是应用于存储库中**每个**请求的单个指令文件，应包含与大多数 Copilot 聊天或 CLI 请求相关的项目级上下文，例如技术栈、项目概况、最佳做法和全局规范。
- `.github/instructions/*.instructions.md` 可为特定任务或文件类型提供指引，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中，指令文件仅用于 Copilot Chat 生成代码，不用于代码补全或下一处编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体生成代码时，都会使用存储库级指令和包含 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还[支持其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳做法

完整介绍如何创建指令文件超出了本研讨会的范围。本项目中的示例展示了一种常见做法：

- 将 `copilot-instructions.md` 用于项目级指导，例如项目说明、目录结构和全局编码标准。
- 使用 `*.instructions.md` 为特定文件类型（例如单元测试、Astro 组件和数据层）或任务提供指导。
- 使用自然语言，保持说明清晰，并提供代码示例，说明应该或不应该如何编写代码。

创建指令文件没有唯一正确的方法，使用 AI 也是如此。请通过实践找到适合项目的方式。

> [!TIP]
> 使用 GitHub Copilot 的项目都应有完善的指令文件。查看本项目的指令时，可以发现针对 [UI 更新][ui-instructions]和 [Astro][astro-instructions] 等任务的文件。
>
> Copilot 也可以帮助生成指令文件。不同界面的操作方式各不相同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。相关学习路径会在适用时介绍这些操作。
>
> 需要模板或起点？可以浏览 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索本项目的自定义指令文件

请花些时间阅读存储库中附带的指令文件：一个核心 `copilot-instructions.md` 和一组适用于不同任务的 `*.instructions.md` 文件。可在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。注意 **Code standards** 下的 **GitHub Actions Workflows** 子项。这些说明适用于你与 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹，查看 Astro、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它设置相对于存储库根目录的 glob 模式。这里，任何 TypeScript 测试文件（例如匹配 `**/*.test.ts` 的文件）都适用。
5. 查看专门用于本项目单元测试的指令。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到文件末尾。留意其中指向其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以把较大的指令集拆分为可复用的小文件，并提供示例供 Copilot 参考。这里的路径相对于指令文件，而不是存储库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目编码标准，但尚未要求添加代码文档。接下来将添加 TSDoc 文档注释和文件注释头的规则。

## 添加新的存储库规范

接下来只需编辑一次：添加全项目规则，要求在代码中使用 TSDoc 文档注释和文件级注释头。云智能体之后处理此学习路径中的议题时，会应用这项规则。

先创建分支。云智能体会从议题目标分支读取指令；无论如何，单独提交这项更改仍是良好做法：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于提供项目级信息。现在将编码规范写入其中，以改进 Copilot 的代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分（大约在第 27 行）。注意其中记录了项目编码规范，但没有代码文档规则，因此生成的辅助函数没有文档注释。
3. 在现有规范下方添加以下 Markdown 内容，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 指令文件可放在存储库级 `.github/copilot-instructions.md` 中，为项目提供全局规范；也可使用 `*.instructions.md` 文件，针对语言、文件类型或任务提供指引。刚才添加的文档注释规则属于项目级规范，适合放在存储库级文件中。

## 提交、推送并合并指令更新

云智能体会读取议题目标分支上的指令。下一练习中将把议题分配给 Copilot，届时 Copilot 会从 `main` 创建分支。因此，必须先将指令更新合并到 `main`，云智能体才能应用这些指令。

1. 暂存并提交更改：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。下一练习中，云智能体就能读取这些指令。

> [!TIP]
> 如果希望在本研讨会中直接使用 `main`，可以跳过分支步骤并直接提交到 `main`。创建分支是为了模拟真实项目的处理方式。

## 总结与后续步骤

你已了解 Copilot 如何从本项目的指令文件获取上下文，并在 `.github/copilot-instructions.md` 中添加了新的全局规范。接下来的学习路径中，可以在云智能体创建的拉取请求中看到该规范的效果。

接下来，将[第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳做法][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
