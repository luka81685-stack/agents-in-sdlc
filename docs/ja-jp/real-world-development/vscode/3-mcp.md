---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェント モード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェント モードでフィルター機能を作成しました。プルリクエストを開く前に、ブラウザーで実際に動くことを確認します。自分でアプリを操作する代わりに、**Playwright MCP サーバー**を接続して Copilot に実際のブラウザーを操作させ、機能をテストします。その後、ブランチを公開して PR を開きます。

この演習では、次のことを行います。

- Model Context Protocol (MCP) とは何か、MCP サーバーが新しいツールで Copilot を拡張する仕組みを学ぶ。
- Playwright MCP サーバーをワークスペースに追加する。
- Copilot にブラウザーでフィルター機能を手動テストさせる。
- ブランチを公開し、フィルター機能のプルリクエストを開く。

## Model Context Protocol (MCP) とは

エージェント モードは、エディターの外部にあるものを利用できると、さらに強力になります。Model Context Protocol (MCP) は、Copilot が外部ツールやサービスとやり取りするための標準的な方法です。

![コンテキスト、LLM、ツール、および MCP サーバーや VS Code 拡張機能から提供されるツールとのやり取りを示すエージェント モードの図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部のツールやサービスと通信する仕組みを提供します。MCP を使うと、AI エージェントは外部のツールやサービスとリアルタイムにやり取りできます。その結果、最新の情報にアクセスしたり（resources）、ユーザーに代わって操作したり（tools）できます。

これらのツールやリソースには、AI エージェントと外部のツールやサービスをつなぐ MCP サーバーを通じてアクセスします。MCP サーバーは、AI エージェントと外部ツール（既存の API や NPM パッケージなどのローカル ツール）の間の通信を管理します。各 MCP サーバーは、AI エージェントが利用できる別々のツールやリソースのセットを提供します。

よく使われる MCP サーバーには、次のものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリの管理用 API へのアクセスを提供します。AI エージェントは、新しいリポジトリの作成、既存のリポジトリの更新、Issue やプルリクエストの管理などを行えます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を提供します。AI エージェントは Web ページへの移動、フォーム入力、ボタンの選択などを行えます。

ほかにもさまざまなツールやリソースを利用できる MCP サーバーがあります。GitHub はエコシステムの発見性とコントリビューションを高めるため、[MCP registry](https://github.com/mcp) をホストしています。

> [!CAUTION]
> セキュリティの観点では、MCP サーバーをプロジェクト内のほかの依存関係と同じように扱ってください。使用前にソースコードを慎重にレビューし、公開元を確認して、セキュリティへの影響を検討します。信頼できる MCP サーバーのみを使用し、機密性の高いリソースや操作へのアクセスを許可するときは注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースから利用できる MCP サーバーを構成します。

1. codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` サーバーが構成されていることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはプロジェクト テンプレートに含まれています。そのため、前の演習で Copilot が Issue のバックログを読み取れました。これは[リモート GitHub MCP サーバー][remote-github-mcp-server]を使用します。ローカルにインストールするものはありません。VS Code が HTTP 経由で接続し、Copilot が初めてツールを使用するときに GitHub で認証します。

## Playwright MCP サーバーを追加する

次に、2つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]を使うと Copilot がブラウザーを操作できるため、機能をテストできます。

1. `.vscode/mcp.json` で `github` と並べて `playwright` エントリを追加し、ファイルを次のようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` は**ローカル** サーバーです。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` フラグを付けると、Playwright は画面を表示せずにブラウザーを実行します。デスクトップ画面がない codespace で必要です。

> [!NOTE]
> Tailspin Toys プロジェクトではエンドツーエンド テストに Playwright をすでに使っているため、ブラウザーは通常インストール済みです。Copilot からブラウザーがないと報告された場合は、`npx playwright install chromium` を実行して再試行します。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**必要になったときに**起動します。Copilot がサーバーのツールを初めて使うときに VS Code がサーバーを起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上に **Start** 操作が表示されます。選択してサーバーを起動し、構成が正しいことを確認します。
2. VS Code からサーバーを信頼するか確認されたら、構成をレビューし、サーバーを起動できるよう信頼する操作を選択します。

手動での起動は任意です。スキップした場合は、次の手順で Copilot がツールを初めて必要としたときに、VS Code がサーバーを起動して信頼を確認します。

## フィルター機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot が実際のブラウザーを操作できます。自分でアプリを操作する代わりに、エージェントがページを開き、移動し、フィルターを適用して結果を読み取り、確認内容を要約できます。会話を離れずに、機能が期待どおりに動作するかを確認できます。

Playwright MCP サーバーは、スクリーンショットではなく、ページの[アクセシビリティ ツリー][playwright-mcp-server]を使って動作します。エージェントは支援技術と同じように、ボタン、リンク、リスト項目などの構造化されたラベル付き要素を扱います。そのため、機能の簡単な確認は、アクセシビリティを簡易チェックする機会にもなります。

サーバーを接続してアプリを起動したら、次のプロンプトで Copilot に作成したフィルター機能をテストするよう依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各手順を実行して結果を報告します。Issue の受け入れ条件と照らして要約を確認し、問題があれば質問したり、プルリクエストを開く前にコードの修正を依頼したりします。

> [!NOTE]
> このテストでは、アプリが `http://localhost:4321` で動作している必要があります。dev server を停止していた場合は、プロンプトを送る前に再起動します。Copilot が Playwright MCP サーバーを初めて使うときに、ブラウザーのダウンロードが必要になる場合があります。ブラウザーがないと報告された場合は、`npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認できたので、チームがレビューできるようプルリクエスト (PR) を開きます。最初に `filtering-vscode` ブランチを公開します。

1. codespace の **Source Control** パネルに移動し、Copilot が行った変更をレビューします。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンを選択してコミット メッセージを生成します。

   ![変更内容が表示された Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択して、ブランチをリポジトリにプッシュします。

## プルリクエストを作成する

プルリクエストを作成する方法はいくつかあります。github.com や GitHub コマンドライン インターフェイス (CLI) を使うこともできます。今回は GitHub Copilot に依頼します。Copilot は関連する Issue を探し、それに関連付けて PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. エージェント ドロップダウンから **Agent** を選択します。これにより Copilot は GitHub ツールを使えます。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報を取得して操作を実行するために **Continue** を求めたら選択します。GitHub ツールを初めて使うときは、GitHub への認証を求められる場合があります。画面の指示に従って許可します。
5. Copilot が Issue を検索し、該当するものを見つけ、PR を作成することを確認します。
6. Copilot が生成したリンクを選択してプルリクエストを確認します。ただし、**まだマージしないでください**。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol (MCP) とは何か、MCP サーバーが新しいツールで Copilot を拡張する仕組みを学んだ。
- Playwright MCP サーバーをワークスペースに追加した。
- ブラウザーでフィルター機能を手動テストした。
- ブランチを公開し、フィルター機能のプルリクエストを作成した。

MCP サーバーを使って機能を**テスト**しました。MCP は Copilot を拡張する方法の1つです。次は[カスタムエージェントを作成][next-lesson]し、アクセシビリティ レビューのような対象を絞ったタスクを効率化します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
