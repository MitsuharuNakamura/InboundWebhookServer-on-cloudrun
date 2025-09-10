# SendGrid Inbound Parse Webhook サーバー

SendGrid Inbound Parse Webhook を受信し、メールの詳細ログ表示、自動転送、キーワードベースのインテリジェントルーティング機能を提供する高機能サーバーです。

## 主な機能

### 高度なメール処理
- **完全メール解析**: ヘッダー、コンテンツ、添付ファイルを含むすべてのメールフィールドを抽出
- **Rawデータ表示**: 適切にセクション分けされた整形済みメールコンテンツ表示
- **バウンスメール処理**: 配信失敗メールを検出し、詳細なエラー情報を処理
- **転送メッセージ検出**: 転送メールコンテンツと件名を識別・抽出
- **MIME件名デコード**: 日本語などのエンコードされた件名を正しくデコード

### インテリジェントメール転送
- **SendGrid自動連携**: SendGrid API経由でメールを自動転送
- **件名ベースルーティング**: キーワードマッチングによる宛先別振り分け
- **多段階件名検出**: 転送メール、バウンスメール、通常メールから件名を解析
- **設定可能なルーティング**: 環境変数によるキーワードと宛先のカスタマイズ

### 包括的ログ機能
- **構造化コンソール出力**: 明確に整理された色分けセクション
- **リアルタイム処理状況**: メール分類とルーティング決定を表示
- **添付ファイル情報**: 転送メール検出を含む詳細な添付ファイル解析
- **JSONデータダンプ**: デバッグ用完全Rawデータエクスポート

## 必要環境
- Node.js 18以上
- メール転送用SendGrid APIキー
- Google Cloud SDK（Cloud Runデプロイ用）

## セットアップ

### 1. 依存関係のインストール
```bash
git clone <リポジトリURL>
cd InboundParseWebhookSever-cloudrun
npm install
```

### 2. 環境変数の設定（ローカル開発用）
サンプル環境ファイルをコピーして設定：
```bash
cp .env.example .env
```

`.env`ファイルを編集：
```env
# サーバー設定
PORT=8080
SENDGRID_API_KEY=your_sendgrid_api_key_here

# メールルーティング用件名キーワード（カンマ区切り）
SUBJECT_KEYWORDS_TYPE_A=invoice,receipt,payment
SUBJECT_KEYWORDS_TYPE_B=SendGrid,support,help,inquiry
SUBJECT_KEYWORDS_TYPE_C=bounce,undelivered,failure

# メール転送先設定
FORWARD_EMAIL_TYPE_A=accounting@example.com
FORWARD_EMAIL_TYPE_B=support@example.com
FORWARD_EMAIL_TYPE_C=admin@example.com
FORWARD_EMAIL_DEFAULT=default@example.com
```

## メールルーティングシステム

サーバーは件名キーワードに基づいて自動的にメールを分類・ルーティングします：

### Type A - 財務・業務関連
- **キーワード**: invoice, receipt, payment
- **用途**: 経理・財務関連書類
- **デフォルト転送先**: accounting@example.com

### Type B - サポート・コミュニケーション
- **キーワード**: SendGrid, support, help, inquiry
- **用途**: カスタマーサポート・技術的問い合わせ
- **デフォルト転送先**: support@example.com

### Type C - システムアラート
- **キーワード**: bounce, undelivered, failure
- **用途**: 配信失敗・システム通知
- **デフォルト転送先**: admin@example.com

### デフォルトルート
- **フォールバック**: 上記カテゴリに該当しないメール
- **デフォルト転送先**: default@example.com

## ローカルサーバー起動

### 本番モード
```bash
npm start
```

### 開発モード（自動リロード）
```bash
npm run dev
```

サーバーは設定されたポート（デフォルト：8080）で起動し、以下を表示します：
```
SendGrid API initialized
Server is running on port 8080
Environment: development
```

## Google Cloud Run へのデプロイ

### 前提条件
1. Google Cloud アカウントを持っていること
2. Google Cloud SDK がインストールされていること
3. Google Cloud プロジェクトが作成されていること

### デプロイ手順

#### 1. Google Cloud SDK のインストール（未インストールの場合）
```bash
# macOS
brew install google-cloud-sdk

# または公式インストーラーを使用
curl https://sdk.cloud.google.com | bash
exec -l $SHELL
```

#### 2. Google Cloud にログイン
```bash
gcloud auth login
```

