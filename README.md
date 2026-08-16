# DeepLocal prototype

Firebase Firestoreを使える状態にしたWebプロトタイプです。設定前でも、初期データを使うデモモードで表示できます。

Mapboxへ切り替える作業は、[MAPBOX-SETUP-TODO.md](MAPBOX-SETUP-TODO.md) にまとめています。今は設定をしなくて大丈夫です。

## AI・翻訳を有効にする

ホーム画面のAI提案と、店舗詳細の英訳はFirebase Functions経由でOpenAI APIを呼び出します。APIキーをブラウザへ置かない安全な構成です。

1. Firebase CLIでこのフォルダをプロジェクトへ接続します。
2. `functions` 内で `npm install` を実行します。
3. OpenAI APIキーをFirebase Secretへ設定します：`firebase functions:secrets:set OPENAI_API_KEY`
4. `firebase deploy --only functions` を実行します。
5. デプロイされたURL（`https://asia-northeast1-<project-id>.cloudfunctions.net`）を `firebase-config.js` の `functionsBaseUrl` に設定します。

設定前でも、AI提案はデモ回答、英訳は登録済みのサンプル翻訳で動作します。実AIの設定後は、FunctionsがOpenAI Responses APIを利用して提案・翻訳を返します。

## 起動

このフォルダでローカルサーバーを起動します（例：`npx serve .`）。その後、表示されたURLをブラウザで開いてください。

## Firebase接続

1. Firebase ConsoleでWebアプリとCloud Firestoreを作成します。
2. `firebase-config.js` の `YOUR_...` をFirebase設定値に差し替えます。
3. Firestoreに `places` コレクションを作成します。各ドキュメントには `name`, `category`（`cafe`/`food`/`walk`）, `distance`, `lat`, `lng`, `crowd`（`quiet`/`moderate`/`busy`）, `description`, `review` を登録します。`lat` と `lng` を入れたスポットは地図上にも表示されます。

AIへの入力は `ai_conversations` コレクションに保存されます。実運用ではFirebase Authenticationを追加し、Firestore Security Rulesでユーザーごとの読み書きを制限してください。

## Google Maps SDK接続

1. Google Cloud Consoleで課金アカウントを紐づけたプロジェクトを作成します。
2. **Maps JavaScript API** と **Places API** を有効化します。
3. ブラウザ用APIキーを作成し、`firebase-config.js` の `googleMapsApiKey` に設定します。
4. APIキーは必ずHTTPリファラー（開発中は `http://localhost:*/*`、公開後は本番ドメイン）に制限します。

地図内の検索は、まずFirestoreのローカルスポットを検索し、該当しない場合はGoogle Places検索へ切り替わります。

## 拡張ポイント

- `map.js` の `crowdCells` をCloud Functionsが生成する集計済み混雑データへ置き換える
- `places` に `translations`、`residentReviews`、`visitorReviews`、`openingHours`、`coupon` を追加する
- Google Placesの検索候補、経路案内、混雑データ連携を追加する
- Firebase Authentication、保存済みスポット、投稿・写真アップロード（Firebase Storage）を追加する
