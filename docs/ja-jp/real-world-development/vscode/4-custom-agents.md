---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に合わせた専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーにある Markdown ファイルでエージェントを定義し、特定の種類の作業を効果的に実行するための指示、ベスト プラクティス、コーディング パターン、分野固有の知識を Copilot に提供します。チームは専門知識を再利用可能なエージェントとしてまとめられます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ エージェント、安全なコーディング プラクティスに従うセキュリティ エージェント、一貫したテスト パターンを維持するテスト エージェントなどです。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を持つ YAML frontmatter と、エージェントの動作、専門知識、指示を定義する Markdown プロンプトが含まれます。

### カスタムエージェントとエージェント スキルの比較

カスタムエージェントと[エージェント スキル][agent-skills-concept]には一部重複する役割があります。どちらも主に Markdown ファイルで定義し、AI に操作の方法を指示します。違いを簡単に表すと、**カスタムエージェントは作業者、スキルはツール**です。

カスタムエージェントは独自のコンテキスト ウィンドウを持ち、作業を進める際にスキル（場合によってはほかのエージェントも）を調整するよう設計されています。このラボでは、アクセシビリティ カスタムエージェントがアクセシビリティ ガイドラインに沿ってサイトをレビューし、更新します。その作業で、プルリクエストのワークフロー スキルやテストを実行、管理するスキルを呼び出すこともできます。

> [!NOTE]
> カスタムエージェントの作成方法に唯一の正解はありません。AI のほかの使い方と同じく、環境とシナリオに合わせてテストし、調整してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚的な能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるようにすることに取り組んでいます。最近のユーザー フィードバックによると、テキストと背景色のコントラストが不十分なため、現在のダークテーマが読みにくいユーザーがいます。このアクセシビリティ上の課題に対応するため、デザイン チームはユーザーが切り替えられる高コントラスト モードを求めています。

アクセシビリティは重要なため、カスタムエージェントを利用して、できるだけ早くこの機能を生成します。

この演習では、次のことを学びます。

- 既存のアクセシビリティ カスタムエージェントを確認する。
- Copilot Chat でアクセシビリティ エージェントを使用し、高コントラスト モードを実装する。

## アクセシビリティ カスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに作成されています。Copilot をどのようにガイドするか、内容を確認しましょう。

Codespace に戻り、ターミナルを開き、高コントラスト機能用に `main` から新しいブランチを作成します（演習 3 のフィルター PR は別に保ちます）。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには、`name` と `description` を含む frontmatter が必要です。

3. 続くセクションを確認します。次の内容が含まれています。
   - アクセシブルな Web サイトのコードを生成する際の主な責任。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある問題や間違い。

## Copilot Chat でカスタムエージェントを使う

VS Code の Copilot Chat ビュー下部にあるエージェント ドロップダウンには、`.github/agents` で定義したすべてのカスタムエージェントが表示されます。カスタムエージェントを選択すると、そのエージェントの指示とツールを使ってチャットできます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な手順は該当する箇所で説明します。

1. Chat ビューのエージェント ドロップダウンから **Agent** を選択します（すでに選択されている場合はそのまま進みます）。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. Chat ビューの下部にあるエージェント ドロップダウンを選択します。アクティブなエージェントが表示されています。既定では **default** です。
3. 利用できるエージェントの一覧から **Accessibility agent** を選択します。
4. 次のプロンプトをアクセシビリティ エージェントに送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調査し、変更を提案してプロジェクト ファイルに適用します。編集内容は、ファイル パスとレビュー可能な差分とともにチャット内に表示されます。
6. 編集が適用されると、エージェントが変更した作業ファイルの一覧を示す **Files changed** の表示が更新されます。

> [!NOTE]
> この処理には数分かかる場合があります。Copilot はリポジトリのファイルを実際に変更し、Astro コンポーネント、CSS、関連テストなどを編集します。

次の演習では、進行中の作業をレビューして調整します。

## まとめと次のステップ

GitHub Copilot の[カスタムエージェント][custom-agents]について学びました。カスタムエージェントは、特定のタスクや分野に合わせた専門的な AI アシスタントです。チームの専門知識や標準を再利用可能なエージェントにまとめ、特定の種類の作業を効果的に進められます。

この演習では、次のことを行いました。

- カスタムエージェントの定義方法を確認した。
- Copilot Chat のエージェント モードでカスタムエージェントを使用した。

次は[エージェントの作業を監視して調整][next-lesson]し、変更を確認しながら同じセッションにライトモードの切り替えを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの構成][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
