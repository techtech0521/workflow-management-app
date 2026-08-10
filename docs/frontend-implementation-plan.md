# フロントエンド側 実装手順書

## 1. このドキュメントの目的

このドキュメントは、ワークフロー管理アプリのフロントエンド実装手順をまとめたものです。

バックエンドは Ruby on Rails API、フロントエンドは React + TypeScript + Vite を想定します。

この手順書では、以下を扱います。

- React + TypeScript + Vite の初期セットアップ
- 画面ルーティング
- API通信
- 認証状態管理
- 申請一覧画面
- 申請作成画面
- 申請詳細画面
- 承認・差し戻し画面
- 再申請編集画面
- 管理画面
- スマートフォン向け簡易表示
- 実装順序

---

## 2. 前提

## 2.1 技術構成

| 領域 | 技術 |
|---|---|
| フレームワーク | React |
| 言語 | TypeScript |
| ビルドツール | Vite |
| ルーティング | React Router |
| API通信 | fetch または axios |
| フォーム管理 | React Hook Form |
| バリデーション | Zod |
| スタイル | CSS Modules または Tailwind CSS |

スタイルについては、最初は Tailwind CSS を使うと画面を組みやすいです。

---

## 3. フロントエンドの役割

フロントエンドは、以下を担当します。

- ユーザーが操作する画面の表示
- 入力フォームの表示と入力チェック
- Rails APIへのリクエスト送信
- APIレスポンスの表示
- ログイン状態に応じた画面制御
- 権限に応じたボタン表示制御
- スマートフォンでも使いやすい簡易表示

重要な業務ロジックは、Rails側に置きます。

たとえば、以下はフロントエンドだけで判断せず、必ずRails側でもチェックします。

- 承認できるか
- 差し戻しできるか
- 再申請できるか
- 管理者権限があるか
- 自己承認ではないか

---

## 4. 推奨ディレクトリ構成

```text
frontend/
  src/
    api/
      client.ts
      authApi.ts
      requestTypesApi.ts
      workflowRequestsApi.ts
      adminUsersApi.ts
      adminRequestTypesApi.ts

    components/
      common/
        Button.tsx
        Input.tsx
        Select.tsx
        Textarea.tsx
        ErrorMessage.tsx
        Loading.tsx
      layout/
        AppLayout.tsx
        Header.tsx
        Sidebar.tsx
      requests/
        RequestStatusBadge.tsx
        RequestSearchForm.tsx
        RequestListTable.tsx
        RequestContentView.tsx
        WorkflowEventList.tsx

    contexts/
      AuthContext.tsx

    hooks/
      useAuth.ts
      useRequireAuth.ts
      useRequestPermissions.ts

    pages/
      LoginPage.tsx
      RequestListPage.tsx
      RequestCreatePage.tsx
      RequestDetailPage.tsx
      RequestReviewPage.tsx
      RequestResubmitPage.tsx
      AdminPage.tsx
      AdminUsersPage.tsx
      AdminRequestTypesPage.tsx

    routes/
      AppRoutes.tsx
      ProtectedRoute.tsx
      AdminRoute.tsx

    schemas/
      businessTripSchema.ts
      expenseSchema.ts
      equipmentPurchaseSchema.ts

    types/
      auth.ts
      requestType.ts
      workflowRequest.ts
      workflowEvent.ts
      user.ts

    utils/
      formatDate.ts
      statusLabel.ts

    App.tsx
    main.tsx
```

---

## 5. 環境変数

フロントエンドでは、Rails APIのURLを環境変数で管理します。

`.env.example`

```text
VITE_API_BASE_URL=http://localhost:3000/api/v1
```

開発環境では、以下のような `.env` を作成します。

```text
VITE_API_BASE_URL=http://localhost:3000/api/v1
```

本番環境では、デプロイ先のRails API URLに変更します。

---

## 6. APIクライアント

`src/api/client.ts` に共通のAPIクライアントを作ります。

役割:

- APIのベースURLをまとめる
- `credentials: "include"` を指定してCookie認証に対応する
- JSONのパースを共通化する
- エラー処理を共通化する

概念例:

