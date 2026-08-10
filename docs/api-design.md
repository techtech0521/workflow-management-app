# API設計書

## 1. このドキュメントの目的

このドキュメントは、ワークフロー管理アプリの初期リリースにおけるAPI設計をまとめたものです。

バックエンドは Ruby on Rails、フロントエンドは React + TypeScript + Vite を想定します。

初期リリースでは、以下の機能をAPIで提供します。

- ログイン
- ログアウト
- ログイン中ユーザー情報取得
- 申請種類一覧取得
- 申請作成
- 申請一覧取得
- 申請詳細取得
- 承認
- 差し戻し
- 再申請
- ユーザー管理
- 申請種類ごとの担当者設定

---

## 2. API設計の前提

### 2.1 ベースURL

```text
/api/v1
```

### 2.2 認証方式

初期リリースでは、メールアドレスとパスワードによるログインを採用します。

ログイン後は、Rails側のセッションCookie、またはHttpOnly Cookieを使って認証状態を管理する想定です。

フロントエンド側の `localStorage` に認証トークンを保存する方式は、初期設計では採用しません。

### 2.3 レスポンス形式

APIレスポンスはJSON形式とします。

```http
Content-Type: application/json
```

### 2.4 日時形式

日時はISO 8601形式で返します。

```text
2026-07-17T10:00:00+09:00
```

---

## 3. API一覧

| 分類 | メソッド | パス | 内容 |
|---|---|---|---|
| 認証 | POST | `/api/v1/auth/login` | ログイン |
| 認証 | GET | `/api/v1/auth/me` | ログイン中ユーザー取得 |
| 認証 | DELETE | `/api/v1/auth/logout` | ログアウト |
| 申請種類 | GET | `/api/v1/request_types` | 申請種類一覧取得 |
| 申請 | GET | `/api/v1/workflow_requests` | 申請一覧取得 |
| 申請 | GET | `/api/v1/workflow_requests/:id` | 申請詳細取得 |
| 申請 | POST | `/api/v1/workflow_requests` | 申請作成 |
| 申請 | PATCH | `/api/v1/workflow_requests/:id/resubmit` | 再申請 |
| 承認 | POST | `/api/v1/workflow_requests/:id/approve` | 承認 |
| 承認 | POST | `/api/v1/workflow_requests/:id/return` | 差し戻し |
| 管理 | GET | `/api/v1/admin/users` | ユーザー一覧取得 |
| 管理 | POST | `/api/v1/admin/users` | ユーザー作成 |
| 管理 | PATCH | `/api/v1/admin/users/:id` | ユーザー更新 |
| 管理 | GET | `/api/v1/admin/request_types` | 申請種類・担当者設定一覧 |
| 管理 | PUT | `/api/v1/admin/request_types/:id/approval_steps` | 担当者設定更新 |

---

## 4. 認証API

## 4.1 ログイン

```http
POST /api/v1/auth/login
```

### Request

```json
{
  "email": "admin@example.com",
  "password": "password"
}
```

### Response: 200 OK

```json
{
  "user": {
    "id": 1,
    "name": "管理者",
    "email": "admin@example.com",
    "roles": ["admin", "applicant", "approver"]
  }
}
```

### エラー例

```json
{
  "error": {
    "code": "invalid_email_or_password",
    "message": "メールアドレスまたはパスワードが正しくありません"
  }
}
```

---

## 4.2 ログイン中ユーザー取得

```http
GET /api/v1/auth/me
```

### Response: 200 OK

```json
{
  "user": {
    "id": 1,
    "name": "管理者",
    "email": "admin@example.com",
    "roles": ["admin", "applicant", "approver"]
  }
}
```

### 用途

フロントエンドで画面を再読み込みしたときに、ログイン状態を復元するために使用します。

---

## 4.3 ログアウト

```http
DELETE /api/v1/auth/logout
```

### Response: 200 OK

```json
{
  "message": "Logged out"
}
```

---

## 5. 申請種類API

## 5.1 申請種類一覧取得

```http
GET /api/v1/request_types
```

### Response: 200 OK

```json
{
  "request_types": [
    {
      "id": 1,
      "code": "business_trip",
      "name": "出張申請"
    },
    {
      "id": 2,
      "code": "expense",
      "name": "経費申請"
    },
    {
      "id": 3,
      "code": "equipment_purchase",
      "name": "備品購入申請"
    }
  ]
}
```

