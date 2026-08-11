# Codex実行用プロンプト: Task 2 Rails API初期セットアップ

## 1. このファイルの目的

このファイルは、Codexに2番目に依頼する作業内容を、そのまま貼り付けられる形でまとめたものです。

Task 2では、`backend/` ディレクトリに Ruby on Rails API アプリを作成します。

この段階では、まだ業務テーブル、認証API、申請API、管理APIは実装しません。  
まずは Rails API アプリとして起動できる状態を作ることが目的です。

---

## 2. Task 2の目的

Task 2で行うことは以下です。

- `backend/` に Rails API アプリを作成する
- PostgreSQLを使う設定にする
- Railsサーバーを起動できる状態にする
- CORS設定の準備をする
- READMEまたは開発メモに起動手順を追記する

---

## 3. Codexに依頼する前の確認

Task 1完了後、以下の構成になっていることを確認してください。

```text
workflow-management-app/
  backend/
    .keep
  frontend/
    .keep
  docs/
    requirements.md
    screen-flow.md
    database-design.md
    api-design.md
    backend-implementation-plan.md
    frontend-implementation-plan.md
    codex-tasks.md
  README.md
  .gitignore
```

---

## 4. Codexに貼り付けるプロンプト

以下をそのままCodexに貼り付けてください。

```text
Task 2として、backend ディレクトリに Ruby on Rails API アプリを作成してください。

このリポジトリは、社内の申請・承認業務をWeb上で一元管理するワークフロー管理アプリです。

参照してほしいドキュメント:
- docs/requirements.md
- docs/database-design.md
- docs/api-design.md
- docs/backend-implementation-plan.md
- docs/codex-tasks.md
- README.md

今回のタスクで行うこと:
- backend ディレクトリに Rails API アプリを作成する
- RailsはAPIモードで作成する
- DBはPostgreSQLを使用する
- Railsサーバーを起動できる状態にする
- bundle install が通る状態にする
- bin/rails db:create が実行できる状態にする
- CORS対応の準備として rack-cors を導入する
- frontend からの開発用アクセス元として http://localhost:5173 を許可できる設定にする
- README.md または docs/backend-implementation-plan.md に、backend の起動手順を追記する

今回のタスクで行わないこと:
- users などの業務テーブルはまだ作成しない
- モデルはまだ作成しない
- 認証APIはまだ実装しない
- 申請APIはまだ実装しない
- 管理APIはまだ実装しない
- React側の実装は行わない
- 仕様にない機能は追加しない

期待する状態:
- backend に Rails API アプリ一式がある
- PostgreSQLを利用する設定になっている
- bin/rails server でRailsが起動できる
- bin/rails db:create が実行できる
- rack-cors の設定がある
- 変更内容がTask 2の範囲に収まっている

作業後に説明してほしいこと:
- 実行したコマンド
- 変更したファイル
- 追加したGem
- Railsサーバーの起動方法
- DB作成方法
- このタスクでまだ実装していないこと
- 次に行うべき作業

注意:
- Railsやgemのバージョンは、現在の開発環境で安定して利用できるものを使用してください。
- 認証や申請機能などの業務ロジックは、次以降のタスクで実装するため、今回は追加しないでください。
- できるだけ小さな差分にしてください。
```

---

## 5. Codex作業後の確認ポイント

Codexが作業を終えたら、以下を確認してください。

### 5.1 ファイル構成

`backend/` の中に Rails アプリが作成されていることを確認します。

例:

```text
backend/
  app/
  bin/
  config/
  db/
  Gemfile
  Gemfile.lock
  Rakefile
```

### 5.2 起動確認

以下を実行して確認します。

```bash
cd backend
bundle install
bin/rails db:create
bin/rails server
```

ブラウザで以下にアクセスし、Railsが起動していることを確認します。

```text
http://localhost:3000
```

### 5.3 CORS設定確認

`config/initializers/cors.rb` などに、開発環境のフロントエンドURLが許可されていることを確認します。

```text
http://localhost:5173
```

### 5.4 余計な実装がないか確認

このタスクでは、以下が作成されていないことを確認します。

- `User` モデル
- `WorkflowRequest` モデル
- 認証コントローラ
- 申請コントローラ
- 管理コントローラ
- React側の画面

これらが作られていた場合は、Task 2としては範囲が広すぎます。

---

## 6. 完了条件

Task 2の完了条件は以下です。

- `backend/` に Rails API アプリが作成されている
- PostgreSQLを使用する設定になっている
- `bundle install` が通る
- `bin/rails db:create` が通る
- `bin/rails server` で起動できる
- CORS設定の準備ができている
- 業務テーブルやAPIはまだ未実装である

---

## 7. 次の作業

Task 2が完了したら、次は以下に進みます。

```text
Task 3. React + Vite初期セットアップ
```

Task 3では、`frontend/` ディレクトリに React + TypeScript + Vite アプリを作成します。