```ts
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL;

export async function apiClient<T>(
  path: string,
  options: RequestInit = {}
): Promise<T> {
  const response = await fetch(`${API_BASE_URL}${path}`, {
    ...options,
    credentials: "include",
    headers: {
      "Content-Type": "application/json",
      ...(options.headers || {}),
    },
  });

  const data = await response.json().catch(() => null);

  if (!response.ok) {
    throw data;
  }

  return data as T;
}
```

---

## 7. 型定義

APIレスポンスに合わせて、TypeScriptの型を定義します。

## 7.1 User

```ts
export type RoleName = "applicant" | "approver" | "admin";

export type User = {
  id: number;
  name: string;
  email: string;
  roles: RoleName[];
  active?: boolean;
};
```

## 7.2 RequestType

```ts
export type RequestTypeCode =
  | "business_trip"
  | "expense"
  | "equipment_purchase";

export type RequestType = {
  id: number;
  code: RequestTypeCode;
  name: string;
};
```

## 7.3 WorkflowRequest

```ts
export type WorkflowStatus =
  | "pending_first_approval"
  | "pending_second_approval"
  | "returned"
  | "completed";

export type WorkflowRequestSummary = {
  id: number;
  request_number: string;
  request_type: {
    id: number;
    code: string;
    name: string;
  };
  applicant: {
    id: number;
    name: string;
  };
  status: WorkflowStatus;
  status_label: string;
  current_approver: {
    id: number;
    name: string;
  } | null;
  submitted_at: string;
  updated_at: string;
};

export type WorkflowRequestDetail = WorkflowRequestSummary & {
  current_step_order: number | null;
  content: Record<string, unknown>;
  completed_at: string | null;
  created_at: string;
};
```

---

## 8. ルーティング設計

React Routerで以下のルートを作成します。

| パス | 画面 | 認証 |
|---|---|---|
| `/login` | ログイン画面 | 不要 |
| `/requests` | 申請一覧画面 | 必要 |
| `/requests/new` | 申請作成画面 | 必要 |
| `/requests/:id` | 申請詳細画面 | 必要 |
| `/requests/:id/review` | 承認対応画面 | 必要 |
| `/requests/:id/edit` | 再申請編集画面 | 必要 |
| `/admin` | 管理画面 | 管理者のみ |
| `/admin/users` | ユーザー管理画面 | 管理者のみ |
| `/admin/request-types` | 申請種類・担当者設定画面 | 管理者のみ |

---

## 9. 認証状態管理

`AuthContext` を作成し、ログイン状態をアプリ全体で共有します。

保持する情報:

- `user`
- `loading`
- `login`
- `logout`
- `refreshUser`
- `isAdmin`
- `hasRole`

画面リロード時は、`GET /api/v1/auth/me` を呼び出してログイン状態を復元します。

---

## 10. 画面別実装内容

## 10.1 ログイン画面

パス:

```text
/login
```

機能:

- メールアドレス入力
- パスワード入力
- ログインAPI呼び出し
- ログイン失敗時のエラー表示
- ログイン成功後に `/requests` へ遷移

初期リリースでは、以下は実装しません。

- ユーザー新規登録
- パスワード再発行
- Googleログイン

---

## 10.2 申請一覧画面

パス:

```text
/requests
```

機能:

- 申請一覧表示
- 検索・絞り込み
- ページネーション
- 申請詳細画面への遷移
- 新規申請画面への遷移

検索条件:

- 申請種類
- ステータス
- 申請者名
- 申請日
- 最終更新日

表示列:

- 申請番号
- 申請種類
- 申請者
- ステータス
- 現在の担当者
- 申請日
- 最終更新日

スマートフォンでは、表ではなくカード形式で表示してもよいです。

---

## 10.3 申請作成画面

パス:

```text
/requests/new
```

機能:

- 申請種類選択
- 申請種類に応じたフォーム表示
- 入力チェック
- 申請作成API呼び出し
- 作成成功後に申請詳細画面へ遷移

申請種類:

- 出張申請
- 経費申請
- 備品購入申請

### 出張申請フォーム

項目:

- 出張先
- 目的
- 開始日
- 終了日
- 交通手段
- 概算費用
- 備考

### 経費申請フォーム

項目:

- 利用日
- 内容
- 金額
- 支払先
- カテゴリ
- 備考

### 備品購入申請フォーム

項目:

