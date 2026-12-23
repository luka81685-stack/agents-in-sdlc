---
title: "演習 2 - Copilot エージェント モードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの小さな更新でも、複数のファイルを変更し、テストを実行するなどの作業が必要になることがあります。開発者は通常、必要なファイルを探して変更し、テストを実行し、デバッグし、見落としたファイルに気づいてさらに更新する、といった流れを繰り返します。

こうした作業に役立つのが Copilot エージェント モードです。

Copilot エージェント モードは、IDE 内でより自律的に作業します。開発者と同様に、既存のプロジェクト構造を調査し、必要な更新を行い、テストなどのタスクを実行し、見つかった問題を自動的に修正します。エージェント モードを使ってサイトに新機能を追加する方法を見ていきましょう。

> [!NOTE]
> 名前は似ていますが、エージェント モードと cloud agent は異なる体験を提供します。エージェント モードは IDE 内で作業し、すばやくフィードバックを得ながら対話できます。Cloud agent はチーム メンバーのように非同期で動作し、Issue とプルリクエストを介してやり取りします。

この演習では、次の方法を学びます。

- Copilot エージェント モードでプロジェクトを調査し、関連ファイルを見つけて、複数ファイルの変更を調整する。
- UI とデータ レイヤーにまたがる新機能を実装する。
- コードベースにマージする前に、エージェント モードが生成した変更とテストをレビューする。

## シナリオ

ゲームの一覧が増えてきたので、ユーザーがカテゴリーとパブリッシャーで絞り込めるようにします。前の演習で publishers helper を追加しました。今回は Copilot エージェント モードを使って、データ レイヤー、UI、テストの残りの作業を完了します。

## Tailspin Toys の Web サイトを実行する

変更を始める前に、Tailspin Toys の Web サイトを確認し、現在の機能を把握します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示できます。単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。ページは Drizzle ORM を介して frontmatter 内からローカル SQLite データベースを直接照会します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセス ヘルパーは `src/lib/` にあり、必要なインタラクティブ機能は標準 DOM API を使う小規模な Astro `<script>` で追加します。

### Web サイトを起動する

Web サイトを簡単に実行できるよう、単一 Astro dev server を起動する `npm run dev` タスクが用意されています。GitHub Codespace で次の手順を実行します。

1. codespace に戻ります。前の演習から `main` に戻っているはずです。
2. <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押し、Codespace で新しいターミナル ウィンドウを開きます。
3. フィルター機能用の新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro dev server の準備ができると、次のような URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` のブラウザー ウィンドウを開くように求めるダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd>（Mac）または <kbd>Ctrl</kbd>（Windows/Linux）を押しながら、ターミナルの Astro server アドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> codespace を使用している場合、Codespace ターミナルで localhost URL のリンクを選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは codespace の Web server につながるプライベート トンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認できます。主な機能は次のとおりです。

- **Home Page**: ボードゲームの一覧と、タイトル、画像、説明を表示します。
- **Game Details Page**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリーなどの詳細ページが表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な手順は該当する箇所で説明します。

初期状態の Web サイトは動作しますが、新しい機能を追加して改善したいと考えています。まず、バックログを確認しましょう。テンプレートからプロジェクトをセットアップすると Issue のバックログが自動的に作成されるため、GitHub Copilot に一覧を表示してもらいます。

1. Chat ビューのエージェント ドロップダウンから **Agent** を選択します。**Agent** は自律的に計画し、複数のファイルに変更を加え、ターミナル コマンドを実行してツールを呼び出します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨しているわけではありません。作成時に Claude Sonnet 4.5 を使ったため、受講者の提案が比較的一貫するよう手順にも記載しています。ただし、LLM は確率的に動作するため、説明と異なる提案が表示される場合があります。これは正常で、想定される動作です。

> [!NOTE]
> LLM の確率的な動作により、Copilot が異なる MCP コマンドを使うことがありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信し、Issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot がユーザーにとって役立つと思われる順に Issue の優先順位を付けたことを確認します。

## 指示ファイルを確認する

Copilot にコードを生成させる前に、作業のコンテキストを渡すための指示ファイルを確認します。Web サイトの機能追加に関するガイダンスを含む [user interface (UI) ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加に関する全般的なガイダンスを確認します。次の内容が含まれています。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト可能性、アクセシビリティの原則。
   - Astro、Tailwind CSS、Drizzle などのファイル種別に関する指示へのリンク。

> [!TIP]
> 指示ファイルから、他の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルの場所からの相対パスです。指示の再利用、複雑な指示の分割、例やテンプレートの提供に役立ちます。

## フィルター機能を実装する

フィルター機能を完成させるには、アプリケーションに少なくとも次の3つの変更が必要です。

- データ レイヤー（`src/lib/`）に残りのフィルター ロジックを追加または調整する。
- フィルターの動作に関するテストを追加または更新する。
- ゲーム一覧ページにフィルター UI を追加する。

さらに、コードベースにマージする前にテストを実行し、成功させる必要があります。Copilot エージェント モードにこれらの作業を依頼しましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択し、指示ファイルを追加します。

   ![UI 指示ファイルの選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント ドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルに **Claude Sonnet 4.5** が選択されていることを確認します。
5. 次のプロンプトを使い、バックログの関連 Issue に基づいて機能を実装するよう Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、機能に関連するファイルを見つける様子を確認します。データ レイヤー、UI、テストのファイルを探した後、変更とテストの実行を開始します。

   ![プロジェクト ファイルを調査する Copilot のスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを調査し、ファイルを変更してテストを実行します。タスクとコードベースの複雑さによっては数分かかる場合があります。作業中にコード エディターに **Keep** と **Undo** が表示されることがあります。完了時にはすべての変更に **Keep** または **Undo** が表示されるため、作業中に選択する必要はありません。

7. Copilot に求められたら、**Continue** を選択してテストを実行します。

   ![Copilot Chat ペインでテストの実行確認を求めるダイアログのスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理中に一時停止したり、テストが失敗したりすることがあります。問題ありません。Copilot はエラーを検出しなくなるまで、コード生成とテストの間を反復します。

   ![Copilot エージェント モードの完了した Chat セッションのスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードを確認し、問題がないかレビューします。

> [!CAUTION]
> Copilot やその他の AI ツールが生成したコードをレビューすることは、常に重要です。

10. Web サイトを起動したブラウザーに戻り、新機能を確認します。
11. すべてが動作することを確認し、コードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

Copilot エージェント モードを使って Tailspin Toys の Web サイトに新機能を追加する方法を学びました。次のことを行いました。

- Copilot エージェント モードで UI とデータ レイヤーに新機能を実装する方法を確認した。
- Copilot エージェント モードでプロジェクトを調査し、関連ファイルを見つけて、複数ファイルの変更を調整する方法を確認した。
- コードベースにマージする前に、エージェント モードが生成した変更とテストをレビューする方法を確認した。

次は、[Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### 追加の演習 — ページネーションを実装する

ゲーム一覧が増えると、ページネーションが必要になります。この演習で学んだスキルを使い、Copilot にページネーションを追加するよう依頼してみましょう。コードを考える際に、次の点を検討してください。

- 既存の指示ファイルを使うなど、既存のベスト プラクティスに従う。
- ページ サイズをユーザーが選べるようにするか、固定値にするかを決める。
- 希望する実装に必要なガイダンスをプロンプトで Copilot に伝える。
- Copilot に変更を依頼し、コンテキストを追加しながら反復する。これは Copilot と作業する通常の流れです。

## リソース

- [Copilot の ask、edit、agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