#### 3. プロジェクトの設定
```bash
# プロジェクトIDを設定（YOUR_PROJECT_IDは実際のプロジェクトIDに置き換える）
gcloud config set project YOUR_PROJECT_ID

# リージョンを設定（東京リージョン推奨）
gcloud config set run/region asia-northeast1
```

#### 4. Cloud Run API を有効化
```bash
gcloud services enable run.googleapis.com
gcloud services enable cloudbuild.googleapis.com
```

#### 5. Cloud Run へデプロイ（ソースコードから直接）
```bash
gcloud run deploy sendgrid-inbound-parse \
  --source . \
  --platform managed \
  --allow-unauthenticated \
  --memory 512Mi \
  --timeout 60 \
  --max-instances 100 \
  --min-instances 0
```

デプロイ中に以下の質問が表示されます：
- **Service name**: Enter キーでデフォルト名を使用
- **Region**: asia-northeast1 を選択（東京リージョン）
- **Allow unauthenticated invocations**: Y を入力（SendGridがアクセスできるように）

#### 6. 環境変数の設定

##### 方法1: Cloud Runコンソールから設定（推奨）
1. [Cloud Runコンソール](https://console.cloud.google.com/run)にアクセス
2. `sendgrid-inbound-parse` サービスをクリック
3. **EDIT & DEPLOY NEW REVISION** をクリック
4. **Variables & Secrets** タブを開く
5. **ADD VARIABLE** をクリックして以下を追加：
   - `SENDGRID_API_KEY`: SendGrid APIキー
   - `FORWARD_EMAIL_DEFAULT`: デフォルト転送先メール
   - `FORWARD_EMAIL_TYPE_A`: Type A用転送先メール
   - `FORWARD_EMAIL_TYPE_B`: Type B用転送先メール
   - `FORWARD_EMAIL_TYPE_C`: Type C用転送先メール
   - `SUBJECT_KEYWORDS_TYPE_A`: invoice;payment;billing;請求（セミコロン区切り）
   - `SUBJECT_KEYWORDS_TYPE_B`: support;help;question;サポート（セミコロン区切り）
   - `SUBJECT_KEYWORDS_TYPE_C`: bounce;failure;undelivered;エラー（セミコロン区切り）
   - `NODE_ENV`: production
6. **DEPLOY** をクリック

##### 方法2: Secret Managerを使用（より安全）
```bash
# Secret Managerを有効化
gcloud services enable secretmanager.googleapis.com

# APIキーをSecretとして保存
echo -n "your_actual_sendgrid_api_key" | gcloud secrets create sendgrid-api-key --data-file=-

# サービスアカウントに権限を付与
gcloud secrets add-iam-policy-binding sendgrid-api-key \
  --member="serviceAccount:$(gcloud run services describe sendgrid-inbound-parse --format='value(spec.template.spec.serviceAccountName)')" \
  --role="roles/secretmanager.secretAccessor"

# Secret Managerを使って環境変数を設定
# 注意: カンマを含む値は1つの--set-env-varsにまとめる必要があります
gcloud run services update sendgrid-inbound-parse \
  --set-secrets="SENDGRID_API_KEY=sendgrid-api-key:latest" \
  --set-env-vars="FORWARD_EMAIL_DEFAULT=default@yourdomain.com,FORWARD_EMAIL_TYPE_A=accounting@yourdomain.com,FORWARD_EMAIL_TYPE_B=support@yourdomain.com,FORWARD_EMAIL_TYPE_C=admin@yourdomain.com,SUBJECT_KEYWORDS_TYPE_A=invoice;payment;billing;請求,SUBJECT_KEYWORDS_TYPE_B=support;help;question;サポート,SUBJECT_KEYWORDS_TYPE_C=bounce;failure;undelivered;エラー,NODE_ENV=production"
```

##### 方法3: 環境変数ファイルを使用
```bash
# 環境変数ファイルを作成（.gitignoreに追加すること！）
cat > .env.production.yaml << EOF
SENDGRID_API_KEY: "your_actual_sendgrid_api_key"
FORWARD_EMAIL_DEFAULT: "default@yourdomain.com"
FORWARD_EMAIL_TYPE_A: "accounting@yourdomain.com"
FORWARD_EMAIL_TYPE_B: "support@yourdomain.com"
FORWARD_EMAIL_TYPE_C: "admin@yourdomain.com"
SUBJECT_KEYWORDS_TYPE_A: "invoice,payment,billing,請求"
SUBJECT_KEYWORDS_TYPE_B: "support,help,question,サポート"
SUBJECT_KEYWORDS_TYPE_C: "bounce,failure,undelivered,エラー"
NODE_ENV: "production"
EOF

# ファイルから環境変数を設定
gcloud run services update sendgrid-inbound-parse \
  --env-vars-file .env.production.yaml
```

#### 7. サービスURLの確認
デプロイが完了すると、以下のようなURLが表示されます：
```
Service URL: https://sendgrid-inbound-parse-xxxxx-an.a.run.app
```

このURLをメモしておきます（SendGrid設定で使用）。

### 環境変数の個別更新
特定の環境変数のみを更新する場合：
```bash
# 例：メールアドレスの変更
gcloud run services update sendgrid-inbound-parse \
  --update-env-vars FORWARD_EMAIL_DEFAULT="newemail@yourdomain.com"

# 例：キーワードの追加
gcloud run services update sendgrid-inbound-parse \
  --update-env-vars SUBJECT_KEYWORDS_TYPE_A="invoice,payment,billing,receipt,請求,領収"
```

### Cloud Run の運用管理

#### ログの確認
```bash
# 過去のログを読む
gcloud run services logs read sendgrid-inbound-parse

# 最新100件のログ
gcloud run services logs read sendgrid-inbound-parse --limit 100

# リアルタイムログ（ベータ版）
gcloud beta run services logs tail sendgrid-inbound-parse

# Cloud Loggingを使用（推奨）
gcloud logging read "resource.type=cloud_run_revision AND resource.labels.service_name=sendgrid-inbound-parse" --limit 50 --format=json

# Cloud Loggingでリアルタイム監視
gcloud logging tail "resource.type=cloud_run_revision AND resource.labels.service_name=sendgrid-inbound-parse"
```

#### サービスの状態確認
```bash
# サービス詳細の表示
gcloud run services describe sendgrid-inbound-parse

# サービス一覧
gcloud run services list
```

#### スケーリング設定の変更
```bash
# 最小インスタンス数を1に設定（常時起動）
gcloud run services update sendgrid-inbound-parse --min-instances 1

# 最大インスタンス数を変更
gcloud run services update sendgrid-inbound-parse --max-instances 50

# メモリを増やす
gcloud run services update sendgrid-inbound-parse --memory 1Gi

# タイムアウトを延長（最大900秒）
gcloud run services update sendgrid-inbound-parse --timeout 300
```

#### サービスの削除
```bash
# 確認プロンプトあり
gcloud run services delete sendgrid-inbound-parse

# 確認プロンプトなし（注意！）
gcloud run services delete sendgrid-inbound-parse --quiet
```

## SendGrid設定

### 1. APIキー設定
1. SendGridダッシュボードにログイン
2. **Settings** > **API Keys** に移動
3. **Create API Key** をクリック
4. API Key Name を入力（例：`inbound-parse-server`）
5. **Full Access** または **Mail Send** 権限を選択
6. 生成されたAPIキーをコピー（一度しか表示されません！）

### 2. Inbound Parse設定
1. SendGridダッシュボード：**Settings** > **Inbound Parse**
2. **Add Host & URL** をクリック
3. 以下を設定：
   - **Subdomain**: 任意のサブドメイン（例：`parse`）
   - **Domain**: 認証済みドメインを選択
   - **Destination URL**: Cloud RunのURL + `/inbound`
     ```
     https://sendgrid-inbound-parse-xxxxx-an.a.run.app/inbound
     ```
   - **POST the raw, full MIME message**: チェックを入れる（推奨）
   - **Check incoming emails for spam**: 必要に応じてチェック
4. **Add** をクリックして保存

### 3. DNSレコードの設定
Inbound Parse用のMXレコードを設定：
1. ドメインのDNS管理画面にアクセス
2. 以下のMXレコードを追加：
   ```
   parse.yourdomain.com  MX  10  mx.sendgrid.net
   ```
3. DNSの反映を待つ（通常5-30分）

## APIエンドポイント

### POST /inbound
**SendGrid Inbound Parse用プライマリWebhookエンドポイント**

受信メールを処理し、以下を実行：
- すべてのメールフィールドと添付ファイルを解析
- 転送メッセージを検出し、元の件名を抽出
- バウンスメールの配信失敗詳細を解析
- 件名キーワードに基づくメール振り分け
- SendGrid経由で設定済み宛先へメール転送
- 包括的な処理情報をログ出力

### GET /
**ヘルスチェックエンドポイント**
戻り値：`SendGrid Inbound Parse Webhook Server is running`

## メール処理フロー

### 1. メール受信
```
================================================================================
INBOUND EMAIL RECEIVED
================================================================================
Timestamp: 2025-09-08T03:03:18.137Z
```

### 2. コンテンツ解析
- **基本情報**: From、To、CC、BCC、Subject
- **セキュリティ**: DKIM、SPF検証
- **コンテンツ**: テキスト、HTML、Rawメールデータ
- **添付ファイル**: 転送メール用特別処理を含むファイル解析

### 3. 件名検出優先順位
1. **転送メッセージ件名**（最高優先度）
   - `---------- Forwarded message ----------`セクションから
   - バウンスメール内埋め込みメッセージから
2. **元メール件名**（中優先度）
   - バウンスメールメタデータから
3. **現在メール件名**（最低優先度）
   - 受信メールヘッダーから

### 4. MIME件名デコード
```
Subject 2 (raw): "=?UTF-8?B?W+OBvuOCi+OBkOODqeODs+ODiV1IZWxsbw==?= from SendGrid + curl"
Decoded Base64: "W+OBvuOCk+OBkOODqeODs+ODiV1IZWxsbw==" -> "[まるぐらんど]Hello"
Subject 2 (decoded): "[まるぐらんど]Hello from SendGrid + curl"
```

### 5. メール分類
```
EMAIL CLASSIFICATION:
  Subject analyzed: "[まるぐらんど]Hello from SendGrid + curl"
  Email Type: TYPE_B
  Forward To: support@example.com
```

### 6. 自動転送
- 元コンテンツ付き整形メールを送信
- バウンスメール用配信失敗詳細を含める
- 元メールデータを`.eml`ファイルとして添付
- 包括的転送ログを提供

## 高度な機能

### バウンスメール処理
配信失敗を自動検出し、以下を抽出：
- **失敗宛先**: 元の配信先メールアドレス
- **失敗理由**: 詳細エラーメッセージ
- **元メッセージ**: 完全な元メールコンテンツ
- **配信ステータス**: SMTPレスポンスコードと診断情報

### 転送メッセージ処理
様々な形式の転送メールを識別：
- Gmail転送メッセージ
- Outlook転送メッセージ
- 日本語メールクライアント形式
- カスタム転送パターン

### 添付ファイル処理
- **完全ファイル情報**: 名前、タイプ、サイズ
- **メール添付検出**: `.eml`および`message/rfc822`ファイルを識別
- **プレビュー生成**: メール添付ファイル用コンテンツプレビュー表示
- **セキュリティ情報**: ファイルタイプ検証とサイズ制限

## トラブルシューティング

### よくある問題

1. **SendGrid APIキー問題**
   ```
   Warning: SENDGRID_API_KEY not found in environment variables
   ```
   解決方法：`.env`ファイルでAPIキーが適切に設定されているか確認

2. **メール転送失敗**
   詳細エラーメッセージのコンソール出力を確認し、以下を検証：
   - APIキー権限
   - 送信者ドメイン認証
   - 受信者メールアドレス有効性

3. **件名検出問題**
   詳細ログを有効にして件名検出プロセスを確認：
   ```
   Searching for Subject in email field...
   Found forwarded subject: "Your Subject Here"
   ```

### デバッグモード
サーバーはデフォルトで詳細ログを提供します。以下を追跡するためコンソール出力を監視：
- メール処理段階
- 件名検出結果
- ルーティング決定
- 転送ステータス

## 開発

### ファイル構造
```
├── index.js          # メインサーバーアプリケーション
├── package.json      # 依存関係とスクリプト
├── .env.example      # 環境設定テンプレート
├── README.md         # このドキュメント
└── .gitignore       # Gitignoreパターン
```

### 機能拡張
ルーティングシステムは各メールタイプ用カスタム処理をサポートします（`index.js`の245-262行目のswitchステートメント）：

```javascript
switch (emailType) {
  case 'TYPE_A':
    console.log('Processing as TYPE_A');
    // 請求書処理ロジックをここに追加
    break;
  case 'TYPE_B':
    console.log('Processing as TYPE_B');
    // サポートチケットロジックをここに追加
    break;
  case 'TYPE_C':
    console.log('Processing as TYPE_C');
    // バウンス処理ロジックをここに追加
    break;
  default:
    console.log('Processing as DEFAULT type');
    // デフォルト処理ロジックをここに追加
    break;
}
```