- 品名
- 数量
- 購入理由
- 希望購入先
- 概算金額
- 希望納期
- 備考

---

## 10.4 申請詳細画面

パス:

```text
/requests/:id
```

機能:

- 申請基本情報の表示
- 申請内容の表示
- ステータス表示
- 現在の担当者表示
- 履歴表示
- 権限に応じた操作ボタン表示

表示する操作ボタン:

| 条件 | ボタン |
|---|---|
| `can_approve: true` | 承認対応へ |
| `can_return: true` | 承認対応へ |
| `can_resubmit: true` | 修正して再申請 |
| 完了済み | 操作なし |

---

## 10.5 承認対応画面

パス:

```text
/requests/:id/review
```

機能:

- 申請内容の確認
- コメント入力
- 承認ボタン
- 差し戻しボタン
- 差し戻し時コメント必須チェック

API:

- 承認: `POST /api/v1/workflow_requests/:id/approve`
- 差し戻し: `POST /api/v1/workflow_requests/:id/return`

処理後は申請詳細画面に戻ります。

---

## 10.6 再申請編集画面

パス:

```text
/requests/:id/edit
```

機能:

- 差し戻しされた申請内容の再編集
- 再申請コメント入力
- 再申請API呼び出し
- 再申請後に申請詳細画面へ遷移

API:

```text
PATCH /api/v1/workflow_requests/:id/resubmit
```

初期リリースでは、下書き保存・取り下げは実装しません。

---

## 10.7 管理画面

パス:

```text
/admin
```

機能:

- ユーザー管理画面へのリンク
- 申請種類・担当者設定画面へのリンク

管理者のみアクセス可能です。

---

## 10.8 ユーザー管理画面

パス:

```text
/admin/users
```

機能:

- ユーザー一覧表示
- ユーザー作成
- ユーザー編集
- 有効・無効切り替え
- ロール設定

管理項目:

- 名前
- メールアドレス
- 初期パスワード
- ロール
- 有効・無効

---

## 10.9 申請種類・担当者設定画面

パス:

```text
/admin/request-types
```

機能:

- 申請種類一覧表示
- 担当者①設定
- 担当者②設定
- 1段階承認・2段階承認の切り替え

担当者②を未設定にした場合、担当者①の承認で完了します。

---

## 11. バリデーション方針

入力チェックはフロントエンドでも行いますが、最終的なチェックはRails側で行います。

フロントエンドのチェックは、ユーザーに早くエラーを伝えるためのものです。

## 11.1 出張申請

必須:

- 出張先
- 目的
- 開始日
- 終了日
- 交通手段
- 概算費用

## 11.2 経費申請

必須:

- 利用日
- 内容
- 金額
- 支払先
- カテゴリ

## 11.3 備品購入申請

必須:

- 品名
- 数量
- 購入理由
- 概算金額

## 11.4 差し戻し

必須:

- コメント

---

## 12. エラー表示方針

APIエラーは、画面上で分かりやすく表示します。

| エラー | 表示例 |
|---|---|
| 未ログイン | ログインしてください |
| 権限なし | この操作を行う権限がありません |
| 入力エラー | 入力内容を確認してください |
| ステータス不整合 | 現在の状態ではこの操作はできません |
| 通信エラー | 通信に失敗しました。時間をおいて再度お試しください |

フォーム入力エラーは、各入力欄の近くに表示します。

---

## 13. レスポンシブ対応

依頼書では、スマートフォンでの利用は簡易表示で可とされています。

初期リリースでは、以下の対応を行います。

- 一覧画面はスマートフォンではカード表示にする
- 入力フォームは1カラム表示にする
- 承認・差し戻しボタンを押しやすいサイズにする
- 横スクロールが必要な表を避ける
- 管理画面は最低限閲覧・操作できる程度にする

---

## 14. 実装順序

フロントエンドは、以下の順番で実装します。

## Step 1. Vite + React + TypeScript の初期セットアップ

作成するもの:

- Viteプロジェクト
- TypeScript設定
- ESLint / Prettier
- Tailwind CSS または CSS Modules

## Step 2. ルーティング作成

作成するもの:

- `AppRoutes.tsx`
- `ProtectedRoute.tsx`
- `AdminRoute.tsx`

この段階では、各ページは仮の表示で構いません。

