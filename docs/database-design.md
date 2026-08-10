# データベース設計書

## 1. このドキュメントの目的

このドキュメントは、ワークフロー管理アプリの初期リリースにおけるデータベース設計をまとめたものです。

対象範囲は以下です。

- ユーザー管理
- ロール管理
- 申請種類管理
- 申請種類ごとの承認担当者設定
- 申請データ管理
- 承認・差し戻し・再申請・完了の履歴管理

初期リリースでは、以下は対象外とします。

- ファイル添付
- 下書き保存
- 申請の取り下げ
- 管理画面から申請項目を自由に増減する機能
- メール通知
- 部署別承認ルート

---

## 2. 設計方針

### 2.1 申請データは1つのテーブルで管理する

初期リリースでは、以下の3種類の申請を扱います。

- 出張申請
- 経費申請
- 備品購入申請

申請種類ごとに入力項目は異なりますが、承認フローは共通です。

そのため、申請種類ごとに別テーブルを作るのではなく、`workflow_requests` テーブルにまとめて保存します。

申請内容の詳細項目は `content` カラムに `jsonb` 形式で保存します。

### 2.2 ユーザーは複数ロールを持てる

ユーザー種別は以下の3種類です。

- 申請者
- 承認者
- 管理者

一般的な社内アプリとして、ユーザーは複数の役割を兼任できるようにします。

例:

- 申請者 + 承認者
- 申請者 + 管理者
- 申請者 + 承認者 + 管理者

ただし、自分が申請したものを自分で承認することはできません。

### 2.3 承認ルートは申請種類ごとに設定する

申請種類ごとに、担当者①・担当者②を設定します。

担当者②が設定されていない場合は、担当者①の承認で完了します。

### 2.4 操作履歴を必ず残す

以下の操作は、履歴として `workflow_events` に保存します。

- 申請
- 承認
- 差し戻し
- 再申請
- 完了

差し戻し時はコメント必須、承認時はコメント任意です。

---

## 3. ER図

```mermaid
erDiagram
    users ||--o{ user_roles : has
    roles ||--o{ user_roles : has

    users ||--o{ workflow_requests : submits
    users ||--o{ workflow_requests : currently_handles
    request_types ||--o{ workflow_requests : has

    request_types ||--o{ approval_steps : has
    users ||--o{ approval_steps : assigned_as_approver

    workflow_requests ||--o{ workflow_events : has
    users ||--o{ workflow_events : acts
```

---

## 4. テーブル一覧

| テーブル名 | 役割 |
|---|---|
| `users` | ユーザー情報・ログイン情報 |
| `roles` | 申請者・承認者・管理者のロール |
| `user_roles` | ユーザーとロールの中間テーブル |
| `request_types` | 出張申請・経費申請・備品購入申請などの申請種類 |
| `approval_steps` | 申請種類ごとの担当者①・担当者②設定 |
| `workflow_requests` | 実際の申請データ |
| `workflow_events` | 申請・承認・差し戻し・再申請・完了の履歴 |

---

## 5. テーブル定義

## 5.1 users

ユーザー情報とログイン情報を管理します。

| カラム名 | 型 | NULL | 制約・補足 |
|---|---|---:|---|
| `id` | bigint | NO | 主キー |
| `name` | string | NO | 表示名 |
| `email` | string | NO | ログインID。ユニーク |
| `password_digest` | string | NO | パスワードハッシュ |
| `active` | boolean | NO | 有効・無効。初期値 true |
| `created_at` | datetime | NO | 作成日時 |
| `updated_at` | datetime | NO | 更新日時 |

### インデックス

| カラム | 種類 |
|---|---|
| `email` | unique |

### Railsモデル想定

```ruby
class User < ApplicationRecord
  has_secure_password

  has_many :user_roles, dependent: :destroy
  has_many :roles, through: :user_roles

  has_many :submitted_requests,
           class_name: "WorkflowRequest",
           foreign_key: "applicant_id",
           dependent: :restrict_with_error

  has_many :current_requests,
           class_name: "WorkflowRequest",
           foreign_key: "current_approver_id",
           dependent: :nullify

  has_many :assigned_approval_steps,
           class_name: "ApprovalStep",
           foreign_key: "approver_id",
           dependent: :restrict_with_error

  has_many :workflow_events,
           foreign_key: "actor_id",
           dependent: :restrict_with_error
end
```

