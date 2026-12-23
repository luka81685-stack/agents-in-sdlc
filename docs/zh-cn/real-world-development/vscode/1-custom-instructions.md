---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或 Copilot 需要了解背景信息，就应确保它能够获取相关上下文。[指令文件][instruction-files]是提供代码生成指引的重要方式。

本练习将学习：

- 了解存储库自定义指令和按路径应用的指令文件如何向 Copilot 提供项目上下文、编码规范和文档标准。
- 在当前指令下生成筛选功能的第一个数据切片（发行商辅助函数）。
- 在 `.github/copilot-instructions.md` 中添加新的全局规范。
- 重复相同提示词，观察生成的代码如何采用新规范。
- 将指令更新和筛选功能数据切片提交到 `main`，供下一练习使用。

> [!CAUTION]
> 生成的代码可能不完全符合某些规范。Copilot 的输出具有非确定性。本练习旨在观察更新指令前后行为变化的趋势，而非要求生成内容逐字一致。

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

- `.github/copilot-instructions.md` 是应用于存储库中**每个**请求的单个指令文件，应包含与大多数 Copilot 请求相关的项目级上下文，例如技术栈、项目概况、最佳做法和全局指导。
- `.github/instructions/*.instructions.md` 可为特定任务或文件类型提供指引，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中，指令文件仅用于 Copilot Chat 生成代码，不用于代码补全或下一处编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体生成代码时，都会使用存储库级指令和包含 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还[支持其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳做法

本项目中的示例展示了一种常见做法：

- 将 `copilot-instructions.md` 用于项目级指导，例如项目说明、目录结构和全局编码标准。
- 使用 `*.instructions.md` 为特定文件类型（例如单元测试、Astro 组件和数据层）或任务提供指引。
- 使用自然语言，保持说明清晰，并提供代码示例，说明应该或不应该如何编写代码。

创建指令文件没有唯一正确的方法，使用 AI 也是如此。请通过实践找到适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有完善的指令文件。查看本项目的文件时，可以发现针对 [UI 更新][ui-instructions]和 [Astro][astro-instructions] 等任务的指令。
>
> Copilot 也可以帮助生成指令文件。不同界面的操作方式各不相同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。相关学习路径会在适用时介绍这些操作。
>
> 需要模板或起点？可以浏览 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索本项目的自定义指令文件

本存储库附带一个核心 `copilot-instructions.md` 和一组适用于不同任务的 `*.instructions.md` 文件。请在编辑器或 GitHub 网页界面中查看：

1. 打开 `.github/copilot-instructions.md`。
2. 浏览项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。注意 **Code standards** 下的 **GitHub Actions Workflows** 子项。这些说明适用于 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹，查看 Astro、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意 `applyTo` 字段，它设置相对于存储库根目录的 glob 模式；匹配 `**/*.test.ts` 的 TypeScript 测试文件都会应用这些指令。
5. 查看专门用于本项目单元测试的指令。
6. 打开 `.github/instructions/drizzle.instructions.md` 并滚动到末尾。留意指向其他指令和项目文件的链接。这样可以将大型指令集拆分为可复用的小文件，并提供示例供 Copilot 参考。文件中的路径相对于指令文件本身。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目编码标准，但尚未要求添加代码文档。接下来将添加 TSDoc 文档注释和文件注释头的规则。

## 为更改创建分支

按照最佳做法，先为更改创建分支。

1. 返回上一练习中启动的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前先使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，请返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始全新对话。不同练习的模式和模型选择可能不同，相关步骤会在适用时说明。

先在当前指令下发送提示词，随后更新指令，再发送相同提示词，观察差异。

1. 关闭之前练习中打开的编辑器选项卡，让 Copilot 只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应放在哪里。
3. 在 Chat 视图的智能体下拉列表中选择 **Agent**，以便 Copilot 修改文件。

   ![Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示词：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更改，通常会同时修改辅助函数和测试。
6. 注意生成的辅助函数是类型化函数，首个参数是 `db` 客户端，并返回类型化发行商数组。这遵循 `.github/instructions/drizzle.instructions.md` 中针对 `src/lib/*.ts` 的数据层规范。
7. 注意生成的代码**缺少** TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> Copilot 的输出具有概率性，因此它有时可能会在没有明确要求的情况下添加文档注释。这也没关系；本练习的重点仍然是观察更新指令后行为的一致性变化。

## 添加新的存储库规范

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在将编码规范写入其中，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分（大约在第 27 行）。注意其中没有代码文档规则，因此生成的辅助函数没有文档注释。
3. 在现有规范下方添加以下 Markdown 内容，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 指令文件可放在存储库级 `.github/copilot-instructions.md` 中，为项目提供全局规范；也可使用 `*.instructions.md` 针对语言、文件类型或任务提供指引。刚才添加的文档注释规则属于全局规范，适合放在存储库级文件中。

## 重复提示词并观察变化

1. 返回 Copilot Chat，选择 **New Chat** 清空上下文。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 聚焦于正确的文件。
3. 发送与之前**相同的提示词**：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意现在生成的文件开头有类似如下的注释块：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 注意生成的函数现在包含类似如下的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你已经引导 Copilot 遵循新的项目标准，并将其应用到后续练习会用到的实际代码中。

## 提交指令并推送分支

指令文件与存储库中的其他文件一样，需要使用源代码管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
2. 运行以下命令，确认指令更新和辅助函数更改已存在：

   ```bash
   git status
   ```

3. 暂存并提交指令更新，以及 Copilot 为辅助函数基础所更改的所有文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示还有其他配套更改（例如测试），也请暂存这些文件。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，创建拉取请求，并将其关联到待办事项中的文档标准议题。Copilot 可以使用已经连接到项目的 GitHub 工具查找议题、创建并关闭议题的 PR，然后合并该 PR。

> [!NOTE]
> 这是第一次让 Copilot 代表你操作 GitHub。项目模板已将 GitHub 工具连接到工作区，无需额外设置。Copilot 首次使用工具时，VS Code 可能会提示你登录 GitHub。请按照提示授权。稍后会在另一练习中介绍此连接如何通过模型上下文协议工作。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并在智能体选择器中选择 **Agent**。
3. 请 Copilot 查找更新指令文件相关的议题，并从当前分支创建 PR，在说明中同时提及指令更新和新的发行商辅助函数：

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会查找议题并创建 PR。
5. 当 Copilot 请求代表你执行 GitHub 操作时，请先审查命令，再按需选择 **Allow**。
6. 创建 PR 后，使用以下提示词请 Copilot 合并 PR，并将本地分支切回 `main`：

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 当 Copilot 请求代表你执行 GitHub 操作或运行 shell 命令时，请先审查命令，再按需选择 **Allow**。

你已借助 GitHub Copilot 创建并合并了拉取请求。

## 总结与后续步骤

你了解了 Copilot 如何从指令文件获取上下文，并使用 VS Code 中的 Copilot Chat：

- 发送代码生成提示词，观察 Copilot 在现有指令下的输出。
- 在 `.github/copilot-instructions.md` 中添加新的全局规范。
- 重复相同提示词，观察生成的代码如何采用新规范。
- 提交指令更新和辅助函数基础，并将其合并到 `main`，以便下一练习继续使用。

接下来，使用[智能体模式][next-lesson]，让 Copilot 跨代码库添加新功能。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳做法][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义指令][personal-instructions]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
