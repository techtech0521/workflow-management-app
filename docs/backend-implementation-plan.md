# Rails側 実装手順書

## 1. このドキュメントの目的

このドキュメントは、ワークフロー管理アプリのバックエンドを Ruby on Rails で実装するための作業手順をまとめたものです。

Codex に作業を依頼する際は、このドキュメントと以下の設計書を参照させます。

- `docs/requirements.md`
- `docs/screen-flow.md`
- `docs/database-design.md`
- `docs/api-design.md`

このドキュメントでは、いきなり全機能を一括実装するのではなく、段階的に実装できるようにタスクを分割します。

---

## 2. バックエンドの前提

| 項目 | 内容 |
|---|---|
| フレームワーク | Ruby on Rails |
| Rails構成 | APIモード |
| DB | PostgreSQL |
| 認証 | メールアドレス + パスワード |
| パスワード管理 | `has_secure_password` |
| APIバージョン | `/api/v1` |
| フロントエンド | React + TypeScript + Vite |

---

## 3. 推奨ディレクトリ構成

リポジトリ全体は以下の構成を想定します。

```text
workflow-management-app/
  backend/
    Rails API
  frontend/
    React + TypeScript + Vite
  docs/
    requirements.md
    screen-flow.md
    database-design.md
    api-design.md
    backend-implementation-plan.md
```

Railsアプリは `backend/` 配下に作成します。

---

## 4. 実装の大まかな流れ

Rails側は、以下の順番で実装します。

```text
1. Rails APIプロジェクト作成
2. 必要なGemと初期設定
3. DBテーブル作成
4. モデルと関連付け作成
5. seedデータ作成
6. 認証API作成
7. 申請種類API作成
8. 申請API作成
9. 承認・差し戻し・再申請処理作成
10. 管理API作成
11. 権限チェック整理
12. 動作確認
13. テスト追加
```

---

## 5. Phase 1: Rails APIプロジェクト作成

## 5.1 目的

Rails APIアプリの土台を作成します。

## 5.2 作業内容

- `backend/` 配下にRails APIプロジェクトを作成する
- DBはPostgreSQLを使用する
- 不要な画面テンプレート機能は使わない

## 5.3 実行コマンド例

```bash
rails new backend --api -d postgresql
```

既にリポジトリ直下にいる前提です。

## 5.4 完了条件

- `backend/` ディレクトリが作成されている
- Railsアプリが起動できる
- `rails db:create` が成功する

---

## 6. Phase 2: 必要なGemと初期設定

## 6.1 目的

認証、CORS、ページネーションなど、API開発に必要な準備を行います。

## 6.2 追加候補のGem

| Gem | 用途 |
|---|---|
| `bcrypt` | `has_secure_password` で使用 |
| `rack-cors` | ReactフロントエンドからRails APIを呼ぶために使用 |
| `kaminari` | 申請一覧のページネーションに使用 |

## 6.3 設定する内容

- CORS設定
- タイムゾーン設定
- APIレスポンスの共通エラー形式
- セッションCookieを使う場合の設定

## 6.4 注意点

フロントエンドとCookie認証を連携する場合、CORSで credentials を許可する必要があります。

また、フロントエンド側でも API リクエスト時に credentials を含める必要があります。

## 6.5 完了条件

- `bundle install` が成功する
- CORS設定が入っている
- API共通のエラーレスポンス方針が整理されている

---

## 7. Phase 3: DBテーブル作成

## 7.1 目的

`docs/database-design.md` に従って、必要なテーブルを作成します。

## 7.2 作成するテーブル

1. `users`
2. `roles`
3. `user_roles`
4. `request_types`
5. `approval_steps`
6. `workflow_requests`
7. `workflow_events`

## 7.3 実装方針

Railsの migration を使ってテーブルを作成します。

カラム、インデックス、ユニーク制約は `docs/database-design.md` に従います。

## 7.4 注意点