### 用途

申請作成画面で、申請種類の選択肢として使用します。

---

## 6. 申請API

## 6.1 申請一覧取得

```http
GET /api/v1/workflow_requests
```

### Query Parameters

| パラメータ | 内容 | 例 |
|---|---|---|
| `request_type_id` | 申請種類ID | `1` |
| `status` | ステータス | `returned` |
| `applicant_name` | 申請者名 | `山田` |
| `submitted_from` | 申請日From | `2026-07-01` |
| `submitted_to` | 申請日To | `2026-07-31` |
| `updated_from` | 最終更新日From | `2026-07-01` |
| `updated_to` | 最終更新日To | `2026-07-31` |
| `page` | ページ番号 | `1` |
| `per_page` | 1ページあたり件数 | `20` |

### Request例

```http
GET /api/v1/workflow_requests?status=returned&applicant_name=山田&page=1
```

### Response: 200 OK

```json
{
  "workflow_requests": [
    {
      "id": 1,
      "request_number": "REQ-202607-0001",
      "request_type": {
        "id": 1,
        "name": "出張申請",
        "code": "business_trip"
      },
      "applicant": {
        "id": 3,
        "name": "山田 太郎"
      },
      "status": "pending_first_approval",
      "status_label": "承認待ち：担当者①",
      "current_approver": {
        "id": 5,
        "name": "佐藤 花子"
      },
      "submitted_at": "2026-07-17T10:00:00+09:00",
      "updated_at": "2026-07-17T10:00:00+09:00"
    }
  ],
  "pagination": {
    "current_page": 1,
    "total_pages": 3,
    "total_count": 25
  }
}
```

### 権限ルール

| ユーザー種別 | 取得できる申請 |
|---|---|
| 申請者 | 自分が作成した申請 |
| 承認者 | 自分が作成した申請 + 自分が現在担当している申請 |
| 管理者 | 全申請 |

---

## 6.2 申請詳細取得

```http
GET /api/v1/workflow_requests/:id
```

### Response: 200 OK

```json
{
  "workflow_request": {
    "id": 1,
    "request_number": "REQ-202607-0001",
    "request_type": {
      "id": 1,
      "name": "出張申請",
      "code": "business_trip"
    },
    "applicant": {
      "id": 3,
      "name": "山田 太郎"
    },
    "status": "pending_first_approval",
    "status_label": "承認待ち：担当者①",
    "current_step_order": 1,
    "current_approver": {
      "id": 5,
      "name": "佐藤 花子"
    },
    "content": {
      "destination": "大阪支社",
      "purpose": "顧客打ち合わせ",
      "start_date": "2026-08-01",
      "end_date": "2026-08-02",
      "transportation": "新幹線",
      "estimated_cost": 30000,
      "remarks": "宿泊あり"
    },
    "submitted_at": "2026-07-17T10:00:00+09:00",
    "completed_at": null,
    "created_at": "2026-07-17T10:00:00+09:00",
    "updated_at": "2026-07-17T10:00:00+09:00"
  },
  "events": [
    {
      "id": 1,
      "action": "submitted",
      "action_label": "申請",
      "actor": {
        "id": 3,
        "name": "山田 太郎"
      },
      "from_status": null,
      "to_status": "pending_first_approval",
      "comment": null,
      "created_at": "2026-07-17T10:00:00+09:00"
    }
  ],
  "permissions": {
    "can_approve": true,
    "can_return": true,
    "can_resubmit": false,
    "can_edit": false
  }
}
```

### permissions の目的

`permissions` を返すことで、React側で表示するボタンを制御しやすくします。

例:

- `can_approve: true` の場合、承認ボタンを表示
- `can_return: true` の場合、差し戻しボタンを表示
- `can_resubmit: true` の場合、再申請ボタンを表示

---

## 6.3 申請作成

```http
POST /api/v1/workflow_requests
```

### Request: 出張申請

```json
{
  "request_type_code": "business_trip",
  "content": {
    "destination": "大阪支社",
    "purpose": "顧客打ち合わせ",
    "start_date": "2026-08-01",
    "end_date": "2026-08-02",
    "transportation": "新幹線",
    "estimated_cost": 30000,
    "remarks": "宿泊あり"
  }
}
```

