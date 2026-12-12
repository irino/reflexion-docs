# Northbound API

管理 API は golden master の契約です。100 パスにわたる
155 操作で、バージョンは `6.5.1-reflexion.1`、メイン
リポジトリの `reference/` 配下に、原典 backend との
実測された差異それぞれをどう解決したかの記録とともに
置かれています。

インテグレータ向けの要点は次のとおりです。

- **認証**: `{username, password}` を伴う
  `POST /api/users/login`。JWT は `Refresh-JWT` レスポンス
  ヘッダで返り、その後の任意のレスポンスでローテーション
  される場合があります（ヘッダ値が空の場合は「ローテーション
  なし」を意味し、無視しなければなりません）。
  `Authorization: Bearer <jwt>` として送信してください。
  `APIKEY` ヘッダだけではユーザーエンドポイントは認証
  されません（401）。上流 OpenAPI の OR 形式のセキュリティ
  宣言にもかかわらず、です。
- **登録バリデーション**は参照 fork の厳格な形式に従います。
  `companySize`、`serviceType`、拠点数が必須です。拠点数は
  `numberSites` として送られます（整数または数値文字列。
  旧名の `numSites` もエイリアスとして受け付けられます）。
- **削除**は、成功時に空のボディで応答する場合があります。
  クライアントは空の 2xx を `null` として扱わなければ
  なりません。
- **アクセスキー**（ロールとエンティティスコープを持つ
  アカウントスコープの API トークン）は accounts API 配下で
  管理されます。
- **デバイス API は Northbound 面の一部ではありません**。
  登録（`POST /api/connect/register`）と WebSocket チャネルは
  agent の契約であり、[アーキテクチャ](../overview/architecture.md)
  に記述されています。

Rust の `api-client` クレートは、golden master の全 155 操作を
手書きクライアントとして実装しています。frontend はその上に
構築されています。生成クライアントはありません。標準の
ジェネレータは golden master に対して評価され、失敗したことが
メインリポジトリに記録されています。backend は生成された
OpenAPI ドキュメントも提供します（157 操作。golden master に
デバイスチャネルの 2 操作を加えたもの）。golden master からの
形状の逸脱はすべて理由とともに記録され、CI で diff されます。
