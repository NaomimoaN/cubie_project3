# Cubie - 教育管理プラットフォーム

[English](README.md) | [日本語](#)

---

教師、生徒、保護者が連携できる包括的な教育管理システム。リアルタムチャット、宿題管理、成績分析、出欠管理などの機能を備えています。

## 🎯 主な機能

- **ユーザー役割**: 教師、生徒、保護者、管理者
- **リアルタムチャット**: Socket.IOを使用した瞬時メッセージング（グループチャット対応）
- **宿題管理**: 宿題の作成、配信、提出物追跡
- **出欠管理**: デジタル出欠記録と分析
- **成績分析**: 生徒の成績・学習進度の包括的な分析（保護者・教師向け）
- **AI機能**: Google Gemini APIを使用した問題の自動生成
- **ファイル管理**: AWS S3を使用した安全なファイルアップロード・ダウンロード
- **カレンダー機能**: 行事や連絡の予定管理
- **通知システム**: 重要なお知らせのリアルタイム通知
- **バッジシステム**: 生徒の達成度を表すバッジ・報酬システム

## 📋 技術スタック

### フロントエンド

- **フレームワーク**: React 18+ × Vite
- **状態管理**: React Context API
- **UIコンポーネント**: Material-UI (MUI)
- **スタイリング**: Tailwind CSS、Emotion
- **リアルタイム通信**: Socket.IO client
- **カレンダー**: FullCalendar v6
- **PDF ビューワー**: pdfjs-dist

### バックエンド

- **実行環境**: Node.js
- **フレームワーク**: Express.js
- **データベース**: MongoDB × Mongoose ODM
- **認証**: JWT（JSON Web トークン）
- **ファイル保存**: AWS S3
- **リアルタイム通信**: Socket.IO
- **AI API**: Google Gemini API

### チャットサーバー

- **フレームワーク**: Node.js + Express
- **リアルタイム通信**: Socket.IO
- **データベース**: MongoDB

## 🚀 セットアップ方法

### 必要な環境

- Node.js v16以上
- npm または yarn
- MongoDB Atlasアカウント（またはローカルMongoDB）
- AWS S3アカウント
- Google Gemini APIキー（AI機能を使用する場合）

### インストール

1. **リポジトリをクローン**

```bash
git clone https://github.com/yourname/cubie_project3.git
cd cubie_project3
```

2. **依存パッケージをインストール**

```bash
npm install
```

workspaceの設定により、client、server、chat-serverすべての依存パッケージが自動的にインストールされます。

### 環境変数の設定

各サービスの`.env`ファイルを作成してください。

#### サーバー設定（`/server/.env`）

```env
# データベース
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/cubie

# サーバー設定
PORT=5001
NODE_ENV=development
CLIENT_ORIGIN_URL=http://localhost:5174

# JWT設定
JWT_SECRET=your_jwt_secret_key_here
JWT_COOKIE_EXPIRE_DAYS=1
JWT_TOKEN_EXPIRES_IN=1d

# セッション設定
SESSION_SECRET=your_session_secret_key_here

# AWS S3設定
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_REGION=ca-central-1
S3_BUCKET_NAME=your_bucket_name

# Google Gemini AI
GEMINI_API_KEY=your_gemini_api_key

# アプリケーション設定
APP_SERVICES_APP_ID=your_app_id
```

#### チャットサーバー設定（`/chat-server/.env`）

```env
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/cubie
PORT=5051
NODE_ENV=development
```

#### クライアント設定（`/client/.env`）

```env
VITE_API_BASE_URL=http://localhost:5001
VITE_CHAT_SERVER_URL=http://localhost:5051
VITE_APP_SERVICES_APP_ID=your_app_id
```

### アプリケーションの起動

#### 開発環境

```bash
npm run dev
```

以下の3つのサービスが同時に起動します：

- フロントエンド: http://localhost:5173 (または5174)
- バックエンド API: http://localhost:5001
- チャットサーバー: http://localhost:5051

#### 本番用ビルド

```bash
npm run build
```

## 📁 ディレクトリ構成

```
Cubie/
├── client/                # フロントエンド（React）
│   ├── src/
│   │   ├── components/    # 再利用可能なUIコンポーネント
│   │   ├── pages/         # ページレベルのコンポーネント
│   │   ├── services/      # API通信処理
│   │   ├── context/       # グローバル状態管理
│   │   ├── hooks/         # カスタムReactフック
│   │   └── assets/        # 画像・フォント・アイコン
│   ├── public/            # 静的ファイル
│   └── vite.config.js     # Viteの設定
│
├── server/                # バックエンド（Express.js）
│   ├── controllers/       # リクエストハンドラー
│   ├── models/           # MongoDBスキーマ
│   ├── routes/           # APIエンドポイント
│   ├── middleware/       # カスタムミドルウェア
│   ├── services/         # ビジネスロジック（S3など）
│   ├── config/           # データベース設定
│   └── utils/            # ユーティリティ関数
│
└── chat-server/          # チャットサーバー
    ├── controllers/      # チャット処理ロジック
    ├── models/          # チャットスキーマ
    ├── services/        # Socket.IO設定
    └── routes/          # チャトエンドポイント
```

## 🔐 セキュリティ機能

- **JWT認証**: トークンベースの安全な認証
- **CORS保護**: クロスオリジンリソース共有の設定
- **CSRF保護**: クロスサイトリクエストフォージェリ対策用トークン
- **AWS S3署名付きURL**: 一時的で安全なファイルアクセスリンク
- **プライベートファイル保存**: S3におけるプライベートACL設定
- **パスワードハッシング**: bcryptを使用した安全なパスワード保存

## 🧪 テスト

```bash
# テスト実行（実装時）
npm test
```

## 📚 API ドキュメント

### 認証エンドポイント

- `POST /api/auth/login` - ユーザーログイン
- `POST /api/auth/admin/login` - 管理者ログイン
- `GET /api/auth/logout` - ログアウト
- `GET /api/auth/profile` - 現在のユーザー情報取得

### 宿題エンドポイント

- `POST /api/homework` - 宿題作成
- `GET /api/homework` - 宿題一覧取得
- `PUT /api/homework/:id` - 宿題更新
- `DELETE /api/homework/:id` - 宿題削除

### コンテンツエンドポイント

- `POST /api/contents` - ファイルアップロード
- `GET /api/contents` - コンテンツ一覧取得
- `DELETE /api/contents/:id` - ファイル削除

### チャットエンドポイント

- Socket.IOを使用したリアルタイムメッセージング
- グループ作成・管理
- メッセージ履歴取得

詳細なAPI仕様については、各ルートファイルを参照してください。

## 🤝 貢献

改全案提案や機能追加のプルリクエストを歓迎します。

## 📝 ライセンス

ISC ライセンス

## 👥 サポート

問題や質問がある場合は、GitHubのissueを作成してください。

## 🔄 CORS設定

アプリケーションはCORSに対応しています。サーバーの`.env`ファイルの`CLIENT_ORIGIN_URL`をフロントエンドのURLに合わせて設定してください。

```
CLIENT_ORIGIN_URL=http://localhost:5174
```

## ⚠️ 重要な注意事項

### AWS S3の設定が必須

ファイルのアップロード・ダウンロード機能を使用する場合、AWS S3の認証情報が必要です。バケットを作成し、サーバーの`.env`ファイルに認証情報を設定してください。

### MongoDBの接続確認

MongoDBへの接続には、`.env`ファイルの`MONGO_URI`が正しく設定されていることを確認してください。

### ポート番号の確認

5001、5051、5173/5174ポートが使用可能であることを確認してください。

## 🐛 トラブルシューティング

### CORSエラーが発生する

サーバー`.env`の`CLIENT_ORIGIN_URL`がフロントエンドのURL（ポート番号含む）に一致していることを確認してください。

### ポートがすでに使用されている

ポートが既に使用されている場合、以下のコマンドで強制終了してください：

```bash
# macOS/Linuxで5001ポートを解放
lsof -ti:5001 | xargs kill -9
```

### MongoDBへの接続に失敗する

- MongoDBのURIが正しいことを確認してください
- MongoDB Atlasの場合、IPアドレスがホワイトリストに登録されているか確認してください
- URIのデータベース名が正しいか確認してください

---

**教育機関向けに ❤️ で開発されました**

### 著作権と利用について

本アプリの著作権は Cubie 制作メンバーに帰属します。Cubie 制作メンバーの事前の書面による許諾なく、本ソフトウェアの全部または一部を複製、配布、改変、利用することを禁止します。

無断利用の法的結果について: 本ソフトウェアを無断で使用、複製、配布、改変した場合、著作権法違反として以下の法的措置の対象となる可能性があります:

民事上の損害賠償請求
使用差し止め請求
刑事告訴（著作権法違反）
本ソフトウェアの利用を希望される場合は、必ず Cubie 制作メンバーまでご連絡ください。