---

## 5.2 roles

ロールを管理します。

| カラム名 | 型 | NULL | 制約・補足 |
|---|---|---:|---|
| `id` | bigint | NO | 主キー |
| `name` | string | NO | ロール名。ユニーク |
| `created_at` | datetime | NO | 作成日時 |
| `updated_at` | datetime | NO | 更新日時 |

### 初期データ

| name | 意味 |
|---|---|
| `applicant` | 申請者 |
| `approver` | 承認者 |
| `admin` | 管理者 |

### インデックス

| カラム | 種類 |
|---|---|
| `name` | unique |

### Railsモデル想定

```ruby
class Role < ApplicationRecord
  has_many :user_roles, dependent: :destroy
  has_many :users, through: :user_roles
end
```

---

## 5.3 user_roles

ユーザーとロールを関連付けます。

ユーザーが複数のロールを持てるようにするための中間テーブルです。

| カラム名 | 型 | NULL | 制約・補足 |
|---|---|---:|---|
| `id` | bigint | NO | 主キー |
| `user_id` | references | NO | ユーザーID |
| `role_id` | references | NO | ロールID |
| `created_at` | datetime | NO | 作成日時 |
| `updated_at` | datetime | NO | 更新日時 |

### インデックス

| カラム | 種類 |
|---|---|
| `user_id` | index |
| `role_id` | index |
| `[user_id, role_id]` | unique |

### Railsモデル想定

```ruby
class UserRole < ApplicationRecord
  belongs_to :user
  belongs_to :role
end
```

---

## 5.4 request_types

申請種類を管理します。

| カラム名 | 型 | NULL | 制約・補足 |
|---|---|---:|---|
| `id` | bigint | NO | 主キー |
| `code` | string | NO | システム内部コード。ユニーク |
| `name` | string | NO | 表示名 |
| `description` | text | YES | 説明 |
| `active` | boolean | NO | 利用中かどうか。初期値 true |
| `created_at` | datetime | NO | 作成日時 |
| `updated_at` | datetime | NO | 更新日時 |

### 初期データ

| code | name |
|---|---|
| `business_trip` | 出張申請 |
| `expense` | 経費申請 |
| `equipment_purchase` | 備品購入申請 |

### インデックス

| カラム | 種類 |
|---|---|
| `code` | unique |
| `active` | index |

### Railsモデル想定

```ruby
class RequestType < ApplicationRecord
  has_many :approval_steps, dependent: :destroy
  has_many :workflow_requests, dependent: :restrict_with_error
end
```

---

## 5.5 approval_steps

申請種類ごとの承認担当者を管理します。

担当者①は `step_order = 1`、担当者②は `step_order = 2` とします。

| カラム名 | 型 | NULL | 制約・補足 |
|---|---|---:|---|
| `id` | bigint | NO | 主キー |
| `request_type_id` | references | NO | 申請種類ID |
| `step_order` | integer | NO | 承認順。1 または 2 |
| `approver_id` | references | NO | 承認担当者のユーザーID |
| `active` | boolean | NO | 有効かどうか。初期値 true |
| `created_at` | datetime | NO | 作成日時 |
| `updated_at` | datetime | NO | 更新日時 |

### 制約

| 内容 | 補足 |
|---|---|
| `step_order` は 1 または 2 | 2段階承認までを想定 |
| `[request_type_id, step_order]` はユニーク | 同じ申請種類に担当者①が複数できることを防ぐ |

### インデックス

| カラム | 種類 |
|---|---|
| `request_type_id` | index |
| `approver_id` | index |
| `[request_type_id, step_order]` | unique |

### Railsモデル想定

```ruby
class ApprovalStep < ApplicationRecord
  belongs_to :request_type
  belongs_to :approver, class_name: "User"
end
```

---

## 5.6 workflow_requests

実際の申請データを管理します。

