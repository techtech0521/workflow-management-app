# Codex用タスク分解書

## 1. このドキュメントの目的

このドキュメントは、ワークフロー管理アプリを Codex で開発するためのタスク分解書です。

Codexには、アプリ全体を一度に作らせるのではなく、小さな単位で依頼します。

このドキュメントでは、以下を整理します。

- Codexに作業させる順番
- 各タスクで依頼する内容
- Codexに貼り付けるプロンプト例
- 完了条件
- 確認ポイント
- 次のタスクへ進む条件

---

## 2. 前提

リポジトリ構成は以下を想定します。

```text
workflow-management-app/
  backend/
    Ruby on Rails API
  frontend/
    React + TypeScript + Vite
  docs/
    requirements.md
    screen-flow.md
    database-design.md
    api-design.md
    backend-implementation-plan.md
    frontend-implementation-plan.md
    codex-tasks.md
```

技術構成は以下です。

| 領域 | 技術 |
|---|---|
| バックエンド | Ruby on Rails API |
| フロントエンド | React + TypeScript + Vite |
| DB | PostgreSQL |
| 認証 | メールアドレス + パスワード |
| API | JSON API |
| 開発支援 | Codex |

---

## 3. Codexに依頼するときの基本ルール

## 3.1 1回の依頼を小さくする

悪い例:

```text
ワークフロー管理アプリを全部作ってください。
```

良い例:

```text
backendディレクトリにRails APIプロジェクトを作成してください。
このタスクではDBテーブルや業務ロジックはまだ作らず、起動確認できるところまでにしてください。
```

## 3.2 仕様書を必ず参照させる

Codexに依頼するときは、以下のドキュメントを読ませます。

- `docs/requirements.md`
- `docs/screen-flow.md`
- `docs/database-design.md`
- `docs/api-design.md`
- `docs/backend-implementation-plan.md`
- `docs/frontend-implementation-plan.md`

## 3.3 完了後に説明させる

Codexには、作業後に以下を説明させます。

- 変更したファイル
- 実装した内容
- まだ実装していない内容
- 動作確認方法
- 次に行うべき作業

## 3.4 コードを見ずに次へ進まない

Codexが作業したら、必ず差分を確認します。

確認するもの:

- 余計な機能を追加していないか
- 仕様と違う実装をしていないか
- ファイル構成が大きく崩れていないか
- 動作確認コマンドが通るか
- エラーが出ていないか

---

## 4. 全体タスク一覧

| 順番 | タスク | 対象 |
|---:|---|---|
| 1 | リポジトリ初期構成作成 | 全体 |
| 2 | Rails API初期セットアップ | backend |
| 3 | React + Vite初期セットアップ | frontend |
| 4 | Rails DB・モデル作成 | backend |
| 5 | Rails seed作成 | backend |
| 6 | Rails認証API作成 | backend |
| 7 | Rails申請種類API作成 | backend |
| 8 | Rails申請作成・一覧・詳細API作成 | backend |
| 9 | Rails承認・差し戻し・再申請API作成 | backend |
| 10 | Rails管理API作成 | backend |
| 11 | Reactルーティング作成 | frontend |
| 12 | React APIクライアント作成 | frontend |
| 13 | React認証画面・認証状態管理作成 | frontend |
| 14 | React申請一覧画面作成 | frontend |
| 15 | React申請作成画面作成 | frontend |
| 16 | React申請詳細画面作成 | frontend |
| 17 | React承認・差し戻し・再申請画面作成 | frontend |
| 18 | React管理画面作成 | frontend |
| 19 | フロントとバックエンドの結合確認 | 全体 |
| 20 | README・起動手順整備 | 全体 |

---

# 5. Codexタスク詳細

---

## Task 1. リポジトリ初期構成作成

### 目的

リポジトリ内に `backend`、`frontend`、`docs` の基本構成を作ります。

### Codexへの依頼文