- `users.email` はユニークにする
- `roles.name` はユニークにする
- `request_types.code` はユニークにする
- `workflow_requests.request_number` はユニークにする
- `workflow_requests.content` は `jsonb` 型にする
- `approval_steps` は `[request_type_id, step_order]` でユニークにする
- `user_roles` は `[user_id, role_id]` でユニークにする

## 7.5 完了条件

- すべてのmigrationが作成されている
- `rails db:migrate` が成功する
- `rails db:rollback` しても問題がない

---

## 8. Phase 4: モデルと関連付け作成

## 8.1 目的

DBテーブルに対応するRailsモデルを作成し、関連付けと基本バリデーションを定義します。

## 8.2 作成するモデル

| モデル | 対応テーブル |
|---|---|
| `User` | `users` |
| `Role` | `roles` |
| `UserRole` | `user_roles` |
| `RequestType` | `request_types` |
| `ApprovalStep` | `approval_steps` |
| `WorkflowRequest` | `workflow_requests` |
| `WorkflowEvent` | `workflow_events` |

## 8.3 主な関連付け

### User

- `has_many :user_roles`
- `has_many :roles, through: :user_roles`
- `has_many :submitted_requests`
- `has_many :current_requests`
- `has_many :workflow_events`

### RequestType

- `has_many :approval_steps`
- `has_many :workflow_requests`

### WorkflowRequest

- `belongs_to :request_type`
- `belongs_to :applicant, class_name: "User"`
- `belongs_to :current_approver, class_name: "User", optional: true`
- `has_many :workflow_events`

### WorkflowEvent

- `belongs_to :workflow_request`
- `belongs_to :actor, class_name: "User"`

## 8.4 実装する便利メソッド例

### User

- `admin?`
- `approver?`
- `applicant?`
- `has_role?(role_name)`

### WorkflowRequest

- `pending_first_approval?`
- `pending_second_approval?`
- `returned?`
- `completed?`
- `approvable_by?(user)`
- `resubmittable_by?(user)`

## 8.5 完了条件

- モデルの関連付けが定義されている
- 基本バリデーションが定義されている
- Rails console で関連データを取得できる

---

## 9. Phase 5: seedデータ作成

## 9.1 目的

開発環境で最低限動作確認できる初期データを作成します。

## 9.2 作成する初期データ

### ロール

- `applicant`
- `approver`
- `admin`

### 申請種類

- `business_trip` / 出張申請
- `expense` / 経費申請
- `equipment_purchase` / 備品購入申請

### 初期ユーザー

| 名前 | メールアドレス | ロール |
|---|---|---|
| 管理者 | `admin@example.com` | `admin`, `applicant`, `approver` |
| 申請者 | `applicant@example.com` | `applicant` |
| 承認者1 | `approver1@example.com` | `approver`, `applicant` |
| 承認者2 | `approver2@example.com` | `approver`, `applicant` |

### 承認ルート

各申請種類に、仮の担当者①・担当者②を設定します。

## 9.3 完了条件

- `rails db:seed` が成功する
- Rails console で初期ユーザー・申請種類・承認ルートを確認できる

---

## 10. Phase 6: 認証API作成

## 10.1 目的

ログイン、ログアウト、ログイン中ユーザー取得を実装します。

## 10.2 作成するAPI

| メソッド | パス | 内容 |
|---|---|---|
| POST | `/api/v1/auth/login` | ログイン |
| GET | `/api/v1/auth/me` | ログイン中ユーザー取得 |
| DELETE | `/api/v1/auth/logout` | ログアウト |

## 10.3 実装するもの

- `Api::V1::AuthController`
- `current_user` メソッド
- `authenticate_user!` メソッド
- 認証エラー時のJSONレスポンス

## 10.4 注意点

- 無効ユーザーはログインできないようにする
- パスワードは平文保存しない
- ログイン失敗時はメールアドレスの存在有無が分かりすぎないメッセージにする

## 10.5 完了条件