| カラム名 | 型 | NULL | 制約・補足 |
|---|---|---:|---|
| `id` | bigint | NO | 主キー |
| `request_number` | string | NO | 申請番号。ユニーク |
| `request_type_id` | references | NO | 申請種類ID |
| `applicant_id` | references | NO | 申請者のユーザーID |
| `status` | string | NO | 現在のステータス |
| `current_step_order` | integer | YES | 現在の承認ステップ |
| `current_approver_id` | references | YES | 現在の承認担当者 |
| `content` | jsonb | NO | 申請内容 |
| `submitted_at` | datetime | NO | 申請日時 |
| `completed_at` | datetime | YES | 完了日時 |
| `created_at` | datetime | NO | 作成日時 |
| `updated_at` | datetime | NO | 更新日時 |

### status の値

| 値 | 表示名 | 意味 |
|---|---|---|
| `pending_first_approval` | 承認待ち：担当者① | 担当者①の確認待ち |
| `pending_second_approval` | 承認待ち：担当者② | 担当者②の確認待ち |
| `returned` | 差し戻し | 申請者の修正待ち |
| `completed` | 完了 | 最終承認済み |

### インデックス

| カラム | 種類 |
|---|---|
| `request_number` | unique |
| `request_type_id` | index |
| `applicant_id` | index |
| `status` | index |
| `current_approver_id` | index |
| `submitted_at` | index |
| `updated_at` | index |
| `content` | GIN index |

### Railsモデル想定

```ruby
class WorkflowRequest < ApplicationRecord
  belongs_to :request_type
  belongs_to :applicant, class_name: "User"
  belongs_to :current_approver, class_name: "User", optional: true

  has_many :workflow_events, dependent: :destroy
end
```

---

## 5.7 workflow_events

申請に対する操作履歴を管理します。

| カラム名 | 型 | NULL | 制約・補足 |
|---|---|---:|---|
| `id` | bigint | NO | 主キー |
| `workflow_request_id` | references | NO | 対象申請ID |
| `actor_id` | references | NO | 操作したユーザーID |
| `action` | string | NO | 操作種別 |
| `from_status` | string | YES | 操作前ステータス |
| `to_status` | string | YES | 操作後ステータス |
| `step_order` | integer | YES | 対象承認ステップ |
| `comment` | text | YES | コメント |
| `created_at` | datetime | NO | 操作日時 |
| `updated_at` | datetime | NO | 更新日時 |

### action の値

| 値 | 表示名 | 意味 |
|---|---|---|
| `submitted` | 申請 | 申請者が申請を送信した |
| `approved` | 承認 | 承認者が申請を承認した |
| `returned` | 差し戻し | 承認者が申請を差し戻した |
| `resubmitted` | 再申請 | 申請者が修正して再申請した |
| `completed` | 完了 | 最終承認により申請が完了した |

### インデックス

| カラム | 種類 |
|---|---|
| `workflow_request_id` | index |
| `actor_id` | index |
| `action` | index |
| `created_at` | index |

### Railsモデル想定

```ruby
class WorkflowEvent < ApplicationRecord
  belongs_to :workflow_request
  belongs_to :actor, class_name: "User"
end
```

---

## 6. 申請内容のJSONB設計

## 6.1 出張申請

`request_type.code = business_trip`

```json
{
  "destination": "大阪支社",
  "purpose": "顧客打ち合わせ",
  "start_date": "2026-08-01",
  "end_date": "2026-08-02",
  "transportation": "新幹線",
  "estimated_cost": 30000,
  "remarks": "宿泊あり"
}
```

### 必須項目

| キー | 表示名 |
|---|---|
| `destination` | 出張先 |
| `purpose` | 目的 |
| `start_date` | 開始日 |
| `end_date` | 終了日 |
| `transportation` | 交通手段 |
| `estimated_cost` | 概算費用 |

---

## 6.2 経費申請

`request_type.code = expense`

```json
{
  "used_on": "2026-08-01",
  "description": "書籍購入",
  "amount": 3500,
  "payee": "〇〇書店",
  "category": "書籍",
  "remarks": ""
}
```

### 必須項目

| キー | 表示名 |
|---|---|
| `used_on` | 利用日 |
| `description` | 内容 |
| `amount` | 金額 |
| `payee` | 支払先 |
| `category` | カテゴリ |

---

## 6.3 備品購入申請

`request_type.code = equipment_purchase`

```json
{
  "item_name": "外付けモニター",
  "quantity": 1,
  "reason": "作業効率向上のため",
  "preferred_vendor": "Amazon",
  "estimated_amount": 25000,
  "desired_delivery_date": "2026-08-10",
  "remarks": ""
}
```