```text
このリポジトリに、ワークフロー管理アプリの初期ディレクトリ構成を作成してください。

要件:
- backend ディレクトリを作成する
- frontend ディレクトリを作成する
- docs ディレクトリは既存ドキュメントを置く場所として扱う
- このタスクではRailsやReactのプロジェクト作成はまだ行わない
- README.md にアプリ概要と予定技術構成を簡単に記載する

参照:
- docs/requirements.md

完了後、変更したファイルと次に行うべき作業を説明してください。
```

### 完了条件

- `backend/` がある
- `frontend/` がある
- `docs/` がある
- `README.md` がある

---

## Task 2. Rails API初期セットアップ

### 目的

`backend` に Rails API アプリを作成します。

### Codexへの依頼文

```text
backend ディレクトリに Ruby on Rails API アプリを作成してください。

要件:
- Rails APIモードを使用する
- DBはPostgreSQLを使用する
- このタスクでは業務テーブルや認証処理はまだ実装しない
- Railsサーバーが起動できる状態にする
- README または docs に起動手順を追記する

参照:
- docs/backend-implementation-plan.md

完了後、変更したファイル、実行したコマンド、動作確認方法を説明してください。
```

### 完了条件

- `backend` にRailsアプリが作成されている
- `rails server` で起動できる
- PostgreSQL設定がある
- 業務ロジックはまだ未実装

---

## Task 3. React + Vite初期セットアップ

### 目的

`frontend` に React + TypeScript + Vite アプリを作成します。

### Codexへの依頼文

```text
frontend ディレクトリに React + TypeScript + Vite の初期構成を作成してください。

要件:
- React + TypeScript + Vite を使用する
- このタスクでは画面やAPI通信はまだ実装しない
- npm run dev で起動できる状態にする
- README または docs に起動手順を追記する

参照:
- docs/frontend-implementation-plan.md

完了後、変更したファイル、実行したコマンド、動作確認方法を説明してください。
```

### 完了条件

- `frontend` にViteアプリが作成されている
- `npm run dev` で起動できる
- TypeScriptが有効になっている

---

## Task 4. Rails DB・モデル作成

### 目的

DB設計書に従って、Railsのマイグレーションとモデルを作成します。

### Codexへの依頼文

```text
docs/database-design.md に従って、backend にDBマイグレーションとモデルを作成してください。

対象テーブル:
- users
- roles
- user_roles
- request_types
- approval_steps
- workflow_requests
- workflow_events

要件:
- PostgreSQLを前提にする
- workflow_requests.content は jsonb 型にする
- 必要なindexとunique制約を追加する
- モデルの関連付けを実装する
- has_secure_password を使う
- このタスクではControllerやAPIはまだ実装しない

参照:
- docs/database-design.md
- docs/backend-implementation-plan.md

完了後、変更したファイル、マイグレーション実行方法、確認方法を説明してください。
```

### 完了条件

- 7テーブルのマイグレーションがある
- モデル関連付けがある
- `rails db:migrate` が通る

---

## Task 5. Rails seed作成

### 目的

初期データを作成します。

### Codexへの依頼文

```text
backend の db/seeds.rb を作成・更新してください。

作成する初期データ:
- roles: applicant, approver, admin
- request_types:
  - business_trip / 出張申請
  - expense / 経費申請
  - equipment_purchase / 備品購入申請
- 初期管理者ユーザー:
  - name: 管理者
  - email: admin@example.com
  - password: password
  - roles: admin, applicant, approver

要件:
- seedを複数回実行しても重複作成されないようにする
- 開発用の仮承認者ユーザーも必要であれば作成してよい
- approval_steps の仮データも作成してよい

参照:
- docs/database-design.md

完了後、seed実行方法とログイン確認用ユーザーを説明してください。
```

### 完了条件

- `rails db:seed` が通る
- 初期管理者でログインできる準備ができている
- 初期申請種類が登録されている

---

## Task 6. Rails認証API作成

### 目的

ログイン、ログアウト、ログイン中ユーザー取得APIを作成します。