- ログインできる
- ログイン中ユーザー情報を取得できる
- ログアウトできる
- 未ログイン時に保護APIへアクセスすると401になる

---

## 11. Phase 7: 申請種類API作成

## 11.1 目的

申請作成画面で使用する申請種類一覧を取得できるようにします。

## 11.2 作成するAPI

| メソッド | パス | 内容 |
|---|---|---|
| GET | `/api/v1/request_types` | 申請種類一覧取得 |

## 11.3 実装方針

- `active = true` の申請種類のみ返す
- `id`, `code`, `name` を返す

## 11.4 完了条件

- ログイン済みユーザーが申請種類一覧を取得できる
- 無効な申請種類は返らない

---

## 12. Phase 8: 申請API作成

## 12.1 目的

申請作成、一覧取得、詳細取得を実装します。

## 12.2 作成するAPI

| メソッド | パス | 内容 |
|---|---|---|
| GET | `/api/v1/workflow_requests` | 申請一覧取得 |
| GET | `/api/v1/workflow_requests/:id` | 申請詳細取得 |
| POST | `/api/v1/workflow_requests` | 申請作成 |

## 12.3 申請作成時の処理

1. ログインユーザーを申請者にする
2. `request_type_code` から申請種類を取得する
3. 担当者①を取得する
4. 入力内容を申請種類ごとにバリデーションする
5. 申請番号を発行する
6. `workflow_requests` を作成する
7. `workflow_events` に `submitted` を記録する

## 12.4 一覧取得時の権限

| ユーザー | 表示対象 |
|---|---|
| 申請者 | 自分の申請 |
| 承認者 | 自分の申請 + 自分が現在担当している申請 |
| 管理者 | 全申請 |

## 12.5 検索条件

- 申請種類
- ステータス
- 申請者名
- 申請日
- 最終更新日

## 12.6 完了条件

- 申請を作成できる
- 作成時に担当者①へ自動ルーティングされる
- 一覧で権限に応じた申請だけ表示される
- 詳細で申請内容と履歴を確認できる

---

## 13. Phase 9: 承認・差し戻し・再申請処理作成

## 13.1 目的

ワークフローの中心機能である、承認・差し戻し・再申請を実装します。

## 13.2 作成するAPI

| メソッド | パス | 内容 |
|---|---|---|
| POST | `/api/v1/workflow_requests/:id/approve` | 承認 |
| POST | `/api/v1/workflow_requests/:id/return` | 差し戻し |
| PATCH | `/api/v1/workflow_requests/:id/resubmit` | 再申請 |

## 13.3 実装方針

承認・差し戻し・再申請はコントローラに直接ロジックを書きすぎず、サービスクラスに分けることを推奨します。

サービスクラス例:

```text
app/services/workflow_requests/approve_service.rb
app/services/workflow_requests/return_service.rb
app/services/workflow_requests/resubmit_service.rb
app/services/workflow_requests/request_number_generator.rb
```

## 13.4 承認時のルール

- 現在の担当者だけが承認できる
- 自分の申請は承認できない
- 担当者②がいる場合は担当者②へ進める
- 担当者②がいない場合は完了にする
- 担当者②が承認した場合は完了にする
- 履歴を残す

## 13.5 差し戻し時のルール

- 現在の担当者だけが差し戻しできる
- 自分の申請は差し戻しできない
- コメントは必須
- ステータスを `returned` にする
- 現在の担当者を `null` にする
- 履歴を残す

## 13.6 再申請時のルール

- `returned` の申請だけ再申請できる
- 申請者本人だけが再申請できる
- 内容を更新する
- 担当者①へ戻す
- ステータスを `pending_first_approval` にする
- 履歴を残す

## 13.7 完了条件

- 1段階承認の申請が完了できる
- 2段階承認の申請が完了できる
- 差し戻しできる
- 差し戻しコメントが未入力の場合はエラーになる
- 再申請後、担当者①から再スタートする
- 各操作が履歴に残る

---

