---
title: "レッスン 4 - カスタム指示で Copilot をガイドする"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、フィルター機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使って作業するときは、コンテキストが重要です。タスクを特定の方法で進めたい場合は、そのガイダンスを Copilot が参照できるようにします。[指示ファイル][instruction-files]には、どのようなコードが必要かだけでなく、どのように構成するかも記述します。フィルター機能を構築したので、Copilot が使用した指示を確認し、ドキュメント標準を追加して、それをコードに適用します。

このレッスンでは、次のことを学びます。

- リポジトリの指示ファイルとパス単位で適用される指示ファイルが、どのようにエージェントに渡されるかを確認する。
- コーディング標準を確実に守るため、指示ファイルを更新する。
- 指示ファイルがコードに与える影響を確認する。

## シナリオ

優れた開発チームと同様に、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。たとえば次のとおりです。

- コメントでは、コードを言い換えるのではなく、意図や自明でない判断を説明する。
- `db/` と `src/lib/` にあるエクスポートされた関数には、その目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記述する。`db` 引数を注入できる場合は、その内容も記載する。
- 再利用可能な Astro コンポーネントには `Props` の契約を記述し、関連するコードが変更されたらコメントも最新に保つ。
- 既存のフォーマットと lint のガイダンスを維持する。

指示ファイルを使って、これらのプラクティスに沿って作業するために必要な情報を Copilot に渡します。

## 指示ファイル

カスタム指示を使うと、コーディングスタイルや要件を Copilot に理解させるためのコンテキストや設定を提供できます。たとえば、コーディング規約、使用するライブラリ、含めたいコメントの種類を指定できます。リポジトリ全体向けにも、特定のファイル種別やタスク向けにも指示を作成できます。

指示ファイルには、次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の指示ファイルです。ほとんどのリクエストに関連するプロジェクト レベルの情報を含めます。
- `.github/instructions/*.instructions.md` ファイルは、特定の言語、ファイル種別、タスク向けのガイドラインを提供します。

> [!NOTE]
> その他の指示形式とサポート状況は、環境によって異なります。特定の形式に依存する前に、[カスタム指示のサポートに関するリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

スターター プロジェクトには、いくつかの指示ファイルがすでに含まれています。変更による影響を見る前に、既存のファイルを確認しましょう。

1. Codespace に戻ります。
2. Codespaces エディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. ファイルを確認し、プロジェクトの概要とコーディング ガイダンスに注目します。この指示は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの指示があります。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob によって、指示の対象となるファイルが決まります。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルやプロジェクト内のファイルへのリンクを確認します。大きな指示を小さく再利用しやすいファイルに分け、Copilot が参照する例を示すことができます。

## チームのガイダンスに合わせて指示ファイルを更新する

既存のファイルはよい出発点ですが、まだ足りない内容があります。生成する TypeScript に TSDoc コメントを含めるよう、中心となる `copilot-instructions.md` を変更します。

1. `.github/copilot-instructions.md` の **Code formatting guidance** という見出しを探します。35 行目付近にあります。
2. 最後の箇条書きとして次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを適用する

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。指示を保存したら、フィルター機能の会話を終了して再開します。機能のコンテキストを保ったまま、新しい指示を読み込ませることができます。

1. フィルター機能の会話がまだ開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートから `game-filters-cli` ブランチに切り替え、保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたら、フィルター機能の会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。

3. Copilot に、新しいガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが生成され、その説明がコードと一致していることを確認します。

## まとめと次のステップ

Copilot CLI が指示ファイルからコンテキストを取得する方法を確認し、機能に新しい標準を適用しました。具体的には、次のことを行いました。

- リポジトリの指示とパス単位で適用される指示が、エージェントにどのように渡るかを確認した。
- コーディング標準を守るための指示を更新した。
- 指示ファイルがコードに与える影響を確認した。

次は、[再利用可能な quality-checks スキルをカスタマイズして実行し][next-lesson]、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI のカスタム指示を追加する][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 向けのカスタム指示をより良く書くための5つのヒント][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