### Codexへの依頼文

```text
docs/api-design.md に従って、認証APIを実装してください。

実装するAPI:
- POST /api/v1/auth/login
- GET /api/v1/auth/me
- DELETE /api/v1/auth/logout

要件:
- メールアドレス + パスワードでログインする
- has_secure_password を使う
- ログイン中ユーザー情報には roles を含める
- 未ログイン時は401を返す
- エラーレスポンス形式は docs/api-design.md に合わせる
- CookieまたはRailsセッションによる認証を想定する
- localStorageにトークンを保存する方式は採用しない

参照:
- docs/api-design.md
- docs/backend-implementation-plan.md

完了後、curlでの動作確認方法を説明してください。
```

### 完了条件

- ログインできる
- ログイン中ユーザーを取得できる
- ログアウトできる
- 未ログイン時に401が返る

---

## Task 7. Rails申請種類API作成

### 目的

申請作成画面で使用する申請種類一覧APIを作成します。

### Codexへの依頼文

```text
申請種類一覧APIを実装してください。

実装するAPI:
- GET /api/v1/request_types

要件:
- active=true の申請種類のみ返す
- id, code, name を返す
- ログイン済みユーザーのみ利用できる
- レスポンス形式は docs/api-design.md に合わせる

参照:
- docs/api-design.md
- docs/database-design.md

完了後、curlでの動作確認方法を説明してください。
```

### 完了条件

- ログイン済みユーザーが申請種類一覧を取得できる
- 未ログイン時は401が返る

---

## Task 8. Rails申請作成・一覧・詳細API作成

### 目的

申請の作成、一覧取得、詳細取得を実装します。

### Codexへの依頼文

```text
docs/api-design.md に従って、申請APIの基本機能を実装してください。

実装するAPI:
- POST /api/v1/workflow_requests
- GET /api/v1/workflow_requests
- GET /api/v1/workflow_requests/:id

要件:
- 申請作成時、申請種類に設定された担当者①へ自動ルーティングする
- 申請番号を発行する
- workflow_events に submitted を記録する
- 一覧では申請種類、ステータス、申請者名、申請日、最終更新日で絞り込みできる
- 詳細では申請内容、履歴、permissions を返す
- 申請者は自分の申請を見られる
- 承認者は自分が現在担当している申請を見られる
- 管理者は全申請を見られる

参照:
- docs/api-design.md
- docs/database-design.md
- docs/backend-implementation-plan.md

完了後、curlでの動作確認方法を説明してください。
```

### 完了条件

- 申請を作成できる
- 申請一覧を取得できる
- 申請詳細を取得できる
- 履歴が保存される

---

## Task 9. Rails承認・差し戻し・再申請API作成

### 目的

ワークフローの中心機能を実装します。

### Codexへの依頼文

```text
docs/api-design.md に従って、承認・差し戻し・再申請APIを実装してください。

実装するAPI:
- POST /api/v1/workflow_requests/:id/approve
- POST /api/v1/workflow_requests/:id/return
- PATCH /api/v1/workflow_requests/:id/resubmit

要件:
- 承認時コメントは任意
- 差し戻し時コメントは必須
- 差し戻し後の再申請は申請者本人のみ可能
- 再申請後は担当者①から再スタートする
- 担当者②が設定されていない場合、担当者①の承認で完了する
- 担当者②が設定されている場合、担当者①承認後に担当者②へ進む
- 完了時は completed_at を設定する
- workflow_events に approved, returned, resubmitted, completed を記録する
- 自分の申請を自分で承認できない
- 不正なステータス遷移は409を返す

参照:
- docs/api-design.md
- docs/database-design.md
- docs/backend-implementation-plan.md

完了後、申請作成から完了までのcurl確認手順を説明してください。
```

### 完了条件

- 承認できる
- 差し戻しできる
- 再申請できる
- 2段階承認が動く
- 1段階承認が動く
- 履歴が残る

---