### Request: 経費申請

```json
{
  "request_type_code": "expense",
  "content": {
    "used_on": "2026-08-01",
    "description": "書籍購入",
    "amount": 3500,
    "payee": "〇〇書店",
    "category": "書籍",
    "remarks": ""
  }
}
```

### Request: 備品購入申請

```json
{
  "request_type_code": "equipment_purchase",
  "content": {
    "item_name": "外付けモニター",
    "quantity": 1,
    "reason": "作業効率向上のため",
    "preferred_vendor": "Amazon",
    "estimated_amount": 25000,
    "desired_delivery_date": "2026-08-10",
    "remarks": ""
  }
}
```

### Response: 201 Created

```json
{
  "workflow_request": {
    "id": 1,
    "request_number": "REQ-202607-0001",
    "status": "pending_first_approval",
    "status_label": "承認待ち：担当者①"
  }
}
```

### 作成時の処理

1. 申請種類を取得する
2. 申請種類に設定された担当者①を取得する
3. 申請番号を発行する
4. `workflow_requests` を作成する
5. `status` を `pending_first_approval` に設定する
6. `current_approver_id` に担当者①を設定する
7. `workflow_events` に `submitted` を記録する

---

## 6.4 再申請

```http
PATCH /api/v1/workflow_requests/:id/resubmit
```

### Request

```json
{
  "content": {
    "destination": "大阪支社",
    "purpose": "顧客打ち合わせ・見積確認",
    "start_date": "2026-08-01",
    "end_date": "2026-08-02",
    "transportation": "新幹線",
    "estimated_cost": 32000,
    "remarks": "差し戻し内容を反映しました"
  },
  "comment": "概算費用の内訳を修正しました"
}
```

### Response: 200 OK

```json
{
  "workflow_request": {
    "id": 1,
    "request_number": "REQ-202607-0001",
    "status": "pending_first_approval",
    "status_label": "承認待ち：担当者①"
  }
}
```

### 再申請時の処理

1. 対象申請が `returned` であることを確認する
2. 操作ユーザーが申請者本人であることを確認する
3. `content` を更新する
4. `status` を `pending_first_approval` に変更する
5. `current_step_order` を `1` に戻す
6. `current_approver_id` を担当者①に戻す
7. `workflow_events` に `resubmitted` を記録する

---

## 7. 承認API

承認・差し戻しは、通常の更新APIとは分けます。

理由は、単なるデータ更新ではなく、以下を伴う重要な業務操作だからです。

- ステータス変更
- 現在担当者の変更
- 履歴保存
- 権限チェック
- 自己承認の禁止

---

## 7.1 承認

```http
POST /api/v1/workflow_requests/:id/approve
```

### Request

```json
{
  "comment": "確認しました"
}
```

コメントは任意です。

### Response: 200 OK / 担当者②へ進む場合

```json
{
  "workflow_request": {
    "id": 1,
    "request_number": "REQ-202607-0001",
    "status": "pending_second_approval",
    "status_label": "承認待ち：担当者②",
    "current_approver": {
      "id": 6,
      "name": "鈴木 一郎"
    }
  }
}
```

### Response: 200 OK / 完了する場合

```json
{
  "workflow_request": {
    "id": 1,
    "request_number": "REQ-202607-0001",
    "status": "completed",
    "status_label": "完了",
    "current_approver": null,
    "completed_at": "2026-07-17T11:00:00+09:00"
  }
}
```

### 承認時の処理

#### 担当者①が承認した場合

担当者②が設定されている場合:

1. `status` を `pending_second_approval` に変更する
2. `current_step_order` を `2` にする
3. `current_approver_id` を担当者②に変更する
4. `workflow_events` に `approved` を記録する

担当者②が設定されていない場合:

1. `status` を `completed` に変更する
2. `current_step_order` を `null` にする
3. `current_approver_id` を `null` にする
4. `completed_at` を設定する
5. `workflow_events` に `approved` と `completed` を記録する

#### 担当者②が承認した場合

1. `status` を `completed` に変更する
2. `current_step_order` を `null` にする
3. `current_approver_id` を `null` にする
4. `completed_at` を設定する
5. `workflow_events` に `approved` と `completed` を記録する

