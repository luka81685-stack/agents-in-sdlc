---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: GitHub Copilot cloud agent →][next-lesson]

生成 AI を使って作業するときは、コンテキストが重要です。特定の方法で進める必要があるタスクや、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにします。[指示ファイル][instruction-files]を使うと、Copilot に何をしてほしいかだけでなく、どのように進めてほしいかも伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス単位で適用される指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準がどのように Copilot に渡るかを確認する。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加する。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここでは指示ファイルの「変更前 / 変更後」をプロンプトで比較しません。Copilot cloud agent は GitHub Issue に対して非同期で作業するため、リアルタイムで並べて効果を示すのは困難です。後の演習で cloud agent が作成したプルリクエストをレビューするときに、指示ファイルの影響を確認できます。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のとおりです。

- データ レイヤーには常に単体テストが必要です。
- UI はダークモードで、モダンな印象にする必要があります。
- ドキュメントは TSDoc の doc comment としてコード内に追加します。
- 各ファイルの先頭には、そのファイルの役割を説明するコメント ブロックを追加します。

指示ファイルを使って、これらのプラクティスに沿って作業するために必要な情報を Copilot に渡します。

### カスタム指示

カスタム指示を使うと、コーディングスタイルや要件を Copilot に理解させるためのコンテキストや設定を提供できます。たとえば、コーディング規約、使用するライブラリ、含めたいコメントの種類を指定できます。指示はリポジトリ全体向けにも、特定のファイル種別に対するタスク レベルのコンテキストとしても作成できます。

指示ファイルには、次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の指示ファイルです。プロジェクトの技術スタック、作成中のものの概要、ベスト プラクティス、その他の全体的なガイダンスなど、多くの Chat や CLI リクエストに関連する情報を含めます。
- `.github/instructions/*.instructions.md` ファイルは、特定のタスクやファイル種別向けのガイドラインを提供します。TypeScript や Astro などの言語や、UI コンポーネントや単体テストの作成などのタスクに合わせて作成できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat でのコード生成にのみ使用され、コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コードを生成するときに、リポジトリ レベルの指示ファイルと `applyTo` frontmatter 付きの `*.instructions.md` ファイルの両方を使用します。
>
> Copilot は、AGENTS.md や CLAUDE.md など、[ほかの標準を使った指示ファイル][custom-instructions-support]もサポートしています。

### 指示ファイルを管理するためのベスト プラクティス

指示ファイルの作成に関する詳しい説明は、このワークショップの範囲外です。ただし、サンプル プロジェクトに含まれるファイルは、代表的なアプローチを示しています。大まかな指針は次のとおりです。

- `copilot-instructions.md` には、作成中のもの、プロジェクト構造、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` ファイルは、単体テスト、Astro コンポーネント、データ レイヤーなどのファイル種別や、特定のタスク向けの具体的な指示に使います。
- 自然言語で明確に説明します。望ましいコードと望ましくないコードの例も示します。

指示ファイルに唯一の作成方法はなく、AI の使い方にも唯一の正解はありません。試行錯誤しながら、プロジェクトに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイルのセットがあると役立ちます。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けの指示ファイルがあります。
>
> Copilot は指示ファイルの生成も支援できます。各環境での手順は異なります。たとえば VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` を使います。使用中の環境に関するレッスンで、必要な場面に説明があります。
>
> テンプレートや出発点を探している場合は、指示ファイル、カスタムエージェント、その他のリソースが集まった [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれている指示ファイルを読んでみましょう。中核となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. ファイルを確認し、プロジェクトの簡潔な説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションに注目します。**Code standards** の下には **GitHub Actions Workflows** のガイダンスもあります。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて中を確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob は、指示が適用されるファイル（リポジトリのルートからの相対パス）を指定します。この場合は `**/*.test.ts` などに一致する TypeScript テスト ファイルが対象です。
5. このプロジェクトで単体テストを作成するときの指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開いて末尾までスクロールし、`unit-tests.instructions.md` などの他の指示ファイルやプロジェクト内のファイルへのリンクを確認します。こうして大きな指示を小さく再利用しやすいファイルに分け、Copilot が参照する例を示せます。（記載されたパスは、リポジトリのルートではなく指示ファイルからの相対パスです。）

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションには、このプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc の doc comment とファイル コメント ヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

この演習で行う編集は、コード内に TSDoc の doc comment とファイル コメント ヘッダーを追加するという、プロジェクト全体のルールを追加することです。後の演習で cloud agent に割り当てる Issue に取り組むとき、この指示が適用されます。

編集を始める前に作業ブランチを作成します。cloud agent は Issue が対象とするブランチから指示を読み取りますが、編集をきれいにコミットするためにブランチを作成します。

1. Codespace のターミナルから新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

先ほど説明したように、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供します。リポジトリのコーディング標準を文書化し、コードの提案を改善しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。ここにはコーディング標準が記載されていますが、コード内ドキュメントのルールはまだありません。そのため、生成されたヘルパーには doc comment がありませんでした。
3. 既存の標準のすぐ下に、次の Markdown を追加し、ファイル コメント ヘッダーと TSDoc の doc comment を追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たとおり、指示ファイルはリポジトリ レベル（`.github/copilot-instructions.md`）でグローバル ガイダンスとして、または `*.instructions.md` として特定の言語、ファイル種別、タスク向けに作成できます。今回追加した doc comment ルールのような、プロジェクト全体に適用する標準にはリポジトリ レベルのファイルが適しています。

## 指示の更新をコミット、プッシュ、マージする

Copilot cloud agent は、Issue が対象とするブランチの指示ファイルを読み込みます。次の演習で Copilot に Issue を割り当てると、`main` からブランチを作成します。そのため、cloud agent が新しい指示を使えるようにするには、変更を `main` に反映する必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。次の演習で Issue を Copilot に割り当てると、cloud agent はこの指示を読み取ります。

> [!TIP]
> このワークショップで `main` に直接作業する場合は、ブランチを作成せず、`main` にコミットしても構いません。ここでブランチを作るのは、実際のプロジェクトで行う方法に近づけるためです。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを取得する方法を確認し、リポジトリ全体の標準を `.github/copilot-instructions.md` に追加しました。ハーネスの後半で cloud agent が作成するプルリクエストに、この標準が反映されます。

次は、[初めての Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズ用指示ファイル][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 向けのカスタム指示をより良く書くための5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