## Task 10. Rails管理API作成

### 目的

管理者向けAPIを実装します。

### Codexへの依頼文

```text
docs/api-design.md に従って、管理APIを実装してください。

実装するAPI:
- GET /api/v1/admin/users
- POST /api/v1/admin/users
- PATCH /api/v1/admin/users/:id
- GET /api/v1/admin/request_types
- PUT /api/v1/admin/request_types/:id/approval_steps

要件:
- すべて管理者のみ実行可能にする
- ユーザーは名前、メール、パスワード、ロール、有効・無効を管理できる
- 申請種類ごとに担当者①・担当者②を設定できる
- 担当者②を未設定にした場合は1段階承認とする
- レスポンス形式は docs/api-design.md に合わせる

参照:
- docs/api-design.md
- docs/database-design.md

完了後、curlでの動作確認方法を説明してください。
```

### 完了条件

- 管理者がユーザーを作成・更新できる
- 管理者が担当者設定を更新できる
- 管理者以外は403になる

---

## Task 11. Reactルーティング作成

### 目的

フロントエンドの画面遷移を作ります。

### Codexへの依頼文

```text
frontend に React Router を導入し、画面ルーティングを作成してください。

作成するルート:
- /login
- /requests
- /requests/new
- /requests/:id
- /requests/:id/review
- /requests/:id/edit
- /admin
- /admin/users
- /admin/request-types

要件:
- 各画面は仮コンポーネントでよい
- 認証が必要な画面は ProtectedRoute を通す構成にする
- 管理者画面は AdminRoute を通す構成にする
- このタスクではAPI通信はまだ実装しない

参照:
- docs/screen-flow.md
- docs/frontend-implementation-plan.md

完了後、起動方法と画面遷移の確認方法を説明してください。
```

### 完了条件

- 各URLにアクセスできる
- 仮画面が表示される
- ルーティング構成ができている

---

## Task 12. React APIクライアント作成

### 目的

Rails APIと通信するための共通処理を作ります。

### Codexへの依頼文

```text
frontend にAPIクライアントを作成してください。

要件:
- VITE_API_BASE_URL を使う
- credentials: "include" を設定する
- JSONレスポンスを扱う
- エラーレスポンスを共通的に扱う
- authApi, requestTypesApi, workflowRequestsApi, adminUsersApi, adminRequestTypesApi の土台を作る

参照:
- docs/api-design.md
- docs/frontend-implementation-plan.md

完了後、追加したファイルと使い方を説明してください。
```

### 完了条件

- 共通APIクライアントがある
- APIモジュールの土台がある
- 環境変数でAPI URLを切り替えられる

---

## Task 13. React認証画面・認証状態管理作成

### 目的

ログイン機能を実装します。

### Codexへの依頼文

```text
frontend に認証機能を実装してください。

実装するもの:
- LoginPage
- AuthContext
- useAuth
- ProtectedRoute
- AdminRoute
- ログアウト処理
- GET /auth/me によるログイン状態復元

要件:
- ログイン成功後は /requests に遷移する
- 未ログイン時に保護画面へアクセスしたら /login に遷移する
- 管理者でないユーザーが /admin にアクセスしたら権限エラー表示または /requests に戻す
- API仕様は docs/api-design.md に合わせる

参照:
- docs/api-design.md
- docs/frontend-implementation-plan.md

完了後、動作確認方法を説明してください。
```

### 完了条件

- ログインできる
- ログアウトできる
- リロード後もログイン状態を復元できる
- 未ログイン時に保護画面へ入れない

---

## Task 14. React申請一覧画面作成

### 目的

申請一覧と検索機能を実装します。

### Codexへの依頼文

```text
frontend に申請一覧画面を実装してください。

実装する画面:
- /requests

要件:
- 申請番号、申請種類、申請者、ステータス、現在の担当者、申請日、最終更新日を表示する
- 申請種類、ステータス、申請者名、申請日、最終更新日で検索・絞り込みできる
- ページネーションに対応する
- 申請詳細画面へ遷移できる
- 新規申請画面へ遷移できる
- スマートフォン幅ではカード表示にする

参照:
- docs/screen-flow.md
- docs/api-design.md
- docs/frontend-implementation-plan.md

完了後、動作確認方法を説明してください。
```