---

## 7.2 差し戻し

```http
POST /api/v1/workflow_requests/:id/return
```

### Request

```json
{
  "comment": "金額の根拠を備考欄に追記してください"
}
```

差し戻しコメントは必須です。

### Response: 200 OK

```json
{
  "workflow_request": {
    "id": 1,
    "request_number": "REQ-202607-0001",
    "status": "returned",
    "status_label": "差し戻し",
    "current_approver": null
  }
}
```

### 差し戻し時の処理

1. 操作ユーザーが現在の担当者であることを確認する
2. コメントが入力されていることを確認する
3. `status` を `returned` に変更する
4. `current_step_order` を `null` にする
5. `current_approver_id` を `null` にする
6. `workflow_events` に `returned` を記録する

---

## 8. 管理API

管理APIは、すべて管理者のみ実行可能です。

---

## 8.1 ユーザー一覧取得

```http
GET /api/v1/admin/users
```

### Query Parameters

| パラメータ | 内容 | 例 |
|---|---|---|
| `name` | 名前検索 | `山田` |
| `email` | メール検索 | `example.com` |
| `active` | 有効・無効 | `true` |

### Response: 200 OK

```json
{
  "users": [
    {
      "id": 1,
      "name": "管理者",
      "email": "admin@example.com",
      "roles": ["admin", "applicant", "approver"],
      "active": true
    }
  ]
}
```

---

## 8.2 ユーザー作成

```http
POST /api/v1/admin/users
```

### Request

```json
{
  "name": "山田 太郎",
  "email": "yamada@example.com",
  "password": "password123",
  "role_names": ["applicant"]
}
```

### Response: 201 Created

```json
{
  "user": {
    "id": 3,
    "name": "山田 太郎",
    "email": "yamada@example.com",
    "roles": ["applicant"],
    "active": true
  }
}
```

---

## 8.3 ユーザー更新

```http
PATCH /api/v1/admin/users/:id
```

### Request

```json
{
  "name": "山田 太郎",
  "email": "yamada@example.com",
  "role_names": ["applicant", "approver"],
  "active": true
}
```

### Response: 200 OK

```json
{
  "user": {
    "id": 3,
    "name": "山田 太郎",
    "email": "yamada@example.com",
    "roles": ["applicant", "approver"],
    "active": true
  }
}
```

---

## 8.4 申請種類・担当者設定一覧

```http
GET /api/v1/admin/request_types
```

### Response: 200 OK

```json
{
  "request_types": [
    {
      "id": 1,
      "code": "business_trip",
      "name": "出張申請",
      "active": true,
      "approval_steps": [
        {
          "step_order": 1,
          "approver": {
            "id": 5,
            "name": "佐藤 花子"
          }
        },
        {
          "step_order": 2,
          "approver": {
            "id": 6,
            "name": "鈴木 一郎"
          }
        }
      ]
    }
  ]
}
```

---

## 8.5 申請種類ごとの担当者設定更新

```http
PUT /api/v1/admin/request_types/:id/approval_steps
```

### Request: 2段階承認あり

```json
{
  "approval_steps": [
    {
      "step_order": 1,
      "approver_id": 5
    },
    {
      "step_order": 2,
      "approver_id": 6
    }
  ]
}
```

### Request: 1段階承認のみ

```json
{
  "approval_steps": [
    {
      "step_order": 1,
      "approver_id": 5
    }
  ]
}
```

### Response: 200 OK

```json
{
  "request_type": {
    "id": 1,
    "name": "出張申請",
    "approval_steps": [
      {
        "step_order": 1,
        "approver": {
          "id": 5,
          "name": "佐藤 花子"
        }
      },
      {
        "step_order": 2,
        "approver": {
          "id": 6,
          "name": "鈴木 一郎"
        }
      }
    ]
  }
}
```

---

## 9. ステータス遷移ルール

API側では、以下のステータス遷移だけを許可します。

| 現在のステータス | 操作 | 次のステータス |
|---|---|---|
| `pending_first_approval` | 担当者①が承認 | `pending_second_approval` または `completed` |
| `pending_first_approval` | 担当者①が差し戻し | `returned` |
| `pending_second_approval` | 担当者②が承認 | `completed` |
| `pending_second_approval` | 担当者②が差し戻し | `returned` |
| `returned` | 申請者が再申請 | `pending_first_approval` |
| `completed` | なし | 変更不可 |

