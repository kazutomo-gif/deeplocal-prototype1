# Mapbox導入チェックリスト

DeepLocalの地図をGoogle Maps SDKからMapboxへ切り替えるための作業リストです。現時点では**未実施**です。

## 1. Mapboxアカウント・トークン

- [ ] [Mapbox](https://account.mapbox.com/auth/signup/) のアカウントを作成する
- [ ] ダッシュボードでアクセストークンを作成する
- [ ] トークンのURL制限を設定する
  - 開発時：`http://localhost:*/*`
  - 公開時：本番サイトのドメインだけを許可する
- [ ] トークンを `mapbox-config.js` に設定する
- [ ] `mapbox-config.js` をGitで公開しない設定にする（`.gitignore`へ追加）

## 2. 地図画面の切り替え

- [ ] Mapbox GL JSをプロジェクトへ追加する
- [ ] `map.js` のGoogle Maps SDK初期化をMapbox初期化へ置き換える
- [ ] 京都を初期表示する（中心座標：`35.003, 135.773`）
- [ ] 現在地表示をMapboxのGeolocateControlへ置き換える
- [ ] 地図の配色をDeepLocalのブランドカラーへ調整する

## 3. DeepLocal固有の地図データ

- [ ] Firestoreの`places`をMapboxのピン表示に接続する
- [ ] カフェ／ごはん／散策フィルターをMapboxレイヤーへ接続する
- [ ] 混雑データをGeoJSONに変換してヒートマップレイヤーで表示する
- [ ] お祭り・イベントを別レイヤーで表示する
- [ ] ピン選択時に地元レビュー・翻訳・クーポンを表示する

## 4. 検索・経路案内

- [ ] Mapbox Search APIを有効化する
- [ ] 地図内検索を「Firestoreのローカルスポット優先 → Mapbox検索」の順にする
- [ ] 空いている場所へ向かう経路案内を追加する場合はDirections APIを有効化する
- [ ] 検索・経路APIの利用上限と費用アラートを設定する

## 5. 公開前の確認

- [ ] PCとスマートフォンで地図・検索・フィルターを確認する
- [ ] APIトークンが許可していないドメインでは使えないことを確認する
- [ ] FirebaseのFirestore Security Rulesを本番用に制限する
- [ ] Mapboxダッシュボードで月次利用量と予算アラートを設定する

## 実装時に必要になる情報

| 項目 | 入手場所 |
|---|---|
| Mapboxアクセストークン | Mapbox Dashboard → Access tokens |
| 公開予定ドメイン | Vercel / Firebase Hostingなどの公開設定 |
| 月額の予算上限 | プロジェクト運営側で決定 |
| 地図の優先言語 | 日本語を基本に、利用者の言語へ切替 |

> アクセストークンはこのチャットに貼り付けず、設定ファイルへ直接入力してください。