## Step 3. APIクライアント作成

作成するもの:

- `api/client.ts`
- 共通エラー処理
- 環境変数設定

## Step 4. 認証機能作成

作成するもの:

- `AuthContext`
- `LoginPage`
- `logout`
- `GET /auth/me` によるログイン状態復元

## Step 5. 申請種類取得

作成するもの:

- `requestTypesApi.ts`
- 申請作成画面の申請種類選択

## Step 6. 申請一覧画面

作成するもの:

- `RequestListPage`
- `RequestSearchForm`
- `RequestListTable`
- ページネーション

## Step 7. 申請作成画面

作成するもの:

- `RequestCreatePage`
- 出張申請フォーム
- 経費申請フォーム
- 備品購入申請フォーム
- 入力バリデーション

## Step 8. 申請詳細画面

作成するもの:

- `RequestDetailPage`
- `RequestContentView`
- `WorkflowEventList`
- 権限に応じたボタン表示

## Step 9. 承認対応画面

作成するもの:

- `RequestReviewPage`
- 承認API呼び出し
- 差し戻しAPI呼び出し
- 差し戻しコメント必須チェック

## Step 10. 再申請編集画面

作成するもの:

- `RequestResubmitPage`
- 既存申請内容のフォーム反映
- 再申請API呼び出し

## Step 11. 管理画面

作成するもの:

- `AdminPage`
- `AdminUsersPage`
- `AdminRequestTypesPage`

## Step 12. レスポンシブ調整

作成するもの:

- スマートフォン用の一覧カード表示
- フォームの1カラム化
- ボタンサイズ調整
- 余白調整

---

## 15. Codexに依頼する場合のタスク分割

Codexには、以下のように小さく依頼します。

### Task 1

```text
frontend ディレクトリに React + TypeScript + Vite の初期構成を作成してください。
この段階では画面実装は行わず、起動確認できるところまでにしてください。
```

### Task 2

```text
React Routerを導入し、ログイン画面、申請一覧画面、申請作成画面、申請詳細画面、管理画面へのルーティングを作成してください。
各画面は仮コンポーネントで構いません。
```

### Task 3

```text
APIクライアントを作成してください。
VITE_API_BASE_URLを利用し、Cookie認証に対応するため credentials: "include" を設定してください。
共通エラー処理も用意してください。
```

### Task 4

```text
認証機能を実装してください。
ログイン、ログアウト、ログイン中ユーザー取得、AuthContext、ProtectedRouteを作成してください。
```

### Task 5

```text
申請一覧画面を実装してください。
申請種類、ステータス、申請者名、申請日、最終更新日で検索できるようにしてください。
```

### Task 6

```text
申請作成画面を実装してください。
出張申請、経費申請、備品購入申請のフォームを申請種類に応じて切り替え、申請作成APIに送信してください。
```

### Task 7

```text
申請詳細画面を実装してください。
申請内容、ステータス、現在の担当者、履歴を表示し、APIから返される permissions に応じて操作ボタンを表示してください。
```

### Task 8

```text
承認対応画面と再申請編集画面を実装してください。
承認時コメントは任意、差し戻し時コメントは必須、再申請後は担当者①から再スタートする仕様に合わせてください。
```

### Task 9

```text
管理画面を実装してください。
ユーザー管理と申請種類ごとの担当者①・担当者②設定を行えるようにしてください。
```

---

## 16. 初期リリースでやらないこと

以下は、初期リリースでは実装しません。

- ファイル添付
- 下書き保存
- 申請の取り下げ
- メール通知
- Googleログイン
- パスワード再発行
- 管理画面から申請項目を自由に増減する機能
- 部署別承認ルート

---

## 17. 完了条件

フロントエンド実装の初期リリース完了条件は以下です。

- ログインできる
- ログアウトできる
- 申請一覧を表示できる
- 検索・絞り込みができる
- 出張申請を作成できる
- 経費申請を作成できる
- 備品購入申請を作成できる
- 申請詳細を表示できる
- 履歴を表示できる
- 承認できる
- 差し戻しできる
- 差し戻しコメントが必須になっている
- 再申請できる
- 管理者がユーザー管理できる
- 管理者が担当者設定できる
- スマートフォン幅でも主要操作ができる