---

## 10. 権限チェック一覧

| API | 申請者 | 承認者 | 管理者 |
|---|---:|---:|---:|
| `GET /workflow_requests` | ○ | ○ | ○ |
| `POST /workflow_requests` | ○ | ○ | ○ |
| `GET /workflow_requests/:id` | 自分の申請のみ | 担当申請のみ | ○ |
| `PATCH /workflow_requests/:id/resubmit` | 自分の差し戻し申請のみ | 条件付き | 条件付き |
| `POST /workflow_requests/:id/approve` | × | 現在の担当者のみ | 現在の担当者のみ |
| `POST /workflow_requests/:id/return` | × | 現在の担当者のみ | 現在の担当者のみ |
| `GET /admin/users` | × | × | ○ |
| `POST /admin/users` | × | × | ○ |
| `PATCH /admin/users/:id` | × | × | ○ |
| `GET /admin/request_types` | × | × | ○ |
| `PUT /admin/request_types/:id/approval_steps` | × | × | ○ |

管理者であっても、現在の担当者に設定されていない申請を勝手に承認する仕様にはしません。

ただし、管理者は全申請を閲覧できます。

---

## 11. バリデーション

### 11.1 申請作成・再申請

| 申請種類 | 必須項目 |
|---|---|
| 出張申請 | 出張先、目的、開始日、終了日、交通手段、概算費用 |
| 経費申請 | 利用日、内容、金額、支払先、カテゴリ |
| 備品購入申請 | 品名、数量、購入理由、概算金額 |

### 11.2 承認

| 項目 | ルール |
|---|---|
| コメント | 任意 |
| 操作者 | 現在の担当者のみ |
| 自己承認 | 不可 |

### 11.3 差し戻し

| 項目 | ルール |
|---|---|
| コメント | 必須 |
| 操作者 | 現在の担当者のみ |
| 自己差し戻し | 不可 |

---

## 12. エラーレスポンス形式

API全体で、エラー形式は統一します。

### 12.1 入力エラー

```http
422 Unprocessable Entity
```

```json
{
  "error": {
    "code": "validation_error",
    "message": "入力内容に誤りがあります",
    "details": {
      "content.destination": ["出張先を入力してください"],
      "content.estimated_cost": ["概算費用を入力してください"]
    }
  }
}
```

### 12.2 未ログイン

```http
401 Unauthorized
```

```json
{
  "error": {
    "code": "unauthorized",
    "message": "ログインが必要です"
  }
}
```

### 12.3 権限なし

```http
403 Forbidden
```

```json
{
  "error": {
    "code": "forbidden",
    "message": "この操作を行う権限がありません"
  }
}
```

### 12.4 データなし

```http
404 Not Found
```

```json
{
  "error": {
    "code": "not_found",
    "message": "対象のデータが見つかりません"
  }
}
```

### 12.5 ステータス不整合

```http
409 Conflict
```

```json
{
  "error": {
    "code": "invalid_status_transition",
    "message": "現在のステータスではこの操作はできません"
  }
}
```

---

## 13. Railsルーティング案

```ruby
namespace :api do
  namespace :v1 do
    namespace :auth do
      post :login
      get :me
      delete :logout
    end

    resources :request_types, only: [:index]

    resources :workflow_requests, only: [:index, :show, :create] do
      member do
        patch :resubmit
        post :approve
        post :return
      end
    end

    namespace :admin do
      resources :users, only: [:index, :create, :update]

      resources :request_types, only: [:index, :update] do
        member do
          put :approval_steps
        end
      end
    end
  end
end
```

実装時に `return` というアクション名が扱いにくい場合は、Rails側のアクション名だけ `return_request` などにして、APIパスは `/return` のままにします。

---

## 14. API実装順

APIは以下の順番で実装します。

1. 認証API
2. 申請種類一覧API
3. 申請作成API
4. 申請一覧API
5. 申請詳細API
6. 承認API
7. 差し戻しAPI
8. 再申請API
9. 管理API

この順番にすることで、申請作成から承認完了までの流れを段階的に確認できます。