### 完了条件

- 申請一覧が表示される
- 検索できる
- 詳細画面へ移動できる
- 新規申請画面へ移動できる

---

## Task 15. React申請作成画面作成

### 目的

3種類の申請フォームを実装します。

### Codexへの依頼文

```text
frontend に申請作成画面を実装してください。

実装する画面:
- /requests/new

要件:
- 申請種類を選択できる
- 出張申請、経費申請、備品購入申請のフォームを切り替える
- 必須項目の入力チェックを行う
- 申請作成APIに送信する
- 作成成功後は申請詳細画面へ遷移する
- ファイル添付、下書き保存、取り下げは実装しない

参照:
- docs/requirements.md
- docs/api-design.md
- docs/frontend-implementation-plan.md

完了後、動作確認方法を説明してください。
```

### 完了条件

- 出張申請を作成できる
- 経費申請を作成できる
- 備品購入申請を作成できる
- 必須入力チェックが動く

---

## Task 16. React申請詳細画面作成

### 目的

申請内容と履歴を表示します。

### Codexへの依頼文

```text
frontend に申請詳細画面を実装してください。

実装する画面:
- /requests/:id

要件:
- 申請番号、申請種類、申請者、ステータス、現在の担当者を表示する
- 申請内容を申請種類ごとに見やすく表示する
- 操作履歴を表示する
- APIから返る permissions に応じてボタンを表示する
- can_approve または can_return が true の場合は承認対応画面へのボタンを表示する
- can_resubmit が true の場合は再申請編集画面へのボタンを表示する

参照:
- docs/screen-flow.md
- docs/api-design.md
- docs/frontend-implementation-plan.md

完了後、動作確認方法を説明してください。
```

### 完了条件

- 申請詳細が表示される
- 履歴が表示される
- 権限に応じてボタンが出る

---

## Task 17. React承認・差し戻し・再申請画面作成

### 目的

承認対応と再申請編集を実装します。

### Codexへの依頼文

```text
frontend に承認対応画面と再申請編集画面を実装してください。

実装する画面:
- /requests/:id/review
- /requests/:id/edit

要件:
- 承認時コメントは任意
- 差し戻し時コメントは必須
- 承認後は申請詳細画面へ戻る
- 差し戻し後は申請詳細画面へ戻る
- 再申請では既存の申請内容をフォームに反映する
- 再申請成功後は申請詳細画面へ戻る

参照:
- docs/api-design.md
- docs/frontend-implementation-plan.md

完了後、動作確認方法を説明してください。
```

### 完了条件

- 承認できる
- 差し戻しできる
- 差し戻しコメント必須チェックが動く
- 再申請できる

---

## Task 18. React管理画面作成

### 目的

管理者向け画面を作ります。

### Codexへの依頼文

```text
frontend に管理画面を実装してください。

実装する画面:
- /admin
- /admin/users
- /admin/request-types

要件:
- 管理者のみアクセス可能にする
- ユーザー一覧を表示する
- ユーザー作成・編集を行える
- ユーザーのロールを設定できる
- ユーザーの有効・無効を切り替えられる
- 申請種類ごとに担当者①・担当者②を設定できる
- 担当者②を未設定にできる

参照:
- docs/api-design.md
- docs/frontend-implementation-plan.md

完了後、動作確認方法を説明してください。
```

### 完了条件

- 管理者がユーザー管理できる
- 管理者が担当者設定できる
- 管理者以外はアクセスできない

---

## Task 19. フロントとバックエンドの結合確認

### 目的

Rails APIとReact画面をつなぎ、全体の動作を確認します。

### Codexへの依頼文

