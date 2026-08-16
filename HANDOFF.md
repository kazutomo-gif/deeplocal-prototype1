# DeepLocal 引き継ぎ資料

## 目的

DeepLocalは、地域住民の視点を多言語で届け、旅行者を混雑地から地域の店・静かな場所へ分散させるローカルガイドです。

## 現在実装済みの機能

| 機能 | 実装箇所 | 状態 |
|---|---|---|
| 対話型AIおすすめ | `app.js` / `functions/index.js` | API設定後に実AI、未設定時はデモ回答 |
| 実在店舗のカード・詳細 | `places-data.js` / `app.js` | 動作済み |
| 店舗の公式サイトへのリンク | `places-data.js` | 動作済み |
| 英語・韓国語への表示切替 | `app.js` | 動作済み |
| 店舗詳細のAI翻訳 | `app.js` / `functions/index.js` | API設定後に実翻訳、未設定時はサンプル翻訳 |
| 保存UI | `app.js` | UIのみ。Firestore保存は未実装 |
| 地図・店舗検索・混雑レイヤー | `map.html` / `map.js` | Google Maps APIキー設定後に実表示 |
| ホームと地図の言語連動 | `app.js` / `map.js` | `localStorage`を使って動作済み |

## ディレクトリ構成

```text
deeplocal-prototype/
├── index.html                 # ホーム画面
├── app.js                     # ホーム画面のUI、AI、翻訳、店舗詳細
├── places-data.js             # デモ用の実在店舗データ
├── map.html / map.js          # 地図画面とGoogle Maps SDK連携
├── firebase-config.js         # Firebase、Google Maps、Functionsの設定値
├── functions/index.js         # OpenAI APIを呼ぶFirebase Functions
├── firestore.rules            # Firestoreの最低限のアクセスルール
├── README.md                  # 開発・設定手順
└── MAPBOX-SETUP-TODO.md       # Mapbox切替時の作業リスト
```

## ローカルで確認する

`index.html` はES Modulesを使うため、ファイルを直接開かずローカルサーバーで起動します。

```bash
cd deeplocal-prototype
npx serve .
```

表示されたURLをブラウザで開きます。

## 本番化に必要な設定

1. Firebaseプロジェクトを作成し、Firestore・Functions・Hostingを有効化する
2. `firebase-config.js` にFirebase Web設定を入れる
3. OpenAI APIキーをFirebase Secretとして登録する
4. Functionsをデプロイし、`functionsBaseUrl`を設定する
5. Google Mapsを使い続ける場合はGoogle Maps APIキーを設定する
6. `firestore.rules` をデプロイする
7. Mapboxへ切り替える場合は `MAPBOX-SETUP-TODO.md` に沿って実施する

## セキュリティ上の約束

- OpenAI APIキーは **絶対に** `firebase-config.js` やブラウザコードに書かない
- `functions/index.js` のFirebase Secret経由だけでOpenAIを呼ぶ
- Google Maps / Mapboxのブラウザキーは公開されてもよい形式だが、必ず公開URLで利用元を制限する
- 本番ではFirebase Authenticationを導入し、保存・投稿の書き込みをログインユーザーに限定する

## 次に開発する優先順位

1. Firebase Authenticationと保存済みスポットのFirestore保存
2. 地域住民・旅行者レビューの投稿、モデレーション
3. Firestoreの`places`を管理画面から編集できるようにする
4. Mapboxへ切替、ヒートマップを匿名集計データに接続
5. AI提案を会話履歴・予算・移動時間・訪問済み履歴へ対応させる
6. 多言語を増やし、翻訳内容をキャッシュする

## 店舗データの方針

サンプル店舗は公式サイトへのリンクを持っています。運用では、掲載情報の出典URL・取得日・最終確認日をFirestoreに保存し、営業時間など変動する情報は定期確認してください。
