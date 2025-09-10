# Cloud Run デプロイ手順

## 前提条件
- Google Cloud SDK がインストールされていること
- Google Cloud プロジェクトが作成されていること
- 適切な権限（Cloud Run Admin, Service Account User）があること

## デプロイ手順

### 1. Google Cloud にログイン
```bash
gcloud auth login
```

### 2. プロジェクトを設定
```bash
gcloud config set project YOUR_PROJECT_ID
```

### 3. Cloud Run APIを有効化
```bash
gcloud services enable run.googleapis.com
```

### 4. ソースコードから直接デプロイ
```bash
gcloud run deploy sendgrid-inbound-parse \
  --source . \
  --region asia-northeast1 \
  --platform managed \
  --allow-unauthenticated \
  --set-env-vars SENDGRID_API_KEY="YOUR_SENDGRID_API_KEY" \
  --set-env-vars FORWARD_EMAIL_DEFAULT="default@example.com" \
  --set-env-vars FORWARD_EMAIL_TYPE_A="typea@example.com" \
  --set-env-vars FORWARD_EMAIL_TYPE_B="typeb@example.com" \
  --set-env-vars FORWARD_EMAIL_TYPE_C="typec@example.com" \
  --set-env-vars SUBJECT_KEYWORDS_TYPE_A="invoice,payment,billing" \
  --set-env-vars SUBJECT_KEYWORDS_TYPE_B="support,help,question" \
  --set-env-vars SUBJECT_KEYWORDS_TYPE_C="bounce,failure,undelivered" \
  --memory 512Mi \
  --timeout 60 \
  --max-instances 100 \
  --min-instances 0
```

### 5. 環境変数の更新（必要に応じて）
```bash
gcloud run services update sendgrid-inbound-parse \
  --region asia-northeast1 \
  --update-env-vars KEY=VALUE
```

### 6. サービスURLの確認
デプロイが完了すると、以下のようなURLが表示されます：
```
https://sendgrid-inbound-parse-xxxxx-an.a.run.app
```

### 7. SendGrid側の設定
1. SendGrid管理画面にログイン
2. Settings > Inbound Parse に移動
3. Add Host & URL をクリック
4. 以下を設定：
   - **Subdomain**: 任意（例: parse）
   - **Domain**: 認証済みドメイン
   - **Destination URL**: `https://YOUR-CLOUD-RUN-URL/inbound`
   - **POST the raw, full MIME message**: チェックを入れる

## ログの確認
```bash
gcloud run logs read --service sendgrid-inbound-parse --region asia-northeast1
```

## トラブルシューティング

### メモリ不足エラーが出る場合
```bash
gcloud run services update sendgrid-inbound-parse \
  --region asia-northeast1 \
  --memory 1Gi
```

### タイムアウトエラーが出る場合
```bash
gcloud run services update sendgrid-inbound-parse \
  --region asia-northeast1 \
  --timeout 300
```

## セキュリティ設定（本番環境向け）

### 認証を有効にする場合
```bash
gcloud run services update sendgrid-inbound-parse \
  --region asia-northeast1 \
  --no-allow-unauthenticated
```

SendGrid側には、認証用のサービスアカウントを作成し、適切な権限を付与する必要があります。

## 削除方法
```bash
gcloud run services delete sendgrid-inbound-parse --region asia-northeast1
```