## 14. Phase 10: 管理API作成

## 14.1 目的

管理者がユーザーと承認ルートを管理できるようにします。

## 14.2 作成するAPI

| メソッド | パス | 内容 |
|---|---|---|
| GET | `/api/v1/admin/users` | ユーザー一覧 |
| POST | `/api/v1/admin/users` | ユーザー作成 |
| PATCH | `/api/v1/admin/users/:id` | ユーザー更新 |
| GET | `/api/v1/admin/request_types` | 申請種類・担当者設定一覧 |
| PUT | `/api/v1/admin/request_types/:id/approval_steps` | 担当者設定更新 |

## 14.3 ユーザー管理で扱う項目

- 名前
- メールアドレス
- パスワード
- ロール
- 有効・無効

## 14.4 担当者設定で扱う項目

- 申請種類
- 担当者①
- 担当者②
- 2段階承認の有無

## 14.5 完了条件

- 管理者だけが管理APIを実行できる
- ユーザーを作成・更新できる
- 申請種類ごとに担当者①・担当者②を設定できる
- 担当者②を未設定にすると1段階承認になる

---

## 15. Phase 11: 権限チェック整理

## 15.1 目的

APIごとのアクセス制御を整理し、不正な操作を防ぎます。

## 15.2 実装する権限チェック

- 未ログインユーザーはAPIを利用できない
- 管理APIは管理者だけが利用できる
- 申請者は自分の申請だけ詳細表示できる
- 承認者は自分が担当している申請を確認できる
- 管理者は全申請を閲覧できる
- 現在の担当者だけが承認・差し戻しできる
- 自分の申請は承認・差し戻しできない
- 差し戻しされた申請は申請者本人だけが再申請できる

## 15.3 完了条件

- 権限のない操作が403になる
- 未ログイン時は401になる
- ステータス不整合時は409になる

---

## 16. Phase 12: 動作確認

## 16.1 確認するシナリオ

### シナリオ1: 1段階承認

1. 申請者が申請を作成する
2. 担当者①が承認する
3. 申請が完了になる
4. 履歴に申請・承認・完了が残る

### シナリオ2: 2段階承認

1. 申請者が申請を作成する
2. 担当者①が承認する
3. 担当者②へ回る
4. 担当者②が承認する
5. 申請が完了になる

### シナリオ3: 差し戻し・再申請

1. 申請者が申請を作成する
2. 担当者①または担当者②が差し戻す
3. 申請者が内容を修正して再申請する
4. 担当者①へ戻る
5. 承認フローを再度進める

### シナリオ4: 権限エラー

1. 他人の申請を閲覧しようとする
2. 現在の担当者ではないユーザーが承認しようとする
3. 自分の申請を自分で承認しようとする
4. 管理者以外が管理APIを呼び出そうとする

## 16.2 完了条件

- 主要シナリオがすべて成功する
- 不正な操作は適切なエラーになる
- 履歴が正しく保存される

---

## 17. Phase 13: テスト追加

## 17.1 目的

ワークフローの重要な処理が壊れないように、最低限のテストを追加します。

## 17.2 テスト対象

### Model Spec

- Userのロール判定
- WorkflowRequestのステータス判定
- ApprovalStepの制約

### Request Spec

- ログインAPI
- 申請作成API
- 申請一覧API
- 申請詳細API
- 承認API
- 差し戻しAPI
- 再申請API
- 管理API

### Service Spec

- 承認処理
- 差し戻し処理
- 再申請処理
- 申請番号発行処理

## 17.3 完了条件

- 主要な正常系テストがある
- 主要な異常系テストがある
- テストがすべて通る

---

## 18. Codexに依頼する作業単位

Codexには、以下のように小さく分けて依頼します。

## Task 1: Rails APIプロジェクト初期化

```text
backend/ 配下に Rails API プロジェクトを作成してください。
DBはPostgreSQLを使用してください。
まだ業務ロジックは実装しないでください。
作成後、変更内容と次に必要な作業を説明してください。
```

