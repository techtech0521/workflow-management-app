# Codex実行用プロンプト: Task 1 リポジトリ初期構成作成

## 1. このファイルの目的

このファイルは、Codexに最初に依頼する作業内容をそのまま貼り付けられる形でまとめたものです。

このTask 1では、まだRailsやReactの実装には入りません。

まずは、リポジトリ全体の基本構成を整え、今後の開発作業を進めやすい状態にします。

---

## 2. Codexに依頼する前の確認

Codexに依頼する前に、以下を確認してください。

- GitHubリポジトリを作成している
- ローカルにcloneしている
- `docs/` ディレクトリに設計ドキュメントを配置している
- `docs/requirements.md` が存在する
- `docs/screen-flow.md` が存在する
- `docs/database-design.md` が存在する
- `docs/api-design.md` が存在する
- `docs/backend-implementation-plan.md` が存在する
- `docs/frontend-implementation-plan.md` が存在する
- `docs/codex-tasks.md` が存在する
- `README.md` が存在する

---

## 3. Codexに貼り付けるプロンプト

以下をそのままCodexに貼り付けてください。

```text
このリポジトリは、社内の申請・承認業務をWeb上で一元管理するワークフロー管理アプリです。

まずは、リポジトリの初期構成を整えてください。

参照してほしいドキュメント:
- docs/requirements.md
- docs/screen-flow.md
- docs/database-design.md
- docs/api-design.md
- docs/backend-implementation-plan.md
- docs/frontend-implementation-plan.md
- docs/codex-tasks.md
- README.md

今回のタスクで行うこと:
- backend ディレクトリを作成する
- frontend ディレクトリを作成する
- docs ディレクトリは既存ドキュメントを置く場所として維持する
- backend/.keep を作成する
- frontend/.keep を作成する
- .gitignore を作成または更新する
- README.md の内容を確認し、必要であれば初期構成に合わせて軽微に整える

今回のタスクで行わないこと:
- Railsプロジェクトはまだ作成しない
- React/Viteプロジェクトはまだ作成しない
- DBテーブルはまだ作成しない
- APIはまだ実装しない
- 画面はまだ実装しない
- 認証機能はまだ実装しない

期待するリポジトリ構成:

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

作業後に説明してほしいこと:
- 変更したファイル
- 作成したディレクトリ
- このタスクでまだ実装していないこと
- 次に行うべき作業

注意:
- 仕様にない機能を追加しないでください。
- RailsやReactのセットアップは次のタスクで行うため、今回は行わないでください。
- できるだけ小さな差分にしてください。
```

---

## 4. Codex作業後の確認ポイント

Codexが作業を終えたら、以下を確認してください。

### 4.1 ディレクトリ確認

以下の構成になっていることを確認します。

```text
backend/
frontend/
docs/
README.md
.gitignore
```

### 4.2 余計な作業をしていないか

このタスクでは、以下が追加されていないことを確認します。

- Railsアプリ一式
- React/Viteアプリ一式
- DBマイグレーション
- APIコントローラ
- 認証処理
- 画面コンポーネント

もし追加されていた場合は、Task 1としては範囲が大きすぎます。

---

## 5. 完了条件

このタスクの完了条件は以下です。

- `backend/` が存在する
- `frontend/` が存在する
- `docs/` が存在する
- `README.md` が存在する
- `.gitignore` が存在する
- RailsやReactの実装はまだ行われていない
- Codexの説明で、次の作業が「Rails API初期セットアップ」になっている

---

## 6. 次の作業

Task 1が完了したら、次は以下に進みます。

```text
Task 2. Rails API初期セットアップ
```

Task 2では、`backend/` ディレクトリにRails APIアプリを作成します。
