---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

多くの組織は、未解決のセキュリティの問題、更新が必要なレガシー コード、実装する時間がなくバックログに残っている機能リクエストなど、技術的負債を抱えています。GitHub Copilot cloud agent は、コードの更新や機能追加などのタスクを自律的に実行できます。作業が終わると、エージェントは人間の開発者がレビューできるドラフト PR を作成します。これにより、面倒な作業を任せて開発を加速し、開発者はより大きな課題に集中できます。

この演習では、Copilot cloud agent を使って次のことを行います。

- コードを生成する環境をカスタマイズする。
- 操作を安全に実行する方法を確認する。
- 適切な範囲の Issue が重要である理由を理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には、対応したい技術的負債があります。最初のサイトを作成した外部委託先はドキュメントを十分に整備しませんでした。実際にはドキュメントがほとんどありません。まずは、アプリケーションのエクスポートされたすべての関数に TSDoc の doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリーの他のタイトルなど、関連するゲームを表示したいとのことです。まだ完成度の高い実装は必要ありませんが、UX の受け入れテストに使えるものを求めています。これは現在の課題ですが、さらに優先度の高い Issue もあります。

どちらも優先順位が下がりやすいタスクの例で、Copilot cloud agent に任せるのに適しています。cloud agent が非同期に作業する間、開発者は別の作業に集中できます。その後、Copilot の作業をレビューし、期待どおりかを確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる][assign-issue]など、複数の方法で作業を依頼できます。割り当てると、Copilot は進行状況を追跡するドラフト プルリクエストを作成し、環境を準備してタスクに取り組みます。作業中でも完了後でも Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 適切な範囲の指示が重要な理由

GitHub Copilot に魔法のような力があるわけではありません。考える手間を省けるわけではありません。一見簡単そうな作業でも、詳しく調べると複雑な場合があります。[Copilot cloud agent に依頼する作業の範囲][cloud-agent-best-practices]を慎重に定めてください。AI ペア プログラマーとして扱い、段階的に進めて学び、試し、調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習でカスタム指示と、Copilot のガイドに役立つ方法を確認しました。カスタム指示の演習をすでに行った場合は、`.github/copilot-instructions.md` の効果を確認しています。まだの場合は、この機会に簡単に見てみましょう。Copilot cloud agent に作業を割り当てる前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認すると、後でその効果を見つけやすくなります。

GitHub Web UI または、すでに起動している codespace で次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクション、特に TypeScript の規約と TSDoc の doc comment に関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter が、この指示を `**/*.test.ts` ファイルに適用することを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てます。作成されたプルリクエストに TSDoc の doc comment、TypeScript の規約、ファイル コメント ヘッダーが含まれているか確認します。これらの指示ファイルの効果は、後の演習で PR をレビューするときにもう一度取り上げます。

## Copilot cloud agent の開発環境をセットアップする

コードを作成するには通常、特定の環境と、正常に作業するためのセットアップが必要です。SWE と同じようにタスクを実行する Copilot に作業を割り当てる場合も同様です。

Cloud agent は作業環境に [GitHub Actions][github-actions] を使います。作業を開始する前に実行する[専用のセットアップ ワークフロー][setup-workflow]を `.github/workflows/copilot-setup-steps.yml` に作成すると、環境をカスタマイズして必要な開発ツールや依存関係を使えるようにできます。このラボでは、手順をスムーズに進められるよう、すでに設定されています。単一の Astro アプリのために、Node.js、プロジェクトの依存関係、エンドツーエンド テスト用ブラウザーのバイナリ、移行とシードを済ませた SQLite データベースを Copilot が使えるようにします。

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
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

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローと似ていますが、重要な点がいくつかあります。

- `copilot-setup-steps` という1つのジョブが含まれています。このジョブは、Copilot がプルリクエストで作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot の実行を待たずに成功を確認できるため、テストに便利です。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、多くのプロジェクトでは情報が古かったり、ドキュメントが不足していたりします。この種の技術的負債は放置され、生産性が下がり、コードベースの保守や新しい開発者の受け入れが難しくなることがあります。Copilot はドキュメントの作成を得意としているため、cloud agent に依頼するのに適した Issue です。バックグラウンドで必要なドキュメントを生成し、後の演習で成果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択して、新しい Issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次のテキストを入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

    ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

    ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようになります。新しい PR が一覧に表示されない場合は、少し待ってブラウザーを更新します。
12. 数分後、Copilot が todo list を作成したことを確認します。

> [!NOTE]
> Copilot が PR に todo list を表示するまで数分かかる場合があります。前に説明したワークフローを実行して環境を作成し、プロジェクトを分析して、問題に取り組む方法を判断しています。

13. リストと、Copilot が完了する予定のタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

    ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示が出るまで、ウィンドウを更新する必要がある場合があります。

16. 実行中のセッションをスクロールし、Copilot が問題を解決していく様子を確認します。コードを調査し、状況を理解し、計画を検討して適切な方法を選び、コードを作成していきます。

処理には数分かかることがあります。Copilot cloud agent の主な目的の1つは、非同期でタスクを実行している間、別の作業に集中できるようにすることです。この機能を活用するため、別のタスクも Copilot cloud agent に割り当ててから、アプリに機能を追加する作業に取りかかります。

## ゲーム詳細ページに関連ゲームのセクションを追加する

GitHub Copilot cloud agent の利点の1つは、作業を分担し、自分があるタスクに取り組んでいる間に別のタスクを任せられることです。デザイン チーム向けの関連ゲームのセクションに時間がかからないとしても、その時間を別の作業に使えます。Copilot cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

    ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことが分かります。

![目の絵文字で Issue に取り組んでいることを示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目の依頼にも取り組んでいます。Copilot cloud agent は SWE と同じように作業するため、常に監視する必要はありません。作業が完了したらレビューします。それでは、カスタムエージェントの作成と使用に進みましょう。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]を使って、バックグラウンドでタスクを非同期に実行するために Issue を割り当てられることを学びました。cloud agent は、技術的負債への対応、新機能の作成、別のフレームワークへのコード移行などに利用できます。

この演習では、次のことを行いました。

- コードを生成する環境をカスタマイズした。
- 操作を安全に実行する方法を確認した。
- 適切な範囲の Issue が重要である理由を理解した。
- Issue を Copilot に割り当てた。

cloud agent がバックグラウンドで作業している間に、次はカスタムエージェントの作成と使用に進みます。[Copilot cloud agent は MCP サーバーも使用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
