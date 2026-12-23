---
title: "演習 5: GitHub Copilot の作業を反復する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー エクスペリエンスの改善や機能追加を目的に、GitHub Copilot と複数のタスクに取り組みました。コードにドキュメントを追加し、デザイン チームが改善を重ねられる関連ゲーム機能を作成し、高コントラストとライトモードの切り替えを含むアクセシビリティ機能を実装するよう依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを伝えて改善しましょう。

### シナリオ

これまで何度も説明したように、生成 AI を使ってもソフトウェア設計と DevOps の基本は変わりません。生成されたコードはレビューし、通常の DevOps プロセスを通す必要があります。チームによるレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関する GitHub Copilot の提案を確認します。

## GitHub Copilot cloud agent とセキュリティ

Copilot cloud agent は、監視されずに非同期で作業するため、安全性を保つセキュリティ上の制約が設定されています。

- Copilot に許可されるのは、リポジトリへの読み取りアクセスと、作業対象ブランチへの書き込みアクセスだけです。
- Cloud agent は GitHub Actions 内で動作し、作業用に独立した一時的な環境を作成します。
- GitHub Actions ワークフローを実行するには、人間の承認が必要です。
- MCP サーバーを含む[外部リソースへのアクセスは、既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

最初に、GitHub Copilot cloud agent がコードにドキュメントを追加するために作成したプルリクエスト (PR) を確認します。GitHub.com の標準的な PR インターフェイスを使います。

> [!NOTE]
> PR を確認するとき、GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。Copilot は、外部 MCP サーバーへの呼び出しなど、外部リソースへのアクセスが既定で制限されているため、これは想定どおりです。必要に応じて、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、プルリクエストの一覧を開きます。
3. **Add missing documentation** など、同様のタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、プルリクエストには **[WIP]** というフラグが表示されます。その場合は Copilot が作業を完了するまで待ちます。数分かかる場合があるので、休憩したり、ここまで学んだことを振り返ったりしてください。

4. PR の準備ができたら、**Files changed** タブを選択し、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく追加された TSDoc の doc comment やその他のドキュメントを含む、更新されたコードを確認します。変更の詳細は、実際の結果によって異なります。

   変更を確認しながら、TSDoc の doc comment、TypeScript の規約、ファイル コメント ヘッダーを探します。これらは演習 2 の最初に確認したカスタム指示ファイルから反映されています。

6. 更新内容を確認し、問題がなければ **Conversation** タブに戻って下にスクロールします。
7. ワークフローの実行に承認が必要であることを示す表示を確認します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

    ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. プルリクエストのチェック欄で、ワークフローがキューに追加されたことを確認します。正常に進めば、単一の Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

プルリクエストで Copilot と協力する方法は、一方向ではありません。チーム メンバーと同じように、プルリクエストやコードのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認し、対応するための新しいセッションを開始します。結果は決定論的ではないため、依頼文を固定することはできません。たとえば、次のような更新を依頼できます。

- 各コード ファイルの先頭に、ファイルの概要を示すコメント ヘッダーを追加する。
- TypeScript と Astro のファイルに TSDoc の doc comment を追加する。
- Astro アプリの構造を説明する README を作成する。

1. 上記のアイデアなどを使い、コードに追加したいドキュメント変更を依頼するコメントを追加します。通常どおり **@copilot** にメンションします。
2. **View Session** を選択し、Copilot が変更を行う様子を確認します。Copilot が更新用の新しいセッションを開始します。
3. **Back to pull request** を選択すると、プルリクエストに戻れます。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了したら、プルリクエストに新しいコミットが表示されます。
5. **Files changed** タブを選択して変更をレビューします。

満足するまで反復して構いません。問題がなければ、ドラフト PR をレビュー可能な状態に変更し、`main` ブランチにマージできます。

![PR をレビュー可能な状態に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対応するため、Copilot が作成した PR に戻ります。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** など、同様のタイトルが付いた PR を選択します。
4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 更新を確認し、問題がなければ **Conversation** タブに戻って下にスクロールします。
6. ワークフローの実行に承認が必要であることを示す表示を確認します。
7. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

    ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. プルリクエストのチェック欄でワークフローがキューに追加されたことを確認します。正常に進めば、単一の Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動でテストできます。Codespace に移動し、ターミナルを開いて次のコマンドを実行します。`<branch-name>` は Copilot が作成したブランチ名（例: **copilot/fix-8**）に置き換えます。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。前と同じように、Copilot cloud agent に更新を依頼し、反復して改善できます。たとえば、表示する関連ゲームの数を調整したり、コメント ヘッダーと TSDoc の doc comment を追加したりできます（この Issue はカスタム指示を更新する**前**に割り当てました）。前と同様に、**Conversation** タブにコメントを追加すると、Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ カスタムエージェントを使って実装したアクセシビリティ機能をレビューします。この PR には、演習 3 で依頼した高コントラスト モードと、演習 4 のミッション コントロールで追加を依頼したライトモードの両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** など、同様のタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、プルリクエストには **[WIP]** というフラグが表示されます。その場合は Copilot が作業を完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 実装を確認し、特に次の点を確認します。
   - モードを切り替える UI コンポーネント
   - ユーザー設定を保持する local storage の使用方法
   - 高コントラスト モードとライトモードの CSS またはスタイル変更
   - アクセシビリティ属性（ARIA ラベル、キーボード ナビゲーションなど）
   - モードの切り替えを管理する JavaScript / TypeScript コード

6. 更新を確認し、問題がなければ **Conversation** タブに戻って下にスクロールします。
7. ワークフローの実行に承認が必要であることを示す表示を確認します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

    ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. プルリクエストのチェック欄でワークフローがキューに追加されたことを確認します。正常に進めば、単一の Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。
10. **任意:** Codespace でこのブランチに切り替えて、アクセシビリティ機能を手動でテストできます。Codespace に移動し、ターミナルを開いて次のコマンドを実行します。`<branch-name>` は Copilot が作成したブランチ名に置き換えます。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリを起動し、ブラウザーで高コントラスト モードとライトモードの切り替えをテストします。設定がページを再読み込みした後も保持されることを確認します。

アクセシビリティ カスタムエージェントが、アクセシビリティのベスト プラクティスに従って Copilot をガイドしたことを確認します。気になる点や改善案があれば、前の PR と同様にコメントで **@copilot** に依頼できます。

## 任意の演習 — 委任を続ける

Cloud agent は実際のバックログ項目を任せ、その間に別の作業を進めると効果的です。習慣づけるため、リポジトリに Issue をいくつか追加して Copilot に割り当ててみましょう。たとえば、次のようなタスクがあります。

- ゲーム詳細ページに支援者の関心フォームを追加する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセス ヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。各レッスンでは、次のことを行いました。

- **このリポジトリに含まれるカスタム指示ファイルを確認**し、後で cloud agent の出力にどのように反映されるかを確認した。
- **Copilot cloud agent に Issue を割り当て**、環境の準備、計画、非同期の実行を見届けた。
- **カスタムエージェントを作成して使用**し、高コントラストとライトモードの切り替えを追加した。
- **Copilot agents ページをミッション コントロールとして使用**し、アクセシビリティ セッションを監視して途中で調整した。
- **cloud agent のプルリクエストをレビューして改善**し、`@copilot` に変更を依頼してワークフローを承認した。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。ほかのハーネスでは、ここで学んだことを別の環境で実践できます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat のエージェントモードと MCP 連携を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot、エージェント スキル、カスタム QA エージェント、Playwright MCP、Agent Merge、任意の `/delegate` による cloud agent への引き継ぎを使い、ターミナルから2つの変更をレビューしてリリースします。

自分のリポジトリでは、次のアイデアも試してください。

- リファクタリングやテスト カバレッジに関する Issue を cloud agent に割り当てる。
- 別の分野向けのカスタムエージェントを作成する。
- 異なる技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
