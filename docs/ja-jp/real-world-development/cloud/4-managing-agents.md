---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここ数回の演習で、ユーザー エクスペリエンスの改善や機能追加を目的とした3つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

GitHub.com の[エージェント ページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがいくつかあります。このミッション コントロールでは、オープンなプルリクエスト (PR) があるエージェント タスクをすべて確認できます。実行された操作を調べたり、進行中のセッションに指示を出して作業をガイドしたりできます。

このレッスンでは、次のことを学びます。

- エージェント ページで cloud agent のタスクを監視する。
- 進行中のセッションに追加機能を依頼して、作業を調整する。

## シナリオ

エージェントに高コントラスト モードの作成を依頼した後、チームはライトモードも追加したいと考えました。サイトのスタイルと切り替え機能を更新する作業が進んでいるため、一緒に実装するのが合理的です。エージェントに高コントラスト モードだけでなく、ライトモードも追加するよう指示します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左側のペインにあるタスクの一覧を確認します。割り当てたタスクには、次のようなものがあります。
   - コードベースのドキュメント更新。
   - ゲームを変更する API の生成。
   - Web サイトへの高コントラスト モードの追加。
3. 実行中のタスクを選択し、Copilot が実行した操作を確認します。次のような操作が含まれる場合があります。
   - リポジトリからのコードのチェックアウト。
   - Copilot が作業する環境の作成。
   - MCP サーバーのセットアップ。
   - 割り当てられたタスクを完了するための各種作業。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や選択したアプローチによって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを表示して、さらに詳しく監視できます。

## cloud agent の作業を調整する

実行中のタスクを確認したので、高コントラスト モードに取り組むエージェントに、ライトモードの切り替え機能も追加するよう依頼します。

1. 高コントラスト モードの追加に関するセッションを選択します。Copilot が使用した名前や作業状況によって、正確なタイトルは異なります。

    ![ミッション コントロールに表示されたアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を開始したことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェント ページで「Steer active session while Copilot is working」ダイアログが強調表示された画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、作業の流れに取り入れたことを確認します。

## Copilot の作業を待つ

これまでと同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業していたステップが完了した後、新しい依頼を作業に追加します。

今回も数分かかります。その間、ここまで学んだことや試したことを振り返りましょう。

## まとめと次のステップ

Copilot agents ページを使って、Copilot cloud agent のタスクを監視し、ガイドする方法を学びました。ミッション コントロールで、進行中および完了済みのタスクを追跡し、作業内容をレビューし、進行中のタスクに追加の指示を出せます。

このレッスンでは、次のことを行いました。

- ミッション コントロールとエージェント ページで cloud agent のタスクを監視した。
- 進行中のセッションに追加機能を依頼した。

Copilot がアクセシビリティ機能の作業を続けている間に、次は Copilot が作成したプルリクエストを[反復して改善][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