## Task 2: DBマイグレーションとモデル作成

```text
docs/database-design.md に従って、Rails側に必要なmigrationとmodelを作成してください。
対象は users, roles, user_roles, request_types, approval_steps, workflow_requests, workflow_events です。
関連付けと基本バリデーションも追加してください。
```

## Task 3: seedデータ作成

```text
開発用のseedデータを作成してください。
ロール、申請種類、初期管理者、申請者、承認者1、承認者2、仮の承認ルートを作成してください。
rails db:seed で冪等に実行できるようにしてください。
```

## Task 4: 認証API作成

```text
docs/api-design.md に従って、認証APIを作成してください。
対象は login, me, logout です。
未ログイン時の401レスポンスと、ログイン失敗時のエラーレスポンスも実装してください。
```

## Task 5: 申請種類API作成

```text
申請作成画面で使用する request_types 一覧APIを作成してください。
active=true の申請種類のみ返してください。
```

## Task 6: 申請作成・一覧・詳細API作成

```text
docs/api-design.md に従って、workflow_requests の create, index, show を実装してください。
申請作成時は担当者①へ自動ルーティングし、workflow_events に submitted を記録してください。
一覧取得ではユーザー権限に応じて表示対象を制御してください。
```

## Task 7: 承認・差し戻し・再申請API作成

```text
workflow_requests の approve, return, resubmit APIを実装してください。
承認・差し戻し・再申請のロジックはサービスクラスに分離してください。
ステータス遷移、担当者変更、履歴保存、自己承認禁止、差し戻しコメント必須を実装してください。
```

## Task 8: 管理API作成

```text
管理者向けAPIを作成してください。
対象はユーザー一覧・作成・更新、申請種類ごとの担当者設定一覧・更新です。
管理者以外は403になるようにしてください。
```

## Task 9: テスト追加

```text
主要APIとサービスクラスのテストを追加してください。
正常系だけでなく、未ログイン、権限なし、ステータス不整合、差し戻しコメント未入力、自己承認禁止の異常系も含めてください。
```

---

## 19. Codexに依頼するときの注意点

Codexに一度に依頼する範囲は小さくします。

避ける依頼:

```text
ワークフロー管理アプリを全部作ってください。
```

推奨する依頼:

```text
docs/database-design.md に従って、DBマイグレーションとモデルだけ作成してください。
APIや画面はまだ実装しないでください。
```

また、Codexの作業後は必ず以下を確認します。

- 変更されたファイル
- 設計書と違う実装になっていないか
- 不要な機能が追加されていないか
- migration が安全に実行できるか
- テストや起動確認が通るか

---

## 20. 初期リリースの完了条件

Rails側の初期リリースは、以下を満たしたら完了とします。

- ログインできる
- ログアウトできる
- ログイン中ユーザーを取得できる
- 申請種類一覧を取得できる
- 申請を作成できる
- 申請種類ごとに担当者①へ自動ルーティングされる
- 申請一覧を取得できる
- 申請詳細と履歴を取得できる
- 担当者①が承認できる
- 担当者②が設定されている場合、担当者②へ進む
- 担当者②が承認すると完了する
- 担当者②がいない場合、担当者①の承認で完了する
- 差し戻しできる
- 差し戻しコメントは必須になる
- 申請者が再申請できる
- 再申請後は担当者①から再スタートする
- 管理者がユーザーを管理できる
- 管理者が申請種類ごとの担当者を設定できる
- 自分の申請を自分で承認できない
- 権限のない操作はエラーになる

---

## 21. 次に作成するドキュメント候補

Rails側の実装に進む前に、追加で以下のドキュメントを作成すると開発しやすくなります。

- `docs/frontend-implementation-plan.md`
- `docs/codex-task-prompts.md`
- `docs/test-plan.md`
- `docs/deployment-plan.md`

まずは、Rails側の土台を作ったあと、React側の実装手順書を作成するのが自然です。