### 必須項目

| キー | 表示名 |
|---|---|
| `item_name` | 品名 |
| `quantity` | 数量 |
| `reason` | 購入理由 |
| `estimated_amount` | 概算金額 |

---

## 7. ステータス遷移

許可するステータス遷移は以下です。

| 現在のステータス | 操作 | 次のステータス |
|---|---|---|
| `pending_first_approval` | 担当者①が承認 | `pending_second_approval` または `completed` |
| `pending_first_approval` | 担当者①が差し戻し | `returned` |
| `pending_second_approval` | 担当者②が承認 | `completed` |
| `pending_second_approval` | 担当者②が差し戻し | `returned` |
| `returned` | 申請者が再申請 | `pending_first_approval` |
| `completed` | なし | 変更不可 |

### 7.1 担当者②がいない場合

担当者①が承認した時点で `completed` になります。

### 7.2 差し戻し後の再申請

差し戻し後に申請者が再申請すると、必ず担当者①から再スタートします。

---

## 8. 申請番号の設計

申請番号は、画面上で人間が識別しやすい形式にします。

形式:

```text
REQ-YYYYMM-0001
```

例:

```text
REQ-202607-0001
REQ-202607-0002
```

DBでは `request_number` をユニークにします。

連番の発行処理は、Rails側のサービスクラスで実装します。

---

## 9. 権限判定に使う主な情報

| 判定内容 | 使用する情報 |
|---|---|
| 自分の申請か | `workflow_requests.applicant_id` |
| 自分が現在の承認者か | `workflow_requests.current_approver_id` |
| 管理者か | `users` と `roles` の関連 |
| 承認者ロールを持っているか | `users` と `roles` の関連 |
| 自己承認でないか | `applicant_id != current_approver_id` |

---

## 10. 検索・絞り込みへの対応

申請一覧画面では、以下の条件で検索・絞り込みを行います。

| 検索条件 | 対応するカラム |
|---|---|
| 申請種類 | `workflow_requests.request_type_id` |
| ステータス | `workflow_requests.status` |
| 申請者名 | `users.name` |
| 申請日 | `workflow_requests.submitted_at` |
| 最終更新日 | `workflow_requests.updated_at` |

申請者名で検索する場合は、`workflow_requests` と `users` を JOIN します。

---

## 11. マイグレーション作成順

実装時は、以下の順でマイグレーションを作成します。

1. `users`
2. `roles`
3. `user_roles`
4. `request_types`
5. `approval_steps`
6. `workflow_requests`
7. `workflow_events`

---

## 12. 初期データ

`db/seeds.rb` で、最低限以下を作成します。

### 12.1 ロール

- `applicant`
- `approver`
- `admin`

### 12.2 申請種類

- `business_trip` / 出張申請
- `expense` / 経費申請
- `equipment_purchase` / 備品購入申請

### 12.3 初期管理者

開発用に、初期管理者ユーザーを1名作成します。

例:

```text
name: 管理者
email: admin@example.com
password: password
roles: admin, applicant, approver
```

本番運用時は、初期パスワードを必ず変更します。

---

## 13. 今後追加しやすい機能

| 今後の機能 | 追加方針 |
|---|---|
| ファイル添付 | `attachments` テーブルを追加 |
| 下書き保存 | `workflow_requests.status` に `draft` を追加 |
| 取り下げ | `workflow_requests.status` に `withdrawn` を追加 |
| 申請項目の管理画面編集 | `request_types` に `form_schema` を追加 |
| 部署別承認ルート | `departments` と承認ルート条件テーブルを追加 |
| メール通知 | `notifications` または `notification_logs` テーブルを追加 |
| 承認期限 | `workflow_requests` または `approval_steps` に期限情報を追加 |

---

## 14. 初期リリースのDB構成まとめ

初期リリースでは、以下の7テーブルで実装します。

```text
users
roles
user_roles
request_types
approval_steps
workflow_requests
workflow_events
```

この構成により、以下の機能を実現します。

- ログイン
- ユーザー管理
- 複数ロール管理
- 申請種類管理
- 申請種類ごとの承認担当者設定
- 申請作成
- 承認
- 差し戻し
- 再申請
- 完了
- 履歴管理
- 申請一覧検索
- 管理者による全申請閲覧