```text
Rails APIとReactフロントエンドの結合確認を行ってください。

確認する流れ:
1. 管理者でログインする
2. ユーザーを作成する
3. 申請種類ごとの担当者を設定する
4. 申請者でログインする
5. 出張申請を作成する
6. 担当者①でログインする
7. 承認する
8. 担当者②でログインする
9. 差し戻しする
10. 申請者で修正して再申請する
11. 担当者①・担当者②が承認する
12. 申請が完了になる
13. 履歴が正しく残っていることを確認する

問題があれば、原因を特定して修正してください。
完了後、確認結果を説明してください。
```

### 完了条件

- 申請作成から完了まで通しで動く
- 差し戻しから再申請まで通しで動く
- 履歴が残る
- 権限チェックが効いている

---

## Task 20. README・起動手順整備

### 目的

他の人が見ても起動できる状態にします。

### Codexへの依頼文

```text
README.md と必要なdocsを更新し、開発環境の起動手順を整理してください。

記載する内容:
- アプリ概要
- 技術構成
- ディレクトリ構成
- backendのセットアップ手順
- frontendのセットアップ手順
- DB作成・マイグレーション・seed手順
- ログイン用初期ユーザー
- 開発サーバー起動方法
- API URL設定方法
- 初期リリースで実装済みの機能
- 今後の課題

参照:
- docs/requirements.md
- docs/backend-implementation-plan.md
- docs/frontend-implementation-plan.md

完了後、READMEの内容を要約してください。
```

### 完了条件

- READMEを読めば起動できる
- 初期ユーザーが分かる
- 実装済み機能と今後の課題が分かる

---

# 6. 推奨ブランチ運用

Codexに依頼するときは、タスクごとにブランチを分けると安全です。

例:

```text
feature/task-01-initial-structure
feature/task-02-rails-setup
feature/task-03-vite-setup
feature/task-04-backend-models
feature/task-05-seeds
feature/task-06-auth-api
```

1タスクが終わるごとに、動作確認してからmainに取り込みます。

---

# 7. タスクごとの確認観点

## 7.1 backend確認

- `rails db:migrate` が通るか
- `rails db:seed` が通るか
- `rails server` が起動するか
- APIレスポンスが仕様通りか
- 認証が必要なAPIで未ログイン時に401になるか
- 権限がない操作で403になるか
- 不正なステータス遷移で409になるか

## 7.2 frontend確認

- `npm run dev` が通るか
- TypeScriptエラーがないか
- ログイン画面が表示されるか
- APIエラーが画面に出るか
- スマートフォン幅で大きく崩れないか
- 権限に応じてボタン表示が変わるか

## 7.3 全体確認

- 申請作成から完了まで動くか
- 差し戻しから再申請まで動くか
- 履歴が正しく残るか
- 管理者が担当者設定を変更できるか
- 自己承認ができないか

---

# 8. 初期リリース完了条件

以下を満たしたら、初期リリースとして完成とします。

- 管理者がログインできる
- 管理者がユーザーを作成できる
- 管理者が申請種類ごとの担当者①・担当者②を設定できる
- 申請者が申請を作成できる
- 承認者が自分に回ってきた申請を承認できる
- 承認者が差し戻しできる
- 差し戻し時コメントが必須になっている
- 申請者が差し戻し内容を修正して再申請できる
- 再申請後は担当者①から再スタートする
- 最終承認で完了になる
- 申請履歴が残る
- 申請一覧で検索・絞り込みできる
- 管理者は全申請を閲覧できる
- 一般ユーザーは権限のない申請を閲覧できない
- 自分の申請を自分で承認できない
- スマートフォン幅でも主要操作ができる

---

# 9. 今後の課題

初期リリース後に検討する機能は以下です。

- ファイル添付
- 下書き保存
- 申請の取り下げ
- メール通知
- パスワード再発行
- Googleログイン
- 申請項目を管理画面から編集する機能
- 部署別承認ルート
- 承認期限
- 通知履歴
- CSV出力